# Code map: `traceconomics.group_inflation`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074).

What the tests run comes from the coverage of commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.group_inflation`](Code-group_inflation) · [`traceconomics.group_inflation`](#traceconomicsgroup_inflation) · [`traceconomics.group_inflation.attribution`](#traceconomicsgroup_inflationattribution) · [`traceconomics.group_inflation.availability`](#traceconomicsgroup_inflationavailability) · [`traceconomics.group_inflation.benchmarks`](#traceconomicsgroup_inflationbenchmarks) · [`traceconomics.group_inflation.checks`](#traceconomicsgroup_inflationchecks) · [`traceconomics.group_inflation.combinations`](#traceconomicsgroup_inflationcombinations) · [`traceconomics.group_inflation.combos_check`](#traceconomicsgroup_inflationcombos_check) · [`traceconomics.group_inflation.contributions`](#traceconomicsgroup_inflationcontributions) · [`traceconomics.group_inflation.index`](#traceconomicsgroup_inflationindex) · [`traceconomics.group_inflation.originals`](#traceconomicsgroup_inflationoriginals) · [`traceconomics.group_inflation.output`](#traceconomicsgroup_inflationoutput) · [`traceconomics.group_inflation.prices`](#traceconomicsgroup_inflationprices) · [`traceconomics.group_inflation.schedule`](#traceconomicsgroup_inflationschedule) · [`traceconomics.group_inflation.weights_check`](#traceconomicsgroup_inflationweights_check) · [`traceconomics.group_inflation.weights_used`](#traceconomicsgroup_inflationweights_used)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-group_inflation-dark.svg"><img src="code-map-group_inflation-light.svg" alt="Stacked bars: the lines of each module of group_inflation, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| attribution.py | 69 | 75% |  | 23% | 1% |
| availability.py | 109 | 69% | 2% | 29% |  |
| benchmarks.py | 138 | 75% |  | 25% | 1% |
| checks.py | 131 | 76% |  | 24% |  |
| combinations.py | 30 | 67% | 27% |  | 7% |
| combos\_check.py | 99 |  | 76% | 24% |  |
| contributions.py | 48 | 90% |  | 10% |  |
| index.py | 72 | 53% |  | 47% |  |
| originals.py | 87 | 80% |  | 16% | 3% |
| output.py | 193 | 40% | 54% |  | 6% |
| prices.py | 80 | 79% |  | 15% | 6% |
| schedule.py | 76 | 66% |  | 34% |  |
| weights\_check.py | 34 | 68% | 6% | 26% |  |
| weights\_used.py | 105 | 66% |  | 34% |  |

## `traceconomics.group_inflation`

[docs](Code-group_inflation#traceconomicsgroup_inflation) · [src/traceconomics/group_inflation/__init__.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/__init__.py)

_No lines with code._

## `traceconomics.group_inflation.attribution`

[docs](Code-group_inflation#traceconomicsgroup_inflationattribution) · [src/traceconomics/group_inflation/attribution.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/attribution.py)

- `at_level` · tests: unit 2
- `gap` · tests: unit 1
- `v5_bruegel` · tests: unit 2
- `v5_kepe` · tests: unit 1

**Tests:** 69 lines with code: run by unit tests 52, by integration tests only 0, imported only 16, no test 1 (lines [36](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/attribution.py#L36)).

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-BENCH-002](Tests-pytest#py-bench-002) baskets are cut to one level of the tree
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-011](Tests-pytest#py-bench-011) V5 walks from KEPE's published gap to our default
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error

</details>

## `traceconomics.group_inflation.availability`

[docs](Code-group_inflation#traceconomicsgroup_inflationavailability) · [src/traceconomics/group_inflation/availability.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/availability.py)

- class `Summary` · tests: unit 2, integration 7
  - `of` · tests: unit 2, integration 7
- `footnotes` · tests: unit 2, integration 7
- `build` · tests: unit 2, integration 7
- `identical` · tests: unit 2, integration 7
- `write` · tests: unit 1, integration 7

**Tests:** 109 lines with code: run by unit tests 75, by integration tests only 2, imported only 32, no test 0.

<details><summary>Test cases that run it: unit 2, integration 7</summary>

Unit:

- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.benchmarks`

[docs](Code-group_inflation#traceconomicsgroup_inflationbenchmarks) · [src/traceconomics/group_inflation/benchmarks.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/benchmarks.py)

- `hbs_structure` · tests: unit 5
- `bruegel_published` · tests: unit 4
- class `V4Result` · tests: unit 2
  - `worst_month_gap` · tests: unit 2
  - `worst_annual_gap` · tests: unit 2
  - `passed` · tests: unit 2
- `bruegel_rebuild` · tests: unit 2
- `v4_bruegel` · tests: unit 1
- `kepe_published` · tests: unit 3
- `kepe_rule` · tests: unit 1
- `divisions_only` · tests: unit 3
- `v4_kepe` · tests: unit 1

**Tests:** 138 lines with code: run by unit tests 103, by integration tests only 0, imported only 34, no test 1 (lines [192](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/benchmarks.py#L192)).

<details><summary>Test cases that run it: unit 12</summary>

Unit:

- [PY-BENCH-001](Tests-pytest#py-bench-001) KEPE's timing uses the same year's survey, then the one two years before
- [PY-BENCH-002](Tests-pytest#py-bench-002) baskets are cut to one level of the tree
- [PY-BENCH-003](Tests-pytest#py-bench-003) KEPE's published figures are on file
- [PY-BENCH-004](Tests-pytest#py-bench-004) Bruegel's weights are the Greek three-digit per-mille shares of one survey wave
- [PY-BENCH-005](Tests-pytest#py-bench-005) Bruegel's published figure 1 is read month by month
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-008](Tests-pytest#py-bench-008) a V4 result with nothing compared has no gap
- [PY-BENCH-009](Tests-pytest#py-bench-009) V4 rebuilds KEPE's three groups under both readings of each setting KEPE doesn't state
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-011](Tests-pytest#py-bench-011) V5 walks from KEPE's published gap to our default
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error

</details>

## `traceconomics.group_inflation.checks`

[docs](Code-group_inflation#traceconomicsgroup_inflationchecks) · [src/traceconomics/group_inflation/checks.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/checks.py)

- class `V3Row` · tests: unit 1
  - `weights_effect` · tests: unit 1
  - `timing_effect` · tests: unit 1
- `v3` · tests: unit 1
- class `V6Result`
- `v6` · tests: unit 2
- `v_prices` · tests: unit 1
- `seam` · tests: unit 1

**Tests:** 131 lines with code: run by unit tests 100, by integration tests only 0, imported only 31, no test 0.

<details><summary>Test cases that run it: unit 5</summary>

Unit:

- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-004](Tests-pytest#py-mchk-004) V3 compares the official CPI with our two rungs year by year
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices

</details>

## `traceconomics.group_inflation.combinations`

[docs](Code-group_inflation#traceconomicsgroup_inflationcombinations) · [src/traceconomics/group_inflation/combinations.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/combinations.py)

- `settings` · tests: unit 3, integration 3
- `label` · tests: unit 5, integration 1
- `iterate` · tests: unit 1, integration 3

**Tests:** 30 lines with code: run by unit tests 20, by integration tests only 8, imported only 0, no test 2 (lines [65](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/combinations.py#L65), [70](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/combinations.py#L70)).

<details><summary>Test cases that run it: unit 5, integration 4</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BANDS-006](Tests-pytest#py-bands-006) a bands run prepares each survey once, and every option's replicates get that survey's calibration
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-COMBO-001](Tests-pytest#py-combo-001) 48 settings, with the default first

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-044](Tests-pytest#py-cli-044) consistency run prints each check's count and writes the results
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.group_inflation.combos_check`

[docs](Code-group_inflation#traceconomicsgroup_inflationcombos_check) · [src/traceconomics/group_inflation/combos_check.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/combos_check.py)

- `tutoring_identity` · tests: integration 3
- `baseline_identity` · tests: integration 2
- `contribution_identity` · tests: integration 3
- `availability_identity` · tests: integration 4
- `identities` · tests: integration 3
- `where` · tests: integration 7
- `source` · tests: integration 1
- `timing` · tests: integration 1
- `rent` · tests: integration 3
- `tutoring` · tests: integration 1

**Tests:** 99 lines with code: run by unit tests 0, by integration tests only 75, imported only 24, no test 0.

<details><summary>Test cases that run it: integration 10</summary>

Integration:

- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-COMBO-011](Tests-pytest#py-combo-011) a difference between the tutoring options before 2026 breaks their identity
- [PY-COMBO-012](Tests-pytest#py-combo-012) contributions that don't add up to the annual rate break their identity
- [PY-COMBO-013](Tests-pytest#py-combo-013) a written series missing from the availability table breaks its identity
- [PY-COMBO-014](Tests-pytest#py-combo-014) the default is compared with an earlier build, which may hold fewer groups
- [PY-COMBO-015](Tests-pytest#py-combo-015) the price-source and timing reports read each setting's own annual averages
- [PY-COMBO-016](Tests-pytest#py-combo-016) the imputed-rent report gives each group's rent weight and what keeping it changes
- [PY-COMBO-017](Tests-pytest#py-combo-017) the tutoring report gives the newest month's rate and the education weight under both options
- [PY-COMBO-020](Tests-pytest#py-combo-020) the imputed-rent report gives the income fifths grouping B's weight, not another grouping's
- [PY-COMBO-021](Tests-pytest#py-combo-021) the imputed-rent report refuses when one group name is in two of the groupings it shows

</details>

## `traceconomics.group_inflation.contributions`

[docs](Code-group_inflation#traceconomicsgroup_inflationcontributions) · [src/traceconomics/group_inflation/contributions.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/contributions.py)

- `division_links` · tests: unit 3, integration 7
- `ribe` · tests: unit 3, integration 7

**Tests:** 48 lines with code: run by unit tests 43, by integration tests only 0, imported only 5, no test 0.

<details><summary>Test cases that run it: unit 3, integration 7</summary>

Unit:

- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.index`

[docs](Code-group_inflation#traceconomicsgroup_inflationindex) · [src/traceconomics/group_inflation/index.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/index.py)

- class `Series` · tests: unit 8, integration 7
  - `index_unit` · tests: unit 3, integration 7
  - `rates` · tests: unit 6, integration 7
  - `annual_average_rates` · tests: unit 5, integration 7
- `build` · tests: unit 14, integration 10
- `price_blocks` · tests: unit 1
- `build_all` · tests: unit 1

**Tests:** 72 lines with code: run by unit tests 38, by integration tests only 0, imported only 34, no test 0.

<details><summary>Test cases that run it: unit 18, integration 10</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-INDEX-006](Tests-pytest#py-index-006) the default prices are table 07's re-issued blocks, with the original tables' blocks before 2011
- [PY-INDEX-007](Tests-pytest#py-index-007) every published group's series is built once, all on the same prices and baskets
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.originals`

[docs](Code-group_inflation#traceconomicsgroup_inflationoriginals) · [src/traceconomics/group_inflation/originals.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/originals.py)

- `read` · tests: unit 2
- `on_base_2009` · tests: unit 2
- `to_2018` · tests: unit 2
- `blocks` · tests: unit 1

**Tests:** 87 lines with code: run by unit tests 70, by integration tests only 0, imported only 14, no test 3 (lines [68](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/originals.py#L68), [119–120](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/originals.py#L119-L120)).

<details><summary>Test cases that run it: unit 6</summary>

Unit:

- [PY-ORIG-001](Tests-pytest#py-orig-001) the 2005-based file is put on the 2009 base
- [PY-ORIG-002](Tests-pytest#py-orig-002) a subclass takes its class's row, else its group's, else its division's
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-004](Tests-pytest#py-orig-004) needing December 2009, a subclass takes only a row that has it
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-ORIG-006](Tests-pytest#py-orig-006) a missing original table is named

</details>

## `traceconomics.group_inflation.output`

[docs](Code-group_inflation#traceconomicsgroup_inflationoutput) · [src/traceconomics/group_inflation/output.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/output.py)

- `code_fingerprint` · tests: unit 2, integration 7
- `quality` · tests: unit 5, integration 8
- `is_default_row` · tests: integration 8
- `published_weights` · tests: unit 4, integration 8
- `series_rows` · tests: unit 3, integration 8
- `gap_rows` · tests: unit 1, integration 8
- `setting_of` · tests: unit 2, integration 8
- `iter_rows` · tests: unit 2, integration 8
- `rows` · tests: unit 2, integration 6
- class `Writer` · tests: integration 8
  - `add` · tests: integration 8
  - `close` · tests: integration 8
- `parquet_connection` · tests: unit 1, integration 13
- `write_validation` · tests: integration 6
- `write_metadata` · tests: unit 1, integration 7
- `write` · tests: integration 5
- `manifest` · tests: integration 3

**Tests:** 193 lines with code: run by unit tests 77, by integration tests only 104, imported only 0, no test 12 (lines [322–330](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/output.py#L322-L330), [334](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/output.py#L334), [342](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/output.py#L342), [380](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/output.py#L380)).

<details><summary>Test cases that run it: unit 9, integration 13</summary>

Unit:

- [PY-COMBO-002](Tests-pytest#py-combo-002) quality flags follow the price source
- [PY-COMBO-003](Tests-pytest#py-combo-003) small cells are published only inside a rest row
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-007](Tests-pytest#py-combo-007) the code fingerprint ignores line endings
- [PY-COMBO-008](Tests-pytest#py-combo-008) the published metadata has LF line endings
- [PY-COMBO-009](Tests-pytest#py-combo-009) Parquet is written with one thread
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-004](Tests-pytest#py-index-004) values resting on ELSTAT's original tables are flagged

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-COMBO-011](Tests-pytest#py-combo-011) a difference between the tutoring options before 2026 breaks their identity
- [PY-COMBO-012](Tests-pytest#py-combo-012) contributions that don't add up to the annual rate break their identity
- [PY-COMBO-014](Tests-pytest#py-combo-014) the default is compared with an earlier build, which may hold fewer groups
- [PY-COMBO-020](Tests-pytest#py-combo-020) the imputed-rent report gives the income fifths grouping B's weight, not another grouping's
- [PY-COMBO-021](Tests-pytest#py-combo-021) the imputed-rent report refuses when one group name is in two of the groupings it shows
- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.prices`

[docs](Code-group_inflation#traceconomicsgroup_inflationprices) · [src/traceconomics/group_inflation/prices.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/prices.py)

- `cpi_blocks` · tests: unit 3, integration 1
- `year_ratio` · tests: unit 13, integration 10
- `update_factor` · tests: unit 18, integration 10
- `hicp_blocks` · tests: unit 1

**Tests:** 80 lines with code: run by unit tests 63, by integration tests only 0, imported only 12, no test 5 (lines [30–31](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/prices.py#L30-L31), [100](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/prices.py#L100), [118–119](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/prices.py#L118-L119)).

<details><summary>Test cases that run it: unit 23, integration 10</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-PRICES-001](Tests-pytest#py-prices-001) each year keeps its own December and borrows one only when missing
- [PY-PRICES-002](Tests-pytest#py-prices-002) two table 07 files for one year are refused
- [PY-PRICES-003](Tests-pytest#py-prices-003) the price update is chained through each December
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-012](Tests-pytest#py-prices-012) HICP blocks keep an item only for years it fully prices
- [PY-PRICES-013](Tests-pytest#py-prices-013) a year's ratio is its December-to-December rise
- [PY-PRICES-014](Tests-pytest#py-prices-014) final weights are updated over one year only

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.schedule`

[docs](Code-group_inflation#traceconomicsgroup_inflationschedule) · [src/traceconomics/group_inflation/schedule.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/schedule.py)

- class `Entry` · tests: unit 1
  - `price_update_from` · tests: unit 1
- `releases` · tests: unit 16, integration 11
- `rule_n` · tests: unit 17, integration 10
- `elstat_rule` · tests: unit 1
- `rule_f` · tests: unit 6, integration 2
- `rule_u` · tests: unit 5, integration 6
- `unusable` · tests: unit 29, integration 10
- `held_for_rule` · tests: unit 15, integration 10
- `with_stand_ins` · tests: unit 15, integration 10

**Tests:** 76 lines with code: run by unit tests 50, by integration tests only 0, imported only 26, no test 0.

<details><summary>Test cases that run it: unit 37, integration 11</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SCHED-001](Tests-pytest#py-sched-001) final weights where the year before is held, else the newest out in January
- [PY-SCHED-002](Tests-pytest#py-sched-002) with no survey out in time, the schedule is empty
- [PY-SCHED-003](Tests-pytest#py-sched-003) the package's release dates load
- [PY-SCHED-004](Tests-pytest#py-sched-004) rule F's fixed lag starts at the first held survey and never revises
- [PY-SCHED-005](Tests-pytest#py-sched-005) rule F's 2026 equals rule N's first estimate on the package's dates
- [PY-SCHED-006](Tests-pytest#py-sched-006) rule U uses the same year and stops at the newest survey
- [PY-SCHED-007](Tests-pytest#py-sched-007) a missing survey ends rule F rather than skipping a year
- [PY-SCHED-010](Tests-pytest#py-sched-010) wherever a rule would use the 2010 survey for a grouping ranked by income, the 2009 survey stands in
- [PY-SCHED-011](Tests-pytest#py-sched-011) ELSTAT's own rule weights each year with the survey two years before, until one is missing
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEDATA-007](Tests-pytest#py-sitedata-007) the made-up outputs pass the build's weights check
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.group_inflation.weights_check`

[docs](Code-group_inflation#traceconomicsgroup_inflationweights_check) · [src/traceconomics/group_inflation/weights_check.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/weights_check.py)

- `expected` · tests: unit 3, integration 1
- `held_surveys` · tests: integration 1
- `check` · tests: unit 2, integration 1

**Tests:** 34 lines with code: run by unit tests 23, by integration tests only 2, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 3, integration 1</summary>

Unit:

- [PY-WCHK-001](Tests-pytest#py-wchk-001) rule N, restated: final from survey y-1 if held, else the newest survey out before 1 January
- [PY-WCHK-002](Tests-pytest#py-wchk-002) outputs whose newest year follows rule N pass, and other timing rules are not judged
- [PY-WCHK-003](Tests-pytest#py-wchk-003) a wrong weights switch in the newest year fails the check, naming the group and what rule N gives

Integration:

- [PY-SITEDATA-007](Tests-pytest#py-sitedata-007) the made-up outputs pass the build's weights check

</details>

## `traceconomics.group_inflation.weights_used`

[docs](Code-group_inflation#traceconomicsgroup_inflationweights_used) · [src/traceconomics/group_inflation/weights_used.py](https://github.com/agardelakos/traceconomics/blob/a620eae11757c5d75b63929d4df959c74b90f074/src/traceconomics/group_inflation/weights_used.py)

- class `Basket` · tests: unit 21, integration 10
  - `leaves` · tests: unit 21, integration 10
- `has_index` · tests: unit 9, integration 3
- `pricing_map` · tests: unit 20, integration 10
- class `Used`
- `tutoring_fraction` · tests: unit 13, integration 10
- `exclude_tutoring` · tests: unit 6, integration 2
- `weights_used` · tests: unit 18, integration 10
- `load_baskets` · tests: unit 1

**Tests:** 105 lines with code: run by unit tests 69, by integration tests only 0, imported only 36, no test 0.

<details><summary>Test cases that run it: unit 26, integration 10</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-INDEX-008](Tests-pytest#py-index-008) the stored baskets are each share's and tier's newest row, for the setting asked for
- [PY-PRICES-004](Tests-pytest#py-prices-004) which index prices each leaf
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-007](Tests-pytest#py-prices-007) imputed rent is priced with actual rents even when its cell is small
- [PY-PRICES-008](Tests-pytest#py-prices-008) tutoring's fraction and exclusion with a COICOP 2018 survey
- [PY-PRICES-009](Tests-pytest#py-prices-009) tutoring exclusion with an older survey uses the group's split
- [PY-PRICES-010](Tests-pytest#py-prices-010) a tutoring split of 1 leaves zero, not negative, weights
- [PY-PRICES-011](Tests-pytest#py-prices-011) tutoring is left out only from 2026
- [PY-PRICES-015](Tests-pytest#py-prices-015) a small tutoring split is covered by tutoring's own leaf alone
- [PY-PRICES-016](Tests-pytest#py-prices-016) leaving tutoring out of an older survey needs its split
- [PY-PRICES-017](Tests-pytest#py-prices-017) a basket's leaves are exactly the definition's, in the same order

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>
