# Review instructions: hookkit-tool-runner

Ships four hook binaries: `post-tool-use-agent-hook` (immediate
format/lint/verify), `file-activity-agent-hook` (quiet observer),
`turn-completion-agent-hook` (session-batched checks at Stop), and
`session-start-state-agent-hook` (metadata observer). It spawns external
tools chosen by user configuration, classifies their results, and lowers them
into each harness's native output. `RUNNER_DESIGN.md` documents nearly all of
its behavior.

## What Important means here

- **Process spawning.** Tools are spawned as a program plus argv, never a
  shell string. Workspace-relative paths that start with `-` get a `./`
  prefix. Every spawn goes through `run_bounded`, which sets the workspace as
  cwd and null stdin, holds `SPAWN_LOCK`, puts the command in its own process
  group led by a watchdog, and kills the whole group on timeout. Both
  `commandTimeoutSeconds` and the per-invocation run budget apply. A spawn
  that bypasses this can hang the hook, leak pipe file descriptors across
  concurrent spawns, or outlive a killed hook; all were past bugs.
- **Argument limits.** File lists are chunked under the argv budget (a past
  `E2BIG`), and chunks for one workspace run serially when the tool writes
  beyond its targets.
- **Stdout and exit codes.** The CLI never exits 2, because every harness
  reads exit 2 as a block; usage errors exit 1. On Claude Code and Codex, user
  text goes to `systemMessage` (capped), agent text to `additionalContext`, a
  block is an exit-0 `decision: "block"` with a non-blank reason, and a run
  failure is an exit-0 `systemMessage`, because exit-1 stderr is dropped or
  hidden. On Antigravity a successful run prints exactly `{}`.
- **Claude Stop.** An allowed Claude Stop must never carry
  `additionalContext` (it continues the turn), and every block must carry a
  reason.
- **Stop sequencing and loss.** The Stop sequence is: commit `summary.json`,
  lower the native response, append retry evidence and handled baselines,
  acknowledge the sealed generations, then record loop-guard state.
  Acknowledging before the summary is committed, or losing pending work, is
  Important. Only a blocked Stop that fails strict lowering keeps its window.
- **Stop loops.** After eight consecutive blocks the next Stop is allowed; an
  Antigravity Stop ending in `max_steps_exceeded` or `error` is allowed
  without running tools; coverage gaps are reported once. Anything that can
  trap the agent in a Stop loop is Important.
- **Path anchoring.** A relative `--config` or `--state-dir` is anchored at
  `CLAUDE_PROJECT_DIR`, else the first workspace root, else (Codex tool
  events) the hook's cwd; on Claude Code never the process cwd, which follows
  `cd`. The hook's own state, diagnostics, and `.agent-hook-kit` directory are
  never Stop candidates. Globs must not match above the root.
- **Classification.** Exit codes resolve clean, then issues, then failure,
  then the `unexpected` policy; a signal death is a failure; `issuesOnStdout`
  can only turn Clean into Issues; in the immediate runner a verifier's
  verdict overrides fixer issues. `failFast` must stop remedies after an
  operational failure in an initial check, not only after a failed remedy
  (a past bug).
- **Persisted shapes.** Guard records add fields with `#[serde(default)]`;
  `summary.json` changes need a schema version bump and a BREAKING changelog
  entry; journal keys never embed raw hook input.

## Always check

- A call that wrote no file returns before any Pkl is evaluated.
- A cached file digest is reused only when the file's timestamps are more
  than two seconds old.
- The ignored-directory list must equal `hookkit-file-activity`'s default; a
  test in `src/lib.rs` enforces this.
- Linked Git worktrees are handled in `roots.rs`; path logic changes should
  consider a worktree whose checkout is outside the main repository.
- CI runs on Linux and macOS: watch for `/private/var` aliases and
  case-insensitive file systems in path comparisons.

## Tests that must accompany a change

- Lowering or Stop changes need per-harness end-to-end coverage in
  `tests/post_tool_e2e.rs` or `tests/turn_completion_e2e.rs`, which drive the
  real binaries with fake executables behind the Pkl gate.
- Spawning changes need unit coverage in `exec.rs` (process groups, run
  budget, daemons holding pipes); deferred-workflow changes go in
  `src/deferred/execution_tests.rs`.
- `hermetic_fake_executable_smoke` must keep running without any real tool on
  `PATH`.
- Tests must strip the ambient harness environment.

## Do not report

- Real-tool goldens under `tests/fixtures/` other than `jq` and
  `check-merge-conflict` being stale. `tests/fixtures/README.md` documents
  this; the `tool_fixtures` lane is `--ignored`. Do flag goldens re-blessed
  without controlled tool versions, or edited by hand.
- `jobs = 0` meaning serial execution; tools inheriting the hook's
  environment; a command running without its own process group when the
  watchdog cannot start.
- Batch findings attributed to every candidate in the invocation, and a
  single remedy pass with no fixed-point loop.
- At Stop, a missing or timed-out `pkl` not blocking while an evaluation
  error does; an allowed Stop that fails strict lowering still acknowledging
  its window.
- The single `eprintln!` in `src/lib.rs` for an unsupported `--harness` before
  any hook runs (one line, exit 1).
- Built-in Stop text omitted where a harness has no channel for it.

## Documentation to keep in sync

`README.md` from "`post-tool-use-agent-hook`" through "Migration from
per-tool binaries" (including the hook-suite, settings, and Stop-lowering
tables), `RUNNER_DESIGN.md` (update in lockstep), the session-state README's
"Batched formatter/linter mechanics", `docs/testing.md` lanes 3 and 4,
`tests/fixtures/README.md`, and `CHANGELOG.md`.
