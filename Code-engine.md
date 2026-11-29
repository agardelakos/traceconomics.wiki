# `traceconomics.engine`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e).

What the tests run, module by module: [Code map: `traceconomics.engine`](Code-map-engine).

[Code reference](Code) · [`traceconomics.engine`](#traceconomicsengine) · [`traceconomics.engine.chain`](#traceconomicsenginechain) · [`traceconomics.engine.rates`](#traceconomicsenginerates) · [`traceconomics.engine.tree`](#traceconomicsenginetree)

## `traceconomics.engine`

[src/traceconomics/engine/__init__.py](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/__init__.py)

The aggregation engine: weights and item price indices in, an aggregate index out.

It knows nothing about sources, groups of households or method options. It
takes one set of weights per year and price indices per item, and builds an
annually chain-linked index the way the HICP and the Greek CPI are built:
each year is linked at December of the previous year.

## `traceconomics.engine.chain`

[src/traceconomics/engine/chain.py](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py)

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

- class `Fallback` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L38)): One month in which a weighted item was priced with an ancestor's index, or could not be priced.
- class `ChainResult` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L47)): The chained index, each month's link and priced share, and every fallback the chain used.
  - `fallback_summary()` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L55)): (code, ancestor used) -&gt; number of months, for reports.
- `link_month(year)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L63)): The link month for `year`: December of the year before, as "YYYY-12".
- `months(year)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L68)): The twelve months of `year`, as "YYYY-MM".
- `link(weights, prices, period, base, result, price_with)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L85)): One month's link to the base month, or None if no item could be priced.
- `chain(weights, prices, *, first_year, last_year, base_value, periods, by_year, price_with)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/chain.py#L119)): Chain-link years first\_year..last\_year, starting from base\_value in December first\_year-1.

## `traceconomics.engine.rates`

[src/traceconomics/engine/rates.py](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py)

Rates of change from a monthly index, as statistics offices publish them.

All rates are returned as percentages and unrounded. Official practice
(HICP Methodological Manual 2024, section 11.4.6) is to compute rates from
the published, rounded indices and to round rates to one decimal; callers
that need to reproduce a published figure round the index first.

- `annual_rate(index, period)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py#L20)): Change on the same month a year earlier (the headline inflation rate).
- `monthly_rate(index, period)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py#L27)): Change on the previous month.
- `annual_average(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py#L36)): The mean of the year's twelve monthly values, or None if any month is missing.
- `annual_average_rate(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py#L42)): Change in the annual average index: Eurostat's annual inflation figure.
- `rebase(index, year)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/rates.py#L49)): The same index with the average of `year` set to 100.

## `traceconomics.engine.tree`

[src/traceconomics/engine/tree.py](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/tree.py)

The COICOP tree, read from the codes themselves.

Codes are plain digits: a division has 2 (`01` food), a group 3 (`011`), a
class 4 (`0111`), a subclass 5 (`01111`), and some countries go one level
further (6). A code's parent is the code with its last digit removed; the
parent of a division is all items, `TOTAL`. Codes that aren't digits (special
aggregates such as energy) are not part of the tree.

- `is_item(code)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/tree.py#L15)): True for a code in the COICOP tree: digits only, a division (two digits) or finer.
- `ancestors(code)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/tree.py#L20)): Parents up to the division, nearest first.
- `leaves(weights)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/tree.py#L28)): The items an aggregate is built from: weighted codes with no weighted code below them.
- `at_level(weights, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e/src/traceconomics/engine/tree.py#L48)): Only the codes with exactly this many digits, e.g. 2 for divisions.
