# `traceconomics.archive`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`db70733`](https://github.com/agardelakos/traceconomics/commit/db7073340e4e72757f7a4a0f727dc355f0b6715c).

What the tests run, module by module: [Code map: `traceconomics.archive`](Code-map-archive).

[Code reference](Code) · [`traceconomics.archive`](#traceconomicsarchive) · [`traceconomics.archive.local_only`](#traceconomicsarchivelocal_only) · [`traceconomics.archive.store`](#traceconomicsarchivestore)

## `traceconomics.archive`

[src/traceconomics/archive/__init__.py](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/__init__.py)

The raw archive: every source file exactly as received, kept for good.

## `traceconomics.archive.local_only`

[src/traceconomics/archive/local_only.py](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/local_only.py)

Which archived datasets hold microdata and must stay on machines the owner controls.

The raw archive is meant to be published, so anyone can trace a number back to
its source file. Microdata are the exception: the files ELSTAT provides for
research may be used here, but only aggregates computed from them are shared. They may sit
on the owner's own machines (a computer, a home backup drive, a private server the owner runs),
never on a public site, in shared or cloud storage, or in a release.
The list is in `traceconomics/data/local_only.toml`; anything that publishes or copies
archive files must pass them through `check` first.

- class `LocalOnlyError` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/local_only.py#L20)): An attempt to publish or copy microdata.
- `is_local_only(source, dataset)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/local_only.py#L30)): True if `source/dataset` holds microdata: it matches a listed pattern and isn't an exception.
- `check(items)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/local_only.py#L39)): Raise if any (source, dataset) is local-only.

## `traceconomics.archive.store`

[src/traceconomics/archive/store.py](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py)

Append-only storage for raw source files.

Layout under the archive root:

```text
raw/{source}/{dataset}/{stamp}/payload{.ext}   bytes exactly as received
raw/{source}/{dataset}/{stamp}/manifest.json   where, when and how they were fetched
raw/index.jsonl                                one line per attempt: stored, unchanged or failed
raw/runs.jsonl                                 one line per job run
tmp/                                           partial downloads, renamed into place when complete
```

`stamp` is the UTC fetch time without colons (Windows forbids them in names),
e.g. 20261018T110000Z. Nothing under raw/ is ever changed or deleted.

A new snapshot is stored only when the content differs from the latest one.
For most files the content is the bytes themselves. For web pages the caller
passes a hash of the extracted content instead, so that session tokens or
timestamps in the HTML don't count as a change.

- `utc_now()` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L38)): The current time in UTC, to the whole second.
- `iso(ts)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L43)): The time in UTC as ISO 8601 text, e.g. 2026-10-18T11:00:00Z.
- `stamp(ts)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L48)): The time in UTC without colons, as snapshot folders are named, e.g. 20261018T110000Z.
- `sha256_file(path)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L53)): The SHA-256 of a file's bytes, in hex.
- `sha256_text(text)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L62)): The SHA-256 of a text's UTF-8 bytes, in hex.
- `read_jsonl(path)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L91)): Every record in a JSON Lines file, blank lines skipped; an empty list if there is no file.
- class `StoreResult` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L105)): The outcome of storing one file: a new snapshot (`stored`), or the same content as before (`unchanged`).
- class `Archive` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L115)): The raw archive under one root folder, creating `raw/` and `tmp/` if they are missing.
  - `datasets()` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L134)): Every (source, dataset) with at least one stored snapshot.
  - `snapshots(source, dataset)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L138)): Stored snapshots of one dataset, oldest first by fetch time.
  - `latest(source, dataset)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L142)): The newest stored snapshot of one dataset (its index record), or None.
  - `manifest(record)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L147)): The manifest stored beside a snapshot's payload, given its index record.
  - `index()` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L152)): Every line of the index: stored, unchanged and failed attempts, in the order logged.
  - `runs()` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L156)): Every job run's record, in the order logged.
  - `stored_since(logged_after)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L160)): Index entries stored after a given log time (ISO, UTC), for backup lists.
  - `new_tmp(suffix)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L170)): A new, unused path under `tmp/` for a partial download; the file isn't created.
  - `store_file(source, dataset, tmp_file, *, url, retrieved_at, ext, content_sha256, http, kind, dedupe, extra, move)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L174)): Store a complete file unless its content matches an existing snapshot.
  - `store_bytes(source, dataset, data, **kw)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L262)): Write bytes to a temporary file and store it as `store_file` does, with the same keywords.
  - `log_failure(source, dataset, url, error)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L268)): Record a failed fetch attempt in the index.
  - `log_unchanged_check(source, dataset, url, note)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L272)): Record that a cheap check (e.g. a "last updated" time) showed no change.
  - `append_run(record)` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L276)): Add one job run's record to `runs.jsonl`.
  - `clean_tmp()` ([source](https://github.com/agardelakos/traceconomics/blob/db7073340e4e72757f7a4a0f727dc355f0b6715c/src/traceconomics/archive/store.py#L280)): Delete the partial downloads left in `tmp/`.
