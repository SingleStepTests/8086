# Harris 80C86 SETLO

While fuzzing 8086 variants, I found an undocumented instruction on the Harris CP80C86-2 at the opcodes Intel uses for `SETMO` and `SETMOC`. I named it **SETLO** (Set Low Ones). 

[Original VCFed forum post](https://forum.vcfed.org/index.php?threads/the-harris-80c86-setlo-instruction.1260001/)

One iteration replaces the operand `x` with `x ^ (x - 1)`, truncated to the operand width. For a nonzero input, the result is a mask covering bit 0 through the lowest set bit, just like the mask produced by the much later [`BLSMSK`](https://www.felixcloutier.com/x86/blsmsk) instruction. An input of zero produces all ones.

The `CL` forms feed each result back into the next iteration. For example, with a byte operand of `58h` and `CL == 2`, the first iteration produces `0Fh` and the second produces `01h`. 

When `CL == 0`, the operand and flags are unchanged.

Each iteration sets `CF` if its input is nonzero, `AF` if the low nibble is nonzero, and `OF` if the input equals `80h` (byte) or `8000h` (word). It clears `ZF`, takes `SF` from the result's sign bit, and sets `PF` for even parity in the low byte of the result.

## Pseudocode

```
tempCOUNT := COUNT;
tempVALUE := DEST;
operandMASK := (2^OperandSize) - 1;
signBIT := 2^(OperandSize - 1);

WHILE (tempCOUNT != 0)
DO
    oldVALUE := tempVALUE;
    tempVALUE := (oldVALUE XOR (oldVALUE - 1)) AND operandMASK;

    CF := (oldVALUE != 0);
    AF := ((oldVALUE AND 0FH) != 0);
    OF := (oldVALUE = signBIT);
    SF := MSB(tempVALUE);
    ZF := 0;
    PF := EvenParity(tempVALUE[7:0]);

    tempCOUNT := tempCOUNT - 1;
OD;

DEST := tempVALUE;
```

## SETLO SSTs

5000 tests of random `SETLO` were captured. The `D2` and `D3` forms have 2 extra tests with injected `CL == 255`.

| Capture                      | Operand | Iterations | Tests |
| ---------------------------- | ------- | ---------- | ----: |
| [D0.6.MOO.gz](./D0.6.MOO.gz) | Byte    | 1          | 5,000 |
| [D1.6.MOO.gz](./D1.6.MOO.gz) | Word    | 1          | 5,000 |
| [D2.6.MOO.gz](./D2.6.MOO.gz) | Byte    | `CL`       | 5,002 |
| [D3.6.MOO.gz](./D3.6.MOO.gz) | Word    | `CL`       | 5,002 |
