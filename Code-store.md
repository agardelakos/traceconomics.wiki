# `traceconomics.store`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8b0b281`](https://github.com/agardelakos/traceconomics/commit/8b0b281c4658cd12a7ec01a7391719739468aaba).

What the tests run, module by module: [Code map: `traceconomics.store`](Code-map-store).

[Code reference](Code) · [`traceconomics.store`](#traceconomicsstore) · [`traceconomics.store.build`](#traceconomicsstorebuild) · [`traceconomics.store.db`](#traceconomicsstoredb) · [`traceconomics.store.query`](#traceconomicsstorequery) · [`traceconomics.store.registry`](#traceconomicsstoreregistry)

## `traceconomics.store`

[src/traceconomics/store/__init__.py](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/__init__.py)

The observation store: a cache of every parsed value, rebuilt from the raw archive.

## `traceconomics.store.build`

[src/traceconomics/store/build.py](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py)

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

- class `DatasetReport` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L64)): What one store update did to one dataset: snapshots read, values added or withdrawn, any full re-read.
  - `line()` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L74)): The report as one line of text.
- `folder_name(spec)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L83)): The name of a dataset's folder in the store: `source.name`.
- class `Store` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L103)): The observation store under one root folder, creating `observations/` and `labels/` if they are missing.
  - `loaded(dataset_id)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L113)): The records in `loaded.jsonl`, all or one dataset's, in the order written.
  - `forget(dataset_id, folder)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L124)): Drop a dataset's parts and its loaded records, before re-reading it.
- `update(archive, store, con, *, only, full)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/build.py#L134)): Read new archived snapshots into the store, for every catalogued dataset or only those in `only`.

## `traceconomics.store.db`

[src/traceconomics/store/db.py](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/db.py)

DuckDB connections with bounded memory.

Uncapped, DuckDB takes most of the free memory. That's fine on a large
laptop but not on a small CI runner, so every connection is capped; DuckDB
spills to disk beyond the cap. Measured on the largest Eurostat file
(22.5 million values): 2 GB and 4 threads cost about 15% in time.

- `connect(memory_limit, threads)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/db.py#L16)): A new in-memory DuckDB connection with a memory cap and, if given, a number of threads.

## `traceconomics.store.query`

[src/traceconomics/store/query.py](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/query.py)

Reading the store: every row, or what was known on a given date.

- `open_views(con, store_root)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/query.py#L11)): Views `observations` (every row of every dataset) and `labels`.
- `as_of(con, dataset, when, *, by, where)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/query.py#L28)): The latest value per series and period of `dataset`, as known at `when` (UTC; None = now).

## `traceconomics.store.registry`

[src/traceconomics/store/registry.py](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/registry.py)

Which archived snapshots feed which store dataset, in the order they must be read.

- class `Snapshot` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/registry.py#L13)): One archived snapshot that feeds a store dataset: its payload, hash, fetch time and manifest.
- `snapshots(archive, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/registry.py#L23)): The archived snapshots that feed a store dataset, by archive dataset, oldest first.
- `label_files(archive, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/8b0b281c4658cd12a7ec01a7391719739468aaba/src/traceconomics/store/registry.py#L46)): The newest snapshot of every archived file read for labels, oldest first.
