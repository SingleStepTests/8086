# Interrupted REP prefix tests

The original 4,400 captures are retained unchanged. An additional 1,800 captures
(180 per string opcode) bring the suite to 6,200 tests. The additions use CX=0,
1 or 8, both DF values, and TF/INTR/NMI separately. External-interrupt cases
cover empty and prefilled queues; TF cases use an empty queue.

Added prefix patterns: F2; F3; F2 F3 F0 3E; 26 F0 F3 3E; F3 F2 26 F0;
F2 F3 F3 F3 26 F0. This includes duplicate REP prefixes and four/six-byte chains.

In these directed captures, CX=0 performs no string operation and saves the IP
after the instruction, with SI/DI and stacked FLAGS unchanged. With initial
CX=1 or 8, one iteration completes and the saved IP is two bytes before the
end of the instruction. CX=1 therefore reaches zero yet still takes the rewind
path when interrupted at this point. These are observations, not synthesized results.

Every added capture independently replayed on the Intel 80C86. Source file
indices 0–439 and their hashes are unchanged. The minimal counterpart was
reselected to retain the new prefix/CX and restart behavior.
