# Code map: `traceconomics.consistency`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`c95ddf2`](https://github.com/agardelakos/traceconomics/commit/c95ddf22863b169d6059c07be9babee55ae8c1d3).

What the tests run comes from the coverage of commit [`c95ddf2`](https://github.com/agardelakos/traceconomics/commit/c95ddf22863b169d6059c07be9babee55ae8c1d3). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.consistency`](Code-consistency) · [`traceconomics.consistency`](#traceconomicsconsistency) · [`traceconomics.consistency.cpi`](#traceconomicsconsistencycpi) · [`traceconomics.consistency.hbs`](#traceconomicsconsistencyhbs) · [`traceconomics.consistency.questions`](#traceconomicsconsistencyquestions) · [`traceconomics.consistency.rebuilds`](#traceconomicsconsistencyrebuilds) · [`traceconomics.consistency.record`](#traceconomicsconsistencyrecord) · [`traceconomics.consistency.run`](#traceconomicsconsistencyrun)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-consistency-dark.svg"><img src="code-map-consistency-light.svg" alt="Stacked bars: the lines of each module of consistency, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| cpi.py | 42 | 67% |  | 33% |  |
| hbs.py | 103 | 67% | 7% | 26% |  |
| questions.py | 60 | 60% | 10% | 30% |  |
| rebuilds.py | 34 | 74% |  | 26% |  |
| record.py | 63 | 40% |  | 60% |  |
| run.py | 60 | 70% | 5% | 23% | 2% |

## `traceconomics.consistency`

[docs](Code-consistency#traceconomicsconsistency) · [src/traceconomics/consistency/__init__.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/__init__.py)

_No lines with code._

## `traceconomics.consistency.cpi`

[docs](Code-consistency#traceconomicsconsistencycpi) · [src/traceconomics/consistency/cpi.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/cpi.py)

- `table05` · tests: unit 1
- `own_index` · tests: unit 1
- `rebuilt` · tests: unit 1
- `checks` · tests: unit 1

**Tests:** 42 lines with code: run by unit tests 28, by integration tests only 0, imported only 14, no test 0.

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-002](Tests-pytest#py-m5-002) our rate from table 07 uses each year's own file, with the year before's for the year-ago month
- [PY-M5-017](Tests-pytest#py-m5-017) table 05 is read from the store: the newest version of each month, rates in percent, withdrawn rows left out
- [PY-M5-019](Tests-pytest#py-m5-019) the CPI checks compare table 05's rates with its own index, then with ours from table 07

</details>

## `traceconomics.consistency.hbs`

[docs](Code-consistency#traceconomicsconsistencyhbs) · [src/traceconomics/consistency/hbs.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/hbs.py)

- class `Question` · tests: unit 6, integration 2
  - `summary` · tests: unit 6, integration 2
- `household_types` · tests: unit 1, integration 1
- `spending` · tests: unit 1, integration 1
- `load_spending` · tests: unit 1
- `income_limits` · tests: unit 1, integration 2
- `load_types` · tests: unit 1
- `load_limits` · tests: integration 1

**Tests:** 103 lines with code: run by unit tests 69, by integration tests only 7, imported only 27, no test 0.

<details><summary>Test cases that run it: unit 9, integration 2</summary>

Unit:

- [PY-M5-006](Tests-pytest#py-m5-006) household types: shares within one point agree, an unusable ELSTAT year is kept and never agrees
- [PY-M5-007](Tests-pytest#py-m5-007) income limits: each survey's limits keyed by the year its incomes describe
- [PY-M5-008](Tests-pytest#py-m5-008) renters: each source's share of households or persons renting, by year
- [PY-M5-009](Tests-pytest#py-m5-009) a question with one source is left out; AADE's figures go in unchanged
- [PY-M5-010](Tests-pytest#py-m5-010) rent's weight: the indices' per mille and the national accounts' share become percent
- [PY-M5-011](Tests-pytest#py-m5-011) rent change: each survey's average rent per renting household, as an index with 2015 = 100
- [PY-M5-012](Tests-pytest#py-m5-012) the files' attribution names every publisher and every Eurostat dataset the questions draw on
- [PY-M5-013](Tests-pytest#py-m5-013) the spending check: figures to the cent agree, excused items are counted apart, and a year weighted differently links its differences to the finding
- [PY-M5-018](Tests-pytest#py-m5-018) the household types table is read from the store by year, type and measure

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums

</details>

## `traceconomics.consistency.questions`

[docs](Code-consistency#traceconomicsconsistencyquestions) · [src/traceconomics/consistency/questions.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/questions.py)

- `renters` · tests: unit 1, integration 1
- `rent_paid` · tests: integration 1
- `household_income` · tests: unit 1, integration 1
- `unemployment` · tests: unit 1, integration 1
- `rent_weight` · tests: unit 1, integration 1
- `rent_change` · tests: unit 1, integration 1
- `all_questions` · tests: integration 1

**Tests:** 60 lines with code: run by unit tests 36, by integration tests only 6, imported only 18, no test 0.

<details><summary>Test cases that run it: unit 4, integration 1</summary>

Unit:

- [PY-M5-008](Tests-pytest#py-m5-008) renters: each source's share of households or persons renting, by year
- [PY-M5-009](Tests-pytest#py-m5-009) a question with one source is left out; AADE's figures go in unchanged
- [PY-M5-010](Tests-pytest#py-m5-010) rent's weight: the indices' per mille and the national accounts' share become percent
- [PY-M5-011](Tests-pytest#py-m5-011) rent change: each survey's average rent per renting household, as an index with 2015 = 100

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.consistency.rebuilds`

[docs](Code-consistency#traceconomicsconsistencyrebuilds) · [src/traceconomics/consistency/rebuilds.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/rebuilds.py)

- `from_validation` · tests: unit 3, integration 1
- `cpi` · tests: unit 1
- `hicp` · tests: unit 1

**Tests:** 34 lines with code: run by unit tests 25, by integration tests only 0, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 3, integration 1</summary>

Unit:

- [PY-M5-005](Tests-pytest#py-m5-005) a rebuilt rate off by more than 0.1 points is a finding, not rounding
- [PY-M5-014](Tests-pytest#py-m5-014) the CPI rebuilt from table 07: each month the validation compared, labelled
- [PY-M5-015](Tests-pytest#py-m5-015) the HICP rebuilt: only the finest detail is published, and nothing without both files

Integration:

- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding

</details>

## `traceconomics.consistency.record`

[docs](Code-consistency#traceconomicsconsistencyrecord) · [src/traceconomics/consistency/record.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/record.py)

- class `Explanation`
- class `Comparison` · tests: unit 5, integration 4
  - `difference` · tests: unit 5, integration 4
- class `Check` · tests: unit 6, integration 4
  - `agree` · tests: unit 6, integration 4
  - `summary` · tests: unit 6, integration 4
- `load_explanations` · tests: unit 3
- `explain` · tests: unit 4, integration 1

**Tests:** 63 lines with code: run by unit tests 25, by integration tests only 0, imported only 38, no test 0.

<details><summary>Test cases that run it: unit 9, integration 4</summary>

Unit:

- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-002](Tests-pytest#py-m5-002) our rate from table 07 uses each year's own file, with the year before's for the year-ago month
- [PY-M5-003](Tests-pytest#py-m5-003) the explanations file refuses entries without evidence, without periods, or with a category the code decides
- [PY-M5-004](Tests-pytest#py-m5-004) the results files are the same bytes whatever order the comparisons arrive in
- [PY-M5-005](Tests-pytest#py-m5-005) a rebuilt rate off by more than 0.1 points is a finding, not rounding
- [PY-M5-006](Tests-pytest#py-m5-006) household types: shares within one point agree, an unusable ELSTAT year is kept and never agrees
- [PY-M5-013](Tests-pytest#py-m5-013) the spending check: figures to the cent agree, excused items are counted apart, and a year weighted differently links its differences to the finding
- [PY-M5-014](Tests-pytest#py-m5-014) the CPI rebuilt from table 07: each month the validation compared, labelled
- [PY-M5-016](Tests-pytest#py-m5-016) every check is gathered in a fixed order, a missing part is left out, and a repeated id stops the run

Integration:

- [PY-CLI-044](Tests-pytest#py-cli-044) consistency run prints each check's count and writes the results
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding

</details>

## `traceconomics.consistency.run`

[docs](Code-consistency#traceconomicsconsistencyrun) · [src/traceconomics/consistency/run.py](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/run.py)

- `all_checks` · tests: unit 1
- `all_questions` · tests: integration 1
- `write` · tests: unit 3, integration 3

**Tests:** 60 lines with code: run by unit tests 42, by integration tests only 3, imported only 14, no test 1 (lines [52](https://github.com/agardelakos/traceconomics/blob/c95ddf22863b169d6059c07be9babee55ae8c1d3/src/traceconomics/consistency/run.py#L52)).

<details><summary>Test cases that run it: unit 4, integration 3</summary>

Unit:

- [PY-M5-004](Tests-pytest#py-m5-004) the results files are the same bytes whatever order the comparisons arrive in
- [PY-M5-007](Tests-pytest#py-m5-007) income limits: each survey's limits keyed by the year its incomes describe
- [PY-M5-012](Tests-pytest#py-m5-012) the files' attribution names every publisher and every Eurostat dataset the questions draw on
- [PY-M5-016](Tests-pytest#py-m5-016) every check is gathered in a fixed order, a missing part is left out, and a repeated id stops the run

Integration:

- [PY-CLI-044](Tests-pytest#py-cli-044) consistency run prints each check's count and writes the results
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums

</details>
