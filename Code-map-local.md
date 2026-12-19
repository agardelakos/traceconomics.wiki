# Code map: `traceconomics.local`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`f729c5a`](https://github.com/agardelakos/traceconomics/commit/f729c5ad82da1c79cd7be46cec542304a7c07521).

What the tests run comes from the coverage of commit [`f729c5a`](https://github.com/agardelakos/traceconomics/commit/f729c5ad82da1c79cd7be46cec542304a7c07521). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.local`](Code-local) · [`traceconomics.local`](#traceconomicslocal) · [`traceconomics.local.bands`](#traceconomicslocalbands) · [`traceconomics.local.bootstrap`](#traceconomicslocalbootstrap) · [`traceconomics.local.calibration`](#traceconomicslocalcalibration) · [`traceconomics.local.csv_table`](#traceconomicslocalcsv_table) · [`traceconomics.local.fixed_sums`](#traceconomicslocalfixed_sums) · [`traceconomics.local.groups`](#traceconomicslocalgroups) · [`traceconomics.local.hospital_check`](#traceconomicslocalhospital_check) · [`traceconomics.local.inputs`](#traceconomicslocalinputs) · [`traceconomics.local.mapping`](#traceconomicslocalmapping) · [`traceconomics.local.mapping_check`](#traceconomicslocalmapping_check) · [`traceconomics.local.puf`](#traceconomicslocalpuf) · [`traceconomics.local.sensitivity`](#traceconomicslocalsensitivity) · [`traceconomics.local.shares`](#traceconomicslocalshares) · [`traceconomics.local.silc`](#traceconomicslocalsilc) · [`traceconomics.local.survey_tables`](#traceconomicslocalsurvey_tables) · [`traceconomics.local.tenure_check`](#traceconomicslocaltenure_check) · [`traceconomics.local.v2`](#traceconomicslocalv2) · [`traceconomics.local.weights`](#traceconomicslocalweights)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-local-dark.svg"><img src="code-map-local-light.svg" alt="Stacked bars: the lines of each module of local, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| bands.py | 167 | 77% |  | 20% | 3% |
| bootstrap.py | 112 | 74% |  | 25% | 1% |
| calibration.py | 71 | 62% |  | 38% |  |
| csv\_table.py | 16 | 56% |  | 44% |  |
| fixed\_sums.py | 55 | 78% |  | 22% |  |
| groups.py | 86 | 74% |  | 24% | 1% |
| hospital\_check.py | 57 | 70% |  | 30% |  |
| inputs.py | 128 | 2% | 68% | 23% | 7% |
| mapping.py | 215 | 66% | 19% | 15% |  |
| mapping\_check.py | 113 | 60% |  | 39% | 1% |
| puf.py | 145 | 6% | 63% | 29% | 2% |
| sensitivity.py | 19 | 42% |  | 58% |  |
| shares.py | 67 | 61% |  | 37% | 1% |
| silc.py | 106 | 31% | 38% | 31% |  |
| survey\_tables.py | 60 | 38% | 2% | 58% | 2% |
| tenure\_check.py | 60 | 72% |  | 28% |  |
| v2.py | 153 | 62% |  | 37% | 1% |
| weights.py | 162 | 65% |  | 35% |  |

## `traceconomics.local`

[docs](Code-local#traceconomicslocal) · [src/traceconomics/local/__init__.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/__init__.py)

_No lines with code._

## `traceconomics.local.bands`

[docs](Code-local#traceconomicslocalbands) · [src/traceconomics/local/bands.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/bands.py)

- `replicate_leaf_shares` · tests: unit 2
- `without_tutoring` · tests: unit 1
- class `Bands`
- `series_rates` · tests: unit 5
- `bands` · tests: unit 5
- `run` · tests: unit 3

**Tests:** 167 lines with code: run by unit tests 129, by integration tests only 0, imported only 33, no test 5 (lines [111–114](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/bands.py#L111-L114), [202](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/bands.py#L202)).

<details><summary>Test cases that run it: unit 6</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BANDS-006](Tests-pytest#py-bands-006) a bands run prepares each survey once, and every option's replicates get that survey's calibration

</details>

## `traceconomics.local.bootstrap`

[docs](Code-local#traceconomicslocalbootstrap) · [src/traceconomics/local/bootstrap.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/bootstrap.py)

- class `Design`
- `design` · tests: unit 21
- `replicate_factors` · tests: unit 16
- `replicate` · tests: unit 14
- `standard_errors` · tests: unit 10
- `limit_errors` · tests: unit 7
- `with_errors` · tests: unit 9

**Tests:** 112 lines with code: run by unit tests 83, by integration tests only 0, imported only 28, no test 1 (lines [165](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/bootstrap.py#L165)).

<details><summary>Test cases that run it: unit 22</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BOOT-001](Tests-pytest#py-boot-001) replicate factors keep each stratum whole and are reproducible
- [PY-BOOT-002](Tests-pytest#py-boot-002) the bootstrap agrees with the linearised variance of a share
- [PY-BOOT-003](Tests-pytest#py-boot-003) errors cover every published share and flag high relative errors
- [PY-BOOT-004](Tests-pytest#py-boot-004) without areas there are no errors
- [PY-BOOT-005](Tests-pytest#py-boot-005) the design refuses a single-area stratum and an area in two strata
- [PY-BOOT-006](Tests-pytest#py-boot-006) the CV check passes on our own values
- [PY-BOOT-007](Tests-pytest#py-boot-007) income-limit errors are reproducible and shrink with more areas
- [PY-BOOT-008](Tests-pytest#py-boot-008) without strata the region stands in
- [PY-BOOT-009](Tests-pytest#py-boot-009) the CV check fails far from our values
- [PY-BOOT-010](Tests-pytest#py-boot-010) without areas, the income limits have no standard errors
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last

</details>

## `traceconomics.local.calibration`

[docs](Code-local#traceconomicslocalcalibration) · [src/traceconomics/local/calibration.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/calibration.py)

- class `Target`
- `census_part` · tests: unit 1
- `target` · tests: unit 7
- `member` · tests: unit 17
- `calibrate` · tests: unit 17
- `calibrated` · tests: unit 15

**Tests:** 71 lines with code: run by unit tests 44, by integration tests only 0, imported only 27, no test 0.

<details><summary>Test cases that run it: unit 19</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BANDS-006](Tests-pytest#py-bands-006) a bands run prepares each survey once, and every option's replicates get that survey's calibration
- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.csv_table`

[docs](Code-local#traceconomicslocalcsv_table) · [src/traceconomics/local/csv_table.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/csv_table.py)

- `to_csv` · tests: unit 9, integration 1

**Tests:** 16 lines with code: run by unit tests 9, by integration tests only 0, imported only 7, no test 0.

<details><summary>Test cases that run it: unit 9, integration 1</summary>

Unit:

- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-OETLOCAL-005](Tests-pytest#py-oetlocal-005) the CSV writes small counts as text and is repeatable
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last

Integration:

- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local

</details>

## `traceconomics.local.fixed_sums`

[docs](Code-local#traceconomicslocalfixed_sums) · [src/traceconomics/local/fixed_sums.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/fixed_sums.py)

- `running_sum` · tests: unit 64, integration 1
- class `Columns` · tests: unit 31
- `weighted_sums` · tests: unit 31
- `subset_sums` · tests: unit 26
- `total` · tests: unit 16
- `row_totals` · tests: unit 51, integration 1
- `group_totals` · tests: unit 3, integration 3

**Tests:** 55 lines with code: run by unit tests 43, by integration tests only 0, imported only 12, no test 0.

<details><summary>Test cases that run it: unit 68, integration 4</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BOOT-002](Tests-pytest#py-boot-002) the bootstrap agrees with the linearised variance of a share
- [PY-BOOT-003](Tests-pytest#py-boot-003) errors cover every published share and flag high relative errors
- [PY-BOOT-004](Tests-pytest#py-boot-004) without areas there are no errors
- [PY-BOOT-006](Tests-pytest#py-boot-006) the CV check passes on our own values
- [PY-BOOT-007](Tests-pytest#py-boot-007) income-limit errors are reproducible and shrink with more areas
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-FSUM-001](Tests-pytest#py-fsum-001) weighted sums equal plain Python adding the terms one by one, to the last bit
- [PY-FSUM-002](Tests-pytest#py-fsum-002) A running sum adds its rows first to last, and gives zeros for none
- [PY-FSUM-003](Tests-pytest#py-fsum-003) Subset sums add each subset's rows in row order, and an empty subset gives zeros
- [PY-FSUM-004](Tests-pytest#py-fsum-004) A value that isn't a finite number is refused, not summed
- [PY-FSUM-005](Tests-pytest#py-fsum-005) A total adds a column first to last, bit for bit, and is 0.0 for none
- [PY-FSUM-006](Tests-pytest#py-fsum-006) Row totals add each row's columns left to right, bit for bit
- [PY-FSUM-007](Tests-pytest#py-fsum-007) Group totals add each key's values in row order, keys in order of first appearance
- [PY-FSUM-008](Tests-pytest#py-fsum-008) Totals, row totals and group totals refuse a value that isn't a finite number
- [PY-GROUPS-006](Tests-pytest#py-groups-006) a household that can't be placed is left out of that grouping only
- [PY-GROUPS-008](Tests-pytest#py-groups-008) spending shares are plutocratic and add up
- [PY-GROUPS-009](Tests-pytest#py-groups-009) shares per group count the households that report spending
- [PY-GROUPS-011](Tests-pytest#py-groups-011) income bands include their top, after rounding to the euro
- [PY-GROUPS-013](Tests-pytest#py-groups-013) a band whose household count differs fails
- [PY-GROUPS-014](Tests-pytest#py-groups-014) the uncovered share counts absent items whole and cut items in part
- [PY-GROUPS-015](Tests-pytest#py-groups-015) shares leave a household that can't be placed out of that grouping only
- [PY-GROUPS-017](Tests-pytest#py-groups-017) purchases leave out own production; imputed rent comes from all modes
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-024](Tests-pytest#py-groups-024) household types are a grouping, and households without persons are left out
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-026](Tests-pytest#py-groups-026) a wrong band figure fails that band only
- [PY-GROUPS-027](Tests-pytest#py-groups-027) ranking households instead of persons
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-GROUPS-030](Tests-pytest#py-groups-030) every household lies between its fifth's income limits
- [PY-GROUPS-031](Tests-pytest#py-groups-031) the rent table gives rent paid in euros a year, by tenure and for all households
- [PY-HBS-004](Tests-pytest#py-hbs-004) the V2 comparison excuses what a known missing item explains
- [PY-HBS-005](Tests-pytest#py-hbs-005) the V2 comparison excuses a missing item only in the years it is listed for
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-010](Tests-pytest#py-map-010) exposure counts only what a split decided
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SUMORDER-001](Tests-pytest#py-sumorder-001) A household's total spending adds its finest codes left to right, in sorted code order
- [PY-SUMORDER-002](Tests-pytest#py-sumorder-002) A parent code's spending adds its subclasses left to right, in sorted code order
- [PY-SUMORDER-003](Tests-pytest#py-sumorder-003) The spending check adds weights and weighted spending household by household, first to last
- [PY-SUMORDER-004](Tests-pytest#py-sumorder-004) EU-SILC's people are added per household in the file's row order
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-SILC-001](Tests-pytest#py-silc-001) the SILC table gives tenure and rent paid by household and person, from the archived file read in memory
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local
- [PY-SILC-003](Tests-pytest#py-silc-003) a 2003-2009 file's tenure is read from HH020 with its own codes; an unknown code is refused

</details>

## `traceconomics.local.groups`

[docs](Code-local#traceconomicslocalgroups) · [src/traceconomics/local/groups.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/groups.py)

- `household_size` · tests: unit 43
- `quintile_matrix` · tests: unit 47
- `cut_points` · tests: unit 11
- `quintiles` · tests: unit 40
- `dependent_child` · tests: unit 37
- `household_type` · tests: unit 37
- `tenure` · tests: unit 37
- `total_spending` · tests: unit 40
- `ranking` · tests: unit 39
- `assign` · tests: unit 36

**Tests:** 86 lines with code: run by unit tests 64, by integration tests only 0, imported only 21, no test 1 (lines [153](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/groups.py#L153)).

<details><summary>Test cases that run it: unit 54</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BOOT-002](Tests-pytest#py-boot-002) the bootstrap agrees with the linearised variance of a share
- [PY-BOOT-003](Tests-pytest#py-boot-003) errors cover every published share and flag high relative errors
- [PY-BOOT-004](Tests-pytest#py-boot-004) without areas there are no errors
- [PY-BOOT-007](Tests-pytest#py-boot-007) income-limit errors are reproducible and shrink with more areas
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-GROUPS-001](Tests-pytest#py-groups-001) household size on the modified OECD scale
- [PY-GROUPS-002](Tests-pytest#py-groups-002) each quintile holds a fifth of the weight
- [PY-GROUPS-003](Tests-pytest#py-groups-003) ties are broken by household id and a straddler goes where its middle is
- [PY-GROUPS-004](Tests-pytest#py-groups-004) a household with no value or no weight gets no quintile
- [PY-GROUPS-005](Tests-pytest#py-groups-005) tenure is renter first, then owner, then housed free
- [PY-GROUPS-006](Tests-pytest#py-groups-006) a household that can't be placed is left out of that grouping only
- [PY-GROUPS-008](Tests-pytest#py-groups-008) spending shares are plutocratic and add up
- [PY-GROUPS-009](Tests-pytest#py-groups-009) shares per group count the households that report spending
- [PY-GROUPS-012](Tests-pytest#py-groups-012) households are placed in size bands
- [PY-GROUPS-015](Tests-pytest#py-groups-015) shares leave a household that can't be placed out of that grouping only
- [PY-GROUPS-016](Tests-pytest#py-groups-016) the quintile matrix matches quintiles taken one column at a time
- [PY-GROUPS-017](Tests-pytest#py-groups-017) purchases leave out own production; imputed rent comes from all modes
- [PY-GROUPS-018](Tests-pytest#py-groups-018) deciles hold equal parts, in order
- [PY-GROUPS-019](Tests-pytest#py-groups-019) income limits are midpoints between neighbouring households
- [PY-GROUPS-020](Tests-pytest#py-groups-020) cut points skip households without weight and follow each column
- [PY-GROUPS-021](Tests-pytest#py-groups-021) cut points ignore missing values and mark an empty part
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-023](Tests-pytest#py-groups-023) household types follow Eurostat's dependent-child rule
- [PY-GROUPS-024](Tests-pytest#py-groups-024) household types are a grouping, and households without persons are left out
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-026](Tests-pytest#py-groups-026) a wrong band figure fails that band only
- [PY-GROUPS-027](Tests-pytest#py-groups-027) ranking households instead of persons
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-GROUPS-030](Tests-pytest#py-groups-030) every household lies between its fifth's income limits
- [PY-GROUPS-031](Tests-pytest#py-groups-031) the rent table gives rent paid in euros a year, by tenure and for all households
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SUMORDER-001](Tests-pytest#py-sumorder-001) A household's total spending adds its finest codes left to right, in sorted code order
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.hospital_check`

[docs](Code-local#traceconomicslocalhospital_check) · [src/traceconomics/local/hospital_check.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/hospital_check.py)

- `with_hospital` · tests: unit 4
- `baskets_with_hospital` · tests: unit 3
- `run` · tests: unit 2

**Tests:** 57 lines with code: run by unit tests 40, by integration tests only 0, imported only 17, no test 0.

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing

</details>

## `traceconomics.local.inputs`

[docs](Code-local#traceconomicslocalinputs) · [src/traceconomics/local/inputs.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py)

- class `Report` · tests: unit 6, integration 9
  - `ok` · tests: unit 6, integration 9
  - `fix` · tests: unit 1, integration 7
- `provenance` · tests: integration 11
- `check` · tests: integration 13

**Tests:** 128 lines with code: run by unit tests 3, by integration tests only 87, imported only 29, no test 9 (lines [63](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L63), [66](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L66), [88–89](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L88-L89), [92](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L92), [126](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L126), [132](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L132), [174](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L174), [180](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/inputs.py#L180)).

<details><summary>Test cases that run it: unit 6, integration 13</summary>

Unit:

- [PY-SURVEYS-001](Tests-pytest#py-surveys-001) with --silc and --build, the steps run in order and the build's own report is the only message
- [PY-SURVEYS-002](Tests-pytest#py-surveys-002) without --build, a passing run sends one summary and starts no build
- [PY-SURVEYS-004](Tests-pytest#py-surveys-004) check inputs finding stale tables sends one alert listing them and starts no build
- [PY-SURVEYS-005](Tests-pytest#py-surveys-005) a build that raises before its own report sends one alert
- [PY-SURVEYS-006](Tests-pytest#py-surveys-006) a build that fails, or is queued behind another, sends its own report: the run adds none
- [PY-SURVEYS-007](Tests-pytest#py-surveys-007) the job's lock is held, named "surveys run", from silc run to check inputs, and free for the build

Integration:

- [PY-INPUTS-001](Tests-pytest#py-inputs-001) tables built by this code from the archive's newest inputs pass
- [PY-INPUTS-002](Tests-pytest#py-inputs-002) a change to the code that shapes the survey tables makes them stale
- [PY-INPUTS-003](Tests-pytest#py-inputs-003) rebuilding the EU-SILC table makes the weights calibrated to it stale
- [PY-INPUTS-004](Tests-pytest#py-inputs-004) stale EU-SILC tables are named first, with the fix that rebuilds both
- [PY-INPUTS-005](Tests-pytest#py-inputs-005) a newer copy of a survey file makes the tables built from it stale
- [PY-INPUTS-006](Tests-pytest#py-inputs-006) a newer ELSTAT table 1.03 for the year makes the survey's tables stale
- [PY-INPUTS-007](Tests-pytest#py-inputs-007) a year whose six tables come from different runs fails
- [PY-INPUTS-008](Tests-pytest#py-inputs-008) changed mapping tables make the survey's tables stale
- [PY-INPUTS-009](Tests-pytest#py-inputs-009) an archive with no survey files and no tables passes, with nothing checked
- [PY-INPUTS-010](Tests-pytest#py-inputs-010) an archived survey file with no tables built from it fails
- [PY-INPUTS-011](Tests-pytest#py-inputs-011) tables whose provenance names no EU-SILC table are stale
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale

</details>

## `traceconomics.local.mapping`

[docs](Code-local#traceconomicslocalmapping) · [src/traceconomics/local/mapping.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/mapping.py)

- `load` · tests: unit 18, integration 1
- `with_parents` · tests: unit 30, integration 1
- `to_2018` · tests: unit 20
- `correspondence` · tests: unit 1, integration 1
- `subclass_weights` · tests: unit 2, integration 1
- `ras` · tests: unit 4, integration 1
- `build_v1_to_2018` · tests: unit 1, integration 1
- class `OldList`
- `build_old_to_v1` · tests: unit 1, integration 1
- `build` · tests: unit 1, integration 1
- `write` · tests: integration 1

**Tests:** 215 lines with code: run by unit tests 142, by integration tests only 40, imported only 33, no test 0.

<details><summary>Test cases that run it: unit 39, integration 1</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-001](Tests-pytest#py-map-001) RAS fits both row and column totals where the links allow
- [PY-MAP-002](Tests-pytest#py-map-002) RAS with conflicting totals keeps the rows exact and reports the misfit
- [PY-MAP-003](Tests-pytest#py-map-003) RAS ignores rows and columns without weight
- [PY-MAP-004](Tests-pytest#py-map-004) a lone subclass takes its published parent's weight
- [PY-MAP-005](Tests-pytest#py-map-005) the COICOP 2018 table records each link's method and share
- [PY-MAP-006](Tests-pytest#py-map-006) the bridge from the older code lists
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-009](Tests-pytest#py-map-009) the package's mapping tables add up and chain
- [PY-MAP-010](Tests-pytest#py-map-010) exposure counts only what a split decided
- [PY-MAP-011](Tests-pytest#py-map-011) each survey's own codes map to COICOP 2018 in one step
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-MAP-018](Tests-pytest#py-map-018) a correspondence file without its columns or with too few subclass links is refused
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SUMORDER-002](Tests-pytest#py-sumorder-002) A parent code's spending adds its subclasses left to right, in sorted code order
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.local.mapping_check`

[docs](Code-local#traceconomicslocalmapping_check) · [src/traceconomics/local/mapping_check.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/mapping_check.py)

- class `Flag` · tests: unit 1
  - `from_mapping` · tests: unit 1
- class `Comparison` · tests: unit 1
  - `passed` · tests: unit 1
- `explained` · tests: unit 1
- `all_households` · tests: unit 4
- `effective_table` · tests: unit 2
- `exposure` · tests: unit 2
- `compare` · tests: unit 1
- `usual_change` · tests: unit 1
- `cpi_report` · tests: unit 1

**Tests:** 113 lines with code: run by unit tests 68, by integration tests only 0, imported only 44, no test 1 (lines [196](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/mapping_check.py#L196)).

<details><summary>Test cases that run it: unit 7</summary>

Unit:

- [PY-MAP-010](Tests-pytest#py-map-010) exposure counts only what a split decided
- [PY-MAP-011](Tests-pytest#py-map-011) each survey's own codes map to COICOP 2018 in one step
- [PY-MAP-012](Tests-pytest#py-map-012) the reasons for known differences after the mapping are read by year pair and code
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before

</details>

## `traceconomics.local.puf`

[docs](Code-local#traceconomicslocalpuf) · [src/traceconomics/local/puf.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/puf.py)

- `dataset` · tests: unit 6, integration 5
- `classification` · tests: unit 29, integration 2
- class `Survey`
- `in_household_order` · tests: unit 14
- `read` · tests: integration 5

**Tests:** 145 lines with code: run by unit tests 8, by integration tests only 92, imported only 42, no test 3 (lines [151](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/puf.py#L151), [264](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/puf.py#L264), [266](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/puf.py#L266)).

<details><summary>Test cases that run it: unit 29, integration 6</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-010](Tests-pytest#py-map-010) exposure counts only what a split decided
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-PUF-001](Tests-pytest#py-puf-001) every era's PUF layout reads the same
- [PY-PUF-002](Tests-pytest#py-puf-002) a total that isn't purchases plus non-monetary spending is refused
- [PY-PUF-003](Tests-pytest#py-puf-003) a person without a household is refused
- [PY-PUF-004](Tests-pytest#py-puf-004) a year not in the archive says how to add it
- [PY-PUF-005](Tests-pytest#py-puf-005) an activity code unknown to that year is refused

</details>

## `traceconomics.local.sensitivity`

[docs](Code-local#traceconomicslocalsensitivity) · [src/traceconomics/local/sensitivity.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/sensitivity.py)

- `baskets_from` · tests: unit 7

**Tests:** 19 lines with code: run by unit tests 8, by integration tests only 0, imported only 11, no test 0.

<details><summary>Test cases that run it: unit 7</summary>

Unit:

- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.shares`

[docs](Code-local#traceconomicslocalshares) · [src/traceconomics/local/shares.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/shares.py)

- `leaves` · tests: unit 48, integration 1
- `reliability` · tests: unit 25
- class `Tree` · tests: unit 25
  - `build` · tests: unit 25
- `group_shares` · tests: unit 25
- `basket` · tests: unit 25
- `memberships` · tests: unit 25
- `shares` · tests: unit 24

**Tests:** 67 lines with code: run by unit tests 41, by integration tests only 0, imported only 25, no test 1 (lines [103](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/shares.py#L103)).

<details><summary>Test cases that run it: unit 49, integration 1</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BOOT-002](Tests-pytest#py-boot-002) the bootstrap agrees with the linearised variance of a share
- [PY-BOOT-003](Tests-pytest#py-boot-003) errors cover every published share and flag high relative errors
- [PY-BOOT-004](Tests-pytest#py-boot-004) without areas there are no errors
- [PY-BOOT-007](Tests-pytest#py-boot-007) income-limit errors are reproducible and shrink with more areas
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-GROUPS-006](Tests-pytest#py-groups-006) a household that can't be placed is left out of that grouping only
- [PY-GROUPS-007](Tests-pytest#py-groups-007) the leaves are the finest spending codes
- [PY-GROUPS-008](Tests-pytest#py-groups-008) spending shares are plutocratic and add up
- [PY-GROUPS-009](Tests-pytest#py-groups-009) shares per group count the households that report spending
- [PY-GROUPS-010](Tests-pytest#py-groups-010) reliability tiers by the number of reporting households
- [PY-GROUPS-015](Tests-pytest#py-groups-015) shares leave a household that can't be placed out of that grouping only
- [PY-GROUPS-017](Tests-pytest#py-groups-017) purchases leave out own production; imputed rent comes from all modes
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-024](Tests-pytest#py-groups-024) household types are a grouping, and households without persons are left out
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-027](Tests-pytest#py-groups-027) ranking households instead of persons
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-GROUPS-030](Tests-pytest#py-groups-030) every household lies between its fifth's income limits
- [PY-GROUPS-031](Tests-pytest#py-groups-031) the rent table gives rent paid in euros a year, by tenure and for all households
- [PY-HBS-004](Tests-pytest#py-hbs-004) the V2 comparison excuses what a known missing item explains
- [PY-HBS-005](Tests-pytest#py-hbs-005) the V2 comparison excuses a missing item only in the years it is listed for
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SUMORDER-001](Tests-pytest#py-sumorder-001) A household's total spending adds its finest codes left to right, in sorted code order
- [PY-SUMORDER-003](Tests-pytest#py-sumorder-003) The spending check adds weights and weighted spending household by household, first to last
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.local.silc`

[docs](Code-local#traceconomicslocalsilc) · [src/traceconomics/local/silc.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/silc.py)

- `years` · tests: integration 3
- `read` · tests: integration 3
- `table` · tests: unit 1, integration 3
- `code_fingerprint` · tests: integration 1
- `run` · tests: integration 1

**Tests:** 106 lines with code: run by unit tests 33, by integration tests only 40, imported only 33, no test 0.

<details><summary>Test cases that run it: unit 1, integration 3</summary>

Unit:

- [PY-SUMORDER-004](Tests-pytest#py-sumorder-004) EU-SILC's people are added per household in the file's row order

Integration:

- [PY-SILC-001](Tests-pytest#py-silc-001) the SILC table gives tenure and rent paid by household and person, from the archived file read in memory
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local
- [PY-SILC-003](Tests-pytest#py-silc-003) a 2003-2009 file's tenure is read from HH020 with its own codes; an unknown code is refused

</details>

## `traceconomics.local.survey_tables`

[docs](Code-local#traceconomicslocalsurvey_tables) · [src/traceconomics/local/survey_tables.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/survey_tables.py)

- `code_text` · tests: unit 7, integration 14
- `weights_fingerprint` · tests: unit 5, integration 13
- `silc_fingerprint` · tests: integration 14
- `mapping_hashes` · tests: unit 5, integration 13
- `archived_tables` · tests: unit 6, integration 12

**Tests:** 60 lines with code: run by unit tests 23, by integration tests only 1, imported only 35, no test 1 (lines [105](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/survey_tables.py#L105)).

<details><summary>Test cases that run it: unit 8, integration 14</summary>

Unit:

- [PY-HBS-006](Tests-pytest#py-hbs-006) V2 finds the newest archived English table 1.03 of each survey year
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-TABLES-003](Tests-pytest#py-tables-003) a file checked out with Windows line endings gives the same fingerprint
- [PY-TABLES-004](Tests-pytest#py-tables-004) a code fingerprint changes with the code, not with its docstrings, comments or layout

Integration:

- [PY-INPUTS-001](Tests-pytest#py-inputs-001) tables built by this code from the archive's newest inputs pass
- [PY-INPUTS-002](Tests-pytest#py-inputs-002) a change to the code that shapes the survey tables makes them stale
- [PY-INPUTS-003](Tests-pytest#py-inputs-003) rebuilding the EU-SILC table makes the weights calibrated to it stale
- [PY-INPUTS-004](Tests-pytest#py-inputs-004) stale EU-SILC tables are named first, with the fix that rebuilds both
- [PY-INPUTS-005](Tests-pytest#py-inputs-005) a newer copy of a survey file makes the tables built from it stale
- [PY-INPUTS-006](Tests-pytest#py-inputs-006) a newer ELSTAT table 1.03 for the year makes the survey's tables stale
- [PY-INPUTS-007](Tests-pytest#py-inputs-007) a year whose six tables come from different runs fails
- [PY-INPUTS-008](Tests-pytest#py-inputs-008) changed mapping tables make the survey's tables stale
- [PY-INPUTS-009](Tests-pytest#py-inputs-009) an archive with no survey files and no tables passes, with nothing checked
- [PY-INPUTS-010](Tests-pytest#py-inputs-010) an archived survey file with no tables built from it fails
- [PY-INPUTS-011](Tests-pytest#py-inputs-011) tables whose provenance names no EU-SILC table are stale
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local

</details>

## `traceconomics.local.tenure_check`

[docs](Code-local#traceconomicslocaltenure_check) · [src/traceconomics/local/tenure_check.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/tenure_check.py)

- `renter_share` · tests: unit 6
- `survey_baskets` · tests: unit 4
- `run` · tests: unit 3

**Tests:** 60 lines with code: run by unit tests 43, by integration tests only 0, imported only 17, no test 0.

<details><summary>Test cases that run it: unit 6</summary>

Unit:

- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.v2`

[docs](Code-local#traceconomicslocalv2) · [src/traceconomics/local/v2.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/v2.py)

- class `V2Result` · tests: unit 11
  - `same_households` · tests: unit 11
  - `passed` · tests: unit 5
- class `CVResult` · tests: unit 3
  - `passed` · tests: unit 3
- `published_cvs` · tests: unit 1
- `cv_check` · tests: unit 2
- `missing_items` · tests: unit 1
- `uncovered` · tests: unit 9
- `bands` · tests: unit 12
- `compare` · tests: unit 13
- `compare_all` · tests: unit 7
- `run` · tests: unit 2

**Tests:** 153 lines with code: run by unit tests 95, by integration tests only 0, imported only 57, no test 1 (lines [233](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/v2.py#L233)).

<details><summary>Test cases that run it: unit 24</summary>

Unit:

- [PY-BOOT-006](Tests-pytest#py-boot-006) the CV check passes on our own values
- [PY-BOOT-009](Tests-pytest#py-boot-009) the CV check fails far from our values
- [PY-GROUPS-011](Tests-pytest#py-groups-011) income bands include their top, after rounding to the euro
- [PY-GROUPS-012](Tests-pytest#py-groups-012) households are placed in size bands
- [PY-GROUPS-013](Tests-pytest#py-groups-013) a band whose household count differs fails
- [PY-GROUPS-014](Tests-pytest#py-groups-014) the uncovered share counts absent items whole and cut items in part
- [PY-GROUPS-026](Tests-pytest#py-groups-026) a wrong band figure fails that band only
- [PY-GROUPS-032](Tests-pytest#py-groups-032) the spending check table gives each column's household totals, then every figure compared
- [PY-HBS-004](Tests-pytest#py-hbs-004) the V2 comparison excuses what a known missing item explains
- [PY-HBS-005](Tests-pytest#py-hbs-005) the V2 comparison excuses a missing item only in the years it is listed for
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HBS-009](Tests-pytest#py-hbs-009) the published coefficients of variation and the PUF's missing items are on file
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-SUMORDER-003](Tests-pytest#py-sumorder-003) The spending check adds weights and weighted spending household by household, first to last

</details>

## `traceconomics.local.weights`

[docs](Code-local#traceconomicslocalweights) · [src/traceconomics/local/weights.py](https://github.com/agardelakos/traceconomics/blob/f729c5ad82da1c79cd7be46cec542304a7c07521/src/traceconomics/local/weights.py)

- `code_fingerprint` · tests: unit 5
- class `Prepared` · tests: unit 5
  - `recalibrate` · tests: unit 5
- `prepare` · tests: unit 14
- `build` · tests: unit 5
- `types_table` · tests: unit 9
- `rent_table` · tests: unit 6
- `spending_table` · tests: unit 6
- `limits_table` · tests: unit 7
- `run` · tests: unit 4

**Tests:** 162 lines with code: run by unit tests 105, by integration tests only 0, imported only 57, no test 0.

<details><summary>Test cases that run it: unit 23</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-GROUPS-031](Tests-pytest#py-groups-031) the rent table gives rent paid in euros a year, by tenure and for all households
- [PY-GROUPS-032](Tests-pytest#py-groups-032) the spending check table gives each column's household totals, then every figure compared
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-OETLOCAL-005](Tests-pytest#py-oetlocal-005) the CSV writes small counts as text and is repeatable
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>
