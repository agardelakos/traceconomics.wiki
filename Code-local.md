# `traceconomics.local`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8bea1da`](https://github.com/agardelakos/traceconomics/commit/8bea1dab962edc50673cd44ccf1eca00cc0216d7).

What the tests run comes from the coverage of commit [`8bea1da`](https://github.com/agardelakos/traceconomics/commit/8bea1dab962edc50673cd44ccf1eca00cc0216d7). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.local`](#traceconomicslocal) · [`traceconomics.local.bands`](#traceconomicslocalbands) · [`traceconomics.local.bootstrap`](#traceconomicslocalbootstrap) · [`traceconomics.local.calibration`](#traceconomicslocalcalibration) · [`traceconomics.local.csv_table`](#traceconomicslocalcsv_table) · [`traceconomics.local.groups`](#traceconomicslocalgroups) · [`traceconomics.local.hospital_check`](#traceconomicslocalhospital_check) · [`traceconomics.local.inputs`](#traceconomicslocalinputs) · [`traceconomics.local.mapping`](#traceconomicslocalmapping) · [`traceconomics.local.mapping_check`](#traceconomicslocalmapping_check) · [`traceconomics.local.puf`](#traceconomicslocalpuf) · [`traceconomics.local.sensitivity`](#traceconomicslocalsensitivity) · [`traceconomics.local.shares`](#traceconomicslocalshares) · [`traceconomics.local.silc`](#traceconomicslocalsilc) · [`traceconomics.local.survey_tables`](#traceconomicslocalsurvey_tables) · [`traceconomics.local.tenure_check`](#traceconomicslocaltenure_check) · [`traceconomics.local.v2`](#traceconomicslocalv2) · [`traceconomics.local.weights`](#traceconomicslocalweights)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-local-dark.svg"><img src="code-map-local-light.svg" alt="Stacked bars: the lines of each module of local, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| bands.py | 164 | 78% |  | 19% | 3% |
| bootstrap.py | 109 | 75% |  | 24% | 1% |
| calibration.py | 74 | 64% |  | 36% |  |
| csv\_table.py | 16 | 56% |  | 44% |  |
| groups.py | 85 | 75% |  | 24% | 1% |
| hospital\_check.py | 55 | 73% |  | 27% |  |
| inputs.py | 127 |  | 71% | 22% | 7% |
| mapping.py | 211 | 66% | 19% | 15% |  |
| mapping\_check.py | 110 | 61% |  | 38% | 1% |
| puf.py | 141 | 1% | 69% | 28% | 2% |
| sensitivity.py | 16 | 44% |  | 56% |  |
| shares.py | 65 | 62% |  | 37% | 2% |
| silc.py | 107 |  | 72% | 28% |  |
| survey\_tables.py | 60 | 42% | 2% | 57% |  |
| tenure\_check.py | 59 | 73% |  | 27% |  |
| v2.py | 151 | 64% |  | 36% | 1% |
| weights.py | 157 | 66% |  | 34% |  |

## `traceconomics.local`

[src/traceconomics/local/__init__.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/__init__.py)

Code that reads microdata and therefore runs only on the owner's machine.

The code is public; the data it reads never are. It needs the optional
`local` dependencies (`pip install -e .[local]`). Everything it writes is
aggregated: group totals and shares, never a household's record.

_No lines with code._

## `traceconomics.local.bands`

[src/traceconomics/local/bands.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py)

Error bands for the group series: how much the rates could move with another sample of households.

For each survey, the bootstrap's replicates (`bootstrap`, the same draws that give the shares
their standard errors) each give a full set of group shares. Each replicate set goes through the
same steps as the published series: the same pricing of each item, the same price-updating to
December of the year before, the same chaining at December. The spread of the replicates'
annual rates is the standard error. The Q1-Q5 gap is computed within each replicate (both
groups from the same draw), so the two groups' correlation is kept.

Different surveys are independent samples, so replicate r of one survey is paired with replicate
r of the next. A rate that depends on a year whose survey has no usable design (no sampling
areas in the file, 2017-2019) gets no band: its months are reported as unavailable, never given a
band that leaves out a source of uncertainty. Which months those are depends on the
weights-timing rule, since it decides which survey each year uses.

Leaving tutoring out (from 2026) is done within each replicate, with the group's split from the
2024 survey held at its estimate.

The bands cover the sampling of households only: not the sampling error of the price indices
themselves (unpublished), so they are a lower bound.

- `replicate_leaf_shares(survey, groups, wanted, spending, replicates, seed, option, calibrate)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L51)): (design, leaves, {(grouping, group): leaves x replicates shares}); None shares without a design. · tests: unit 2
- `without_tutoring(leaves, reps, fraction)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L90)): The replicates' shares with tutoring left out, as `weights_used.exclude_tutoring` does for the estimate. · tests: unit 1
- class `Bands` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L110)): The standard errors of one setting's series, and the years each series has no band for.
- `series_rates(index, start)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L121)): An index's annual rates and annual-average rates, from `start` on. · tests: unit 5
- `bands(series, blocks, replicate_sets, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L144)): Standard errors of each series' annual and annual-average rates, and of every quintile Q1-Q5 gap. · tests: unit 5
- `run(archive, con, replicates, only, log)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L220)): Compute the bands for every combination in `only` (default: all) and archive them in one file. · tests: unit 3

**Tests:** 164 lines with code: run by unit tests 128, by integration tests only 0, imported only 31, no test 5 (lines [101–104](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L101-L104), [182](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bands.py#L182)).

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

[src/traceconomics/local/bootstrap.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py)

Standard errors of the spending shares: a rescaled bootstrap over the survey's primary sampling units.

The survey is a stratified sample of areas (primary sampling units, `HA07`), with several
households interviewed in each. Households in one area are alike, so the uncertainty comes from
which areas were drawn, not which households: the bootstrap resamples areas, within each stratum.

Each replicate (Rao and Wu 1988, in the form that rescales the weights, Rao, Wu and Yue 1992;
both as described in Preston 2009, section 3):

```text
in every stratum h with n_h areas, draw n_h - 1 areas with replacement;
area i drawn r_hi times gets the weight factor r_hi * n_h / (n_h - 1).
```

That is the general rescaled weight (1 - L + L \* (n\_h / m\_h) \* r\_hi) with m\_h = n\_h - 1 and
L = sqrt(m\_h (1 - f\_h) / (n\_h - 1)) = 1, taking the first-stage sampling fraction f\_h as
negligible (an assumption: some 600-1,000 areas drawn from the whole country). Because the
weights, not the data, are rescaled, the method also suits statistics built on quantiles,
which ours are: in every replicate the households are ranked again and the quintile cut points
move. The standard error is the spread of the replicates' estimates around their mean
(divisor B - 1).

Caveats (Eurostat precision handbook 2013): the bootstrap "has not been adequately tested for
large-scale, complex surveys", and the published weights are calibrated, which a replicate
can't redo without the calibration totals. So the errors are a lower bound.

Per year the design is what the files support:
- strata `HA06` and areas `HA07`: the full design;
- no strata column (2008): the region `HA08` stands in for the strata, labelled an approximation;
- no area column (2017-2019): no standard errors, with that reason. They are never invented.

- class `Design` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L53)): The sampling design a survey's files support, why, and each household's stratum and area.
- `design(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L62)): The survey's design for the bootstrap: full, approximate (the region as strata) or unavailable. · tests: unit 19
- `replicate_factors(d, replicates, rng)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L89)): households x replicates: each household's weight factor, from its area's draws. · tests: unit 14
- `replicate(w, factors, calibrate)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L102)): Replicate weights: the survey's weights rescaled by each replicate's draws, then calibrated again. · tests: unit 12
- `standard_errors(survey, groups, replicates, seed, spending, calibrate)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L112)): The design used and the standard error of every share of the published groupings. · tests: unit 8
- `limit_errors(survey, grouping, replicates, seed, calibrate)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L182)): The design used and the standard error of each limit between the grouping's parts. · tests: unit 5
- `with_errors(shares, errors, d)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L215)): The shares table plus se, rse (se / share), high\_rse (rse of 25% or more) and the design status. · tests: unit 7

**Tests:** 109 lines with code: run by unit tests 82, by integration tests only 0, imported only 26, no test 1 (lines [159](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/bootstrap.py#L159)).

<details><summary>Test cases that run it: unit 20</summary>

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

</details>

## `traceconomics.local.calibration`

[src/traceconomics/local/calibration.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py)

Household weights calibrated to the census's tenure split: renters counted in full.

The household budget survey (HBS) finds about a third fewer renting households than the census
(16.8% of households in 2021 against the census's 24.5%), in every region and every household
type, and its weights are never adjusted for tenure. The likely cause is how non-response is
handled: a household that can't be interviewed is replaced by the next one on the list that can,
and renters are harder to find at home. With renters missing, rent weighs too little in every
basket that mixes tenures (all households, the income fifths, pensioners, household types).

So before any group is formed, each survey's household weights are scaled, one factor per tenure
class, so that renters (market and reduced rent), owners and households housed free make up the
target shares, with the total of households unchanged (post-stratification on one margin). The
target is EU-SILC's household split (ELSTAT's income survey, archived by `traceconomics silc run`
as `oet-local/silc-tenure-gr-YYYY`). EU-SILC fits its own weights to the census's tenure counts,
so its split is in effect the census's, carried forward to each year.

EU-SILC fits to the 2011 census until its 2022 survey and to the 2021 census from 2023, so its
renter share sits at 21.8% for a decade and then jumps to 24.5%. That jump is the change of the
ten years between the censuses, booked in one year. The target spreads it: for each survey year
from 2012 to 2022, EU-SILC's own split plus the part of the jump (EU-SILC 2023 minus 2022, per
tenure) that the years since the 2011 census make up, a tenth per year, all of it from 2021. Up to
2011 and from 2023 the target is EU-SILC's split as published.

What it is and isn't:
- Only the tenure margin is fitted. ELSTAT's own calibration (household size, people's sex and
  age) is disturbed a little; fixing the household-size mix alone moves renters by about 0.1
  points, so the disturbance is small.
- Scaling every renter by the same factor leaves the renters' own basket as it was (a group's
  shares are ratios within the group); the same for owners and the housed free. What changes is
  every group that mixes tenures, and which fifth some households fall in.
- The few households whose tenure can't be told (none or one or two a year) keep their weight,
  and the shares are of the households whose tenure is known.
- The comparisons with ELSTAT's own tables (spending by item, household types, rent paid) keep
  the survey's weights as published: they check our reading of ELSTAT's file, not our method.
- In the bootstrap, each replicate's weights are calibrated again, as survey practice does for
  calibrated weights, so the standard errors include the calibration.

- class `Target` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L61)): One survey year's target: tenure -&gt; share of households, and how it was set.
- `census_part(year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L91)): How much of the step between the censuses a survey year carries, from 0 to 1. · tests: unit 1
- `target(archive, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L99)): The tenure split a survey year's weights are calibrated to, from the archived EU-SILC tables. · tests: unit 5
- `member(tenure, label)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L122)): Which households have tenure `label` (households with no tenure are not members). · tests: unit 15
- `calibrate(weights, tenure, shares)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L127)): The weights scaled within each tenure class so the classes make up `shares` of the known tenures. · tests: unit 15
- `calibrated(survey, tenure, t)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/calibration.py#L149)): (the survey with calibrated household weights, each tenure's weight factor). · tests: unit 13

**Tests:** 74 lines with code: run by unit tests 47, by integration tests only 0, imported only 27, no test 0.

<details><summary>Test cases that run it: unit 17</summary>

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
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.csv_table`

[src/traceconomics/local/csv_table.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/csv_table.py)

Our survey tables as CSV: `#` lines first (what the table is, its provenance), then the rows.

Shared by `weights run` and `silc run`, so both write numbers the same way; a change here changes
both kinds of table, and both fingerprints cover this file.

- `to_csv(table, header)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/csv_table.py#L20)): A table as UTF-8 CSV bytes: each header line as a `# ` line, then the columns and rows. · tests: unit 7, integration 1

**Tests:** 16 lines with code: run by unit tests 9, by integration tests only 0, imported only 7, no test 0.

<details><summary>Test cases that run it: unit 7, integration 1</summary>

Unit:

- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-OETLOCAL-005](Tests-pytest#py-oetlocal-005) the CSV writes small counts as text and is repeatable
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey

Integration:

- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local

</details>

## `traceconomics.local.groups`

[src/traceconomics/local/groups.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py)

Assign each surveyed household to its groups.

Groupings:

```text
A   households ranked by net money income, 20% of households per quintile
B   people ranked by equivalised net money income, 20% of people per quintile (the default)
C   people ranked by equivalised total spending, 20% of people per quintile
tenure      renter, owner, or rent-free/subsidised (from the rent columns)
pensioners  households whose main income source is a pension
hhtype      who lives in the household, Eurostat's six household-budget-survey types:
            A1 one adult, A2 two adults, A_GE3 three or more adults, and the same with
            dependent children (A1_DCH, A2_DCH, A_GE3_DCH)
all         every household
```

A household that can't be placed in a grouping (no person records, no rent of
any kind, no main income source) is left out of that grouping only; it still
counts in "all" and in the others.

Income is money income after taxes, without income in kind or imputed rent
(Eurostat's definition of disposable income; KEPE ranks the same way).
Equivalising uses the modified OECD scale: 1 for the first person aged 14 or
over, 0.5 for each other person aged 14 or over, 0.3 for each child under 14.

A dependent child, for the household types, follows Eurostat's written rule for the survey: anyone
under 16, or aged 16 to 24, a child of the reference person or spouse (relationship code 3), and
neither working nor unemployed (activity not 1 or 2). Everyone else is an adult. The files carry
ELSTAT's own type too (`elstat_type`), but it is only compared with ours, never used: in the 2023
file it doesn't match the households' own sizes. Note the two age limits: the size scale counts
children under 14, the types count dependent children under 16 (or students up to 24).

In a "people" quintile every member shares the household's equivalised
value, so a household falls wholly in one quintile. The cut points are set on
people (household weight x household size). A household that straddles a
cut point goes to the quintile holding the middle of its weight; ties in the
ranking value are broken by household identifier, so the result is
reproducible.

- `household_size(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L50)): Each household's size and modified-OECD equivalence scale, by household id. · tests: unit 41
- `quintile_matrix(value, weights, ids, parts)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L67)): Quintile 1-5 (or 1..parts: deciles with parts=10) per row and per column of weights. · tests: unit 45
- `cut_points(value, weights, ids, parts)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L85)): (parts - 1) x R: where each part ends, per column of weights, in the units of `value`. · tests: unit 9
- `quintiles(value, weight, ids, parts)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L110)): Quintile 1-5 (or 1..parts) per row; rows with a missing value or weight get NA. · tests: unit 38
- `dependent_child(persons)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L120)): True for a dependent child (see the module docstring), per person. · tests: unit 35
- `household_type(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L126)): Each household's type, aligned with survey.households. · tests: unit 35
- `tenure(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L139)): Each household's tenure (renter, owner or rent\_free), from the main-residence rent columns. · tests: unit 35
- `total_spending(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L158)): All-modes consumption spending: the sum of the finest codes, the same spending the shares describe. · tests: unit 37
- `ranking(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L170)): (the value each quintile grouping ranks by, one column per grouping; household size). · tests: unit 37
- `assign(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L204)): One row per household (aligned with survey.households): its group in each grouping. · tests: unit 34

**Tests:** 85 lines with code: run by unit tests 64, by integration tests only 0, imported only 20, no test 1 (lines [152](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/groups.py#L152)).

<details><summary>Test cases that run it: unit 51</summary>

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
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>

## `traceconomics.local.hospital_check`

[src/traceconomics/local/hospital_check.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/hospital_check.py)

The hospital-services check: how much the series change with the hospital spending put back.

That is the hospital spending the 2008-2014 public use files leave out.

Those files have no hospital services (06.3) at all, while ELSTAT's published table 1.03 gives
the average spent per household in each of its bands (income bands, or household size in 2013).
Each household gets its band's average, the groups' shares are recomputed, and the series are
rebuilt for the years those surveys feed; the report is the change in each group's annual-average
rate and in the Q1-Q5 gap. Bands are rebuilt as in V2: exactly where the counts match (2010-2013),
approximately otherwise (2008, 2009 and 2014: monthly money income rounded to the euro), and labelled.

- `with_hospital(survey, table)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/hospital_check.py#L30)): Each household's yearly hospital spending, from its band's published monthly average. · tests: unit 4
- `baskets_with_hospital(archive, year, groups_wanted)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/hospital_check.py#L40)): One survey's group baskets with hospital spending put back, how its bands were drawn, and its share. · tests: unit 3
- `run(archive, con, groups_wanted)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/hospital_check.py#L64)): The change hospital spending makes to each group's annual-average rate and to the B grouping's Q1-Q5 gap. · tests: unit 2

**Tests:** 55 lines with code: run by unit tests 40, by integration tests only 0, imported only 15, no test 0.

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing

</details>

## `traceconomics.local.inputs`

[src/traceconomics/local/inputs.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py)

Check that our survey tables still match what they were built from (`traceconomics check inputs`).

The tables `weights run` and `silc run` archive (`survey_tables`) are a third kind of input,
neither code nor a publisher's file: they stay as they were built until someone runs those
commands again. Each table's provenance line names the code's fingerprint and every input's
hash, so a table is stale when any of these moved since:

- the code that shapes it (a deploy);
- the survey file it read (ELSTAT re-issues a public use file);
- ELSTAT's table 1.03 it was checked against;
- the mapping tables;
- the EU-SILC tables its weights are calibrated to (a `silc run` alone makes every household
  budget survey table stale);
- the other tables of its year (the six are written one after another, so a build that reads
  them during a `weights run` sees two runs at once).

Standard library only: the release build runs this before any step reads the tables, and CI
runs its tests without pandas. A stale table fails the check; nothing here rebuilds anything.

- class `Report` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L37)): The result of `check`: the stale tables' problems, the table sets that match, and whether EU-SILC's are stale. · tests: integration 9
  - `ok()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L45)): True when no table is stale. · tests: integration 9
  - `fix()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L50)): What to run to rebuild the stale tables (EU-SILC's first when those are stale), or None. · tests: integration 7
- `provenance(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L57)): The table's provenance line (the JSON after `# provenance: `), as written. · tests: integration 11
- `check(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L97)): Check every archived survey table, EU-SILC's then the household budget survey's, against its inputs. · tests: integration 13

**Tests:** 127 lines with code: run by unit tests 0, by integration tests only 90, imported only 28, no test 9 (lines [62](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L62), [65](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L65), [87–88](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L87-L88), [91](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L91), [125](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L125), [131](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L131), [173](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L173), [179](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/inputs.py#L179)).

<details><summary>Test cases that run it: integration 13</summary>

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

[src/traceconomics/local/mapping.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py)

Map survey spending to COICOP 2018.

COICOP 2018 is the classification of the price indices from 2026 and of the household budget
survey from 2024.

Older surveys use older codes, in two lists:
- 2015-2023: ECOICOP version 1 subclasses (5 digits, e.g. 04110 actual rent);
- 2008-2014: an older national list. Its 4-digit classes are the COICOP classes, but its
  5-digit codes are numbered differently: the same number can mean something else (01112 is
  "bread" up to 2014 and "flours and other cereals" from 2015), so codes are never matched by
  number alone.

Two versioned tables (package data) carry the mapping, one row per link with its share of the
source code's spending:

- `coicop_v1_2018.csv`: ECOICOP v1 subclass -&gt; COICOP 2018 subclass, along the links of the
  official correspondence (EU Vocabularies, ECOICOP ver. 2 to ECOICOP ver. 1). Where a v1
  subclass has several targets, its spending is split by iterative proportional fitting (RAS):
  the v1 x 2018 table, zero outside the correspondence's links, is scaled until its rows match
  Greece's 2025 HICP item weights in ECOICOP v1 and its columns the same year's weights in
  COICOP 2018 (Eurostat prc\_hicp\_inw and prc\_hicp\_iw). Both describe the same spending, so the
  fitted table is the split the two classifications agree on.
- `hbs_2008_2014_v1.csv`: national code of the 2008-2014 surveys -&gt; ECOICOP v1 subclass. A code
  with the same number and the same label in both lists (published table 1.03 of the year and of
  2015) maps to itself. The rest of a class is pooled and split over the class's remaining v1
  subclasses by the 2015 survey's all-households spending, the nearest year in the newer list.

`build` writes both tables from the archive (correspondence, table 1.03, the 2015 survey) and the
store (the weights); `to_2018` applies them to a survey, household by household, so totals are
kept and every grouping can be computed on the result.

- `load(name)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L57)): One of the package's mapping tables as a DataFrame: from\_code, to\_code, share, method, note. · tests: unit 16, integration 1
- `with_parents(leaf_frame)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L75)): Add every parent code (2 to 4 digits) as the sum of its subclasses, as in the survey files. · tests: unit 27, integration 1
- `to_2018(survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L85)): The same survey with spending and purchases in COICOP 2018 subclasses (and their parents). · tests: unit 18
- `correspondence(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L109)): The official links at subclass level: columns v1, v2 (5 digits, no dots). · tests: unit 1, integration 1
- `subclass_weights(weights, subclasses)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L123)): Per mille per subclass. · tests: unit 2, integration 1
- `ras(links, rows, cols, tolerance, max_iter)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L146)): Fit a table on `links` (columns v1, v2) to row totals `rows` (v1) and column totals `cols` (v2). · tests: unit 4, integration 1
- `build_v1_to_2018(links, w1, w2)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L199)): Rows from\_code, to\_code, share, method, note for every v1 subclass in the correspondence. · tests: unit 1, integration 1
- class `OldList` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L236)): One code of the 2008-2014 list: its label per year and the years it appears in.
- `build_old_to_v1(old_codes, v1_labels, v1_spending)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L247)): Rows from\_code, to\_code, share, method, note for every code of the 2008-2014 surveys. · tests: unit 1, integration 1
- `build(archive, store_root, out_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L296)): Write both tables into out\_dir from the archive and the store; return a report. · tests: unit 1, integration 1
- `write(table, path, header)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping.py#L378)): Write a mapping table to `path` as CSV: the header as `# ` lines, rows by from\_code and to\_code. · tests: integration 1

**Tests:** 211 lines with code: run by unit tests 140, by integration tests only 40, imported only 31, no test 0.

<details><summary>Test cases that run it: unit 36, integration 1</summary>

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
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.local.mapping_check`

[src/traceconomics/local/mapping_check.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py)

Checks of the mapping to COICOP 2018: a year mapped against the next year in the new codes.

No survey was published in both classifications, so the test compares neighbours: the last year
in the old codes, mapped, against the first year in the new ones (2023 -&gt; 2024), and the last
year of the older national list, bridged, against the first year in ECOICOP v1 (2014 -&gt; 2015,
both mapped). All households, without imputed rent, at division and group level.

A year apart, shares move anyway. A difference is flagged only when it is
- larger than 0.2 percentage points (MIN\_PP),
- more than three times the code's usual year-to-year change (the median over the mapped
  2016-2023 series), and
- beyond sampling noise: more than twice the two years' combined bootstrap standard error.

A flagged difference can come from the mapping only if a fair part of the code's spending was
decided by a split across its boundary (`exposure`). Below EXPOSURE it is reported as "not from the mapping"
(a real change, or the statistical office filing things differently, such as tutoring moving to
10.5 in 2024). Above it, the code must be explained in `data/mapping_explained.toml`, or the
check fails.

A second, report-only comparison sets each year's mapped shares against ELSTAT's own CPI weights
re-issued in COICOP 2018 (table 07): those come from the same surveys, but are price-updated and
lag them, so they can't be held to a tolerance.

- class `Flag` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L48)): A code whose share moved between the two years by more than the thresholds allow. · tests: unit 1
  - `from_mapping()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L60)): True when a large enough part of the code's spending was decided by a split (`EXPOSURE`). · tests: unit 1
- class `Comparison` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L66)): One older year mapped against the next year, all households, and the codes it flags. · tests: unit 1
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L75)): True when every flag is explained or can't come from the mapping. · tests: unit 1
- `explained()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L80)): {"2023-2024": {code: reason}} from the package data file. · tests: unit 1
- `all_households(survey, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L88)): code -&gt; share and se (%), all households, option 1, divisions and groups. · tests: unit 4
- `effective_table(year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L101)): The survey's own codes mapped to COICOP 2018: from\_code, to\_code, share. · tests: unit 2
- `exposure(survey, table)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L117)): Per COICOP 2018 division and group: the part of its mapped spending that a split decided. · tests: unit 2
- `compare(archive, older_year, newer_year, usual, reasons, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L138)): Compare the older year's mapped shares with the newer year's and flag the differences. · tests: unit 1
- `usual_change(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L169)): Median absolute year-to-year change per code (pp), over the mapped 2016-2023 surveys. · tests: unit 1
- `cpi_report(archive, con, lags)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L176)): Mean absolute difference (per mille) per division between ELSTAT's CPI weights and our shares. · tests: unit 1

**Tests:** 110 lines with code: run by unit tests 67, by integration tests only 0, imported only 42, no test 1 (lines [193](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/mapping_check.py#L193)).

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

[src/traceconomics/local/puf.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py)

Read one year of ELSTAT's household budget survey public use file (PUF), from the archived download.

The archive holds the file exactly as downloaded: a .7z (2008-2019) or .zip
(2020 on) with a household file, a person file and two codebooks. It is
read in memory; nothing is unpacked to disk, and names inside the archive
(some in Greek) are only matched, never used as paths.

The files differ by era, and this module hides that:

- separator: ";" except the 2023 "ver2" files, which use "," (with decimal commas in
  quoted values)
- spending: one column per COICOP code and mode: A purchases, B non-monetary,
  and the all-modes total, which is `C` in 2008-2016 and 2024 and has no
  suffix in 2017-2023. Annual euros; a blank means nothing spent.
- codes: a national 5-digit list in 2008-2014, ECOICOP version 1 subclasses in 2015-2023 (both
  COICOP 1999 based), COICOP 2018 from 2024.
  A few codes have no all-modes column; there it is purchases plus
  non-monetary, which is what the column holds wherever it exists (checked).
- household identity: `HA04`, except 2023, where `HA04` is the household's
  number within its cluster (`HA07`). The person file links to households in
  one of several ways (`PERSON_LINKS`); the one that links every person is
  used, and the read fails if none does.
- strata `HA06` and clusters `HA07` are absent in some years (see `design`).
- 2008: six households (one cluster) have no person records; they are kept
  and listed in `households_without_persons`.
- each person's relationship to the reference person (`MB05`: 3 is a child of the reference
  person or spouse) and current activity (`ME01`: 1 working, 2 unemployed), which decide who is a
  dependent child. The 2020 file has Eurostat's 2020 variable instead, `ME01A` (spelled with a
  garbled letter), whose codes were re-ordered: Z1 employed, Z2 unemployed, Z3 retired, Z4 unable
  to work, Z5 pupil or student, Z6 domestic tasks, Z7 military or civilian service, 10 other,
  Z8 not applicable, Z9 not stated (Eurostat, HBS 2020 transmission document, version 5,
  section 2.3.4). They are read as the older codes where those mean the same (`ME01A_AS_ME01`), and
  kept as they are otherwise; a code in neither list is refused.
- ELSTAT's own household type, `HB074` (1-3: one, two, three or more adults; 4-6: the same with
  dependent children; 9 other), kept only to compare with ours: in the 2023 file it doesn't match
  the households' own sizes.

- `dataset(year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L59)): The archive's dataset name for a year's public use file, e.g. `puf-hbs-2024`. · tests: unit 4, integration 5
- `classification(year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L64)): The survey's code list: "hbs-gr-2008", "ecoicop1" or "coicop2018". · tests: unit 27, integration 2
- class `Survey` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L74)): One year of the household budget survey's public use file, as read: households, persons and spending.
- `read(archive, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L190)): Read one year's public use file from the archive, in memory, into a `Survey`. · tests: integration 5

**Tests:** 141 lines with code: run by unit tests 2, by integration tests only 97, imported only 39, no test 3 (lines [131](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L131), [244](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L244), [246](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/puf.py#L246)).

<details><summary>Test cases that run it: unit 27, integration 6</summary>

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

[src/traceconomics/local/sensitivity.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/sensitivity.py)

What the sensitivity checks share: a survey's group baskets, built the way the weights run builds them.

So a check can change the survey (put spending back, reweight households) and rebuild the series
on the result. The survey's weights are calibrated as the weights run calibrates them, so a check
measures its change on top of the published method.

Only the default basket is built: purchases, imputed rent excluded. The checks measure how far
the default series move (the headline figures always use the default setting); the other options
are not measured.

- `baskets_from(year, mapped, groups, wanted)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/sensitivity.py#L25)): {(survey year, grouping, group): Basket} for the wanted (grouping, group) pairs. · tests: unit 7

**Tests:** 16 lines with code: run by unit tests 7, by integration tests only 0, imported only 9, no test 0.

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

[src/traceconomics/local/shares.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py)

Spending shares per group and item: each group's basket.

A group's share of item i is the group's total spending on i divided by its
total spending on everything in scope (plutocratic weights: a household counts
in proportion to what it spends; CPI Manual 2020 ¶1.35, ¶3.18).

Which spending (`SPENDING`, the user chooses):
- "purchases": monetary spending only, the concept of the CPI's and the HICP's own
  weights ("household final monetary consumption expenditure");
- "all": all modes, adding own production and income in kind (goods and services
  received from an employer or another household), which weigh more in poorer
  households' budgets.

- Shares are computed on the finest codes (the leaves) and summed up the tree,
  so every level adds up exactly. Items the PUF leaves out simply aren't there:
  the rest is rescaled.
- Imputed rent (COICOP 04.2) is dropped and the rest rescaled under option 1,
  kept under option 2 (in either spending concept; it is never a purchase); the
  user chooses.
- Each share comes with the number of households in the group that reported any
  spending on it (unweighted), and the Eurostat publication tier that count
  implies: under 20 "suppressed" (never shown alone; priced at the parent level),
  20-49 "flagged", 50 or more "normal" (Eurostat's publication thresholds for
  household surveys).

The sums are matrix products over households, so the same code serves one set of
weights (the estimate) or many (bootstrap replicates, see `bootstrap`).

- `leaves(codes)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L46)): The finest codes among `codes`, sorted: those no other code starts with (the total, `00`, left out). · tests: unit 44, integration 1
- `reliability(n)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L52)): The publication tier for a number of reporting households: suppressed, flagged or normal. · tests: unit 23
- class `Tree` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L58)): The leaves in scope under one imputed-rent option, and every code above them. · tests: unit 23
  - `build(all_leaves, option)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L67)): The tree for one imputed-rent option: imputed rent dropped under option 1, every parent code added. · tests: unit 23
- `group_shares(x, weights, tree)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L76)): One group's shares, codes x R, from spending and weights already zero outside the group. · tests: unit 23
- `basket(survey, spending, option)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L85)): The leaves in scope and households x leaves euros, for one spending concept and imputed-rent option. · tests: unit 23
- `memberships(groups, groupings)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L104)): (grouping, group, member mask) for every group; households without a group are in none. · tests: unit 23
- `shares(survey, groups, spending)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L114)): The groups' spending shares as a long table, one row per grouping, group, option and code. · tests: unit 22

**Tests:** 65 lines with code: run by unit tests 40, by integration tests only 0, imported only 24, no test 1 (lines [100](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/shares.py#L100)).

<details><summary>Test cases that run it: unit 45, integration 1</summary>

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
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.local.silc`

[src/traceconomics/local/silc.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py)

EU-SILC public use files: tenure and rent paid, by household and by person.

The consistency topic asks "what share of households rent?" and "how much rent do households
pay?" of several sources. Eurostat publishes SILC's tenure only by persons (`ilc_lvho02`) and no
rent amounts, so the household figures come from ELSTAT's SILC public use files, read here in
memory (the microdata are never unpacked to disk, published or synced: `archive.local_only`).

Per survey year, one table, archived as `oet-local/silc-tenure-gr-YYYY`: for all households,
owners, renters (market and reduced rent together, and each apart) and the housed free:
households counted and weighted (`DB090`), people weighted (`RB050`), and the rent paid in euros
a year.

What the file holds (ELSTAT's variable list for 2024, H file): `HH021` tenure status, 1 owner
without mortgage, 2 owner with mortgage, 3 tenant at market rent, 4 rented at a reduced rate,
5 rent-free; `HH060` "current rent related to occupied dwelling". The list gives no period for
`HH060`; Eurostat's SILC guidelines define it as monthly, and the amounts agree (a mean near
€350 among renters in 2024, against the household budget survey's €376 a month), so the yearly
total is twelve times the weighted sum. ELSTAT's own statement of the period is UNVERIFIED.
SILC asks about tenure and rent at the time of the interview, so a SILC year's figures belong to
that year (its incomes, by contrast, are the year before's).

Layouts read (checked 2026-11-08 on every file 2003-2025): one workbook "... Public Use
Files.xlsx" with sheets D\_FILE, H\_FILE and R\_FILE (from 2020) or D-FILE, H-FILE and R-FILE
(2003-2017). Tenure is `HH021` from 2010; 2003-2009 have only the older `HH020`, whose codes
ELSTAT's description of the 2008 and 2010 files gives as 1 owner, 2 tenant at market rent,
3 rented at a reduced rate, 4 rent-free (2010 holds both). The 2018 and 2019 files hold their
data as .xlsb (Excel's binary workbook), read with `pyxlsb`.
Anything else is refused, never guessed.

- `years(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py#L70)): {survey year: archive dataset} for every SILC public use file in the archive. · tests: integration 3
- `read(archive, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py#L83)): The D, H and R sheets of a year's file, as text, read from the archived 7z in memory. · tests: integration 3
- `table(sheets, year, source_version)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py#L129)): One survey year's tenure table from its D, H and R sheets: one row per tenure class. · tests: integration 3
- `code_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py#L177)): The hash of the code that shapes the table (the list: `survey_tables`). · tests: integration 1
- `run(archive, only)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/silc.py#L185)): Build and archive each year's table (every archived SILC year unless `only`); one line of report each. · tests: integration 1

**Tests:** 107 lines with code: run by unit tests 0, by integration tests only 77, imported only 30, no test 0.

<details><summary>Test cases that run it: integration 3</summary>

Integration:

- [PY-SILC-001](Tests-pytest#py-silc-001) the SILC table gives tenure and rent paid by household and person, from the archived file read in memory
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local
- [PY-SILC-003](Tests-pytest#py-silc-003) a 2003-2009 file's tenure is read from HH020 with its own codes; an unknown code is refused

</details>

## `traceconomics.local.survey_tables`

[src/traceconomics/local/survey_tables.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py)

Our survey tables: their names, where their inputs are found, and the code that shapes them.

`weights run` builds six tables per household budget survey year and `silc run` one per EU-SILC
year, from microdata that never leave the owner's machines. Each table's provenance line records
what it was built from: the code's fingerprint and every input file's hash. A build that reads the
tables must know they still match (`traceconomics check inputs`), so this module holds what that
check needs, with the standard library only: CI and the release build's check run without pandas.

Fingerprints. Each covers every file whose change can change the table: the code, and the data
files that code reads. The code is read as code: without its docstrings and comments and whatever
its layout (`code_text`), so a change to the docs never makes the tables look stale; data files are
read as they are. `tests/test_survey_tables.py` walks the imports of `weights.py` and
`silc.py` and fails if a file they reach is neither covered here nor exempted there with its
reason, so the lists can't fall behind the code.

- `code_text(source)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py#L85)): A module as the fingerprint reads it: its code alone, without docstrings or comments, in one layout. · tests: unit 5, integration 14
- `weights_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py#L115)): sha256 over the code and data files that shape the household budget survey's tables. · tests: unit 3, integration 13
- `silc_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py#L120)): sha256 over the code that shapes the EU-SILC tables. · tests: integration 14
- `mapping_hashes()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py#L125)): The mapping tables' hashes as the provenance records them (raw bytes, 12 characters). · tests: unit 3, integration 13
- `archived_tables(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/survey_tables.py#L133)): The newest archived English table 1.03 per survey year. · tests: unit 4, integration 12

**Tests:** 60 lines with code: run by unit tests 25, by integration tests only 1, imported only 34, no test 0.

<details><summary>Test cases that run it: unit 6, integration 14</summary>

Unit:

- [PY-HBS-006](Tests-pytest#py-hbs-006) V2 finds the newest archived English table 1.03 of each survey year
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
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

[src/traceconomics/local/tenure_check.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/tenure_check.py)

The tenure check: what calibrating the survey's weights to the census's tenure split changes.

The household budget survey (HBS) counts about a third fewer renting households than the census,
and the weights run calibrates every survey's household weights so renters, owners and the
housed free make up the census's split (`calibration`). This check rebuilds each survey's group
baskets both ways, on ELSTAT's weights as published and on the calibrated ones, with the same
code as the weights run, and rebuilds every published group's series on each: the report is the
change the calibration makes to each group's annual-average and December rates, to the gap
between the poorest and richest fifths and to rent's share of each basket, with each survey's
renter share before and after.

Built-in checks: the calibrated baskets equal the stored ones (otherwise the store is stale, and
the comparison would be with something else), and the tenure groups' own baskets don't move
(scaling all members of a group alike leaves its shares as they were). It reads the archive and
the store and changes nothing.

- `renter_share(weights, tenure)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/tenure_check.py#L38)): Renters' share of the weighted households whose tenure is known. · tests: unit 6
- `survey_baskets(p, wanted)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/tenure_check.py#L44)): (baskets on ELSTAT's weights, baskets calibrated, the year's note). · tests: unit 4
- `run(archive, con, groups_wanted, years)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/tenure_check.py#L68)): The change calibrating to the census's tenure split makes to each group's series and baskets. · tests: unit 3

**Tests:** 59 lines with code: run by unit tests 43, by integration tests only 0, imported only 16, no test 0.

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

[src/traceconomics/local/v2.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py)

V2: rebuild ELSTAT's published household spending from the survey microdata.

Table 1.03 gives the average monthly purchases of all households, by item.
The same figure from the microdata is the weighted mean of each household's
annual purchases, divided by 12. If our reading of the microdata and their
weights is right, the two agree to the cent.

They can't agree on items the public use file leaves out or cuts (tolls,
life insurance, "various services" and a few more), nor on
the totals that contain them. Those are listed, with the evidence, in
`data/hbs_puf_missing_items.toml`; a difference anywhere else is a failure.

The table also splits households into bands, and in some years the bands can
be rebuilt exactly from the microdata (`BANDED`). There each band is compared
the same way: that checks sums over a group of households, which is what the
spending shares are made of, and not just over all of them.

Where ELSTAT publishes coefficients of variation for mean purchases per division
(`data/hbs_published_cvs.toml`), the bootstrap that gives our shares their standard
errors is run on the same statistic and must give the same values (`cv_check`).

- class `V2Result` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L58)): One year's V2 comparison for one group: the published spending against ours, item by item. · tests: unit 9
  - `same_households()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L75)): True when the survey's weighted households match the table's, within rounding. · tests: unit 9
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L80)): True when the households match and no figure differs (excused items aside). · tests: unit 5
- class `CVResult` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L86)): One year's coefficients of variation: ELSTAT's published ones against our bootstrap's. · tests: unit 3
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L95)): True when every division's CV is within its tolerance of ELSTAT's. · tests: unit 3
- `published_cvs()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L100)): {year: entry} from the package data file of ELSTAT's published coefficients of variation. · tests: unit 1
- `cv_check(survey, published, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L108)): Our bootstrap CV (%) of mean purchases per division against ELSTAT's. · tests: unit 2
- `missing_items()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L129)): {code: [years]} of items the PUF lacks or cuts, from the package data file. · tests: unit 1
- `uncovered(survey, table, missing)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L137)): The share of all households' purchases that the PUF lacks, and the euros a month per item. · tests: unit 6
- `bands(survey, table, by)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L168)): Each household's band in the table (aligned with survey.households), from the band labels. · tests: unit 12
- `compare(survey, table, missing, group, members)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L197)): Compare one column of the table: all households, or one band given its member households. · tests: unit 10
- `compare_all(survey, table, missing)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L244)): The V2 comparisons for all households, then for each band the year's bands can be rebuilt for. · tests: unit 5
- `run(archive, years)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L261)): All households for every year, then each band for the years in BANDED. · tests: unit 2

**Tests:** 151 lines with code: run by unit tests 96, by integration tests only 0, imported only 54, no test 1 (lines [215](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/v2.py#L215)).

<details><summary>Test cases that run it: unit 21</summary>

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

</details>

## `traceconomics.local.weights`

[src/traceconomics/local/weights.py](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py)

The whole run for one survey year: archived microdata -&gt; weights table -&gt; archive (source `oet-local`).

Per year, six CSV files, each opened by `#` lines with their provenance:

- `hbs-weights-gr-YYYY`: one row per spending concept, grouping, group, imputed-rent option and
  COICOP 2018 code:
  the share of the group's spending, its standard error, how many sampled households reported
  spending on it, and the publication tier;
- `hbs-groups-gr-YYYY`: one row per grouping and group: sample size, weighted households and
  people, and the year's facts (the part of purchases the microdata leave out, the
  standard-error design);
- `hbs-limits-gr-YYYY`: the income limits between the default grouping's fifths (B: people
  ranked by equivalised money income), one row per fifth with an upper limit: the limit in euros
  a year per adult equivalent, rounded to the euro, and its standard error. A limit is the
  midpoint between the two households either side of it (`groups.cut_points`), so it is never one
  household's income alone (two households that report the same income share it);
- `hbs-hhtypes-gr-YYYY`: our household types next to ELSTAT's own (`HB074`): each type's household
  count and weighted share by both, and how many households the two place alike. Kept as a
  record for comparing our figures with the official ones; the consistency topic (module5)
  publishes it, module1 doesn't read it. If fewer
  than 90% of households agree, the run stops for a look (our bug or theirs), unless the year is
  a known case (`ELSTAT_TYPE_UNUSABLE`).
- `hbs-rent-gr-YYYY`: rent paid, by tenure (renters, owners, housed free, and all households):
  households counted and weighted, people weighted, and the rent households pay for their main
  home in euros a year (the weighted sum of code 0411, all modes, as the survey records it). For
  the consistency topic, which lines the survey's rent up against the census, EU-SILC and the
  national accounts; module1 doesn't read it.
- `hbs-spending-gr-YYYY`: our reading of the survey file against ELSTAT's published spending
  table (table 1.03, average monthly purchases by item), the V2 check: per column (all
  households, and each band where the year's bands can be rebuilt) and item, ELSTAT's figure,
  ours, and whether they match to the cent, differ, or are excused (an item the public file lacks
  or cuts, `data/hbs_puf_missing_items.toml`); one row per column gives both household totals.
  For the consistency topic, which publishes it; module1 doesn't read it.

Only aggregates are written, and the files are meant to be published, so a count under 20 is
written as "&lt;20" (as Eurostat does), never as a number. Cells under 20 keep their share: it is
used for computation, priced at the parent level.

The files hold no run date, so rerunning with the same inputs and code gives the same bytes and
the archive keeps a single copy.

- `code_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L150)): sha256 over the code and data files that shape the result (the list: `survey_tables`). · tests: unit 3
- class `Prepared` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L160)): One survey ready for the groups' shares: as read, and with its weights calibrated. · tests: unit 3
  - `recalibrate(w)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L171)): The same calibration applied to other weights (bootstrap replicates). · tests: unit 3
- `prepare(archive, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L176)): One survey year read and calibrated to its tenure target, with its groups and its COICOP 2018 mapping. · tests: unit 12
- `build(archive, year, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L186)): (weights, groups, limits, household types, rent, spending check, provenance) for one survey year. · tests: unit 3
- `types_table(survey, groups, year, source_version)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L295)): Our household types next to ELSTAT's own. · tests: unit 7
- `rent_table(survey, groups, year, source_version)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L337)): Rent paid for the main home, by tenure and for all households. · tests: unit 4
- `spending_table(results, year, source_version)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L366)): V2's comparison as a table, with a row of household totals per column and every item compared. · tests: unit 4
- `limits_table(survey, year, replicates, source_version, calibrate)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L405)): The limits between the default grouping's parts, rounded to the euro (half to even). · tests: unit 5
- `run(archive, years, replicates)` ([source](https://github.com/agardelakos/traceconomics/blob/8bea1dab962edc50673cd44ccf1eca00cc0216d7/src/traceconomics/local/weights.py#L441)): Build and archive each year; return one line of report per year. · tests: unit 3

**Tests:** 157 lines with code: run by unit tests 103, by integration tests only 0, imported only 54, no test 0.

<details><summary>Test cases that run it: unit 21</summary>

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
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds

</details>
