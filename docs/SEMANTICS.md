# Brainfuck execution rules

The default model, `legacy-u8-right-v1`, uses 8-bit cells and a tape that grows
to the right. The [4-bit comparison](#four-bit-cells) changes the range of
each cell. The simulator uses the default model with its own resource limits.

## Programs and initial state

- The alphabet, in enumeration order, is `><+-.,[]`. Length counts commands.
- The research API accepts only these characters and balanced, properly nested
  brackets. Invalid syntax is classified before any instruction executes.
- The API rejects comments and whitespace, so source positions count commands.
- Initially the instruction pointer, data pointer, input position, and step
  count are zero. The allocated tape contains one zero cell. Output is empty.
- An empty program is valid and halts in zero steps.

## Instructions

| Command | Behavior |
| --- | --- |
| `>` | Move right. Append a zero cell when entering a new position. |
| `<` | Move left unless already at zero, where it is a no-op. |
| `+` / `-` | Add/subtract one modulo 256. |
| `.` | Append the current cell as one output byte. |
| `,` | Consume one byte from fixed input. At EOF set the cell to zero without advancing input position. |
| `[` | If the cell is zero, continue after the matching `]`. Otherwise continue to the next instruction. |
| `]` | If the cell is nonzero, continue after the matching `[`. Otherwise continue to the next instruction. |

Every executed command costs one step, including brackets, EOF reads, and
left-boundary no-ops. Skipped commands cost no steps. In particular, `]` does
not re-execute `[`. There is no peephole optimization or collapsed loop counting.

Input and output use bytes, not UTF-8 character counts. JSON represents output
as integers from 0 through 255. The compatibility API uses Latin-1 to preserve
the original one-character-per-byte representation. Baseline experiments have
empty input. The API also accepts fixed input bytes.

## Classification and precedence

1. Validate source before execution. Invalid source is `syntactically_invalid`.
2. If the instruction pointer has left the program, classify `halted`.
3. If the executed instruction count equals the budget, classify `step_limit`.
4. If an enabled wall-clock deadline has expired, classify `resource_limit`.
5. Otherwise check for an exactly repeated execution state. Classify
   `cycle_detected` if one is found.
6. Before executing an instruction or retaining its control state, check tape,
   output, state-count, and state-payload limits, in that order. If the next
   operation would exceed a budget, classify `resource_limit` without executing
   it. Otherwise retain the state when necessary and execute the instruction.

The order matters because halting on the last permitted
step is recognized. A repeated state first reached at the cutoff is unresolved
until the budget permits checking it. No cycle check itself consumes a step.

Both `step_limit` and `resource_limit` leave termination undecided.
The result's `resource_reason` distinguishes `wall_time`, `tape_cells`,
`output_bytes`, `seen_states`, and `state_bytes`. Reaching a budget exactly is
allowed: stopping occurs only when a further operation needs unavailable capacity.
Wall-clock limits are cooperative checks between instructions, not hard real-time
or operating-system memory enforcement. They can vary with machine load.

The baseline API applies only the instruction budget by default. The
[experiment command](EXPERIMENTS.md) also limits time and storage.
These limits determine how much execution the interpreter observes.

## Repeated-state argument

For a fixed program and fixed input, the key is
`(instruction_pointer, data_pointer, allocated_tape, input_position)`.
The interpreter is deterministic and a repetition at a nonterminal instruction
therefore repeats future control behavior indefinitely. Output is append-only
and never read by the program, so it is deliberately absent from the key.
An output-producing loop can be proven nonterminating even as its output grows.
Recorded cycle start and period count executed instructions.

For bracket-free programs, the instruction pointer strictly increases, so cycle
history is unnecessary and is not stored. For programs with brackets, the interpreter stores the complete control
state at each step, including the allocated length of the byte tape.

Exact tuple equality, not equality of a digest alone, establishes repetition.
Allocations and trailing zero cells remain in the state. This is conservative:
it can miss equivalent states but cannot invent a repetition. Programs with
unbounded tape growth need not repeat any key. Failure to find a cycle is not
proof of termination, and a step limit is not proof of nontermination.

## Halted outcome equivalence

Two halted programs share an outcome exactly when their output bytes, final data pointer,
and complete allocated tape are equal. Runtime and consumed-input count are
not part of the outcome key. Trailing zeros are retained: visiting
an extra cell can create a different outcome even after returning to zero.

## Execution metrics

Each valid execution reports executed steps, actual output-byte count, cells
visited, and final nonzero cells. Because this tape grows contiguously from
position zero and never shrinks, the number of distinct cells visited equals
its allocated length. The starting cell counts as visited. The nonzero count describes the final state only. The final tape and output bytes remain available in
the result. Steps per command and output bytes per command divide by source
command length. The empty program has undefined ratios, exported as null.
Invalid source has no execution metrics. Partial executions expose metrics for
their observed prefix, but do not contribute to halted productivity records.

`seen_states` counts stored control states. `state_bytes` counts only the sum
of their tape-byte payloads. It excludes dictionary, tuple, pointer, and Python
object overhead, so it measures only part of process memory. State count
also has a separate cap to bound the number of metadata objects.

## Independent 512-step check

`+[+]` starts at 1 and needs 255 additions modulo 256 to reach zero. `-[-]`
starts at 255 and needs 255 subtractions. Each loop iteration executes its
arithmetic command and `]`. Thus both execute `1 + 1 + 255 * 2 = 512`
instructions and halt with an empty output, pointer zero, and tape `[0]`.
At 511 steps the cell is already zero but the closing bracket has not executed.

## Four-bit cells

The optional `u4-right-v1` model changes only cell width from eight to four bits.
Values wrap modulo 16, input bytes are reduced modulo 16, and output still emits
one byte per `.` (values 0-15). Pointer boundaries, tape growth, EOF-zero behavior,
loop transitions, step counting and outcome equivalence stay unchanged. The
primary `legacy-u8-right-v1` model remains the default. Each width has its own set of observed maxima.

For the two wrapping loops, the same derivation gives
`1 + 1 + (2^b - 1) * 2 = 2^(b+1)` instructions: 32 at four bits and 512 at eight.
The tape capacity limit stays the same.

## Reference

[Daniel B. Cristofani's Brainfuck reference](https://brainfuck.org/brainfuck.html)
describes the loop convention and byte I/O, and notes implementation variation
in overflow, boundaries, and EOF. Our left-boundary clamp, right-growing tape,
8-bit wrapping, and EOF-zero rule are explicit experimental choices.
