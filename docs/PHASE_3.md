# Version-one dataset validation

The [four datasets](../data/README.md) use engine 0.3.0 at commit
`8a7ce03825edaac753f809a62c0ee5b7596bb9bb`. They cover every candidate
through length six and compare two instruction limits and two cell widths.

## Evidence at release

- All 77 tests passed, including checks of exports, reproducibility, cell
  arithmetic and repeated states.
- All 897,608 records across configurations matched between CSV and JSONL.
  Enumeration order, valid syntax counts and summary metrics agreed.
- Re-executing each of the 10,078 recorded cycles confirmed that the same
  control state occurred twice.
- All 33 selected programs and settings reproduced their recorded maxima.
  The 24 eight-bit cases also matched the archived interpreter.
- A [repeat run](../data/verification/phase3-reproduction.json) of the
  37,448-record dataset reproduced both compressed files and the scientific summaries.

The 4,096-step runs left four five-command programs and 88 six-command
programs at the limit. A [separate proof](RESULTS.md#termination-and-nontermination-evidence)
resolves the four shorter programs. The 88 longer cases remain open.

[Reproduce the datasets](PHASE_3_REPRODUCIBILITY.md) or [compare the results](RESULTS.md).
