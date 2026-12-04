## V2.0.0 2026/12/03

### V2 Test Suites

New v2 test suites in MOO 1.2 format:
 
 - Deprecated the V1 suites.
 - Added the Intel P80C86A-2 [core suite](./v2/core/).
 - Added [cycle-timed tests](./v2/tin_cycle/) for the trap flag, `INTR`, and `NMI`.
 - Added [trap and interrupt tests for instruction-accurate emulators](./v2/tin_instruction/).
 - Added [minimal suites](./v2_minimal/) for CI.
 - Added a [suite for reserved ModR/M encodings and undefined register forms](./v2_undefined/).
 - Added [cycle-timed trap and interrupt tests for the Harris CP80C86-2](./v2_harris_80c86/tin_cycle/).
 - Added `POP CS` tests.
 - Added tests with the `LOCK` prefix.
 - Added `REP`-prefixed `IMUL` tests.
 - Added tests for waking from `HLT` in the cycle-timed suite.
 - Added [tests for resuming interrupted `REP`-prefixed string instructions](./v2/tin_rep_prefix/).
 - Added 5,000 standalone [`WAIT` tests](./v2/wait/) with the Arduino driving the `TEST` pin.
 - Added [`SETLO` tests for the Harris CP80C86-2](./v2_harris_80c86/setlo/).
 - Added [WaveDrom galleries](./v2_wavedrom_gallery/) for core, `HLT`, and `WAIT` traces.

## V1.0.1 2025/11/02
 - Updated README.md
 - Updated metadata.json to add flag mask for **D2** and **D3** opcodes.

## V1.0.0 2025/06/08 
 - Uploaded initial set