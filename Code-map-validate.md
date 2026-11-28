# Code map: `traceconomics.validate`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`9033836`](https://github.com/agardelakos/traceconomics/commit/9033836dd3863687364b72415d480463a479d1e6).

What the tests run comes from the coverage of commit [`fe512b5`](https://github.com/agardelakos/traceconomics/commit/fe512b51e201161d517e4e7e0ce91e5b4fb32c65), an earlier commit than this page's: the code may have moved since. A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.validate`](Code-validate) · [`traceconomics.validate`](#traceconomicsvalidate) · [`traceconomics.validate.compare`](#traceconomicsvalidatecompare) · [`traceconomics.validate.v1`](#traceconomicsvalidatev1) · [`traceconomics.validate.v1_cpi`](#traceconomicsvalidatev1_cpi)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-validate-dark.svg"><img src="code-map-validate-light.svg" alt="Stacked bars: the lines of each module of validate, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| compare.py | 73 | 15% | 38% | 40% | 7% |
| v1.py | 34 |  | 65% | 35% |  |
| v1\_cpi.py | 52 |  | 71% | 27% | 2% |

## `traceconomics.validate`

[docs](Code-validate#traceconomicsvalidate) · [src/traceconomics/validate/__init__.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/validate/__init__.py)

_No lines with code._

## `traceconomics.validate.compare`

[docs](Code-validate#traceconomicsvalidatecompare) · [src/traceconomics/validate/compare.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/validate/compare.py)

- class `Comparison` · tests: unit 1, integration 10
  - `passed` · tests: unit 1, integration 10
  - `summary` · tests: unit 1, integration 3
- `compare` · tests: integration 15
- `repeated_baskets` · tests: unit 1, integration 14
- `behind` · tests: unit 2, integration 3

**Tests:** 73 lines with code: run by unit tests 11, by integration tests only 28, imported only 29, no test 5 (lines [54](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/validate/compare.py#L54), [69–70](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/validate/compare.py#L69-L70), [77](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/validate/compare.py#L77), [95](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/validate/compare.py#L95)).

<details><summary>Test cases that run it: unit 3, integration 16</summary>

Unit:

- [PY-CLI-049](Tests-pytest#py-cli-049) check v1-cpi fails when the store holds a month the check didn't reach
- [PY-VONE-006](Tests-pytest#py-vone-006) only the years in the checked range that repeat the year before's weights are named
- [PY-VONE-007](Tests-pytest#py-vone-007) a check that stopped before the store's newest month fails

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.validate.v1`

[docs](Code-validate#traceconomicsvalidatev1) · [src/traceconomics/validate/v1.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/validate/v1.py)

- `load` · tests: integration 8
- `run` · tests: integration 7

**Tests:** 34 lines with code: run by unit tests 0, by integration tests only 22, imported only 12, no test 0.

<details><summary>Test cases that run it: integration 8</summary>

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.validate.v1_cpi`

[docs](Code-validate#traceconomicsvalidatev1_cpi) · [src/traceconomics/validate/v1_cpi.py](https://github.com/agardelakos/traceconomics/blob/9033836dd3863687364b72415d480463a479d1e6/src/traceconomics/validate/v1_cpi.py)

- `archived_files` · tests: integration 1
- `assemble` · tests: integration 7
- `run` · tests: integration 7
- `run_archive` · tests: integration 1

**Tests:** 52 lines with code: run by unit tests 0, by integration tests only 37, imported only 14, no test 1 (lines [32](https://github.com/agardelakos/traceconomics/blob/fe512b51e201161d517e4e7e0ce91e5b4fb32c65/src/traceconomics/validate/v1_cpi.py#L32)).

<details><summary>Test cases that run it: integration 7</summary>

Integration:

- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it

</details>
