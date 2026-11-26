# `traceconomics.store`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`e0ba57c`](https://github.com/agardelakos/traceconomics/commit/e0ba57c03878204ef928e25e789a493ddcbe70ca).

What the tests run comes from the coverage of commit [`e0ba57c`](https://github.com/agardelakos/traceconomics/commit/e0ba57c03878204ef928e25e789a493ddcbe70ca). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.store`](#traceconomicsstore) · [`traceconomics.store.build`](#traceconomicsstorebuild) · [`traceconomics.store.db`](#traceconomicsstoredb) · [`traceconomics.store.query`](#traceconomicsstorequery) · [`traceconomics.store.registry`](#traceconomicsstoreregistry)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-store-dark.svg"><img src="code-map-store-light.svg" alt="Stacked bars: the lines of each module of store, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| build.py | 191 | 10% | 65% | 23% | 2% |
| db.py | 10 | 100% |  |  |  |
| query.py | 24 | 46% | 25% | 25% | 4% |
| registry.py | 33 |  | 55% | 42% | 3% |

## `traceconomics.store`

[src/traceconomics/store/__init__.py](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/__init__.py)

The observation store: a cache of every parsed value, rebuilt from the raw archive.

_No lines with code._

## `traceconomics.store.build`

[src/traceconomics/store/build.py](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py)

Build the observation store from the raw archive.

Layout under the store folder (a cache: delete it and `traceconomics store rebuild` makes it again):

```text
observations/<source>.<dataset>/<n>-<sha>.parquet   one part per archived snapshot that changed anything
labels/<source>.<dataset>.parquet                    code, label_en, label_el (where the source has labels)
loaded.jsonl                                         every snapshot read: which, by which parser version, what it added
```

Every row is one value of one series for one period, as known from one
snapshot. A snapshot adds a row only where it differs from the previous
snapshot \*\*of the same archived file\*\*: a new or revised value, or a value
that disappeared (a `withdrawn` row). Comparing only within one archived file
matters because a dataset can be fed by many files (one per year for ELSTAT's
table 07): a 2010 file must not "withdraw" 2026 values it never had.

So "what did we know on date X" is the latest row per series and period
published or retrieved by X (see `query.py`), and nothing is ever lost.

- class `DatasetReport` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L64)): What one store update did to one dataset: snapshots read, values added or withdrawn, any full re-read. · tests: integration 3
  - `line()` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L74)): The report as one line of text. · tests: integration 3
- `folder_name(spec)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L83)): The name of a dataset's folder in the store: `source.name`. · tests: integration 17
- class `Store` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L103)): The observation store under one root folder, creating `observations/` and `labels/` if they are missing. · tests: unit 1, integration 17
  - `loaded(dataset_id)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L113)): The records in `loaded.jsonl`, all or one dataset's, in the order written. · tests: unit 1, integration 17
  - `forget(dataset_id, folder)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L124)): Drop a dataset's parts and its loaded records, before re-reading it. · tests: unit 1, integration 4
- `update(archive, store, con, *, only, full)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L134)): Read new archived snapshots into the store, for every catalogued dataset or only those in `only`. · tests: integration 17

**Tests:** 191 lines with code: run by unit tests 20, by integration tests only 125, imported only 43, no test 3 (lines [267](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L267), [284](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L284), [368](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/build.py#L368)).

<details><summary>Test cases that run it: unit 1, integration 19</summary>

Unit:

- [PY-OBS-013](Tests-pytest#py-obs-013) forgetting a dataset rewrites the loaded records to disk before they replace the old ones

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-OBS-001](Tests-pytest#py-obs-001) a first load, then a revision and a withdrawal
- [PY-OBS-002](Tests-pytest#py-obs-002) observations carry their publication time, its quality and their status
- [PY-OBS-003](Tests-pytest#py-obs-003) an incremental store equals a full rebuild
- [PY-OBS-004](Tests-pytest#py-obs-004) two files feed one dataset without withdrawing each other
- [PY-OBS-005](Tests-pytest#py-obs-005) table 05 is read from the English file only
- [PY-OBS-006](Tests-pytest#py-obs-006) an older snapshot arriving late rebuilds the dataset
- [PY-OBS-007](Tests-pytest#py-obs-007) a parser change rebuilds the dataset
- [PY-OBS-008](Tests-pytest#py-obs-008) a store part without a loaded record is dropped
- [PY-OBS-009](Tests-pytest#py-obs-009) as-of rows come in a fixed order
- [PY-OBS-011](Tests-pytest#py-obs-011) the store's bulk load keeps every value exactly as a row-by-row insert does
- [PY-OBS-012](Tests-pytest#py-obs-012) a bulk load of no rows still makes the table, empty
- [PY-OBS-014](Tests-pytest#py-obs-014) the same snapshots write byte-identical store parts, whatever the threads
- [PY-OBS-015](Tests-pytest#py-obs-015) a store update with no CPI table 07 archived writes an empty labels file
- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing

</details>

## `traceconomics.store.db`

[src/traceconomics/store/db.py](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/db.py)

DuckDB connections with bounded memory.

Uncapped, DuckDB takes most of the free memory. That's fine on a large
laptop but not on a small CI runner, so every connection is capped; DuckDB
spills to disk beyond the cap. Measured on the largest Eurostat file
(22.5 million values): 2 GB and 4 threads cost about 15% in time.

- `connect(memory_limit, threads)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/db.py#L16)): A new in-memory DuckDB connection with a memory cap and, if given, a number of threads. · tests: unit 3, integration 7

**Tests:** 10 lines with code: run by unit tests 10, by integration tests only 0, imported only 0, no test 0.

<details><summary>Test cases that run it: unit 3, integration 7</summary>

Unit:

- [PY-CLI-028](Tests-pytest#py-cli-028) check v1-cpi reports missing years, the strict check and the earlier report-only years
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-CONF-005](Tests-pytest#py-conf-005) every store connection is capped in memory, and in threads when asked

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index

</details>

## `traceconomics.store.query`

[src/traceconomics/store/query.py](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/query.py)

Reading the store: every row, or what was known on a given date.

- `open_views(con, store_root)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/query.py#L11)): Views `observations` (every row of every dataset) and `labels`. · tests: unit 1, integration 18
- `as_of(con, dataset, when, *, by, where)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/query.py#L28)): The latest value per series and period of `dataset`, as known at `when` (UTC; None = now). · tests: unit 8, integration 8

**Tests:** 24 lines with code: run by unit tests 11, by integration tests only 6, imported only 6, no test 1 (lines [45](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/query.py#L45)).

<details><summary>Test cases that run it: unit 9, integration 18</summary>

Unit:

- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-CLI-028](Tests-pytest#py-cli-028) check v1-cpi reports missing years, the strict check and the earlier report-only years
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-OBS-001](Tests-pytest#py-obs-001) a first load, then a revision and a withdrawal
- [PY-OBS-002](Tests-pytest#py-obs-002) observations carry their publication time, its quality and their status
- [PY-OBS-003](Tests-pytest#py-obs-003) an incremental store equals a full rebuild
- [PY-OBS-004](Tests-pytest#py-obs-004) two files feed one dataset without withdrawing each other
- [PY-OBS-005](Tests-pytest#py-obs-005) table 05 is read from the English file only
- [PY-OBS-009](Tests-pytest#py-obs-009) as-of rows come in a fixed order
- [PY-OBS-015](Tests-pytest#py-obs-015) a store update with no CPI table 07 archived writes an empty labels file
- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEDATA-007](Tests-pytest#py-sitedata-007) the made-up outputs pass the build's weights check

</details>

## `traceconomics.store.registry`

[src/traceconomics/store/registry.py](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/registry.py)

Which archived snapshots feed which store dataset, in the order they must be read.

- class `Snapshot` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/registry.py#L13)): One archived snapshot that feeds a store dataset: its payload, hash, fetch time and manifest.
- `snapshots(archive, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/registry.py#L23)): The archived snapshots that feed a store dataset, by archive dataset, oldest first. · tests: integration 17
- `label_files(archive, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/registry.py#L46)): The newest snapshot of every archived file read for labels, oldest first. · tests: integration 3

**Tests:** 33 lines with code: run by unit tests 0, by integration tests only 18, imported only 14, no test 1 (lines [52](https://github.com/agardelakos/traceconomics/blob/e0ba57c03878204ef928e25e789a493ddcbe70ca/src/traceconomics/store/registry.py#L52)).

<details><summary>Test cases that run it: integration 18</summary>

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-OBS-001](Tests-pytest#py-obs-001) a first load, then a revision and a withdrawal
- [PY-OBS-002](Tests-pytest#py-obs-002) observations carry their publication time, its quality and their status
- [PY-OBS-003](Tests-pytest#py-obs-003) an incremental store equals a full rebuild
- [PY-OBS-004](Tests-pytest#py-obs-004) two files feed one dataset without withdrawing each other
- [PY-OBS-005](Tests-pytest#py-obs-005) table 05 is read from the English file only
- [PY-OBS-006](Tests-pytest#py-obs-006) an older snapshot arriving late rebuilds the dataset
- [PY-OBS-007](Tests-pytest#py-obs-007) a parser change rebuilds the dataset
- [PY-OBS-008](Tests-pytest#py-obs-008) a store part without a loaded record is dropped
- [PY-OBS-009](Tests-pytest#py-obs-009) as-of rows come in a fixed order
- [PY-OBS-010](Tests-pytest#py-obs-010) label files come only from the datasets the store reads
- [PY-OBS-014](Tests-pytest#py-obs-014) the same snapshots write byte-identical store parts, whatever the threads
- [PY-OBS-015](Tests-pytest#py-obs-015) a store update with no CPI table 07 archived writes an empty labels file
- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing

</details>
