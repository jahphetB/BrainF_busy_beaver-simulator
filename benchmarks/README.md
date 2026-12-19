# Performance pilot for engine 0.2.0

The [pilot](phase2-pilot.json) measures interpreter speed, memory allocation
and estimated search time for engine 0.2.0. The [validation report](phase2-validation.json)
covers lengths one through four. For the later 0.3.0 study, see the
[measured execution and export times](../docs/RESULTS.md#scope-and-limits).

## Reproduce

```powershell
python -B benchmarks/benchmark_engine.py --output benchmarks/another-pilot.json
```

Use a new output file. The default settings are three repeats, up to 2048 uniformly
sampled candidate ranks per length, fixed seed 20261019, and a 512-instruction
budget. Small spaces with at most 2048 candidates are enumerated completely.
Lengths 4-7 are sampled. The separate length-four regression/timing run is
exhaustive. Rank hashes allow the sampled workloads to be checked exactly.
Each sampled execution is capped at one second and each repetition at 30 seconds.
Exceeding a time budget aborts the pilot rather than producing a misleading
complete projection. All sampled repetition summaries must agree.

The report captures actual Python/OS information, Git HEAD and dirty state, a
normalized source fingerprint, individual timings, resource configuration,
sample-only classifications, and limitations. `source_sha256` covers maintained
package code, `generate.py`, `pyproject.toml`, and the benchmark script. The pilot includes uncommitted
source changes, so use the fingerprint alongside the recorded commit when
comparing runs. Running the command today measures the checked-out code.

## Measured performance

On the recorded Python 3.13.1 / Windows environment:

| Workload | Median elapsed time |
| --- | ---: |
| Archived original, all 1514 valid length-four programs, budget 512 | 0.05574 s |
| 0.2.0 core with resource limits, same valid programs and budget | 0.01456 s |
| 0.2.0 full streaming length-four runner, all 4096 candidates | 0.05599 s |

The archived interpreter took **3.83 times** as long as the 0.2.0 core on
this workload. The full search also validates invalid strings, applies budgets,
aggregates results and tracks coverage. Its timing serves a different purpose.
The ratio need not hold for other workloads.

Separate `tracemalloc` runs measured peak traced Python allocations of
1,528,448 bytes for the materialized baseline versus 67,855 bytes for streaming
the same length-four search. This is not process RSS or the logical byte budgets
used for resource enforcement. Tracing allocation overhead is excluded from the
reported timing runs.

## Larger-length feasibility

| Length | Raw candidates | Valid candidates (exact count) | Sampled candidates | Median linear time projection |
| --- | ---: | ---: | ---: | ---: |
| 5 | 32768 | 9996 | 2048 | 0.42 s |
| 6 | 262144 | 67181 | 2048 | 3.35 s |
| 7 | 2097152 | 458562 | 2048 | 43.44 s |

These projections scale measured sampled execution+aggregation time by search
size. They exclude sample construction and file output. The length-seven repeat
projections ranged from approximately 26.06 to 47.84 seconds due to timing
variation. This is **not a confidence interval**. Samples can miss rare expensive
programs. The 512-step budget itself leaves some sampled programs unresolved.
Higher step budgets, larger outputs, and whole-search outcome growth require
new cost estimates. For perspective, length seven has an instruction-budget
ceiling of 234,783,744 at this cutoff, using its exact valid-syntax count.

The [published datasets](../data/README.md) now cover lengths five and six
in full. Length seven remains a projection. The pilot excludes file output,
so its estimate differs from an extrapolation based on exporting every record.
