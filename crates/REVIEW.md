# Review instructions: library crates

These rules apply to every crate under `crates/`. Each crate also has its own
`REVIEW.md` with crate-specific invariants.

Twelve of these crates are published as one version train (see `RELEASE.md`);
`hookkit-conformance` is not published. Downstream hook authors build on the
public APIs here, and the Copier template generates code against them.

## Dependency direction (ADR 0011)

Report as Important any new dependency edge that breaks this graph:

- `hookkit-core` depends on no other HookKit crate.
- `hookkit-claude`, `hookkit-codex`, and `hookkit-antigravity` depend only on
  `hookkit-core`. They do not share code with each other, even where Codex's
  wire format descends from Claude Code's; duplicated logic across them is
  intentional.
- `hookkit-common` depends on core and the native crates.
- `hookkit-runtime` may depend on core, the native crates, and common.
  `hookkit-session-state` and `hookkit-file-activity` may only be
  dev-dependencies of the runtime.
- `hookkit-tool-access` must not depend on `hookkit-session-state`.
- `hookkit-shell` reaches the native crates only through its optional
  `claude`, `codex`, and `antigravity` features, none enabled by default. Making
  one a non-optional dependency, or a default feature, breaks its documented
  "no harness dependency by default" contract.
- A new edge between published crates must keep the staged publish order in
  `RELEASE.md` valid: every dependency must be in an earlier group than its
  dependent (for example, `hookkit-session-state` in group 2 cannot gain a
  dependency on `hookkit-common` in group 3). Nothing checks this
  automatically.
- Pkl and runner code (`hookkit-pkl-config`, `hookkit-tool-runner`) never
  become dependencies of protocol or runtime crates.

## Public API

- A public API change, or a change in the bytes, exit status, or stderr a
  public constructor produces, needs a `CHANGELOG.md` entry under
  `## Unreleased`; breaking changes go in the per-crate BREAKING list. Report
  a missing entry once per pull request.
- Public error and identity enums are `#[non_exhaustive]` (session-state's
  two-arm `EntityOperationError` is deliberately exhaustive; `SessionIdentity`
  is also exhaustive, with no recorded rationale, so adding a variant to it is
  a breaking change); a new public enum
  that a downstream crate might match on should be too. Wildcard `_ =>` arms
  over these enums inside the workspace are expected, not a smell.
- `Debug` and `Display` must not leak environment variable values or raw
  payload bytes. `EnvironmentVariables` and `RuntimeContext` redact on purpose,
  and a derived `Debug` on a wrapper still calls their impls. Watch instead for
  a type that holds the extracted values (the map from
  `From<EnvironmentVariables>`) or a `RawInvocation`, whose own derived `Debug`
  prints the payload bytes and parsed JSON. `HookkitError`'s `Display` text
  reaches a user-visible stderr line, so an error message must not embed
  environment values or format payload content beyond identities (serde_json's
  own error text, which can quote an offending value, is already passed
  through).
- No panic (`unwrap`, `expect`, indexing, `unreachable!`) reachable from hook
  input, environment, or a public constructor's arguments. An `unreachable!`
  after an explicit presence check, or an `expect` on a value the function
  just constructed, is fine.
- Rustdoc that states what a harness does (blocking, exit codes, which field
  the user sees) is part of the contract. Report rustdoc that misstates it as
  Important; several past audits found exactly this.
- Every `unsafe` block needs a `// SAFETY:` comment.
- README code samples are not doctested. When a public API used in
  `README.md` changes, check the sample by hand.

## MSRV

CI runs `cargo check --locked --all-targets` on Rust 1.85 for the published
crates, so tests and dev-dependencies must build on 1.85 too. Commonly missed
APIs: let-chains and `Cell::update` (1.88); `Vec::extract_if`,
`is_multiple_of`, and `std::io::pipe` (1.87); `Vec::pop_if` and
`get_disjoint_mut` (1.86).

## Native harness crates

Rules shared by `hookkit-claude`, `hookkit-codex`, and `hookkit-antigravity`:

- **The registry-selected snapshot is the specification.** The snapshot and
  contract IDs written in each crate must name the snapshot that
  `contracts/registry.yaml` selects; conformance fails otherwise. Behavior
  claims must cite that snapshot's `contract.yaml`, schemas, or `fixtures.yaml`.
- **Harness-sent value sets are open.** A value outside the documented set
  must parse into an `Unknown(String)`-style variant, never fail. A parse
  failure exits 1 under the default policy, which the harnesses treat as a
  non-blocking error (except Claude Code `WorktreeCreate`/`WorktreeRemove` and
  a Claude Code hook set to `"onFailure": "block"`), so a closed enum makes a
  hook fail open, or a `FailClosed` guard deny every call carrying the new
  value, on the next upstream release.
- **Input is lossless.** Unknown fields are kept in a flattened `extra` map,
  and every positive fixture must re-serialize to the same JSON. Optional
  fields need `default` and `skip_serializing_if` so that an absent field is
  never written back as `null`.
- **Required means required.** A field the snapshot's input schema requires
  for an event must be checked for that event. `Option<T>` alone accepts a
  missing key, so a "key required, value nullable" field needs an explicit
  presence check. A shared default must not make a field optional for events
  that require it.
- **Error kinds.** A schema violation of a known event is
  `InvalidInputForHint`, not `InvalidJson`; a discriminator mismatch is
  `InvalidForHint`. All three parsers report a schema violation this way (each
  crate's `deserialize_input`; Antigravity has no discriminator, so it never
  returns `InvalidForHint`); a past Codex regression surfaced a missing
  `model` as `InvalidJson`. The rustdoc on `HookkitError::InvalidForHint` in
  core predates this convention; reconcile it rather than follow it.
- **Outputs the harness would ignore are never emitted.** Empty exit-2
  stderr (blank after trimming on Codex; on Claude Code allowed beside a JSON
  blocking decision, and in `WorktreeCreate`/`WorktreeRemove` `failed`, where
  any nonzero exit is a plain failure) and Codex blank block reasons are
  `InvalidProcessEmission`, and plain text the harness would parse as JSON is
  re-routed to structured `additionalContext` (Claude Code `PreCompact`, which
  has no such field, rejects it). Prefer rejecting where a builder already
  returns `Result` (Claude Code `into_blocking_error`/`into_feedback_error`),
  while the handler can still choose another response. Constructors that
  return `Self` (Codex `block`, `PreToolUseOutput::deny`, `deny_stderr`, and
  `blocking_error`, but not `PermissionRequestOutput::deny`, whose blank
  message is a valid denial; Claude Code
  `blocking_error`) and Antigravity's `Stop` decision are checked in `emit`,
  which under the default policy exits 1 and drops the block, so their
  rustdoc must say the check happens during emission.
- **Command environments** fail only on state the harness itself would never
  produce. Partial, ambient, or empty optional variables yield `None`. The
  deliberate exceptions are Claude Code's errors on an empty value inside a
  complete `CLAUDE_PLUGIN_ROOT`/`CLAUDE_PLUGIN_DATA` pair and on
  `CLAUDE_CODE_REMOTE=true` without its session ID (see
  `crates/hookkit-claude/REVIEW.md`). When code changes what it accepts, the
  selected command-environment supplement must agree.
- **Adding an event** touches the event enum, `AnyInput`/decode, `events()`,
  `identification_descriptors()`, the crate's snapshot-contract test arrays,
  the conformance `verify!` list and case runners, the counts in
  `crates/hookkit-conformance/tests/vertical_slices.rs`, repository
  `fixtures/`, the runtime fail-closed gate tables if the event gates an
  action, the template catalog (`cargo xtask template-catalog sync`), and
  targets in `contracts/status/stabilization-v1.yaml`. Report any of these
  left behind.

Do not report: different no-op bytes per harness (Claude `{}` but empty on
`PreCompact`, Codex empty, Antigravity `{}` but `{"injectSteps":[]}` on
`PostInvocation`), JSON member order, deprecated
shims that still emit discarded fields, hard-coded contract-ID strings in
tests (they are meant to break on a refresh), or long version-pinned rustdoc
caveats.
