# `traceconomics.consistency`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`c7b9899`](https://github.com/agardelakos/traceconomics/commit/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8).

What the tests run, module by module: [Code map: `traceconomics.consistency`](Code-map-consistency).

[Code reference](Code) · [`traceconomics.consistency`](#traceconomicsconsistency) · [`traceconomics.consistency.cpi`](#traceconomicsconsistencycpi) · [`traceconomics.consistency.hbs`](#traceconomicsconsistencyhbs) · [`traceconomics.consistency.questions`](#traceconomicsconsistencyquestions) · [`traceconomics.consistency.rebuilds`](#traceconomicsconsistencyrebuilds) · [`traceconomics.consistency.record`](#traceconomicsconsistencyrecord) · [`traceconomics.consistency.run`](#traceconomicsconsistencyrun)

## `traceconomics.consistency`

[src/traceconomics/consistency/__init__.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/__init__.py)

Consistency of official figures: checks whether the official figures add up.

Each check takes two published sides of one figure (a rate and the index it comes from, a
rebuilt index and the published one, two surveys answering one question), compares them
period by period and keeps every comparison, not just a pass or fail. A difference is never
called an error: the code finds where the two sides differ and labels the differences it can
explain by itself (rounding); every other explanation is written by hand, with its evidence,
in `data/m5_explanations.toml`. Until one is written a difference reads "not known yet".

Nothing here fails a build because figures differ: showing the differences is the point.
Only a broken or unexpected input stops a run, through `checks.FormatError`.

## `traceconomics.consistency.cpi`

[src/traceconomics/consistency/cpi.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/cpi.py)

The Greek CPI's rates: checked against their own index, and against our rebuild.

Two checks, both monthly, both at full precision:

- `own_index`: ELSTAT's table 05 holds the overall index and its twelve-month rate. The rate
  should be the index over the index a year earlier, minus one. Some months are published
  rounded to one decimal (a dull explanation the code recognises); any other gap is a finding.
- `rebuilt`: the twelve-month rate we compute from table 07's overall index (each year's
  levels from its own file, as the site does), against table 05's published rate.

Two rates "agree" when they differ by at most 1e-9 percentage points: both come from the same
published levels, so anything larger means one side changed.

- `table05(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/cpi.py#L29)): Table 05 as the store holds it now: ({"YYYY-MM": index}, {"YYYY-MM": rate in percent}).
- `own_index(index, rate, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/cpi.py#L58)): Table 05's twelve-month rates against the rates its own index gives, month by month.
- `rebuilt(blocks, rate, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/cpi.py#L75)): Table 05's twelve-month rates against ours, computed from table 07's overall index.
- `checks(store_con, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/cpi.py#L99)): The two CPI rate checks, from tables 05 and 07 as the store holds them now.

## `traceconomics.consistency.hbs`

[src/traceconomics/consistency/hbs.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py)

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

- class `Question` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L49)): One question answered by several sources, each with its own definition: no agreement count.
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L58)): The question as `checks.json` holds it: sources, first and last period, values by source.
- `household_types(years, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L75)): `years`: year -&gt; type -&gt; measure -&gt; (text, number), as the store holds the archived tables.
- `spending(years)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L113)): `years`: year -&gt; column (table 1.03's name) -&gt; code -&gt; measure -&gt; (text, number).
- `load_spending(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L165)): The spending-table rows from the store: year -&gt; column -&gt; code -&gt; measure -&gt; (text, number).
- `income_limits(ours, silc)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L175)): `ours`: HBS survey year -&gt; fifth -&gt; limit; `silc`: SILC survey year -&gt; fifth -&gt; limit (EUR).
- `load_types(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L222)): The household-type rows from the store: year -&gt; type -&gt; measure -&gt; (text, number).
- `load_limits(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/hbs.py#L232)): Each survey year's income limits by fifth (Q1-Q4): ours from the HBS run, and EU-SILC's.

## `traceconomics.consistency.questions`

[src/traceconomics/consistency/questions.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py)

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

- `renters(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L184)): The share of households (and persons) renting, in percent, by source; None with fewer than two.
- `rent_paid(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L221)): Rent paid in a year, in euros, by source; None with fewer than two sources.
- `household_income(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L245)): Households' income in a year, in euros: national accounts and tax returns; None without both.
- `unemployment(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L268)): Unemployed persons: the labour force survey and the register; None without both.
- `rent_weight(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L295)): Actual rent's share of spending, in percent, by source; None with fewer than two sources.
- `rent_change(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L349)): Rent as an index, 2015 = 100: the CPI's rent index and the surveys' mean rent paid by renters.
- `all_questions(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/questions.py#L374)): Every question with at least two sources in the store now.

## `traceconomics.consistency.rebuilds`

[src/traceconomics/consistency/rebuilds.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/rebuilds.py)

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

- `from_validation(check_id, validation, published, rebuilt, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/rebuilds.py#L29)): A check from a validation's monthly rates: equal at one decimal agrees, 0.1 apart is rounding.
- `cpi(archive, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/rebuilds.py#L51)): The CPI rebuilt from the archived table 07 files, as a check (the strictly checked years only).
- `hicp(archive, archive_dir, duck, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/rebuilds.py#L65)): The Greek HICP rebuilt at its finest detail from Eurostat's archived files, as a check.

## `traceconomics.consistency.record`

[src/traceconomics/consistency/record.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py)

One check's result: every period compared, how often the two sides agree, and why they differ.

- class `Explanation` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L17)): A hand-written reason why one check differs in the given periods, with its evidence.
- class `Comparison` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L28)): One period compared: the published and rebuilt values, whether they agree, and why not.
  - `difference()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L39)): Rebuilt minus published, in the check's unit.
- class `Check` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L45)): One check: every period compared, with the unit, the tolerance and what each side is.
  - `agree()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L58)): The number of periods where the two sides agree.
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L62)): The check as `checks.json` holds it: counts overall, by year and by reason, and every difference.
- `load_explanations(text)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L105)): The hand-written explanations; refused if one names an unknown category or has no evidence.
- `explain(check, period, explanations)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/record.py#L121)): The explanation written for this check and period, or None.

## `traceconomics.consistency.run`

[src/traceconomics/consistency/run.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/run.py)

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

- `all_checks(store_con, archive, archive_dir, duck)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/run.py#L46)): Every check. `duck`: a spare DuckDB connection the HICP rebuild parses Eurostat's files into.
- `all_questions(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/run.py#L67)): Every question with data in the store: the income limits, then the other questions.
- `write(checks, out, questions)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/consistency/run.py#L74)): Write each country's `m5/` folder: a CSV per check and per question, and `checks.json`.
