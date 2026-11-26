# `traceconomics.module1`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5).

What the tests run comes from the coverage of commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.module1`](#traceconomicsmodule1) · [`traceconomics.module1.attribution`](#traceconomicsmodule1attribution) · [`traceconomics.module1.availability`](#traceconomicsmodule1availability) · [`traceconomics.module1.benchmarks`](#traceconomicsmodule1benchmarks) · [`traceconomics.module1.checks`](#traceconomicsmodule1checks) · [`traceconomics.module1.combinations`](#traceconomicsmodule1combinations) · [`traceconomics.module1.combos_check`](#traceconomicsmodule1combos_check) · [`traceconomics.module1.contributions`](#traceconomicsmodule1contributions) · [`traceconomics.module1.index`](#traceconomicsmodule1index) · [`traceconomics.module1.originals`](#traceconomicsmodule1originals) · [`traceconomics.module1.output`](#traceconomicsmodule1output) · [`traceconomics.module1.prices`](#traceconomicsmodule1prices) · [`traceconomics.module1.schedule`](#traceconomicsmodule1schedule) · [`traceconomics.module1.weights_check`](#traceconomicsmodule1weights_check) · [`traceconomics.module1.weights_used`](#traceconomicsmodule1weights_used)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-module1-dark.svg"><img src="code-map-module1-light.svg" alt="Stacked bars: the lines of each module of module1, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| attribution.py | 68 | 76% |  | 22% | 1% |
| availability.py | 108 | 69% | 2% | 29% |  |
| benchmarks.py | 137 | 75% |  | 24% | 1% |
| checks.py | 133 | 77% |  | 23% |  |
| combinations.py | 30 | 67% | 27% |  | 7% |
| combos\_check.py | 98 |  | 77% | 23% |  |
| contributions.py | 48 | 90% |  | 10% |  |
| index.py | 72 | 53% |  | 47% |  |
| originals.py | 86 | 81% |  | 15% | 3% |
| output.py | 192 | 40% | 54% |  | 6% |
| prices.py | 80 | 79% |  | 15% | 6% |
| schedule.py | 76 | 66% |  | 34% |  |
| weights\_check.py | 34 | 68% | 6% | 26% |  |
| weights\_used.py | 103 | 66% |  | 34% |  |

## `traceconomics.module1`

[src/traceconomics/module1/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/__init__.py)

Module 1: inflation by household group, built from the store and the local weights.

_No lines with code._

## `traceconomics.module1.attribution`

[src/traceconomics/module1/attribution.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py)

V5: our default series against Bruegel's, one setting at a time (tier C: report and explain).

The Q1-Q5 gap in annual averages, rung by rung:

  Bruegel's side (ECOICOP v1 HICP, Eurostat HBS 2020 weights at 3 digits, fixed):
  B0  Bruegel as published
  B1  the same weights, chained at December instead of a weighted sum of year-on-year rates
  Our side (COICOP 2018):
  O3  our survey-2020 weights at 3 digits, fixed, HICP prices, chained
  O2  our weights for each year (Rule N), 3 digits, HICP prices
  O1  the same at the finest detail
  O0  our default: the same with CPI prices

B1 -&gt; O3 is the weights themselves: Eurostat's published quintile structure against our microdata
shares for the same survey (and the classification's change from ECOICOP v1 to COICOP 2018,
which can't be separated from it). Each other step changes one setting.

- `at_level(baskets, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py#L37)): The same baskets keeping only the codes with `digits` digits (shares and reliability), not rescaled. · tests: unit 2
- `gap(q1, q5)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py#L48)): Q1's annual-average rate minus Q5's, for each year in YEARS both series cover. · tests: unit 1
- `v5_bruegel(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py#L54)): Bruegel's Q1-Q5 gap against ours, one setting at a time: {rung: {year: gap in pp}}. · tests: unit 2
- `v5_kepe(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py#L113)): Our default against KEPE (P20 - R20 gap), one setting at a time. · tests: unit 1

**Tests:** 68 lines with code: run by unit tests 52, by integration tests only 0, imported only 15, no test 1 (lines [34](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/attribution.py#L34)).

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-BENCH-002](Tests-pytest#py-bench-002) baskets are cut to one level of the tree
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-011](Tests-pytest#py-bench-011) V5 walks from KEPE's published gap to our default
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error

</details>

## `traceconomics.module1.availability`

[src/traceconomics/module1/availability.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py)

Which periods each option covers, what is greyed out and why: built from the series themselves.

Nothing here is typed in by hand except the reasons' wording: the periods come from what each
combination actually covers, so the table can't promise a month the data don't have.

```text
options     per option value: the periods available, the periods greyed out (with a reason),
            and notes that apply to it
fixed       option values this country can't have, and why
identical   pairs of combinations that must agree, and over which periods
series      per combination and group: periods, the survey behind each year's weights, and
            the periods that carry a footnote
```

- class `Summary` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L66)): What the table needs from one series (the series itself isn't kept). · tests: unit 2, integration 7
  - `of(s)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L79)): The summary of one series: its setting, periods, surveys and footnotes. · tests: unit 2, integration 7
- `footnotes(m)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L96)): The footnotes a series carries: hospital services left out, the lockdown survey, first estimates. · tests: unit 2, integration 7
- `build(summaries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L136)): The availability table from every series' summary: periods, options, fixed values, identical pairs, series. · tests: unit 2, integration 7
- `identical(summaries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L218)): The pairs of combinations that must agree by construction. · tests: unit 2, integration 7
- `write(folder, table)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/availability.py#L239)): Write the table to `availability.json` and its options to `availability.csv` in `folder`; returns both. · tests: unit 1, integration 7

**Tests:** 108 lines with code: run by unit tests 75, by integration tests only 2, imported only 31, no test 0.

<details><summary>Test cases that run it: unit 2, integration 7</summary>

Unit:

- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.module1.benchmarks`

[src/traceconomics/module1/benchmarks.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py)

Other studies' Greek series, rebuilt with their own settings (V4).

This shows that the differences from ours come from choices, not from errors.

Bruegel ("Inflation inequality in the European Union and its drivers", version of 25 October
2024): for each month, a quintile's inflation is the weighted sum of its categories' year-on-year
HICP rates, with weights from Eurostat's household budget survey structure by income quintile
(hbs\_str\_t223, wave 2020, 3 digits, per mille, the same weights throughout), imputed rent (CP042)
left out. Categories without a 3-digit index are taken at 2 digits ("a lower level of granularity"
for some categories, e.g. CP08, in Bruegel's table 1).

Margins (tier B): monthly rates within 0.2 percentage points; annual averages 0.1 (target), 0.2
(limit). A month whose own HICP column (Bruegel's figure 1) differs from the final official
rate was built on provisional data: it is listed, not compared (September 2024, Bruegel's last
month, used the flash estimate).

- `hbs_structure(archive, wave, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L38)): {quintile: {3-digit code: per mille}} from the archived hbs\_str\_t223. · tests: unit 5
- `bruegel_published(archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L57)): {"QU1"|"QU5"|"TOTAL"|"HICP": {"YYYY-MM": rate}} from Bruegel's figure 1 data. · tests: unit 4
- class `V4Result` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L77)): One V4 comparison: months compared, the worst monthly gap, and the annual averages, ours and theirs. · tests: unit 2
  - `worst_month_gap()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L87)): The largest monthly gap in percentage points; 0 when no month was compared. · tests: unit 2
  - `worst_annual_gap()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L92)): The largest annual-average gap in percentage points; 0 when no year was complete. · tests: unit 2
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L97)): True when both the monthly and the annual-average gaps are within their limits. · tests: unit 2
- `bruegel_rebuild(con, archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L102)): {"QU1"|"QU5": {period: rate}}: Bruegel's method with Bruegel's inputs. · tests: unit 2
- `v4_bruegel(con, archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L133)): Our rebuild of Bruegel's Q1 and Q5 against its published rates, one V4Result per quintile. · tests: unit 1
- `kepe_published()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L172)): KEPE's 2025 study's published figures, read from the package data file `benchmarks_gr.toml`. · tests: unit 3
- `kepe_rule(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L183)): KEPE's timing: the same year's survey for 2016-2022, ELSTAT's rule (survey y-2) after. · tests: unit 1
- `divisions_only(baskets)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L196)): The same baskets cut to the 2-digit divisions (KEPE prices the 12 divisions). · tests: unit 3
- `v4_kepe(con)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L208)): KEPE's settings, with the two it doesn't state tested both ways. · tests: unit 1

**Tests:** 137 lines with code: run by unit tests 103, by integration tests only 0, imported only 33, no test 1 (lines [191](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/benchmarks.py#L191)).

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

## `traceconomics.module1.checks`

[src/traceconomics/module1/checks.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py)

Checks of module 1 against the official CPI (V3).

V3 is a ladder that changes one thing at a time, so each difference has one cause:

```text
L0  the official CPI (which the engine rebuilds exactly from ELSTAT's own weights: V1-CPI)
L1  our all-households weights from the survey microdata, with ELSTAT's own timing (survey
    y-2, price-updated to December y-1): L1 - L0 is the weights data (the public use file
    against ELSTAT's full survey; the items the file leaves out; our mapping of old codes)
L2  the same with our timing rule (Rule N: survey y-1): L2 - L1 is the timing rule
```

Annual-average rates; a year where L1 differs from L0 by more than REPORT\_PP is listed for an
explanation. Report only: no pass or fail (the margin is tier C).

- class `V3Row` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L53)): One year of the V3 ladder: the official CPI's annual-average rate and our L1 and L2 rates. · tests: unit 1
  - `weights_effect()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L62)): L1 minus the official rate: the effect of the weights data, in percentage points. · tests: unit 1
  - `timing_effect()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L67)): L2 minus L1: the effect of the timing rule, in percentage points. · tests: unit 1
- `v3(con, archive, spending)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L72)): The V3 ladder, one row for each year after FIRST\_L1 that has the official, L1 and L2 rates. · tests: unit 1
- class `V6Result` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L99)): The V6 result: contributions compared, how many are equal at two decimals, and the largest gap.
- `v6(con, archive, first_year, last_year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L107)): Rebuild Eurostat's euro-area division contributions to the annual HICP rate with our `ribe` code. · tests: unit 2
- `v_prices(con, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L184)): Per year: how far apart the CPI's and the HICP's annual rates are for the same item code. · tests: unit 1
- `seam(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/checks.py#L232)): {group: (Jan-to-Dec 2010 movement with the original prices, with the re-issued ones)}, in %. · tests: unit 1

**Tests:** 133 lines with code: run by unit tests 103, by integration tests only 0, imported only 30, no test 0.

<details><summary>Test cases that run it: unit 5</summary>

Unit:

- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-004](Tests-pytest#py-mchk-004) V3 compares the official CPI with our two rungs year by year
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices

</details>

## `traceconomics.module1.combinations`

[src/traceconomics/module1/combinations.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py)

Every combination of module 1's user options, and the table saying which are available when.

The options (each with a default, the first value listed):

```text
spending        purchases | all          what a household's basket counts
imputed_rent    excluded | included      owners' imputed rent, priced with actual rents if kept
price_source    cpi | hicp               ELSTAT's national CPI or Eurostat's HICP item indices
weights_timing  N | F | U                which survey's pattern each year uses (`schedule`)
tutoring        priced | excluded        tutoring from 2026, when the CPI stops weighting it
```

and the grouping of the quintile groups (A, B, C). The all-households, tenure and pensioner
groups don't depend on the grouping, so every setting has 15 quintile groups and 6 others.

Every combination is computed on its own, even where two must come out the same (the two
tutoring options before 2026): the checks then confirm that they do, which catches an option
passed to the wrong place.

- `settings()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py#L42)): All 48 settings, the default first. · tests: unit 3, integration 3
- `label(setting)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py#L50)): The setting's option values joined with "/", in the order of OPTIONS (e.g. "purchases/excluded/cpi/N/priced"). · tests: unit 5, integration 1
- `iterate(con, archive, *, when, only, groups, blocks, baskets)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py#L55)): (setting, its series, {price source: blocks}) for every setting in `only`, one at a time. · tests: unit 1, integration 3

**Tests:** 30 lines with code: run by unit tests 20, by integration tests only 8, imported only 0, no test 2 (lines [65](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py#L65), [70](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combinations.py#L70)).

<details><summary>Test cases that run it: unit 5, integration 4</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BANDS-006](Tests-pytest#py-bands-006) a bands run prepares each survey once, and every option's replicates get that survey's calibration
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-COMBO-001](Tests-pytest#py-combo-001) 48 settings, with the default first

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.module1.combos_check`

[src/traceconomics/module1/combos_check.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py)

Checks on every combination of the options, read from the written files.

Identities (strict): what must hold by construction, so a failure means an option was passed to
the wrong place, or a file was written wrongly:
  - the two tutoring options agree before 2026 (index, rates, weights used, contributions);
  - the default combination equals a saved earlier build of it (index, rates, contributions);
  - each series' division contributions add up to its annual rate;
  - every series in the files is in the availability table, and the other way round.

Reports (no pass or fail): what each option changes, for the method's explanations:
  - price source: CPI against HICP, same weights (`source`);
  - timing: the Q1-Q5 gap under rules N, F and U (`timing`);
  - imputed rent: its weight and what keeping it changes (`rent`);
  - tutoring: 2026 under both options, and each group's 2024 split (`tutoring`).

- `tutoring_identity(con)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L54)): Whether the two tutoring options give the same rows in every table before 2026, as (passed, message). · tests: integration 3
- `baseline_identity(con, baseline)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L67)): The default combination against an earlier build of it (which may hold fewer groups). · tests: integration 2
- `contribution_identity(con)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L87)): Whether each series' division contributions add up to its annual rate, as (passed, message). · tests: integration 3
- `availability_identity(con, folder)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L103)): Whether the series written and the series in `availability.json` are the same, as (passed, message). · tests: integration 4
- `identities(folder, baseline)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L130)): Every strict identity on the written files, as (name, passed, message). · tests: integration 3
- `where(**changes)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L171)): A SQL condition selecting the default combination, with the options in `changes` replaced. · tests: integration 7
- `source(folder)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L176)): All households and the B gap, annual averages: CPI against HICP prices, same weights. · tests: integration 1
- `timing(folder, grouping)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L191)): The Q1-Q5 annual-average gap of one grouping under rules N, F and U: {year: {rule: gap}}. · tests: integration 1
- `rent(folder)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L205)): Per group: the imputed-rent weight (2025, option kept) and the change in annual-average rates. · tests: integration 3
- `tutoring(folder, period)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/combos_check.py#L233)): Per group (grouping B and all households): the annual rate in the newest month under both options. · tests: integration 1

**Tests:** 98 lines with code: run by unit tests 0, by integration tests only 75, imported only 23, no test 0.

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

## `traceconomics.module1.contributions`

[src/traceconomics/module1/contributions.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/contributions.py)

How much each division adds to a group's annual rate: Eurostat's additive (Ribe) contributions.

HICP Methodological Manual 2024, section 8.6.3, equation 8.42. For month m of year t, with P the
group's index and P\_H the group's own index for division H (its leaves, its weights):

```text
this-year term  TYT_H = P(Dec t-1 / m, t-1) * (P_H(m t / Dec t-1) - 1) * w_H(t)
last-year term  LYT_H = (P_H(Dec t-1 / m, t-1) - 1) * w_H(t-1, price-updated to m of t-1)
```

where the last-year weight is w\_H(t-1) \* P\_H(m t-1 / Dec t-2) / P(m t-1 / Dec t-2) (equation
8.4c). The contributions of all divisions add up to the annual rate exactly (by construction);
they are computed from unrounded data and shown with two decimals, as Eurostat does.

Sub-indices are the group's own, not the CPI's published division indices: only the group's own
weights and leaves make the parts add up to the group's rate.

- `division_links(series, blocks, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/contributions.py#L23)): {year: {division: {"w": weight, "links": {period: link to Dec of year-1}}}}. · tests: unit 3, integration 7
- `ribe(series, blocks, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/contributions.py#L44)): {period: {division: contribution in percentage points}} for every month with an annual rate. · tests: unit 3, integration 7

**Tests:** 48 lines with code: run by unit tests 43, by integration tests only 0, imported only 5, no test 0.

<details><summary>Test cases that run it: unit 3, integration 7</summary>

Unit:

- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.module1.index`

[src/traceconomics/module1/index.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py)

Module 1: each group's inflation, from the weights it uses and the CPI's item indices.

For every group: the weights-timing rule picks a survey for each index year; the weights used
are that survey's shares, priced and price-updated (`weights_used`); the engine chains the years
at December, each year with its own block of CPI prices. The index is rebased so that the 2025
average is 100, and published with two decimals; rates are computed from the published index and
shown with one decimal, as Eurostat does (HICP Methodological Manual 2024, section 11.4.6).

Every item must be priced in every month: a group whose coverage falls below 1 fails the run,
rather than quietly rescaling.

- class `Series` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L51)): One group's series under one setting: the weights schedule, the weights used, the chain and the index. · tests: unit 8, integration 7
  - `index_unit()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L67)): I25 for 2025 = 100; a series ending before 2025 is on its last complete year. · tests: unit 3, integration 7
  - `rates()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L71)): period -&gt; {"annual": ..., "monthly": ...}, from the published index (one decimal shown later). · tests: unit 6, integration 7
  - `annual_average_rates()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L79)): {year: rate}: the change in the published index's annual average, where both years are complete. · tests: unit 5, integration 7
- `build(con, grouping, group, *, spending, when, blocks, baskets, rule, first_year, options)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L85)): One group's series. · tests: unit 14, integration 10
- `price_blocks(con, archive, when)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L146)): The default prices: ELSTAT's re-issued table 07 from 2011, its original tables for 2008-2010. · tests: unit 1
- `build_all(con, archive, *, spending, groups, when)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/index.py#L156)): The series of every published group (or `groups`) under the default options, for one spending definition. · tests: unit 1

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

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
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

## `traceconomics.module1.originals`

[src/traceconomics/module1/originals.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py)

CPI prices for 2008-2010 from ELSTAT's original (pre-recode) tables, in COICOP 2018 codes.

ELSTAT's re-issued table 07 starts in 2010-01, so it can't link 2010 to December 2009, nor
price-update weights with 2008 or 2009 prices. The original tables can: they hold each item's
monthly index in ELSTAT's old code list (ECOICOP version 1 subclasses, some split into 6-digit
items).

- All three years are put on one base, 2009 = 100: the 2008 and 2010 files are on it already;
  the 2009 file (base 2005) is divided by each item's 2009 average. With that, the files give
  ELSTAT's published annual rates for every month of 2009 and 2010 exactly.
- 2009 and 2010 become blocks of movements since the previous December (each code at 100 in
  December of the year before), the form the engine links. 2008 becomes a block of levels with
  each item's 2008 average at 100, enough to price-update survey-2008 weights.
- The old item numbers are national, not ECOICOP v1's: the same number can mean something else
  (07221 is "car fuels" and 07222 "lubricants" in the old list; in ECOICOP v1 they are diesel and
  petrol). The 4-digit classes are the COICOP classes (their 2010 movements match the re-issued
  series within 0.5 pp for 43 of the 56 classes both have, within 2 pp for 52). So the bridge is
  at class level: every ECOICOP v1 subclass takes its class's movement from the old table (or
  its group's, or division's, where ELSTAT published no class row), and is carried to COICOP
  2018 with the same table the survey weights use. A COICOP 2018 code's movement is the weighted
  mean of the subclasses that map into it (each class's weight shared equally by its subclasses,
  times the mapping share). Every parent level is built the same way, so the engine can fall back
  to a parent as it does with the re-issued series. Within a class, 2009 and 2010 therefore have
  no finer detail.

These are an older version of ELSTAT's prices than the re-issued series used from 2011: the
re-issue recomputed 2010 rather than re-coding it (`seam` measures the difference).

- `read(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L41)): Each year's original table 07, parsed from the archive. · tests: unit 2
- `on_base_2009(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L54)): {year: {old code: {"YYYY-MM": index on 2009 = 100}}}. · tests: unit 2
- `to_2018(t, levels, previous, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L89)): One year's block in COICOP 2018 codes (all levels), and the v1 subclasses that couldn't be priced. · tests: unit 2
- `blocks(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L137)): ({2008: levels block, 2009: block, 2010: block}, {year: v1 subclasses not priced}). · tests: unit 1

**Tests:** 86 lines with code: run by unit tests 70, by integration tests only 0, imported only 13, no test 3 (lines [66](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L66), [117–118](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/originals.py#L117-L118)).

<details><summary>Test cases that run it: unit 6</summary>

Unit:

- [PY-ORIG-001](Tests-pytest#py-orig-001) the 2005-based file is put on the 2009 base
- [PY-ORIG-002](Tests-pytest#py-orig-002) a subclass takes its class's row, else its group's, else its division's
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-004](Tests-pytest#py-orig-004) needing December 2009, a subclass takes only a row that has it
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-ORIG-006](Tests-pytest#py-orig-006) a missing original table is named

</details>

## `traceconomics.module1.output`

[src/traceconomics/module1/output.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py)

Write module 1's results: one folder, rebuildable from the store at any time.

```text
<out>/gr/m1/m1_index.{csv,parquet}          the group indices (2025 = 100)
<out>/gr/m1/m1_rates.{csv,parquet}          annual, monthly and annual-average rates; the Q1-Q5 gap
<out>/gr/m1/m1_weights_used.{csv,parquet}   the price-updated weights each index year used
<out>/gr/m1/m1_contributions.{csv,parquet}  each division's contribution to each group's annual
                                            rate, and to the Q1-Q5 gap (percentage points)
<out>/gr/m1/availability.{json,csv}         which periods each option covers, what is greyed
                                            out and why, and per-combination notes
<out>/gr/m1/metadata.json                   dimensions, sources, method notes, and a manifest
                                            of every input the numbers came from
<out>/gr/m1/validation/...                  groups computed only to check other studies' settings
```

The Parquet files hold every combination of the options; the CSV files hold the default
combination only (all of them as CSV would be about 1.5 GB).

Series are keyed by named dimensions in a fixed order (`KEY`): adding an option later adds a
value, never a new identity. The files hold no run date in their rows; the manifest records when
they were built and from which input files.

- `code_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L77)): The first 16 hex digits of a SHA-256 over the code files in CODE, with line endings normalised. · tests: unit 2, integration 7
- `quality(unit, period, price_source)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L99)): The flag for a value, or "" when its period is past the flag's reach. · tests: unit 5, integration 8
- `is_default_row(r)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L126)): True for a row of the default combination, the one the CSV files hold. · tests: integration 8
- `published_weights(u)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L143)): {code: (weight, priced with, cells)}, with small cells merged into one "rest of" row per parent. · tests: unit 4, integration 8
- `series_rows(s, contrib)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L157)): (table, row) for one series. · tests: unit 3, integration 8
- `gap_rows(lo, hi, clo, chi)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L192)): (table, row) for the Q1-Q5 gap of one grouping and setting. · tests: unit 1, integration 8
- `setting_of(s)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L225)): A series' setting as a hashable key: its spending, then its options sorted by name. · tests: unit 2, integration 8
- `iter_rows(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L230)): (table, row) for a list of series, then the Q1-Q5 gap of every quintile grouping and setting. · tests: unit 2, integration 8
- `rows(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L251)): Every row of a list of series and of their Q1-Q5 gaps, by table name. · tests: unit 2, integration 6
- class `Writer` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L259)): Streams rows to disk a batch of series at a time. · tests: integration 8
  - `add(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L276)): Write the rows of a batch of series and widen the first and last period seen. · tests: integration 8
  - `close()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L289)): Close the CSV files and turn each table's full CSV into Parquet, deleting the CSV. · tests: integration 8
- `parquet_connection()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L310)): A DuckDB connection for writing Parquet files. · tests: unit 1, integration 13
- `write_validation(folder, validation, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L336)): Write the validation series' tables under `validation/` in `folder`; empty tables are skipped. · tests: integration 6
- `write_metadata(folder, *, first_period, last_period, manifest, notes)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L371)): Write `metadata.json`: dimensions, units, quality flags, sources, notes, attribution, manifest. · tests: unit 1, integration 7
- `write(out_dir, series, validation, manifest, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L417)): Write a list of series in one go (a few series, or tests). · tests: integration 5
- `manifest(con)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L427)): Which archived files the inputs came from, and how fresh they were. · tests: integration 3

**Tests:** 192 lines with code: run by unit tests 77, by integration tests only 103, imported only 0, no test 12 (lines [321–329](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L321-L329), [333](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L333), [341](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L341), [379](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/output.py#L379)).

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

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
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

## `traceconomics.module1.prices`

[src/traceconomics/module1/prices.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py)

CPI prices from the store, one block per year, and the price ratios built from them.

ELSTAT publishes the CPI's item indices in one file a year (table 07). The file for year y holds
the twelve months of y and, from 2014, December of y-1, the month each year is linked to. The
same December can therefore appear twice (in its own year's file and as the next year's link
month), and the two copies needn't agree to the last digit. So each year keeps its own block:
the months of y from the file for y, and its December y-1 from the same file, or, for files
without that column (2010-2013), from the previous year's file.

Ratios over several years (price-updating an older survey) are chained through each year's own
block, never taken between two blocks' levels.

- `cpi_blocks(con, when)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L25)): {year: {code: {"YYYY-MM": index}}}: each year's months plus its link month, as known at `when`. · tests: unit 3, integration 1
- `year_ratio(blocks, code, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L74)): December of `year` over December of year-1, within year's block. · tests: unit 13, integration 10
- `update_factor(blocks, code, survey, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L82)): P(December of year-1) / P(average of the survey year), chained through each year's block. · tests: unit 18, integration 10
- `hicp_blocks(con, when, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L109)): {year: {code: {"YYYY-MM": index}}} from Eurostat's HICP item indices (2025=100), as known at `when`. · tests: unit 1

**Tests:** 80 lines with code: run by unit tests 63, by integration tests only 0, imported only 12, no test 5 (lines [30–31](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L30-L31), [100](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L100), [118–119](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/prices.py#L118-L119)).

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

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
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

## `traceconomics.module1.schedule`

[src/traceconomics/module1/schedule.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py)

Which survey's spending pattern each index year uses: the weights-timing rule.

Rule N (the default): the weights for year y are, finally, those of survey y-1, the pattern the
law asks weights to represent (Reg. 2020/1148, Art. 3(1)(b): "representative of year t-1").
That survey's microdata come out about 16 months into year y, so until then year y uses a
first estimate: the newest survey whose microdata were available when the year began. When
survey y-1 arrives, year y is revised once, to the final weights.

For years computed after the fact, the final weights apply directly whenever survey y-1 exists.

- class `Entry` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L23)): Which survey one index year's weights come from, from which month, and whether they are final. · tests: unit 1
  - `price_update_from()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L33)): Shares are moved from the survey year's average prices to December of y-1. · tests: unit 1
- `releases()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L38)): {survey year: {"available": date, "basis": ..., "note": ...}} from the package data file. · tests: unit 16, integration 11
- `rule_n(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L46)): The weights schedule for `years`, given the surveys we hold. · tests: unit 17, integration 10
- `elstat_rule(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L74)): ELSTAT's own rule for the CPI, for comparison only: survey y-2, price-updated to December y-1. · tests: unit 1
- `rule_f(years, surveys, release_dates, lag)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L86)): Rule F: weights fixed when the year begins and never revised. · tests: unit 6, integration 2
- `rule_u(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L107)): Rule U: the same year's survey, as in studies made after the fact (KEPE). · tests: unit 5, integration 6
- `unusable(grouping, survey)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L135)): Whether the survey's groups for this grouping are left out (see UNUSABLE\_INCOMES). · tests: unit 27, integration 10
- `held_for_rule(grouping, surveys)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L140)): The surveys a rule may pick for the grouping: those held, plus unusable ones with a held stand-in. · tests: unit 15, integration 10
- `with_stand_ins(grouping, entries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/schedule.py#L150)): The schedule with every unusable survey replaced by its stand-in. · tests: unit 15, integration 10

**Tests:** 76 lines with code: run by unit tests 50, by integration tests only 0, imported only 26, no test 0.

<details><summary>Test cases that run it: unit 35, integration 11</summary>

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

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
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

## `traceconomics.module1.weights_check`

[src/traceconomics/module1/weights_check.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_check.py)

The newest year's weights follow rule N: checked in every release build, from the outputs.

Module 1's default timing rule (rule N, `schedule.py`) decides which survey's spending pattern
each index year uses. Its unit tests check the rule; this check, a step of every release build,
checks that the outputs really used it for the year that changes: the newest. That year's weights
switch when a new year starts (January's release) and when a new survey year arrives, and no
published figure would show a wrong switch: ELSTAT's CPI check covers ELSTAT's basket, not ours.

Rule N for the newest year y, restated here rather than called, so a mistake in either fails:
- final, from survey y-1, when we hold it;
- otherwise a first estimate, from the newest survey we hold whose public file was out before
  1 January of y (dates in `data/hbs_puf_releases.toml`).
The weights must also reach the series' last year: a schedule that stops early leaves the newest
months without weights.

- `expected(year, held, releases)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_check.py#L30)): (survey, status) rule N gives the index year `year`; None if no survey can be used. · tests: unit 3, integration 1
- `held_surveys(con)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_check.py#L38)): The survey years whose weights the store holds. · tests: integration 1
- `check(folder, held, releases)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_check.py#L46)): Problems with the newest year's weights in the module 1 outputs `folder` (gr/m1); none: ok. · tests: unit 2, integration 1

**Tests:** 34 lines with code: run by unit tests 23, by integration tests only 2, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 3, integration 1</summary>

Unit:

- [PY-WCHK-001](Tests-pytest#py-wchk-001) rule N, restated: final from survey y-1 if held, else the newest survey out before 1 January
- [PY-WCHK-002](Tests-pytest#py-wchk-002) outputs whose newest year follows rule N pass, and other timing rules are not judged
- [PY-WCHK-003](Tests-pytest#py-wchk-003) a wrong weights switch in the newest year fails the check, naming the group and what rule N gives

Integration:

- [PY-SITEDATA-007](Tests-pytest#py-sitedata-007) the made-up outputs pass the build's weights check

</details>

## `traceconomics.module1.weights_used`

[src/traceconomics/module1/weights_used.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py)

The weights each index year actually uses: survey shares, priced and price-updated.

For an index year y and a group, from the survey chosen by the weights-timing rule:

1. take the group's shares on the finest codes (the leaves);
2. decide which index prices each leaf (`pricing_map`), in this order:
  - an item with no index under the method is dropped and the rest rescaled: games of chance
  (09.4.7) while the price source has no index for them;
  - education not defined by level (10.5, mostly tutoring) is priced with secondary education
  (10.2), where tutoring prices are collected, whenever the price source has no 10.5 index
  for the year (the CPI never has one; the HICP has one until 2014);
  - imputed rent (04.2, kept only under the option that keeps it) has no price index in the CPI
  or the HICP, and is priced with actual rents paid by tenants (04.1.1), the rental-equivalence
  approach;
  - a leaf reported by fewer than 20 sampled households in the group is priced at the level of
  its nearest ancestor reported by 20 or more (Eurostat's "not published" tier; pricing
  unreliable cells at a sturdier level);
  - otherwise its own index, and failing that its nearest ancestor's (the engine's search);
3. price-update each share from the survey year's average prices to December y-1, with the
  index that prices it, and rescale to 1:  w = s \* P(Dec y-1) / P(average of survey year).

Under the option that leaves tutoring out from 2026 (as ELSTAT's CPI does from that year, by
giving 10.5 no weight), 10.5 is removed before step 3. A survey coded in COICOP 2018 (from 2024)
holds tutoring in 10.5 alone. An older survey filed it under the school level it served, inside
10.1 and 10.2, where it can't be told apart; there the group's own split in the first survey
coded both ways is used (`tutoring_fraction`): that share of the group's 10.1 + 10.2 + 10.5 is
removed, first all of 10.5, then the rest from 10.1 and 10.2 in proportion.

- class `Basket` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L53)): One group's survey basket: code -&gt; share (every level) and code -&gt; reliability tier. · tests: unit 21, integration 10
  - `leaves()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L59)): The codes with a positive share and no positive-share code below them, in basket order. · tests: unit 21, integration 10
- `has_index(block, code)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L70)): Whether the block holds an index for the code or anything below it. · tests: unit 9, integration 3
- `pricing_map(basket, block)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L75)): leaf -&gt; the code whose index prices it, or DROP (see the module docstring). · tests: unit 20, integration 10
- class `Used` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L93)): The weights one index year uses: price-updated leaf weights, what prices each leaf, and what was dropped.
- `tutoring_fraction(basket)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L106)): 10.5's share of 10.1 + 10.2 + 10.5 in a survey coded in COICOP 2018. · tests: unit 13, integration 10
- `exclude_tutoring(leaves, fraction)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L115)): (leaves without tutoring, {leaf: share removed}); see the module docstring. · tests: unit 6, integration 2
- `weights_used(basket, entry, blocks, *, tutoring, tutoring_split)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L136)): The weights one index year uses, from a basket's shares, price-updated to December of the year before. · tests: unit 18, integration 10
- `load_baskets(con, *, spending, imputed_rent, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/module1/weights_used.py#L182)): {(survey year, grouping, group): Basket} from the store's weights tables. · tests: unit 1

**Tests:** 103 lines with code: run by unit tests 68, by integration tests only 0, imported only 35, no test 0.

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

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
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
