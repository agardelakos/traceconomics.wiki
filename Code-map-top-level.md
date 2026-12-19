# Code map: Top-level modules

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`5886451`](https://github.com/agardelakos/traceconomics/commit/5886451b01b9af33e930f09f1914bbefc1fb36de).

What the tests run comes from the coverage of commit [`5886451`](https://github.com/agardelakos/traceconomics/commit/5886451b01b9af33e930f09f1914bbefc1fb36de). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: Top-level modules](Code-top-level) · [`traceconomics`](#traceconomics) · [`traceconomics.__main__`](#traceconomics__main__) · [`traceconomics.analytics`](#traceconomicsanalytics) · [`traceconomics.backfill`](#traceconomicsbackfill) · [`traceconomics.backup`](#traceconomicsbackup) · [`traceconomics.catalog`](#traceconomicscatalog) · [`traceconomics.checks`](#traceconomicschecks) · [`traceconomics.cli`](#traceconomicscli) · [`traceconomics.config`](#traceconomicsconfig) · [`traceconomics.heartbeat`](#traceconomicsheartbeat) · [`traceconomics.htmltext`](#traceconomicshtmltext) · [`traceconomics.job`](#traceconomicsjob) · [`traceconomics.mapping_tables`](#traceconomicsmapping_tables) · [`traceconomics.migrate`](#traceconomicsmigrate) · [`traceconomics.notify`](#traceconomicsnotify) · [`traceconomics.quoted_figures`](#traceconomicsquoted_figures) · [`traceconomics.release`](#traceconomicsrelease) · [`traceconomics.release_decision`](#traceconomicsrelease_decision) · [`traceconomics.schedule`](#traceconomicsschedule) · [`traceconomics.surveys`](#traceconomicssurveys) · [`traceconomics.testresults`](#traceconomicstestresults) · [`traceconomics.unpack`](#traceconomicsunpack)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-top-level-dark.svg"><img src="code-map-top-level-light.svg" alt="Stacked bars: the lines of each module of top-level, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 1 |  |  | 100% |  |
| \_\_main\_\_.py | 2 |  |  |  | 100% |
| analytics.py | 118 | 19% | 39% | 39% | 3% |
| backfill.py | 218 |  | 79% | 21% |  |
| backup.py | 60 | 65% | 2% | 28% | 5% |
| catalog.py | 67 | 33% | 3% | 58% | 6% |
| checks.py | 14 | 57% |  | 43% |  |
| cli.py | 739 | 82% | 12% | 4% | 2% |
| config.py | 88 | 49% |  | 51% |  |
| heartbeat.py | 23 | 61% |  | 39% |  |
| htmltext.py | 115 | 79% |  | 19% | 2% |
| job.py | 385 | 12% | 69% | 17% | 2% |
| mapping\_tables.py | 21 | 52% |  | 48% |  |
| migrate.py | 71 | 72% |  | 28% |  |
| notify.py | 58 | 72% |  | 28% |  |
| quoted\_figures.py | 125 | 78% |  | 19% | 3% |
| release.py | 505 | 80% |  | 17% | 4% |
| release\_decision.py | 141 | 73% |  | 27% |  |
| schedule.py | 72 | 62% |  | 38% |  |
| surveys.py | 86 | 100% |  |  |  |
| testresults.py | 74 | 64% |  | 26% | 11% |
| unpack.py | 44 | 82% |  | 18% |  |

## `traceconomics`

[docs](Code-top-level#traceconomics) · [src/traceconomics/__init__.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/__init__.py)

**Tests:** 1 lines with code: run by unit tests 0, by integration tests only 0, imported only 1, no test 0.

## `traceconomics.__main__`

[docs](Code-top-level#traceconomics__main__) · [src/traceconomics/__main__.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/__main__.py)

**Tests:** 2 lines with code: run by unit tests 0, by integration tests only 0, imported only 0, no test 2 (lines [3](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/__main__.py#L3), [5](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/__main__.py#L5)).

## `traceconomics.analytics`

[docs](Code-top-level#traceconomicsanalytics) · [src/traceconomics/analytics.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/analytics.py)

- class `Feed`
- class `AnalyticsError`
- `default_post` · tests: integration 1
- `fetch_day` · tests: unit 2, integration 11
- `payload` · tests: integration 8
- `days_to_fetch` · tests: integration 10
- `export` · tests: integration 57
- `export_day` · tests: integration 2

**Tests:** 118 lines with code: run by unit tests 23, by integration tests only 46, imported only 46, no test 3 (lines [155](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/analytics.py#L155), [191–192](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/analytics.py#L191-L192)).

<details><summary>Test cases that run it: unit 2, integration 60</summary>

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
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.backfill`

[docs](Code-top-level#traceconomicsbackfill) · [src/traceconomics/backfill.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/backfill.py)

- `slug` · tests: integration 8
- `dataset_for_url` · tests: integration 8
- `import_file` · tests: integration 4
- `import_wayback` · tests: integration 2
- class `Candidate`
- class `SeedReport`
- `find_candidates` · tests: integration 8
- `seed` · tests: integration 8

**Tests:** 218 lines with code: run by unit tests 0, by integration tests only 172, imported only 46, no test 0.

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

[docs](Code-top-level#traceconomicsbackup) · [src/traceconomics/backup.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/backup.py)

- `plan` · tests: unit 2
- `sync` · tests: unit 1, integration 35

**Tests:** 60 lines with code: run by unit tests 39, by integration tests only 1, imported only 17, no test 3 (lines [74–76](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/backup.py#L74-L76)).

<details><summary>Test cases that run it: unit 2, integration 35</summary>

Unit:

- [PY-HBEAT-003](Tests-pytest#py-hbeat-003) the backup sends the archive, never microdata, and only what changed
- [PY-HBEAT-004](Tests-pytest#py-hbeat-004) the backup refuses microdata even if the filter misses it

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.catalog`

[docs](Code-top-level#traceconomicscatalog) · [src/traceconomics/catalog.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/catalog.py)

- class `CatalogError`
- class `DatasetSpec` · tests: unit 2, integration 31
  - `covers` · tests: unit 2, integration 31
  - `feeds` · tests: unit 1, integration 27
- `datasets` · tests: unit 1, integration 1
- `dataset` · tests: integration 9
- class `GeoMap` · tests: unit 9, integration 20
  - `is_aggregate` · tests: unit 9, integration 20
  - `is_known` · tests: unit 9, integration 20
- `geo` · tests: unit 1, integration 1

**Tests:** 67 lines with code: run by unit tests 22, by integration tests only 2, imported only 39, no test 4 (lines [85](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/catalog.py#L85), [87](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/catalog.py#L87), [96–97](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/catalog.py#L96-L97)).

<details><summary>Test cases that run it: unit 12, integration 38</summary>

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
- [PY-REL-038](Tests-pytest#py-rel-038) only a failed release input blocks the release build

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
- [PY-JOB-013](Tests-pytest#py-job-013) the heartbeat, backup and release build follow a run with new data
- [PY-JOB-019](Tests-pytest#py-job-019) a run with nothing new has no release and no backup
- [PY-JOB-020](Tests-pytest#py-job-020) a day with no run due still sends its heartbeat
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
- [PY-JOB-030](Tests-pytest#py-job-030) the run's line in runs.jsonl names the release build it starts
- [PY-JOB-043](Tests-pytest#py-job-043) the 13:00 run during a poll's build: its build is queued, not lost
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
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

[docs](Code-top-level#traceconomicschecks) · [src/traceconomics/checks.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/checks.py)

- class `FormatError`
- `require` · tests: unit 163, integration 103
- `require_not_none` · tests: unit 35, integration 26
- `examples` · tests: unit 20, integration 29

**Tests:** 14 lines with code: run by unit tests 8, by integration tests only 0, imported only 6, no test 0.

<details><summary>Test cases that run it: unit 165, integration 105</summary>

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
- [PY-FSUM-001](Tests-pytest#py-fsum-001) weighted sums equal plain Python adding the terms one by one, to the last bit
- [PY-FSUM-003](Tests-pytest#py-fsum-003) Subset sums add each subset's rows in row order, and an empty subset gives zeros
- [PY-FSUM-004](Tests-pytest#py-fsum-004) A value that isn't a finite number is refused, not summed
- [PY-FSUM-005](Tests-pytest#py-fsum-005) A total adds a column first to last, bit for bit, and is 0.0 for none
- [PY-FSUM-006](Tests-pytest#py-fsum-006) Row totals add each row's columns left to right, bit for bit
- [PY-FSUM-007](Tests-pytest#py-fsum-007) Group totals add each key's values in row order, keys in order of first appearance
- [PY-FSUM-008](Tests-pytest#py-fsum-008) Totals, row totals and group totals refuse a value that isn't a finite number
- [PY-GROUPS-006](Tests-pytest#py-groups-006) a household that can't be placed is left out of that grouping only
- [PY-GROUPS-008](Tests-pytest#py-groups-008) spending shares are plutocratic and add up
- [PY-GROUPS-009](Tests-pytest#py-groups-009) shares per group count the households that report spending
- [PY-GROUPS-011](Tests-pytest#py-groups-011) income bands include their top, after rounding to the euro
- [PY-GROUPS-012](Tests-pytest#py-groups-012) households are placed in size bands
- [PY-GROUPS-013](Tests-pytest#py-groups-013) a band whose household count differs fails
- [PY-GROUPS-014](Tests-pytest#py-groups-014) the uncovered share counts absent items whole and cut items in part
- [PY-GROUPS-015](Tests-pytest#py-groups-015) shares leave a household that can't be placed out of that grouping only
- [PY-GROUPS-017](Tests-pytest#py-groups-017) purchases leave out own production; imputed rent comes from all modes
- [PY-GROUPS-022](Tests-pytest#py-groups-022) the limits table rounds the midpoints to the euro
- [PY-GROUPS-024](Tests-pytest#py-groups-024) household types are a grouping, and households without persons are left out
- [PY-GROUPS-025](Tests-pytest#py-groups-025) the types table compares with ELSTAT's type
- [PY-GROUPS-026](Tests-pytest#py-groups-026) a wrong band figure fails that band only
- [PY-GROUPS-027](Tests-pytest#py-groups-027) ranking households instead of persons
- [PY-GROUPS-028](Tests-pytest#py-groups-028) the types table stops when far from ELSTAT's type
- [PY-GROUPS-029](Tests-pytest#py-groups-029) in 2023, ELSTAT's type is marked unusable, not compared
- [PY-GROUPS-030](Tests-pytest#py-groups-030) every household lies between its fifth's income limits
- [PY-GROUPS-031](Tests-pytest#py-groups-031) the rent table gives rent paid in euros a year, by tenure and for all households
- [PY-HBS-001](Tests-pytest#py-hbs-001) HBS table 1.03 in the old layout (2018)
- [PY-HBS-002](Tests-pytest#py-hbs-002) HBS table 1.03 in the new layout (2024)
- [PY-HBS-003](Tests-pytest#py-hbs-003) the year asked for must match the table's own year
- [PY-HBS-004](Tests-pytest#py-hbs-004) the V2 comparison excuses what a known missing item explains
- [PY-HBS-005](Tests-pytest#py-hbs-005) the V2 comparison excuses a missing item only in the years it is listed for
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
- [PY-MAP-010](Tests-pytest#py-map-010) exposure counts only what a split decided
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
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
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
- [PY-REQ-001](Tests-pytest#py-req-001) require\_not\_none hands back every value that isn't None, falsy ones too
- [PY-REQ-002](Tests-pytest#py-req-002) require\_not\_none raises FormatError with the message given, on None
- [PY-REQ-003](Tests-pytest#py-req-003) require\_not\_none fails where require(value is not None) fails, the same way
- [PY-SUMORDER-001](Tests-pytest#py-sumorder-001) A household's total spending adds its finest codes left to right, in sorted code order
- [PY-SUMORDER-002](Tests-pytest#py-sumorder-002) A parent code's spending adds its subclasses left to right, in sorted code order
- [PY-SUMORDER-003](Tests-pytest#py-sumorder-003) The spending check adds weights and weighted spending household by household, first to last
- [PY-SUMORDER-004](Tests-pytest#py-sumorder-004) EU-SILC's people are added per household in the file's row order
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
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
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
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs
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
- [PY-SITEDATA-009](Tests-pytest#py-sitedata-009) each data state's income limits take the income panel's branch the state is for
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

[docs](Code-top-level#traceconomicscli) · [src/traceconomics/cli.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py)

- `main` · tests: unit 49, integration 13

**Tests:** 739 lines with code: run by unit tests 603, by integration tests only 87, imported only 31, no test 18 (lines [436–438](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L436-L438), [440–448](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L440-L448), [529](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L529), [628](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L628), [637–638](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L637-L638), [701](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L701), [822](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/cli.py#L822)).

<details><summary>Test cases that run it: unit 50, integration 13</summary>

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
- [PY-CLI-053](Tests-pytest#py-cli-053) weights run and silc run refuse to start while another run holds the job's lock
- [PY-CLI-054](Tests-pytest#py-cli-054) weights run refuses to start while a release build runs
- [PY-CLI-055](Tests-pytest#py-cli-055) weights run and silc run hold the job's lock, under their own name, while they work
- [PY-CLI-056](Tests-pytest#py-cli-056) a run that waited for the lock, gave up and alerted fails; a plain skip passes
- [PY-CLI-057](Tests-pytest#py-cli-057) status counts release days in the job's time zone, not the machine's
- [PY-CLI-058](Tests-pytest#py-cli-058) check v6 reports a failure, not a crash, when no contribution was compared
- [PY-CLI-059](Tests-pytest#py-cli-059) check v4 reports a failure, not a crash, for a quintile with no month compared
- [PY-CPIHIST-001](Tests-pytest#py-cpihist-001) the years argument takes ranges and single years
- [PY-SURVEYS-011](Tests-pytest#py-surveys-011) `surveys run --silc --years 2023-2024 --build` passes its options to the run and returns its code

Integration:

- [PY-CLI-009](Tests-pytest#py-cli-009) import stores a file downloaded by hand, once
- [PY-CLI-010](Tests-pytest#py-cli-010) seed reports what it stored, and fails on a bad checksum
- [PY-CLI-011](Tests-pytest#py-cli-011) status shows the last runs, the next release days and the files waiting for backup
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-037](Tests-pytest#py-cli-037) seed as a dry run lists what it would store and stores nothing
- [PY-CLI-044](Tests-pytest#py-cli-044) consistency run prints each check's count and writes the results
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale

</details>

## `traceconomics.config`

[docs](Code-top-level#traceconomicsconfig) · [src/traceconomics/config.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/config.py)

- `default_config_path` · tests: unit 2
- class `EmailConfig`
- class `ReleaseConfig` · tests: unit 10, integration 48
- class `Config` · tests: unit 11, integration 58
- class `ConfigError`
- `load` · tests: unit 59, integration 13
- `parse` · tests: unit 61, integration 13

**Tests:** 88 lines with code: run by unit tests 43, by integration tests only 0, imported only 45, no test 0.

<details><summary>Test cases that run it: unit 74, integration 71</summary>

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
- [PY-CLI-053](Tests-pytest#py-cli-053) weights run and silc run refuse to start while another run holds the job's lock
- [PY-CLI-054](Tests-pytest#py-cli-054) weights run refuses to start while a release build runs
- [PY-CLI-055](Tests-pytest#py-cli-055) weights run and silc run hold the job's lock, under their own name, while they work
- [PY-CLI-056](Tests-pytest#py-cli-056) a run that waited for the lock, gave up and alerted fails; a plain skip passes
- [PY-CLI-057](Tests-pytest#py-cli-057) status counts release days in the job's time zone, not the machine's
- [PY-CLI-058](Tests-pytest#py-cli-058) check v6 reports a failure, not a crash, when no contribution was compared
- [PY-CLI-059](Tests-pytest#py-cli-059) check v4 reports a failure, not a crash, for a quintile with no month compared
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
- [PY-SURVEYS-001](Tests-pytest#py-surveys-001) with --silc and --build, the steps run in order and the build's own report is the only message
- [PY-SURVEYS-002](Tests-pytest#py-surveys-002) without --build, a passing run sends one summary and starts no build
- [PY-SURVEYS-003](Tests-pytest#py-surveys-003) a step that raises stops the chain, sends one alert naming the step, and frees the job's lock
- [PY-SURVEYS-004](Tests-pytest#py-surveys-004) check inputs finding stale tables sends one alert listing them and starts no build
- [PY-SURVEYS-005](Tests-pytest#py-surveys-005) a build that raises before its own report sends one alert
- [PY-SURVEYS-006](Tests-pytest#py-surveys-006) a build that fails, or is queued behind another, sends its own report: the run adds none
- [PY-SURVEYS-007](Tests-pytest#py-surveys-007) the job's lock is held, named "surveys run", from silc run to check inputs, and free for the build
- [PY-SURVEYS-008](Tests-pytest#py-surveys-008) beside another run holding the job's lock, it refuses, alerts and runs nothing
- [PY-SURVEYS-009](Tests-pytest#py-surveys-009) while a release build runs, it refuses, alerts, runs nothing and takes no lock
- [PY-SURVEYS-010](Tests-pytest#py-surveys-010) --build where the config sets up no release is refused with an alert, before anything runs
- [PY-SURVEYS-011](Tests-pytest#py-surveys-011) `surveys run --silc --years 2023-2024 --build` passes its options to the run and returns its code

Integration:

- [PY-CLI-009](Tests-pytest#py-cli-009) import stores a file downloaded by hand, once
- [PY-CLI-010](Tests-pytest#py-cli-010) seed reports what it stored, and fails on a bad checksum
- [PY-CLI-011](Tests-pytest#py-cli-011) status shows the last runs, the next release days and the files waiting for backup
- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-037](Tests-pytest#py-cli-037) seed as a dry run lists what it would store and stores nothing
- [PY-CLI-044](Tests-pytest#py-cli-044) consistency run prints each check's count and writes the results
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
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-046](Tests-pytest#py-job-046) a due run gives up after waiting the whole wait for a survey run, alerts and stores nothing
- [PY-JOB-047](Tests-pytest#py-job-047) a due run that finds another archive run holding the lock skips at once, without waiting or alerting
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.heartbeat`

[docs](Code-top-level#traceconomicsheartbeat) · [src/traceconomics/heartbeat.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/heartbeat.py)

- `payload` · tests: unit 2
- `send` · tests: unit 3, integration 35

**Tests:** 23 lines with code: run by unit tests 14, by integration tests only 0, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 3, integration 35</summary>

Unit:

- [PY-HBEAT-001](Tests-pytest#py-hbeat-001) the heartbeat sends counts, not details
- [PY-HBEAT-002](Tests-pytest#py-hbeat-002) the heartbeat is off without an address
- [PY-HBEAT-009](Tests-pytest#py-hbeat-009) a heartbeat that can't be sent is reported as failed

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.htmltext`

[docs](Code-top-level#traceconomicshtmltext) · [src/traceconomics/htmltext.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/htmltext.py)

- `decode` · tests: unit 17, integration 50
- `read` · tests: unit 13, integration 50
- `visible_text` · tests: unit 3, integration 45
- `block_text` · tests: unit 7, integration 2
- `links` · tests: unit 3, integration 50
- `table_rows` · tests: unit 7, integration 45

**Tests:** 115 lines with code: run by unit tests 91, by integration tests only 0, imported only 22, no test 2 (lines [20–21](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/htmltext.py#L20-L21)).

<details><summary>Test cases that run it: unit 18, integration 50</summary>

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
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.job`

[docs](Code-top-level#traceconomicsjob) · [src/traceconomics/job.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py)

- `load_state` · tests: unit 4, integration 51
- `save_state` · tests: unit 3, integration 47
- class `Locked` · tests: unit 5, integration 4
- `lock_holder` · tests: unit 44, integration 53
- class `RunLock` · tests: unit 44, integration 53
- class `Due`
- `all_release_dates` · tests: unit 2, integration 37
- `awaited` · tests: integration 50
- `check_due` · tests: integration 54
- `confirm_releases` · tests: integration 45
- `run` · tests: integration 49
- `released_at` · tests: integration 11
- `pollable` · tests: integration 4
- `poll` · tests: integration 5
- `export_analytics` · tests: integration 49
- `render_report` · tests: integration 46
- `fetch_history` · tests: integration 1
- `mark_backup_done` · tests: unit 1, integration 2

**Tests:** 385 lines with code: run by unit tests 48, by integration tests only 264, imported only 65, no test 8 (lines [124](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L124), [230](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L230), [555–556](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L555-L556), [560](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L560), [674](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L674), [692–693](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/job.py#L692-L693)).

<details><summary>Test cases that run it: unit 48, integration 64</summary>

Unit:

- [PY-CLI-003](Tests-pytest#py-cli-003) the config file given on the command line is passed on to the steps a run starts
- [PY-CLI-004](Tests-pytest#py-cli-004) a run that finds another run's lock is skipped, not failed
- [PY-CLI-012](Tests-pytest#py-cli-012) status on a new archive says what isn't known yet
- [PY-CLI-017](Tests-pytest#py-cli-017) analytics export without a day copies from the bookmark and saves the moved bookmark
- [PY-CLI-038](Tests-pytest#py-cli-038) weights run builds every archived survey year unless years are given
- [PY-CLI-053](Tests-pytest#py-cli-053) weights run and silc run refuse to start while another run holds the job's lock
- [PY-CLI-054](Tests-pytest#py-cli-054) weights run refuses to start while a release build runs
- [PY-CLI-055](Tests-pytest#py-cli-055) weights run and silc run hold the job's lock, under their own name, while they work
- [PY-CLI-056](Tests-pytest#py-cli-056) a run that waited for the lock, gave up and alerted fails; a plain skip passes
- [PY-CLI-057](Tests-pytest#py-cli-057) status counts release days in the job's time zone, not the machine's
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
- [PY-SURVEYS-001](Tests-pytest#py-surveys-001) with --silc and --build, the steps run in order and the build's own report is the only message
- [PY-SURVEYS-002](Tests-pytest#py-surveys-002) without --build, a passing run sends one summary and starts no build
- [PY-SURVEYS-003](Tests-pytest#py-surveys-003) a step that raises stops the chain, sends one alert naming the step, and frees the job's lock
- [PY-SURVEYS-004](Tests-pytest#py-surveys-004) check inputs finding stale tables sends one alert listing them and starts no build
- [PY-SURVEYS-005](Tests-pytest#py-surveys-005) a build that raises before its own report sends one alert
- [PY-SURVEYS-006](Tests-pytest#py-surveys-006) a build that fails, or is queued behind another, sends its own report: the run adds none
- [PY-SURVEYS-007](Tests-pytest#py-surveys-007) the job's lock is held, named "surveys run", from silc run to check inputs, and free for the build
- [PY-SURVEYS-008](Tests-pytest#py-surveys-008) beside another run holding the job's lock, it refuses, alerts and runs nothing
- [PY-SURVEYS-009](Tests-pytest#py-surveys-009) while a release build runs, it refuses, alerts, runs nothing and takes no lock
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
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-044](Tests-pytest#py-job-044) the job's lock names what holds it; a lock from before holders were named, or a stale one, reads as such
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-046](Tests-pytest#py-job-046) a due run gives up after waiting the whole wait for a survey run, alerts and stores nothing
- [PY-JOB-047](Tests-pytest#py-job-047) a due run that finds another archive run holding the lock skips at once, without waiting or alerting
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.mapping_tables`

[docs](Code-top-level#traceconomicsmapping_tables) · [src/traceconomics/mapping_tables.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/mapping_tables.py)

- `read` · tests: unit 20, integration 1

**Tests:** 21 lines with code: run by unit tests 11, by integration tests only 0, imported only 10, no test 0.

<details><summary>Test cases that run it: unit 20, integration 1</summary>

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
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018

Integration:

- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys

</details>

## `traceconomics.migrate`

[docs](Code-top-level#traceconomicsmigrate) · [src/traceconomics/migrate.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/migrate.py)

- `rewrite_config` · tests: unit 2
- class `Plan`
- `run` · tests: unit 8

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

[docs](Code-top-level#traceconomicsnotify) · [src/traceconomics/notify.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/notify.py)

- `smtp_password` · tests: unit 2
- `notify` · tests: unit 13, integration 47

**Tests:** 58 lines with code: run by unit tests 42, by integration tests only 0, imported only 16, no test 0.

<details><summary>Test cases that run it: unit 14, integration 47</summary>

Unit:

- [PY-CLI-005](Tests-pytest#py-cli-005) a crash is reported through the alert channel and fails the run
- [PY-CLI-013](Tests-pytest#py-cli-013) notify-test sends a test message through the configured channel
- [PY-NOTIFY-001](Tests-pytest#py-notify-001) without email settings a report goes to the outbox
- [PY-NOTIFY-004](Tests-pytest#py-notify-004) a report is emailed over STARTTLS or SSL, as configured
- [PY-NOTIFY-005](Tests-pytest#py-notify-005) a report whose email fails is saved in the outbox with the reason
- [PY-NOTIFY-006](Tests-pytest#py-notify-006) the SMTP password comes from the environment first, then the credential store
- [PY-NOTIFY-007](Tests-pytest#py-notify-007) two reports with the same subject in the same second get separate outbox files
- [PY-SURVEYS-002](Tests-pytest#py-surveys-002) without --build, a passing run sends one summary and starts no build
- [PY-SURVEYS-003](Tests-pytest#py-surveys-003) a step that raises stops the chain, sends one alert naming the step, and frees the job's lock
- [PY-SURVEYS-004](Tests-pytest#py-surveys-004) check inputs finding stale tables sends one alert listing them and starts no build
- [PY-SURVEYS-005](Tests-pytest#py-surveys-005) a build that raises before its own report sends one alert
- [PY-SURVEYS-008](Tests-pytest#py-surveys-008) beside another run holding the job's lock, it refuses, alerts and runs nothing
- [PY-SURVEYS-009](Tests-pytest#py-surveys-009) while a release build runs, it refuses, alerts, runs nothing and takes no lock
- [PY-SURVEYS-010](Tests-pytest#py-surveys-010) --build where the config sets up no release is refused with an alert, before anything runs

Integration:

- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-046](Tests-pytest#py-job-046) a due run gives up after waiting the whole wait for a survey run, alerts and stores nothing
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.quoted_figures`

[docs](Code-top-level#traceconomicsquoted_figures) · [src/traceconomics/quoted_figures.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/quoted_figures.py)

- `written` · tests: unit 6
- `rounded` · tests: unit 3
- class `Data` · tests: unit 2
  - `default` · tests: unit 2
  - `series` · tests: unit 2
- `value` · tests: unit 2
- `check` · tests: unit 2
- `problems_in_list` · tests: unit 3
- `sources` · tests: unit 1
- `changed_sources` · tests: unit 13
- `load` · tests: unit 2

**Tests:** 125 lines with code: run by unit tests 97, by integration tests only 0, imported only 24, no test 4 (lines [99](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/quoted_figures.py#L99), [112](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/quoted_figures.py#L112), [133](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/quoted_figures.py#L133), [136](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/quoted_figures.py#L136)).

<details><summary>Test cases that run it: unit 21</summary>

Unit:

- [PY-CLI-048](Tests-pytest#py-cli-048) check figures says how many figures it recomputes and names each problem, failing on any
- [PY-DEC-001](Tests-pytest#py-dec-001) a build whose only change is a publisher's new file, within every limit, is promoted
- [PY-DEC-002](Tests-pytest#py-dec-002) each rule that fails holds the build, and says why
- [PY-DEC-007](Tests-pytest#py-dec-007) a build holds when a dataset a typed figure rests on changed, and only then
- [PY-DEC-008](Tests-pytest#py-dec-008) a build whose site data equal production's holds, but only with the same code
- [PY-DEC-011](Tests-pytest#py-dec-011) a new bands file holds only when production's rows changed or couldn't be compared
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
- [PY-REL-039](Tests-pytest#py-rel-039) the decision compares the two builds' site data and their newest bands files from the archive

</details>

## `traceconomics.release`

[docs](Code-top-level#traceconomicsrelease) · [src/traceconomics/release.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py)

- class `Step`
- `run_step` · tests: unit 1
- `steps` · tests: unit 29
- `ui_failures` · tests: unit 7
- `ui_fingerprint` · tests: unit 28
- `feeds_store` · tests: unit 1, integration 10
- `blocking` · tests: unit 1, integration 45
- `build` · tests: unit 28, integration 2
- `want` · tests: unit 2, integration 2
- `take_wanted` · tests: unit 29, integration 2
- `email_subject` · tests: unit 28
- `decide_build` · tests: unit 7
- `retest` · tests: unit 4
- `changes` · tests: unit 25
- `duration` · tests: unit 9
- `render` · tests: unit 30
- `promoted` · tests: unit 31
- `baseline` · tests: unit 29
- `promote` · tests: unit 19
- `confirm` · tests: unit 16
- `status` · tests: unit 28
- `prune` · tests: unit 29

**Tests:** 505 lines with code: run by unit tests 403, by integration tests only 0, imported only 84, no test 18 (lines [244](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L244), [311](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L311), [439](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L439), [451](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L451), [499](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L499), [527–528](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L527-L528), [569](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L569), [610](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L610), [645–647](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L645-L647), [915](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L915), [925–926](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L925-L926), [932–934](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release.py#L932-L934)).

<details><summary>Test cases that run it: unit 42, integration 45</summary>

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
- [PY-REL-038](Tests-pytest#py-rel-038) only a failed release input blocks the release build
- [PY-REL-039](Tests-pytest#py-rel-039) the decision compares the two builds' site data and their newest bands files from the archive
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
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
- [PY-JOB-029](Tests-pytest#py-job-029) a run where a release input failed reports the failure, not a late release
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
- [PY-JOB-045](Tests-pytest#py-job-045) a due run that finds a weights run holding the lock waits for it, then runs
- [PY-JOB-048](Tests-pytest#py-job-048) a failed source that feeds no release input leaves the run good, and the build goes ahead
- [PY-JOB-049](Tests-pytest#py-job-049) a terms page failing on a release day doesn't hide that the release is late
- [PY-JOB-051](Tests-pytest#py-job-051) with the daily check off, a day with no run due sends no request to a publisher
- [PY-JOB-052](Tests-pytest#py-job-052) a daily check that finds nothing changed reads every release input, sends no email and starts no build
- [PY-JOB-053](Tests-pytest#py-job-053) a file corrected in place between release days is archived the next day, and its build starts
- [PY-JOB-054](Tests-pytest#py-job-054) the daily check reads the survey's page once a week, the CPI's every day
- [PY-JOB-055](Tests-pytest#py-job-055) a new document the check archives the day before its release day counts as that release
- [PY-JOB-056](Tests-pytest#py-job-056) a file corrected in place the day before a release day doesn't count as that release
- [PY-JOB-057](Tests-pytest#py-job-057) a release input failing in the daily check sends an alert, starts no build and is tried again the next day
- [PY-JOB-058](Tests-pytest#py-job-058) a build the daily check calls for while another build runs is queued, not lost
- [PY-JOB-059](Tests-pytest#py-job-059) a dry run on a day with no run due lists the daily check's requests and sends none
- [PY-JOB-060](Tests-pytest#py-job-060) a due run that finds a surveys run holding the lock waits for it, then runs

</details>

## `traceconomics.release_decision`

[docs](Code-top-level#traceconomicsrelease_decision) · [src/traceconomics/release_decision.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/release_decision.py)

- class `Decision` · tests: unit 6
  - `as_dict` · tests: unit 6
- `store_inputs` · tests: unit 25
- `input_changes` · tests: unit 13
- `site_data` · tests: unit 8
- `bands_lost` · tests: unit 2
- `beyond_records` · tests: unit 8
- `beyond_records_in` · tests: unit 6
- `decide` · tests: unit 13

**Tests:** 141 lines with code: run by unit tests 103, by integration tests only 0, imported only 38, no test 0.

<details><summary>Test cases that run it: unit 36</summary>

Unit:

- [PY-DEC-001](Tests-pytest#py-dec-001) a build whose only change is a publisher's new file, within every limit, is promoted
- [PY-DEC-002](Tests-pytest#py-dec-002) each rule that fails holds the build, and says why
- [PY-DEC-003](Tests-pytest#py-dec-003) with no production build on record, the build holds
- [PY-DEC-004](Tests-pytest#py-dec-004) a new month beyond a group's record gap, or its record monthly move, is named; up to the record it isn't
- [PY-DEC-005](Tests-pytest#py-dec-005) a group that production never published is named, not compared with nothing
- [PY-DEC-006](Tests-pytest#py-dec-006) the inputs record lists every archived file the store has read, per dataset
- [PY-DEC-007](Tests-pytest#py-dec-007) a build holds when a dataset a typed figure rests on changed, and only then
- [PY-DEC-008](Tests-pytest#py-dec-008) a build whose site data equal production's holds, but only with the same code
- [PY-DEC-009](Tests-pytest#py-dec-009) the site data compare equal when only the build time, the input list or the checksums differ
- [PY-DEC-010](Tests-pytest#py-dec-010) production's bands rows must all be in the build's bands, unchanged
- [PY-DEC-011](Tests-pytest#py-dec-011) a new bands file holds only when production's rows changed or couldn't be compared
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
- [PY-REL-039](Tests-pytest#py-rel-039) the decision compares the two builds' site data and their newest bands files from the archive
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

</details>

## `traceconomics.schedule`

[docs](Code-top-level#traceconomicsschedule) · [src/traceconomics/schedule.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/schedule.py)

- `task_xml` · tests: unit 2
- `install` · tests: unit 2
- `remove` · tests: unit 1
- `show` · tests: unit 1
- `container_command` · tests: unit 5
- `systemd_units` · tests: unit 5
- `shell_command` · tests: unit 3
- `write_units` · tests: unit 2

**Tests:** 72 lines with code: run by unit tests 45, by integration tests only 0, imported only 27, no test 0.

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

## `traceconomics.surveys`

[docs](Code-top-level#traceconomicssurveys) · [src/traceconomics/surveys.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/surveys.py)

- `survey_years` · tests: unit 8
- `run` · tests: unit 11

**Tests:** 86 lines with code: run by unit tests 86, by integration tests only 0, imported only 0, no test 0.

<details><summary>Test cases that run it: unit 11</summary>

Unit:

- [PY-CLI-038](Tests-pytest#py-cli-038) weights run builds every archived survey year unless years are given
- [PY-SURVEYS-001](Tests-pytest#py-surveys-001) with --silc and --build, the steps run in order and the build's own report is the only message
- [PY-SURVEYS-002](Tests-pytest#py-surveys-002) without --build, a passing run sends one summary and starts no build
- [PY-SURVEYS-003](Tests-pytest#py-surveys-003) a step that raises stops the chain, sends one alert naming the step, and frees the job's lock
- [PY-SURVEYS-004](Tests-pytest#py-surveys-004) check inputs finding stale tables sends one alert listing them and starts no build
- [PY-SURVEYS-005](Tests-pytest#py-surveys-005) a build that raises before its own report sends one alert
- [PY-SURVEYS-006](Tests-pytest#py-surveys-006) a build that fails, or is queued behind another, sends its own report: the run adds none
- [PY-SURVEYS-007](Tests-pytest#py-surveys-007) the job's lock is held, named "surveys run", from silc run to check inputs, and free for the build
- [PY-SURVEYS-008](Tests-pytest#py-surveys-008) beside another run holding the job's lock, it refuses, alerts and runs nothing
- [PY-SURVEYS-009](Tests-pytest#py-surveys-009) while a release build runs, it refuses, alerts, runs nothing and takes no lock
- [PY-SURVEYS-010](Tests-pytest#py-surveys-010) --build where the config sets up no release is refused with an alert, before anything runs

</details>

## `traceconomics.testresults`

[docs](Code-top-level#traceconomicstestresults) · [src/traceconomics/testresults.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py)

- `source_commit` · tests: unit 23
- `environment` · tests: unit 4
- `send` · tests: unit 20

**Tests:** 74 lines with code: run by unit tests 47, by integration tests only 0, imported only 19, no test 8 (lines [49](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L49), [69](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L69), [82–84](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L82-L84), [109](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L109), [126](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L126), [135](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/testresults.py#L135)).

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

## `traceconomics.unpack`

[docs](Code-top-level#traceconomicsunpack) · [src/traceconomics/unpack.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/unpack.py)

- `zip_member` · tests: unit 5, integration 1
- `gunzip` · tests: unit 8
- `sevenzip_members` · tests: unit 3, integration 7

**Tests:** 44 lines with code: run by unit tests 36, by integration tests only 0, imported only 8, no test 0.

<details><summary>Test cases that run it: unit 13, integration 7</summary>

Unit:

- [PY-BENCH-004](Tests-pytest#py-bench-004) Bruegel's weights are the Greek three-digit per-mille shares of one survey wave
- [PY-BENCH-005](Tests-pytest#py-bench-005) Bruegel's published figure 1 is read month by month
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-UNPACK-001](Tests-pytest#py-unpack-001) a zip member over the limit is refused before it is read
- [PY-UNPACK-002](Tests-pytest#py-unpack-002) gunzip unpacks a gzip file of one member, or of several one after another
- [PY-UNPACK-003](Tests-pytest#py-unpack-003) gunzip refuses what passes the limit, a file cut short, and a file that isn't gzip
- [PY-UNPACK-004](Tests-pytest#py-unpack-004) 7z members are returned whole when they are within the limit
- [PY-UNPACK-005](Tests-pytest#py-unpack-005) a 7z member stated over the limit, or not in the archive, is refused before extracting
- [PY-UNPACK-006](Tests-pytest#py-unpack-006) a 7z member that unpacks to more than its header states is refused, not cut to fit

Integration:

- [PY-PUF-001](Tests-pytest#py-puf-001) every era's PUF layout reads the same
- [PY-PUF-002](Tests-pytest#py-puf-002) a total that isn't purchases plus non-monetary spending is refused
- [PY-PUF-003](Tests-pytest#py-puf-003) a person without a household is refused
- [PY-PUF-005](Tests-pytest#py-puf-005) an activity code unknown to that year is refused
- [PY-SILC-001](Tests-pytest#py-silc-001) the SILC table gives tenure and rent paid by household and person, from the archived file read in memory
- [PY-SILC-002](Tests-pytest#py-silc-002) the SILC run archives each year's table once, as oet-local
- [PY-SILC-003](Tests-pytest#py-silc-003) a 2003-2009 file's tenure is read from HH020 with its own codes; an unknown code is refused

</details>
