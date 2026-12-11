# Review instructions: hookkit-conformance

This non-published crate proves that the native crates implement the
registry-selected snapshots. `verified_descriptors()` runs the checks, and the
binary writes (or with `--check` verifies)
`contracts/status/implementation/registry.json`. Its value is entirely in what
it refuses to accept, so the main review question for any change here is:
**does this make the check weaker?**

## What Important means here

- Loosening a comparison: stdout is compared structurally for JSON including
  the trailing-newline framing, and stderr and exit code are compared byte for
  byte. Any normalization added to these comparisons needs a reason.
- Letting a negative input fixture pass. Every negative must be rejected,
  except entries in `OPEN_VALUE_SET_NEGATIVES`, which must instead be
  *accepted*. An allowlist entry must be an `enum` negative, or a `const`
  negative on a pointer other than `/hook_event_name`, and every entry must
  match a fixture in the selected snapshot. Adding an entry to make a failing
  test pass, without the native crate deliberately reading that value as
  `Unknown`, is Important.
- A descriptor's declared `conformance_cases` drifting from the cases actually
  executed by `execute_{claude,codex,antigravity}_cases`. They must be equal.
- Accepting a snapshot or contract ID that differs from the registry
  selection.
- Hand-editing `contracts/status/implementation/registry.json` instead of
  regenerating it with `cargo run -p hookkit-conformance`.

## Always check

- `tests/vertical_slices.rs` hard-codes the event and case totals. A change to
  either must be deliberate and match the selected snapshots; do not accept a
  count bumped only to make the test pass.
- `tests/environment_parity.rs` (environment names, prefixes, and
  `ENVIRONMENT_FILE_EVENTS` versus the supplement) and
  `tests/identification_parity.rs` (descriptors versus `contract.yaml`) are
  parity checks; a change should fix the side that is wrong, not relax the
  test.
- `tests/repository_fixtures.rs` maps file stems to wire names and checks the
  repository `fixtures/`: Antigravity needs exactly one input fixture per
  event; the set of golden files must equal the test's map; and each golden
  must equal the constructor's JSON stdout byte for byte after the test
  appends one trailing newline when the emission lacks it (exit 0, empty
  stderr). The golden test therefore does not pin the emission's own newline
  framing; the snapshot process cases do.
- `docs/testing.md` section 1 describes the allowlist; keep it accurate.

## Do not report

Hard-coded counts and contract IDs in tests (they are meant to break on a
refresh), and `#![deny(missing_docs)]` on an unpublished crate.
