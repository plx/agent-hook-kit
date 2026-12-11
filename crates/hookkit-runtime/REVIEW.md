# Review instructions: hookkit-runtime

This crate owns the stdin/stdout/exit-code plumbing for every hook: the typed
(`run_event*`, `execute_typed*`), selected (`run_harness*`,
`dispatch_builtin_harness*`), and aligned (`run_aligned_event*`) runner
families, failure lowering (`FailurePolicy`, `failure_response`,
`report_run_failure`), event resolution, environment capture, and artifacts.
Almost every defect here changes what a harness observes, so the bar for
Important is low.

## What Important means here

- Any byte on stdout other than the exact emission, including a trailing
  newline or partial stdout before a failure. Only the emission writer and
  `FailureResponse::emit` write stdout.
- More than one stderr line on failure. The line is
  `hookkit: <program> <hook> failed: <cause chain>`; CR/LF inside error text
  must be flattened, the panic banner and backtrace must stay suppressed, and
  the cause chain must not repeat text an error already printed.
- A `FailClosed` path that fails open, or a non-gating event that blocks.
  Claude `Stop`, `SubagentStop`, `TeammateIdle`, `TaskCompleted`, Codex
  `Stop`, `PostToolUse`, `PreCompact`, and the Codex model-request events must
  stay non-blocking under either policy. Blocking a Stop-like event keeps the
  agent working, and the rest have no exit-2 block (Codex `PostToolUse` exit 2
  only replaces the tool result; Codex `PreCompact` and the model-request
  events treat exit 2 as a plain failure, and `PreCompact`'s only stop,
  `continue: false`, aborts the whole turn).
- Lowering a failure for the wrong event. The order is: the resolved event,
  then the event the payload's discriminator names, then a same-harness hint,
  then the runner's own event. Failure classification must never run a native
  parser.
- A process exit of 101 (an uncaught panic), or a panicking `DiagnosticsSink`
  changing the response. Every `record` the runner makes itself goes through
  the contained path.
- Skipping an identity or emission check: contract and `HandlerKind::Command`
  validation, decoded-event and output-event mismatch checks, a cross-harness
  output arm, or a hint for another harness.
- Detection, a weak-shape match, an ambiguous match, or a catalog-only
  descriptor authorizing execution.
- Capturing an undeclared environment variable, or putting a variable's value
  (rather than its name) in a warning or error.
- An artifacts regression: directories not 0700, files not created with
  `create_new` and 0600, non-atomic replacement, following a symlink, using a
  directory owned by another uid, or filenames that stop being injective (the
  `.N.json` suffix scheme relies on stems never containing `.` or `/`).

## Always check

- **The four runner bodies are one skeleton.** The typed, selected, built-in
  dispatch, and aligned runners each read stdin, parse and keep the result,
  capture the environment (lowering an environment failure with the parsed
  event if parsing succeeded), execute inside `catch_panic`, then write. A
  change to one must be mirrored in the other three.
- **Gate tables.** `CLAUDE_EXIT_TWO_GATES`, `CLAUDE_NONZERO_GATES`, and
  `CODEX_EXIT_TWO_GATES` must match the contract ledger; tests compare them,
  with explicit exclusions in `DELIBERATELY_NON_GATING`. A new gating event in
  a native crate must be added here.
- **Per-event lowering.** Claude `PermissionRequest` ignores exit 2 and needs
  a JSON deny at exit 0. Claude `UserPromptSubmit` must keep stdout non-empty
  when blocking. Blocking reasons must be non-blank. The `claude` alias lowers
  like `claude-code`.
- **Only execution runs inside `catch_panic`.** Reading stdin,
  `RawInvocation::parse`, environment capture, and the whole failure path
  (`report_run_failure`, the failure-line and cause-chain rendering,
  `failure_response`, and `FailureResponse::emit`) run outside it, so a panic
  there exits 101. Keep that code panic-free; a non-UTF-8 `argv[0]` once
  panicked in this path.
- **`catch_panic`** must restore the outer catching flag and clear the stored
  panic location.
- **`ParserCheck::DeferToDecode`** callers must re-run resolution when
  decoding fails.
- **Non-UTF-8 environment values** under a prefix or a lenient name are
  skipped with a warning naming the variable; a declared exact name with a
  non-UTF-8 value is an error.

## Tests that must accompany a change

- Any change to a runner or failure path needs a scenario in
  `tests/stdin_runners.rs` or `tests/aligned_stdin.rs`. These re-run the test
  binary as a real process with `env_clear()` and assert the exit code, exact
  stdout, and exactly one stderr line. In-process tests cannot show these.
- Aligned output changes need exact native stdout pinned in
  `src/aligned/tests.rs`, including survival of unknown fields.
- Resolution and artifact filename changes keep their proptests.
- Tests use the in-memory `execute_*` APIs with
  `EnvironmentVariables::from_pairs`, never process environment mutation.

## Do not report

- The process-wide quiet panic hook that is installed once and never removed.
- The typed and aligned runners falling back to their own event while the
  selected runner passes `None` (which means exit 2 on Claude Code and Codex
  and a JSON deny on Antigravity).
- Execution rejecting the `claude` alias while failure lowering honors it.
- Claude `PreCompact` being a gate under `FailClosed`; an unknown Antigravity
  event getting a JSON deny; an unmodeled `hook_event_name` lowering as
  non-gating.
- `FailureResponse::fails_closed` being only a lower bound (the runner cannot
  see `"onFailure": "block"`).
- `ArtifactManager::new` not checking the owner of an existing directory, and
  no uid check off Unix.
- `env_clear()` in test spawn helpers, and the test helper handling both
  Cargo target-directory layouts.
- The pre-existing edge where a failed stderr write after stdout triggers a
  second failure write; report it only if a diff makes it worse.

## Documentation to keep in sync

`README.md` sections "Exact, Selected, and Aligned Execution", "Diagnostics
and process streams", and the "Failure policy" table; the same table in the
`failure_response` rustdoc and the aligned module docs; `docs/testing.md`;
`docs/command-environments.md`. A new aligned family also needs
`templates/hook-project/catalog/alignment-families.yml` and
`cargo xtask template-catalog sync`.
