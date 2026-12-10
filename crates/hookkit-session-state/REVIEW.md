# Review instructions: hookkit-session-state

Transient, session-scoped state shared by many short-lived hook processes
that run concurrently and can be killed at any point: `SessionState`,
`StateRoot`, families and scopes, `ClaimSet`, `RecordJournal`,
`EntityJournal`/`SetJournal` (NDJSON generations plus checkpoints),
`RunBundle`, locks, typed metadata, and GC. Assume every function can race
with another process doing the same thing and can be interrupted between any
two system calls.

## What Important means here

- **Non-atomic publication.** Every write goes through a temp file plus
  rename or hard link (`atomic_replace`, `publish_if_absent`). A direct
  in-place write, or a check-then-write without the hard-link publish, is a
  race. A past bug: two processes creating an entity descriptor with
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
- **Permissions and isolation.** Directories are created 0700 only through
  `create_private_dir*`; existing directories are never chmodded except the
  per-user base. Ownership and no-symlink checks run down the per-user chain,
  and a symlinked root is refused. Weakening any of these exposes state to
  other users sharing `/tmp`.
- **Names and paths.** Coordination names are lowercase; raw IDs are hashed
  and never used as path components; bundle paths are validated as relative.
- **GC.** GC only takes a session whose metadata lock it can acquire without
  waiting, renames into `.trash` before deleting, and never removes anything
  younger than 30 seconds. Openers re-check `is_current` after locking and
  start over if the session moved. A past bug removed live sessions.
- **On-disk compatibility.** A change to on-disk shape needs a family or
  entity version bump. Unknown enum values decode as `Unknown`, and new fields
  need `#[serde(default)]`, so that a newer build's metadata does not break an
  older reader running in the same session.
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
its own binary as child processes; the no-hard-link fallback is forced with
`WITHOUT_HARD_LINKS`. Value-level changes keep the proptests in
`tests/properties.rs`.

## Do not report

These are documented boundaries in the README:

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
API changes), and the Copier template's `state.rs.jinja`, which uses this
API.
