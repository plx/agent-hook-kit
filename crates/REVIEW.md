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
- Pkl and runner code (`hookkit-pkl-config`, `hookkit-tool-runner`) never
  become dependencies of protocol or runtime crates.

## Public API

- A public API change, or a change in the bytes, exit status, or stderr a
  public constructor produces, needs a `CHANGELOG.md` entry under
  `## Unreleased`; breaking changes go in the per-crate BREAKING list. Report
  a missing entry once per pull request.
- Public error and identity enums are `#[non_exhaustive]`; a new public enum
  that a downstream crate might match on should be too. Wildcard `_ =>` arms
  over these enums inside the workspace are expected, not a smell.
- `Debug` and `Display` must not leak environment variable values or raw
  payload bytes. `EnvironmentVariables` and `RuntimeContext` redact on purpose;
  a new type that wraps them must not undo that with a derived `Debug`.
  `HookkitError`'s `Display` text reaches a user-visible stderr line, so an
  error message must not embed payload or environment values.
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
  failure exits 1, which every harness treats as a non-blocking error, so a
  closed enum makes a guard fail open on the next upstream release.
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
  `InvalidForHint`. The runtime's failure lowering depends on the difference.
- **Outputs the harness would ignore are rejected when the response is
  built**, not at emission: blank block reasons, empty exit-2 stderr, text
  that the harness would reinterpret as JSON. Rejecting at emission exits 1
  and silently drops the block.
- **Command environments** fail only on state the harness itself would never
  produce. Partial, empty, or ambient optional variables yield `None`. When
  code changes what it accepts, the selected command-environment supplement
  must agree.
- **Adding an event** touches the event enum, `AnyInput`/decode, `events()`,
  `identification_descriptors()`, the crate's snapshot-contract test arrays,
  the conformance `verify!` list and case runners, the counts in
  `crates/hookkit-conformance/tests/vertical_slices.rs`, repository
  `fixtures/`, the runtime fail-closed gate tables if the event gates an
  action, the template catalog (`cargo xtask template-catalog sync`), and
  targets in `contracts/status/stabilization-v1.yaml`. Report any of these
  left behind.

Do not report: different no-op bytes per harness (Claude `{}` but empty on
`PreCompact`, Codex empty, Antigravity `{}`), JSON member order, deprecated
shims that still emit discarded fields, hard-coded contract-ID strings in
tests (they are meant to break on a refresh), or long version-pinned rustdoc
caveats.
