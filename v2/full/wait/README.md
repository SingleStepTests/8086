# WAIT with scheduled inputs

5,672 MOO 1.2 captures combine `TEST`/`BUSY` timing with `TF`, `INTR` and `NMI` 
coverage.

Indices 0–4999 retain the original captures and hashes; 5000–5671 add interrupted
and prefixed `WAIT`. Replay raw `CYC`L pin bit 6 for `TEST`/`BUSY` (high waits, 
low permits completion), together with `INTR`/`NMI` and `INIT` flags.

See [Testing WAIT on the 8086](../../../8086_WAIT.md) for capture details, restart
behavior, minimal selection and the existing waveform gallery.
