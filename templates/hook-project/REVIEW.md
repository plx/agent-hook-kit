# Review instructions: templates/hook-project

The Copier template (driven by `copier.yml` at the repository root) that
generates hook workspaces or namespaced CLI crates. `catalog/` holds the
source catalogs, `questions/` the prompts (`questions/catalog.yml` is
generated), `template/` the render tree, and `tests/` the acceptance matrix
(`run.sh` driving `run.py`). These rules also cover `tests/` and the
template's `fixtures/` directories, which cannot hold their own `REVIEW.md`.

Do not add a `REVIEW.md` under `template/`: Copier would render it into every
generated project.

## What Important means here

- **Generated code that would not compile** on Rust 1.85 or against the pinned
  HookKit revision.
- **Exit-code semantics in generated CLIs.** Generated binaries exit 1 on
  usage errors, not Clap's default 2, because every harness reads exit 2 as a
  block. Guard-only policy guards fail closed instead.
- **Permission semantics in starters.** Claude Code and Codex `PreToolUse`
  starters pass through; they must not emit `allow`, which skips the user's
  permission prompt. `xtask` has a test for this; do not weaken it.
- **Hand-edited generated files.** Files marked `@generated` (including
  `questions/catalog.yml` and the generated scaffolds under
  `template/{{ crate_path }}/`) come from `cargo xtask template-catalog sync`.
  A catalog edit without re-running sync, or a hand edit to generated output,
  is Important.
- **A bad pin.** `catalog/compatibility.yml` is the single source for
  `copier_version`, `rust_msrv`, `pkl_version`, `git_revision`, and
  `crates_io_version`. `git_revision` must be a full 40-character SHA that is
  reachable from `main` (CI checks this). A branch cannot pin its own new
  APIs: repinning happens in a follow-up change after the API merges. Pins to
  commits that later vanished from `main` after a squash were a past bug.
- **Formatting of `compatibility.yml`.** CI and `scripts/release-check.sh`
  read it with `sed`: values stay unquoted and `git_revision` stays at
  two-space indent. Reformatting it breaks CI silently.
- **Generated tests that assert on user-owned files.** Paths in
  `_skip_if_exists` belong to the user after the first render; generated
  tests must not assert their exact content.
- **Wrong repository coordinates or VCS refs.** Past bugs used the wrong
  repository owner and `--vcs-ref :current:` instead of `HEAD`.

## Always check

- `tests/run.py` hard-codes expected event counts per harness, aligned family
  counts, and the expected direct HookKit dependencies. A contract refresh or
  a new crate dependency must update them deliberately.
- A new aligned family needs `catalog/alignment-families.yml`, a runtime
  marker, and sync.
- `tests/README.md`, the "Generate A Hook Project" section of `README.md`, and
  `RELEASE.md` contain version literals that no check verifies; keep them in
  step with `compatibility.yml`.

## Do not report

- The pinned `git_revision` lagging `main` in a feature pull request; that is
  the documented release flow.
- crates.io mode being render-only until the crates are published.
- Wording in generated README copy (Nit at most).
