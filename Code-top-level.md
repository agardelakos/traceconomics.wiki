# Top-level modules

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`af9c2d9`](https://github.com/agardelakos/traceconomics/commit/af9c2d992f8752efffff1a78c1bbce87f52228f9).

What the tests run, module by module: [Code map: Top-level modules](Code-map-top-level).

[Code reference](Code) · [`traceconomics`](#traceconomics) · [`traceconomics.__main__`](#traceconomics__main__) · [`traceconomics.analytics`](#traceconomicsanalytics) · [`traceconomics.backfill`](#traceconomicsbackfill) · [`traceconomics.backup`](#traceconomicsbackup) · [`traceconomics.catalog`](#traceconomicscatalog) · [`traceconomics.checks`](#traceconomicschecks) · [`traceconomics.cli`](#traceconomicscli) · [`traceconomics.config`](#traceconomicsconfig) · [`traceconomics.heartbeat`](#traceconomicsheartbeat) · [`traceconomics.htmltext`](#traceconomicshtmltext) · [`traceconomics.job`](#traceconomicsjob) · [`traceconomics.mapping_tables`](#traceconomicsmapping_tables) · [`traceconomics.migrate`](#traceconomicsmigrate) · [`traceconomics.notify`](#traceconomicsnotify) · [`traceconomics.quoted_figures`](#traceconomicsquoted_figures) · [`traceconomics.release`](#traceconomicsrelease) · [`traceconomics.release_decision`](#traceconomicsrelease_decision) · [`traceconomics.schedule`](#traceconomicsschedule) · [`traceconomics.surveys`](#traceconomicssurveys) · [`traceconomics.testresults`](#traceconomicstestresults) · [`traceconomics.unpack`](#traceconomicsunpack)

## `traceconomics`

[src/traceconomics/__init__.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/__init__.py)

TracEconomics: an open, transparent economy tracker built only on public data.

## `traceconomics.__main__`

[src/traceconomics/__main__.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/__main__.py)

Runs the command line as `python -m traceconomics`.

## `traceconomics.analytics`

[src/traceconomics/analytics.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py)

Copy daily counts from Cloudflare into the raw archive, one file per UTC day and feed.

Two feeds. Visits: Web Analytics rows (the beacon on our pages); Cloudflare keeps exact rows for
7 days, then only a sample, and lets the free plan query 184 days back. Downloads: requests for
the data files under `/downloads/`, from the zone's request data, which the beacon never sees
(a file download loads no page); every plan keeps 31 days. The archive keeps both for good. Each
day is one JSON file under `raw/cloudflare/<dataset>/`, with the day in its contents, so two
quiet days are two files.

Downloads are fetches, not people: one script can fetch a file many times, and most fetches come
from crawlers. Cloudflare's label for known bots (`verifiedBotCategory`) is stored with each row;
IP addresses and full user-agent strings are not.

- class `Feed` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L69)): One daily export: which dataset, which bookmark, and which GraphQL node under which scope.
- class `AnalyticsError` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L100)): A problem reported by the Cloudflare GraphQL endpoint or an unexpected response shape.
- `default_post(url, body, headers, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L104)): POST \*body\* to \*url\* with \*headers\* and return the response body as bytes.
- `fetch_day(day, *, token, account, zone, post, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L120)): Fetch one feed's rows for one UTC day.
- `payload(day, rows)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L173)): Serialize \*rows\* for a given day into the canonical stored format.
- `days_to_fetch(state, today, key)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L183)): Return each day from the day after the last stored one (bookmark \*key\*) through yesterday.
- `export(archive, state, today, *, token, account, zone, post, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L221)): Fetch and archive every finished day of \*feed\* not yet stored.
- `export_day(archive, day, *, token, account, zone, post, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/analytics.py#L256)): Fetch and archive one day without touching any state (a manual fill or a test).

## `traceconomics.backfill`

[src/traceconomics/backfill.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py)

Adding files that weren't fetched by the job: manual downloads and earlier copies.

`import_file` adds one file downloaded by hand, such as microdata that need a
login. `seed` copies earlier downloads into the archive, but only those whose
source and date are recorded next to them:
- a MANIFEST.md table (file, URL, date, SHA-256), or a README table plus a
  SHA256SUMS file; the checksum is verified first;
- an ELSTAT file saved as `{documentID}__{name}` with its HTTP response
  headers in `{documentID}.hdr`; the URL is rebuilt from the document ID, the
  date comes from the response's Date header, and the size must match its
  Content-Length.
Files are copied, never moved or unpacked.

- `slug(text)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L33)): The text as a lower-case, hyphen-separated name of at most 80 characters ("file" if nothing is left).
- `dataset_for_url(url)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L38)): (source, dataset) for a URL we archive, or None for other publishers.
- `import_file(archive, path, *, source, dataset, url, downloaded, note)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L67)): Add one file downloaded by hand to the archive, copied, never moved.
- `import_wayback(archive, path, *, source, dataset, url, downloaded, note)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L111)): Add a publisher's past file as kept by the Internet Archive's Wayback Machine.
- class `Candidate` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L153)): One earlier download that can be seeded: its file, where and when it came from, and its archive place.
- class `SeedReport` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L168)): What a seed did: datasets stored, files unchanged, skipped, failing their checksum, or with no URL.
- `find_candidates(research_root)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L238)): Seedable files, files listed but unusable, and the number of files nothing records.
- `seed(archive, research_root, *, dry_run)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backfill.py#L329)): Copy the recorded earlier downloads under `research_root` into the archive, oldest first.

## `traceconomics.backup`

[src/traceconomics/backup.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backup.py)

Copy new archive files to private cloud storage, leaving the microdata out.

The archive is the record: every published value traces back to a file in it. This keeps a
second copy, off the machine, of everything under `raw/` except the datasets listed as
local-only, which must never be copied to cloud storage. Each file goes up once; a ledger next to
the archive remembers what was sent, by checksum, so a changed index is sent again.

The address is a pre-authenticated upload URL for one bucket (objects are named by their path
under the archive). It is a secret, so it comes only from the environment.

- `plan(root)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backup.py#L35)): The files to send: (path under the archive, sha256), new or changed since the last sync.
- `sync(root, *, url, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/backup.py#L55)): Send what `plan` lists.

## `traceconomics.catalog`

[src/traceconomics/catalog.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py)

The package's reference data: which source datasets are parsed, and how codes are translated.

Kept as TOML files in `traceconomics/data/` so they can be read and reviewed without
reading code. Loaded once and cached.

- class `CatalogError` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L17)): The reference data is inconsistent, or names an unknown dataset.
- class `DatasetSpec` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L22)): One parsed store dataset as `datasets.toml` describes it: its archive sources, format and dimensions.
  - `covers(source, dataset)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L40)): Whether an archived dataset is one this store dataset is built from (its `archive` list).
  - `feeds(source, dataset, original_name)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L48)): Whether an archived dataset (and file) feeds this store dataset.
- `datasets()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L60)): Every store dataset in `datasets.toml`, by id (`source:name`).
- `dataset(dataset_id)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L92)): The store dataset with this id; raises `CatalogError` if there is none.
- class `GeoMap` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L101)): How one source's geography codes are translated: renamed codes, codes kept as they are, aggregates.
  - `is_aggregate(code)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L108)): Whether the code is a group of countries (it matches an aggregate pattern).
  - `is_known(code)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L112)): A source code we can place: renamed, kept, an aggregate, or already two capital letters.
- `geo(source)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/catalog.py#L123)): The geography code map for one source, from `geo.toml`.

## `traceconomics.checks`

[src/traceconomics/checks.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/checks.py)

Format checks shared by the parsers.

A source file that doesn't look as expected stops the pipeline with a clear
message. Parsers never guess: a changed layout is a reason to look, not to
carry on with numbers that may be wrong.

- class `FormatError` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/checks.py#L13)): A source file isn't in the expected format.
- `require(ok, message)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/checks.py#L17)): Raise `FormatError` with the message unless `ok` is true.
- `require_not_none(value, message)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/checks.py#L23)): Return `value`; raise `FormatError` with the message if it is None.
- `examples(items, n)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/checks.py#L34)): A short, readable list of offending values for an error message.

## `traceconomics.cli`

[src/traceconomics/cli.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/cli.py)

Command line: `python -m traceconomics <command>` (or `traceconomics <command>` once installed).

- `main(argv)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/cli.py#L21)): Parse the arguments, run the command and return its exit code.

## `traceconomics.config`

[src/traceconomics/config.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py)

User settings, read from a TOML file kept outside the repository.

The file holds local paths and an email address, so it is never committed.
`config.example.toml` in the repository root lists every field.

- `default_config_path()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L19)): Where the config file is by default: the user's config folder (APPDATA on Windows, XDG\_CONFIG\_HOME elsewhere).
- class `EmailConfig` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L29)): The mail server and addresses for reports; the password is never kept here.
- class `ReleaseConfig` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L42)): Building releases after the archive job (`traceconomics release`).
- class `Config` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L67)): The settings for one machine: archive, fetching, schedule, email, store and release builds.
- class `ConfigError` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L92)): The config file is missing, or a field is missing or invalid.
- `load(path)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L96)): Read the config from `path`, else the file named by the environment, else the default path.
- `parse(raw, base_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/config.py#L124)): Build a `Config` from the TOML's contents; relative paths are taken from `base_dir`.

## `traceconomics.heartbeat`

[src/traceconomics/heartbeat.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/heartbeat.py)

After every run, report that it ran: a small JSON file uploaded to a fixed address.

A machine that dies can't send an alert, so something else has to notice the silence. Each run
(also a day with no release) uploads `heartbeat.json`; a separate daily check elsewhere reads it
and raises an alert when it is too old or reports a failure.

The address is a pre-authenticated upload URL for one object in private storage. It is a secret,
so it comes only from the environment. Without it, nothing is sent. The file holds no secrets:
run time, result and counts.

- `payload(record)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/heartbeat.py#L23)): The heartbeat's JSON body: the record's listed fields only, with failures as a count.
- `send(record, *, url, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/heartbeat.py#L31)): Upload the heartbeat.

## `traceconomics.htmltext`

[src/traceconomics/htmltext.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py)

Small HTML readers built on the standard library.

Web pages change on every request (session IDs, scripts, timestamps), so
change detection works on what a reader sees: the visible text, or the list
of links. Tables are read as rows of cell text.

- `decode(data)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L16)): The bytes as text: UTF-8, else the Greek Windows code page with undecodable bytes replaced.
- `read(data)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L78)): Parse a page once; the reader holds its visible text pieces, its links and its table rows.
- `visible_text(data)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L86)): The page's visible text, one non-empty line per block, whitespace squashed.
- `block_text(data, cls)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L144)): The visible text and link targets inside every element with the class ``cls``, in page order.
- `links(data)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L159)): (href, link text) pairs in page order.
- `table_rows(data)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/htmltext.py#L164)): Table rows as lists of (cell class, cell text).

## `traceconomics.job`

[src/traceconomics/job.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py)

The archive job: decide whether a run is due, run the sources, report.

The job is meant to be triggered every day (e.g. by Windows Task Scheduler)
and to do real work only when a release has happened since the last good
run: ELSTAT and Eurostat both publish at 12:00 Greek time, and the job runs
from 13:00. A day the computer was off is caught up at the next trigger and
reported as missed. A run where a release input failed doesn't count as good,
so the next trigger tries again; a failure of a source that feeds no release
input (a calendar, a terms page) is reported, but the run counts as good and
its release build goes ahead.

A release day must bring its release. Each topic (ELSTAT's CPI, Eurostat's
HICP, ...) keeps the last release day whose files arrived with new content
(`release_confirmed` in the state). A later release day of that topic is
awaited until they do: every run after it is due, and every run that brings
nothing for it raises an alert. Without this, a release published after the
13:00 run passed as a quiet "0 new" day and the site kept last month's data
until someone noticed.

On a day with no run due, the daily check (`[fetch] daily_check`) looks for what
changed off the calendars: a publisher's file corrected in place between release
days would otherwise be overwritten by the next release before it was archived.
What it archives starts a release build like any run's new data, but never
counts as a release. A quiet check sends no email; the heartbeat shows it ran.

- `load_state(root)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L72)): The job's state saved under the archive root, or an empty dict if there is none yet.
- `save_state(root, state)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L80)): Write the job's state under the archive root, atomically (a temporary file, then a rename).
- class `Locked` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L89)): Another run holds the lock.
- `lock_holder(path)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L103)): What holds the lock file at `path`: its holder's name, or None if it is missing or stale.
- class `RunLock` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L127)): Stops two runs (say, a scheduled and a manual one) from writing at once.
- class `Due` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L196)): Whether a run is due, the release days it covers, those missed on the day, and why.
- `all_release_dates(state, config)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L205)): Every known release day: those read from the calendars and those added in the config.
- `awaited(state, through)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L219)): Per topic, its release days up to `through` whose files haven't arrived yet.
- `check_due(state, config, now, out_today)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L237)): Whether a run is due at `now` (timezone-aware, in the job's timezone).
- `confirm_releases(state, ctx, through, now, floor, early, blocked)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L263)): Confirm each topic's awaited release days if this run brought its files, else alert.
- `run(config, *, force, dry_run, now, out_today)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L302)): One archive run.
- `released_at(due, tz)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L498)): When the newest release day this run covers was released.
- `pollable(topic)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L521)): Whether the poll can tell that a topic's release is out (Eurostat's HICP, or an ELSTAT page it watches).
- `poll(config, *, now)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L526)): Run the job at once if today's release is already out, instead of waiting for the run time.
- `export_analytics(config, archive, state, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L569)): Copy the finished days of one feed (visit or download counts) into the archive; alert if it falls behind.
- `render_report(config, now, due, force, stored, unchanged, ctx, to_back_up, blocked)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L636)): The text of a run's report: why it ran, alerts, failures, notes, files stored and files to back up.
- `fetch_history(config, years, *, pause_seconds, dry_run)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L678)): One-off: archive past years of ELSTAT's CPI table 07, slowly, and report like a run.
- `mark_backup_done(config)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/job.py#L730)): Record now as the backup mark in the job's state, and return it as an ISO time.

## `traceconomics.mapping_tables`

[src/traceconomics/mapping_tables.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/mapping_tables.py)

The versioned mapping tables (package data), read with the standard library.

The price pipeline needs them too (to bring the 2009-2010 CPI tables into COICOP 2018), and it
must run without the optional microdata dependencies. How the tables are built is in
`traceconomics.local.mapping`.

- `read(name)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/mapping_tables.py#L22)): One table's rows, with `share` as a float.

## `traceconomics.migrate`

[src/traceconomics/migrate.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/migrate.py)

One-off: move a local setup from the project's earlier name to Traceconomics.

The earlier name was open-econ-tracker, package `oet`.

What moves:
- the config file: a new one is written under the new name, with the folder paths, User-Agent
  and comments updated; the old file is left as it was;
- the archive, store and outputs folders: renamed in place (same drive, so nothing is copied
  and nothing is deleted), and only when the new name isn't taken;
- the mailbox password in the system keyring: copied to the new service name, never shown; the
  old entry is left;
- the scheduled task: the old one is removed (its command names the old package); install the
  new one with `traceconomics schedule install` once the code is in its final folder.

What stays: the archive's own records, including the "oet-local" label of datasets built
locally, since archived data is never rewritten.

- `rewrite_config(text)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/migrate.py#L51)): The config text with the old project's names, paths and variables changed to the new ones.
- class `Plan` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/migrate.py#L59)): What a migration did or would do, step by step, and the problems that stopped a step.
- `run(dry_run, home, config_base, keyring_module, schtasks)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/migrate.py#L71)): Move a local setup from the old name to the new one, and return the plan.

## `traceconomics.notify`

[src/traceconomics/notify.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/notify.py)

One way to tell the maintainer something: email, or a file when email isn't set up.

The same function serves the laptop job and, later, a hosted scheduler; only
the settings differ. The SMTP password is never stored in the config file:
it comes from the TRACECONOMICS\_SMTP\_PASSWORD environment variable (for a hosted
scheduler's secrets) or from the operating system's credential store.

- `smtp_password(username)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/notify.py#L26)): The SMTP password from the environment, else from the system keyring; None if neither has one.
- `notify(config, subject, body)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/notify.py#L38)): Send a message.

## `traceconomics.quoted_figures`

[src/traceconomics/quoted_figures.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py)

Figures typed into the site's text, checked against each build's data.

The site check (`site/src/lib/quoted-figures.mjs`) makes every figure with a unit in the text
look-at-once: it is listed in `site/src/i18n/figures-allow.json` with its kind. A figure of kind
`past` is a measurement of a period that has ended, and a publisher's revision can still change
it; once builds go live without a person reading them, a revised figure would stay wrong in the
text. So each `past` entry says, figure by figure (its English figures, in order), where the
figure comes from:

- a series the build exports: the release step `check-figures` recomputes it from the site's
  data files and fails the build when, rounded as written, it no longer reads the same;
- anything else (survey microdata, a one-off study, an item index we don't export): the archived
  datasets it rests on, with the reason it can't be recomputed. A build in which one of them
  changed waits for the owner (`release_decision`), who reads the sentence again.

A figure's data check is a small JSON object:

```text
{"figure": "2.5 points", "m1": {"setting": "default", "grouping": "B", "group": "Q1-Q5",
 "unit": "RCH_A_GAP", "period": "2022-04"}, "peak": true}
```

`m1`: a group-inflation rate series (`downloads/<setting>/m1_rates.parquet`; "default" is the default
setting's slug); `m5`: a consistency download (`downloads/<name>.csv`) with `source`. Then
`period` picks one value; `minus` (fields that differ) subtracts another series of the same
kind; `change_from` turns the value into a percent change from that period; `most` takes the
largest absolute value over every period (an "at most" sentence); `abs` compares the size only
("fell by 8%"); `peak` also requires the period to be the series' largest value. `largest_of`
(a list of such checks, without `figure`) takes the largest of their values: "up to 0.9 points
between rules" is the largest over every pair of rules.

- `written(figure)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L48)): The figure's number and its decimals, e.g. "−1.6 points" -&gt; (-1.6, 1).
- `rounded(value, decimals)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L58)): Rounded half up, as figures are written (Python's round() rounds half to even).
- class `Data` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L63)): The site's data files (the `data` folder an export writes), read as each check needs them.
  - `default()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L70)): The default setting's slug, read from the site's `settings.json` once.
  - `series(spec)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L77)): {period: value} of the series a spec names (its `period` aside).
- `value(data, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L102)): The value a check computes, and the period it is for (None for a largest-over-periods).
- `check(data_dir, entries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L127)): Problems with the `past` figures the data can recompute; none: the text still reads true.
- `problems_in_list(entries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L152)): What's wrong with the allow-list itself.
- `sources(entries)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L176)): {entry id: the archived datasets its figures rest on} for figures the data can't recompute.
- `changed_sources(quoted, changed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L189)): For each entry whose sources include a changed dataset: which one, as a hold reason.
- `load(allow_list)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/quoted_figures.py#L203)): The entries of the site's figures allow-list.

## `traceconomics.release`

[src/traceconomics/release.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py)

Building a release: everything after the archive job, up to a private preview of the site.

`build` runs the steps below in order and stops at the first failure: update the store, compute
every series and the error bands, run the checks, write the site's data, build and test the
site, open its pages in a browser, upload it as a preview, and open the preview's pages in a
browser again (there the host's real headers apply). Each build gets a folder (`<releases>/<id>/`)
with every step's log, the outputs, the built site, checksums of both and a report, which is
emailed with the preview link and what changed since the last release.

A build held back by its browser tests (or its upload) can be tested again with `retest`, after a
network fault or a slow host: the same tests, on the same built files. A test or a page that was
wrong needs a new build instead, which `retest` enforces by refusing when the tests changed.

The site is hosted as static files on Cloudflare Workers. An upload creates a version with its own
preview address and leaves the live site as it is. Nothing reaches the public address until the
owner looks at the preview and promotes the build (`promote`): a person checks every release
before it is published. Each promote names its target: `staging`, a private preview alias that
stays after launch as a place to look at a build in its final setting, or `production`, the
public address. The two can serve different builds, so a rollback is per target too. After each
promote, the target address is checked: it must serve the promoted build's own files.

With `[release] auto_promote` on, a passing build whose only change is the publishers' new data,
within its limits, is promoted to production by itself; any other build waits for the owner, with
the reasons (`release_decision.py`). In "shadow" the email only says what would have happened.

Each browser step's results, and each promote's check, are also sent to the test-results bucket
(`testresults`), for the project's public run history. That is a report, not a gate: a failed
upload is named in the email and changes nothing else.

- class `Step` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L74)): One command of a release build: its name, arguments, working folder and extra environment.
- `run_step(step, env, log)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L87)): Run a step with its output and errors written to the log file, and return its exit code.
- `steps(cfg, folder, build_id, ui)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L102)): `ui`: where the browser tests keep their reports and traces (default `<build>/ui`).
- `ui_failures(results)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L165)): The failed tests and outside errors in a Playwright results file, one line each.
- `ui_fingerprint(site)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L203)): The browser tests as they are: their files, their config, and the lock file that pins Playwright.
- `feeds_store(archive, results)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L251)): Which newly stored files feed the observation store (so a release is worth building).
- `blocking(failed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L272)): Which failed datasets (`source/dataset`) leave a release input stale, so no release is built.
- `build(cfg, config_path, *, reason, runner, now, released)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L292)): Build, check and test a release.
- `want(releases_dir, reason, released)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L375)): Queue a build for when the running one ends.
- `take_wanted(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L388)): The queued build's reason and release time, removing the wish; None if none is queued.
- `email_subject(record)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L415)): The email's subject: what happened, and whether the owner has to act.
- `decide_build(cfg, folder, record, *, fetch)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L434)): The decision for a passing build, against the build production serves (`release_decision`).
- `retest(cfg, build_id, config_path, *, runner, now)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L595)): Run a held-back build's browser tests again on the files it built.
- `changes(old, new)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L684)): What the default setting's annual rates gained or revised since the previous release.
- `duration(seconds)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L727)): Like "2 h 05 min" or "47 min": a release's time to go live, as the email gives it.
- `render(record)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L744)): The text of a release build's report: its steps, retests, changes and decision, or why it failed.
- `promoted(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L823)): What each target serves now: {target: {id, to, promoted, url}}.
- `baseline(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L833)): The build the next one is compared with.
- `promote(cfg, build_id, to, *, runner, fetch, sleep)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L845)): Make a good build live on `to`, then check that the target serves it (`confirm`).
- `confirm(url, expected, build_id, *, fetch, sleep, every, limit)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L903)): None once `url` serves the build's own `metadata.json` (byte for byte), else what was last seen.
- `status(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L946)): Every build, newest first, with the targets it is on.
- `prune(releases_dir, keep)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release.py#L958)): Delete all but the newest `keep` builds.

## `traceconomics.release_decision`

[src/traceconomics/release_decision.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py)

Whether a passing release build may go live by itself, and if not, why.

A build is promoted to production without the owner only when nothing but the publishers' data
changed since the build production serves, and the numbers moved as they normally do. Each rule
below that fails is a reason to hold the build; a held build waits for the owner, exactly as every
build did before, so a hold costs one promote by hand and nothing else.

- \*\*The same code.\*\* The build's git commit equals the production build's. Code reaches the
  machine only through a deploy, so a deploy's first build always holds, and so does a build whose
  commit can't be read.
- \*\*The same own inputs.\*\* The tables we build ourselves from the survey microdata (archive
  source `oet-local`) are the same archived files as in the production build, and no dataset
  appeared or went. A rebuilt table changes the numbers without any publisher releasing anything.
- \*\*Bands only gain months.\*\* The error bands (the archived table `hbs-bands-gr`) are the exception: the
  build's own `bands` step rebuilds them from the survey tables above and the publishers' prices,
  so every new month of prices gives a new bands file. Every row of production's bands file must be
  in the build's, unchanged; new rows (the new month) are data, like a new month of the series. On
  real builds the November 2026 CPI (built 2026-12-09) added 480 rows and changed none.
- \*\*Something new.\*\* At least one publisher file is new; otherwise there is nothing to publish.
- \*\*Something a reader sees.\*\* The site's data files differ from production's. A publisher file
  can be new and still feed no published number (a dataset only the archived comparisons read, a
  flash estimate's aggregates): such a build would put a site identical to production's live, a
  promote with its risks (upload, cache, the revert target moving on) and nothing for readers. Two
  things are left out of the comparison, because they describe the build rather than the data:
  `SHA256SUMS` (a digest of the other files) and, in each metadata file, `generated_at` and
  `manifest` (the build time and the input files read). The pages are not compared: with the same
  code they follow from the data files (the data page lists their sizes, which move with
  `manifest`). With other code the build holds anyway.
- \*\*No revised value.\*\* The default setting's annual rates that production published are all
  unchanged. Archived copies one release apart (ELSTAT's CPI tables 07 and 05, Eurostat's HICP
  for Greece, 2026-10 to 2026-11) revised none of about 555,000 values, so a revision is itself
  unusual and worth a look, whatever its size.
- \*\*No month beyond a group's record.\*\* For each household group, the gap between its annual rate
  and all households' rate, and the change of that gap from the month before, stay within the
  largest the group has had in the published history (2009 on; records from 0.39 to 3.39 points for
  the gap, 0.23 to 1.45 for its change, mostly set in 2022). Judged this way against the history so
  far, no month of 2023 to 2026 would have held. A month like 2022's holds for a look, which is the
  point. The records are read from production's own outputs, so a month the owner promotes after a
  hold becomes part of the history.
- \*\*The text's figures still stand.\*\* A past figure typed into the site's text that the data can't
  recompute names the archived datasets it rests on (`quoted_figures`); a change to one of them
  holds the build, so a person reads the sentence again. (Figures the data can recompute are
  checked by the build itself, step `check-figures`.)
- \*\*Production is what its record says.\*\* The production address serves the production build's
  own files; otherwise the comparison would be with the wrong build.

The default setting is the one headlines use: the limits apply to it only.

- class `Decision` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L85)): Whether a build is promoted or held, why, and the production build it was compared with.
  - `as_dict()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L92)): The decision as a plain dict.
- `store_inputs(store_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L97)): Every archived file the store has read: {archive dataset: [sha256, ...]}, sorted.
- `input_changes(old, new)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L108)): Files and datasets in one inputs record and not the other, as "dataset sha12" and names.
- `site_data(folder)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L122)): SHA-256 of each file of the site's data a reader can see, by path; None if `folder` is missing.
- `bands_lost(old, new)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L150)): How many rows of production's bands file (`old`) the build's (`new`) lacks: changed or gone.
- `beyond_records(old_rows, new_rows)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L184)): Each new month in which a group's gap to all households goes beyond its published record.
- `beyond_records_in(old_rates, new_rates)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L216)): `beyond_records` for two group-inflation rates files: production's (old) and this build's (new).
- `decide(*, production, commit, production_commit, inputs, production_inputs, changes, beyond, served_problem, quoted, site_data_same, bands_changed)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/release_decision.py#L221)): Promote, or hold with every reason that applies (see the module's docstring).

## `traceconomics.schedule`

[src/traceconomics/schedule.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py)

Registering the daily trigger: Windows Task Scheduler, or systemd on a Linux server.

The trigger fires every day at the configured time; the job itself decides whether a release
makes the run due. A missed trigger runs as soon as it can, e.g. after the computer was off:
"Start when available" on Windows, `Persistent=true` with systemd.

On Linux the job runs inside the official Python image, pinned by digest, so the server runs
exactly the interpreter and system libraries the tests ran on. The container runs as the user,
with the user's home folder mounted at the same path: every path in the config means the same
inside and outside, and nothing runs as root. A machine that builds releases runs an image
built on that one with a browser added (`image` in the config): the release's browser tests need
it, and every unit runs the same image, since the daily job starts releases itself.

- `task_xml(config, python)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L121)): The Windows Task Scheduler definition that runs the archive job daily at the configured time.
- `install(config)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L138)): Register the daily archive task with Windows Task Scheduler, replacing any old one; return its name.
- `remove()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L156)): Delete the archive task from Windows Task Scheduler.
- `show()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L161)): The archive task's details as Windows Task Scheduler lists them (or its error).
- `container_command(*, uid, gid, home, repo, venv, node, env_file, image, args)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L167)): `docker run` for one traceconomics command inside the pinned image, as the given user.
- `systemd_units(config, *, uid, gid, home, repo, venv, node, env_file, image)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L202)): The service and timer files, by file name.
- `shell_command(*, uid, gid, home, repo, venv, node, env_file, image)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L239)): A `traceconomics` command for the server's shell, in the same container as the timer's.
- `write_units(config, out, *, bin_dir, node, env_file)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/schedule.py#L258)): Write this machine's unit files into `out` and the `traceconomics` shell command into `bin_dir`.

## `traceconomics.surveys`

[src/traceconomics/surveys.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/surveys.py)

The survey run: rebuild the survey tables, check them, then build a release, as one command.

`traceconomics surveys run [--silc] [--years ...] [--build]` runs, in one process:

1. `silc run` (with `--silc`): every archived EU-SILC year's tenure table;
2. `weights run`: every archived household budget survey year (or `--years`);
3. `check inputs`: the tables match the code and every file they were built from;
4. a release build (with `--build`), whose `store` step loads the new tables.

Why one command. These steps used to be joined by a playbook on a machine at home, waiting on each
over SSH. When that connection broke during `weights run` (an address change, a sleeping laptop),
the run finished on the server, but the check and the build never started and nothing said so. Run
here, in one process, the chain doesn't depend on anyone watching it.

Every ending sends exactly one message (email, or the outbox when email fails): the build's own
report when a build ran; a short summary when none was asked for; an alert naming the step when a
step failed or the run was refused. Silence would look the same as a run that never started.

The job's lock is held from the first step until the check has passed, under its own name, so the
daily run and the polls neither start between two steps nor change what the check reads; the daily
run waits for it as it waits for `weights run` (`job.SURVEY_RUNS`). The build takes the release
builds' lock itself, as every build does.

This module is not imported by the code that builds the tables, so changing it leaves their code
fingerprints alone (`local/survey_tables.py`).

- `survey_years(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/surveys.py#L44)): Every household budget survey year with a public use file in the archive.
- `run(cfg, config_path, *, silc_first, years, build, out)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/surveys.py#L49)): Run the chain; return the exit code (0 when every step asked for passed).

## `traceconomics.testresults`

[src/traceconomics/testresults.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/testresults.py)

Release builds' browser-test results, sent to the test-results bucket for the public run history.

A release build runs the browser tests on real data (`ui-test` before its upload, `smoke` on the
preview) and checks each promote. Those are the runs that gate what the public sees, so they
belong in the project's test history next to CI's. This machine holds no credential for the code
repository: it uploads each result through a pre-authenticated link that can only write, and only
under `results/` (`TRACECONOMICS_TESTRESULTS_URL`, ending in `/o/`). A scheduled workflow reads
the bucket, checks every file and adds the runs to the history.

One folder per step run, `results/<build>/<step>-<started>/`: the suite's own JSON report
(`playwright.json`), then `meta.json`, written last, so a folder with a `meta.json` is complete.

Sending results is a report, not a gate: a failed upload never fails a build or a promote. It is
returned to the caller, which puts it in the release email.

Standard library only.

- `source_commit(repo)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/testresults.py#L38)): The commit the code at `repo` is checked out at, read from `.git` itself.
- `environment()` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/testresults.py#L72)): Where the results come from: this machine's platform, real data and a release build.
- `send(*, build, commit, step, started, result, results, url, put, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/testresults.py#L87)): Upload one step run's results.

## `traceconomics.unpack`

[src/traceconomics/unpack.py](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/unpack.py)

Unpacking archived files in memory, with a size limit: a damaged or hostile file is refused, never cut short.

The pipeline reads compressed files it didn't make (publishers' zip, 7z and gzip files), always in
memory. A small file can unpack to gigabytes (a "decompression bomb"), and an archive's header can
lie about a member's size. So every unpack here checks the size it is told before it starts, stops
as soon as the output passes the limit, and checks the size it got against the size it was told.
Anything else raises `FormatError`, like any other file that isn't what a parser expects.

Standard library only: the microdata readers (`local/`) and the price pipeline both use it.

- `zip_member(z, info, limit)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/unpack.py#L25)): A zip member's bytes, refused before reading if its stated size is over `limit`.
- `gunzip(data, what, limit)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/unpack.py#L35)): The bytes a gzip file unpacks to, stopping with `FormatError` once they pass `limit`.
- `sevenzip_members(z, targets, limit)` ([source](https://github.com/agardelakos/traceconomics/blob/af9c2d992f8752efffff1a78c1bbce87f52228f9/src/traceconomics/unpack.py#L56)): {name: bytes} for `targets` in an open `py7zr.SevenZipFile`, each checked against `limit`.
