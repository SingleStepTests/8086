# Cycle-timed TIN tests

This suite combines the general TIN captures with the directed cases below.
Existing tests retain their indices and hashes.

These are cycle-timed tests, and require a cycle-stepped emulator to replay the
`INTR`/`NMI` levels from `CYCL` pin bitfields. 

## Directed NMI timing

The directed addition contains **816** MOO 1.2 tests across 14 opcode files. 
Four `DS` prefixes precede each target instruction; the input edge is scheduled at
-3, -2, -1, 0, +1 or +2 clocks relative to the target opcode's queue read. 

The first prefix is already being consumed before assertion. Every target was
consumed, and its visible effects and interrupt stack depth were verified. 
Both IP alignments, both queue states and both IF states are represented. 
`MOV` includes `ES`, `CS`, `SS` and `DS`.

The pending `NMI` is established during prefix processing. `NOP` and `INC AX`
tests use the same prefixes.

For edges two or three clocks before the target, the observed following `NOP`s
before `NMI` entry were:

| Target                      | Intel 80C86 | Harris 80C86 |
| --------------------------- | ----------: | -----------: |
| PUSH segment register       |           0 |            1 |
| POP segment register        |           1 |            1 |
| MOV segment register        |           1 |            1 |
| NOP, INC AX, POPF, CLI, STI |           0 |            0 |

## Appended test ranges

| File        | First index | Last index |
| ----------- | ----------: | ---------: |
| `06.MOO.gz` |        2048 |       2095 |
| `07.MOO.gz` |         512 |        559 |
| `0E.MOO.gz` |        2048 |       2095 |
| `0F.MOO.gz` |        2048 |       2095 |
| `16.MOO.gz` |        2048 |       2095 |
| `17.MOO.gz` |        2048 |       2095 |
| `1E.MOO.gz` |        2048 |       2095 |
| `1F.MOO.gz` |         512 |        559 |
| `40.MOO.gz` |         512 |        559 |
| `8E.MOO.gz` |         991 |       1182 |
| `90.MOO.gz` |         512 |        559 |
| `9D.MOO.gz` |        2048 |       2095 |
| `FA.MOO.gz` |        2048 |       2095 |
| `FB.MOO.gz` |        2048 |       2095 |
