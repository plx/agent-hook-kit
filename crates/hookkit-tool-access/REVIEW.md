# Review instructions: hookkit-tool-access

This crate turns any observable tool call (structured file tools, patches, and
shell via `hookkit-shell`) into a `ToolAccessReport`, and `resolve_targets`
materializes those targets on the filesystem within a budget. Guards decide
from `ToolAccessReport::is_complete` and `ResolvedTargets::is_complete`, so the
contract is the same as `hookkit-shell`'s: anything the crate cannot account
for must become a gap, never a silent omission.

## What Important means here

- A report or resolution that is complete while omitting a file the tool call
  can touch.
- A `match` over `hookkit-shell` evidence or tool kinds whose wildcard arm
  drops evidence instead of recording a gap (for example
  `UnsupportedShellEvidence`). When `hookkit-shell` gains a variant, check it
  is mapped explicitly; falling into the gap arm is safe but a silent drop is
  not.
- An `Unclassified` candidate without a matching gap. `may_read()` and
  `may_modify()` both exclude `Unclassified`, so consumers that filter on them
  would lose the target entirely.
- Adding a tool to `CLAUDE_FILE_FREE`, `CODEX_FILE_FREE`, or
  `ANTIGRAVITY_FILE_FREE` in `builtin.rs` without contract or documentation
  evidence that it cannot reach files. Those tools yield an empty, complete
  report. Tools that can reach files their arguments do not name
  (`write_stdin`, `read_mcp_resource`, `manage_task` `send_input`) must stay
  gaps.
- The resolver dropping targets: on budget exhaustion the current target and
  every later one must be recorded as unresolved; I/O errors and symlink
  policy must not turn a target into nothing.
- Resolving a relative glob or path whose base is not observable (for example
  after a directory change) against the workspace roots. It must stay
  unresolved. This was a real past bug.

## Always check

- **Shell patches.** Only the final stdin here-document of an
  `apply_patch` invocation is the patch; an earlier decoy here-document must
  not be parsed as the patch. Codex intercepts only the exact forms
  `apply_patch <<EOF` and `cd d && apply_patch <<EOF`; every other script
  expands the body in Bash, so a dynamic-here-document gap must be recorded.
  `CDPATH`, `cdable_vars`, or a `cd` that may be skipped must produce a
  working-directory gap.
- **Claude `PostToolUse` with a string `tool_response`.** Direct candidates
  are downgraded to conditional; do not undo this.
- **Resolver traversal.** Ignored directory names prune traversal only, never
  exact targets. `DoNotFollow` applies to a symlinked scope root, while a
  glob's literal prefix is followed as a shell would. `RetainNonexistent` is
  for pre-tool checks, where the file does not exist yet.
- **Short-circuiting.** A caller with nothing to match should not pay for a
  full budgeted walk; new resolution paths should keep `TARGET_RESOLUTION_BUDGET`
  style bounds and not walk the workspace for directory-scoped commands
  (`rg needle`) when the result cannot matter.
- **Dependency direction.** This crate must not depend on
  `hookkit-session-state`.
- **Certainty and base labels.** Mislabeling a path's base (for example
  `SessionCwd` as `InvocationCwd`) or its certainty changes what a guard
  decides; treat it as Important when a guard consumes the label.

## Tests that must accompany a change

- `tests/harness_tools.rs` loads payloads from the contract catalog's
  `fixtures.yaml` files. New tool support should be exercised through those
  real payload shapes, not invented JSON.
- `tests/analyzer.rs` and `tests/resolver.rs` use real temporary directories;
  resolver changes need a case for budget exhaustion and for symlinked roots
  when they touch those paths.
- A guard-relevant fix should also have a case in the consuming example's
  integration tests (`examples/forbidden-file-guard/tests/integration.rs`).

## Do not report

- The resolver's default ignored-directory list differing from
  `hookkit-file-activity`'s; the guard clears it anyway.
- Over-approximation (extra candidates or gaps) on uncommon forms, unless it
  makes a common benign call incomplete.

## Documentation to keep in sync

The crate README, the top-level `README.md` crate list, `CHANGELOG.md`, and
`examples/forbidden-file-guard/README.md` and `examples/codex-claude-rules/README.md`
when their observable behavior changes.
