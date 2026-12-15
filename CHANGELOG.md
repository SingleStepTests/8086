## V2.1.0 2026/12/15

- Grouped the current release under [v2/](v2/README.md). The Intel [full](v2/full/) and [minimal](v2/minimal/) suites and the Harris [full](v2/full_harris_80c86/) and [minimal](v2/minimal_harris_80c86/) suites each have their own directory. Test data and hashes are unchanged.
- Added NMI timing cases to the Intel and Harris `tin_cycle` suites and trap-flag `HLT` tests to both CPUs' new `tin_halt_tf` suites.
- Expanded [WAIT coverage](./v2/full/wait/) with interrupted and prefixed cases. Added [interrupted REP string tests](./v2/full/tin_rep_prefix/) for repeated prefixes and restart behavior at `CX=0` and `CX=1`.
- Added [supplemental tests](./v2/full/supplemental/) for `ADD AX,AX` followed by `DAS` (4,096 tests) and for shifts and rotates with large `CL` counts (2,304 tests).
- Added product-negation cases for `REP`/`REPNE`-prefixed `MUL` and memory-operand cases for undefined `FE /2` through `FE /7`.
- Expanded `MOV r/m16,Sreg` (`8C`) tests for documented and reserved register forms. Corrected [8086.csv](./8086.csv) to list register destinations.
- Moved reserved Harris ModR/M encodings into a [dedicated suite](./v2/full_harris_80c86/undefined/tin_cycle/). Expanded carry and overflow coverage for Harris `SETLO` and corrected its test names.
- Added [minimal Harris suites](./v2/minimal_harris_80c86/) and expanded the [Intel minimal suites](./v2/minimal/) with NMI, `HLT`, `WAIT`, and interrupted `REP` cases.
- Corrected flag metadata, final-register statistics, and test format documentation. Added per-directory file, test, and cycle counts to the [root README](./README.md#test-suite-statistics).

## V2.0.0 2026/12/03

### V2 Test Suites

New v2 test suites in MOO 1.2 format:
 
 - Deprecated the V1 suites.
 - Added the Intel P80C86A-2 [core suite](./v2/full/core/).
 - Added [cycle-timed tests](./v2/full/tin_cycle/) for the trap flag, `INTR`, and `NMI`.
 - Added [trap and interrupt tests for instruction-accurate emulators](./v2/full/tin_instruction/).
 - Added [minimal suites](./v2/minimal/) for CI.
 - Added a [suite for reserved ModR/M encodings and undefined register forms](./v2/full/undefined/).
 - Added [cycle-timed trap and interrupt tests for the Harris CP80C86-2](./v2/full_harris_80c86/tin_cycle/).
 - Added `POP CS` tests.
 - Added tests with the `LOCK` prefix.
 - Added `REP`-prefixed `IMUL` tests.
 - Added tests for waking from `HLT` in the cycle-timed suite.
 - Added [tests for resuming interrupted `REP`-prefixed string instructions](./v2/full/tin_rep_prefix/).
 - Added 5,000 standalone [`WAIT` tests](./v2/full/wait/) with the Arduino driving the `TEST` pin.
 - Added [`SETLO` tests for the Harris CP80C86-2](./v2/full_harris_80c86/setlo/).
 - Added [WaveDrom galleries](./v2/wavedrom_gallery/) for core, `HLT`, and `WAIT` traces.

## V1.0.1 2025/11/02
 - Updated README.md
 - Updated metadata.json to add flag mask for **D2** and **D3** opcodes.

## V1.0.0 2025/06/08 
 - Uploaded initial set