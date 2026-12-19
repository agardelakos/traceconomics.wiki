# Code map: `traceconomics.sources`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`6292baa`](https://github.com/agardelakos/traceconomics/commit/6292baa5884b0680ff2bd32f84065ac54a5104a5).

What the tests run comes from the coverage of commit [`6292baa`](https://github.com/agardelakos/traceconomics/commit/6292baa5884b0680ff2bd32f84065ac54a5104a5). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.sources`](Code-sources) · [`traceconomics.sources`](#traceconomicssources) · [`traceconomics.sources.aade`](#traceconomicssourcesaade) · [`traceconomics.sources.aade.parse`](#traceconomicssourcesaadeparse) · [`traceconomics.sources.base`](#traceconomicssourcesbase) · [`traceconomics.sources.ec_empl`](#traceconomicssourcesec_empl) · [`traceconomics.sources.elstat`](#traceconomicssourceselstat) · [`traceconomics.sources.elstat.calendar_pdf`](#traceconomicssourceselstatcalendar_pdf) · [`traceconomics.sources.elstat.hbs_tables`](#traceconomicssourceselstathbs_tables) · [`traceconomics.sources.elstat.history`](#traceconomicssourceselstathistory) · [`traceconomics.sources.elstat.original07`](#traceconomicssourceselstatoriginal07) · [`traceconomics.sources.elstat.parse`](#traceconomicssourceselstatparse) · [`traceconomics.sources.elstat.table05`](#traceconomicssourceselstattable05) · [`traceconomics.sources.eurostat`](#traceconomicssourceseurostat) · [`traceconomics.sources.eurostat.parse`](#traceconomicssourceseurostatparse) · [`traceconomics.sources.oet_local`](#traceconomicssourcesoet_local) · [`traceconomics.sources.terms`](#traceconomicssourcesterms)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-sources-dark.svg"><img src="code-map-sources-light.svg" alt="Stacked bars: the lines of each module of sources, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| aade/\_\_init\_\_.py | 17 |  | 47% | 53% |  |
| aade/parse.py | 42 |  | 67% | 33% |  |
| base.py | 176 | 1% | 68% | 30% | 1% |
| ec\_empl.py | 9 |  | 22% | 78% |  |
| elstat/\_\_init\_\_.py | 228 | 24% | 49% | 24% | 4% |
| elstat/calendar\_pdf.py | 54 | 76% |  | 24% |  |
| elstat/hbs\_tables.py | 92 | 68% |  | 24% | 8% |
| elstat/history.py | 58 | 40% | 40% | 21% |  |
| elstat/original07.py | 48 | 58% |  | 40% | 2% |
| elstat/parse.py | 107 | 71% |  | 26% | 3% |
| elstat/table05.py | 89 | 69% | 6% | 25% | 1% |
| eurostat/\_\_init\_\_.py | 88 | 26% | 42% | 27% | 5% |
| eurostat/parse.py | 82 | 68% |  | 30% | 1% |
| oet\_local.py | 38 | 66% |  | 32% | 3% |
| terms.py | 25 | 24% | 48% | 24% | 4% |

## `traceconomics.sources`

[docs](Code-sources#traceconomicssources) · [src/traceconomics/sources/__init__.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/__init__.py)

_No lines with code._

## `traceconomics.sources.aade`

[docs](Code-sources#traceconomicssourcesaade) · [src/traceconomics/sources/aade/__init__.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/aade/__init__.py)

- `workbook_links` · tests: integration 1
- `dataset_for` · tests: integration 2

**Tests:** 17 lines with code: run by unit tests 0, by integration tests only 8, imported only 9, no test 0.

<details><summary>Test cases that run it: integration 2</summary>

Integration:

- [PY-AADE-001](Tests-pytest#py-aade-001) the statistics page gives each yearly workbook once, as an absolute address
- [PY-BACKFILL-011](Tests-pytest#py-backfill-011) an AADE workbook imported by hand lands in the dataset a fetch would use

</details>

## `traceconomics.sources.aade.parse`

[docs](Code-sources#traceconomicssourcesaadeparse) · [src/traceconomics/sources/aade/parse.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/aade/parse.py)

- `rows` · tests: integration 3

**Tests:** 42 lines with code: run by unit tests 0, by integration tests only 28, imported only 14, no test 0.

<details><summary>Test cases that run it: integration 3</summary>

Integration:

- [PY-AADE-002](Tests-pytest#py-aade-002) table 1 gives AADE's own all-regions totals, the text kept as published
- [PY-AADE-003](Tests-pytest#py-aade-003) a workbook without table 1's layout is refused
- [PY-AADE-004](Tests-pytest#py-aade-004) a kept row whose all-regions figure isn't a number is refused

</details>

## `traceconomics.sources.base`

[docs](Code-sources#traceconomicssourcesbase) · [src/traceconomics/sources/base.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/base.py)

- class `FetchError`
- class `Response` · tests: integration 55
  - `filename` · tests: integration 54
  - `manifest` · tests: integration 53
- class `HttpClient` · tests: integration 13
  - `download` · tests: integration 12
  - `get_bytes` · tests: integration 1
- class `RunContext` · tests: unit 2, integration 52
  - `fail` · tests: unit 2, integration 9
  - `fetch_and_store` · tests: integration 52
- `guess_ext` · tests: integration 50

**Tests:** 176 lines with code: run by unit tests 2, by integration tests only 119, imported only 53, no test 2 (lines [138–139](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/base.py#L138-L139)).

<details><summary>Test cases that run it: unit 2, integration 66</summary>

Unit:

- [PY-EUROSTAT-012](Tests-pytest#py-eurostat-012) a dataflow that can't be fetched is logged as a failure and nothing is downloaded
- [PY-EUROSTAT-013](Tests-pytest#py-eurostat-013) a dataflow without its "last data update" is reported, not guessed

Integration:

- [PY-CPIHIST-004](Tests-pytest#py-cpihist-004) a past year's page and table are fetched in both languages, once
- [PY-CPIHIST-005](Tests-pytest#py-cpihist-005) a year without table 07 is a failure
- [PY-CPIHIST-006](Tests-pytest#py-cpihist-006) the right year's table 07 is stored and noted as checked
- [PY-CPIHIST-007](Tests-pytest#py-cpihist-007) a month page or table that can't be fetched is a failure, not a crash
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run
- [PY-HTTP-001](Tests-pytest#py-http-001) a download is streamed to a file, keeping only the headers worth keeping
- [PY-HTTP-002](Tests-pytest#py-http-002) a path robots.txt disallows is never requested
- [PY-HTTP-003](Tests-pytest#py-http-003) no robots.txt means no restrictions, but a server error on it stops the fetch
- [PY-HTTP-004](Tests-pytest#py-http-004) a host that can't be reached is a FetchError, not a crash
- [PY-HTTP-005](Tests-pytest#py-http-005) a server error or a rate limit is retried, waiting longer each time
- [PY-HTTP-006](Tests-pytest#py-http-006) a client error is not retried, and no partial file is left
- [PY-HTTP-007](Tests-pytest#py-http-007) a server error on every try gives up after the last one
- [PY-HTTP-008](Tests-pytest#py-http-008) get\_bytes returns the body and removes its temporary file
- [PY-HTTP-009](Tests-pytest#py-http-009) a download's extension comes from its file name, else from its content type
- [PY-HTTP-010](Tests-pytest#py-http-010) a response without a content disposition has no file name
- [PY-HTTP-011](Tests-pytest#py-http-011) the run context stores each download once, judged by its content, and logs failures
- [PY-HTTP-012](Tests-pytest#py-http-012) a download over the size limit is refused, not retried, and leaves no file
- [PY-HTTP-013](Tests-pytest#py-http-013) a download still arriving after its deadline is refused, not retried
- [PY-HTTP-014](Tests-pytest#py-http-014) a redirect to another host is followed only where its robots.txt allows, and recorded
- [PY-HTTP-015](Tests-pytest#py-http-015) a redirect from https to http is refused before anything is asked of the new address
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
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

## `traceconomics.sources.ec_empl`

[docs](Code-sources#traceconomicssourcesec_empl) · [src/traceconomics/sources/ec_empl.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/ec_empl.py)

- `run` · tests: integration 46

**Tests:** 9 lines with code: run by unit tests 0, by integration tests only 2, imported only 7, no test 0.

<details><summary>Test cases that run it: integration 46</summary>

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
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

## `traceconomics.sources.elstat`

[docs](Code-sources#traceconomicssourceselstat) · [src/traceconomics/sources/elstat/__init__.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py)

- `doc_url` · tests: integration 4
- `document_links` · tests: unit 2, integration 50
- `page_content` · tests: integration 50
- `topic_of` · tests: unit 8, integration 45
- class `CalendarPage`
- `read_calendar` · tests: unit 6, integration 45
- `calendar_entries` · tests: unit 3
- `release_dates` · tests: unit 3
- `calendar_content` · tests: unit 1, integration 45
- `calendar_pdf_links` · tests: unit 1, integration 45
- class `ReleaseDays`
- `puf_rows` · tests: unit 1, integration 44
- `new_documents` · tests: integration 4
- class `PageRead`
- `run` · tests: integration 46
- `check` · tests: integration 8

**Tests:** 228 lines with code: run by unit tests 54, by integration tests only 112, imported only 54, no test 8 (lines [212–214](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py#L212-L214), [225](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py#L225), [227](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py#L227), [281](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py#L281), [330–331](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/__init__.py#L330-L331)).

<details><summary>Test cases that run it: unit 15, integration 51</summary>

Unit:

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
- [PY-CAL-012](Tests-pytest#py-cal-012) the yearly calendar PDFs are found on the page by their link text
- [PY-CPIHIST-002](Tests-pytest#py-cpihist-002) the year's table 07 is found on the archived month page
- [PY-PARSE-001](Tests-pytest#py-parse-001) document links on ELSTAT's CPI page
- [PY-PARSE-002](Tests-pytest#py-parse-002) release dates on ELSTAT's calendar
- [PY-PARSE-003](Tests-pytest#py-parse-003) rows of ELSTAT's microdata catalogue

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
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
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

## `traceconomics.sources.elstat.calendar_pdf`

[docs](Code-sources#traceconomicssourceselstatcalendar_pdf) · [src/traceconomics/sources/elstat/calendar_pdf.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/calendar_pdf.py)

- `text_lines` · tests: unit 5, integration 6
- `release_dates` · tests: unit 5, integration 6
- `dates_from_lines` · tests: unit 6, integration 6

**Tests:** 54 lines with code: run by unit tests 41, by integration tests only 0, imported only 13, no test 0.

<details><summary>Test cases that run it: unit 7, integration 6</summary>

Unit:

- [PY-CAL-001](Tests-pytest#py-cal-001) the 2027 calendar PDF gives every CPI, HICP and HBS release day of 2027
- [PY-CAL-002](Tests-pytest#py-cal-002) the 2026 calendar PDF and the 2026 calendar page give the same release days
- [PY-CAL-003](Tests-pytest#py-cal-003) the 2024 calendar PDF, with its older capitalised wording, is read too
- [PY-CAL-004](Tests-pytest#py-cal-004) a calendar PDF read for the wrong year is refused
- [PY-CAL-005](Tests-pytest#py-cal-005) a file that isn't a PDF is refused
- [PY-CAL-006](Tests-pytest#py-cal-006) calendar PDF rows that don't add up to one release a month are refused
- [PY-CAL-007](Tests-pytest#py-cal-007) calendar PDF rows of other releases, and lines that aren't rows, are ignored

Integration:

- [PY-JOB-032](Tests-pytest#py-job-032) in December the job knows next year's release days from ELSTAT's calendar PDF
- [PY-JOB-033](Tests-pytest#py-job-033) each calendar PDF is downloaded once; later runs read the archived copy
- [PY-JOB-034](Tests-pytest#py-job-034) in early January, before the page shows the new year, the year's PDF gives its release days
- [PY-JOB-035](Tests-pytest#py-job-035) a future release day ELSTAT moved is dropped; past release days stay
- [PY-JOB-036](Tests-pytest#py-job-036) a calendar PDF that can't be read raises an alert, and its dates aren't used
- [PY-JOB-037](Tests-pytest#py-job-037) a calendar PDF linked at a new address is downloaded once more, then not again

</details>

## `traceconomics.sources.elstat.hbs_tables`

[docs](Code-sources#traceconomicssourceselstathbs_tables) · [src/traceconomics/sources/elstat/hbs_tables.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/hbs_tables.py)

- class `Table103`
- `parse` · tests: unit 3

**Tests:** 92 lines with code: run by unit tests 63, by integration tests only 0, imported only 22, no test 7 (lines [58](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/hbs_tables.py#L58), [71](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/hbs_tables.py#L71), [74–75](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/hbs_tables.py#L74-L75), [136–138](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/hbs_tables.py#L136-L138)).

<details><summary>Test cases that run it: unit 5, integration 1</summary>

Unit:

- [PY-HBS-001](Tests-pytest#py-hbs-001) HBS table 1.03 in the old layout (2018)
- [PY-HBS-002](Tests-pytest#py-hbs-002) HBS table 1.03 in the new layout (2024)
- [PY-HBS-003](Tests-pytest#py-hbs-003) the year asked for must match the table's own year
- [PY-LABELS-002](Tests-pytest#py-labels-002) EU vocabulary names come first, and ELSTAT capitals take the single child's name
- [PY-LABELS-003](Tests-pytest#py-labels-003) a name only in capitals, or a missing name, stops the export

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.sources.elstat.history`

[docs](Code-sources#traceconomicssourceselstathistory) · [src/traceconomics/sources/elstat/history.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/history.py)

- `table07_doc` · tests: unit 1, integration 5
- `check_table07` · tests: unit 3, integration 3
- `fetch_years` · tests: integration 5

**Tests:** 58 lines with code: run by unit tests 23, by integration tests only 23, imported only 12, no test 0.

<details><summary>Test cases that run it: unit 4, integration 5</summary>

Unit:

- [PY-CPIHIST-002](Tests-pytest#py-cpihist-002) the year's table 07 is found on the archived month page
- [PY-CPIHIST-003](Tests-pytest#py-cpihist-003) the table 07 check accepts the right year and flags a wrong one
- [PY-CPIHIST-008](Tests-pytest#py-cpihist-008) the table 07 check passes the Greek file and flags files that aren't a table 07
- [PY-CPIHIST-009](Tests-pytest#py-cpihist-009) the table 07 check names an old base and a header without the COICOP 2018 column

Integration:

- [PY-CPIHIST-004](Tests-pytest#py-cpihist-004) a past year's page and table are fetched in both languages, once
- [PY-CPIHIST-005](Tests-pytest#py-cpihist-005) a year without table 07 is a failure
- [PY-CPIHIST-006](Tests-pytest#py-cpihist-006) the right year's table 07 is stored and noted as checked
- [PY-CPIHIST-007](Tests-pytest#py-cpihist-007) a month page or table that can't be fetched is a failure, not a crash
- [PY-CPIHIST-010](Tests-pytest#py-cpihist-010) a history fetch is reported and logged like a run

</details>

## `traceconomics.sources.elstat.original07`

[docs](Code-sources#traceconomicssourceselstatoriginal07) · [src/traceconomics/sources/elstat/original07.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/original07.py)

- class `Original07`
- `parse` · tests: unit 4

**Tests:** 48 lines with code: run by unit tests 28, by integration tests only 0, imported only 19, no test 1 (lines [72](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/original07.py#L72)).

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-ORIG-007](Tests-pytest#py-orig-007) a published Greek table VII is read item by item
- [PY-ORIG-008](Tests-pytest#py-orig-008) a table whose title names another year is refused
- [PY-ORIG-009](Tests-pytest#py-orig-009) the reader follows the original files' layout
- [PY-ORIG-010](Tests-pytest#py-orig-010) a file that isn't a whole table VII is refused, never guessed

</details>

## `traceconomics.sources.elstat.parse`

[docs](Code-sources#traceconomicssourceselstatparse) · [src/traceconomics/sources/elstat/parse.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/parse.py)

- class `Table07` · tests: unit 1, integration 1
  - `rows` · tests: unit 1, integration 1
- `parse` · tests: unit 5, integration 3

**Tests:** 107 lines with code: run by unit tests 76, by integration tests only 0, imported only 28, no test 3 (lines [123](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/parse.py#L123), [151](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/parse.py#L151), [160](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/parse.py#L160)).

<details><summary>Test cases that run it: unit 5, integration 3</summary>

Unit:

- [PY-ELSTAT-001](Tests-pytest#py-elstat-001) the 2025 English .xls table 07
- [PY-ELSTAT-002](Tests-pytest#py-elstat-002) the 2026 English .xlsx table 07 for part of a year
- [PY-ELSTAT-003](Tests-pytest#py-elstat-003) the 2011 Greek .xls table 07 without a link month
- [PY-ELSTAT-004](Tests-pytest#py-elstat-004) the table as long rows
- [PY-ELSTAT-005](Tests-pytest#py-elstat-005) a file that isn't Excel is refused

Integration:

- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-OBS-004](Tests-pytest#py-obs-004) two files feed one dataset without withdrawing each other

</details>

## `traceconomics.sources.elstat.table05`

[docs](Code-sources#traceconomicssourceselstattable05) · [src/traceconomics/sources/elstat/table05.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/table05.py)

- class `Table05` · tests: integration 1
  - `rows` · tests: integration 1
- `parse` · tests: unit 4, integration 1

**Tests:** 89 lines with code: run by unit tests 61, by integration tests only 5, imported only 22, no test 1 (lines [91](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/elstat/table05.py#L91)).

<details><summary>Test cases that run it: unit 4, integration 1</summary>

Unit:

- [PY-TFIVE-001](Tests-pytest#py-tfive-001) the real table 05 for September 2026
- [PY-TFIVE-002](Tests-pytest#py-tfive-002) the published rate is its own index ratio except in eight months
- [PY-TFIVE-003](Tests-pytest#py-tfive-003) a made-up file in table 05's layout parses
- [PY-TFIVE-004](Tests-pytest#py-tfive-004) a changed layout is refused

Integration:

- [PY-OBS-005](Tests-pytest#py-obs-005) table 05 is read from the English file only

</details>

## `traceconomics.sources.eurostat`

[docs](Code-sources#traceconomicssourceseurostat) · [src/traceconomics/sources/eurostat/__init__.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/__init__.py)

- `bulk_url` · tests: unit 1, integration 46
- `dataflow_url` · tests: unit 2, integration 46
- `last_update` · tests: unit 2, integration 44
- `calendar_url` · tests: integration 46
- `release_dates` · tests: unit 1, integration 45
- `calendar_content` · tests: integration 45
- `run` · tests: integration 46
- `hicp_updated` · tests: integration 1
- `check_and_fetch` · tests: unit 2, integration 46

**Tests:** 88 lines with code: run by unit tests 23, by integration tests only 37, imported only 24, no test 4 (lines [113–114](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/__init__.py#L113-L114), [151](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/__init__.py#L151), [155](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/__init__.py#L155)).

<details><summary>Test cases that run it: unit 5, integration 46</summary>

Unit:

- [PY-EUROSTAT-012](Tests-pytest#py-eurostat-012) a dataflow that can't be fetched is logged as a failure and nothing is downloaded
- [PY-EUROSTAT-013](Tests-pytest#py-eurostat-013) a dataflow without its "last data update" is reported, not guessed
- [PY-PARSE-004](Tests-pytest#py-parse-004) a Eurostat dataflow's last update time
- [PY-PARSE-005](Tests-pytest#py-parse-005) release dates on Eurostat's calendar
- [PY-PARSE-006](Tests-pytest#py-parse-006) a Eurostat bulk download URL

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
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

## `traceconomics.sources.eurostat.parse`

[docs](Code-sources#traceconomicssourceseurostatparse) · [src/traceconomics/sources/eurostat/parse.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/parse.py)

- class `Parsed`
- `header` · tests: unit 11, integration 20
- `parse` · tests: unit 11, integration 20

**Tests:** 82 lines with code: run by unit tests 56, by integration tests only 0, imported only 25, no test 1 (lines [142](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/eurostat/parse.py#L142)).

<details><summary>Test cases that run it: unit 11, integration 20</summary>

Unit:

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

Integration:

- [PY-CLI-025](Tests-pytest#py-cli-025) store update reads the chosen dataset's archived snapshot into the store
- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-CLI-052](Tests-pytest#py-cli-052) check v1 measures the store's newest month on division 01, not on the flash's all-items index
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-OBS-001](Tests-pytest#py-obs-001) a first load, then a revision and a withdrawal
- [PY-OBS-002](Tests-pytest#py-obs-002) observations carry their publication time, its quality and their status
- [PY-OBS-003](Tests-pytest#py-obs-003) an incremental store equals a full rebuild
- [PY-OBS-006](Tests-pytest#py-obs-006) an older snapshot arriving late rebuilds the dataset
- [PY-OBS-007](Tests-pytest#py-obs-007) a parser change rebuilds the dataset
- [PY-OBS-008](Tests-pytest#py-obs-008) a store part without a loaded record is dropped
- [PY-OBS-009](Tests-pytest#py-obs-009) as-of rows come in a fixed order
- [PY-OBS-014](Tests-pytest#py-obs-014) the same snapshots write byte-identical store parts, whatever the threads
- [PY-OBS-015](Tests-pytest#py-obs-015) a store update with no CPI table 07 archived writes an empty labels file
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.sources.oet_local`

[docs](Code-sources#traceconomicssourcesoet_local) · [src/traceconomics/sources/oet_local.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/oet_local.py)

- `rows` · tests: unit 15, integration 2

**Tests:** 38 lines with code: run by unit tests 25, by integration tests only 0, imported only 12, no test 1 (lines [114](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/oet_local.py#L114)).

<details><summary>Test cases that run it: unit 15, integration 2</summary>

Unit:

- [PY-CALIB-001](Tests-pytest#py-calib-001) the target is EU-SILC's split, plus the step to the 2021 census spread over 2012-2021
- [PY-CALIB-002](Tests-pytest#py-calib-002) a missing EU-SILC table, or one with a tenure missing or not adding up, is refused
- [PY-OETLOCAL-001](Tests-pytest#py-oetlocal-001) a weights table becomes one row per value, keeping its text
- [PY-OETLOCAL-002](Tests-pytest#py-oetlocal-002) files from before the spending dimension read as all modes
- [PY-OETLOCAL-003](Tests-pytest#py-oetlocal-003) duplicate rows and missing columns are refused
- [PY-OETLOCAL-006](Tests-pytest#py-oetlocal-006) a bands file has many periods per series
- [PY-OETLOCAL-007](Tests-pytest#py-oetlocal-007) an income limits file is read per fifth
- [PY-OETLOCAL-008](Tests-pytest#py-oetlocal-008) the weights run archives a year's weights, groups, limits, household types, rent and spending check, once
- [PY-OETLOCAL-011](Tests-pytest#py-oetlocal-011) a household types file is read with ours and ELSTAT's shares, agreement and status
- [PY-OETLOCAL-012](Tests-pytest#py-oetlocal-012) a rent file is read per tenure, with rent paid in euros
- [PY-OETLOCAL-013](Tests-pytest#py-oetlocal-013) a spending check file is read per column and item, with ELSTAT's figure, ours and the result
- [PY-OETLOCAL-014](Tests-pytest#py-oetlocal-014) the weights run calibrates the households' weights to EU-SILC's tenure split, except in the comparison tables
- [PY-OETLOCAL-015](Tests-pytest#py-oetlocal-015) the weights run builds no income-ranked groups and no income limits from the 2010 survey
- [PY-OETLOCAL-017](Tests-pytest#py-oetlocal-017) the weights run gives the same numbers, to the last bit, whatever order the survey file lists its households in
- [PY-OETLOCAL-018](Tests-pytest#py-oetlocal-018) the groups table adds weights and people weights household by household, first to last

Integration:

- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing

</details>

## `traceconomics.sources.terms`

[docs](Code-sources#traceconomicssourcesterms) · [src/traceconomics/sources/terms.py](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/terms.py)

- `run` · tests: integration 46
- `compare` · tests: unit 6, integration 2

**Tests:** 25 lines with code: run by unit tests 6, by integration tests only 12, imported only 6, no test 1 (lines [69](https://github.com/agardelakos/traceconomics/blob/6292baa5884b0680ff2bd32f84065ac54a5104a5/src/traceconomics/sources/terms.py#L69)).

<details><summary>Test cases that run it: unit 6, integration 46</summary>

Unit:

- [PY-TERMS-001](Tests-pytest#py-terms-001) a maintenance banner and a renamed menu label don't count as changed terms
- [PY-TERMS-002](Tests-pytest#py-terms-002) one changed word inside the terms is a change
- [PY-TERMS-003](Tests-pytest#py-terms-003) a new copy without the terms block is "missing", never compared as a whole page
- [PY-TERMS-004](Tests-pytest#py-terms-004) when only the old copy lacks the terms block, the verdict is "changed"
- [PY-TERMS-005](Tests-pytest#py-terms-005) a new link target inside the terms block is a change, even with the same words
- [PY-TERMS-007](Tests-pytest#py-terms-007) without a block (a PDF), or without the new bytes, every stored change counts

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run where a release input failed doesn't count as a good run
- [PY-JOB-010](Tests-pytest#py-job-010) a dry run plans but fetches and stores nothing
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
