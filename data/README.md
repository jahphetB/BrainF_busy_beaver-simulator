# Research data index

`historical/` preserves the original length-four implementation and baseline.
`runs/v1/` contains the published datasets. To repeat an experiment, write to a new directory.

| Run | Cell width | Lengths | Instruction budget | Candidate records |
| --- | ---: | --- | ---: | ---: |
| [primary-n1-5-s512](runs/v1/primary-n1-5-s512/summary.json) | 8 | 1-5 | 512 | 37448 |
| [primary-n6-s512](runs/v1/primary-n6-s512/summary.json) | 8 | 6 | 512 | 262144 |
| [steps4096-n4-6](runs/v1/steps4096-n4-6/summary.json) | 8 | 4-6 | 4096 | 299008 |
| [cell4-n4-6-s4096](runs/v1/cell4-n4-6-s4096/summary.json) | 4 | 4-6 | 4096 | 299008 |

Each directory includes `manifest.json`, `config.json`, `summary.json`,
`summary.csv`, `programs.jsonl.gz`, and `programs.csv.gz`. Manifests record source
commit/file hashes, actual environment, timestamps, artifact hashes/sizes, and
record totals. Every candidate is saved, including invalid syntax. All candidates were examined. The step limit stopped some valid programs at lengths five and six.

Derived artifacts in [analysis/v1](analysis/v1/manifest.json):

- [summary.csv](analysis/v1/summary.csv) and [summary.json](analysis/v1/summary.json): all configurations.
- [witnesses.json](analysis/v1/witnesses.json): 33 checked examples of programs with the highest observed runtime, output or visited cell count.
- [runtime-output.csv](analysis/v1/runtime-output.csv): actual halted runtime/output pair frequencies.
- [sensitivity.json](analysis/v1/sensitivity.json): paired status transitions and changed runtimes.
- `cycle-certificates.jsonl.gz`: 10,078 records showing where a control state repeated.
- `unresolved.json.gz`: complete records for step/resource-limited programs.
- [structural-proofs.json](analysis/v1/structural-proofs.json): proofs that four five-command loops keep moving into new cells. The saved step-limit counts include these programs.
- [verification.json](analysis/v1/verification.json): record-accounting and replay coverage.

[The reproduction check](verification/phase3-reproduction.json) documents an
additional run of the 37,448-record primary dataset with identical compressed
CSV/JSONL hashes. [Instructions](../docs/PHASE_3_REPRODUCIBILITY.md) explain how to
reproduce or verify the files. [Results and limitations](../docs/RESULTS.md)
explain their scientific interpretation.

## Reading individual programs

Each line of `programs.jsonl.gz` describes one candidate. In `programs.csv.gz`,
the tape is a JSON array and output is hexadecimal. The JSONL version stores
output as an array of byte values. Invalid strings have no execution metrics.
For the record fields and comparisons across runs, see the
[encoding guide](../docs/PHASE_3_REPRODUCIBILITY.md#data-encoding).
