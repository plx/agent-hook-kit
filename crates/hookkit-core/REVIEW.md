# Review instructions: hookkit-core

This crate owns identity (`HarnessId`, `BuiltinHarness`, `SnapshotId`,
`ContractId`, `EventId`, `AlignedEventKind`, `DialectLineage`), event and
harness specifications, `ProcessEmission`, `RawInvocation`, `RuntimeContext`,
`DiagnosticsSink`, `EnvironmentVariables`, `HookkitError`, and lexical path
helpers. Every other HookKit crate depends on it, so a breaking change here
ripples into every native crate, the runtime, and conformance.

## What Important means here

- **Byte exactness of `ProcessEmission`.** Empty bytes, `{}`, `null`, and text
  stay distinct; fields stay private; a stderr-only outcome
  (`command_stderr`, `command_required_stderr`) requires a non-zero exit, and
  exit-0 protocol stderr goes through `command_unchecked`.
  Typed handlers must not be able to return a raw `ProcessEmission`;
  `command_unchecked` is the deliberate escape hatch for protocol authors.
- **Identity conflation.** `EventId` is always scoped by its harness;
  `AlignedEventKind` never substitutes for an `EventId`; `DialectLineage` never
  permits falling back to a parent harness's parser; `RuntimeContext::new`
  rejects an event from another harness. Code that string-matches harness IDs,
  or expects `HarnessId::new("claude")` to equal Claude Code, is a known bug
  class: `BuiltinHarness::from_id` matches canonical names only, and only
  `FromStr` accepts the `claude` alias.
- **`HarnessSpec::encode_command`** losing its output-event check, or a
  `catalog_definitive` descriptor gaining a parser or authorizing execution.
- **`RawInvocation::parse`.** `bytes()` must stay exactly as received; lone
  surrogate escapes are replaced only in the parsed JSON view; a BOM, trailing
  data, and empty input are rejected; nesting is capped at
  `MAX_NESTING_DEPTH` (127).
- **Leakage.** `EnvironmentVariables`' `Debug` redacts values and
  `RuntimeContext`'s omits the raw payload and the sink, and a derived `Debug`
  on a wrapper calls these impls and stays redacted. But `RawInvocation`
  itself derives `Debug` and prints the bytes and parsed JSON, so a derived
  `Debug` on a type holding a `RawInvocation` or a copy of the variable values
  leaks them.
- **Inference.** `NativeContext` holds only what an adapter supplied. The
  `path` helpers must never touch the filesystem or the process environment;
  canonicalization and symlink resolution are explicit caller concerns.
- **New dependencies.** Core depends only on serde, serde_json, thiserror, and
  camino. Any new dependency edge needs a strong reason.

## Always check

- `DiagnosticsSink::record` implementations must not panic.
- `HookkitError` is `#[non_exhaustive]`. Its `Display` text ends up in the
  user-visible stderr line. A wrapper variant that prints its `#[source]` text
  must print it last, as `Io`, `InvalidJson`, `InvalidInputForEvent`, and
  `Handler` do, or leave it to the cause chain: the runtime's chain
  de-duplication skips a cause only when it is a suffix of the text rendered
  so far. Messages must not embed environment values or format payload
  content beyond identities; serde_json's own error text (which can quote an
  offending value) is already passed through by `InvalidJson` and the
  parsers.
- A new error variant must actually be constructed somewhere; dead variants
  have been removed before.
- Path helpers: watch edge cases like `expand_home("~")` returning a trailing
  separator, which was a past bug.

## Tests that must accompany a change

A change to value semantics (raw bytes, JSON view, identifiers, path
normalization) needs a property in `tests/properties.rs` or the proptest block
in `path.rs`, not only an example test.

## Do not report

`HarnessId::builtin` and `EventId::builtin` not validating; `command_unchecked`
being public; `DISABLED_DIAGNOSTICS` discarding records; the `expect` in
`normalize_utf8_path`.

## Documentation to keep in sync

The identity-types list in `README.md` ("Exact, Selected, and Aligned
Execution") and `CHANGELOG.md` BREAKING entries. The rustdoc on
`NativeContext::workspace_roots` (and the shorter summary on
`RuntimeContext::workspace_roots`, whose "For Claude Code and Codex this is
the event's current `cwd`" currently omits the empty Codex tool-event case
and should be corrected; keep both in step) describes what each harness
adapter stores (`cwd` on Claude Code and Codex
turn-scoped events, nothing on Codex `PreToolUse`/`PermissionRequest`/
`PostToolUse`, `workspacePaths` on Antigravity); a change to a native crate's
context must update it and the matching `README.md` paragraph together.
