# `traceconomics.group_inflation`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`af9c2d9`](https://github.com/agardelakos/traceconomics/commit/af9c2d992f8752efffff1a78c1bbce87f52228f9).

What the tests run, module by module: [Code map: `traceconomics.group_inflation`](Code-map-group_inflation).

[Code reference](Code) · [`traceconomics.group_inflation`](#traceconomicsgroup_inflation) · [`traceconomics.group_inflation.attribution`](#traceconomicsgroup_inflationattribution) · [`traceconomics.group_inflation.availability`](#traceconomicsgroup_inflationavailability) · [`traceconomics.group_inflation.benchmarks`](#traceconomicsgroup_inflationbenchmarks) · [`traceconomics.group_inflation.checks`](#traceconomicsgroup_inflationchecks) · [`traceconomics.group_inflation.combinations`](#traceconomicsgroup_inflationcombinations) · [`traceconomics.group_inflation.combos_check`](#traceconomicsgroup_inflationcombos_check) · [`traceconomics.group_inflation.contributions`](#traceconomicsgroup_inflationcontributions) · [`traceconomics.group_inflation.index`](#traceconomicsgroup_inflationindex) · [`traceconomics.group_inflation.originals`](#traceconomicsgroup_inflationoriginals) · [`traceconomics.group_inflation.output`](#traceconomicsgroup_inflationoutput) · [`traceconomics.group_inflation.prices`](#traceconomicsgroup_inflationprices) · [`traceconomics.group_inflation.schedule`](#traceconomicsgroup_inflationschedule) · [`traceconomics.group_inflation.weights_check`](#traceconomicsgroup_inflationweights_check) · [`traceconomics.group_inflation.weights_used`](#traceconomicsgroup_inflationweights_used)

## `traceconomics.group_inflation`

[src/traceconomics/group_inflation/__init__.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/__init__.py)

Inflation by household group, built from the store and the local weights.

## `traceconomics.group_inflation.attribution`

[src/traceconomics/group_inflation/attribution.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/attribution.py)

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

- `at_level(baskets, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/attribution.py#L39)): The same baskets keeping only the codes with `digits` digits (shares and reliability), not rescaled.
- `gap(q1, q5)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/attribution.py#L50)): Q1's annual-average rate minus Q5's, for each year in YEARS both series cover.
- `v5_bruegel(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/attribution.py#L56)): Bruegel's Q1-Q5 gap against ours, one setting at a time: {rung: {year: gap in pp}}.
- `v5_kepe(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/attribution.py#L115)): Our default against KEPE (P20 - R20 gap), one setting at a time.

## `traceconomics.group_inflation.availability`

[src/traceconomics/group_inflation/availability.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py)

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

- class `Summary` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L67)): What the table needs from one series (the series itself isn't kept).
  - `of(s)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L80)): The summary of one series: its setting, periods, surveys and footnotes.
- `footnotes(m)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L97)): The footnotes a series carries: hospital services left out, the lockdown survey, first estimates.
- `build(summaries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L137)): The availability table from every series' summary: periods, options, fixed values, identical pairs, series.
- `identical(summaries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L219)): The pairs of combinations that must agree by construction.
- `write(folder, table)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/availability.py#L240)): Write the table to `availability.json` and its options to `availability.csv` in `folder`; returns both.

## `traceconomics.group_inflation.benchmarks`

[src/traceconomics/group_inflation/benchmarks.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py)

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

- `hbs_structure(archive, wave, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L39)): {quintile: {3-digit code: per mille}} from the archived hbs\_str\_t223.
- `bruegel_published(archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L58)): {"QU1"|"QU5"|"TOTAL"|"HICP": {"YYYY-MM": rate}} from Bruegel's figure 1 data.
- class `V4Result` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L79)): One V4 comparison: months compared, the worst monthly gap, and the annual averages, ours and theirs.
  - `worst_month_gap()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L89)): The largest monthly gap in percentage points; 0 when no month was compared.
  - `worst_annual_gap()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L94)): The largest annual-average gap in percentage points; 0 when no year was complete.
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L99)): True when both the monthly and the annual-average gaps are within their limits.
- `bruegel_rebuild(con, archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L104)): {"QU1"|"QU5": {period: rate}}: Bruegel's method with Bruegel's inputs.
- `v4_bruegel(con, archive, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L135)): Our rebuild of Bruegel's Q1 and Q5 against its published rates, one V4Result per quintile.
- `kepe_published()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L173)): KEPE's 2025 study's published figures, read from the package data file `benchmarks_gr.toml`.
- `kepe_rule(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L184)): KEPE's timing: the same year's survey for 2016-2022, ELSTAT's rule (survey y-2) after.
- `divisions_only(baskets)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L197)): The same baskets cut to the 2-digit divisions (KEPE prices the 12 divisions).
- `v4_kepe(con)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/benchmarks.py#L209)): KEPE's settings, with the two it doesn't state tested both ways.

## `traceconomics.group_inflation.checks`

[src/traceconomics/group_inflation/checks.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py)

Checks of the group-inflation series against the official CPI (V3).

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

- class `V3Row` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L54)): One year of the V3 ladder: the official CPI's annual-average rate and our L1 and L2 rates.
  - `weights_effect()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L63)): L1 minus the official rate: the effect of the weights data, in percentage points.
  - `timing_effect()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L68)): L2 minus L1: the effect of the timing rule, in percentage points.
- `v3(con, archive, spending)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L73)): The V3 ladder, one row for each year after FIRST\_L1 that has the official, L1 and L2 rates.
- class `V6Result` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L101)): The V6 result: contributions compared, how many are equal at two decimals, and the largest gap.
- `v6(con, archive, first_year, last_year)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L109)): Rebuild Eurostat's euro-area division contributions to the annual HICP rate with our `ribe` code.
- `v_prices(con, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L185)): Per year: how far apart the CPI's and the HICP's annual rates are for the same item code.
- `seam(con, archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/checks.py#L233)): {group: (Jan-to-Dec 2010 movement with the original prices, with the re-issued ones)}, in %.

## `traceconomics.group_inflation.combinations`

[src/traceconomics/group_inflation/combinations.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combinations.py)

Every combination of the group-inflation topic's user options, and the table saying which are available when.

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

- `settings()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combinations.py#L42)): All 48 settings, the default first.
- `label(setting)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combinations.py#L50)): The setting's option values joined with "/", in the order of OPTIONS (e.g. "purchases/excluded/cpi/N/priced").
- `iterate(con, archive, *, when, only, groups, blocks, baskets)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combinations.py#L55)): (setting, its series, {price source: blocks}) for every setting in `only`, one at a time.

## `traceconomics.group_inflation.combos_check`

[src/traceconomics/group_inflation/combos_check.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py)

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

- `tutoring_identity(con)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L55)): Whether the two tutoring options give the same rows in every table before 2026, as (passed, message).
- `baseline_identity(con, baseline)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L68)): The default combination against an earlier build of it (which may hold fewer groups).
- `contribution_identity(con)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L88)): Whether each series' division contributions add up to its annual rate, as (passed, message).
- `availability_identity(con, folder)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L104)): Whether the series written and the series in `availability.json` are the same, as (passed, message).
- `identities(folder, baseline)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L131)): Every strict identity on the written files, as (name, passed, message).
- `where(**changes)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L172)): A SQL condition selecting the default combination, with the options in `changes` replaced.
- `source(folder)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L177)): All households and the B gap, annual averages: CPI against HICP prices, same weights.
- `timing(folder, grouping)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L192)): The Q1-Q5 annual-average gap of one grouping under rules N, F and U: {year: {rule: gap}}.
- `rent(folder)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L206)): Per group: the imputed-rent weight (2025, option kept) and the change in annual-average rates.
- `tutoring(folder, period)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/combos_check.py#L234)): Per group (grouping B and all households): the annual rate in the newest month under both options.

## `traceconomics.group_inflation.contributions`

[src/traceconomics/group_inflation/contributions.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/contributions.py)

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

- `division_links(series, blocks, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/contributions.py#L23)): {year: {division: {"w": weight, "links": {period: link to Dec of year-1}}}}.
- `ribe(series, blocks, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/contributions.py#L44)): {period: {division: contribution in percentage points}} for every month with an annual rate.

## `traceconomics.group_inflation.index`

[src/traceconomics/group_inflation/index.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py)

Each group's inflation, from the weights it uses and the CPI's item indices.

For every group: the weights-timing rule picks a survey for each index year; the weights used
are that survey's shares, priced and price-updated (`weights_used`); the engine chains the years
at December, each year with its own block of CPI prices. The index is rebased so that the 2025
average is 100, and published with two decimals; rates are computed from the published index and
shown with one decimal, as Eurostat does (HICP Methodological Manual 2024, section 11.4.6).

Every item must be priced in every month: a group whose coverage falls below 1 fails the run,
rather than quietly rescaling.

- class `Series` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L51)): One group's series under one setting: the weights schedule, the weights used, the chain and the index.
  - `index_unit()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L67)): I25 for 2025 = 100; a series ending before 2025 is on its last complete year.
  - `rates()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L71)): period -&gt; {"annual": ..., "monthly": ...}, from the published index (one decimal shown later).
  - `annual_average_rates()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L79)): {year: rate}: the change in the published index's annual average, where both years are complete.
- `build(con, grouping, group, *, spending, when, blocks, baskets, rule, first_year, options)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L85)): One group's series.
- `price_blocks(con, archive, when)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L146)): The default prices: ELSTAT's re-issued table 07 from 2011, its original tables for 2008-2010.
- `build_all(con, archive, *, spending, groups, when)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/index.py#L156)): The series of every published group (or `groups`) under the default options, for one spending definition.

## `traceconomics.group_inflation.originals`

[src/traceconomics/group_inflation/originals.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/originals.py)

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

- `read(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/originals.py#L43)): Each year's original table 07, parsed from the archive.
- `on_base_2009(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/originals.py#L56)): {year: {old code: {"YYYY-MM": index on 2009 = 100}}}.
- `to_2018(t, levels, previous, year)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/originals.py#L90)): One year's block in COICOP 2018 codes (all levels), and the v1 subclasses that couldn't be priced.
- `blocks(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/originals.py#L139)): ({2008: levels block, 2009: block, 2010: block}, {year: v1 subclasses not priced}).

## `traceconomics.group_inflation.output`

[src/traceconomics/group_inflation/output.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py)

Write the group-inflation results: one folder, rebuildable from the store at any time.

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

- `code_fingerprint()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L77)): The first 16 hex digits of a SHA-256 over the code files in CODE, with line endings normalised.
- `quality(unit, period, price_source)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L99)): The flag for a value, or "" when its period is past the flag's reach.
- `is_default_row(r)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L126)): True for a row of the default combination, the one the CSV files hold.
- `published_weights(u)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L143)): {code: (weight, priced with, cells)}, with small cells merged into one "rest of" row per parent.
- `series_rows(s, contrib)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L157)): (table, row) for one series.
- `gap_rows(lo, hi, clo, chi)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L192)): (table, row) for the Q1-Q5 gap of one grouping and setting.
- `setting_of(s)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L225)): A series' setting as a hashable key: its spending, then its options sorted by name.
- `iter_rows(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L230)): (table, row) for a list of series, then the Q1-Q5 gap of every quintile grouping and setting.
- `rows(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L251)): Every row of a list of series and of their Q1-Q5 gaps, by table name.
- class `Writer` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L259)): Streams rows to disk a batch of series at a time.
  - `add(series, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L277)): Write the rows of a batch of series and widen the first and last period seen.
  - `close()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L290)): Close the CSV files and turn each table's full CSV into Parquet, deleting the CSV.
- `parquet_connection()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L311)): A DuckDB connection for writing Parquet files.
- `write_validation(folder, validation, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L337)): Write the validation series' tables under `validation/` in `folder`; empty tables are skipped.
- `write_metadata(folder, *, first_period, last_period, manifest, notes)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L372)): Write `metadata.json`: dimensions, units, quality flags, sources, notes, attribution, manifest.
- `write(out_dir, series, validation, manifest, blocks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L418)): Write a list of series in one go (a few series, or tests).
- `manifest(con)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/output.py#L428)): Which archived files the inputs came from, and how fresh they were.

## `traceconomics.group_inflation.prices`

[src/traceconomics/group_inflation/prices.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/prices.py)

CPI prices from the store, one block per year, and the price ratios built from them.

ELSTAT publishes the CPI's item indices in one file a year (table 07). The file for year y holds
the twelve months of y and, from 2014, December of y-1, the month each year is linked to. The
same December can therefore appear twice (in its own year's file and as the next year's link
month), and the two copies needn't agree to the last digit. So each year keeps its own block:
the months of y from the file for y, and its December y-1 from the same file, or, for files
without that column (2010-2013), from the previous year's file.

Ratios over several years (price-updating an older survey) are chained through each year's own
block, never taken between two blocks' levels.

- `cpi_blocks(con, when)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/prices.py#L25)): {year: {code: {"YYYY-MM": index}}}: each year's months plus its link month, as known at `when`.
- `year_ratio(blocks, code, year)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/prices.py#L74)): December of `year` over December of year-1, within year's block.
- `update_factor(blocks, code, survey, year)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/prices.py#L82)): P(December of year-1) / P(average of the survey year), chained through each year's block.
- `hicp_blocks(con, when, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/prices.py#L109)): {year: {code: {"YYYY-MM": index}}} from Eurostat's HICP item indices (2025=100), as known at `when`.

## `traceconomics.group_inflation.schedule`

[src/traceconomics/group_inflation/schedule.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py)

Which survey's spending pattern each index year uses: the weights-timing rule.

Rule N (the default): the weights for year y are, finally, those of survey y-1, the pattern the
law asks weights to represent (Reg. 2020/1148, Art. 3(1)(b): "representative of year t-1").
That survey's microdata come out about 16 months into year y, so until then year y uses a
first estimate: the newest survey whose microdata were available when the year began. When
survey y-1 arrives, year y is revised once, to the final weights.

For years computed after the fact, the final weights apply directly whenever survey y-1 exists.

- class `Entry` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L23)): Which survey one index year's weights come from, from which month, and whether they are final.
  - `price_update_from()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L33)): Shares are moved from the survey year's average prices to December of y-1.
- `releases()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L38)): {survey year: {"available": date, "basis": ..., "note": ...}} from the package data file.
- `rule_n(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L46)): The weights schedule for `years`, given the surveys we hold.
- `elstat_rule(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L74)): ELSTAT's own rule for the CPI, for comparison only: survey y-2, price-updated to December y-1.
- `rule_f(years, surveys, release_dates, lag)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L86)): Rule F: weights fixed when the year begins and never revised.
- `rule_u(years, surveys, release_dates)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L107)): Rule U: the same year's survey, as in studies made after the fact (KEPE).
- `unusable(grouping, survey)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L135)): Whether the survey's groups for this grouping are left out (see UNUSABLE\_INCOMES).
- `held_for_rule(grouping, surveys)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L140)): The surveys a rule may pick for the grouping: those held, plus unusable ones with a held stand-in.
- `with_stand_ins(grouping, entries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/schedule.py#L150)): The schedule with every unusable survey replaced by its stand-in.

## `traceconomics.group_inflation.weights_check`

[src/traceconomics/group_inflation/weights_check.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_check.py)

The newest year's weights follow rule N: checked in every release build, from the outputs.

The default timing rule (rule N, `schedule.py`) decides which survey's spending pattern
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

- `expected(year, held, releases)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_check.py#L30)): (survey, status) rule N gives the index year `year`; None if no survey can be used.
- `held_surveys(con)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_check.py#L38)): The survey years whose weights the store holds.
- `check(folder, held, releases)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_check.py#L46)): Problems with the newest year's weights in the group-inflation outputs `folder` (gr/m1); none: ok.

## `traceconomics.group_inflation.weights_used`

[src/traceconomics/group_inflation/weights_used.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py)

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

- class `Basket` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L54)): One group's survey basket: code -&gt; share (every level) and code -&gt; reliability tier.
  - `leaves()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L60)): The codes with a positive share and no positive-share code below them, in basket order.
- `has_index(block, code)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L71)): Whether the block holds an index for the code or anything below it.
- `pricing_map(basket, block)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L76)): leaf -&gt; the code whose index prices it, or DROP (see the module docstring).
- class `Used` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L94)): The weights one index year uses: price-updated leaf weights, what prices each leaf, and what was dropped.
- `tutoring_fraction(basket)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L107)): 10.5's share of 10.1 + 10.2 + 10.5 in a survey coded in COICOP 2018.
- `exclude_tutoring(leaves, fraction)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L116)): (leaves without tutoring, {leaf: share removed}); see the module docstring.
- `weights_used(basket, entry, blocks, *, tutoring, tutoring_split)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L138)): The weights one index year uses, from a basket's shares, price-updated to December of the year before.
- `load_baskets(con, *, spending, imputed_rent, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/group_inflation/weights_used.py#L188)): {(survey year, grouping, group): Basket} from the store's weights tables.
