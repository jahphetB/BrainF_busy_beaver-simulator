# How program length, step limits and memory affect the results

At six commands, increasing the step limit from 512 to 4,096 raised the longest
observed halting run from **512 to 1,026 steps**. The largest output rose from
**6 to 510 bytes**. Since 88 programs still reached the higher limit, the
six-command results are lower bounds on what halting programs can achieve.

## Reading the tables

The study examines every string of one to six commands from Brainfuck’s eight-command alphabet.
Each program starts with empty input. The [default model](SEMANTICS.md)
(`legacy-u8-right-v1`) uses 8-bit cells that wrap from 255 to zero. The tape
grows to the right, the pointer stops at the left edge and reads at end of
input return zero. The comparison model (`u4-right-v1`) uses 4-bit cells.

- **T**, **O** and **M** give the largest observed step count, output in bytes
  and number of cells visited, respectively, among programs that halted.
- **D** counts distinct combinations of output, final pointer and full allocated
  tape, including trailing zeros.
- **U** counts valid programs stopped by a limit during execution. Only the step
  limit was reached in these runs. Separate proofs below explain four of the cases.
- **Candidates** includes invalid strings. The [complete counts](../data/analysis/v1/summary.csv)
  list syntax errors separately from halted programs, cycles and U.

## Primary experiment: 512 instructions

| Length | Candidates | Halted | Proven cycles | At limit (U) | T | O | M | D |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 8 | 6 | 0 | 0 | 1 | 1 | 2 | 5 |
| 2 | 64 | 37 | 0 | 0 | 2 | 2 | 3 | 19 |
| 3 | 512 | 232 | 2 | 0 | 3 | 3 | 4 | 67 |
| 4 | 4096 | 1484 | 30 | 0 | 512 | 4 | 5 | 228 |
| 5 | 32768 | 9638 | 322 | 36 | 511 | 5 | 6 | 760 |
| 6 | 262144 | 63713 | 2988 | 480 | 512 | 6 | 7 | 2500 |

For comparison, the [original four-command run](AUDIT.md) used a 100-step limit
and left two programs undecided. Both halt at exactly 512 steps.

## Raising the limit to 4,096 steps

| Length | Halted | Proven cycles | At limit (U) | T | O | M | D |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 1484 | 30 | 0 | 512 | 4 | 5 | 228 |
| 5 | 9670 | 322 | 4 | 767 | 255 | 6 | 764 |
| 6 | 64077 | 3016 | 88 | 1026 | 510 | 7 | 2536 |

Of the 36 previously unresolved length-five cases, 32 halt with the higher
budget and four remain step-limited. Of the 480 length-six cases, 364 halt,
28 yield a repeated-state proof, and 88 remain step-limited. The [paired results](../data/analysis/v1/sensitivity.json) track the changes for individual programs.

The apparent drop from 512 steps at length four to 511 at length five illustrates
how a limit can hide longer runs. The five-command program `+[+].` takes 513
steps, so it misses the first table by a single instruction. With more time,
programs at lengths five and six also produce 255 and 510 bytes, respectively.

Most programs that halted finished quickly. With 8-bit cells and 4,096 steps,
9,634 of 9,670 five-command programs that halted finished within five steps
(99.63%). At length six, 63,641 of 64,077 finished within six steps (99.32%).
These [fractions](../paper/statistics.json) describe only observed halting runs.
They cannot predict which of the remaining programs will halt.

## Cell-width sensitivity at the same 4096-step limit

| Length | 8-bit T | 4-bit T | 8-bit O | 4-bit O | M in both | D in both | U in both |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 512 | 32 | 4 | 4 | 5 | 228 | 0 |
| 5 | 767 | 47 | 255 | 15 | 6 | 764 | 4 |
| 6 | 1026 | 66 | 510 | 30 | 7 | 2536 | 88 |

Every candidate received the same classification at both widths. Among programs
that halted, the step count changed for 2, 34 and 398 programs at lengths four,
five and six, respectively. Equal counts of distinct outcomes can conceal
differences in the actual byte values. The comparison covers only these lengths,
widths and step limit.

## Programs behind the largest observed values

| Program | Length | 8-bit halting steps | Output bytes | Role |
| --- | ---: | ---: | ---: | --- |
| `+[+]` | 4 | 512 | 0 | The first cell wraps from 255 to zero. |
| `+[<+]` | 5 | 767 | 0 | A left move at the boundary costs one step. |
| `+[+.]` | 5 | 767 | 255 | Each iteration emits one byte. |
| `+[<>+]` | 6 | 1026 | 0 | The second cell makes a full pass through its range. |
| `+[+..]` | 6 | 1022 | 510 | Each iteration emits two bytes. |

Several programs tie for the same value. The [example records](../data/analysis/v1/witnesses.json)
include the final pointer, tape, output bytes and metrics for each program.

For b-bit cells, `+[<+]` executes `2 + 3*(2^b - 1)` instructions. For `+[<>+]`,
the first `<` is clamped, `>` enters an initially zero second cell, and the
four-instruction loop body executes `2^b` times: `2 + 4*2^b`. These give 767/47
and 1026/66 steps at eight/four bits. `+[+.]` emits `2^b - 1` bytes and
`+[+..]` emits twice that number. Both finish with a zero cell despite producing output. Independent arithmetic regression tests cover these counts.

At eight bits, the length-five records give 153.4 steps and 51 output bytes per
source command. Length six gives 171 steps and 85 output bytes per command.
The [runtime and output distribution](../data/analysis/v1/runtime-output.csv)
counts halting programs for each observed combination of steps and bytes.

For a program of length n, the largest observed number of visited cells was
n+1 in these runs. Moving right n times visits that many cells, counting the
starting cell. Programs that never halt can visit arbitrarily many cells.

## Termination and nontermination evidence

Every one of the **10,078 cycle classifications across configurations** was
replayed. The compressed certificates record the program/model, first and
repeated step, period, equal control state, and bytes emitted during the cycle.
Under deterministic fixed-input execution, equality of instruction pointer,
data pointer, allocated tape, and input position forces repeating control
behavior. Accumulated output need not match because it cannot affect execution.

The four length-five programs still step-limited at 4096 are:

```text
+[>+]
+[>-]
-[>+]
-[>-]
```

They have a separate nontermination proof on the right-unbounded tape. The
initial sign makes cell zero nonzero. Each iteration moves right to a fresh
zero cell and changes it by one modulo the cell range. That new cell is always
nonzero, so `]` jumps back to `>`. Induction shows continued rightward movement
and no loop exit. This works for both tested cell widths, while the continuously
growing tape prevents an exact repeated-state certificate.

The tables count these four programs in U because they reached the step
limit during the experiment. The proof settles their behavior for both cell
widths. The 88 six-command cases remain unresolved.

## Verification and provenance

- All **897,608 candidate records across four configurations** passed checksum,
  CSV/JSON agreement, enumeration-order, exact syntax-total, and summary-accounting
  checks. This count includes repeated candidates across configurations and invalid
  syntax. Each candidate can appear in several runs.
- All 33 selected examples of observed maxima were replayed. The 24 eight-bit
  witnesses also agree with the archived original interpreter. Four-bit witness
  counts have independent arithmetic tests. The archived code does not implement
  four-bit cells.
- All 10,078 recorded cycles have replayed repeated-state certificates.
- A fresh reproduction of the 37,448-record lengths 1-5 dataset produced identical
  compressed JSONL and CSV hashes and identical scientific summaries. Timings and
  timestamped manifests naturally differ.
- Every dataset identifies engine version 0.3.0 and committed source
  `8a7ce03825edaac753f809a62c0ee5b7596bb9bb`, with matching engine-file hashes.

See [reproduction instructions](PHASE_3_REPRODUCIBILITY.md),
[dataset index](../data/README.md), and
[machine-readable verification](../data/analysis/v1/verification.json).

## Scope and limits

Execution/export took approximately 2.38 seconds for primary lengths 1-5,
15.97 seconds for primary length six, 19.06 seconds for the higher-limit
comparison, and 18.27 seconds for the four-bit comparison on the recorded host.
These timings depend on the host. Manifest
setup, final file closure, and verification are outside the runner timer.

Length seven was deferred. The observed length-six export cost alone suggests
roughly two minutes under a simple eightfold extrapolation, with additional
uncertainty from rare costly programs. There is no length-seven dataset.

Only two cell widths, empty input, one pointer-boundary rule, and one outcome
equivalence definition were studied. Time budgets are cooperative. Memory caps
measure retained payload rather than process RSS. Exhaustive enumeration and
cross-checks reduce implementation risk but are not formal verification. Data
integrity verification is distinct from independently rerunning all executions.

The [paper](../paper/report.md) and [comparison with earlier work](../paper/LITERATURE_AUDIT.md)
explain how the study relates to previous Brainfuck searches. These results
establish neither a new Busy Beaver record nor exact Kolmogorov complexity.
The study did not test compression performance.
