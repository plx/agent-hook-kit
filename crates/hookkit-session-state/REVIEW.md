# Review instructions: hookkit-session-state

Transient, session-scoped state shared by many short-lived hook processes
that run concurrently and can be killed at any point: `SessionState`,
`StateRoot`, families and scopes, `ClaimSet`, `RecordJournal`,
`EntityJournal`/`SetJournal` (NDJSON generations plus checkpoints),
`RunBundle`, locks, typed metadata, and GC. Assume every function can race
with another process doing the same thing and can be interrupted between any
two system calls.

## What Important means here

- **Non-atomic publication.** Every whole-file write goes through a temp file
  plus rename or hard link (`atomic_replace`, `publish_if_absent`, or the link
  in `ClaimSet::try_claim`, whose no-link fallback uses `create_new`). The
  only in-place writes are NDJSON appends and torn-tail truncation under
  `append.lock`, and activity stamps, whose mtime is their only meaning. Any
  other in-place write, or a check-then-write without the hard-link publish,
  is a race. A past bug: two processes creating an entity descriptor with
  different modes could both see it absent and the later rename overwrote the
  first.
- **Durability.** Source-of-truth state must be `Durable` (file sync plus
  directory sync). Only `metadata.json`, projection caches, and activity
  stamps may be `Disposable` (see the README's "Durability" section).
- **Crash ordering.** `transition.json` is written durably before generations
  are deleted and replayed by the next consumer. Any reordering that can lose
  or double-apply a generation after a kill is Important.
- **Acknowledge scope.** `RecordJournal` acknowledge removes only the exact
  captured file versions, under the exclusive lock while producers hold it
  shared. A past bug deleted a record re-appended after the snapshot.
  Generations are ordered by sequence number, never by timestamp.
- **Lock order.** Family lock, then the entity's `consumer.lock`, then
  `append.lock`; a second entity nests in the same order. An inversion can
  deadlock two hooks. Re-entering a held lock must return `LockReentry`, not
  deadlock.
- **Activity stamps under the lock.** Openers refresh the session activity
  stamp while still holding the exclusive metadata lock (`ensure_metadata`
  calls `record_session_activity` before releasing it), and
  `SessionState::family` refreshes the family stamp. Moving the stamp after
  the unlock, or adding an opener path that skips it, lets a concurrent GC
  pass see a stale age and remove a session that was just opened.
- **Permissions and isolation.** Directories are created 0700 only through
  `create_private_dir*`; existing directories are never chmodded except the
  per-user base. Ownership and no-symlink checks run down the per-user chain,
  and a symlinked root is refused. Weakening any of these exposes state to
  other users sharing `/tmp`.
- **Names and paths.** Coordination names are lowercase; raw IDs are hashed
  and never used as path components; bundle paths are validated as relative.
- **GC.** GC skips a session whose metadata lock is busy (a try-lock, never a
  wait; a session whose metadata directory does not exist yet is checked
  without the lock), renames into `.trash` before deleting, and never removes
  anything younger than 30 seconds. Openers re-check `is_current` after
  locking and start over if the session moved. A past bug removed live
  sessions.
- **On-disk compatibility.** Library-owned on-disk shapes (metadata, entity
  descriptors, `active-generation.json`, `transition.json`, generation names)
  are read by every build in a session, so a change must stay readable both
  ways (earlier changes read and fold the old shape) or move to a new
  library-owned version (`v1/`, `_hookkit/metadata/v1`); client families and
  entities bump their own versions. Unknown enum values decode as `Unknown`
  so an older reader accepts a newer build's values, new fields need
  `#[serde(default)]` so a newer reader accepts files written without them,
  and fields are not removed or renamed.
- **NDJSON integrity.** Append takes `append.lock`, repairs a torn tail, then
  syncs. An unterminated last line is ignored; a malformed terminated line is
  corruption and must not be skipped silently.

## Always check

- Windowed entities must acknowledge and monotonic entities must compact; a
  consumer seals the active generation before reading it.
- Up to 64 records stay open in `RecordJournal` so a reused inode cannot be
  mistaken for a captured record; do not lower this without reason.
- Claims are published by hard link and are never withdrawn.
- Writing a file while holding the metadata lock on every call was a past
  performance bug; watch for new work under that lock.

## Tests that must accompany a change

A concurrency or crash-handling change needs a race or interruption test,
preferably cross-process: `src/tests.rs` has thread races and interrupted
append, acknowledge, and compaction cases; `tests/multiprocess.rs` re-runs
its own binary as child processes. The `publish_if_absent` no-hard-link
fallback is forced in unit tests with the thread-local
`storage::WITHOUT_HARD_LINKS`; `ClaimSet::try_claim` links with
`std::fs::hard_link` directly, so its `claim_without_links` fallback is not
covered by that switch and a change to it needs its own test. Value-level
changes keep the proptests in `tests/properties.rs`.

## Do not report

These are deliberate boundaries, documented in the README ("Boundaries",
"Durability", and the entity-descriptor note on the rename fallback), in
rustdoc (`ClaimSet::try_claim`, `RunBundle`), or in code comments
(`collect_session`); the file-mode point is recorded only here:

- No hardening against a same-user process replacing directories inside the
  root with symlinks.
- Without hard links, publishing falls back to a replacing rename, and a claim
  counts as made even if its content write fails.
- Derived state is not fsynced; an uncommitted `RunBundle` is left on disk.
- On Windows, GC releases the lock before the rename.
- Files have no explicit 0600 mode; the 0700 parent directories protect them.

## Documentation to keep in sync

The crate README (layout tree, "Locks", "Durability", "Boundaries", and
"Batched formatter/linter mechanics"), `CHANGELOG.md` (BREAKING for layout or
API changes), and the Copier template files under
`templates/hook-project/template/{{ crate_path }}/` that use this API (chiefly
`src/scaffold/{% if state_capabilities %}state.rs{% endif %}.jinja`, plus
`src/scaffold/dispatch.rs.jinja`, `src/hooks/state_types/`, the conditional
`runners.rs`, and the `claim_once_protocol.rs` test).
