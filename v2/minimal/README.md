# 8086 V2 minimal suite

[Version guide](../README.md) · [Archive manifest](../manifest.csv) · [Revocation list](../revocation_list.txt)

These are regression selections drawn from the [full Intel suite](../full/). Each row counts only the archives directly in that folder.

The Harris CP80C86-2 has its own [minimal suite](../minimal_harris_80c86/).

| Test directory | Files | Tests | Recorded clocks | Resources |
| --- | ---: | ---: | ---: | --- |
| [core](core/) | 317 | 6,870 | 345,976 | [Index](core/index.csv) · [HTML](core/moo_report.html) · [CSV](core/moo_report.csv) |
| [tin_cycle](tin_cycle/) | 318 | 11,845 | 1,194,976 | [Index](tin_cycle/index.csv) · [HTML](tin_cycle/moo_report.html) · [CSV](tin_cycle/moo_report.csv) |
| [tin_halt_tf](tin_halt_tf/) | 1 | 24 | 2,956 | [Index](tin_halt_tf/index.csv) · [HTML](tin_halt_tf/moo_report.html) · [CSV](tin_halt_tf/moo_report.csv) |
| [tin_instruction](tin_instruction/) | 317 | 9,392 | 831,100 | [Index](tin_instruction/index.csv) · [HTML](tin_instruction/moo_report.html) · [CSV](tin_instruction/moo_report.csv) |
| [tin_rep_prefix](tin_rep_prefix/) | 10 | 960 | 82,628 | [Index](tin_rep_prefix/index.csv) · [HTML](tin_rep_prefix/moo_report.html) · [CSV](tin_rep_prefix/moo_report.csv) |
| [undefined/core](undefined/core/) | 16 | 640 | 17,960 | [Index](undefined/core/index.csv) · [HTML](undefined/core/moo_report.html) · [CSV](undefined/core/moo_report.csv) |
| [undefined/tin_cycle](undefined/tin_cycle/) | 5 | 216 | 15,764 | [Index](undefined/tin_cycle/index.csv) · [HTML](undefined/tin_cycle/moo_report.html) · [CSV](undefined/tin_cycle/moo_report.csv) |
| [undefined/tin_instruction](undefined/tin_instruction/) | 5 | 202 | 12,151 | [Index](undefined/tin_instruction/index.csv) · [HTML](undefined/tin_instruction/moo_report.html) · [CSV](undefined/tin_instruction/moo_report.csv) |
| [wait](wait/) | 1 | 64 | 3,987 | [Index](wait/index.csv) · [HTML](wait/moo_report.html) · [CSV](wait/moo_report.csv) |
| **Total** | **990** | **30,213** | **2,507,498** | |

See the [repository guide](../../README.md) for instructions on running the tests.
