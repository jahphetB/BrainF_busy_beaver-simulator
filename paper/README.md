# Research paper and figure reproduction

[Read the paper](brainfuck-productivity.pdf) · [Edit the Markdown source](report.md) ·
[Compare related work](LITERATURE_AUDIT.md) · [Download BibTeX](references.bib)

The manuscript and figures use the [version-one datasets](../data/README.md).
To regenerate the underlying experiments and cycle evidence, follow the
[dataset guide](../docs/PHASE_3_REPRODUCIBILITY.md).

## Build on Windows

Use Python 3.13.1 for the validated environment. From the repository root:

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r paper/requirements.txt
.venv\Scripts\python.exe -B paper/make_figures.py
.venv\Scripts\python.exe -B paper/build_paper.py
.venv\Scripts\python.exe -B paper/verify_paper.py
```

On macOS or Linux the virtual environment typically uses `.venv/bin/python`.
The pinned dependencies were tested on Windows with Python 3.13.1. Once
installed, the build works offline.

## Outputs and checks

- `make_figures.py` checks both input hashes, then compares all 12 distributions
  with the saved counts and maxima. It writes SVG, vector PDF and 300-dpi PNG
  versions of each plot and calculates [descriptive statistics](statistics.json).
- `build_paper.py` reads `report.md`, embeds the PNG figures and writes the
  eight-page PDF. Explicit `<!-- pagebreak -->` comments control pagination.
  Page previews are available in `tmp/pdfs/` after a build.
- `verify_paper.py` checks source and dataset hashes, table values, percentages,
  five example executions, page count and embedded reference URLs.
  The [manifest](build-manifest.json) records package versions and file hashes.

## Figure interpretation

| Figure | Saved source | Interpretation |
| --- | --- | --- |
| 01-records | `data/analysis/v1/summary.csv` | Runtime/output maxima versus length; logarithmic axes; three configurations. |
| 02-runtime-output | `data/analysis/v1/runtime-output.csv` | Every observed halted runtime/output pair at lengths 5/6, 8-bit, B=4096; color is multiplicity. Symmetric-log axes retain zero output. |
| 03-memory-outcomes | `data/analysis/v1/summary.csv` | Halted visited cells and distinct outcomes; B=512 for n=1..3, B=4096 for n=4..6. |

The figures include measured halting runs only. Four five-command programs
that reached the limit have separate proofs of nontermination. The 88 open
six-command cases make the observed maxima lower bounds. Equal counts of
distinct outcomes can represent different byte values.
