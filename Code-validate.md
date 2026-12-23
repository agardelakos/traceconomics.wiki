# `traceconomics.validate`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81).

What the tests run, module by module: [Code map: `traceconomics.validate`](Code-map-validate).

[Code reference](Code) · [`traceconomics.validate`](#traceconomicsvalidate) · [`traceconomics.validate.compare`](#traceconomicsvalidatecompare) · [`traceconomics.validate.v1`](#traceconomicsvalidatev1) · [`traceconomics.validate.v1_cpi`](#traceconomicsvalidatev1_cpi)

## `traceconomics.validate`

[src/traceconomics/validate/__init__.py](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/__init__.py)

Checks of our arithmetic against official figures.

These run on official data only, before any method choice of ours is
involved: if they fail, the bug is in the engine, not in the economics.

## `traceconomics.validate.compare`

[src/traceconomics/validate/compare.py](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py)

Compare a rebuilt index with the official one.

The pass rule is the strictest one that rebuilding can meet. Official
annual rates are computed from the published all-items index, which is
rounded to two decimals. A rebuilt index comes from sub-indices and weights
that are themselves rounded, so it can land on the other side of a rounding
boundary: on Greek HICP data about one month in twenty is 0.1 percentage
points off, and none further. So a month passes when the rounded rates
differ by at most 0.1, and the link to December (the part the engine
computes) is within 0.001 of the official link.

- class `Comparison` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L27)): A rebuilt index against the official one: rate and link gaps, coverage, fallbacks and failures.
  - `passed()` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L47)): True when there were months to compare and nothing failed.
  - `summary()` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L51)): The comparison as a few lines of text for a report.
- `compare(name, result, official, official_rates)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L81)): A rebuilt index's links and annual rates against the official ones, month by month.
- `repeated_baskets(weights, first, last)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L120)): A failure for each year from `first` to `last` whose weights equal the year before's.
- `behind(last_checked, newest)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/compare.py#L137)): A failure if the check stopped before the newest month the store holds; None otherwise.

## `traceconomics.validate.v1`

[src/traceconomics/validate/v1.py](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1.py)

V1: rebuild a country's official all-items HICP from Eurostat's own sub-indices and item weights.

Eurostat publishes, per country, the index of every spending category
(`prc_hicp_minr`) and each category's weight in the basket (`prc_hicp_iw`,
per mille, already price-updated to December of the previous year). Linking
each year at December and chaining must give back the official all-items
index. The check runs at several depths: divisions, groups and classes from
1997, and the finest published detail (subclasses) from 2015, when their
weights start.

- `load(con, minr, iw, geo)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1.py#L28)): (weights by year, item indices, official index, official annual rates) for one country.
- `run(weights, prices, official, rates, last_year)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1.py#L52)): Rebuild the index at each depth in LEVELS and compare it with the official one: one Comparison each.

## `traceconomics.validate.v1_cpi`

[src/traceconomics/validate/v1_cpi.py](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1_cpi.py)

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

- `archived_files(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1_cpi.py#L29)): The newest archived English table 07 per year.
- `assemble(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1_cpi.py#L49)): (weights by year, item indices, official overall index, link-month disagreements).
- `run(tables)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1_cpi.py#L82)): (the strict check from 2014, a report on earlier years if present, link-month disagreements).
- `run_archive(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/src/traceconomics/validate/v1_cpi.py#L102)): `run` on the newest archived English table 07 of each year; also returns those files by year.
