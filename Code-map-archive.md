# Code map: `traceconomics.archive`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`d000f83`](https://github.com/agardelakos/traceconomics/commit/d000f83ea5eaf78688d44a4d43057743fd65e56c).

What the tests run comes from the coverage of commit [`d000f83`](https://github.com/agardelakos/traceconomics/commit/d000f83ea5eaf78688d44a4d43057743fd65e56c). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.archive`](Code-archive) · [`traceconomics.archive`](#traceconomicsarchive) · [`traceconomics.archive.local_only`](#traceconomicsarchivelocal_only) · [`traceconomics.archive.store`](#traceconomicsarchivestore)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-archive-dark.svg"><img src="code-map-archive-light.svg" alt="Stacked bars: the lines of each module of archive, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 2 |  |  | 100% |  |
| local\_only.py | 20 | 50% |  | 50% |  |
| store.py | 149 | 62% | 5% | 32% | 1% |

## `traceconomics.archive`

[docs](Code-archive#traceconomicsarchive) · [src/traceconomics/archive/__init__.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/archive/__init__.py)

**Tests:** 2 lines with code: run by unit tests 0, by integration tests only 0, imported only 2, no test 0.

## `traceconomics.archive.local_only`

[docs](Code-archive#traceconomicsarchivelocal_only) · [src/traceconomics/archive/local_only.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/archive/local_only.py)

- class `LocalOnlyError`
- `is_local_only` · tests: unit 6
- `check` · tests: unit 3

**Tests:** 20 lines with code: run by unit tests 10, by integration tests only 0, imported only 10, no test 0.

<details><summary>Test cases that run it: unit 6</summary>

Unit:

- [PY-HBEAT-003](Tests-pytest#py-hbeat-003) the backup sends the archive, never microdata, and only what changed
- [PY-HBEAT-004](Tests-pytest#py-hbeat-004) the backup refuses microdata even if the filter misses it
- [PY-LOCAL-001](Tests-pytest#py-local-001) ELSTAT microdata files are local-only
- [PY-LOCAL-002](Tests-pytest#py-local-002) public files are not local-only
- [PY-LOCAL-003](Tests-pytest#py-local-003) a new microdata name is still caught
- [PY-LOCAL-004](Tests-pytest#py-local-004) the check refuses a list that includes microdata

</details>

## `traceconomics.archive.store`

[docs](Code-archive#traceconomicsarchivestore) · [src/traceconomics/archive/store.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/archive/store.py)

- `utc_now` · tests: unit 78, integration 123
- `iso` · tests: unit 74, integration 117
- `stamp` · tests: unit 69, integration 115
- `sha256_file` · tests: unit 55, integration 117
- `sha256_text` · tests: unit 1, integration 51
- `read_jsonl` · tests: unit 69, integration 132
- class `StoreResult`
- class `Archive` · tests: unit 61, integration 132
  - `datasets` · tests: unit 6, integration 42
  - `snapshots` · tests: unit 39, integration 119
  - `latest` · tests: unit 31, integration 90
  - `manifest` · tests: unit 6, integration 66
  - `index` · tests: unit 4, integration 49
  - `runs` · tests: unit 2, integration 5
  - `stored_since` · tests: unit 3, integration 47
  - `new_tmp` · tests: unit 30, integration 103
  - `store_file` · tests: unit 30, integration 114
  - `store_bytes` · tests: unit 30, integration 52
  - `log_failure` · tests: integration 8
  - `log_unchanged_check` · tests: integration 24
  - `append_run` · tests: integration 48
  - `clean_tmp` · tests: integration 46

**Tests:** 149 lines with code: run by unit tests 92, by integration tests only 8, imported only 47, no test 2 (lines [205](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/archive/store.py#L205), [283](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/archive/store.py#L283)).

<details><summary>Test cases that run it: unit 106, integration 138</summary>

Unit:

- [PY-ARCHIVE-001](Tests-pytest#py-archive-001) a file is stored, then the same bytes are unchanged
- [PY-ARCHIVE-002](Tests-pytest#py-archive-002) a change is stored, and the index survives a reload
- [PY-ARCHIVE-003](Tests-pytest#py-archive-003) a content hash ignores noise in the page
- [PY-ARCHIVE-004](Tests-pytest#py-archive-004) two snapshots in the same second get their own folders
- [PY-ARCHIVE-005](Tests-pytest#py-archive-005) dedupe "any" matches any earlier snapshot
- [PY-ARCHIVE-006](Tests-pytest#py-archive-006) unsafe dataset names are rejected
- [PY-ARCHIVE-007](Tests-pytest#py-archive-007) listing what was stored since a time
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-004](Tests-pytest#py-bench-004) Bruegel's weights are the Greek three-digit per-mille shares of one survey wave
- [PY-BENCH-005](Tests-pytest#py-bench-005) Bruegel's published figure 1 is read month by month
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-CLI-003](Tests-pytest#py-cli-003) the config file given on the command line is passed on to the steps a run starts
- [PY-CLI-004](Tests-pytest#py-cli-004) a run that finds another run's lock is skipped, not failed
- [PY-CLI-005](Tests-pytest#py-cli-005) a crash is reported through the alert channel and fails the run
- [PY-CLI-012](Tests-pytest#py-cli-012) status on a new archive says what isn't known yet
- [PY-CLI-013](Tests-pytest#py-cli-013) notify-test sends a test message through the configured channel
- [PY-CLI-016](Tests-pytest#py-cli-016) analytics export for one day runs each feed and reports a feed's failure
- [PY-CLI-017](Tests-pytest#py-cli-017) analytics export without a day copies from the bookmark and saves the moved bookmark
- [PY-CLI-026](Tests-pytest#py-cli-026) check v1 says which file to archive first
- [PY-CLI-028](Tests-pytest#py-cli-028) check v1-cpi reports missing years, the strict check and the earlier report-only years
- [PY-CLI-029](Tests-pytest#py-cli-029) check v3 prints each year and flags a large weights effect that has no explanation
- [PY-CLI-030](Tests-pytest#py-cli-030) check v6 passes when the largest difference is within rounding
- [PY-CLI-031](Tests-pytest#py-cli-031) check v4 fails on a Bruegel gap and reports KEPE without a verdict
- [PY-CLI-032](Tests-pytest#py-cli-032) check v5 prints each setting's gap for Bruegel and KEPE
- [PY-CLI-034](Tests-pytest#py-cli-034) check seam and check prices print their reports
- [PY-CLI-035](Tests-pytest#py-cli-035) export writes the skeleton or the site's data and lists what it wrote
- [PY-CLI-038](Tests-pytest#py-cli-038) weights run builds every archived survey year unless years are given
- [PY-CLI-039](Tests-pytest#py-cli-039) bands run prints its summary and the standard error of the default setting's gap
- [PY-CLI-040](Tests-pytest#py-cli-040) mapping build writes into the given folder and prints its report
- [PY-CLI-041](Tests-pytest#py-cli-041) check v2 fails on a strict year's difference, never on a report-only year's
- [PY-CLI-042](Tests-pytest#py-cli-042) check mapping prints both comparisons, each flag's verdict and the CPI report
- [PY-CLI-043](Tests-pytest#py-cli-043) check hospital prints each survey's hospital share and the change it makes
- [PY-CLI-045](Tests-pytest#py-cli-045) check tenure prints each survey's calibration and the change it makes
- [PY-CLI-049](Tests-pytest#py-cli-049) check v1-cpi fails when the store holds a month the check didn't reach
- [PY-CLI-053](Tests-pytest#py-cli-053) weights run and silc run refuse to start while another run holds the job's lock
- [PY-CLI-054](Tests-pytest#py-cli-054) weights run refuses to start while a release build runs
- [PY-CLI-055](Tests-pytest#py-cli-055) weights run and silc run hold the job's lock, under their own name, while they work
- [PY-CLI-057](Tests-pytest#py-cli-057) status counts release days in the job's time zone, not the machine's
- [PY-CLI-058](Tests-pytest#py-cli-058) check v6 reports a failure, not a crash, when no contribution was compared
- [PY-CLI-059](Tests-pytest#py-cli-059) check v4 reports a failure, not a crash, for a quintile with no month compared
- [PY-CPIHIST-011](Tests-pytest#py-cpihist-011) a lock left behind by a run that died is taken over once it is stale
- [PY-DEC-006](Tests-pytest#py-dec-006) the inputs record lists every archived file the store has read, per dataset
- [PY-HBEAT-003](Tests-pytest#py-hbeat-003) the backup sends the archive, never microdata, and only what changed
- [PY-HBEAT-004](Tests-pytest#py-hbeat-004) the backup refuses microdata even if the filter misses it
- [PY-HBS-006](Tests-pytest#py-hbs-006) V2 finds the newest archived English table 1.03 of each survey year
- [PY-MAP-018](Tests-pytest#py-map-018) a correspondence file without its columns or with too few subclass links is refused
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-NOTIFY-001](Tests-pytest#py-notify-001) without email settings a report goes to the outbox
- [PY-NOTIFY-005](Tests-pytest#py-notify-005) a report whose email fails is saved in the outbox with the reason
- [PY-NOTIFY-007](Tests-pytest#py-notify-007) two reports with the same subject in the same second get separate outbox files
- [PY-OBS-013](Tests-pytest#py-obs-013) forgetting a dataset rewrites the loaded records to disk before they replace the old ones
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-009](Tests-pytest#py-oetlocal-009) a year whose household types disagree with ELSTAT's stops the weights run
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-ORIG-006](Tests-pytest#py-orig-006) a missing original table is named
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
- [PY-REL-036](Tests-pytest#py-rel-036) several builds queued while one runs make one build, with every reason, timed from the earliest release
- [PY-REL-039](Tests-pytest#py-rel-039) the decision compares the two builds' site data and their newest bands files from the archive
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
- [PY-TRES-006](Tests-pytest#py-tres-006) a release build and its promote send every browser step
- [PY-TRES-007](Tests-pytest#py-tres-007) a failed browser step is sent too, and a failed upload is only reported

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
- [PY-BACKFILL-002](Tests-pytest#py-backfill-002) seeding copies only files whose checksum matches the manifest
- [PY-BACKFILL-003](Tests-pytest#py-backfill-003) seeding reads SHA256SUMS and takes the date from the folder name
- [PY-BACKFILL-004](Tests-pytest#py-backfill-004) a hand-downloaded file is imported as a manual snapshot
- [PY-BACKFILL-006](Tests-pytest#py-backfill-006) seeding takes ELSTAT files saved with their HTTP response headers
- [PY-BACKFILL-007](Tests-pytest#py-backfill-007) seeding takes hand-downloaded microdata listed in their checksum file
- [PY-BACKFILL-008](Tests-pytest#py-backfill-008) seeding reports rows it can't vouch for, and copies a file listed twice only once
- [PY-BACKFILL-009](Tests-pytest#py-backfill-009) a Wayback copy is stored under its capture time, apart from the job's files
- [PY-BACKFILL-010](Tests-pytest#py-backfill-010) a Wayback import refuses an address that isn't a raw capture, and a job's dataset name
- [PY-BACKFILL-011](Tests-pytest#py-backfill-011) an AADE workbook imported by hand lands in the dataset a fetch would use
- [PY-BACKFILL-012](Tests-pytest#py-backfill-012) a dry run reports a file that fails its checksum, as a real seeding would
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
- [PY-CPIHIST-004](Tests-pytest#py-cpihist-004) a past year's page and table are fetched in both languages, once
- [PY-CPIHIST-005](Tests-pytest#py-cpihist-005) a year without table 07 is a failure
- [PY-CPIHIST-006](Tests-pytest#py-cpihist-006) the right year's table 07 is stored and noted as checked
- [PY-CPIHIST-007](Tests-pytest#py-cpihist-007) a month page or table that can't be fetched is a failure, not a crash
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-HTTP-001](Tests-pytest#py-http-001) a download is streamed to a file, keeping only the headers worth keeping
- [PY-HTTP-003](Tests-pytest#py-http-003) no robots.txt means no restrictions, but a server error on it stops the fetch
- [PY-HTTP-005](Tests-pytest#py-http-005) a server error or a rate limit is retried, waiting longer each time
- [PY-HTTP-008](Tests-pytest#py-http-008) get\_bytes returns the body and removes its temporary file
- [PY-HTTP-011](Tests-pytest#py-http-011) the run context stores each download once, judged by its content, and logs failures
- [PY-HTTP-014](Tests-pytest#py-http-014) a redirect to another host is followed only where its robots.txt allows, and recorded
- [PY-INPUTS-001](Tests-pytest#py-inputs-001) tables built by this code from the archive's newest inputs pass
- [PY-INPUTS-002](Tests-pytest#py-inputs-002) a change to the code that shapes the survey tables makes them stale
- [PY-INPUTS-003](Tests-pytest#py-inputs-003) rebuilding the EU-SILC table makes the weights calibrated to it stale
- [PY-INPUTS-004](Tests-pytest#py-inputs-004) stale EU-SILC tables are named first, with the fix that rebuilds both
- [PY-INPUTS-005](Tests-pytest#py-inputs-005) a newer copy of a survey file makes the tables built from it stale
- [PY-INPUTS-006](Tests-pytest#py-inputs-006) a newer ELSTAT table 1.03 for the year makes the survey's tables stale
- [PY-INPUTS-007](Tests-pytest#py-inputs-007) a year whose six tables come from different runs fails
- [PY-INPUTS-008](Tests-pytest#py-inputs-008) changed mapping tables make the survey's tables stale
- [PY-INPUTS-009](Tests-pytest#py-inputs-009) an archive with no survey files and no tables passes, with nothing checked
- [PY-INPUTS-010](Tests-pytest#py-inputs-010) an archived survey file with no tables built from it fails
- [PY-INPUTS-011](Tests-pytest#py-inputs-011) tables whose provenance names no EU-SILC table are stale
- [PY-INPUTS-012](Tests-pytest#py-inputs-012) `check inputs` exits 0 and says so when the tables match
- [PY-INPUTS-013](Tests-pytest#py-inputs-013) `check inputs` exits 1 and prints the fix when the tables are stale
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
- [PY-OBS-010](Tests-pytest#py-obs-010) label files come only from the datasets the store reads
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

</details>
