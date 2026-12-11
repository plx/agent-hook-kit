# Review instructions: hookkit-pkl-config

Evaluates runner configuration with the external `pkl` binary
(`pkl eval --format json`), embeds `Config.pkl` and the builtin tool catalog
under `src/builtins/tools/`, discovers configuration files, merges layers
field by field, and validates the catalog. The runners in
`hookkit-tool-runner` decide what to run, and when to block a Stop, from what
this crate returns.

## What Important means here

- **Discovery or merge precedence changes.** Discovery order is home, then
  the project chain, then the local chain, each from root to leaf. The home
  file is only the home layer; the project root is the deepest project or
  local configuration directory and never `$HOME`. Past bugs: the home config
  evaluated twice so `$HOME` became the project root, and an outer
  `.local.pkl` replacing an inner project's root.
- **A Pkl default on a settings field.** Every `Settings`, `FileActivity`,
  and `DeferredReporting` field in `Config.pkl` is nullable with no Pkl
  default, and the defaults live in Rust (the `Default` impls in `schema.rs`,
  which each patch's `apply_to` overlays). A Pkl default silently breaks
  layering, because a later layer can no longer inherit an earlier one's
  value.
- **An incomplete new setting.** A new setting needs a nullable Pkl field, the
  `Option` in the patch type, `apply_to`, the Rust default, and documentation.
  A new nested settings object needs its own `*Patch` type with per-field
  `Option`s and a nested `apply_to`, as `FileActivitySettingsPatch` and
  `DeferredReportingPatch` have, not `Option<FullStruct>` in `SettingsPatch`:
  replacing the whole object was a past bug where a later layer that set one
  `fileActivity` field reset the others.
- **Evaluation safety.** One `pkl` process evaluates all layers in an
  exclusively created 0700 staging directory; it runs with null stdin, a 60
  second timeout, and both pipes drained concurrently. A predictable or shared
  staging directory, a missing timeout, or sequential pipe reads (deadlock on
  a full pipe) are Important. Error text for discovered and explicit files
  must name the user's real files, `<hookkit embedded builtins>`, or
  `<hookkit layer aggregator>`, never deleted temp paths (in-memory sources
  report their staged path by design).
- **Reclassifying a `PklConfigError` variant.** The turn-completion runner's
  environment-failure classification decides which configuration errors block
  a Stop, so adding or moving a variant changes that behavior.
- **A builtin "check" that writes files.** The catalog validator enforces
  unique ids; that each enabled workflow has a read-only check
  (`writes = "none"`) and each legacy-phase tool a read-only verifier phase,
  unless a mutating-only tool carries a non-empty `unverifiedRemedyFallback`
  (the shipped catalog has none; treat a new one as Important); that mutators
  declare what they write; and that exit-code lists do not overlap and
  `clean` is non-empty. Do not weaken it.
- **Wrong tool semantics in a builtin.** Read the tool's documented exit codes
  and output channels. Past bugs: `jq -e` flagging every valid file, `jq`
  parsing several files as one stream, `=======` heading underlines tripping
  `check-merge-conflict`, and `gofmt` reporting dirty files on stdout with
  exit 0. A deferred workflow's `files.include` must cover every file whose
  edit can make the check fail (a past bug: `gomod-tidy` triggered only on
  `go.mod`/`go.sum`, not on `.go` edits that change imports).

## Always check

- Tool entries are replaced whole by id, and `run` is replaced only when
  non-empty. The merge applies `resetAll`, `reset`, `resetTools`, and
  `resetDeferredReporting` before the settings patch.
- `Builtins.pkl` is a placeholder; the aggregator is regenerated from
  `tools/`, with snake_case file names becoming camelCase properties. Adding a
  builtin means adding `tools/<snake>.pkl` exporting `spec: Config.ToolSpec`,
  not editing `Builtins.pkl`.
- The Pkl version is pinned in
  `templates/hook-project/catalog/compatibility.yml`; Pkl features newer than
  that pin will fail in CI and for users.

## Tests that must accompany a change

- Pkl-dependent test files must copy the existing `require_pkl!` gate, which
  refuses to skip when `HOOKKIT_REQUIRE_PKL` is set. A bare early return when
  `pkl` is missing is Important: it silently drops coverage in CI.
- Adding or changing a builtin requires regenerating
  `planning/builtin-deferred-workflow-audit.md` (run
  `builtin_catalog_audit_is_current` with `HOOKKIT_PRINT_BUILTIN_AUDIT=1` and
  `--nocapture`), updating the builtin count in `README.md` "Bundled
  builtins", and a fake-executable orchestration case for any new command
  shape. Real-tool fixtures are optional, and their goldens are blessed only
  with pinned tool versions.

## Do not report

- `../` imports being unsupported (siblings are symlinked into staging).
- The legacy `merge`/`merge_chain` functions overwriting settings wholesale;
  the runtime uses `merge_patch_chain`.
- A later layer being unable to clear `diagnosticsDirectory`.
- No `deny_unknown_fields`; Pkl's typing catches typos.
- Disabled draft builtins being skipped by validation.
- `yq.pkl` using `sh -c` with file paths passed as positional arguments; that
  is not shell injection.

## Documentation to keep in sync

`Config.pkl` doc comments (they state the defaults), the `README.md` sections
"Configuration discovery", "Bundled builtins", "Example project config", and
"Settings reference", `crates/hookkit-tool-runner/RUNNER_DESIGN.md`
("Configuration"), and the generated builtin audit in `planning/`.
