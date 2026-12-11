# Review instructions: contracts/

This tree is the versioned protocol ledger: frozen harness snapshots under
`harnesses/<harness>/snapshots/`, command-environment supplements under
`supplements/command-environments/`, vendored Codex schemas under `vendor/`,
meta-schemas under `meta/`, and implementation status under `status/`.
`registry.yaml` selects one snapshot per harness and one supplement.

These rules also cover `harnesses/*/snapshots/**` and `vendor/**`. Do not add
a `REVIEW.md` inside a snapshot, supplement, or vendor directory: it would
change a content manifest or fail `verify-vendor`.

## What Important means here

- **Changing evidence that is frozen on `main`.** A frozen snapshot or
  supplement never changes; upstream drift needs a new snapshot or supplement
  ID. The real risk is someone "fixing" a failing check: a regenerated
  `MANIFEST.sha256`, a changed `FROZEN_LEDGER` digest in `xtask/src/main.rs`,
  or `state: frozen` flipped back to draft. Check with
  `git show origin/main:<path>` whether the file was frozen before this pull
  request.
- **Selecting a snapshot without a matching supplement.** The selected
  supplement must target every selected snapshot, so a new snapshot and its
  successor supplement are selected in `registry.yaml` together.
- **Unreproducible documentation hashes.** A `content_sha256` must not sit on
  a `https://github.com/.../blob/...` URL in a draft or in any evidence
  retrieved on or after 2026-09-30; use the
  `raw.githubusercontent.com/<owner>/<repo>/<rev>/<path>` URL.
- **Uncited hash disagreement.** When two selected sources pin one URL to
  different hashes, the later retrieval must quote the earlier full hash in
  its `limitations` after reviewing the difference.
- **Hand-edited generated status.** `status/support.md` comes from
  `cargo xtask contracts report --write` and
  `status/implementation/registry.json` from `cargo run -p hookkit-conformance`.
- **A schema, fixture, or audit that misstates the cited source.** For a new
  or draft snapshot, compare its schemas, outcomes, and fixtures with the
  evidence recorded in its `sources.yaml`, and its audit note with the schema
  diff (a past refresh's audit reported no change while its snapshot added a
  `deny_unless_prior_grant` decision and a required `PostToolUse.toolCall`,
  and it labelled a shortened `ask` reason as an `official` fixture). For a
  frozen snapshot, the recorded interpretation stands until a successor.
- **Weakened status.** Removing a stabilization target, adding a `*-stable`
  or `live-observed` claim (status validation rejects these until a
  machine-validated observation overlay exists), or deleting an
  implementation gap whose assertion still fails.

## Always check

- **Hand-authored snapshot files.** Not every snapshot file is generator
  output. Every Antigravity snapshot file except its `MANIFEST.sha256` (which
  `contracts freeze` writes; there is no Antigravity generator), Codex
  `events/pre-tool-use`, Claude Code `events/worktree-create`, and every
  `snapshot.yaml` and `sources.yaml` are written by hand. CI's
  generator-reproduction gate does not cover them, so review them line by line
  against the cited evidence; the root rule to skip generated snapshot files
  does not apply to them.
- **Empty `event_profiles` are claims.** In a command-environment supplement,
  an empty profile list asserts that the harness sets no native variables for
  that hook. It needs source evidence like any other mapping, not use as a
  placeholder to satisfy the event-coverage check when a refresh adds events.
- **Reproducibility fields.** `vendored` and `pinned-revision` sources need a
  `revision`; `content-hash-only` needs a hash; `unreproducible` needs
  non-empty `limitations`; non-legacy snapshots must classify every source.
- **`status/implementation-gaps.yaml`.** Each entry names an exact harness,
  snapshot, event, binding, and assertion (`native-input`, `native-output`,
  `binding-implemented`, or `conformance-case:<id>`), with a non-empty
  rationale and owner and a `removal_phase` from 2 to 6. Entries carry the
  snapshot ID, so they must be rewritten when the selection moves, and an
  entry whose assertion now passes must be removed.
- **YAML.** Anchors, aliases, and merge keys are forbidden in catalog YAML.
- **Offline validation.** Schema `$ref`s in event input and output schemas
  must be local `#` fragments: `contracts check` rejects any other `$ref`,
  even to a vendored file, and there is no network resolver.
- **Vendor.** Every vendored file is listed in its `MANIFEST.sha256`; no
  symlinks, duplicates, or empty manifests.
- **Refresh completeness.** A snapshot refresh follows `MAINTENANCE.md`: new
  draft, `cargo xtask contracts diff`, freeze and the `FROZEN_LEDGER` entry
  for the newly frozen snapshot (the superseded one is already listed),
  successor supplement and its ledger entry, registry selection,
  stabilization targets and gaps moved to the new contract IDs, regenerated
  `registry.json` and `support.md`, native crate and
  `OPEN_VALUE_SET_NEGATIVES` updates, template catalog sync and test counts,
  and an audit note under `planning/audits/`.
- **Counts and IDs in prose.** The "Current selection" table in
  `contracts/README.md`, the supported-harnesses table in `README.md`, and the
  counts and supplement ID in `docs/command-environments.md` must match the
  registry.

## Do not report

- Superseded snapshots, older vendored Codex revisions, and their legacy
  conventions (including `github.com` blob URLs with hashes in evidence
  retrieved before 2026-09-30, and the snapshots marked for legacy semantics
  in `xtask`). They are kept unchanged for provenance.
- `catalog-only` `command-on-failure-block` bindings and `unsupported` HTTP
  bindings; they are recorded upstream evidence, not missing work.
- Long prose in `limitations` and uncertainty notes.
- A snapshot introduced and frozen in the same pull request, then amended and
  re-frozen with an updated ledger digest before it reaches `main`. That is
  normal iteration; the immutability rule applies to what is frozen on
  `main`.
- Line-level content of `MANIFEST.sha256` and generated status files.
