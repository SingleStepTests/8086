# Trap flag and HLT

192 MOO 1.2 captures of `POPF; HLT`, `POP SS; HLT`, `MOV SS,AX; HLT`, and
`NOP; HLT`. 

`POPF` loads `TF`=`1`; the other sequences start with `TF`=`1`. All cases
schedule `INTR`, `NMI` or both, with `IF` set. 

Both IP alignments are represented.

Timing sweeps include assertions before, at and after the `HALT` bus indication,
measured in a corresponding `TF`-clear baseline, through 100 clocks after `HALT`.

Run the complete byte sequence without resetting between instructions, and
replay `CYCL` pin levels.

Some tests take an interrupt/trap before `HLT`, or consume `HLT` without issuing
its `HALT` bus indication.

`POPF` cases also include an actual `HALT` bus cycle with `TF` set before the 
wake-up.

When a trap terminates the capture before a scheduled external input, that
later input is absent from `CYCL` and is not part of replay.

Nested events can occur. MOO 1.2's `EXCP` chunk describes the detected final 
exception frame; the complete bus trace retains earlier entries. Do not 
interpret that single `EXCP` field as a complete list of exception events. 

