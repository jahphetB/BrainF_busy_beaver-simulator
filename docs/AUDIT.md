# Interpreting the original four-command experiment

## Scope and provenance

The [original program and README](../data/historical/) come from commit
`c86e07947ca2975375d199ae23cc18daa7f49122`. They preserve the original
implementation and interpretation. `baseline.json` is derived from that code by
`scripts/capture_legacy_baseline.py`, independently of the refactored engine.
Its record hashes cover every valid program's status, steps, output, pointer,
and tape at both budgets. The source hash uses LF-normalized bytes so Git's
checkout line-ending conversion does not change source identity.

## Reproduced results

| Quantity | Historical budget 100 | Extended budget 512 |
| --- | ---: | ---: |
| All strings | 4096 | 4096 |
| Valid / invalid | 1514 / 2582 | 1514 / 2582 |
| Halted | 1482 | 1484 |
| Repeated-state nontermination | 30 | 30 |
| Unresolved | 2 | 0 |
| Distinct halted outcomes | 228 | 228 |
| Duplicate halted programs | 1254 | 1256 |
| Maximum observed halting steps | 4 | 512 |

The historical counts are correct for their execution budget. The two unresolved
programs, `+[+]` and `-[-]`, halt at 512 steps under the documented semantics.
Their final outcome already existed, so the number of distinct outcomes stays
228. The [arithmetic derivation](SEMANTICS.md#independent-512-step-check) explains the exact step count.
Complete classification at length four supports a model-specific finite-search
maximum of 512, conditional on interpreter/enumeration correctness. It is not
a classical Busy Beaver value or a result about other semantics or lengths.

## Scientific corrections

- A timeout proves neither termination nor nontermination. Repeated complete
  control states do prove nontermination for fixed input. Accumulating output
  need not be in that state because it does not affect control.
- "Shortest witness" means shortest among evaluated halting witnesses. With
  only length-four programs this comparison is trivial. It cannot establish
  globally shortest programs or exact Kolmogorov complexity.
- For plain complexity `C_U(x)`, a fixed decoder can interpret three bits per
  command, execute a halting program, and serialize its complete outcome.
  Consequently `C_U(x) <= 3n + c_U`. The fixed interpreter/serialization constant
  is essential. The observed raw code size is not the total universal-machine
  description size. Prefix complexity needs self-delimiting length information
  (or a known fixed length), not an unexplained `3n + constant` across all n.
- `-log2(group_size / halted_count)` is empirical surprisal conditional on this
  finite search and cutoff. It is not an estimator justified by the universal
  coding theorem and is not a measured Kolmogorov complexity.
- There are `2^k - 1` binary strings shorter than k bits. Among D distinct
  outcomes, at least `max(0, D - (2^k - 1))` require descriptions of at least k
  bits under any fixed binary description machine. With D=228 and k=7, this
  gives 101 outcomes. It does not identify those outcomes. `log2(228)` is about
  7.83. The integer threshold is a separate counting statement.
- Allocated trailing zeros are part of the original outcome definition. This
  captures some visitation history as well as memory values. Output bytes and
  tape values are different objects and must not be combined into output size.

## How the comparison works

The maintained interpreter validates syntax and builds a bracket map before
execution. Tracing uses the same instructions as ordinary execution. Byte
input and output make the unit of measurement explicit. The original grouping
string encoded the final numeric fields at the right, and no collision was
demonstrated. Tuple keys make equality explicit and retain trailing zeros.

Both implementations share a design, so their agreement cannot rule out a
shared error. [Hand-derived cases and arithmetic checks](REPRODUCIBILITY.md)
provide additional evidence. Keeping complete tape snapshots for programs with
loops can still be expensive. The [experiment guide](EXPERIMENTS.md) explains
how state history is bounded.

## Background references

- [Brainfuck reference](https://brainfuck.org/brainfuck.html), Daniel B. Cristofani.
- Marcus Hutter, [Algorithmic complexity](https://www.hutter1.net/ai/kolmo.pdf)
  (Scholarpedia, 2008, doi:10.4249/scholarpedia.2573), explains how plain and
  prefix complexity differ and why the choice of reference machine matters.

See the [literature comparison](../paper/LITERATURE_AUDIT.md) for related searches and their different execution rules.
