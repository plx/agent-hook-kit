# Review instructions

These instructions apply to every pull request. `crates/`, each crate under
it, `contracts/`, `xtask/`, `templates/hook-project/`, `scripts/`, and
`planning/` add their own `REVIEW.md` on top of this one. General project
context lives in `AGENTS.md` and `README.md`; this file only changes what a
review flags and how severely.

HookKit's product is the exact bytes, stderr line, and exit status a hook
process hands to Claude Code, Codex, or Antigravity. A defect that changes
those for a real harness invocation is never cosmetic, even when the diff is
one line.

## What Important means here

Reserve 🔴 Important for findings that would, for a realistic invocation:

- change a hook's stdout bytes, protocol stderr, or exit status away from what
  the registry-selected frozen contract snapshot specifies for that harness and
  event (including adding a trailing newline, printing partial stdout before a
  failure, emitting `{}` where empty stdout is required, or empty stdout where
  `{}` is required);
- make a guard fail open: a policy or `PreToolUse`-style hook that allows,
  passes through, or exits non-blocking when it should deny, or that a
  realistic input (shell syntax, path spelling, symlink, relative path after
  `cd`) can bypass;
- make a native parser accept input the selected contract rejects (a required
  field treated as optional, a missing per-event check) or reject input it
  accepts (a forward-compatible enum value, an ambient environment variable);
- lose, corrupt, or race session state, journals, or artifacts across
  concurrent hook processes, or weaken owner-only permissions or symlink
  refusal on anything written under a shared temp or state directory;
- mutate frozen contract evidence, or make catalog, conformance, or generated
  files disagree with the code that is supposed to implement them;
- break the declared MSRV (Rust 1.85) for a workspace member, or add a
  dependency requirement that forces a newer compiler;
- let a panic, an unbounded loop, unbounded recursion, or an unbounded external
  process escape a hook runner.

Everything else, including naming, refactoring suggestions, doc wording, and
test organization, is 🟡 Nit at most, unless a later section of this file or a
directory's own `REVIEW.md` names it Important (for example a new silent Pkl
test skip, or a weakened CI gate).

## Cap the nits

Report at most five Nits per review. Prefer none on pull requests that only
refresh contract snapshots, regenerate files, or edit `planning/`.

## Evidence required

- A claim about harness behavior (field names, required vs optional fields,
  exit-code meaning, stdout semantics, environment variables) must cite the
  registry-selected snapshot file under `contracts/harnesses/<harness>/snapshots/<id>/`
  or the selected supplement under `contracts/supplements/command-environments/`,
  with `path:line`. `contracts/registry.yaml` names which snapshot is selected.
  Do not rely on memory of upstream documentation: the repository deliberately
  pins a frozen interpretation, and upstream drift is handled by the scheduled
  drift workflow and a successor snapshot, not by a code review.
- A claim that code is reachable from a hook process, or that an input can reach
  a code path, needs the call chain or a concrete payload, not an inference from
  a function's name.
- A claim that a change breaks MSRV must name the feature or API and the Rust
  version that stabilized it.

## Do not report

- Anything CI already enforces: `cargo fmt`, Clippy with `-D warnings`, rustdoc
  warnings (`RUSTDOCFLAGS=-D warnings`), `#![deny(missing_docs)]`, contract
  generator reproducibility, `cargo xtask contracts check`/`report --check`/
  `verify-vendor`, `cargo package --list`, and `THIRD_PARTY_LICENSES.md`
  freshness. Still report a CI workflow change that would stop enforcing one of
  these.
- Line-by-line content of generated files: `THIRD_PARTY_LICENSES.md`,
  `contracts/status/support.md`, `contracts/status/implementation/registry.json`,
  `MANIFEST.sha256` files, `Cargo.lock`, snapshot files written by
  `generate-claude-contracts`/`generate-codex-contracts`, files marked
  `@generated` under `templates/hook-project/`, and
  `planning/builtin-deferred-workflow-audit.md`. Review the generator or its
  input instead, and report a generated file that was hand-edited.
- Frozen contract snapshots and supplements that are not modified by the pull
  request, superseded snapshots kept for provenance, and historical evidence
  that predates a later rule (for example `github.com/.../blob/...` URLs in
  frozen evidence retrieved before 2026-09-30).
- Catalogued non-command bindings (HTTP, `command-on-failure-block`) that have
  no Rust implementation. They are `unsupported` or `catalog-only` on purpose;
  see `contracts/status/stabilization-v1.yaml`.
- `Unknown` or catch-all variants that accept harness-sent values outside a
  documented set. Forward compatibility is intentional and locked in by
  `OPEN_VALUE_SET_NEGATIVES` in `crates/hookkit-conformance/src/lib.rs`.
- Deliberate stderr on a command-line argument error, written before any hook
  input is read: clap's multi-line error with exit 1 from the
  `hookkit-tool-runner` binaries (`CliError::exit`) and `codex-claude-rules`,
  the one-line usage message with exit 1 in `shared-posttool-autofix`, the
  one-line unsupported-harness message that `run_session_start_observer`
  prints for a library caller's non-built-in harness (the
  `session-start-state-agent-hook` binary's own argument errors are the
  `CliError::exit` case),
  and `forbidden-file-guard`'s one-line usage diagnostic, which fails closed
  (exit 2, or the runtime's fail-closed response when `--harness` names a
  harness).
- Prose style, typos, and Markdown formatting in `CHANGELOG.md`, `planning/`,
  audits, and ADRs, unless the text states something false about behavior.
- ADR numbering (four digits through `0012`, three digits from `013`).

## Always check

### Hook process streams

- Code reachable from a hook process (library crates, `examples/`, the
  `hookkit-tool-runner` binaries) must not write to stdout or stderr directly
  with `println!`, `print!`, `eprintln!`, `dbg!`, or `std::io::stdout()`.
  Output goes through native output types; diagnostics go through a
  `DiagnosticsSink` or `hookkit_runtime::artifacts`. The exceptions are
  `hookkit-runtime`'s own emission writer and `FailureResponse::emit`, which
  own the process streams, and argument-error stderr in binaries (see "Do not
  report").
- User-visible versus agent-visible text must go in the field the native output
  type provides for it (for example Claude `systemMessage` versus
  `additionalContext`). Exit-0 stderr is discarded or hidden by most harnesses,
  so a message routed there is lost.

### Fail-closed guards

- A guard (anything that can deny a tool call, prompt, or permission) must opt
  into `FailurePolicy::FailClosed`, must deny on analysis it cannot complete
  (too large, too deep, unresolved path, unknown cwd) unless a documented,
  configurable posture lets gaps through (`forbidden-file-guard`'s default
  `inspect_known` does; under it, a detected candidate turning gap-only is the
  bypass to report, see `crates/hookkit-shell/REVIEW.md`), and must answer a
  non-match with the native pass-through or no-op, never an explicit `allow`
  that would skip the harness's permission prompt (see
  `crates/hookkit-common/REVIEW.md` for what each harness still enforces).
- Shell commands must be analyzed with `hookkit-shell` / `hookkit-tool-access`,
  never with `split_whitespace`, regexes, or substring checks. Past bypasses:
  `cat .env;echo ok`, `apply_patch` heredocs with `*** Update File:` headers,
  `rm -rf secrets` against a `secrets/**` pattern, and relative globs after a
  `cd`.

### Contract fidelity

- Native input types must enforce every field the selected snapshot's
  `input.schema.json` requires for that event, and only those. Past misses:
  `CwdChanged` accepted a payload without `new_cwd`; a shared default made
  Codex `model` optional for every event instead of only `SessionEnd`.
- Command-environment parsing must tolerate ambient and partial variable sets
  that a parent process can leak (for example a lone `CLAUDE_PLUGIN_ROOT` or a
  partial Codex plugin alias set), yielding `None` rather than an error. When a
  change relaxes or tightens what the code accepts, the selected
  command-environment supplement must say the same thing; otherwise flag the
  disagreement.
- Values a native event supplies (`tool_use_id`, `session_id`, turn ids, `cwd`)
  must reach `RuntimeContext`; a context initializer that drops one makes every
  downstream consumer see `None`.

### MSRV and dependencies

- No let-chains (`if let ... && let ...`, stable in 1.88), and no std APIs or
  syntax stabilized after 1.85, in any workspace member including `examples/`
  and `xtask/`. CI's MSRV job only checks the published crates, so a newer
  feature in an example or `xtask` will not fail CI; report it anyway.
- New dependencies go in `[workspace.dependencies]` as caret requirements, not
  exact pins, and must have a release compatible with Rust 1.85 that the
  committed `Cargo.lock` actually selects. A change to `hookkit-tool-runner`'s
  normal (non-dev, non-build) dependency graph, including a `Cargo.lock`
  version bump of a third-party (registry or git) crate in it, needs a
  regenerated `THIRD_PARTY_LICENSES.md` (`about.hbs` lists only packages with
  a `source`, so workspace `hookkit-*` crates and their version bumps never
  appear)
  or CI fails; mention it once. A dev-dependency, or an `xtask`,
  `hookkit-conformance`, or example dependency outside that graph, does not
  touch the file.

### Tests

- Tests must be hermetic: no network, no formatter or linter from the ambient
  `PATH` (use the fake-executable pattern), no writes outside a temp dir, and
  no process-global environment mutation (`std::env::set_var` is `unsafe` in
  edition 2024; the `execute_*` APIs take an explicit `EnvironmentVariables`
  map for this reason).
- A test that needs `pkl` must use the existing skip guard so that
  `HOOKKIT_REQUIRE_PKL=1` turns the skip into a failure. A new silent skip, or
  an `#[ignore]` on a test that used to run in the required lane, is
  Important.
- A behavior fix needs a regression test that fails without it. For stream or
  exit-code behavior that means a real-process test, because only a process
  shows the bytes and status a harness observes.
- Golden or expected-output files changed in the same pull request as the code
  they check need a stated reason in the diff or description; flag goldens
  updated to match new output with no explanation.

### Documentation that must move with code

- A user-visible behavior change needs an entry under `## Unreleased` in
  `CHANGELOG.md`.
- `README.md` documents runtime behavior in detail (failure-policy table,
  diagnostics and streams, supported harnesses, runner settings, example
  behavior summary). Flag a change that makes one of those statements false.
- `docs/command-environments.md` must match the selected supplement, and
  `docs/testing.md` must match the actual test lanes and CI commands.

## Examples and repository fixtures

Review rules for `examples/` and `fixtures/` live here because Code Review
skips `REVIEW.md` files inside directories with those names.

- Examples are documentation that users copy. Hold the guard examples
  (`codex-bash-guard`, `forbidden-file-guard`) to the same fail-closed and
  shell-analysis rules as library code; a bypass in a guard example is
  Important. `codex-claude-rules` only injects context and deliberately fails
  open (usage errors exit 1, default non-blocking policy); hold it to the
  shell-analysis rules, not the fail-closed ones.
- Example binaries must handle their own command-line argument errors with a
  harness-safe exit status. Clap's default `Cli::parse()` exits 2, which
  Claude Code and Codex treat as a block: a non-guard example that uses clap
  must use `try_parse` and exit 1 (0 for `--help`/`--version`), while a guard
  example must fail closed (exit 2 with the usage diagnostic as the reason, or
  a native deny when the harness is known). A new or changed example that calls
  `Cli::parse()`, or a guard that exits 1 on a bad flag (letting every call
  through on a typo such as `--confg`), is Important.
- `README.md`'s "Run The Examples With Fixtures" commands and "Example Behavior
  Summary" bullets must stay true for the example code. Example READMEs and
  their `fixtures/` must agree with the binary's flags and output.
- Examples are `publish = false` workspace members; they still must build on
  Rust 1.85.
- Repository `fixtures/` inputs must decode with the native parsers, and
  `fixtures/golden/` outputs must equal what the typed constructors produce.
  Do not accept a golden edited by hand to make a test pass.

## Workspace-wide bookkeeping

- Adding, renaming, or removing a published crate touches lists that do not
  reference each other. Flag any left behind:
  - `Cargo.toml` `members` and `[workspace.dependencies]`;
  - the MSRV `-p` list and the `cargo package --list` loop in
    `.github/workflows/ci.yml`;
  - the `-p` list and package loop in `scripts/release-check.sh`;
  - the publish order and crate count in `RELEASE.md`;
  - `templates/hook-project/questions/dependency.yml`, the template's
    dependency macros, and the expected dependencies in
    `templates/hook-project/tests/run.py`, if generated projects use the crate;
  - the crate lists in `README.md` and the Layout section of `AGENTS.md`;
  - license attribution (`scripts/regen-licenses.sh` covers only
    `hookkit-tool-runner`'s dependency graph).
  An unpublished crate needs `publish = false` and stays out of the package
  loops, like `hookkit-conformance`.
- Version pins. `cargo xtask template-catalog check` compares the numeric
  Copier, Rust, and Pkl pins in `copier.yml`, `Cargo.toml`, CI, and the
  `copier==` pin in `templates/hook-project/tests/run.sh` (and a `cargo +`
  literal in `scripts/release-check.sh`, should one appear) against
  `templates/hook-project/catalog/compatibility.yml`, so do not report a
  numeric mismatch among those unless the check itself is changed. The check
  reads only numeric versions after fixed prefixes and needs just one
  `dtolnay/rust-toolchain@` pin anywhere in `ci.yml`, so still report a CI job
  that moves its Rust 1.85.0 toolchain to a non-numeric ref (such as `stable`,
  or a variable not read from the catalog), a `scripts/release-check.sh` that
  stops reading `rust_msrv` from the catalog (its `cargo "+$rust_msrv"` has no
  literal the check can match), or a Rust or Pkl version hard-coded outside
  those prefixes instead of read from the catalog. Nothing checks the
  `cargo-about` pin (CI versus `scripts/regen-licenses.sh`), the `uv` pin in
  CI, or version literals in `README.md`, `RELEASE.md`, and
  `templates/hook-project/tests/README.md`; report a mismatch there.

## CI workflows

`.github/workflows/` cannot be reviewed by CI itself, so a pull request that
edits it needs a careful read. Report as Important a change that removes or
weakens any of these: `HOOKKIT_REQUIRE_PKL=1` on the test step, reading the
Pkl version from the template catalog, the `git status` gate after the
contract generators, the `THIRD_PARTY_LICENSES.md` diff gate, `fetch-depth: 0`
on the template job (the pinned-revision reachability check needs it),
`--locked` on the MSRV check, `RUSTDOCFLAGS=-D warnings`, `shell: bash` on the
drift step (pipefail through `tee`), or `permissions: contents: read` on the
drift workflow. Do not report actions pinned by tag rather than SHA, or the
CI workflow having no top-level `permissions` block; both are existing
conventions.

## Where REVIEW.md files may go

Code Review skips a `REVIEW.md` inside directories named `tests`, `fixtures`,
`golden`, `snapshots`, `examples`, `vendor`, `generated`, and similar, so
rules for those live in the nearest parent's file. Also report a new
`REVIEW.md` added inside a contract snapshot, supplement, or vendor directory
(it changes a frozen manifest or fails `verify-vendor`) or under
`templates/hook-project/template/` (Copier would render it into every
generated project).
