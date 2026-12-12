# Code map: `traceconomics.export`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`f2e02c9`](https://github.com/agardelakos/traceconomics/commit/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c).

What the tests run comes from the coverage of commit [`f2e02c9`](https://github.com/agardelakos/traceconomics/commit/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.export`](Code-export) · [`traceconomics.export`](#traceconomicsexport) · [`traceconomics.export.bibliography`](#traceconomicsexportbibliography) · [`traceconomics.export.calculator`](#traceconomicsexportcalculator) · [`traceconomics.export.labels`](#traceconomicsexportlabels) · [`traceconomics.export.site`](#traceconomicsexportsite) · [`traceconomics.export.skeleton`](#traceconomicsexportskeleton)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-export-dark.svg"><img src="code-map-export-light.svg" alt="Stacked bars: the lines of each module of export, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| bibliography.py | 54 | 59% | 11% | 22% | 7% |
| calculator.py | 85 |  | 78% | 18% | 5% |
| labels.py | 59 | 73% |  | 27% |  |
| site.py | 266 |  | 84% | 16% | <1% |
| skeleton.py | 52 |  | 65% | 31% | 4% |

## `traceconomics.export`

[docs](Code-export#traceconomicsexport) · [src/traceconomics/export/__init__.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/__init__.py)

_No lines with code._

## `traceconomics.export.bibliography`

[docs](Code-export#traceconomicsexportbibliography) · [src/traceconomics/export/bibliography.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/bibliography.py)

- `plain` · tests: unit 2, integration 1
- `parse` · tests: unit 2, integration 1
- `export` · tests: integration 1

**Tests:** 54 lines with code: run by unit tests 32, by integration tests only 6, imported only 12, no test 4 (lines [35](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/bibliography.py#L35), [64–65](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/bibliography.py#L64-L65), [69](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/bibliography.py#L69)).

<details><summary>Test cases that run it: unit 2, integration 1</summary>

Unit:

- [PY-BIBEXP-001](Tests-pytest#py-bibexp-001) fields are read through nested braces with LaTeX markup removed
- [PY-BIBEXP-002](Tests-pytest#py-bibexp-002) the project's bibliography parses completely

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.export.calculator`

[docs](Code-export#traceconomicsexportcalculator) · [src/traceconomics/export/calculator.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/calculator.py)

- `preset_weights` · tests: integration 4
- `ratios` · tests: integration 3
- `rebuild` · tests: integration 3
- `compact` · tests: integration 2
- `build_checked` · tests: integration 1
- `build` · tests: integration 3

**Tests:** 85 lines with code: run by unit tests 0, by integration tests only 66, imported only 15, no test 4 (lines [96](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/calculator.py#L96), [131–133](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/calculator.py#L131-L133)).

<details><summary>Test cases that run it: integration 4</summary>

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series

</details>

## `traceconomics.export.labels`

[docs](Code-export#traceconomicsexportlabels) · [src/traceconomics/export/labels.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/labels.py)

- `clean` · tests: unit 3, integration 1
- `eu_vocabularies` · tests: unit 2, integration 1
- `hbs_table` · tests: unit 2, integration 1
- `build` · tests: unit 2, integration 1

**Tests:** 59 lines with code: run by unit tests 43, by integration tests only 0, imported only 16, no test 0.

<details><summary>Test cases that run it: unit 3, integration 1</summary>

Unit:

- [PY-LABELS-001](Tests-pytest#py-labels-001) a label loses its notation and keeps its kind
- [PY-LABELS-002](Tests-pytest#py-labels-002) EU vocabulary names come first, and ELSTAT capitals take the single child's name
- [PY-LABELS-003](Tests-pytest#py-labels-003) a name only in capitals, or a missing name, stops the export

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.export.site`

[docs](Code-export#traceconomicsexportsite) · [src/traceconomics/export/site.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/site.py)

- `slug` · tests: integration 3
- `bands` · tests: integration 1
- `series_file` · tests: integration 3
- `contributions_file` · tests: integration 1
- `downloads` · tests: integration 3
- `official_rate` · tests: integration 5
- `published_rates` · tests: integration 1
- `official_file` · tests: integration 1
- `pps_factor` · tests: integration 4
- `income_limits_file` · tests: integration 3
- `household_types_file` · tests: integration 1
- `checksums` · tests: integration 3
- `label_sources` · tests: integration 1
- `used_codes` · tests: integration 1
- `export` · tests: integration 1
- `export_m5` · tests: integration 2

**Tests:** 266 lines with code: run by unit tests 0, by integration tests only 223, imported only 42, no test 1 (lines [502](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/site.py#L502)).

<details><summary>Test cases that run it: integration 14</summary>

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEDATA-009](Tests-pytest#py-sitedata-009) each data state's income limits take the income panel's branch the state is for
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-006](Tests-pytest#py-siteexp-006) the official annual rate is computed from the levels in two years' files
- [PY-SITEEXP-007](Tests-pytest#py-siteexp-007) a disagreement with the official rate is reported, not hidden
- [PY-SITEEXP-008](Tests-pytest#py-siteexp-008) our rate and the published one keep their own months
- [PY-SITEEXP-009](Tests-pytest#py-siteexp-009) the official rate refuses a year without the one before
- [PY-SITEEXP-010](Tests-pytest#py-siteexp-010) one EUR/PPS factor for the year, least bent by rounding
- [PY-SITEEXP-011](Tests-pytest#py-siteexp-011) the income limits file names the missing Eurostat dataset
- [PY-SITEEXP-012](Tests-pytest#py-siteexp-012) the PPS factor refuses limits that don't share one
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.export.skeleton`

[docs](Code-export#traceconomicsexportskeleton) · [src/traceconomics/export/skeleton.py](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/skeleton.py)

- `export` · tests: integration 1

**Tests:** 52 lines with code: run by unit tests 0, by integration tests only 34, imported only 16, no test 2 (lines [74](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/skeleton.py#L74), [77](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/src/traceconomics/export/skeleton.py#L77)).

<details><summary>Test cases that run it: integration 1</summary>

Integration:

- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata

</details>
