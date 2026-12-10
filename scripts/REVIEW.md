# Review instructions: scripts/

Maintenance scripts that CI runs partially or not at all, so a defect here is
often found only during a release or a scheduled run. Review them as code.

## check-upstream-contract-drift.sh

- Exit codes are a contract: 0 means no drift, 1 means drift or a vendored
  evidence mismatch, 2 means discovery itself failed, so a broken check never
  looks clean. A change that can turn a discovery failure into 0 or 1 is
  Important.
- It runs under `set -euo pipefail`, but Bash does not apply `set -e` inside
  command substitutions (the script sets no `inherit_errexit`), and a bare
  `set -e` exit carries the failing command's own status, often 1, which
  reads as drift. Its network, Git, and `xtask` steps therefore end in
  `|| fail` (exit 2). Report a new fallible substitution or pipeline without
  `|| fail`, and any new `|| true` or swallowed error. The one deliberate
  fallback is `|| printf 'absent'` for a path missing at upstream HEAD.
- It must never modify the checkout, and it must take every revision, URL,
  and hash from `cargo xtask contracts upstream-sources`, with no hard-coded
  URLs or hashes. It reads that command's 11 tab-separated columns
  positionally, so a column change in `xtask` must change the `read` here.
- CI runs it only on schedule and manual dispatch, never on pull requests, so
  review changes carefully.

## refresh-contract-vendor.sh

It hard-codes the newest Codex revision and the full schema file list. It
must be updated together with a new Codex snapshot; a past refresh left it on
an older revision and missed new event schemas. CI does not run it.

## regen-licenses.sh

- `CARGO_ABOUT_VERSION` must equal the `cargo-about` version pinned in
  `.github/workflows/ci.yml`; nothing checks this automatically.
- `cargo install` needs `--features cli` or it installs no binary.
- It attributes only `hookkit-tool-runner`'s dependency graph. A new crate
  whose dependencies fall outside that graph will go unattributed; flag it.
- A new license must be added to `accepted` in `about.toml`.

## release-check.sh

It mirrors CI's crate lists and is the only place the template's pinned
revision lane (`--case pinned`) runs. Keep its package lists and toolchain
in step with `.github/workflows/ci.yml` and `RELEASE.md`.
