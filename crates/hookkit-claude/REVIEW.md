# Review instructions: hookkit-claude

Native input and output types for the 34 Claude Code command-hook events in
the registry-selected snapshot (`contracts/harnesses/claude-code/snapshots/`;
`contracts/registry.yaml` names the selected one). The rules shared by all
native crates are in `crates/REVIEW.md`; this file adds Claude Code specifics.

## Always check

- **Snapshot identity.** `SNAPSHOT_ID` and the contract-ID literal in
  `src/protocol.rs` must name the selected snapshot.
- **Required fields per event.** Required fields are declared in each
  `event_spec!(.., ["field": Kind])` in `src/catalog.rs`, and as non-`Option`
  fields (or `required_nullable` ones, which must be present but may be
  `null`) of the typed inputs for `SessionStart`, `PostToolUse`, and
  `WorktreeCreate` (`src/protocol.rs`) and the model-switch events
  (`src/model_switch.rs`). A field the snapshot requires for that event must
  be checked. Relaxing one is the only sanctioned exception to the root
  `REVIEW.md` rule against treating a required field as optional and to
  "Required means required" in `crates/REVIEW.md`; it needs an entry with a
  reason in `TOLERATED_MISSING_FIELDS` in `tests/snapshot_contract.rs` (today
  `team_name` on `TeammateIdle` is the only entry relaxing a field the
  selected snapshot requires; the `command_source` entry covers a field the
  snapshot leaves optional). A past miss: `CwdChanged`
  accepted a payload without `new_cwd`.
- **Empty, `{}`, and text are different outputs.** `no_op()` prints `{}`
  except on `PreCompact`, where it prints nothing because Claude Code uses
  exit-0 stdout there as compaction instructions unless it blocks; emitting
  exit-0 JSON on `PreCompact` without a top-level `decision: "block"` must
  keep failing. `text_context` sends brace-delimited text as structured
  context; it decides with JavaScript trim semantics, so a change to trimming
  or detection needs the property tests updated.
- **Exit codes and stderr.** Typed constructors emit JSON only at exit 0 or 2.
  `into_blocking_error` and `into_feedback_error` must reject an empty message
  when the response is built unless the JSON itself makes a blocking
  decision. On `Stop`, `SubagentStop`, and `TeammateIdle`,
  `into_blocking_error` must reject `continue: false`.
- **Missing-file text downgrades exit 2.** On `Stop`, `SubagentStop`,
  `TaskCompleted`, `TeammateIdle`, and a plugin's `UserPromptSubmit`, Claude
  Code treats exit 2 with empty stdout as a non-blocking error when stderr
  says a file is missing (`no such file`, `can't open`, as a Rust `NotFound`
  error renders). A blocking path whose message can carry such text must keep
  a JSON block decision on stdout (`into_blocking_error`), not bare
  `blocking_error`, and rustdoc must not claim bare exit 2 always blocks
  there.
- **Universal fields.** Where an event uses the builder macros, each
  universal top-level field (`continue`, `stopReason`, `systemMessage`,
  `terminalSequence`, `suppressOutput`) is an active `universal_builders!`
  entry or a `#[deprecated]` `discarded_builders!` entry; `continue` and
  `terminalSequence` also have event-specific variants. Some events fall
  outside the two lists: `SessionStart` and `PostToolUse` hand-write all five
  in `src/protocol.rs`, `PreSkillShellCommand` hand-writes
  `with_system_message`, the `system_message_constructor!` events take
  `systemMessage` from that macro, the model-switch events have no
  `suppressOutput` builder at all, and `WorktreeCreate` has no universal
  builders. Either
  way, a builder for a field the snapshot says Claude Code discards on that
  event must be `#[deprecated]`. On a refresh, move fields between the lists
  rather than adding ad-hoc `with_*` methods.
- **`PermissionRequest` ignores exit 2.** A deny must be a JSON
  `behavior: "deny"` decision, which Claude Code applies on every exit code;
  this is why the deprecated `blocking_error` also prints a deny.
  `with_updated_permissions` validates each entry, because one malformed
  permission update makes Claude Code drop the whole response.
- **`WorktreeCreate` and `WorktreeRemove` fail on any non-zero exit**, unlike
  every other event. `WorktreeCreate` path validation must keep rejecting line
  breaks, escape characters, and `.`/`..` segments in absolute paths.
- **`PreSkillShellCommand`** offers no allow and no rewrite; do not add one.
- **Wire spelling.** Field names must match the snapshot exactly, including
  irregular casing (a past bug misspelled `updatedMCPToolOutput`). `f64`
  fields re-serialize integral values as integers through
  `serialize_js_number` (`serialize_optional_js_number` for `Option<f64>`).
- **`CatalogInput`** keeps `event` optional so that accessors never panic;
  an `unreachable!` in its event accessor was a past bug.
- **Command environment** (`src/environment.rs`). `CLAUDECODE` and
  `CLAUDE_CODE_CHILD_SESSION` must be exactly `1`, and
  `CLAUDE_CODE_SESSION_ID` must equal the payload's `session_id`.
  `CLAUDE_ENV_FILE` is optional and read only for the events in
  `ENVIRONMENT_FILE_EVENTS`. A lone `CLAUDE_PLUGIN_ROOT`/`CLAUDE_PLUGIN_DATA`
  half yields `plugin: None`. A malformed `CLAUDE_PID` yields `None`.
- **Context.** Values the event supplies (`session_id`, `tool_use_id`, `cwd`,
  transcript path) must reach the `NativeContext` that `context()` builds;
  dropping `tool_use_id` in a shared initializer was a past bug. On
  `PreSkillShellCommand` the `tool_use_id` names no tool call, so
  `tool_call_id` stays `None` there on purpose. `workspace_roots` is `[cwd]`,
  which moves with `cd`; `CLAUDE_PROJECT_DIR` is the stable root.

## Tests that must accompany a change

In `tests/snapshot_contract.rs`: a new constructor belongs in
`every_typed_output_constructor_satisfies_the_output_schema`; an undeclared
process case must be classified in `undeclared_reason`, and an output fixture
no typed constructor reproduces in `unreproduced_output_reason`; output
negatives must be classified. Brace-text changes keep the property tests in
`tests/properties.rs`; number changes keep
`integral_numbers_serialize_with_the_javascript_spelling` in `src/values.rs`
and the fixture round-trip in `check_inputs`.

## Do not report

- Claude Code erroring on an empty half of a *complete* plugin pair, or on
  `CLAUDE_CODE_REMOTE=true` without a session ID, while Codex and Antigravity
  return `None` in similar cases. The asymmetry is deliberate.
- `Unknown("plan")` not comparing equal to `Plan`; use `From` to normalize.
- Claude Code having no entries in `OPEN_VALUE_SET_NEGATIVES`: the selected
  snapshot's input fixtures have no enum or non-discriminator `const`
  negatives (only missing-field, wrong-type, and wrong-discriminator ones).

## Documentation to keep in sync

`README.md` "Claude Code notes" and the supported-harnesses table, the crate
docs in `src/lib.rs` (builder conventions) and the environment table at the
top of `src/environment.rs`, `docs/command-environments.md`, and
`CHANGELOG.md`.
