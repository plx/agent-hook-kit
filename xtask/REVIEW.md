# Review instructions: xtask

`cargo xtask` validates and maintains the contract catalog
(`contracts check|report|diff|verify-vendor|upstream-sources|freeze|freeze-command-environments`)
and the Copier template catalog (`template-catalog check|sync`). Two binaries,
`generate-claude-contracts` and `generate-codex-contracts`, write snapshot
files under `contracts/`. This crate is the enforcement point for the rules in
`contracts/REVIEW.md`, so the main question for any change is: **does this
loosen a check or alter frozen output?**

## What Important means here

- **Loosening validation.** Do not weaken `FETCHABLE_CONTENT_HASHES_FROM`
  (2026-09-30), the legacy-snapshot list, validation of every historical
  snapshot on each check, `deny_unknown_fields` on catalog types, `safe_join`,
  the YAML anchor/alias/merge-key ban, the frozen-manifest recomputation, or
  stale-gap rejection. A new exception needs a stated reason tied to
  specific evidence.
- **Generators changing frozen output.** CI reruns both generators and fails
  on any change or untracked file under `contracts/`. For Codex, new wording
  for a newer snapshot goes in new constants gated by `snapshot >= Snapshot::X`;
  existing constants keep the text the frozen revisions used. For Claude Code,
  any output change needs a new `SNAPSHOT` ID. Editing a seed or constant that
  a frozen snapshot was generated from is Important even if CI happens to
  pass.
- **`FROZEN_LEDGER`.** Entries already on `main` are never edited. Every
  frozen snapshot or supplement that the registry no longer selects must have
  an entry; `contracts freeze` prints the line to add.
- **Drift-script interface.** `contracts upstream-sources` prints 11
  tab-separated columns that `scripts/check-upstream-contract-drift.sh` reads
  positionally with `IFS=$'\t' read`. Changing the column set or order
  requires changing the script in the same pull request. Absent fields must
  print `-`, never an empty string: Bash collapses consecutive tab
  delimiters, so an empty field silently shifts every later column. Keep
  `render_source_row`'s rejection of empty or whitespace-bearing fields.
- **Template sync output.** `template-catalog sync` writes
  `templates/hook-project/questions/catalog.yml` and deletes and rewrites the
  generated `fixtures/`, `src/hooks/native/`, and `src/hooks/aligned/` trees
  under `templates/hook-project/template/{{ crate_path }}/`; that is intended,
  even though the native and aligned files render to `_skip_if_exists` paths
  in `copier.yml`. A change that could delete a hand-authored template file
  outside those trees (for example `src/hooks/pre_tool/`, `state_types/`,
  `session_bootstrap`, or `mod.rs.jinja`) is Important.

## Always check

- `check_toolchain_versions` compares numeric versions after fixed prefixes
  against `templates/hook-project/catalog/compatibility.yml`: copier.yml's
  `_min_copier_version`, the `copier==` pin in
  `templates/hook-project/tests/run.sh`, `rust-version` in `Cargo.toml`, and
  every numeric `dtolnay/rust-toolchain@` pin in `.github/workflows/ci.yml`
  (at least one is required; `@stable` is skipped). A numeric Pkl download
  URL in `ci.yml` or a literal `cargo +` toolchain in
  `scripts/release-check.sh` is checked only if one appears; today both read
  the catalog, so neither is matched (see the root `REVIEW.md` "Version
  pins"). When a pin moves, this check should move with it rather than be
  relaxed.
- A new aligned family needs an `implemented_alignment_markers` entry.
- Event-scaffold contracts must be implemented command contracts with native
  input and output.
- Error messages should name the file and the rule; a check that fails with
  only a generic message makes every future refresh slower.

## Do not report

Error-string wording and refactors that leave the set of accepted inputs
unchanged; the size of `src/main.rs`.
