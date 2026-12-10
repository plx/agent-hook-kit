# Review instructions: hookkit-codex

Native input and output types for the 14 Codex command-hook events in the
registry-selected snapshot (`contracts/harnesses/codex/snapshots/`). The rules
shared by all native crates are in `crates/REVIEW.md`; this file adds Codex
specifics. Codex's wire format descends from Claude Code's, but this crate
deliberately does not share code with `hookkit-claude`.

## Always check

- **Snapshot identity.** `snapshot_literal!` in `src/wire.rs` must name the
  selected snapshot.
- **Required fields per event.** `Option<T>` accepts a missing key, so a field
  the schema requires but allows to be `null` needs an explicit presence check
  (as `transcript_path` uses `require_field`). A shared default must not make
  a field optional for every event: a past change made `model` optional
  everywhere when only `SessionEnd` omits it.
- **Empty stdout is the no-op on every event.** Do not emit `{}` for a no-op.
- **Outputs Codex would silently ignore are rejected when built:** blank block
  reasons and blank exit-2 stderr (`require_nonblank`, `blocking_stderr`), and
  plain-text context that starts with `{` or `[`, which Codex would parse as
  JSON and is routed to structured context instead. A blank block under
  `continue: false` is omitted so the context survives.
- **`PreToolUse` decisions.** A deny lives only in `hookSpecificOutput`. There
  is no bare allow and no ask; do not add either.
- **Model-request events** (`PreModelRequest`, `PostModelRequest`) are
  observation-only: they offer `no_op`, `diagnostic`, and `failure`. Stderr is
  significant at exit 0 on these two events.
- **Tool-event context.** On `PreToolUse`, `PermissionRequest`, and
  `PostToolUse`, `cwd` is the tool command's working directory, so
  `workspace_roots` is empty. Do not "fix" this by using `cwd` as a root.
  `session_id` is the root session, not a subagent's.
- **Typed shapes need explicit checks.** Serde alone can accept the wrong
  shape; a past bug mapped a `token_usage` array positionally. Verify new
  structured fields against the vendored schema under
  `contracts/vendor/codex/<revision>/generated`.
- **Command environment.** Plugin variables count only as the full set of
  four with matching aliases. Any partial or mismatched set yields `None`,
  never an error, because Codex hooks inherit the parent's environment.

## Tests that must accompany a change

`tests/snapshot_contract*.rs`: a new constructor goes into
`constructed_outputs()` for schema coverage, and wire-shape regressions get a
test that fails on the old shape.

## Do not report

- `PermissionMode` listing values Codex never sends.
- The `unreachable!` after an explicit presence check in
  `src/environment.rs`.
- Text that differs from Claude Code's for the same concept; the harnesses
  differ.

## Documentation to keep in sync

`README.md` "Codex notes" and the supported-harnesses table, the crate docs in
`src/lib.rs`, `docs/command-environments.md`, and `CHANGELOG.md`. A new Codex
snapshot also needs `scripts/refresh-contract-vendor.sh` updated (see
`scripts/REVIEW.md`).
