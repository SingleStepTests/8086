# 8086 V2 tests

Tests suites are available in **full** and **minimal** versions, by chip variant.

Un-suffixed directories represent the default `Intel P80C86A-2` CPU.

The minimal suites are curated selections from the corresponding full suite, so
there is no point in running both.

| CPU              | Collection                                     | MOO 1.2 files |     Tests | Recorded clocks |
| ---------------- | ---------------------------------------------- | ------------: | --------: | --------------: |
| Intel P80C86A-2  | [full/](full/)                                 |         1,007 | 2,077,296 |     113,240,249 |
| Intel P80C86A-2  | [minimal/](minimal/)                           |           990 |    30,213 |       2,507,498 |
| Harris CP80C86-2 | [full_harris_80c86/](full_harris_80c86/)       |           328 |   366,092 |      36,529,632 |
| Harris CP80C86-2 | [minimal_harris_80c86/](minimal_harris_80c86/) |           328 |    12,422 |       1,265,856 |

See the [WaveDrom gallery](wavedrom_gallery/index.html) for example bus traces.

The [archive manifest](manifest.csv) lists every file relative to this directory,
with its test count, recorded clocks, compressed size in bytes and SHA-256.

Before comparing a result, check the test's `HASH` against the
[revocation list](revocation_list.txt). The list uses one hexadecimal hash per line.
Lines starting with `#` are comments.

See the [repository guide](../README.md) for CPU behavior and replay instructions.
