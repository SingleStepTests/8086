# Minimal Harris 80C86 suites

[Version guide](../README.md) · [Archive manifest](../manifest.csv) · [Revocation list](../revocation_list.txt)

A minimal suite for the Harris 80C86 designed to have complete flag coverage, suitable for inclusion
in source repos or CI workflows.

These tests are drawn from the [full Harris suite](../full_harris_80c86/).

| Test directory | Files | Tests | Recorded clocks | Resources |
| --- | ---: | ---: | ---: | --- |
| [setlo](setlo/) | 4 | 205 | 22,572 | [Index](setlo/index.csv) · [HTML](setlo/moo_report.html) · [CSV](setlo/moo_report.csv) |
| [tin_cycle](tin_cycle/) | 318 | 11,962 | 1,224,343 | [Index](tin_cycle/index.csv) · [HTML](tin_cycle/moo_report.html) · [CSV](tin_cycle/moo_report.csv) |
| [tin_halt_tf](tin_halt_tf/) | 1 | 24 | 2,956 | [Index](tin_halt_tf/index.csv) · [HTML](tin_halt_tf/moo_report.html) · [CSV](tin_halt_tf/moo_report.csv) |
| [undefined/tin_cycle](undefined/tin_cycle/) | 5 | 231 | 15,985 | [Index](undefined/tin_cycle/index.csv) · [HTML](undefined/tin_cycle/moo_report.html) · [CSV](undefined/tin_cycle/moo_report.csv) |
| **Total** | **328** | **12,422** | **1,265,856** | |

See the [repository guide](../../README.md) for instructions on running the tests.
