# Review instructions: hookkit-common

This crate provides lossless aligned wrappers for lifecycle events that the
harnesses genuinely share: three-harness `PreToolUse`, `PostToolUse`, and
`TurnCompletion` families, Claude/Codex pair families
(`claude_codex_alignment!`), and a message vocabulary. Each arm holds the
complete native value (ADR 0006); there is no common envelope.

## What Important means here

- **Auto-approval.** `pass_through` is the neutral answer and is never
  `allow`: it emits Claude `{}`, Codex empty stdout, and Antigravity
  `{"decision":"ask"}`. `allow` is an explicit auto-approval that bypasses the
  user's permission rules. `PermissionRequestOutput::no_op`, not `allow`, is
  the neutral permission answer. Report any helper, example, or starter that
  uses `allow` where a pass-through was meant.
- **Blank reasons.** Every deny and block helper must route its reason
  through `require_reason` on every harness arm. A blank reason is ignored by
  Codex and turns a block into a pass.
- **Lossy arms.** An accessor or conversion that drops native fields, or a
  common struct that replaces a native one.
- **Changed native output shape** for any arm, including Claude
  `UserPromptSubmit` blocking with empty stdout, or Codex context text
  starting with `{` or `[` (which Codex reinterprets).
- **`rewrite`** without an explicit `RewriteApproval`, or offered on
  Antigravity, where it is unsupported.
- **Harness selection** that bypasses `select`/`select_pair`, so an unknown
  harness or the `claude` alias no longer yields `UnsupportedHarness`.

## Always check

- `workspace_roots` and `project_roots` keep their documented meanings:
  Claude's `cwd` moves with `cd` while `CLAUDE_PROJECT_DIR` is stable; Codex
  tool events have no workspace roots because their `cwd` is the command's
  directory; Antigravity's `workspacePaths` may be empty. Docs that overstate
  what is known about roots were a past problem.
- Helpers that claim a notice is delivered must match the harness: for
  example Claude discards some notices (`PostCompact` `with_system_notice` is
  a no-op there).
- A new aligned family needs a matching runtime marker, the template's
  `catalog/alignment-families.yml`, and `cargo xtask template-catalog sync`.

## Tests that must accompany a change

A new helper needs a native-shape test for every harness arm in
`src/aligned/tests.rs` (exact stdout) plus a blank-reason test; message
changes keep the proptests in `tests/properties.rs`.

## Do not report

Antigravity's pass-through being `ask` (least privilege);
`#[allow(clippy::large_enum_variant)]` on arm enums.

## Documentation to keep in sync

The module tables at the top of `src/aligned.rs`, the README "Quick Start:
Aligned `PreToolUse`" and "Quick Start: Aligned `PostToolUse`" sections, and
`CHANGELOG.md`.
