# Computational limits of short Brainfuck programs

How long can a six-command program run before it stops? How much can it print?
Brainfuck has only eight commands, so we can examine every possible sequence
of one to six commands and compare what happens under different execution rules.

[Explore the dashboard and simulator](https://yaphet-bashahider.vercel.app/#/bfbbn-page) ·
[Read the paper](paper/brainfuck-productivity.pdf) · [Browse the datasets](data/README.md)

## Findings

With 8-bit memory cells, empty input and a limit of 4,096 steps per program,
the largest values observed among programs that halted were as follows.

| Commands | Most steps | Most output bytes | Most cells visited | Distinct outcomes | Reached step limit |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 512 | 4 | 5 | 228 | 0 |
| 5 | 767 | 255 | 6 | 764 | 4 |
| 6 | 1,026 | 510 | 7 | 2,536 | 88 |

The longest six-command run observed, `+[<>+]`, produced no output.
Another program, `+[+..]`, printed 510 bytes in 1,022 steps. A shorter
512-step experiment missed both and found at most six output bytes at this length.

**The six-command values are lower bounds.** The 88 programs that reached
the higher limit could still halt. A separate [proof](docs/RESULTS.md#termination-and-nontermination-evidence)
shows why the four five-command programs that reached that limit run forever.
The tables retain the original step-limit counts.

A step is one executed command. Two programs have the same outcome when their
output bytes, final memory position and entire allocated memory agree.
The [results](docs/RESULTS.md) also compare 4-bit and 8-bit cells.
The classical Busy Beaver problem asks about halting Turing machines of a given
size. Here size means Brainfuck command count, so the values apply to this
[execution model](docs/SEMANTICS.md).

## Try an example

Run these commands from the repository root with Python 3.11 or newer.
The interpreter and tests use only the standard library.

```powershell
python generate.py --trace '+[+]' --max-steps 512
python generate.py --trace ',.,.' --input-hex ff41
```

In the first example, the loop adds one until the cell wraps from 255 to zero.
The closing bracket executes on step 512. The second example reads and echoes
two bytes. The browser simulator also uses 8-bit cells.

## Reproduce the results

```powershell
python generate.py
python generate.py --max-steps 512 --json
python generate.py experiment --config experiments/configs/phase2-validation.json
python generate.py dataset verify data/runs/v1/primary-n1-5-s512
python -B -m unittest discover -s tests -v
```

The first two commands compare the original four-command experiment at 100
and 512 steps. The third runs a bounded search through length four. The last
two check a saved dataset and run the test suite.

| Goal | Guide |
| --- | --- |
| Check the original results and their interpretation | [Baseline reproduction](docs/REPRODUCIBILITY.md) and [scientific audit](docs/AUDIT.md) |
| Configure searches, estimate cost or export records | [Experiment guide](docs/EXPERIMENTS.md) and [historical benchmarks](benchmarks/README.md) |
| Verify all four datasets or regenerate the analysis | [Study reproduction](docs/PHASE_3_REPRODUCIBILITY.md) |
| Read or rebuild the paper and figures | [Editable manuscript](paper/report.md), [build instructions](paper/README.md) and [related work](paper/LITERATURE_AUDIT.md) |
| Explore the implementation and open questions | [Python package](src/brainfuck_research/), [tests](tests/) and [research roadmap](docs/PLAN.md) |
