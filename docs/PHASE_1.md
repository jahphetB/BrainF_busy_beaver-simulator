# Historical validation of the four-command baseline

On 19 October 2026, the original validation suite passed 30 tests under Python
3.13.1. It checked 18 hand-derived [examples](../tests/fixtures/semantics.json),
outcome group membership, modular arithmetic and command-line behavior.

The maintained interpreter agreed with the [archived implementation](../data/historical/)
on all 1,514 valid programs at both 100 and 512 steps, giving 3,028 comparisons.
The larger budget resolved `+[+]` and `-[-]`. Both halted on step 512 and
produced an outcome already represented among the 228 distinct outcomes.

The trace and ordinary execution paths share the same instruction logic.
The compatibility function `generate.run_program(program, max_steps)` retains
the five-item tuple for valid command-only programs. The research API rejects
non-command characters and unmatched brackets before execution.

See the [baseline audit](AUDIT.md) for the original counts and corrections,
or [reproduce the comparison](REPRODUCIBILITY.md).
