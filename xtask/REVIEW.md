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
  positionally. Changing the column set or order requires changing the script
  in the same pull request.
- **Template sync output.** `template-catalog sync` writes
  `templates/hook-project/questions/catalog.yml` and deletes and rewrites the
  generated fixtures and `src/hooks/{native,aligned}` scaffolds under
  `templates/hook-project/template/{{ crate_path }}/`. A change that could
  delete a user-owned (`_skip_if_exists`) path is Important.

## Always check

- `check_toolchain_versions` cross-checks copier.yml's
  `_min_copier_version`, the `copier==` pin in the template test runner,
  `rust-version` in `Cargo.toml`, the `dtolnay/rust-toolchain@` pins and Pkl
  download in `.github/workflows/ci.yml`, and the `cargo +` toolchain in
  `scripts/release-check.sh`. When a pin moves, this check should move with
  it rather than be relaxed.
- A new aligned family needs an `implemented_alignment_markers` entry.
- Event-scaffold contracts must be implemented command contracts with native
  input and output.
- Error messages should name the file and the rule; a check that fails with
  only a generic message makes every future refresh slower.

## Do not report

Error-string wording and refactors that leave the set of accepted inputs
unchanged; the size of `src/main.rs`.
