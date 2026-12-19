# Research report and figure validation

The [paper](../paper/brainfuck-productivity.pdf) compares the original
four-command experiment with the larger searches. Its [literature review](../paper/LITERATURE_AUDIT.md)
places the results alongside earlier work on Brainfuck enumeration,
execution rules and the Busy Beaver problem.

## Publication checks

The original report used the version-one data. The 77 engine tests passed,
and repeat builds produced identical recorded artifacts in the tested environment.
The eight rendered pages were reviewed for legibility, table layout, figures
and references.

The [figure generator](../paper/make_figures.py) checks the totals and maximum
values of all 12 runtime and output distributions. The [paper verifier](../paper/verify_paper.py)
compares the manuscript with six summary rows, executes the five example
programs, checks percentages, verifies file hashes and checks the PDF page
count and reference links. These checks establish consistency with the saved
evidence. Independent replication and peer review remain open.

See the [editable manuscript](../paper/report.md), [build instructions](../paper/README.md)
and [artifact hashes](../paper/build-manifest.json).
