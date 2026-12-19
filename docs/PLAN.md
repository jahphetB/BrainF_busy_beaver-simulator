# Research scope and open questions

The [published study](../paper/report.md) covers every command string of lengths
one through six. The [interactive page](https://yaphet-bashahider.vercel.app/#/bfbbn-page)
pairs the results with an 8-bit simulator. The Python engine supports bounded
searches through length seven.

## Open questions

- **Termination.** Can an argument about memory growth or another invariant
  resolve any of the 88 six-command programs still undecided after 4,096 steps?
  The [five-command proof](RESULTS.md#termination-and-nontermination-evidence)
  illustrates what additional evidence can establish.
- **Outcome definitions.** How many programs become equivalent if only output
  matters, or if trailing zero cells are ignored? The saved records allow both
  comparisons while preserving the published definition.
- **Execution rules.** Would classifications still agree across cell widths
  with different inputs, boundary rules or longer programs?
- **Search cost.** Length seven has 2,097,152 candidates. The [pilot](../benchmarks/README.md)
  and [measured export times](RESULTS.md#scope-and-limits) cover different workloads.
  Rare long runs and storage costs make extrapolation uncertain.

## Historical milestones

| Milestone | Evidence |
| --- | --- |
| [Baseline validation](PHASE_1.md) | Comparison with the archived interpreter at two instruction limits |
| [Bounded search](PHASE_2.md) | Resource accounting, streaming exports and performance measurements |
| [Version-one datasets](PHASE_3.md) | Full candidate coverage, paired experiments and nontermination evidence |
| [Research report](PHASE_4.md) | Figures, literature comparison and verification of the paper |
