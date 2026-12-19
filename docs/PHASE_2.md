# Historical validation of bounded searches

Engine 0.2.0 introduced streaming enumeration, direct lookup by candidate rank,
exact syntax counts, resource budgets and per-program JSONL exports.
The [validation run](../benchmarks/phase2-validation.json) covered lengths
one through four at 512 steps. At length four, the largest observed values were
512 steps, 4 output bytes and 5 visited cells. All valid programs were classified
and the 1,484 that halted produced 228 distinct outcomes.

The 61 tests at this milestone passed on Python 3.13.1. They included 3,028
comparisons with archived executions, checks at resource boundaries, deadline
and coverage accounting, storage limits, replay of example programs and exports.

For valid four-command programs, the archived interpreter took 3.83 times as
long as the bounded core in the [pilot](../benchmarks/README.md). The pilot
sampled lengths five through seven. The later [version-one study](PHASE_3.md)
covered every candidate at lengths five and six.

See the [experiment guide](EXPERIMENTS.md) for current limits and commands.
