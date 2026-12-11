# Review instructions: planning/

Design notes, architecture decision records (`decisions/`), and contract
refresh audits (`audits/`). Nothing here ships, so review lightly: only report
what is near-certain and matters. Report at most two Nits for changes under
this directory.

## Report

- **Retroactive ADR rewrites.** Accepted ADRs are not edited into a different
  decision; a new ADR supersedes them, and only the old record's status line
  may change. Rewriting the decision or consequences of an accepted ADR is
  Important.
- **Moving or renaming cited audits.** Frozen `sources.yaml` files and README
  tables cite audit paths under `audits/`; frozen evidence cannot be updated
  to follow a rename.
- **Hand edits to `builtin-deferred-workflow-audit.md`.** It is generated
  from the builtin catalog and checked by `builtin_catalog_audit_is_current`
  in `crates/hookkit-pkl-config/tests/builtins.rs`. Regenerate it by running
  that test with `HOOKKIT_PRINT_BUILTIN_AUDIT=1` and `--nocapture` and copying
  the text between the `HOOKKIT_AUDIT_BEGIN`/`HOOKKIT_AUDIT_END` markers (the
  variable only prints; it writes nothing).
- A new audit or ADR that states something false about current behavior,
  when the claim is checkable against the code or the selected snapshot.

## Do not report

- Mixed ADR numbering (four digits through `0012`, three digits from `013`).
  The next ADR continues the three-digit sequence.
- Stale counts, "draft" wording, or references to branch-only commit SHAs in
  historical notes and audits. They are records of their time.
- Historical documents that still describe Gemini CLI or the earlier design;
  ADR 019 keeps them unchanged on purpose.
- Prose style, length, or formatting.
