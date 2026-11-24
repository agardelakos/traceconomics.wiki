# `traceconomics.engine`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0).

What the tests run comes from the coverage of commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.engine`](#traceconomicsengine) · [`traceconomics.engine.chain`](#traceconomicsenginechain) · [`traceconomics.engine.rates`](#traceconomicsenginerates) · [`traceconomics.engine.tree`](#traceconomicsenginetree)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-engine-dark.svg"><img src="code-map-engine-light.svg" alt="Stacked bars: the lines of each module of engine, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 3 |  |  | 100% |  |
| chain.py | 79 | 70% |  | 30% |  |
| rates.py | 25 | 68% |  | 32% |  |
| tree.py | 16 | 62% |  | 38% |  |

## `traceconomics.engine`

[src/traceconomics/engine/__init__.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/__init__.py)

The aggregation engine: weights and item price indices in, an aggregate index out.

It knows nothing about sources, groups of households or method options. It
takes one set of weights per year and price indices per item, and builds an
annually chain-linked index the way the HICP and the Greek CPI are built:
each year is linked at December of the previous year.

**Tests:** 3 lines with code: run by unit tests 0, by integration tests only 0, imported only 3, no test 0.

## `traceconomics.engine.chain`

[src/traceconomics/engine/chain.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py)

Annual chain-linking at December.

For each year y, with weights w\_i fixed for the whole year and the price
index P\_i of each item:

```text
link(y, m)  = sum_i w_i * P_i(y, m) / P_i(Dec y-1)  /  sum_i w_i
I(y, m)     = I(Dec y-1) * link(y, m)
```

so December of the previous year is the link month: each year is computed
relative to it, and the years are multiplied together. This is how the HICP
(HICP Methodological Manual 2024, section 2.4) and the Greek CPI are built.

Prices can be on any base (2015=100, 2020=100, ...): only ratios within an
item's own series are used.

Two options keep the method out of the engine but let it say what to do:
- `prices` may be given per year, so each year is linked with its own copy of
  the previous December (a source that publishes one file a year can print the
  same December twice, with different digits);
- `price_with` maps, per year, a weighted item to the code whose index prices
  it (the search for an index then starts there and climbs its ancestors), or
  to DROP, which takes the item out of that year's basket and rescales the rest.

- class `Fallback` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L38)): One month in which a weighted item was priced with an ancestor's index, or could not be priced.
- class `ChainResult` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L47)): The chained index, each month's link and priced share, and every fallback the chain used. · tests: unit 3, integration 15
  - `fallback_summary()` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L55)): (code, ancestor used) -&gt; number of months, for reports. · tests: unit 3, integration 15
- `link_month(year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L63)): The link month for `year`: December of the year before, as "YYYY-12". · tests: unit 40, integration 26
- `months(year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L68)): The twelve months of `year`, as "YYYY-MM". · tests: unit 42, integration 26
- `link(weights, prices, period, base, result, price_with)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L85)): One month's link to the base month, or None if no item could be priced. · tests: unit 36, integration 26
- `chain(weights, prices, *, first_year, last_year, base_value, periods, by_year, price_with)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/chain.py#L119)): Chain-link years first\_year..last\_year, starting from base\_value in December first\_year-1. · tests: unit 32, integration 26

**Tests:** 79 lines with code: run by unit tests 55, by integration tests only 0, imported only 24, no test 0.

<details><summary>Test cases that run it: unit 48, integration 26</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-005](Tests-pytest#py-eng-005) one link of a two-item basket
- [PY-ENG-006](Tests-pytest#py-eng-006) weights in any unit give the same link
- [PY-ENG-007](Tests-pytest#py-eng-007) price indices on different bases give the same link
- [PY-ENG-008](Tests-pytest#py-eng-008) an item without an index is priced with its parent
- [PY-ENG-009](Tests-pytest#py-eng-009) an item with no index anywhere is left out and reported
- [PY-ENG-010](Tests-pytest#py-eng-010) the all-items index is never a fallback
- [PY-ENG-011](Tests-pytest#py-eng-011) chain-linking at December across a weight change
- [PY-ENG-012](Tests-pytest#py-eng-012) the chain stops where a December or a year's weights are missing
- [PY-ENG-013](Tests-pytest#py-eng-013) periods limit what is computed
- [PY-ENG-017](Tests-pytest#py-eng-017) each year links to its own file's December
- [PY-ENG-018](Tests-pytest#py-eng-018) the pricing map prices an item with another code
- [PY-ENG-019](Tests-pytest#py-eng-019) the pricing map's drop takes an item out and rescales
- [PY-ENG-020](Tests-pytest#py-eng-020) the chain stops at the last year asked for, even with weights and prices after it
- [PY-ENG-021](Tests-pytest#py-eng-021) a year whose link month wasn't computed ends the chain, with no error
- [PY-ENG-022](Tests-pytest#py-eng-022) a year missing from the prices by year ends the chain, with no error
- [PY-ENG-023](Tests-pytest#py-eng-023) the months after one that periods leave out are still computed
- [PY-ENG-024](Tests-pytest#py-eng-024) items after a dropped or unpriced one still count, and each fallback names its month
- [PY-ENG-025](Tests-pytest#py-eng-025) the fallback summary counts the months each fallback was used
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices
- [PY-ORIG-001](Tests-pytest#py-orig-001) the 2005-based file is put on the 2009 base
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-PRICES-001](Tests-pytest#py-prices-001) each year keeps its own December and borrows one only when missing
- [PY-PRICES-003](Tests-pytest#py-prices-003) the price update is chained through each December
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-012](Tests-pytest#py-prices-012) HICP blocks keep an item only for years it fully prices
- [PY-PRICES-013](Tests-pytest#py-prices-013) a year's ratio is its December-to-December rise
- [PY-PRICES-014](Tests-pytest#py-prices-014) final weights are updated over one year only

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.engine.rates`

[src/traceconomics/engine/rates.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py)

Rates of change from a monthly index, as statistics offices publish them.

All rates are returned as percentages and unrounded. Official practice
(HICP Methodological Manual 2024, section 11.4.6) is to compute rates from
the published, rounded indices and to round rates to one decimal; callers
that need to reproduce a published figure round the index first.

- `annual_rate(index, period)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py#L20)): Change on the same month a year earlier (the headline inflation rate). · tests: unit 17, integration 27
- `monthly_rate(index, period)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py#L27)): Change on the previous month. · tests: unit 7, integration 7
- `annual_average(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py#L36)): The mean of the year's twelve monthly values, or None if any month is missing. · tests: unit 19, integration 10
- `annual_average_rate(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py#L42)): Change in the annual average index: Eurostat's annual inflation figure. · tests: unit 9, integration 7
- `rebase(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/rates.py#L49)): The same index with the average of `year` set to 100. · tests: unit 15, integration 10

**Tests:** 25 lines with code: run by unit tests 17, by integration tests only 0, imported only 8, no test 0.

<details><summary>Test cases that run it: unit 25, integration 30</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-014](Tests-pytest#py-eng-014) annual and monthly rates
- [PY-ENG-015](Tests-pytest#py-eng-015) the annual average rate compares yearly averages
- [PY-ENG-016](Tests-pytest#py-eng-016) rebasing keeps every rate
- [PY-ENG-026](Tests-pytest#py-eng-026) rebasing on a year without all twelve months is refused, naming the year
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-002](Tests-pytest#py-m5-002) our rate from table 07 uses each year's own file, with the year before's for the year-ago month
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-004](Tests-pytest#py-mchk-004) V3 compares the official CPI with our two rungs year by year

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-006](Tests-pytest#py-siteexp-006) the official annual rate is computed from the levels in two years' files
- [PY-SITEEXP-007](Tests-pytest#py-siteexp-007) a disagreement with the official rate is reported, not hidden
- [PY-SITEEXP-008](Tests-pytest#py-siteexp-008) our rate and the published one keep their own months
- [PY-SITEEXP-009](Tests-pytest#py-siteexp-009) the official rate refuses a year without the one before
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.engine.tree`

[src/traceconomics/engine/tree.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/tree.py)

The COICOP tree, read from the codes themselves.

Codes are plain digits: a division has 2 (`01` food), a group 3 (`011`), a
class 4 (`0111`), a subclass 5 (`01111`), and some countries go one level
further (6). A code's parent is the code with its last digit removed; the
parent of a division is all items, `TOTAL`. Codes that aren't digits (special
aggregates such as energy) are not part of the tree.

- `is_item(code)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/tree.py#L15)): True for a code in the COICOP tree: digits only, a division (two digits) or finer. · tests: unit 40, integration 26
- `ancestors(code)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/tree.py#L20)): Parents up to the division, nearest first. · tests: unit 46, integration 26
- `leaves(weights)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/tree.py#L28)): The items an aggregate is built from: weighted codes with no weighted code below them. · tests: unit 39, integration 26
- `at_level(weights, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/engine/tree.py#L48)): Only the codes with exactly this many digits, e.g. 2 for divisions. · tests: unit 1, integration 7

**Tests:** 16 lines with code: run by unit tests 10, by integration tests only 0, imported only 6, no test 0.

<details><summary>Test cases that run it: unit 48, integration 26</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-001](Tests-pytest#py-eng-001) a code's ancestors stop at the division
- [PY-ENG-002](Tests-pytest#py-eng-002) the leaves are the finest codes with a weight
- [PY-ENG-003](Tests-pytest#py-eng-003) a negative weight is refused
- [PY-ENG-004](Tests-pytest#py-eng-004) weights at one level of the tree
- [PY-ENG-005](Tests-pytest#py-eng-005) one link of a two-item basket
- [PY-ENG-006](Tests-pytest#py-eng-006) weights in any unit give the same link
- [PY-ENG-007](Tests-pytest#py-eng-007) price indices on different bases give the same link
- [PY-ENG-008](Tests-pytest#py-eng-008) an item without an index is priced with its parent
- [PY-ENG-009](Tests-pytest#py-eng-009) an item with no index anywhere is left out and reported
- [PY-ENG-010](Tests-pytest#py-eng-010) the all-items index is never a fallback
- [PY-ENG-011](Tests-pytest#py-eng-011) chain-linking at December across a weight change
- [PY-ENG-012](Tests-pytest#py-eng-012) the chain stops where a December or a year's weights are missing
- [PY-ENG-013](Tests-pytest#py-eng-013) periods limit what is computed
- [PY-ENG-017](Tests-pytest#py-eng-017) each year links to its own file's December
- [PY-ENG-018](Tests-pytest#py-eng-018) the pricing map prices an item with another code
- [PY-ENG-019](Tests-pytest#py-eng-019) the pricing map's drop takes an item out and rescales
- [PY-ENG-020](Tests-pytest#py-eng-020) the chain stops at the last year asked for, even with weights and prices after it
- [PY-ENG-021](Tests-pytest#py-eng-021) a year whose link month wasn't computed ends the chain, with no error
- [PY-ENG-022](Tests-pytest#py-eng-022) a year missing from the prices by year ends the chain, with no error
- [PY-ENG-023](Tests-pytest#py-eng-023) the months after one that periods leave out are still computed
- [PY-ENG-024](Tests-pytest#py-eng-024) items after a dropped or unpriced one still count, and each fallback names its month
- [PY-ENG-025](Tests-pytest#py-eng-025) the fallback summary counts the months each fallback was used
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices
- [PY-PRICES-003](Tests-pytest#py-prices-003) the price update is chained through each December
- [PY-PRICES-004](Tests-pytest#py-prices-004) which index prices each leaf
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-010](Tests-pytest#py-prices-010) a tutoring split of 1 leaves zero, not negative, weights
- [PY-PRICES-013](Tests-pytest#py-prices-013) a year's ratio is its December-to-December rise
- [PY-PRICES-014](Tests-pytest#py-prices-014) final weights are updated over one year only

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## Mutation testing

Coverage says which lines a test runs; mutation testing says whether the tests would notice those lines going wrong. [mutmut](https://github.com/boxed/mutmut) changed the engine's code in 269 small ways, one at a time (a `<` for a `<=`, a `break` for a `continue`), and ran the tests that run the engine on each. A change some test notices is *killed*; one no test notices *survived*: either the tests miss something, or the change behaves the same as the code.

**Score: 100.0%** (killed or timed out, of the changes tested), from commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0). Results: killed 269.

No survivors: the tests noticed every change.
