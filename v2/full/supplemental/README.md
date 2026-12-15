# 8086 v2 supplemental tests

These MOO 1.2 files supplement the ordinary randomized single-step corpus.

The `DAS` sequence tests internal CPU state that survives from one instruction
to the next. Execute the complete byte sequence without resetting or 
reinitializing the CPU between instructions, then compare the final state.

## `2F.MOO.gz`: ADD AX,AX; DAS

4,096 tests captured on the Intel 80C86. The instruction bytes are `01 C0 2F`:

```asm
add ax,ax
das
```

The ADD instruction seeds the 8086's internal `tmpaA` register with the initial
AX value. `DAS` must operate on AL without being affected by the stale high byte
of that temporary register. T

The file's `META` mnemonic is `das`; each `NAME` describes both instructions.

This test is a specific regression test for a [bug identified in XTCE-Blue](https://github.com/dbalsom/XTCE-Blue/commit/0bbe67388e6aa53f686a57a84ed667c4023114b4) that the
existing test corpus didn't catch, as each `DAS` test in the core suite executes
from reset with the `tmpA` register intialized to 0.

## `D2.0`–`D3.7`: unmasked large shift counts

2,304 tests (144 in each of 16 files). 

These are single instructions. `CL` is `64`, `128` or `255`; the 8086 executes 
the full eight-bit count without a later-x86 count mask. Operands cover zero, 
one, the sign bit and all ones; register, even-addressed memory and 
odd-addressed memory forms; both initial arithmetic flag patterns; and 
empty/prefilled prefetch queues.

`TF`, `INTR` and `NMI` are not exercised.

Each final state's `RMSK` determines defined flags. Ordinary shift/rotate `OF`
is undefined for these counts; `SETMOC` (`/6`) retains its Intel-specific
defined flags.


