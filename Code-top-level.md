# Top-level modules

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5).

What the tests run comes from the coverage of commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics`](#traceconomics) · [`traceconomics.__main__`](#traceconomics__main__) · [`traceconomics.analytics`](#traceconomicsanalytics) · [`traceconomics.backfill`](#traceconomicsbackfill) · [`traceconomics.backup`](#traceconomicsbackup) · [`traceconomics.catalog`](#traceconomicscatalog) · [`traceconomics.checks`](#traceconomicschecks) · [`traceconomics.cli`](#traceconomicscli) · [`traceconomics.config`](#traceconomicsconfig) · [`traceconomics.heartbeat`](#traceconomicsheartbeat) · [`traceconomics.htmltext`](#traceconomicshtmltext) · [`traceconomics.job`](#traceconomicsjob) · [`traceconomics.mapping_tables`](#traceconomicsmapping_tables) · [`traceconomics.migrate`](#traceconomicsmigrate) · [`traceconomics.notify`](#traceconomicsnotify) · [`traceconomics.quoted_figures`](#traceconomicsquoted_figures) · [`traceconomics.release`](#traceconomicsrelease) · [`traceconomics.release_decision`](#traceconomicsrelease_decision) · [`traceconomics.schedule`](#traceconomicsschedule) · [`traceconomics.testresults`](#traceconomicstestresults)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-top-level-dark.svg"><img src="code-map-top-level-light.svg" alt="Stacked bars: the lines of each module of top-level, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 1 |  |  | 100% |  |
| \_\_main\_\_.py | 2 |  |  |  | 100% |
| analytics.py | 118 | 19% | 39% | 39% | 3% |
| backfill.py | 215 |  | 79% | 21% |  |
| backup.py | 59 | 66% | 2% | 27% | 5% |
| catalog.py | 67 | 33% | 3% | 58% | 6% |
| checks.py | 9 | 56% |  | 44% |  |
| cli.py | 695 | 81% | 13% | 4% | 3% |
| config.py | 83 | 47% |  | 53% |  |
| heartbeat.py | 23 | 61% |  | 39% |  |
| htmltext.py | 115 | 79% |  | 19% | 2% |
| job.py | 287 | 9% | 70% | 18% | 2% |
| mapping\_tables.py | 20 | 55% |  | 45% |  |
| migrate.py | 71 | 72% |  | 28% |  |
| notify.py | 57 | 74% |  | 26% |  |
| quoted\_figures.py | 124 | 78% |  | 19% | 3% |
| release.py | 482 | 80% |  | 17% | 4% |
| release\_decision.py | 107 | 73% |  | 27% |  |
| schedule.py | 70 | 64% |  | 36% |  |
| testresults.py | 73 | 64% |  | 25% | 11% |

## `traceconomics`

[src/traceconomics/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/__init__.py)

TracEconomics: an open, transparent economy tracker built only on public data.

**Tests:** 1 lines with code: run by unit tests 0, by integration tests only 0, imported only 1, no test 0.

## `traceconomics.__main__`

[src/traceconomics/__main__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/__main__.py)

Runs the command line as `python -m traceconomics`.

**Tests:** 2 lines with code: run by unit tests 0, by integration tests only 0, imported only 0, no test 2 (lines [3](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/__main__.py#L3), [5](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/__main__.py#L5)).

## `traceconomics.analytics`

[src/traceconomics/analytics.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py)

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

- class `Feed` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L69)): One daily export: which dataset, which bookmark, and which GraphQL node under which scope.
- class `AnalyticsError` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L100)): A problem reported by the Cloudflare GraphQL endpoint or an unexpected response shape.
- `default_post(url, body, headers, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L104)): POST \*body\* to \*url\* with \*headers\* and return the response body as bytes. · tests: integration 1
- `fetch_day(day, *, token, account, zone, post, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L120)): Fetch one feed's rows for one UTC day. · tests: unit 2, integration 11
- `payload(day, rows)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L173)): Serialize \*rows\* for a given day into the canonical stored format. · tests: integration 8
- `days_to_fetch(state, today, key)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L183)): Return each day from the day after the last stored one (bookmark \*key\*) through yesterday. · tests: integration 10
- `export(archive, state, today, *, token, account, zone, post, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L221)): Fetch and archive every finished day of \*feed\* not yet stored. · tests: integration 44
- `export_day(archive, day, *, token, account, zone, post, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L256)): Fetch and archive one day without touching any state (a manual fill or a test). · tests: integration 2

**Tests:** 118 lines with code: run by unit tests 23, by integration tests only 46, imported only 46, no test 3 (lines [155](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L155), [191–192](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/analytics.py#L191-L192)).

<details><summary>Test cases that run it: unit 2, integration 47</summary>

Unit:

- [PY-ANALYT-013](Tests-pytest#py-analyt-013) a downloads row has request and byte counts, not page views
- [PY-ANALYT-014](Tests-pytest#py-analyt-014) a downloads answer without the zone fails

Integration:

- [PY-ANALYT-001](Tests-pytest#py-analyt-001) the analytics export is off without a token
- [PY-ANALYT-002](Tests-pytest#py-analyt-002) a first run with no bookmark stores yesterday only
- [PY-ANALYT-003](Tests-pytest#py-analyt-003) a catch-up fetches the missing days in order
- [PY-ANALYT-004](Tests-pytest#py-analyt-004) an empty day is stored once
- [PY-ANALYT-005](Tests-pytest#py-analyt-005) a GraphQL error fails the export without moving the bookmark
- [PY-ANALYT-006](Tests-pytest#py-analyt-006) a network error fails the export after one request, keeping the bookmark
- [PY-ANALYT-007](Tests-pytest#py-analyt-007) a full page of rows fails the export as possibly truncated
- [PY-ANALYT-008](Tests-pytest#py-analyt-008) the same rows in another order are not stored again
- [PY-ANALYT-009](Tests-pytest#py-analyt-009) a sampled row marks the stored day as sampled
- [PY-ANALYT-010](Tests-pytest#py-analyt-010) exporting one chosen day stores it
- [PY-ANALYT-011](Tests-pytest#py-analyt-011) the downloads export is off without a zone id
- [PY-ANALYT-012](Tests-pytest#py-analyt-012) downloads are stored in their own dataset with their own bookmark
- [PY-ANALYT-015](Tests-pytest#py-analyt-015) exporting one day of downloads needs the zone id
- [PY-ANALYT-016](Tests-pytest#py-analyt-016) two empty days are stored apart
- [PY-ANALYT-017](Tests-pytest#py-analyt-017) the real POST sends its body and headers and gives back the answer, or the error
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.backfill`

[src/traceconomics/backfill.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py)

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

- `slug(text)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L32)): The text as a lower-case, hyphen-separated name of at most 80 characters ("file" if nothing is left). · tests: integration 8
- `dataset_for_url(url)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L37)): (source, dataset) for a URL we archive, or None for other publishers. · tests: integration 8
- `import_file(archive, path, *, source, dataset, url, downloaded, note)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L66)): Add one file downloaded by hand to the archive, copied, never moved. · tests: integration 4
- `import_wayback(archive, path, *, source, dataset, url, downloaded, note)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L110)): Add a publisher's past file as kept by the Internet Archive's Wayback Machine. · tests: integration 2
- class `Candidate` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L152)): One earlier download that can be seeded: its file, where and when it came from, and its archive place.
- class `SeedReport` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L167)): What a seed did: datasets stored, files unchanged, skipped, failing their checksum, or with no URL.
- `find_candidates(research_root)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L235)): Seedable files, files listed but unusable, and the number of files nothing records. · tests: integration 8
- `seed(archive, research_root, *, dry_run)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backfill.py#L326)): Copy the recorded earlier downloads under `research_root` into the archive, oldest first. · tests: integration 8

**Tests:** 215 lines with code: run by unit tests 0, by integration tests only 170, imported only 45, no test 0.

<details><summary>Test cases that run it: integration 16</summary>

Integration:

- [PY-AADE-001](Tests-pytest#py-aade-001) the statistics page gives each yearly workbook once, as an absolute address
- [PY-BACKFILL-001](Tests-pytest#py-backfill-001) a source URL names its archive dataset
- [PY-BACKFILL-002](Tests-pytest#py-backfill-002) seeding copies only files whose checksum matches the manifest
- [PY-BACKFILL-003](Tests-pytest#py-backfill-003) seeding reads SHA256SUMS and takes the date from the folder name
- [PY-BACKFILL-004](Tests-pytest#py-backfill-004) a hand-downloaded file is imported as a manual snapshot
- [PY-BACKFILL-005](Tests-pytest#py-backfill-005) publishers' pages that aren't data files get datasets named after their paths
- [PY-BACKFILL-006](Tests-pytest#py-backfill-006) seeding takes ELSTAT files saved with their HTTP response headers
- [PY-BACKFILL-007](Tests-pytest#py-backfill-007) seeding takes hand-downloaded microdata listed in their checksum file
- [PY-BACKFILL-008](Tests-pytest#py-backfill-008) seeding reports rows it can't vouch for, and copies a file listed twice only once
- [PY-BACKFILL-009](Tests-pytest#py-backfill-009) a Wayback copy is stored under its capture time, apart from the job's files
- [PY-BACKFILL-010](Tests-pytest#py-backfill-010) a Wayback import refuses an address that isn't a raw capture, and a job's dataset name
- [PY-BACKFILL-011](Tests-pytest#py-backfill-011) an AADE workbook imported by hand lands in the dataset a fetch would use
- [PY-BACKFILL-012](Tests-pytest#py-backfill-012) a dry run reports a file that fails its checksum, as a real seeding would
- [PY-CLI-009](Tests-pytest#py-cli-009) import stores a file downloaded by hand, once
- [PY-CLI-010](Tests-pytest#py-cli-010) seed reports what it stored, and fails on a bad checksum
- [PY-CLI-037](Tests-pytest#py-cli-037) seed as a dry run lists what it would store and stores nothing

</details>

## `traceconomics.backup`

[src/traceconomics/backup.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backup.py)

Copy new archive files to private cloud storage, leaving the microdata out.

The archive is the record: every published value traces back to a file in it. This keeps a
second copy, off the machine, of everything under `raw/` except the datasets listed as
local-only, which must never be copied to cloud storage. Each file goes up once; a ledger next to
the archive remembers what was sent, by checksum, so a changed index is sent again.

The address is a pre-authenticated upload URL for one bucket (objects are named by their path
under the archive). It is a secret, so it comes only from the environment.

- `plan(root)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backup.py#L34)): The files to send: (path under the archive, sha256), new or changed since the last sync. · tests: unit 2
- `sync(root, *, url, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backup.py#L54)): Send what `plan` lists. · tests: unit 1, integration 27

**Tests:** 59 lines with code: run by unit tests 39, by integration tests only 1, imported only 16, no test 3 (lines [73–75](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/backup.py#L73-L75)).

<details><summary>Test cases that run it: unit 2, integration 27</summary>

Unit:

- [PY-HBEAT-003](Tests-pytest#py-hbeat-003) the backup sends the archive, never microdata, and only what changed
- [PY-HBEAT-004](Tests-pytest#py-hbeat-004) the backup's guard refuses microdata even if the filter misses it

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time

</details>

## `traceconomics.catalog`

[src/traceconomics/catalog.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py)

The package's reference data: which source datasets are parsed, and how codes are translated.

Kept as TOML files in `traceconomics/data/` so they can be read and reviewed without
reading code. Loaded once and cached.

- class `CatalogError` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L16)): The reference data is inconsistent, or names an unknown dataset.
- class `DatasetSpec` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L23)): One parsed store dataset as `datasets.toml` describes it: its archive sources, format and dimensions. · tests: unit 1, integration 23
  - `covers(source, dataset)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L41)): Whether an archived dataset is one this store dataset is built from (its `archive` list). · tests: unit 1, integration 23
  - `feeds(source, dataset, original_name)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L49)): Whether an archived dataset (and file) feeds this store dataset. · tests: unit 1, integration 22
- `datasets()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L61)): Every store dataset in `datasets.toml`, by id (`source:name`). · tests: unit 1, integration 1
- `dataset(dataset_id)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L93)): The store dataset with this id; raises `CatalogError` if there is none. · tests: integration 9
- class `GeoMap` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L102)): How one source's geography codes are translated: renamed codes, codes kept as they are, aggregates. · tests: unit 9, integration 20
  - `is_aggregate(code)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L109)): Whether the code is a group of countries (it matches an aggregate pattern). · tests: unit 9, integration 20
  - `is_known(code)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L113)): A source code we can place: renamed, kept, an aggregate, or already two capital letters. · tests: unit 9, integration 20
- `geo(source)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L124)): The geography code map for one source, from `geo.toml`. · tests: unit 1, integration 1

**Tests:** 67 lines with code: run by unit tests 22, by integration tests only 2, imported only 39, no test 4 (lines [86](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L86), [88](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L88), [97–98](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/catalog.py#L97-L98)).

<details><summary>Test cases that run it: unit 11, integration 30</summary>

Unit:

- [PY-EUROSTAT-001](Tests-pytest#py-eurostat-001) every Eurostat-format TSV dataset's fixture parses
- [PY-EUROSTAT-002](Tests-pytest#py-eurostat-002) the EU-SILC income limits parse with their units
- [PY-EUROSTAT-003](Tests-pytest#py-eurostat-003) values are kept as published
- [PY-EUROSTAT-004](Tests-pytest#py-eurostat-004) the item weights parse
- [PY-EUROSTAT-005](Tests-pytest#py-eurostat-005) a flagged empty cell is kept without a value
- [PY-EUROSTAT-006](Tests-pytest#py-eurostat-006) the release dimension is read
- [PY-EUROSTAT-008](Tests-pytest#py-eurostat-008) surprises in a file are refused
- [PY-EUROSTAT-010](Tests-pytest#py-eurostat-010) a header with capital dimension names, as DG EMPL writes them, is read like Eurostat's
- [PY-EUROSTAT-011](Tests-pytest#py-eurostat-011) NUTS regions are accepted only in a dataset declared with regions
- [PY-EUROSTAT-014](Tests-pytest#py-eurostat-014) the dataset catalogue reads every store dataset by its source and name
- [PY-REL-008](Tests-pytest#py-rel-008) only newly stored files that feed the store trigger a release

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost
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
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.checks`

[src/traceconomics/checks.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/checks.py)

Format checks shared by the parsers.

A source file that doesn't look as expected stops the pipeline with a clear
message. Parsers never guess: a changed layout is a reason to look, not to
carry on with numbers that may be wrong.

- class `FormatError` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/checks.py#L11)): A source file isn't in the expected format.
- `require(ok, message)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/checks.py#L15)): Raise `FormatError` with the message unless `ok` is true. · tests: unit 137, integration 91
- `examples(items, n)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/checks.py#L21)): A short, readable list of offending values for an error message. · tests: unit 20, integration 29

**Tests:** 9 lines with code: run by unit tests 5, by integration tests only 0, imported only 4, no test 0.

<details><summary>Test cases that run it: unit 137, integration 91</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BANDS-006](Tests-pytest#py-bands-006) a bands run prepares each survey once, and every option's replicates get that survey's calibration
- [PY-BENCH-004](Tests-pytest#py-bench-004) Bruegel's weights are the Greek three-digit per-mille shares of one survey wave
- [PY-BENCH-005](Tests-pytest#py-bench-005) Bruegel's published figure 1 is read month by month
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-BIBEXP-001](Tests-pytest#py-bibexp-001) fields are read through nested braces with LaTeX markup removed
- [PY-BIBEXP-002](Tests-pytest#py-bibexp-002) the project's bibliography parses completely
- [PY-BOOT-001](Tests-pytest#py-boot-001) replicate factors keep each stratum whole and are reproducible
- [PY-BOOT-002](Tests-pytest#py-boot-002) the bootstrap agrees with the linearised variance of a share
- [PY-BOOT-003](Tests-pytest#py-boot-003) errors cover every published share and flag high relative errors
- [PY-BOOT-004](Tests-pytest#py-boot-004) without areas there are no errors
- [PY-BOOT-005](Tests-pytest#py-boot-005) the design refuses a single-area stratum and an area in two strata
- [PY-BOOT-006](Tests-pytest#py-boot-006) the CV check passes on our own values
- [PY-BOOT-007](Tests-pytest#py-boot-007) income-limit errors are reproducible and shrink with more areas
- [PY-BOOT-008](Tests-pytest#py-boot-008) without strata the region stands in
- [PY-BOOT-009](Tests-pytest#py-boot-009) the CV check fails far from our values
- [PY-CAL-001](Tests-pytest#py-cal-001) the 2027 calendar PDF gives every CPI, HICP and HBS release day of 2027
- [PY-CAL-002](Tests-pytest#py-cal-002) the 2026 calendar PDF and the 2026 calendar page give the same release days
- [PY-CAL-003](Tests-pytest#py-cal-003) the 2024 calendar PDF, with its older capitalised wording, is read too
- [PY-CAL-004](Tests-pytest#py-cal-004) a calendar PDF read for the wrong year is refused
- [PY-CAL-006](Tests-pytest#py-cal-006) calendar PDF rows that don't add up to one release a month are refused
- [PY-CAL-007](Tests-pytest#py-cal-007) calendar PDF rows of other releases, and lines that aren't rows, are ignored
- [PY-CAL-008](Tests-pytest#py-cal-008) the calendar page's rows with an unreadable date are kept, not dropped
- [PY-CAL-009](Tests-pytest#py-cal-009) a calendar page that writes dates as 4/1/2024 is read
- [PY-CAL-010](Tests-pytest#py-cal-010) the page's past date formats are read, and anything else is unreadable
- [PY-CAL-011](Tests-pytest#py-cal-011) a calendar page with no readable date is refused
- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-CALIB-003](Tests-pytest#py-calib-003) calibration gives each tenure its share, keeps the total, and works column by column
- [PY-CALIB-004](Tests-pytest#py-calib-004) each bootstrap replicate's weights are calibrated again, as the survey's were
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ELSTAT-001](Tests-pytest#py-elstat-001) the 2025 English .xls table 07
- [PY-ELSTAT-002](Tests-pytest#py-elstat-002) the 2026 English .xlsx table 07 for part of a year
- [PY-ELSTAT-003](Tests-pytest#py-elstat-003) the 2011 Greek .xls table 07 without a link month
- [PY-ELSTAT-004](Tests-pytest#py-elstat-004) the table as long rows
- [PY-EUROSTAT-001](Tests-pytest#py-eurostat-001) every Eurostat-format TSV dataset's fixture parses
- [PY-EUROSTAT-002](Tests-pytest#py-eurostat-002) the EU-SILC income limits parse with their units
- [PY-EUROSTAT-003](Tests-pytest#py-eurostat-003) values are kept as published
- [PY-EUROSTAT-004](Tests-pytest#py-eurostat-004) the item weights parse
- [PY-EUROSTAT-005](Tests-pytest#py-eurostat-005) a flagged empty cell is kept without a value
- [PY-EUROSTAT-006](Tests-pytest#py-eurostat-006) the release dimension is read
- [PY-EUROSTAT-007](Tests-pytest#py-eurostat-007) a file with the wrong dimensions is refused
- [PY-EUROSTAT-008](Tests-pytest#py-eurostat-008) surprises in a file are refused
- [PY-EUROSTAT-009](Tests-pytest#py-eurostat-009) an unexpected period column is refused
- [PY-EUROSTAT-010](Tests-pytest#py-eurostat-010) a header with capital dimension names, as DG EMPL writes them, is read like Eurostat's
- [PY-EUROSTAT-011](Tests-pytest#py-eurostat-011) NUTS regions are accepted only in a dataset declared with regions
- [PY-GROUPS-011](Tests-pytest#py-groups-011) income bands include their top, after rounding to the euro
- [PY-GROUPS-012](Tests-pytest#py-groups-012) households are placed in size bands
- [PY-GROUPS-013](Tests-pytest#py-groups-013) a band whose household count differs fails
- [PY-GROUPS-014](Tests-pytest#py-groups-014) the uncovered share counts absent items whole and cut items in part
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-026](Tests-pytest#py-groups-026) a wrong band figure fails that band only
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-HBS-001](Tests-pytest#py-hbs-001) HBS table 1.03 in the old layout (2018)
- [PY-HBS-002](Tests-pytest#py-hbs-002) HBS table 1.03 in the new layout (2024)
- [PY-HBS-003](Tests-pytest#py-hbs-003) the year asked for must match the table's own year
- [PY-HBS-007](Tests-pytest#py-hbs-007) V2 compares all households every year, and each band where the bands can be rebuilt
- [PY-HBS-008](Tests-pytest#py-hbs-008) households are banded by size in 2013, and bands that don't fit are refused
- [PY-HBS-010](Tests-pytest#py-hbs-010) V2 keeps every figure it compares, with ELSTAT's value, ours and the result
- [PY-HOSP-001](Tests-pytest#py-hosp-001) each household gets its income band's published hospital spending
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-LABELS-002](Tests-pytest#py-labels-002) EU vocabulary names come first, and ELSTAT capitals take the single child's name
- [PY-LABELS-003](Tests-pytest#py-labels-003) a name only in capitals, or a missing name, stops the export
- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-003](Tests-pytest#py-m5-003) the explanations file refuses entries without evidence, without periods, or with a category the code decides
- [PY-M5-005](Tests-pytest#py-m5-005) a rebuilt rate off by more than 0.1 points is a finding, not rounding
- [PY-M5-006](Tests-pytest#py-m5-006) household types: shares within one point agree, an unusable ELSTAT year is kept and never agrees
- [PY-M5-014](Tests-pytest#py-m5-014) the CPI rebuilt from table 07: each month the validation compared, labelled
- [PY-M5-016](Tests-pytest#py-m5-016) every check is gathered in a fixed order, a missing part is left out, and a repeated id stops the run
- [PY-MAP-006](Tests-pytest#py-map-006) the bridge from the older code lists
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-009](Tests-pytest#py-map-009) the package's mapping tables add up and chain
- [PY-MAP-011](Tests-pytest#py-map-011) each survey's own codes map to COICOP 2018 in one step
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-MAP-018](Tests-pytest#py-map-018) a correspondence file without its columns or with too few subclass links is refused
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-OETLOCAL-001](Tests-pytest#py-oetlocal-001) a weights table becomes one row per value, keeping its text
- [PY-OETLOCAL-002](Tests-pytest#py-oetlocal-002) files from before the spending dimension read as all modes
- [PY-OETLOCAL-003](Tests-pytest#py-oetlocal-003) duplicate rows and missing columns are refused
- [PY-OETLOCAL-006](Tests-pytest#py-oetlocal-006) a bands file has many periods per series
- [PY-OETLOCAL-007](Tests-pytest#py-oetlocal-007) an income limits file is read per fifth
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-010](Tests-pytest#py-oetlocal-010) the income limits get standard errors from the bootstrap when replicates are asked for
- [PY-OETLOCAL-011](Tests-pytest#py-oetlocal-011) a household types file is read with ours and ELSTAT's shares, agreement and status
- [PY-OETLOCAL-012](Tests-pytest#py-oetlocal-012) a rent file is read per tenure, with rent paid in euros
- [PY-OETLOCAL-013](Tests-pytest#py-oetlocal-013) a spending check file is read per column and item, with ELSTAT's figure, ours and the result
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-ORIG-001](Tests-pytest#py-orig-001) the 2005-based file is put on the 2009 base
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-ORIG-006](Tests-pytest#py-orig-006) a missing original table is named
- [PY-ORIG-007](Tests-pytest#py-orig-007) a published Greek table VII is read item by item
- [PY-ORIG-008](Tests-pytest#py-orig-008) a table whose title names another year is refused
- [PY-ORIG-009](Tests-pytest#py-orig-009) the reader follows the original files' layout
- [PY-ORIG-010](Tests-pytest#py-orig-010) a file that isn't a whole table VII is refused, never guessed
- [PY-PARSE-002](Tests-pytest#py-parse-002) release dates on ELSTAT's calendar
- [PY-PRICES-001](Tests-pytest#py-prices-001) each year keeps its own December and borrows one only when missing
- [PY-PRICES-002](Tests-pytest#py-prices-002) two table 07 files for one year are refused
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-011](Tests-pytest#py-prices-011) tutoring is left out only from 2026
- [PY-PRICES-016](Tests-pytest#py-prices-016) leaving tutoring out of an older survey needs its split
- [PY-TENURE-001](Tests-pytest#py-tenure-001) calibrating to more renters raises rent's share in mixed groups and leaves each tenure's own basket
- [PY-TENURE-002](Tests-pytest#py-tenure-002) the tenure check reports each survey's calibration and the change it makes to each group
- [PY-TENURE-003](Tests-pytest#py-tenure-003) the tenure check refuses a store that lacks groups the weights run builds
- [PY-TENURE-004](Tests-pytest#py-tenure-004) the tenure check refuses stored baskets that differ from the ones it rebuilds
- [PY-TFIVE-001](Tests-pytest#py-tfive-001) the real table 05 for September 2026
- [PY-TFIVE-002](Tests-pytest#py-tfive-002) the published rate is its own index ratio except in eight months
- [PY-TFIVE-003](Tests-pytest#py-tfive-003) a made-up file in table 05's layout parses
- [PY-TFIVE-004](Tests-pytest#py-tfive-004) a changed layout is refused

Integration:

- [PY-AADE-002](Tests-pytest#py-aade-002) table 1 gives AADE's own all-regions totals, the text kept as published
- [PY-AADE-003](Tests-pytest#py-aade-003) a workbook without table 1's layout is refused
- [PY-AADE-004](Tests-pytest#py-aade-004) a kept row whose all-regions figure isn't a number is refused
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-COMBO-016](Tests-pytest#py-combo-016) the imputed-rent report gives each group's rent weight and what keeping it changes
- [PY-COMBO-020](Tests-pytest#py-combo-020) the imputed-rent report gives the income fifths grouping B's weight, not another grouping's
- [PY-COMBO-021](Tests-pytest#py-combo-021) the imputed-rent report refuses when one group name is in two of the groupings it shows
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost
- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-OBS-001](Tests-pytest#py-obs-001) a first load, then a revision and a withdrawal
- [PY-OBS-002](Tests-pytest#py-obs-002) observations carry their publication time, its quality and their status
- [PY-OBS-003](Tests-pytest#py-obs-003) an incremental store equals a full rebuild
- [PY-OBS-004](Tests-pytest#py-obs-004) two files feed one dataset without withdrawing each other
- [PY-OBS-005](Tests-pytest#py-obs-005) table 05 is read from the English file only
- [PY-OBS-006](Tests-pytest#py-obs-006) an older snapshot arriving late rebuilds the dataset
- [PY-OBS-007](Tests-pytest#py-obs-007) a parser change rebuilds the dataset
- [PY-OBS-008](Tests-pytest#py-obs-008) a store part without a loaded record is dropped
- [PY-OBS-009](Tests-pytest#py-obs-009) as-of rows come in a fixed order
- [PY-OBS-014](Tests-pytest#py-obs-014) the same snapshots write byte-identical store parts, whatever the threads
- [PY-OBS-015](Tests-pytest#py-obs-015) a store update with no CPI table 07 archived writes an empty labels file
- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing
- [PY-PUF-001](Tests-pytest#py-puf-001) every era's PUF layout reads the same
- [PY-PUF-002](Tests-pytest#py-puf-002) a total that isn't purchases plus non-monetary spending is refused
- [PY-PUF-003](Tests-pytest#py-puf-003) a person without a household is refused
- [PY-PUF-004](Tests-pytest#py-puf-004) a year not in the archive says how to add it
- [PY-PUF-005](Tests-pytest#py-puf-005) an activity code unknown to that year is refused
- [PY-SILC-001](Tests-pytest#py-silc-001) the SILC table gives tenure and rent paid by household and person, from the archived file read in memory
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local
- [PY-SILC-003](Tests-pytest#py-silc-003) a 2003-2009 file's tenure is read from HH020 with its own codes; an unknown code is refused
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
- [PY-SITEEXP-010](Tests-pytest#py-siteexp-010) one EUR/PPS factor for the year, least bent by rounding
- [PY-SITEEXP-011](Tests-pytest#py-siteexp-011) the income limits file names the missing Eurostat dataset
- [PY-SITEEXP-012](Tests-pytest#py-siteexp-012) the PPS factor refuses limits that don't share one
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.cli`

[src/traceconomics/cli.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py)

Command line: `python -m traceconomics <command>` (or `traceconomics <command>` once installed).

- `main(argv)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L17)): Parse the arguments, run the command and return its exit code. · tests: unit 41, integration 13

**Tests:** 695 lines with code: run by unit tests 561, by integration tests only 87, imported only 25, no test 22 (lines [395–397](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L395-L397), [399–407](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L399-L407), [483](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L483), [582](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L582), [591–592](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L591-L592), [655](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L655), [702](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L702), [704–706](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L704-L706), [759](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/cli.py#L759)).

<details><summary>Test cases that run it: unit 42, integration 13</summary>

Unit:

- [PY-CLI-001](Tests-pytest#py-cli-001) --version prints the package version
- [PY-CLI-002](Tests-pytest#py-cli-002) a missing config file stops the command with a usage error
- [PY-CLI-003](Tests-pytest#py-cli-003) the config file given on the command line is passed on to the steps a run starts
- [PY-CLI-004](Tests-pytest#py-cli-004) a run that finds another run's lock is skipped, not failed
- [PY-CLI-005](Tests-pytest#py-cli-005) a crash is reported through the alert channel and fails the run
- [PY-CLI-006](Tests-pytest#py-cli-006) migrate-local runs before any config exists and fails on a problem
- [PY-CLI-007](Tests-pytest#py-cli-007) archive prints the job's result and fails unless the run went well
- [PY-CLI-008](Tests-pytest#py-cli-008) fetch-history reads the years and the pause, and fails unless the fetch went well
- [PY-CLI-012](Tests-pytest#py-cli-012) status on a new archive says what isn't known yet
- [PY-CLI-013](Tests-pytest#py-cli-013) notify-test sends a test message through the configured channel
- [PY-CLI-014](Tests-pytest#py-cli-014) backup plan counts every file to send and lists the first fifty
- [PY-CLI-015](Tests-pytest#py-cli-015) backup sync prints its result and fails unless it sent the files or is switched off
- [PY-CLI-016](Tests-pytest#py-cli-016) analytics export for one day runs each feed and reports a feed's failure
- [PY-CLI-017](Tests-pytest#py-cli-017) analytics export without a day copies from the bookmark and saves the moved bookmark
- [PY-CLI-018](Tests-pytest#py-cli-018) release build prints the build's report and fails if the build failed
- [PY-CLI-019](Tests-pytest#py-cli-019) release promote and retest refuse to guess the build or the target
- [PY-CLI-020](Tests-pytest#py-cli-020) release promote, retest and status print what they did
- [PY-CLI-021](Tests-pytest#py-cli-021) schedule units needs a folder, then writes the units and the shell command there
- [PY-CLI-022](Tests-pytest#py-cli-022) schedule install, remove and show report on the Windows task
- [PY-CLI-023](Tests-pytest#py-cli-023) schedule install on Linux stops and points to the systemd units
- [PY-CLI-024](Tests-pytest#py-cli-024) store refuses a dataset it doesn't know
- [PY-CLI-026](Tests-pytest#py-cli-026) check v1 says which file to archive first
- [PY-CLI-028](Tests-pytest#py-cli-028) check v1-cpi reports missing years, the strict check and the earlier report-only years
- [PY-CLI-029](Tests-pytest#py-cli-029) check v3 prints each year and flags a large weights effect that has no explanation
- [PY-CLI-030](Tests-pytest#py-cli-030) check v6 passes when the largest difference is within rounding
- [PY-CLI-031](Tests-pytest#py-cli-031) check v4 fails on a Bruegel gap and reports KEPE without a verdict
- [PY-CLI-032](Tests-pytest#py-cli-032) check v5 prints each setting's gap for Bruegel and KEPE
- [PY-CLI-033](Tests-pytest#py-cli-033) check combos prints the identities and each option's effect, and fails on a broken identity
- [PY-CLI-034](Tests-pytest#py-cli-034) check seam and check prices print their reports
- [PY-CLI-035](Tests-pytest#py-cli-035) export writes the skeleton or the site's data and lists what it wrote
- [PY-CLI-038](Tests-pytest#py-cli-038) weights run builds every archived survey year unless years are given
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-CLI-040](Tests-pytest#py-cli-040) mapping build writes into the given folder and prints its report
- [PY-CLI-041](Tests-pytest#py-cli-041) check v2 fails on a strict year's difference, never on a report-only year's
- [PY-CLI-042](Tests-pytest#py-cli-042) check mapping prints both comparisons, each flag's verdict and the CPI report
- [PY-CLI-043](Tests-pytest#py-cli-043) check hospital prints each survey's hospital share and the change it makes
- [PY-CLI-045](Tests-pytest#py-cli-045) check tenure prints each survey's calibration and the change it makes
- [PY-CLI-046](Tests-pytest#py-cli-046) release decide prints whether a passing build would go live by itself, and why not
- [PY-CLI-047](Tests-pytest#py-cli-047) poll prints what the release-day poll saw, and fails only when the run it started failed
- [PY-CLI-048](Tests-pytest#py-cli-048) check figures says how many figures it recomputes and names each problem, failing on any
- [PY-CLI-049](Tests-pytest#py-cli-049) check v1-cpi fails when the store holds a month the check didn't reach
- [PY-CPIHIST-001](Tests-pytest#py-cpihist-001) the years argument takes ranges and single years

Integration:

- [PY-CLI-009](Tests-pytest#py-cli-009) import stores a file downloaded by hand, once
- [PY-CLI-010](Tests-pytest#py-cli-010) seed reports what it stored, and fails on a bad checksum
- [PY-CLI-011](Tests-pytest#py-cli-011) status shows the last runs, the next release days and the files waiting for backup
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-037](Tests-pytest#py-cli-037) seed as a dry run lists what it would store and stores nothing
- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale

</details>

## `traceconomics.config`

[src/traceconomics/config.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py)

User settings, read from a TOML file kept outside the repository.

The file holds local paths and an email address, so it is never committed.
`config.example.toml` in the repository root lists every field.

- `default_config_path()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L19)): Where the config file is by default: the user's config folder (APPDATA on Windows, XDG\_CONFIG\_HOME elsewhere). · tests: unit 2
- class `EmailConfig` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L29)): The mail server and addresses for reports; the password is never kept here.
- class `ReleaseConfig` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L42)): Building releases after the archive job (`traceconomics release`). · tests: unit 10, integration 38
- class `Config` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L67)): The settings for one machine: archive, fetching, schedule, email, store and release builds. · tests: unit 11, integration 43
- class `ConfigError` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L89)): The config file is missing, or a field is missing or invalid.
- `load(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L95)): Read the config from `path`, else the file named by the environment, else the default path. · tests: unit 41, integration 13
- `parse(raw, base_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/config.py#L115)): Build a `Config` from the TOML's contents; relative paths are taken from `base_dir`. · tests: unit 43, integration 13

**Tests:** 83 lines with code: run by unit tests 39, by integration tests only 0, imported only 44, no test 0.

<details><summary>Test cases that run it: unit 56, integration 56</summary>

Unit:

- [PY-CLI-002](Tests-pytest#py-cli-002) a missing config file stops the command with a usage error
- [PY-CLI-003](Tests-pytest#py-cli-003) the config file given on the command line is passed on to the steps a run starts
- [PY-CLI-004](Tests-pytest#py-cli-004) a run that finds another run's lock is skipped, not failed
- [PY-CLI-005](Tests-pytest#py-cli-005) a crash is reported through the alert channel and fails the run
- [PY-CLI-007](Tests-pytest#py-cli-007) archive prints the job's result and fails unless the run went well
- [PY-CLI-008](Tests-pytest#py-cli-008) fetch-history reads the years and the pause, and fails unless the fetch went well
- [PY-CLI-012](Tests-pytest#py-cli-012) status on a new archive says what isn't known yet
- [PY-CLI-013](Tests-pytest#py-cli-013) notify-test sends a test message through the configured channel
- [PY-CLI-014](Tests-pytest#py-cli-014) backup plan counts every file to send and lists the first fifty
- [PY-CLI-015](Tests-pytest#py-cli-015) backup sync prints its result and fails unless it sent the files or is switched off
- [PY-CLI-016](Tests-pytest#py-cli-016) analytics export for one day runs each feed and reports a feed's failure
- [PY-CLI-017](Tests-pytest#py-cli-017) analytics export without a day copies from the bookmark and saves the moved bookmark
- [PY-CLI-018](Tests-pytest#py-cli-018) release build prints the build's report and fails if the build failed
- [PY-CLI-019](Tests-pytest#py-cli-019) release promote and retest refuse to guess the build or the target
- [PY-CLI-020](Tests-pytest#py-cli-020) release promote, retest and status print what they did
- [PY-CLI-021](Tests-pytest#py-cli-021) schedule units needs a folder, then writes the units and the shell command there
- [PY-CLI-022](Tests-pytest#py-cli-022) schedule install, remove and show report on the Windows task
- [PY-CLI-023](Tests-pytest#py-cli-023) schedule install on Linux stops and points to the systemd units
- [PY-CLI-024](Tests-pytest#py-cli-024) store refuses a dataset it doesn't know
- [PY-CLI-026](Tests-pytest#py-cli-026) check v1 says which file to archive first
- [PY-CLI-028](Tests-pytest#py-cli-028) check v1-cpi reports missing years, the strict check and the earlier report-only years
- [PY-CLI-029](Tests-pytest#py-cli-029) check v3 prints each year and flags a large weights effect that has no explanation
- [PY-CLI-030](Tests-pytest#py-cli-030) check v6 passes when the largest difference is within rounding
- [PY-CLI-031](Tests-pytest#py-cli-031) check v4 fails on a Bruegel gap and reports KEPE without a verdict
- [PY-CLI-032](Tests-pytest#py-cli-032) check v5 prints each setting's gap for Bruegel and KEPE
- [PY-CLI-033](Tests-pytest#py-cli-033) check combos prints the identities and each option's effect, and fails on a broken identity
- [PY-CLI-034](Tests-pytest#py-cli-034) check seam and check prices print their reports
- [PY-CLI-035](Tests-pytest#py-cli-035) export writes the skeleton or the site's data and lists what it wrote
- [PY-CLI-038](Tests-pytest#py-cli-038) weights run builds every archived survey year unless years are given
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-CLI-040](Tests-pytest#py-cli-040) mapping build writes into the given folder and prints its report
- [PY-CLI-041](Tests-pytest#py-cli-041) check v2 fails on a strict year's difference, never on a report-only year's
- [PY-CLI-042](Tests-pytest#py-cli-042) check mapping prints both comparisons, each flag's verdict and the CPI report
- [PY-CLI-043](Tests-pytest#py-cli-043) check hospital prints each survey's hospital share and the change it makes
- [PY-CLI-045](Tests-pytest#py-cli-045) check tenure prints each survey's calibration and the change it makes
- [PY-CLI-046](Tests-pytest#py-cli-046) release decide prints whether a passing build would go live by itself, and why not
- [PY-CLI-047](Tests-pytest#py-cli-047) poll prints what the release-day poll saw, and fails only when the run it started failed
- [PY-CLI-048](Tests-pytest#py-cli-048) check figures says how many figures it recomputes and names each problem, failing on any
- [PY-CLI-049](Tests-pytest#py-cli-049) check v1-cpi fails when the store holds a month the check didn't reach
- [PY-CONF-001](Tests-pytest#py-conf-001) every setting in the file is read, with paths relative to the file
- [PY-CONF-002](Tests-pytest#py-conf-002) a settings file that can't work is refused with the reason
- [PY-CONF-003](Tests-pytest#py-conf-003) without a path, the settings file is the one TRACECONOMICS\_CONFIG names
- [PY-CONF-004](Tests-pytest#py-conf-004) the default settings file is in the platform's own config folder
- [PY-HBEAT-005](Tests-pytest#py-hbeat-005) the Linux timer runs the job daily at 13:00 Athens time inside the pinned image
- [PY-HBEAT-007](Tests-pytest#py-hbeat-007) the VM's shell command runs the same container as the timer
- [PY-HBEAT-008](Tests-pytest#py-hbeat-008) the units and the shell command run the configured image, else the pinned one
- [PY-HBEAT-010](Tests-pytest#py-hbeat-010) the release-day poll fires every 5 minutes from 12:00 to 12:55 Athens time, in the same image
- [PY-NOTIFY-001](Tests-pytest#py-notify-001) without email settings a report goes to the outbox
- [PY-NOTIFY-002](Tests-pytest#py-notify-002) the Windows scheduled task runs the archive job daily at 13:00, and catches up
- [PY-NOTIFY-003](Tests-pytest#py-notify-003) the example configuration parses
- [PY-NOTIFY-004](Tests-pytest#py-notify-004) a report is emailed over STARTTLS or SSL, as configured
- [PY-NOTIFY-005](Tests-pytest#py-notify-005) a report whose email fails is saved in the outbox with the reason
- [PY-NOTIFY-007](Tests-pytest#py-notify-007) two reports with the same subject in the same second get separate outbox files
- [PY-REL-019](Tests-pytest#py-rel-019) a promote to production needs the public address
- [PY-REL-020](Tests-pytest#py-rel-020) the public address is read from the configuration without a trailing slash
- [PY-SCHED-008](Tests-pytest#py-sched-008) the Windows task is installed, removed and shown with schtasks

Integration:

- [PY-CLI-009](Tests-pytest#py-cli-009) import stores a file downloaded by hand, once
- [PY-CLI-010](Tests-pytest#py-cli-010) seed reports what it stored, and fails on a bad checksum
- [PY-CLI-011](Tests-pytest#py-cli-011) status shows the last runs, the next release days and the files waiting for backup
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-CLI-037](Tests-pytest#py-cli-037) seed as a dry run lists what it would store and stores nothing
- [PY-CLI-044](Tests-pytest#py-cli-044) module5 run prints each check's count and writes the results
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale
- [PY-JOB-001](Tests-pytest#py-job-001) the first run is always due
- [PY-JOB-002](Tests-pytest#py-job-002) on a release day the run is due only from the run time
- [PY-JOB-003](Tests-pytest#py-job-003) a missed release day is caught up and reported as missed
- [PY-JOB-004](Tests-pytest#py-job-004) no run is due without a release since the last good run
- [PY-JOB-005](Tests-pytest#py-job-005) extra release dates in the configuration make a run due
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-015](Tests-pytest#py-job-015) a day with no run due still exports visit counts and backs them up
- [PY-JOB-016](Tests-pytest#py-job-016) a lost analytics bookmark is rebuilt from the archive
- [PY-JOB-017](Tests-pytest#py-job-017) a failing analytics export alerts only when days are running out
- [PY-JOB-018](Tests-pytest#py-job-018) each analytics feed has its own bookmark and alert
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.heartbeat`

[src/traceconomics/heartbeat.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/heartbeat.py)

After every run, report that it ran: a small JSON file uploaded to a fixed address.

A machine that dies can't send an alert, so something else has to notice the silence. Each run
(also a day with no release) uploads `heartbeat.json`; a separate daily check elsewhere reads it
and raises an alert when it is too old or reports a failure.

The address is a pre-authenticated upload URL for one object in private storage. It is a secret,
so it comes only from the environment. Without it, nothing is sent. The file holds no secrets:
run time, result and counts.

- `payload(record)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/heartbeat.py#L23)): The heartbeat's JSON body: the record's listed fields only, with failures as a count. · tests: unit 2
- `send(record, *, url, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/heartbeat.py#L31)): Upload the heartbeat. · tests: unit 3, integration 27

**Tests:** 23 lines with code: run by unit tests 14, by integration tests only 0, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 3, integration 27</summary>

Unit:

- [PY-HBEAT-001](Tests-pytest#py-hbeat-001) the heartbeat sends counts, not details
- [PY-HBEAT-002](Tests-pytest#py-hbeat-002) the heartbeat is off without an address
- [PY-HBEAT-009](Tests-pytest#py-hbeat-009) a heartbeat that can't be sent is reported as failed

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time

</details>

## `traceconomics.htmltext`

[src/traceconomics/htmltext.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py)

Small HTML readers built on the standard library.

Web pages change on every request (session IDs, scripts, timestamps), so
change detection works on what a reader sees: the visible text, or the list
of links. Tables are read as rows of cell text.

- `decode(data)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L16)): The bytes as text: UTF-8, else the Greek Windows code page with undecodable bytes replaced. · tests: unit 17, integration 37
- `read(data)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L78)): Parse a page once; the reader holds its visible text pieces, its links and its table rows. · tests: unit 13, integration 37
- `visible_text(data)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L86)): The page's visible text, one non-empty line per block, whitespace squashed. · tests: unit 3, integration 32
- `block_text(data, cls)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L144)): The visible text and link targets inside every element with the class ``cls``, in page order. · tests: unit 7, integration 2
- `links(data)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L159)): (href, link text) pairs in page order. · tests: unit 3, integration 37
- `table_rows(data)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L164)): Table rows as lists of (cell class, cell text). · tests: unit 7, integration 32

**Tests:** 115 lines with code: run by unit tests 91, by integration tests only 0, imported only 22, no test 2 (lines [20–21](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/htmltext.py#L20-L21)).

<details><summary>Test cases that run it: unit 18, integration 37</summary>

Unit:

- [PY-CAL-002](Tests-pytest#py-cal-002) the 2026 calendar PDF and the 2026 calendar page give the same release days
- [PY-CAL-008](Tests-pytest#py-cal-008) the calendar page's rows with an unreadable date are kept, not dropped
- [PY-CAL-009](Tests-pytest#py-cal-009) a calendar page that writes dates as 4/1/2024 is read
- [PY-CAL-010](Tests-pytest#py-cal-010) the page's past date formats are read, and anything else is unreadable
- [PY-CAL-011](Tests-pytest#py-cal-011) a calendar page with no readable date is refused
- [PY-CAL-012](Tests-pytest#py-cal-012) the yearly calendar PDFs are found on the page by their link text
- [PY-CPIHIST-002](Tests-pytest#py-cpihist-002) the year's table 07 is found on the archived month page
- [PY-PARSE-001](Tests-pytest#py-parse-001) document links on ELSTAT's CPI page
- [PY-PARSE-002](Tests-pytest#py-parse-002) release dates on ELSTAT's calendar
- [PY-PARSE-003](Tests-pytest#py-parse-003) rows of ELSTAT's microdata catalogue
- [PY-PARSE-007](Tests-pytest#py-parse-007) visible text skips scripts and the title
- [PY-TERMS-001](Tests-pytest#py-terms-001) a maintenance banner and a renamed menu label don't count as changed terms
- [PY-TERMS-002](Tests-pytest#py-terms-002) one changed word inside the terms is a change
- [PY-TERMS-003](Tests-pytest#py-terms-003) a new copy without the terms block is "missing", never compared as a whole page
- [PY-TERMS-004](Tests-pytest#py-terms-004) when only the old copy lacks the terms block, the verdict is "changed"
- [PY-TERMS-005](Tests-pytest#py-terms-005) a new link target inside the terms block is a change, even with the same words
- [PY-TERMS-006](Tests-pytest#py-terms-006) each watched page's saved copy has a terms block holding its terms
- [PY-TERMS-008](Tests-pytest#py-terms-008) block text keeps the marked elements' text and links, and nothing else

Integration:

- [PY-CPIHIST-004](Tests-pytest#py-cpihist-004) a past year's page and table are fetched in both languages, once
- [PY-CPIHIST-005](Tests-pytest#py-cpihist-005) a year without table 07 is a failure
- [PY-CPIHIST-006](Tests-pytest#py-cpihist-006) the right year's table 07 is stored and noted as checked
- [PY-CPIHIST-007](Tests-pytest#py-cpihist-007) a month page or table that can't be fetched is a failure, not a crash
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.job`

[src/traceconomics/job.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py)

The archive job: decide whether a run is due, run the sources, report.

The job is meant to be triggered every day (e.g. by Windows Task Scheduler)
and to do real work only when a release has happened since the last good
run: ELSTAT and Eurostat both publish at 12:00 Greek time, and the job runs
from 13:00. A day the computer was off is caught up at the next trigger and
reported as missed. A run with failures doesn't count as good, so the next
trigger tries again.

A release day must bring its release. Each topic (ELSTAT's CPI, Eurostat's
HICP, ...) keeps the last release day whose files arrived with new content
(`release_confirmed` in the state). A later release day of that topic is
awaited until they do: every run after it is due, and every run that brings
nothing for it raises an alert. Without this, a release published after the
13:00 run passed as a quiet "0 new" day and the site kept last month's data
until someone noticed.

- `load_state(root)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L50)): The job's state saved under the archive root, or an empty dict if there is none yet. · tests: unit 3, integration 36
- `save_state(root, state)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L58)): Write the job's state under the archive root, atomically (a temporary file, then a rename). · tests: unit 2, integration 34
- class `Locked` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L67)): Another run holds the lock.
- class `RunLock` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L73)): Stops two runs (say, a scheduled and a manual one) from writing at once. · tests: unit 31, integration 37
- class `Due` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L99)): Whether a run is due, the release days it covers, those missed on the day, and why.
- `all_release_dates(state, config)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L108)): Every known release day: those read from the calendars and those added in the config. · tests: unit 1, integration 27
- `awaited(state, through)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L122)): Per topic, its release days up to `through` whose files haven't arrived yet. · tests: integration 37
- `check_due(state, config, now, out_today)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L140)): Whether a run is due at `now` (timezone-aware, in the job's timezone). · tests: integration 39
- `confirm_releases(state, ctx, through, now, floor, early)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L166)): Confirm each topic's awaited release days if this run brought its files, else alert. · tests: integration 32
- `run(config, *, force, dry_run, now, out_today)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L198)): One archive run. · tests: integration 34
- `released_at(due, tz)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L306)): When the newest release day this run covers was released. · tests: integration 6
- `pollable(topic)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L329)): Whether the poll can tell that a topic's release is out (Eurostat's HICP, or an ELSTAT page it watches). · tests: integration 3
- `poll(config, *, now)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L334)): Run the job at once if today's release is already out, instead of waiting for the run time. · tests: integration 4
- `export_analytics(config, archive, state, now, feed)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L377)): Copy the finished days of one feed (visit or download counts) into the archive; alert if it falls behind. · tests: integration 36
- `render_report(config, now, due, force, stored, unchanged, ctx, to_back_up)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L444)): The text of a run's report: why it ran, alerts, failures, notes, files stored and files to back up. · tests: integration 33
- `fetch_history(config, years, *, pause_seconds, dry_run)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L470)): One-off: archive past years of ELSTAT's CPI table 07, slowly, and report like a run. · tests: integration 1
- `mark_backup_done(config)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L522)): Record now as the backup mark in the job's state, and return it as an ISO time. · tests: unit 1, integration 2

**Tests:** 287 lines with code: run by unit tests 27, by integration tests only 202, imported only 51, no test 7 (lines [133](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L133), [363–364](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L363-L364), [368](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L368), [466](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L466), [484–485](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/job.py#L484-L485)).

<details><summary>Test cases that run it: unit 33, integration 48</summary>

Unit:

- [PY-CLI-003](Tests-pytest#py-cli-003) the config file given on the command line is passed on to the steps a run starts
- [PY-CLI-004](Tests-pytest#py-cli-004) a run that finds another run's lock is skipped, not failed
- [PY-CLI-012](Tests-pytest#py-cli-012) status on a new archive says what isn't known yet
- [PY-CLI-017](Tests-pytest#py-cli-017) analytics export without a day copies from the bookmark and saves the moved bookmark
- [PY-CPIHIST-011](Tests-pytest#py-cpihist-011) a lock left behind by a run that died is taken over once it is stale
- [PY-REL-001](Tests-pytest#py-rel-001) a good release build keeps its files and reports the preview
- [PY-REL-002](Tests-pytest#py-rel-002) a failed step stops the release build and raises an alert
- [PY-REL-005](Tests-pytest#py-rel-005) a failed build can't be promoted
- [PY-REL-006](Tests-pytest#py-rel-006) pruning keeps the newest builds and the promoted one
- [PY-REL-009](Tests-pytest#py-rel-009) a promote to production deploys the build and checks it on the public address
- [PY-REL-010](Tests-pytest#py-rel-010) a promote to an unknown target is refused
- [PY-REL-011](Tests-pytest#py-rel-011) staging and production serve their own builds
- [PY-REL-013](Tests-pytest#py-rel-013) the browser tests run before the upload and again on the preview
- [PY-REL-014](Tests-pytest#py-rel-014) a build held back by its browser tests publishes nothing and keeps its files
- [PY-REL-015](Tests-pytest#py-rel-015) a retest runs the remaining steps on the build's own files
- [PY-REL-016](Tests-pytest#py-rel-016) a retest after the upload tests the version already uploaded
- [PY-REL-017](Tests-pytest#py-rel-017) a retest refuses what a retest can't fix
- [PY-REL-018](Tests-pytest#py-rel-018) a promote is confirmed when the target serves the build
- [PY-REL-019](Tests-pytest#py-rel-019) a promote to production needs the public address
- [PY-REL-022](Tests-pytest#py-rel-022) a browser-test failure email names the tests and the report
- [PY-REL-023](Tests-pytest#py-rel-023) a promoted good build uploads its own files and becomes the baseline
- [PY-REL-024](Tests-pytest#py-rel-024) a promote is refused while the target serves another build
- [PY-REL-025](Tests-pytest#py-rel-025) stale survey tables stop the build at its first step
- [PY-REL-026](Tests-pytest#py-rel-026) in shadow mode a data-only build's email says it would promote, and nothing is promoted
- [PY-REL-027](Tests-pytest#py-rel-027) with automatic promotes on, a data-only build goes to production and the email names the way back
- [PY-REL-028](Tests-pytest#py-rel-028) with automatic promotes on, any other build waits for the owner, and the email's subject says why
- [PY-REL-029](Tests-pytest#py-rel-029) when production doesn't serve the build its record names, the build holds
- [PY-REL-030](Tests-pytest#py-rel-030) an automatic promote whose upload fails raises an alert, and production is unchanged
- [PY-REL-032](Tests-pytest#py-rel-032) a build that goes live by itself records and reports its time from the publisher's release to ready and to live
- [PY-REL-033](Tests-pytest#py-rel-033) a release build promoted by hand records its time to live on production, not on staging
- [PY-REL-035](Tests-pytest#py-rel-035) a poll during a build: the second build is queued, and the running build starts it when it ends
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

Integration:

- [PY-CLI-011](Tests-pytest#py-cli-011) status shows the last runs, the next release days and the files waiting for backup
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-JOB-001](Tests-pytest#py-job-001) the first run is always due
- [PY-JOB-002](Tests-pytest#py-job-002) on a release day the run is due only from the run time
- [PY-JOB-003](Tests-pytest#py-job-003) a missed release day is caught up and reported as missed
- [PY-JOB-004](Tests-pytest#py-job-004) no run is due without a release since the last good run
- [PY-JOB-005](Tests-pytest#py-job-005) extra release dates in the configuration make a run due
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-015](Tests-pytest#py-job-015) a day with no run due still exports visit counts and backs them up
- [PY-JOB-016](Tests-pytest#py-job-016) a lost analytics bookmark is rebuilt from the archive
- [PY-JOB-017](Tests-pytest#py-job-017) a failing analytics export alerts only when days are running out
- [PY-JOB-018](Tests-pytest#py-job-018) each analytics feed has its own bookmark and alert
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-038](Tests-pytest#py-job-038) a release build's time to go live counts from 12:00 Greek time on the newest release day it covers
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.mapping_tables`

[src/traceconomics/mapping_tables.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/mapping_tables.py)

The versioned mapping tables (package data), read with the standard library.

The price pipeline needs them too (to bring the 2009-2010 CPI tables into COICOP 2018), and it
must run without the optional microdata dependencies. How the tables are built is in
`traceconomics.local.mapping`.

- `read(name)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/mapping_tables.py#L21)): One table's rows, with `share` as a float. · tests: unit 18, integration 1

**Tests:** 20 lines with code: run by unit tests 11, by integration tests only 0, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 18, integration 1</summary>

Unit:

- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-HOSP-002](Tests-pytest#py-hosp-002) the hospital spending is put back into each requested group's basket
- [PY-HOSP-003](Tests-pytest#py-hosp-003) the hospital check reports each survey's share and each group's change in rates
- [PY-HOSP-004](Tests-pytest#py-hosp-004) the gap's change leaves out a year that one of the four series lacks, instead of failing
- [PY-MAP-007](Tests-pytest#py-map-007) moving a survey to COICOP 2018 keeps each household's total and adds parents
- [PY-MAP-008](Tests-pytest#py-map-008) a code with no mapping is refused
- [PY-MAP-009](Tests-pytest#py-map-009) the package's mapping tables add up and chain
- [PY-MAP-011](Tests-pytest#py-map-011) each survey's own codes map to COICOP 2018 in one step
- [PY-MAP-013](Tests-pytest#py-map-013) all households' shares come with standard errors only when replicates are asked for
- [PY-MAP-014](Tests-pytest#py-map-014) the last year in the old codes, mapped, is compared with the next, and unexplained mapping effects fail it
- [PY-MAP-015](Tests-pytest#py-map-015) a code's usual yearly change is its median change over the 2016-2023 surveys
- [PY-MAP-016](Tests-pytest#py-map-016) ELSTAT's CPI weights are compared with our mapped shares of the survey one and two years before
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.migrate`

[src/traceconomics/migrate.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/migrate.py)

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

- `rewrite_config(text)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/migrate.py#L51)): The config text with the old project's names, paths and variables changed to the new ones. · tests: unit 2
- class `Plan` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/migrate.py#L59)): What a migration did or would do, step by step, and the problems that stopped a step.
- `run(dry_run, home, config_base, keyring_module, schtasks)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/migrate.py#L71)): Move a local setup from the old name to the new one, and return the plan. · tests: unit 8

**Tests:** 71 lines with code: run by unit tests 51, by integration tests only 0, imported only 20, no test 0.

<details><summary>Test cases that run it: unit 8</summary>

Unit:

- [PY-MIGRATE-001](Tests-pytest#py-migrate-001) a dry run changes nothing
- [PY-MIGRATE-002](Tests-pytest#py-migrate-002) the migration moves the folders, writes the config and copies the password
- [PY-MIGRATE-003](Tests-pytest#py-migrate-003) a target folder that already exists is a problem, not a merge
- [PY-MIGRATE-004](Tests-pytest#py-migrate-004) what is already in place under the new name is left as it is
- [PY-MIGRATE-005](Tests-pytest#py-migrate-005) without an old keyring password the plan says how to set the new one
- [PY-MIGRATE-006](Tests-pytest#py-migrate-006) without an old config or folders there is nothing to move
- [PY-MIGRATE-007](Tests-pytest#py-migrate-007) the config folder is the platform's own
- [PY-MIGRATE-008](Tests-pytest#py-migrate-008) the old Windows scheduled task is removed if there is one

</details>

## `traceconomics.notify`

[src/traceconomics/notify.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/notify.py)

One way to tell the maintainer something: email, or a file when email isn't set up.

The same function serves the laptop job and, later, a hosted scheduler; only
the settings differ. The SMTP password is never stored in the config file:
it comes from the TRACECONOMICS\_SMTP\_PASSWORD environment variable (for a hosted
scheduler's secrets) or from the operating system's credential store.

- `smtp_password(username)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/notify.py#L25)): The SMTP password from the environment, else from the system keyring; None if neither has one. · tests: unit 2
- `notify(config, subject, body)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/notify.py#L37)): Send a message. · tests: unit 6, integration 33

**Tests:** 57 lines with code: run by unit tests 42, by integration tests only 0, imported only 15, no test 0.

<details><summary>Test cases that run it: unit 7, integration 33</summary>

Unit:

- [PY-CLI-005](Tests-pytest#py-cli-005) a crash is reported through the alert channel and fails the run
- [PY-CLI-013](Tests-pytest#py-cli-013) notify-test sends a test message through the configured channel
- [PY-NOTIFY-001](Tests-pytest#py-notify-001) without email settings a report goes to the outbox
- [PY-NOTIFY-004](Tests-pytest#py-notify-004) a report is emailed over STARTTLS or SSL, as configured
- [PY-NOTIFY-005](Tests-pytest#py-notify-005) a report whose email fails is saved in the outbox with the reason
- [PY-NOTIFY-006](Tests-pytest#py-notify-006) the SMTP password comes from the environment first, then the credential store
- [PY-NOTIFY-007](Tests-pytest#py-notify-007) two reports with the same subject in the same second get separate outbox files

Integration:

- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
- [PY-JOB-011](Tests-pytest#py-job-011) a morning run doesn't cover that day's release
- [PY-JOB-012](Tests-pytest#py-job-012) marking the backup done leaves nothing stored since the mark
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-014](Tests-pytest#py-job-014) release builds are off by default
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-021](Tests-pytest#py-job-021) the daily run never asks AADE, so its CDN's refusal can't stop a release
- [PY-JOB-022](Tests-pytest#py-job-022) a change outside the terms block is stored and noted, without an alert
- [PY-JOB-023](Tests-pytest#py-job-023) a release day whose files haven't changed raises an alert and stays due
- [PY-JOB-024](Tests-pytest#py-job-024) the late release arriving the next day ends the wait; every document is read again
- [PY-JOB-025](Tests-pytest#py-job-025) a release day whose files arrive in time is confirmed, with no alert about it
- [PY-JOB-026](Tests-pytest#py-job-026) a changed publication page with unchanged documents doesn't count as the release
- [PY-JOB-027](Tests-pytest#py-job-027) Eurostat's HICP release days alert while the datasets' last data update stays the same
- [PY-JOB-028](Tests-pytest#py-job-028) a job state written before this rule counts every past release day as arrived
- [PY-JOB-029](Tests-pytest#py-job-029) a run with failures on a release day reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-031](Tests-pytest#py-job-031) Eurostat's HICP release is confirmed once its last data update moves and its files change
- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again
- [PY-JOB-039](Tests-pytest#py-job-039) the poll sends no request before 12:00, from the run time on, or on a day without a release
- [PY-JOB-040](Tests-pytest#py-job-040) a release on time: the poll sees a new document on the CPI page and runs the job at once
- [PY-JOB-041](Tests-pytest#py-job-041) a late release: the poll asks at most 12 times an hour, ignores a page change without a new document, and the 13:00 run still alerts
- [PY-JOB-042](Tests-pytest#py-job-042) Eurostat's HICP seen by the poll; ELSTAT's CPI, due the same day, isn't called late before the run time
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.quoted_figures`

[src/traceconomics/quoted_figures.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py)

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

`m1`: a module 1 rate series (`downloads/<setting>/m1_rates.parquet`; "default" is the default
setting's slug); `m5`: a consistency download (`downloads/<name>.csv`) with `source`. Then
`period` picks one value; `minus` (fields that differ) subtracts another series of the same
kind; `change_from` turns the value into a percent change from that period; `most` takes the
largest absolute value over every period (an "at most" sentence); `abs` compares the size only
("fell by 8%"); `peak` also requires the period to be the series' largest value. `largest_of`
(a list of such checks, without `figure`) takes the largest of their values: "up to 0.9 points
between rules" is the largest over every pair of rules.

- `written(figure)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L47)): The figure's number and its decimals, e.g. "−1.6 points" -&gt; (-1.6, 1). · tests: unit 6
- `rounded(value, decimals)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L57)): Rounded half up, as figures are written (Python's round() rounds half to even). · tests: unit 3
- class `Data` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L62)): The site's data files (the `data` folder an export writes), read as each check needs them. · tests: unit 2
  - `default()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L69)): The default setting's slug, read from the site's `settings.json` once. · tests: unit 2
  - `series(spec)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L76)): {period: value} of the series a spec names (its `period` aside). · tests: unit 2
- `value(data, spec)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L101)): The value a check computes, and the period it is for (None for a largest-over-periods). · tests: unit 2
- `check(data_dir, entries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L126)): Problems with the `past` figures the data can recompute; none: the text still reads true. · tests: unit 2
- `problems_in_list(entries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L151)): What's wrong with the allow-list itself. · tests: unit 3
- `sources(entries)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L175)): {entry id: the archived datasets its figures rest on} for figures the data can't recompute. · tests: unit 1
- `changed_sources(quoted, changed)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L188)): For each entry whose sources include a changed dataset: which one, as a hold reason. · tests: unit 10
- `load(allow_list)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L202)): The entries of the site's figures allow-list. · tests: unit 2

**Tests:** 124 lines with code: run by unit tests 97, by integration tests only 0, imported only 23, no test 4 (lines [98](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L98), [111](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L111), [132](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L132), [135](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/quoted_figures.py#L135)).

<details><summary>Test cases that run it: unit 18</summary>

Unit:

- [PY-CLI-048](Tests-pytest#py-cli-048) check figures says how many figures it recomputes and names each problem, failing on any
- [PY-DEC-001](Tests-pytest#py-dec-001) a build whose only change is a publisher's new file, within every limit, is promoted
- [PY-DEC-002](Tests-pytest#py-dec-002) each rule that fails holds the build, and says why
- [PY-DEC-007](Tests-pytest#py-dec-007) a build holds when a dataset a typed figure rests on changed, and only then
- [PY-QFIG-001](Tests-pytest#py-qfig-001) a figure's number and decimals are read as the English text writes it
- [PY-QFIG-002](Tests-pytest#py-qfig-002) a past figure passes while the data, rounded as written, give it, and fails once they don't
- [PY-QFIG-003](Tests-pytest#py-qfig-003) differences between settings, the largest over periods, percent changes and sizes are recomputed
- [PY-QFIG-004](Tests-pytest#py-qfig-004) a past entry must name, figure by figure, a data check or its datasets with a reason
- [PY-QFIG-005](Tests-pytest#py-qfig-005) every past figure in the site's allow-list has a data check or named datasets with a reason
- [PY-QFIG-006](Tests-pytest#py-qfig-006) a changed dataset names each entry whose figures rest on it, by name or by prefix
- [PY-QFIG-007](Tests-pytest#py-qfig-007) a recomputed value is rounded half away from zero, as the site writes figures, not half to even
- [PY-QFIG-008](Tests-pytest#py-qfig-008) each past figure's entry is listed with the archived datasets its checks name
- [PY-REL-026](Tests-pytest#py-rel-026) in shadow mode a data-only build's email says it would promote, and nothing is promoted
- [PY-REL-027](Tests-pytest#py-rel-027) with automatic promotes on, a data-only build goes to production and the email names the way back
- [PY-REL-028](Tests-pytest#py-rel-028) with automatic promotes on, any other build waits for the owner, and the email's subject says why
- [PY-REL-029](Tests-pytest#py-rel-029) when production doesn't serve the build its record names, the build holds
- [PY-REL-030](Tests-pytest#py-rel-030) an automatic promote whose upload fails raises an alert, and production is unchanged
- [PY-REL-032](Tests-pytest#py-rel-032) a build that goes live by itself records and reports its time from the publisher's release to ready and to live

</details>

## `traceconomics.release`

[src/traceconomics/release.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py)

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

- class `Step` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L73)): One command of a release build: its name, arguments, working folder and extra environment.
- `run_step(step, env, log)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L86)): Run a step with its output and errors written to the log file, and return its exit code. · tests: unit 1
- `steps(cfg, folder, build_id, ui)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L101)): `ui`: where the browser tests keep their reports and traces (default `<build>/ui`). · tests: unit 29
- `ui_failures(results)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L163)): The failed tests and outside errors in a Playwright results file, one line each. · tests: unit 7
- `ui_fingerprint(site)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L201)): The browser tests as they are: their files, their config, and the lock file that pins Playwright. · tests: unit 28
- `feeds_store(archive, results)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L249)): Which newly stored files feed the observation store (so a release is worth building). · tests: unit 1, integration 5
- `build(cfg, config_path, *, reason, runner, now, released)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L268)): Build, check and test a release. · tests: unit 28, integration 1
- `want(releases_dir, reason, released)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L350)): Queue a build for when the running one ends. · tests: unit 2, integration 1
- `take_wanted(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L363)): The queued build's reason and release time, removing the wish; None if none is queued. · tests: unit 29, integration 1
- `email_subject(record)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L390)): The email's subject: what happened, and whether the owner has to act. · tests: unit 28
- `decide_build(cfg, folder, record, *, fetch)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L409)): The decision for a passing build, against the build production serves (`release_decision`). · tests: unit 6
- `retest(cfg, build_id, config_path, *, runner, now)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L547)): Run a held-back build's browser tests again on the files it built. · tests: unit 4
- `changes(old, new)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L634)): What the default setting's annual rates gained or revised since the previous release. · tests: unit 25
- `duration(seconds)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L670)): Like "2 h 05 min" or "47 min": a release's time to go live, as the email gives it. · tests: unit 9
- `render(record)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L687)): The text of a release build's report: its steps, retests, changes and decision, or why it failed. · tests: unit 30
- `promoted(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L766)): What each target serves now: {target: {id, to, promoted, url}}. · tests: unit 30
- `baseline(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L776)): The build the next one is compared with. · tests: unit 29
- `promote(cfg, build_id, to, *, runner, fetch, sleep)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L788)): Make a good build live on `to`, then check that the target serves it (`confirm`). · tests: unit 19
- `confirm(url, expected, build_id, *, fetch, sleep, every, limit)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L846)): None once `url` serves the build's own `metadata.json` (byte for byte), else what was last seen. · tests: unit 15
- `status(releases_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L889)): Every build, newest first, with the targets it is on. · tests: unit 28
- `prune(releases_dir, keep)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L901)): Delete all but the newest `keep` builds. · tests: unit 29

**Tests:** 482 lines with code: run by unit tests 385, by integration tests only 0, imported only 80, no test 17 (lines [242](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L242), [287](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L287), [414](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L414), [426](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L426), [480–481](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L480-L481), [521](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L521), [562](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L562), [597–599](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L597-L599), [858](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L858), [868–869](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L868-L869), [875–877](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release.py#L875-L877)).

<details><summary>Test cases that run it: unit 40, integration 5</summary>

Unit:

- [PY-CLI-018](Tests-pytest#py-cli-018) release build prints the build's report and fails if the build failed
- [PY-CLI-020](Tests-pytest#py-cli-020) release promote, retest and status print what they did
- [PY-REL-001](Tests-pytest#py-rel-001) a good release build keeps its files and reports the preview
- [PY-REL-002](Tests-pytest#py-rel-002) a failed step stops the release build and raises an alert
- [PY-REL-003](Tests-pytest#py-rel-003) the upload is a preview version named from the configuration
- [PY-REL-004](Tests-pytest#py-rel-004) release builds turn on the visit-count beacon
- [PY-REL-005](Tests-pytest#py-rel-005) a failed build can't be promoted
- [PY-REL-006](Tests-pytest#py-rel-006) pruning keeps the newest builds and the promoted one
- [PY-REL-007](Tests-pytest#py-rel-007) the changes since the last release are counted
- [PY-REL-008](Tests-pytest#py-rel-008) only newly stored files that feed the store trigger a release
- [PY-REL-009](Tests-pytest#py-rel-009) a promote to production deploys the build and checks it on the public address
- [PY-REL-010](Tests-pytest#py-rel-010) a promote to an unknown target is refused
- [PY-REL-011](Tests-pytest#py-rel-011) staging and production serve their own builds
- [PY-REL-012](Tests-pytest#py-rel-012) a promote record from before targets reads as staging
- [PY-REL-013](Tests-pytest#py-rel-013) the browser tests run before the upload and again on the preview
- [PY-REL-014](Tests-pytest#py-rel-014) a build held back by its browser tests publishes nothing and keeps its files
- [PY-REL-015](Tests-pytest#py-rel-015) a retest runs the remaining steps on the build's own files
- [PY-REL-016](Tests-pytest#py-rel-016) a retest after the upload tests the version already uploaded
- [PY-REL-017](Tests-pytest#py-rel-017) a retest refuses what a retest can't fix
- [PY-REL-018](Tests-pytest#py-rel-018) a promote is confirmed when the target serves the build
- [PY-REL-019](Tests-pytest#py-rel-019) a promote to production needs the public address
- [PY-REL-021](Tests-pytest#py-rel-021) the failing browser tests are named from their results file
- [PY-REL-022](Tests-pytest#py-rel-022) a browser-test failure email names the tests and the report
- [PY-REL-023](Tests-pytest#py-rel-023) a promoted good build uploads its own files and becomes the baseline
- [PY-REL-024](Tests-pytest#py-rel-024) a promote is refused while the target serves another build
- [PY-REL-025](Tests-pytest#py-rel-025) stale survey tables stop the build at its first step
- [PY-REL-026](Tests-pytest#py-rel-026) in shadow mode a data-only build's email says it would promote, and nothing is promoted
- [PY-REL-027](Tests-pytest#py-rel-027) with automatic promotes on, a data-only build goes to production and the email names the way back
- [PY-REL-028](Tests-pytest#py-rel-028) with automatic promotes on, any other build waits for the owner, and the email's subject says why
- [PY-REL-029](Tests-pytest#py-rel-029) when production doesn't serve the build its record names, the build holds
- [PY-REL-030](Tests-pytest#py-rel-030) an automatic promote whose upload fails raises an alert, and production is unchanged
- [PY-REL-031](Tests-pytest#py-rel-031) the build production replaced is kept on disk, whatever the number of builds kept
- [PY-REL-032](Tests-pytest#py-rel-032) a build that goes live by itself records and reports its time from the publisher's release to ready and to live
- [PY-REL-033](Tests-pytest#py-rel-033) a release build promoted by hand records its time to live on production, not on staging
- [PY-REL-034](Tests-pytest#py-rel-034) a time from the release reads in minutes, with hours from the first hour on
- [PY-REL-035](Tests-pytest#py-rel-035) a poll during a build: the second build is queued, and the running build starts it when it ends
- [PY-REL-036](Tests-pytest#py-rel-036) several builds queued while one runs make one build, with every reason, timed from the earliest release
- [PY-REL-037](Tests-pytest#py-rel-037) a release step runs in its folder with its environment, its output and errors in its log
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

Integration:

- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost

</details>

## `traceconomics.release_decision`

[src/traceconomics/release_decision.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py)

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
- \*\*Something new.\*\* At least one publisher file is new; otherwise there is nothing to publish.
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

- class `Decision` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L63)): Whether a build is promoted or held, why, and the production build it was compared with. · tests: unit 6
  - `as_dict()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L70)): The decision as a plain dict. · tests: unit 6
- `store_inputs(store_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L75)): Every archived file the store has read: {archive dataset: [sha256, ...]}, sorted. · tests: unit 25
- `input_changes(old, new)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L86)): Files and datasets in one inputs record and not the other, as "dataset sha12" and names. · tests: unit 10
- `beyond_records(old_rows, new_rows)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L126)): Each new month in which a group's gap to all households goes beyond its published record. · tests: unit 8
- `beyond_records_in(old_rates, new_rates)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L158)): `beyond_records` for two module 1 rates files: production's (old) and this build's (new). · tests: unit 6
- `decide(*, production, commit, production_commit, inputs, production_inputs, changes, beyond, served_problem, quoted)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/release_decision.py#L163)): Promote, or hold with every reason that applies (see the module's docstring). · tests: unit 10

**Tests:** 107 lines with code: run by unit tests 78, by integration tests only 0, imported only 29, no test 0.

<details><summary>Test cases that run it: unit 31</summary>

Unit:

- [PY-DEC-001](Tests-pytest#py-dec-001) a build whose only change is a publisher's new file, within every limit, is promoted
- [PY-DEC-002](Tests-pytest#py-dec-002) each rule that fails holds the build, and says why
- [PY-DEC-003](Tests-pytest#py-dec-003) with no production build on record, the build holds
- [PY-DEC-004](Tests-pytest#py-dec-004) a new month beyond a group's record gap, or its record monthly move, is named; up to the record it isn't
- [PY-DEC-005](Tests-pytest#py-dec-005) a group that production never published is named, not compared with nothing
- [PY-DEC-006](Tests-pytest#py-dec-006) the inputs record lists every archived file the store has read, per dataset
- [PY-DEC-007](Tests-pytest#py-dec-007) a build holds when a dataset a typed figure rests on changed, and only then
- [PY-REL-001](Tests-pytest#py-rel-001) a good release build keeps its files and reports the preview
- [PY-REL-006](Tests-pytest#py-rel-006) pruning keeps the newest builds and the promoted one
- [PY-REL-009](Tests-pytest#py-rel-009) a promote to production deploys the build and checks it on the public address
- [PY-REL-010](Tests-pytest#py-rel-010) a promote to an unknown target is refused
- [PY-REL-011](Tests-pytest#py-rel-011) staging and production serve their own builds
- [PY-REL-013](Tests-pytest#py-rel-013) the browser tests run before the upload and again on the preview
- [PY-REL-015](Tests-pytest#py-rel-015) a retest runs the remaining steps on the build's own files
- [PY-REL-016](Tests-pytest#py-rel-016) a retest after the upload tests the version already uploaded
- [PY-REL-017](Tests-pytest#py-rel-017) a retest refuses what a retest can't fix
- [PY-REL-018](Tests-pytest#py-rel-018) a promote is confirmed when the target serves the build
- [PY-REL-019](Tests-pytest#py-rel-019) a promote to production needs the public address
- [PY-REL-022](Tests-pytest#py-rel-022) a browser-test failure email names the tests and the report
- [PY-REL-023](Tests-pytest#py-rel-023) a promoted good build uploads its own files and becomes the baseline
- [PY-REL-024](Tests-pytest#py-rel-024) a promote is refused while the target serves another build
- [PY-REL-026](Tests-pytest#py-rel-026) in shadow mode a data-only build's email says it would promote, and nothing is promoted
- [PY-REL-027](Tests-pytest#py-rel-027) with automatic promotes on, a data-only build goes to production and the email names the way back
- [PY-REL-028](Tests-pytest#py-rel-028) with automatic promotes on, any other build waits for the owner, and the email's subject says why
- [PY-REL-029](Tests-pytest#py-rel-029) when production doesn't serve the build its record names, the build holds
- [PY-REL-030](Tests-pytest#py-rel-030) an automatic promote whose upload fails raises an alert, and production is unchanged
- [PY-REL-032](Tests-pytest#py-rel-032) a build that goes live by itself records and reports its time from the publisher's release to ready and to live
- [PY-REL-033](Tests-pytest#py-rel-033) a release build promoted by hand records its time to live on production, not on staging
- [PY-REL-035](Tests-pytest#py-rel-035) a poll during a build: the second build is queued, and the running build starts it when it ends
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

</details>

## `traceconomics.schedule`

[src/traceconomics/schedule.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py)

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

- `task_xml(config, python)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L117)): The Windows Task Scheduler definition that runs the archive job daily at the configured time. · tests: unit 2
- `install(config)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L134)): Register the daily archive task with Windows Task Scheduler, replacing any old one; return its name. · tests: unit 2
- `remove()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L152)): Delete the archive task from Windows Task Scheduler. · tests: unit 1
- `show()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L157)): The archive task's details as Windows Task Scheduler lists them (or its error). · tests: unit 1
- `container_command(*, uid, gid, home, repo, venv, node, env_file, image, args)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L163)): `docker run` for one traceconomics command inside the pinned image, as the given user. · tests: unit 5
- `systemd_units(config, *, uid, gid, home, repo, venv, node, env_file, image)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L198)): The service and timer files, by file name. · tests: unit 5
- `shell_command(*, uid, gid, home, repo, venv, node, env_file, image)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L226)): A `traceconomics` command for the server's shell, in the same container as the timer's. · tests: unit 3
- `write_units(config, out, *, bin_dir, node, env_file)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/schedule.py#L245)): Write this machine's unit files into `out` and the `traceconomics` shell command into `bin_dir`. · tests: unit 2

**Tests:** 70 lines with code: run by unit tests 45, by integration tests only 0, imported only 25, no test 0.

<details><summary>Test cases that run it: unit 9</summary>

Unit:

- [PY-CLI-021](Tests-pytest#py-cli-021) schedule units needs a folder, then writes the units and the shell command there
- [PY-CLI-023](Tests-pytest#py-cli-023) schedule install on Linux stops and points to the systemd units
- [PY-HBEAT-005](Tests-pytest#py-hbeat-005) the Linux timer runs the job daily at 13:00 Athens time inside the pinned image
- [PY-HBEAT-007](Tests-pytest#py-hbeat-007) the VM's shell command runs the same container as the timer
- [PY-HBEAT-008](Tests-pytest#py-hbeat-008) the units and the shell command run the configured image, else the pinned one
- [PY-HBEAT-010](Tests-pytest#py-hbeat-010) the release-day poll fires every 5 minutes from 12:00 to 12:55 Athens time, in the same image
- [PY-NOTIFY-002](Tests-pytest#py-notify-002) the Windows scheduled task runs the archive job daily at 13:00, and catches up
- [PY-SCHED-008](Tests-pytest#py-sched-008) the Windows task is installed, removed and shown with schtasks
- [PY-SCHED-009](Tests-pytest#py-sched-009) without pythonw.exe the task runs the current interpreter

</details>

## `traceconomics.testresults`

[src/traceconomics/testresults.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py)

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

- `source_commit(repo)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L37)): The commit the code at `repo` is checked out at, read from `.git` itself. · tests: unit 23
- `environment()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L71)): Where the results come from: this machine's platform, real data and a release build. · tests: unit 4
- `send(*, build, commit, step, started, result, results, url, put, timeout)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L86)): Upload one step run's results. · tests: unit 20

**Tests:** 73 lines with code: run by unit tests 47, by integration tests only 0, imported only 18, no test 8 (lines [48](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L48), [68](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L68), [81–83](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L81-L83), [108](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L108), [125](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L125), [134](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/testresults.py#L134)).

<details><summary>Test cases that run it: unit 34</summary>

Unit:

- [PY-REL-001](Tests-pytest#py-rel-001) a good release build keeps its files and reports the preview
- [PY-REL-002](Tests-pytest#py-rel-002) a failed step stops the release build and raises an alert
- [PY-REL-005](Tests-pytest#py-rel-005) a failed build can't be promoted
- [PY-REL-006](Tests-pytest#py-rel-006) pruning keeps the newest builds and the promoted one
- [PY-REL-009](Tests-pytest#py-rel-009) a promote to production deploys the build and checks it on the public address
- [PY-REL-010](Tests-pytest#py-rel-010) a promote to an unknown target is refused
- [PY-REL-011](Tests-pytest#py-rel-011) staging and production serve their own builds
- [PY-REL-013](Tests-pytest#py-rel-013) the browser tests run before the upload and again on the preview
- [PY-REL-014](Tests-pytest#py-rel-014) a build held back by its browser tests publishes nothing and keeps its files
- [PY-REL-015](Tests-pytest#py-rel-015) a retest runs the remaining steps on the build's own files
- [PY-REL-016](Tests-pytest#py-rel-016) a retest after the upload tests the version already uploaded
- [PY-REL-017](Tests-pytest#py-rel-017) a retest refuses what a retest can't fix
- [PY-REL-018](Tests-pytest#py-rel-018) a promote is confirmed when the target serves the build
- [PY-REL-019](Tests-pytest#py-rel-019) a promote to production needs the public address
- [PY-REL-022](Tests-pytest#py-rel-022) a browser-test failure email names the tests and the report
- [PY-REL-023](Tests-pytest#py-rel-023) a promoted good build uploads its own files and becomes the baseline
- [PY-REL-024](Tests-pytest#py-rel-024) a promote is refused while the target serves another build
- [PY-REL-025](Tests-pytest#py-rel-025) stale survey tables stop the build at its first step
- [PY-REL-026](Tests-pytest#py-rel-026) in shadow mode a data-only build's email says it would promote, and nothing is promoted
- [PY-REL-027](Tests-pytest#py-rel-027) with automatic promotes on, a data-only build goes to production and the email names the way back
- [PY-REL-028](Tests-pytest#py-rel-028) with automatic promotes on, any other build waits for the owner, and the email's subject says why
- [PY-REL-029](Tests-pytest#py-rel-029) when production doesn't serve the build its record names, the build holds
- [PY-REL-030](Tests-pytest#py-rel-030) an automatic promote whose upload fails raises an alert, and production is unchanged
- [PY-REL-032](Tests-pytest#py-rel-032) a build that goes live by itself records and reports its time from the publisher's release to ready and to live
- [PY-REL-033](Tests-pytest#py-rel-033) a release build promoted by hand records its time to live on production, not on staging
- [PY-REL-035](Tests-pytest#py-rel-035) a poll during a build: the second build is queued, and the running build starts it when it ends
- [PY-TRES-001](Tests-pytest#py-tres-001) the build's commit is read from git's own files
- [PY-TRES-002](Tests-pytest#py-tres-002) a worktree checkout is followed to its repository
- [PY-TRES-003](Tests-pytest#py-tres-003) a browser step sends its results first and its meta file last
- [PY-TRES-004](Tests-pytest#py-tres-004) a promote check sends its meta file alone
- [PY-TRES-005](Tests-pytest#py-tres-005) sending is off without a link
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-008](Tests-pytest#py-tres-008) a folder with no repository has no commit
- [PY-TRES-009](Tests-pytest#py-tres-009) a failed send is returned, not raised, and never repeats the link's secret

</details>
