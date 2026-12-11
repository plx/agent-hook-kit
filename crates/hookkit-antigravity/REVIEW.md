# Review instructions: hookkit-antigravity

Native input and output types for the 6 Antigravity command-hook events in the
registry-selected snapshot (`contracts/harnesses/antigravity/snapshots/`). The
rules shared by all native crates are in `crates/REVIEW.md`; this file adds
Antigravity specifics.

## Always check

- **Snapshot identity.** `SNAPSHOT` in `src/lib.rs` and the per-event
  `CONTRACT` literals must all name the selected snapshot. There is one
  literal per event, so a refresh that misses one fails conformance.
- **Casing.** Wire fields are camelCase. The exception is `Stop`'s
  `continuation_active`, which is snake_case on the wire and is also read from
  `extra.continuationActive`; do not "fix" either spelling.
- **Tolerated shapes.** `workspacePaths` may be empty. `PostToolUse.toolCall`
  is optional. `toolCall.args` may be absent or `null` and reads as an empty
  map, while `ArgsForm` preserves the original form for lossless
  re-serialization. `toolCall.id` is kept as raw JSON. An empty `error` means
  success. Tightening any of these makes a real payload fail to parse, which
  Antigravity logs and ignores (fail open).
- **Every typed output exits 0.** Antigravity ignores non-zero exits, so a
  block must be expressed in JSON. A new output path that relies on exit 2 is
  Important.
- **`PreInvocation` blocks only with `terminationBehavior: "terminate"`.** An
  `errorMessage` inject step alone marks the turn errored but does not stop
  execution, so a blocking path must pair the two, as
  `PreInvocationOutput::block` does. `PreInvocationTermination` deliberately
  has no `force_continue` (the reference documents it only for
  `PostInvocation`'s `TerminationBehavior`); do not merge the two enums.
- **Emission.** Duplicate `permissionOverrides` are removed rather than
  rejected. `Stop` rejects an empty decision and near-misses of `continue`
  such as `"Continue"`.
- **Identification.** Every event except `Stop` is shape-ambiguous, and
  `SessionStart` overlaps all five others, `Stop` included. The five
  shape-ambiguous events need an explicit hint; `Stop` alone still resolves
  by sound shape despite that overlap. Antigravity has no
  discriminator: the release-note `hookEventName` is kept verbatim but must
  never select or contradict an event.

## Do not report

- `allow()` still emitting `"allow"`, which Antigravity now treats as a
  pass-through; aligned code uses `ask` on purpose.
- The `failure` process case being deliberately undeclared.
- All event logic living in a single `src/lib.rs` (only the command
  environment is in `src/environment.rs`).
- `PostInvocation`'s no-op emitting `{"injectSteps":[]}` rather than `{}`.

## Documentation to keep in sync

`README.md` "Antigravity notes" and the supported-harnesses table,
`docs/command-environments.md`, and `CHANGELOG.md`.
