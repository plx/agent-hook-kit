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

- **Generated code that would not compile** on Rust 1.85 or against this
  checkout's crates, or against a pinned HookKit revision that already
  includes every API it uses. A feature pull request that adds or changes an
  API the template uses fails the pinned lane (`tests/run.sh --case pinned`)
  until the follow-up repin; that is expected (see `RELEASE.md`).
- **Exit-code semantics in generated CLIs.** Generated binaries exit 1 on
  usage errors, not Clap's default 2, because Claude Code and Codex read exit
  2 as a block (Antigravity documents no exit codes and fails open on a
  non-zero exit). Guard-only policy guards (`policy_guard` whose only aligned
  family is `pre_tool`) fail closed instead: exit 2, or a JSON deny on
  Antigravity. A policy guard that also serves other families exits 1 on
  purpose, because exit 2 would also erase prompts or keep a session from
  stopping.
- **Permission semantics in starters.** Claude Code and Codex `PreToolUse`
  starters pass through; they must not emit `allow`, which skips Claude
  Code's permission prompt and, without `updatedInput`, fails the hook run on
  Codex. `xtask` has a test for this; do not weaken it. An Antigravity
  `PreToolUse` starter answers "no objection" with `ask`, never `allow`
  (builds that predate its redefinition auto-approve on it) or
  `auto_approve`. The `xtask` test excludes Antigravity, so the Antigravity
  starter check in `assert_render` in `tests/run.py` (which requires
  `PreToolUseOutput::ask()` and rejects `allow` and `auto_approve`) is what
  guards this; do not weaken it either.
- **Breaking user-owned seams.** Paths in `_skip_if_exists`
  (`src/hooks/{pre_tool,native,aligned,state_types}/*.rs`,
  `session_bootstrap.rs`, `config/**`) belong to the user after the first
  render and are never rewritten by `copier update` or `recopy`. A
  `src/scaffold/` change that calls a seam with a new signature, or expects a
  new item in a user-owned file, compiles in fresh renders but breaks every
  existing project on update.
- **Hand-edited generated files.** `cargo xtask template-catalog sync`
  generates `questions/catalog.yml` and the handler stubs under
  `template/{{ crate_path }}/src/hooks/{native,aligned}/` (marked
  `@generated`; the hand-written `src/scaffold/` templates are not), plus the
  unmarked JSON fixtures under `template/{{ crate_path }}/fixtures/`. A
  catalog edit without re-running sync, or a hand edit to generated output, is
  Important.
- **A bad pin.** `catalog/compatibility.yml` is the single source for
  `copier_version`, `rust_msrv`, `pkl_version`, `git_revision`, and
  `crates_io_version`. `git_revision` must be a full 40-character SHA that is
  reachable from `main` (CI checks this). A branch cannot pin its own new
  APIs: repinning happens in a follow-up change after the API merges. Pins to
  commits that later vanished from `main` after a squash were a past bug.
- **Formatting of `compatibility.yml`.** CI and `scripts/release-check.sh`
  read it with `sed`: values stay unquoted and `git_revision` stays at
  two-space indent. Reformatting it breaks those readers, and CI then fails
  with an indirect error (a bare `test -n`, a failed Pkl download, or a
  misleading "not reachable from main") instead of one that names the format.
- **Generated tests that assert on user-owned files.** Generated tests must
  not assert the exact content of `_skip_if_exists` paths.
- **Wrong repository coordinates or VCS refs.** Past bugs used the wrong
  repository owner and `--vcs-ref :current:` instead of `HEAD`.

## Always check

- `tests/run.py` hard-codes expected event counts per harness, aligned family
  counts, and the expected direct HookKit dependencies. A contract refresh or
  a new crate dependency must update them deliberately.
- A new aligned family needs `catalog/alignment-families.yml`, a runtime
  marker, and sync.
- `tests/README.md`, `README.md` ("What This Repository Provides",
  "Prerequisites", "Generate A Hook Project", and "Build And Test"), and
  `RELEASE.md` contain version literals that no check verifies; keep them in
  step with `compatibility.yml`.

## Do not report

- The pinned `git_revision` lagging `main` in a feature pull request; that is
  the documented release flow.
- crates.io mode being render-only until the crates are published.
- Wording in generated README copy (Nit at most).
