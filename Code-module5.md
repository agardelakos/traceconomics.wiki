# `traceconomics.module5`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`4843130`](https://github.com/agardelakos/traceconomics/commit/48431306beafccc1ef4e5fda74bad985b3eade54).

What the tests run comes from the coverage of commit [`4843130`](https://github.com/agardelakos/traceconomics/commit/48431306beafccc1ef4e5fda74bad985b3eade54). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.module5`](#traceconomicsmodule5) · [`traceconomics.module5.cpi`](#traceconomicsmodule5cpi) · [`traceconomics.module5.hbs`](#traceconomicsmodule5hbs) · [`traceconomics.module5.questions`](#traceconomicsmodule5questions) · [`traceconomics.module5.rebuilds`](#traceconomicsmodule5rebuilds) · [`traceconomics.module5.record`](#traceconomicsmodule5record) · [`traceconomics.module5.run`](#traceconomicsmodule5run)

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

[src/traceconomics/module5/__init__.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/__init__.py)

Consistency of official figures: checks whether the official figures add up.

Each check takes two published sides of one figure (a rate and the index it comes from, a
rebuilt index and the published one, two surveys answering one question), compares them
period by period and keeps every comparison, not just a pass or fail. A difference is never
called an error: the code finds where the two sides differ and labels the differences it can
explain by itself (rounding); every other explanation is written by hand, with its evidence,
in `data/m5_explanations.toml`. Until one is written a difference reads "not known yet".

Nothing here fails a build because figures differ: showing the differences is the point.
Only a broken or unexpected input stops a run, through `checks.FormatError`.

_No lines with code._

## `traceconomics.module5.cpi`

[src/traceconomics/module5/cpi.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/cpi.py)

The Greek CPI's rates: checked against their own index, and against our rebuild.

Two checks, both monthly, both at full precision:

- `own_index`: ELSTAT's table 05 holds the overall index and its twelve-month rate. The rate
  should be the index over the index a year earlier, minus one. Some months are published
  rounded to one decimal (a dull explanation the code recognises); any other gap is a finding.
- `rebuilt`: the twelve-month rate we compute from table 07's overall index (each year's
  levels from its own file, as the site does), against table 05's published rate.

Two rates "agree" when they differ by at most 1e-9 percentage points: both come from the same
published levels, so anything larger means one side changed.

- `table05(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/cpi.py#L29)): Table 05 as the store holds it now: ({"YYYY-MM": index}, {"YYYY-MM": rate in percent}). · tests: unit 1
- `own_index(index, rate, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/cpi.py#L58)): Table 05's twelve-month rates against the rates its own index gives, month by month. · tests: unit 1
- `rebuilt(blocks, rate, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/cpi.py#L75)): Table 05's twelve-month rates against ours, computed from table 07's overall index. · tests: unit 1
- `checks(store_con, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/cpi.py#L99)): The two CPI rate checks, from tables 05 and 07 as the store holds them now. · tests: unit 1

**Tests:** 42 lines with code: run by unit tests 28, by integration tests only 0, imported only 14, no test 0.

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-002](Tests-pytest#py-m5-002) our rate from table 07 uses each year's own file, with the year before's for the year-ago month
- [PY-M5-017](Tests-pytest#py-m5-017) table 05 is read from the store: the newest version of each month, rates in percent, withdrawn rows left out
- [PY-M5-019](Tests-pytest#py-m5-019) the CPI checks compare table 05's rates with its own index, then with ours from table 07

</details>

## `traceconomics.module5.hbs`

[src/traceconomics/module5/hbs.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py)

The household budget survey (HBS) against the office's own variables and against other surveys.

- `household_types` (a check): our six household types, built from each person's relationship
  and activity by Eurostat's written rule, against ELSTAT's own type in the same public file
  (`HB074`), year by year: each type's weighted share by both, and the share of households the
  two place alike. Two shares "agree" within `TYPE_SHARE_GAP`. A year whose ELSTAT variable
  can't be compared (`elstat_status` "unusable: …", decided when the weights run) is kept with
  its reason, never dropped.
- `spending` (a check): ELSTAT's published spending table (table 1.03, average monthly purchases
  by item) against our reading of the same survey's public use file, year by year, for all
  households and for each band where the year's bands can be rebuilt (2010-2013). Matching "to
  the cent" means within `SPENDING_TOLERANCE` (the table is rounded to the cent). Items the public
  file lacks or cuts aren't compared; they're counted apart, by year. A year whose household
  totals differ (the file's weights add up to another number of households than the table's) has
  every difference linked to the finding `SPENDING_WEIGHTS_FINDING`: the weights differ, and
  ELSTAT hasn't said why, so the cause stays "not known".
- `income_limits` (a question, "Same question, different sources"): where each income fifth
  ends, by our HBS limits and by Eurostat's EU-SILC limits for the same year's incomes. The two
  surveys measure different incomes (the HBS before some taxes and contributions SILC takes
  off), so a gap is expected and explained, not counted as disagreement.

- class `Question` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L48)): One question answered by several sources, each with its own definition: no agreement count. · tests: unit 6, integration 2
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L57)): The question as `checks.json` holds it: sources, first and last period, values by source. · tests: unit 6, integration 2
- `household_types(years, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L74)): `years`: year -&gt; type -&gt; measure -&gt; (text, number), as the store holds the archived tables. · tests: unit 1, integration 1
- `spending(years)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L110)): `years`: year -&gt; column (table 1.03's name) -&gt; code -&gt; measure -&gt; (text, number). · tests: unit 1, integration 1
- `load_spending(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L161)): The spending-table rows from the store: year -&gt; column -&gt; code -&gt; measure -&gt; (text, number). · tests: unit 1
- `income_limits(ours, silc)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L171)): `ours`: HBS survey year -&gt; fifth -&gt; limit; `silc`: SILC survey year -&gt; fifth -&gt; limit (EUR). · tests: unit 1, integration 2
- `load_types(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L218)): The household-type rows from the store: year -&gt; type -&gt; measure -&gt; (text, number). · tests: unit 1
- `load_limits(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/hbs.py#L228)): Each survey year's income limits by fifth (Q1-Q4): ours from the HBS run, and EU-SILC's. · tests: integration 1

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

[src/traceconomics/module5/questions.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py)

"Same question, different sources": renters, rent paid, household income, unemployment.

Each question lines up every official source that answers it, each with what it counts. A
source's line is left out when its data aren't in the store yet; a question with fewer than two
lines is left out, since one source alone is not a comparison. Values are kept as the sources
give them except for the unit (millions or thousands made into units) and, for the shares, the
division that makes a share; AADE's figures are never changed (its terms forbid it), only read.

- `gr-renters`, percent: the census (households), EU-SILC (households, from the public use file;
  persons at market rent, Eurostat's table), the household budget survey (households, persons).
- `gr-rent-paid`, euros a year: the national accounts (actual rentals, CP041), EU-SILC, the
  household budget survey, and AADE's declared income from property (broader: all property).
- `gr-household-income`, euros a year: the national accounts' gross disposable income of
  households and their non-profits (B6G), and AADE's declared income on personal tax returns.
- `gr-unemployment`, persons: the labour force survey (ILO definition, ages 15-74) and the
  employment service's register (registered unemployed, annual average, DG EMPL's LMP database).
- `gr-rent-weight`, percent of spending: the CPI's and the HICP's weight for actual rent, the
  national accounts' share (CP041 over all household consumption), and the household budget
  survey's share (rent in purchases, imputed rent left out, as the CPI does).
- `gr-rent-change`, an index with 2015 = 100: the CPI's rent index (yearly average of its months,
  each year from its own table 07 file) against the average rent renting households report
  paying, in the household budget survey and in EU-SILC, each divided by its own 2015 value.
  Indices rather than yearly changes: year by year the gaps are small, while what readers ask is
  how far rents have moved over the years, and that shows only in the cumulative path. An average
  of what renters pay is not a price index (it moves with who rents what as well as with rents),
  and the page says so. No other rent series is independent of the CPI: the rent figures the
  Bank of Greece and the OECD publish are the CPI's own rent index.

- `renters(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L184)): The share of households (and persons) renting, in percent, by source; None with fewer than two. · tests: unit 1, integration 1
- `rent_paid(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L221)): Rent paid in a year, in euros, by source; None with fewer than two sources. · tests: integration 1
- `household_income(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L245)): Households' income in a year, in euros: national accounts and tax returns; None without both. · tests: unit 1, integration 1
- `unemployment(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L268)): Unemployed persons: the labour force survey and the register; None without both. · tests: unit 1, integration 1
- `rent_weight(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L295)): Actual rent's share of spending, in percent, by source; None with fewer than two sources. · tests: unit 1, integration 1
- `rent_change(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L349)): Rent as an index, 2015 = 100: the CPI's rent index and the surveys' mean rent paid by renters. · tests: unit 1, integration 1
- `all_questions(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/questions.py#L374)): Every question with at least two sources in the store now. · tests: integration 1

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

[src/traceconomics/module5/rebuilds.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/rebuilds.py)

Official price indices rebuilt from their own parts: the CPI from table 07, the HICP from Eurostat.

The engine's validation (`validate/`) rebuilds each all-items index from the item indices and
weights the publisher releases and compares the annual rates. Here every month of that
comparison is kept and labelled:

- the two rates agree when they are equal once rounded to one decimal, as published;
- a gap of 0.1 points is "rounding": the item indices and weights are themselves published
  rounded, so a rebuilt rate can land on the other side of a rounding boundary (see
  `validate/compare.py` for why no closer rule can be met);
- anything larger is a finding, explained only by hand (`data/m5_explanations.toml`).

The CPI is checked from 2014, when ELSTAT links its index at December as the engine does (the
years before used a fixed basket, a different method); the HICP at its finest detail from
2015, the level Eurostat publishes weights for.

- `from_validation(check_id, validation, published, rebuilt, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/rebuilds.py#L29)): A check from a validation's monthly rates: equal at one decimal agrees, 0.1 apart is rounding. · tests: unit 3, integration 1
- `cpi(archive, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/rebuilds.py#L51)): The CPI rebuilt from the archived table 07 files, as a check (the strictly checked years only). · tests: unit 1
- `hicp(archive, archive_dir, duck, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/rebuilds.py#L65)): The Greek HICP rebuilt at its finest detail from Eurostat's archived files, as a check. · tests: unit 1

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

[src/traceconomics/module5/record.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py)

One check's result: every period compared, how often the two sides agree, and why they differ.

- class `Explanation` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L17)): A hand-written reason why one check differs in the given periods, with its evidence.
- class `Comparison` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L28)): One period compared: the published and rebuilt values, whether they agree, and why not. · tests: unit 5, integration 4
  - `difference()` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L39)): Rebuilt minus published, in the check's unit. · tests: unit 5, integration 4
- class `Check` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L45)): One check: every period compared, with the unit, the tolerance and what each side is. · tests: unit 6, integration 4
  - `agree()` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L58)): The number of periods where the two sides agree. · tests: unit 6, integration 4
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L62)): The check as `checks.json` holds it: counts overall, by year and by reason, and every difference. · tests: unit 6, integration 4
- `load_explanations(text)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L105)): The hand-written explanations; refused if one names an unknown category or has no evidence. · tests: unit 3
- `explain(check, period, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/record.py#L121)): The explanation written for this check and period, or None. · tests: unit 4, integration 1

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

[src/traceconomics/module5/run.py](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/run.py)

Run every check and write the results: `<out>/<country>/m5/`.

```text
checks.json        every check's summary: what was compared, how often the sides agree,
                   and each difference with its explanation
<check id>.csv     every period compared, agreeing or not (the download)
<question id>.csv  "Same question, different sources": every source's value by period
```

A check or question whose inputs aren't in the store yet (e.g. the survey tables before the
first `weights run`) is left out, and the run says so.

Both are rebuilt from the store on every run, byte-identical wherever they are built: rows in
period order, floats written as Python writes them, text files with "
".

- `all_checks(store_con, archive, archive_dir, duck)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/run.py#L45)): Every check. `duck`: a spare DuckDB connection the HICP rebuild parses Eurostat's files into. · tests: unit 1
- `all_questions(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/run.py#L66)): Every question with data in the store: the income limits, then the other questions. · tests: integration 1
- `write(checks, out, questions)` ([source](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/run.py#L73)): Write each country's `m5/` folder: a CSV per check and per question, and `checks.json`. · tests: unit 3, integration 3

**Tests:** 60 lines with code: run by unit tests 42, by integration tests only 3, imported only 14, no test 1 (lines [52](https://github.com/agardelakos/traceconomics/blob/48431306beafccc1ef4e5fda74bad985b3eade54/src/traceconomics/module5/run.py#L52)).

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
