# Code map: `traceconomics.module5`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`9033836`](https://github.com/agardelakos/traceconomics/commit/9033836dd3863687364b72415d480463a479d1e6).

What the tests run comes from the coverage of commit [`fe512b5`](https://github.com/agardelakos/traceconomics/commit/fe512b51e201161d517e4e7e0ce91e5b4fb32c65), an earlier commit than this page's: the code may have moved since. A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.module5`](Code-module5) · [`traceconomics.module5`](#traceconomicsmodule5) · [`traceconomics.module5.cpi`](#traceconomicsmodule5cpi) · [`traceconomics.module5.hbs`](#traceconomicsmodule5hbs) · [`traceconomics.module5.questions`](#traceconomicsmodule5questions) · [`traceconomics.module5.rebuilds`](#traceconomicsmodule5rebuilds) · [`traceconomics.module5.record`](#traceconomicsmodule5record) · [`traceconomics.module5.run`](#traceconomicsmodule5run)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-module5-dark.svg"><img src="code-map-module5-light.svg" alt="Stacked bars: the lines of each module of module5, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| cpi.py | 42 | 67% |  | 33% |  |
| hbs.py | 103 | 67% | 7% | 26% |  |
| questions.py | 60 | 60% | 10% | 30% |  |
| rebuilds.py | 34 | 74% |  | 26% |  |
| record.py | 63 | 40% |  | 60% |  |
| run.py | 60 | 70% | 5% | 23% | 2% |

## `traceconomics.module5`

[docs](Code-module5#traceconomicsmodule5) · [src/traceconomics/module5/__init__.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/__init__.py)

_No lines with code._

## `traceconomics.module5.cpi`

[docs](Code-module5#traceconomicsmodule5cpi) · [src/traceconomics/module5/cpi.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/cpi.py)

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

## `traceconomics.module5.hbs`

[docs](Code-module5#traceconomicsmodule5hbs) · [src/traceconomics/module5/hbs.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/hbs.py)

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

## `traceconomics.module5.questions`

[docs](Code-module5#traceconomicsmodule5questions) · [src/traceconomics/module5/questions.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/questions.py)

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

## `traceconomics.module5.rebuilds`

[docs](Code-module5#traceconomicsmodule5rebuilds) · [src/traceconomics/module5/rebuilds.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/rebuilds.py)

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

## `traceconomics.module5.record`

[docs](Code-module5#traceconomicsmodule5record) · [src/traceconomics/module5/record.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/record.py)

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

- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding

</details>

## `traceconomics.module5.run`

[docs](Code-module5#traceconomicsmodule5run) · [src/traceconomics/module5/run.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/module5/run.py)

- `all_checks` · tests: unit 1
- `all_questions` · tests: integration 1
- `write` · tests: unit 3, integration 3

**Tests:** 60 lines with code: run by unit tests 42, by integration tests only 3, imported only 14, no test 1 (lines [52](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/module5/run.py#L52)).

<details><summary>Test cases that run it: unit 4, integration 3</summary>

Unit:

- [PY-M5-004](Tests-pytest#py-m5-004) the results files are the same bytes whatever order the comparisons arrive in
- [PY-M5-007](Tests-pytest#py-m5-007) income limits: each survey's limits keyed by the year its incomes describe
- [PY-M5-012](Tests-pytest#py-m5-012) the files' attribution names every publisher and every Eurostat dataset the questions draw on
- [PY-M5-016](Tests-pytest#py-m5-016) every check is gathered in a fixed order, a missing part is left out, and a repeated id stops the run

Integration:

- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums

</details>
