# Review instructions: hookkit-file-activity

This crate keeps post-tool modification evidence, appends it to the windowed
`pending-files` entity in session state, and reconciles it with an mtime scan
and optional Git status so the turn-completion hook can check every file the
agent changed. Its consumers are non-blocking observers, so a missed file is
less urgent than in a guard, but the design promise is that nothing is dropped
without leaving a gap or being recovered by reconciliation.

## What Important means here

- Dropping modification evidence without a gap: a target with no lexical
  resolution must become a gap event, a session-cwd-relative path becomes a
  heuristic candidate plus a gap, and every analyzer gap is persisted.
- Changing persistence order. Pending evidence is written first, then scan
  progress, then the cursor, so a crash only widens the next scan. Writing the
  cursor or progress before the evidence can lose files.
- Moving the cursor backwards. It is a monotonic maximum.
- A handled baseline suppressing a direct observation. Baselines suppress only
  fallback (scan) evidence, and a failed fingerprint never suppresses.
- A change to a persisted serde type (`FileActivityEvent`, evidence shapes,
  scan progress) without an entity version bump. There is deliberately no
  migration from older versions, so an unversioned change corrupts existing
  sessions.
- Resolving Git porcelain paths against the hook `cwd` instead of the
  repository root. `git status --porcelain` paths are repository-relative; a
  hook running in a subdirectory must not misplace them. This was a real past
  bug.

## Always check

- **Timestamps.** Every lower bound is widened by `timestamp_tolerance`; the
  bootstrap bound is inclusive. A stale resume (workspace roots changed) falls
  back to the older owed bound. A truncated scan records a resume point and
  never skips the tail. The compaction epoch must not move the bootstrap bound
  past the conversation start.
- **`resolve_files`.** Exact targets are resolved first and are not charged to
  the budget. `exhausted_target` and `unattempted_targets` must stay the suffix
  of `unresolved_targets`. A missing, ignored, or excluded scope resolves as
  empty, not as an error.
- **Determinism.** The mtime walk is sorted and does not follow symlinks;
  results use ordered sets; `append_report` keys are digests. A change that
  introduces hash-map iteration order into persisted output or reports is a
  defect.
- **Baseline keys.** Keys are canonicalized through the nearest existing
  ancestor so a deleted file still matches its baseline; do not replace this
  with plain `canonicalize`.
- **Ignored directories.** `DEFAULT_IGNORED_DIRECTORY_NAMES` must equal the Pkl
  default in `hookkit-pkl-config`; a test in `hookkit-tool-runner` checks this,
  so a change to one must change the other.
- **No Git by default.** Git-dirty reconciliation is opt-in; the shipped
  file-activity observer must never shell out to Git.

## Tests that must accompany a change

Persistence-order, cursor, and timestamp changes need tests (the crate already
has proptests for cursor monotonicity). Reconciliation changes need a real
temporary directory test, and Git changes need a test where the hook runs in a
repository subdirectory.

## Do not report

- The overlap window re-reporting files (duplicates are expected and
  deduplicated downstream).
- The mtime scan skipping symlinks and non-regular files.
- Git-dirty reconciliation being off by default.
- No migration from the v1 pending-files entity (documented in the README).

## Documentation to keep in sync

The crate README, `CHANGELOG.md`, the Pkl `fileActivity` defaults and the
runner settings reference in `README.md`, and the template's file-activity
files under `templates/hook-project/template/` when observable behavior
changes.
