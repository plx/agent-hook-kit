# Review instructions: hookkit-shell

This crate produces file-access evidence for native shell tool calls. It is
not a sandbox, and its consumers (`forbidden-file-guard`, `codex-bash-guard`,
`hookkit-tool-access`, the file-activity observer) make policy decisions from
what it reports. The governing rule, stated at the top of
`tests/adversarial.rs`, is: **a complete report that omits a file the shell
may touch is a bypass.** Anything the analysis cannot model must surface as a
typed gap in `FileAccessReport::unresolved` or as a `Partial`/`Unavailable`
`BashAnalysisOutcome`, never as silence.

## What Important means here

- A change that lets `FileAccessReport::is_fully_resolved` return `true` while
  omitting a file Bash would read, write, or delete for that command.
- Removing, narrowing, or short-circuiting a gap emission: dynamic command
  names, unknown commands, unknown or dynamic options, unknown wrapper options,
  exhausting `MAX_WRAPPER_DEPTH`, `Partial`/`Unavailable` analysis, dialect
  gaps, and `WorkingDirectoryMayHaveChanged` (base
  `UnknownAfterDirectoryChange`) after `cd`/`pushd`/`popd`.
- A previously detected candidate turning into gap-only. Under the guard's
  `inspect_known` posture gaps are let through, so this is a bypass even
  though a gap exists.
- Treating a new command, interpreter, wrapper, or pager as file-free or as
  fully understood without evidence of its option grammar.
- Breaking the cost bounds: work that is unbounded or quadratic in input size,
  a new per-node rescan of the source, re-parsed substitutions not charged
  against the same `BashAnalyzerLimits`, or recursion where the existing code
  iterates (`&&`/`||` chains are walked iteratively on purpose).
- Any filesystem access, canonicalization, or glob expansion in this crate.
  Path handling is lexical through `hookkit_core::normalize_utf8_path`;
  materialization belongs to `hookkit-tool-access`.

False positives (extra candidates or gaps on uncommon forms) are 🟡 Nit by
design, unless they break `benign_commands_remain_fully_resolved` or affect a
common benign command.

## Always check

- **Option tables are closed-world.** An option the table does not recognize
  must produce a gap, not "skip and continue". Watch for GNU versus BSD
  option-order differences and for options that change which positionals are
  paths (`grep`/`rg` `-e`/`-f`, `sed` `r`/`w`/`e` commands, `find -exec`).
- **Command-name matching.** Bundled semantics, wrapper unwrapping, and `cd`
  detection select a command by exact name or by the basename of a path in a
  standard system binary directory (`builtin_command_name`,
  `SYSTEM_BIN_DIRECTORIES`). Widening this to any basename would let a
  workspace script (`./cat`, `scripts/rm`) inherit a builtin's semantics,
  including file-free `echo`/`test`, instead of an unknown-command gap. Ask
  for a file-access negative test when this logic changes: file-access
  inference tests only the positive `/usr/bin/cat .env`, and the one negative
  case (`./cat .env` staying `InspectionSummary::Unknown`) is
  `executable_names_match_file_access_normalization` in `summary.rs`.
- **Follow Bash, not the tree-sitter grammar.** Where the grammar's tree shape
  differs from what Bash executes, the analysis must follow Bash (the README
  lists the known cases). A form that cannot be modeled exactly must become
  `Partial` with `UnparsedCommandSubstitution`, `HereDocumentBoundary`, or
  `ReevaluatedText`.
- **Redirections everywhere.** Redirects attached to compound statements,
  subshells, `if`/loops/`case`, declarations, functions, bare redirects
  (`>out`), and `$(< f)` must all reach the file-access analyzer, not only
  redirects on simple commands. This was a real past miss.
- **Directory-changing commands.** After any `cd`/`pushd`/`popd`, resolution
  is withheld (`resolved: None`, base `UnknownAfterDirectoryChange`). A `cd`
  inside a loop or function body taints from the start of the outermost
  enclosing loop or function. Detection (`earliest_directory_change`) runs the
  same wrapper unwrapping and name matching as the semantics table, so a
  `cd` reached through `builtin`, `command`, `exec`, `sudo`, or `/usr/bin/cd`
  must still taint later relative paths; `builtin cd` was a past miss. Do not
  narrow any of this to "only later commands".
- **Copy, move, and link destinations.** Any `cp`/`install`/`mv`/`ln`
  destination may be an existing directory that receives the sources, so it
  is always `ExactOrDescendants` (never `Exact` or `Descendants`), even with
  one source. `mv` sources and recursive or archive (`-r`/`-R`/`-a`) `cp`
  sources are `ExactOrDescendants` too.
- **Exact adapters.** Adapters in `adapters.rs` must not guess tool-name
  aliases (`shell`, `exec_command`) or turn a relative tool-input cwd into
  `cwd`; Codex adapters report `UnverifiedFallback` on purpose.
- **Literal-operand fallback adds, never replaces.** It may add `Heuristic`
  candidates but must keep the original gap, and it stays `Disabled` by
  default.
- **Limits.** Changes to defaults in `BashAnalyzerLimits`, the brace-expansion
  caps (`MAX_BRACE_WORDS`, `MAX_BRACE_WORD_CHARS`, `MAX_BRACE_DEPTH`), or
  `MAX_WRAPPER_DEPTH` must keep overflow marking the result incomplete or the
  word dynamic. A `BashAnalyzerLimits` default change must also update the
  default-limits sentence in the README's "Analysis boundary" section.

## Tests that must accompany a change

- Every bypass fix or new modeled construct needs a `Case` in `CASES` in
  `tests/adversarial.rs`, tagged with its `finding`, with `Covers(..)` or
  `Gap` expectations. Flag a bypass fix without one as Important.
- If the command is safe to run in a scratch directory, it should also be in
  `EXECUTABLE` so the differential lane checks it against real Bash. CI does
  not run that lane (`HOOKKIT_SHELL_DIFFERENTIAL=1 cargo test -p hookkit-shell
  --test adversarial`), so for a change to analysis semantics ask whether it
  was run. Missing `EXECUTABLE` registration alone is a Nit.
- Precision changes must keep `benign_commands_remain_fully_resolved` green:
  exact candidates and no gaps for ordinary commands.
- Changes to bounds need a test that adversarial input stays within them.

## Do not report

These are deliberate and documented:

- Gaps for unknown commands such as `git`, pagers classified as indirect
  evaluation, `{,}` treated as dynamic, zsh-reading gaps under the `Unknown`
  dialect, and withholding resolution after any `cd`, even inside a subshell.
- `echo`, `printf`, `test`, and `[` being file-free, including stat-only
  `[ -f x ]`.
- `apply_patch` handled with no shell candidates; `hookkit-tool-access` parses
  the patch body.
- Lexical `..` collapse that ignores symlinks, and `for_call` not carrying
  `cwd_origin` (both documented).
- Heuristic `dest/basename(src)` candidates.
- The documented false negative where `ReevaluatedText` misses arithmetic on
  values known only at run time.

## Documentation to keep in sync

The crate README (file-access rules, adapter table, the default limits in
"Analysis boundary", the list of grammar-versus-Bash differences),
`docs/testing.md` (adversarial corpus and differential lane), and
`CHANGELOG.md` (security and correctness fixes; mark breaking API changes).
