# Review instructions

These instructions apply to every pull request. Subdirectories (each crate,
`contracts/`, `xtask/`, `templates/hook-project/`, `planning/`) add their own
`REVIEW.md` on top of this one. General project context lives in `AGENTS.md`
and `README.md`; this file only changes what a review flags and how severely.

HookKit's product is the exact bytes, stderr line, and exit status a hook
process hands to Claude Code, Codex, or Antigravity. A defect that changes
those for a real harness invocation is never cosmetic, even when the diff is
one line.

## What Important means here

Reserve 🔴 Important for findings that would, for a realistic invocation:

- change a hook's stdout bytes, protocol stderr, or exit status away from what
  the registry-selected frozen contract snapshot specifies for that harness and
  event (including adding a trailing newline, printing partial stdout before a
  failure, or emitting `{}` where empty stdout or `null` is required);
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
test organization, is 🟡 Nit at most.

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
  `contracts/status/support.md`, the implementation registry under
  `contracts/status/implementation/`, `MANIFEST.sha256` files, `Cargo.lock`,
  and Rust files emitted by `cargo xtask` generators. Review the generator or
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
- A single deliberate stderr line before exit 1 on a command-line argument
  error in a runner binary (for example `session-start-state-agent-hook`). That
  matches the runtime's one-line failure report.
- Prose style, typos, and Markdown formatting in `CHANGELOG.md`, `planning/`,
  audits, and ADRs, unless the text states something false about behavior.
- ADR numbering (four digits through `0012`, three digits from `013`).

## Always check

### Hook process streams

- Code reachable from a hook process (library crates, `examples/`, the
  `hookkit-tool-runner` binaries) must not write to stdout or stderr directly
  with `println!`, `print!`, `eprintln!`, `dbg!`, or `std::io::stdout()`.
  Output goes through native output types; diagnostics go through a
  `DiagnosticsSink` or `hookkit_runtime::artifacts`.
- User-visible versus agent-visible text must go in the field the native output
  type provides for it (for example Claude `systemMessage` versus
  `additionalContext`). Exit-0 stderr is discarded or hidden by most harnesses,
  so a message routed there is lost.

### Fail-closed guards

- A guard (anything that can deny a tool call, prompt, or permission) must opt
  into `FailurePolicy::FailClosed`, must deny on analysis it cannot complete
  (too large, too deep, unresolved path, unknown cwd), and must answer a
  non-match with the native pass-through or no-op, never an explicit `allow`
  that would bypass the user's own permission rules.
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
  committed `Cargo.lock` actually selects. A dependency change without a
  regenerated `THIRD_PARTY_LICENSES.md` will fail CI; mention it once.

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

- Examples are documentation that users copy. Hold policy examples
  (`codex-bash-guard`, `forbidden-file-guard`, `codex-claude-rules`) to the
  same fail-closed and shell-analysis rules as library code; a bypass in an
  example is Important.
- `README.md`'s "Run The Examples With Fixtures" commands and "Example Behavior
  Summary" bullets must stay true for the example code. Example READMEs and
  their `fixtures/` must agree with the binary's flags and output.
- Examples are `publish = false` workspace members; they still must build on
  Rust 1.85.
- Repository `fixtures/` inputs must decode with the native parsers, and
  `fixtures/golden/` outputs must equal what the typed constructors produce.
  Do not accept a golden edited by hand to make a test pass.

## Workspace-wide bookkeeping

- Adding, renaming, or removing a workspace crate touches several lists that do
  not reference each other: `Cargo.toml` `members` and
  `[workspace.dependencies]`, the MSRV `-p` list and the package-verification
  loop in `.github/workflows/ci.yml`, the publish order in `RELEASE.md`,
  `scripts/release-check.sh`, the Layout section of `AGENTS.md`, and the
  Workspace Layout in `README.md`. Flag any list left behind.
- Version pins that must move together: the Pkl version in
  `templates/hook-project/catalog/compatibility.yml` (CI reads it from there),
  `cargo-about` in `.github/workflows/ci.yml` and `scripts/regen-licenses.sh`,
  and the Copier version in the template catalog and `RELEASE.md`.
- `scripts/check-upstream-contract-drift.sh` must keep its exit-code contract
  (0 no drift, 1 drift or vendored mismatch, 2 discovery failure) and must
  never modify the checkout.
