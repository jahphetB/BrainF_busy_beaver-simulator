# From Short Programs to Complex Computation

## An Empirical Study of Brainfuck Program Length, Runtime, and Output Productivity

Study of October 2026 | Editorial revision 18 December 2026

### Abstract

A six-command Brainfuck program can run for 1,026 steps without printing a byte. Another prints 510 bytes in 1,022 steps. To examine how source length relates to execution time, output and memory use, we enumerated every sequence of one to six commands. We ran valid programs with empty input and limited the number of instructions each could execute. With 8-bit cells, raising the limit from 512 to 4,096 steps increased the longest observed six-command run from 512 to 1,026 steps and the largest output from 6 to 510 bytes. At the higher limit, switching to 4-bit cells changed both maxima but preserved each program’s classification at lengths four through six. We verified repeated states and proved separately that four five-command loops run forever. The 88 six-command programs still undecided at 4,096 steps leave the observed maxima as lower bounds.

### 1. Introduction and Research Questions

Brainfuck programs use eight commands to move along a row of memory cells, change their values, read or write bytes, and repeat instructions in loops [3]. Each command occupies one position in the source. A loop can execute the same command many times. This distinction makes it possible to study how much time, memory and output a short description can generate.

Our starting point is an archived length-four experiment. Its 100-step budget left two programs unresolved. Extending the budget to 512 instructions resolves both as halting, while leaving the number of distinct outcomes unchanged. That example motivates a broader question: how much of an apparent relationship between length and productivity is a property of the language, and how much is created by the observation procedure?

We investigate three questions. **RQ1:** How do observed halting runtime records change with source length and execution cutoff? **RQ2:** How do output volume, visited memory and outcome diversity relate to those runtime records? **RQ3:** Which findings persist when the cell width changes from eight to four bits under otherwise identical rules?

We use productivity to mean steps executed, bytes emitted or cells visited per program. These quantities describe the cost and volume of computation. They tell us little about the usefulness or information content of the output. The search covers all strings within the specified length range, so the results need not reflect typical human-written programs.

<!-- pagebreak -->

### 2. Theoretical Background and Related Work

**Busy Beaver.** Radó’s work [1] shows how a maximum over a finite set of machines can define a noncomputable function. In the runtime formulation [2], the question is how long a Turing machine with a given number of states can run on a blank tape and still halt. We ask a related question about programs of a given source length. The machines, units of size and step counts differ, so our results cannot establish classical Busy Beaver values.

**Execution rules.** Implementations vary in how they handle overflow, tape boundaries and the end of input [3]. The rules that determine a program’s behavior are called its semantics. We follow Cristofani’s convention for loops. When the current cell is nonzero at a closing bracket, execution resumes immediately after the matching opening bracket. We specify arithmetic, tape growth and input rules in Section 3.

**Direct Brainfuck precedents.** Čibej, Robič and Mihelič study counting and uniform generation of Brainfuck programs and sample runtimes under altered loop semantics [4]. Their six-command grammar differs from our set of eight commands, which includes empty loops. Eterevsky's Beaver repository searches for long-running and high-memory programs using invariant reasoning [5]. Its documented dialect excludes I/O and terminates on arithmetic or left-boundary overflow. Those rules exclude our principal wrapping-cell mechanism, so a numerical ranking of the two projects' records would be misleading. Faase studies short programs producing numeric constants under specified final-state conditions [8]. The size of a number in a cell differs from the number of bytes a program emits.

**Cutoffs and complexity.** Calude and Stay analyze halting probabilistically under assumptions about a distribution over time [6]. Such results do not turn this experiment's finite cutoff into a proof for an individual unresolved program. Soler-Toscano and colleagues use finite Turing-machine output frequencies in a method for approximating algorithmic complexity [7]. Our study counts outcomes among programs observed to halt. Kolmogorov complexity instead concerns the shortest description that produces an object on a specified universal machine.

For a fixed interpreter, an n-command program can be encoded using 3n bits because the alphabet has eight symbols. Together with a fixed decoder, this supplies a plain-description upper bound of 3n + c for its computable outcome. A prefix-free description additionally needs an appropriate self-delimiting encoding. Neither bound gives an exact shortest description. Likewise, the quantity -log2 f(x), with f normalized over observed halted outcomes, measures how unusual an outcome is within this group. It does not determine the length of its shortest description.

**Scope of the comparison.** Previous work establishes precedents for program enumeration, changes to execution rules and searches for long runs. The present study links each measured maximum to an example that readers can run and compares the same programs across limits and cell widths. The focused review supports these comparisons but cannot establish priority for a numerical result.

<!-- pagebreak -->

### 3. Methodology

Let A be the eight-command alphabet and P(n) the balanced-bracket strings in A^n. We enumerate every raw string, retaining invalid syntax as a separate class. For cell width b and instruction budget B, let H(n,b,B) contain the programs observed to halt. For a halted program p, write t(p) for executed instructions, o(p) for output bytes, and m(p) for visited cells. Define:

```text
T(n,b,B) = max { t(p) : p in H(n,b,B) }
O(n,b,B) = max { o(p) : p in H(n,b,B) }
M(n,b,B) = max { m(p) : p in H(n,b,B) }
D(n,b,B) = number of distinct outcomes among H(n,b,B)
U(n,b,B) = number stopped at a step or resource limit
```

Every run has at least one observed halt. An outcome is the tuple (output bytes, final pointer, entire allocated tape), including trailing zero cells. Thus equal emitted text alone does not establish outcome equivalence. Visitation includes the initial cell and equals allocated tape length in this contiguous, right-growing implementation. It differs from final nonzero-cell count and host process memory.

The tape begins with one zero cell and grows to the right. Moving left at cell zero leaves the pointer in place. Arithmetic wraps modulo 2^b. Reading past the end of input writes zero. Each output command emits one byte. Each executed command costs one step. At a closing bracket, a nonzero cell sends execution back to the start of the loop body. Halting is recognized before applying the cutoff. Exact repeated states use (instruction pointer, data pointer, allocated tape, input position). Accumulated output is excluded because it cannot affect future execution. A repetition therefore proves nontermination under deterministic fixed-input semantics.

```text
for each length n and each raw string p in A^n:
	if brackets are invalid: save invalid record; continue
	initialize machine and empty state history
	repeat:
		if instruction pointer is past source: classify halted; break
		if step budget is exhausted: classify step_limit; break
		if deadline has passed: classify resource_limit and break
		if control state repeats: classify cycle_detected; break
		if storage cap would be exceeded: classify resource_limit and break
		remember control state and execute one instruction
	save record; update classification counts and halted metrics
```

### 4. Experimental Setup

Two runs cover lengths 1-5 and 6 at b=8 and B=512. Two more cover lengths 4-6 at B=4,096 with b=8 and b=4. All runs use empty input, a 60-second run budget, no candidate-count cap, 4,096 tape cells, 65,536 output bytes, 100,000 retained states and outcomes, and separate 16 MiB state/outcome payload caps. Every candidate was examined. Only the step limit interrupted executions. The tape can grow indefinitely in the mathematical model.

Engine 0.3.0 ran on Python 3.13.1, Windows 11, AMD64. The manifests identify source commit 8a7ce03 and the OS-reported processor. Streaming exports retain compressed JSONL and CSV, configurations and hashes. Exact syntax counts provide an independent enumeration check: sum over k=0..floor(n/2) of C(n,2k) Catalan(k) 6^(n-2k), giving 6, 37, 234, 1,514, 9,996 and 67,181 valid strings. It counts bracket placements, balanced bracket shapes and six non-bracket choices.

<!-- pagebreak -->

### 5. Results and Visualizations

#### 5.1 Runtime records depend on the cutoff

![Figure 1. Largest observed step counts and outputs among programs that halted. Vertical axes are logarithmic. Lines connect measured lengths. Points may overlap where configurations agree. With unresolved programs, each maximum is a lower bound.](figures/01-records.png)

At 512 steps, the observed runtime record decreases from 512 at length four to 511 at length five. The limit hides longer runs. The length-five program `+[+].` needs 513 steps and is excluded from the halted set. Raising the cutoff reveals records of 767 and 1,026 instructions at lengths five and six. Figure 1 also shows the much larger outputs missed by the lower cutoff.

| n | Valid | Halted | Cycles | U | T | O | M | D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 6 | 6 | 0 | 0 | 1 | 1 | 2 | 5 |
| 2 | 37 | 37 | 0 | 0 | 2 | 2 | 3 | 19 |
| 3 | 234 | 232 | 2 | 0 | 3 | 3 | 4 | 67 |
| 4 | 1514 | 1484 | 30 | 0 | 512 | 4 | 5 | 228 |
| 5 | 9996 | 9670 | 322 | 4 | 767 | 255 | 6 | 764 |
| 6 | 67181 | 64077 | 3016 | 88 | 1026 | 510 | 7 | 2536 |

Table 1. Eight-bit results at B=512 for lengths 1-3 and B=4,096 for lengths 4-6. Cycles are repeated-state proofs. U counts programs stopped by a limit, including four five-command loops proved nonterminating separately. The valid column excludes syntax errors from the 8^n candidates. T, O and M concern halted executions only.

Of 36 length-five cases unresolved at 512 steps, 32 halt by 4,096. Of 480 length-six cases, 364 halt and 28 produce repeated-state proofs, leaving 88. We compared each program across both limits. The 88 remaining cases could change the six-command maxima.

At length four we reproduced the original 100-step result. There were 1,482 halting programs, 30 cycles and two unresolved cases. Both additional halting programs at 512 steps reach already represented outcomes, preserving D=228.

<!-- pagebreak -->

#### 5.2 Runtime and output measure different behavior

![Figure 2. Halting programs with 8-bit cells at B=4,096. Color shows how many programs share each combination of steps and output bytes, on a logarithmic scale. Both axes use a symmetric logarithmic scale with a linear region within +/-1 to show zero output.](figures/02-runtime-output.png)

The distributions concentrate near short runtimes. At length five, 9,634 of 9,670 observed halted programs finish within five instructions (99.63%). At length six the corresponding count is 63,641 of 64,077 (99.32%). These are exact descriptive fractions of the observed halted sets, not estimates of eventual halting probability. Long-running programs matter to the maximum even when they contribute little to the population count.

| Witness | n | 8-bit steps | Output bytes |
| --- | --- | --- | --- |
| `+[+]` | 4 | 512 | 0 |
| `+[<+]` | 5 | 767 | 0 |
| `+[+.]` | 5 | 767 | 255 |
| `+[<>+]` | 6 | 1026 | 0 |
| `+[+..]` | 6 | 1022 | 510 |

Table 2. Selected programs that reached an observed maximum. Multiple programs can tie. Different six-command programs achieved the two maxima.

The program `+[<+]` repeatedly increments its first cell. Each attempt to move left costs one step. With b-bit cells its runtime is 2 + 3(2^b - 1). Printing after each increment instead gives `+[+.]`, with the same runtime and 2^b - 1 bytes. The program `+[+..]` emits twice per iteration: 2(2^b - 1) bytes in 2 + 4(2^b - 1) steps.

By contrast, `+[<>+]` enters a fresh second cell during its first iteration, then cycles that cell through its full range. Its runtime is 2 + 4*2^b. The first cell remains one, the second ends at zero, and no output is emitted. These elementary counts independently explain the records without treating emitted bytes as stored tape contents.

Eight-bit records yield 153.4 and 171 instructions per source command at lengths five and six, versus output records of 51 and 85 bytes per command. These ratios describe amplification of execution or output. They do not measure useful computation or compression performance.

<!-- pagebreak -->

#### 5.3 Cell width, memory and outcome equivalence

At B=4,096, reducing cell width from eight to four bits changes runtime maxima at lengths four through six from 512, 767 and 1,026 to 32, 47 and 66. Output maxima change from 4, 255 and 510 to 4, 15 and 30. The loop counts above explain why smaller cells wrap sooner.

Each program received the same classification at both widths. M, D and U also agree at each length. Runtime differs for 2, 34 and 398 programs halted in both models at lengths four, five and six. Equal outcome counts do not mean identical outcome values: arithmetic and emitted bytes can differ. The observed agreement is restricted to these two widths, three lengths and this cutoff.

![Figure 3. Eight-bit memory and outcome summaries, using B=512 for lengths 1-3 and B=4,096 for lengths 4-6, as in Table 1. Memory visitation includes the initial cell. Outcome identity includes output, final pointer and the full allocated tape. Values are observed halted summaries. Length-six cases remain unresolved.](figures/03-memory-outcomes.png)

The largest number of cells visited by a halting program was n+1 at every measured length. Moving right n times achieves this value. A program that never halts, such as `+[>+]`, can visit infinitely many cells. Outcome diversity grows from 5 to 2,536, while the number of halted programs per distinct outcome grows from 1.2 to 25.27. The ratio is an average. Individual outcomes can occur at different frequencies. Many sources can be equivalent under this experiment's outcome definition.

#### 5.4 Evidence beyond timeout

All 10,078 cycle classifications across configurations were replayed, with equal control states recorded in certificates. The four length-five cases still step-limited at 4,096 are `+[>+]`, `+[>-]`, `-[>+]` and `-[>-]`. Each starts nonzero, moves right to a fresh zero cell, changes it to a nonzero value, and repeats. Induction proves nontermination in both tested models. Growing allocated tape prevents exact-state repetition. The table retains U=4 for these programs. The 88 six-command cases remain unresolved.

### 6. Discussion and Potential Contributions

The short runs dominate the counts, yet a few longer runs determine the maxima. At length six, the higher limit added only 364 halting programs to the 63,713 already observed and raised the largest output from 6 to 510 bytes. A study of typical runtimes could easily miss this change. Publishing the program texts with the measurements lets readers test exactly which execution rules produce each result.

<!-- pagebreak -->

### 7. Limitations and Threats to Validity

**Unresolved executions.** At length six, 88 cases remain open. Runtime, output, memory and outcome counts could increase if any of these programs halt. At length five, the proof in Section 5.4 resolves all four remaining cases under the stated rules, assuming correct enumeration and execution.

**External validity.** Only lengths through six, empty input, two cell widths, one boundary rule and one outcome relation were studied. The four-bit experiment isolates the effect of reducing the cell range. Full allocated tape distinguishes states that trimmed-tape or output-only equivalence could merge. These alternatives require recomputation.

**Statistical interpretation.** We examined every candidate. Uncertainty comes from stopping some executions early and from possible implementation errors. Sampling confidence intervals would not quantify either. No asymptotic growth or general monotonicity conclusion follows from the six lengths or their plotted connecting lines.

**Validation scope.** Integrity checks cover 897,608 records across configurations, including invalid syntax and repeated candidates. They compare encodings, hashes, order, syntax totals and summaries, without independently executing every record. We reran all 33 selected examples. All 24 eight-bit examples also matched the archived interpreter. Four-bit record arithmetic has separate tests. A 37,448-record reproduction produced identical compressed records and scientific summaries. Both interpreters share design assumptions and could share errors. These checks fall short of formal verification.

**Cost and reproducibility.** Execution/export took about 2.38, 15.97, 19.06 and 18.27 seconds for the four runs in the order listed in Section 4. These single-host observations exclude some finalization and verification. Length seven was deferred after an eightfold extrapolation of length-six cost suggested roughly two minutes, with uncertain tail costs. Cooperative time limits and payload caps are not hard CPU or process-RSS limits.

### 8. Future Research

A first extension is to analyze unresolved length-six programs with sound invariants and independently checkable evidence, preserving raw observations separately. Larger cutoffs and length seven should follow measured resource estimates, with incremental exports and explicit coverage.

A second direction is to compare outcome relations on saved runs, then vary EOF behavior, boundaries and inputs. Classification agreement across widths warrants testing on larger domains. An independently implemented interpreter would strengthen replication.

### 9. Conclusion

The length of a program alone tells us little about its output. Two six-command programs ran for almost the same number of steps, yet one emitted 510 bytes and the other none. The shorter step limit hid both. The comparison across cell widths further shows that a program can retain its halting classification while its runtime changes substantially. Interpreting a maximum therefore requires the execution rules, the observation limit and the number of unresolved programs.

<!-- pagebreak -->

### References

[1] T. Radó. “On Non-Computable Functions.” *Bell System Technical Journal*, 41(3), 877-884, 1962. [doi:10.1002/j.1538-7305.1962.tb00480.x](https://doi.org/10.1002/j.1538-7305.1962.tb00480.x).

[2] S. Aaronson. *The Busy Beaver Frontier*. Author-hosted survey, 2020. [Full text](https://www.scottaaronson.com/papers/bb.pdf).

[3] D. B. Cristofani. *Yet another brainfuck reference*. Undated language reference. [Author's page](https://brainfuck.org/brainfuck.html).

[4] U. Čibej, B. Robič and J. Mihelič. *Empirical Estimation of the Halting Probabilities*. CiE 2014, author-uploaded conference manuscript. [Full text](https://www.researchgate.net/publication/267327970_Empirical_Estimation_of_the_Halting_Probabilities).

[5] O. Eterevsky. *Beaver: a solver for halting problem of Brainfuck programs*. Software repository and README, undated. [Original repository](https://github.com/eterevsky/beaver). Reported external results were not independently reproduced.

[6] C. S. Calude and M. A. Stay. *Most Programs Stop Quickly or Never Halt*. arXiv:cs/0610153v4, 26 January 2007. [Preprint](https://arxiv.org/abs/cs/0610153v4).

[7] F. Soler-Toscano, H. Zenil, J.-P. Delahaye and N. Gauvrit. “Calculating Kolmogorov Complexity from the Output Frequency Distributions of Small Turing Machines.” *PLOS ONE*, 9(5), e96223, 2014. [doi:10.1371/journal.pone.0096223](https://doi.org/10.1371/journal.pone.0096223).

[8] F. Faase. *Large numbers in BF*. Undated author-maintained page. [Full text](https://www.iwriteiam.nl/Ha_bf_numb.html).

All web sources accessed 20 October 2026. Bibliographic records and a source-by-claim audit accompany the editable manuscript in `paper/references.bib` and `paper/LITERATURE_AUDIT.md`.

### Data and Reproduction

The version-one research artifacts reside in `data/runs/v1/` and `data/analysis/v1/` in the [project repository](https://github.com/jahphetB/BrainF_busy_beaver-simulator). Experimental configurations are in `experiments/configs/`. The engine provenance is commit 8a7ce03825edaac753f809a62c0ee5b7596bb9bb. The dataset release was committed as c63bed7cf31b5d81e46f0ea21565b9e88d05dd76.

`docs/PHASE_3_REPRODUCIBILITY.md` gives exact dataset creation, verification and reproduction commands. `paper/README.md` gives isolated environment setup and figure/PDF build commands. Figures use the saved summary and complete aggregated runtime-output pairs. `statistics.json` records the descriptive fractions used here. The [interactive research page](https://yaphet-bashahider.vercel.app/#/bfbbn-page) presents the results and includes an 8-bit simulator.

### Artifact and Contribution Statement

This report was prepared with AI assistance for implementation, analysis and drafting. The results come from the versioned project data. The literature review covers selected sources. The report has not undergone external peer review or independent replication. The study does not establish record priority or test compression performance.
