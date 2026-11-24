# `traceconomics.validate`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0).

What the tests run comes from the coverage of commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.validate`](#traceconomicsvalidate) · [`traceconomics.validate.compare`](#traceconomicsvalidatecompare) · [`traceconomics.validate.v1`](#traceconomicsvalidatev1) · [`traceconomics.validate.v1_cpi`](#traceconomicsvalidatev1_cpi)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-validate-dark.svg"><img src="code-map-validate-light.svg" alt="Stacked bars: the lines of each module of validate, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| compare.py | 73 | 15% | 38% | 40% | 7% |
| v1.py | 34 |  | 65% | 35% |  |
| v1\_cpi.py | 52 |  | 71% | 27% | 2% |

## `traceconomics.validate`

[src/traceconomics/validate/__init__.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/__init__.py)

Checks of our arithmetic against official figures.

These run on official data only, before any method choice of ours is
involved: if they fail, the bug is in the engine, not in the economics.

_No lines with code._

## `traceconomics.validate.compare`

[src/traceconomics/validate/compare.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py)

Compare a rebuilt index with the official one.

The pass rule is the strictest one that rebuilding can meet. Official
annual rates are computed from the published all-items index, which is
rounded to two decimals. A rebuilt index comes from sub-indices and weights
that are themselves rounded, so it can land on the other side of a rounding
boundary: on Greek HICP data about one month in twenty is 0.1 percentage
points off, and none further. So a month passes when the rounded rates
differ by at most 0.1, and the link to December (the part the engine
computes) is within 0.001 of the official link.

- class `Comparison` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L27)): A rebuilt index against the official one: rate and link gaps, coverage, fallbacks and failures. · tests: unit 1, integration 10
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L47)): True when there were months to compare and nothing failed. · tests: unit 1, integration 10
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L51)): The comparison as a few lines of text for a report. · tests: unit 1, integration 3
- `compare(name, result, official, official_rates)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L81)): A rebuilt index's links and annual rates against the official ones, month by month. · tests: integration 15
- `repeated_baskets(weights, first, last)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L120)): A failure for each year from `first` to `last` whose weights equal the year before's. · tests: unit 1, integration 14
- `behind(last_checked, newest)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L137)): A failure if the check stopped before the newest month the store holds; None otherwise. · tests: unit 2, integration 3

**Tests:** 73 lines with code: run by unit tests 11, by integration tests only 28, imported only 29, no test 5 (lines [54](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L54), [69–70](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L69-L70), [77](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L77), [95](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/compare.py#L95)).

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

[src/traceconomics/validate/v1.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1.py)

V1: rebuild a country's official all-items HICP from Eurostat's own sub-indices and item weights.

Eurostat publishes, per country, the index of every spending category
(`prc_hicp_minr`) and each category's weight in the basket (`prc_hicp_iw`,
per mille, already price-updated to December of the previous year). Linking
each year at December and chaining must give back the official all-items
index. The check runs at several depths: divisions, groups and classes from
1997, and the finest published detail (subclasses) from 2015, when their
weights start.

- `load(con, minr, iw, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1.py#L28)): (weights by year, item indices, official index, official annual rates) for one country. · tests: integration 8
- `run(weights, prices, official, rates, last_year)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1.py#L53)): Rebuild the index at each depth in LEVELS and compare it with the official one: one Comparison each. · tests: integration 7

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

[src/traceconomics/validate/v1_cpi.py](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py)

V1-CPI: rebuild the official Greek CPI from ELSTAT's table 07.

Each year's table 07 gives every item's monthly index and that year's
weights, plus the overall index. Linking each year at December with those
weights and chaining must give back the overall index.

That holds from 2014, the period checked strictly. Before that, the CPI was
not re-linked every December: the weights in the 2011, 2012 and 2013 tables
are identical, i.e. a fixed basket. Those years, in their re-issued form
(COICOP 2018, 2020=100), don't break down exactly into item indices times
weights by any linking rule we tried (errors up to about 1%), so they are
reported, not checked.

- `archived_files(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py#L28)): The newest archived English table 07 per year. · tests: integration 1
- `assemble(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py#L48)): (weights by year, item indices, official overall index, link-month disagreements). · tests: integration 7
- `run(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py#L79)): (the strict check from 2014, a report on earlier years if present, link-month disagreements). · tests: integration 7
- `run_archive(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py#L99)): `run` on the newest archived English table 07 of each year; also returns those files by year. · tests: integration 1

**Tests:** 52 lines with code: run by unit tests 0, by integration tests only 37, imported only 14, no test 1 (lines [32](https://github.com/agardelakos/traceconomics/blob/47261f9c635cdd71ff7a6081179ac4013ff39db0/src/traceconomics/validate/v1_cpi.py#L32)).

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
