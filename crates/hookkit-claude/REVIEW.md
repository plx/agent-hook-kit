# Review instructions: hookkit-claude

Native input and output types for the 34 Claude Code command-hook events in
the registry-selected snapshot (`contracts/harnesses/claude-code/snapshots/`;
`contracts/registry.yaml` names the selected one). The rules shared by all
native crates are in `crates/REVIEW.md`; this file adds Claude Code specifics.

## Always check

- **Snapshot identity.** `SNAPSHOT_ID` and the contract-ID literal in
  `src/protocol.rs` must name the selected snapshot.
- **Required fields per event.** Required fields are declared in each
  `event_spec!(.., [field: Kind])` in `src/catalog.rs`. A field the snapshot
  requires for that event must be listed; relaxing one needs an entry in
  `TOLERATED_MISSING_FIELDS` in `tests/snapshot_contract.rs` with a reason.
  A past miss: `CwdChanged` accepted a payload without `new_cwd`.
- **Empty, `{}`, and text are different outputs.** `no_op()` prints `{}`
  except on `PreCompact`, where it prints nothing because any JSON at exit 0
  there blocks compaction. `text_context` sends brace-delimited text as
  structured context; it decides with JavaScript trim semantics, so a change
  to trimming or detection needs the properties tests updated.
- **Exit codes and stderr.** Typed constructors emit JSON only at exit 0 or 2.
  `into_blocking_error` and `into_feedback_error` must reject an empty message
  when the response is built unless the JSON itself makes a blocking
  decision. On `Stop`, `SubagentStop`, and `TeammateIdle`,
  `into_blocking_error` must reject `continue: false`.
- **`PermissionRequest` ignores exit 2.** A deny must be JSON at exit 0, which
  is why the deprecated `blocking_error` also prints a deny.
  `with_updated_permissions` validates each entry, because one malformed
  permission update makes Claude Code drop the whole response.
- **`WorktreeCreate` and `WorktreeRemove` fail on any non-zero exit**, unlike
  every other event. `WorktreeCreate` path validation must keep rejecting line
  breaks, escape characters, and `.`/`..` segments in absolute paths.
- **`PreSkillShellCommand`** offers no allow and no rewrite; do not add one.
- **Wire spelling.** Field names must match the snapshot exactly, including
  irregular casing (a past bug misspelled `updatedMCPToolOutput`). `f64`
  fields re-serialize integral values as integers through
  `serialize_optional_js_number`.
- **`CatalogInput`** keeps `event` optional so that accessors never panic;
  an `unreachable!` in its event accessor was a past bug.
- **Command environment** (`src/environment.rs`). `CLAUDECODE` and
  `CLAUDE_CODE_CHILD_SESSION` must be exactly `1`, and
  `CLAUDE_CODE_SESSION_ID` must equal the payload's `session_id`.
  `CLAUDE_ENV_FILE` is optional and read only for the events in
  `ENVIRONMENT_FILE_EVENTS`. A lone `CLAUDE_PLUGIN_ROOT`/`CLAUDE_PLUGIN_DATA`
  half yields `plugin: None`. A malformed `CLAUDE_PID` yields `None`.
- **`RuntimeContext`.** Values the event supplies (`session_id`,
  `tool_use_id`, `cwd`, transcript path) must reach the context; dropping
  `tool_use_id` in a shared initializer was a past bug. `workspace_roots` is
  `[cwd]`, which moves with `cd`; `CLAUDE_PROJECT_DIR` is the stable root.

## Tests that must accompany a change

In `tests/snapshot_contract.rs`: a new constructor belongs in the
schema-coverage test; a process case that is not reproduced must be
classified in `undeclared_reason` or `unreproduced_output_reason`; output
negatives must be classified. Brace-text and number-serialization changes
keep the property tests.

## Do not report

- Claude Code erroring on an empty half of a *complete* plugin pair, or on
  `CLAUDE_CODE_REMOTE=true` without a session ID, while Codex and Antigravity
  return `None` in similar cases. The asymmetry is deliberate.
- `Unknown("plan")` not comparing equal to `Plan`; use `From` to normalize.
- Claude Code having no entries in `OPEN_VALUE_SET_NEGATIVES`: its input
  schemas leave enums open, so its enum negatives are all output negatives.

## Documentation to keep in sync

`README.md` "Claude Code notes" and the supported-harnesses table, the crate
docs in `src/lib.rs` (builder conventions) and the environment table at the
top of `src/environment.rs`, `docs/command-environments.md`, and
`CHANGELOG.md`.
