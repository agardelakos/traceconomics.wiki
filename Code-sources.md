# `traceconomics.sources`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5).

What the tests run comes from the coverage of commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.sources`](#traceconomicssources) · [`traceconomics.sources.aade`](#traceconomicssourcesaade) · [`traceconomics.sources.aade.parse`](#traceconomicssourcesaadeparse) · [`traceconomics.sources.base`](#traceconomicssourcesbase) · [`traceconomics.sources.ec_empl`](#traceconomicssourcesec_empl) · [`traceconomics.sources.elstat`](#traceconomicssourceselstat) · [`traceconomics.sources.elstat.calendar_pdf`](#traceconomicssourceselstatcalendar_pdf) · [`traceconomics.sources.elstat.hbs_tables`](#traceconomicssourceselstathbs_tables) · [`traceconomics.sources.elstat.history`](#traceconomicssourceselstathistory) · [`traceconomics.sources.elstat.original07`](#traceconomicssourceselstatoriginal07) · [`traceconomics.sources.elstat.parse`](#traceconomicssourceselstatparse) · [`traceconomics.sources.elstat.table05`](#traceconomicssourceselstattable05) · [`traceconomics.sources.eurostat`](#traceconomicssourceseurostat) · [`traceconomics.sources.eurostat.parse`](#traceconomicssourceseurostatparse) · [`traceconomics.sources.oet_local`](#traceconomicssourcesoet_local) · [`traceconomics.sources.terms`](#traceconomicssourcesterms)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-sources-dark.svg"><img src="code-map-sources-light.svg" alt="Stacked bars: the lines of each module of sources, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| aade/\_\_init\_\_.py | 17 |  | 47% | 53% |  |
| aade/parse.py | 42 |  | 67% | 33% |  |
| base.py | 137 |  | 66% | 33% | 1% |
| ec\_empl.py | 9 |  | 22% | 78% |  |
| elstat/\_\_init\_\_.py | 195 | 28% | 45% | 23% | 4% |
| elstat/calendar\_pdf.py | 54 | 76% |  | 24% |  |
| elstat/hbs\_tables.py | 92 | 68% |  | 24% | 8% |
| elstat/history.py | 58 | 40% | 40% | 21% |  |
| elstat/original07.py | 49 | 59% |  | 39% | 2% |
| elstat/parse.py | 109 | 72% |  | 26% | 3% |
| elstat/table05.py | 90 | 69% | 6% | 24% | 1% |
| eurostat/\_\_init\_\_.py | 88 | 26% | 42% | 27% | 5% |
| eurostat/parse.py | 81 | 69% |  | 30% | 1% |
| oet\_local.py | 36 | 69% |  | 28% | 3% |
| terms.py | 25 | 24% | 48% | 24% | 4% |

## `traceconomics.sources`

[src/traceconomics/sources/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/__init__.py)

Source adapters: how each publisher's files are found and fetched.

_No lines with code._

## `traceconomics.sources.aade`

[src/traceconomics/sources/aade/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/aade/__init__.py)

AADE, Greece's Independent Authority for Public Revenue: its yearly statistics on personal income tax returns.

AADE publishes one workbook per tax year on its statistics page (`PAGE`). Each is archived once,
as served (a file's address carries its upload month, so a new year is a new link). The daily
job doesn't fetch them: AADE's CDN refuses requests from cloud servers (HTTP 403), and the
workbooks change once a year. They are downloaded by hand and added with
`traceconomics import --source aade`, which names the dataset with `dataset_for`, as a fetch would. The
consistency topic shows AADE's own totals, as published, next to other sources' answers to the
same question (household income; rent declared). AADE's terms allow reuse if the information is
reproduced accurately and AADE is cited, and forbid modifying it: so we never re-add its regions
or rescale its figures, we read its own all-regions total (see `parse`).

- `workbook_links(page_html)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/aade/__init__.py#L26)): Every yearly workbook linked from the statistics page, as absolute addresses, in page order. · tests: integration 1
- `dataset_for(url)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/aade/__init__.py#L37)): One archive dataset per workbook: `pit-<file name>`, e.g. pit-sd-fp-22f-3. · tests: integration 2

**Tests:** 17 lines with code: run by unit tests 0, by integration tests only 8, imported only 9, no test 0.

<details><summary>Test cases that run it: integration 2</summary>

Integration:

- [PY-AADE-001](Tests-pytest#py-aade-001) the statistics page gives each yearly workbook once, as an absolute address
- [PY-BACKFILL-011](Tests-pytest#py-backfill-011) an AADE workbook imported by hand lands in the dataset a fetch would use

</details>

## `traceconomics.sources.aade.parse`

[src/traceconomics/sources/aade/parse.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/aade/parse.py)

AADE's yearly personal income tax statistics: table 1 (Π1), the all-regions totals.

Table 1 has one block of columns per region, each with three columns (per return, taxpayer,
spouse), and a last block "Σύνολο Περιφεριών" (all regions). We read only that block's "per
return" column ("Δήλωση"): AADE's own national totals, as published. AADE's terms forbid
modifying its information, so nothing here adds regions up or rescales a figure; the text of
each value is kept as the file holds it.

The layout checked is that of tax years 2019 to 2022 (workbooks published 2021-2024); anything
else is refused, never guessed.

- `rows(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/aade/parse.py#L45)): (measure, unit, ref\_period, value\_text, value) for each kept row of table 1, all regions. · tests: integration 3

**Tests:** 42 lines with code: run by unit tests 0, by integration tests only 28, imported only 14, no test 0.

<details><summary>Test cases that run it: integration 3</summary>

Integration:

- [PY-AADE-002](Tests-pytest#py-aade-002) table 1 gives AADE's own all-regions totals, the text kept as published
- [PY-AADE-003](Tests-pytest#py-aade-003) a workbook without table 1's layout is refused
- [PY-AADE-004](Tests-pytest#py-aade-004) a kept row whose all-regions figure isn't a number is refused

</details>

## `traceconomics.sources.base`

[src/traceconomics/sources/base.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py)

What every source adapter shares: a polite HTTP client and the run context.

Polite fetching means: one request at a time, a pause between requests, a
User-Agent that names the project, retries with growing waits, and respect
for each host's robots.txt.

- class `FetchError` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L27)): A download that failed after its retries, or that the host's robots.txt doesn't allow.
- class `Response` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L34)): One completed download: the URL asked for, the status, the headers worth keeping and when it ended. · tests: integration 41
  - `filename()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L43)): File name from Content-Disposition, if the server sent one. · tests: integration 41
  - `manifest()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L53)): The status and headers, as kept in a snapshot's manifest. · tests: integration 39
- class `HttpClient` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L58)): A polite HTTP client: one request at a time, a pause between them, retries, robots.txt respected. · tests: integration 9
  - `download(url, dest)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L69)): Stream a URL to a file. · tests: integration 9
  - `get_bytes(url, tmp)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L90)): Download a URL through the file `tmp` and return the response and the bytes; `tmp` is deleted. · tests: integration 1
- class `RunContext` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L141)): Everything an adapter needs for one run, plus what it reports back. · tests: integration 39
  - `fetch_and_store(source, dataset, url, *, ext, content_of, extra)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L161)): Download a URL and store it. · tests: integration 39
- `guess_ext(resp)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L212)): A file extension for a download: from the server's file name, else from its content type, else empty. · tests: integration 37

**Tests:** 137 lines with code: run by unit tests 0, by integration tests only 90, imported only 45, no test 2 (lines [85–86](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/base.py#L85-L86)).

<details><summary>Test cases that run it: integration 49</summary>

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
- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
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

## `traceconomics.sources.ec_empl`

[src/traceconomics/sources/ec_empl.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/ec_empl.py)

The European Commission's labour market policy (LMP) database, run by DG EMPL.

One table: the people registered with each country's public employment service (`lmp_rjru`),
annual average stock, by registration status (registered unemployed by the national definition,
long-term, other jobseekers), age and sex. The consistency topic puts it beside the labour force
survey's unemployment: the same question ("how many are unemployed?") answered by a register and
by a survey. The national service's own files (Greece: DYPA) can't be republished; this copy can,
under the Commission's reuse policy.

DG EMPL serves the same API as Eurostat, so the file is fetched the same way: in full, only when
its "last data update" changed. Its key dimensions are written in capitals; the parser compares
them without regard to case.

- `run(ctx)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/ec_empl.py#L25)): Fetch each LMP table in full, but only if its "last data update" changed since the archived copy. · tests: integration 33

**Tests:** 9 lines with code: run by unit tests 0, by integration tests only 2, imported only 7, no test 0.

<details><summary>Test cases that run it: integration 33</summary>

Integration:

- [PY-JOB-006](Tests-pytest#py-job-006) a full run stores the sources, and a second run stores nothing new
- [PY-JOB-007](Tests-pytest#py-job-007) changed reuse terms raise an alert
- [PY-JOB-008](Tests-pytest#py-job-008) a new year in ELSTAT's microdata catalogue is reported
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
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

## `traceconomics.sources.elstat`

[src/traceconomics/sources/elstat/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py)

ELSTAT, the Hellenic Statistical Authority (statistics.gr).

Files are served by document ID. Some IDs are overwritten in place every
month (the CPI time-series tables), so a missed release loses that version
for good. Nobody else keeps these files, which is why they come first.

What is fetched:
- the publication pages for the CPI, the HICP and the household budget
  survey, and every document they list;
- the release calendar, to know when to run, and its yearly PDF, which carries next
  year's dates before the page switches to the new year (`calendar_pdf.py`);
- the catalogue of public use files (microdata), to notice a new survey year.
  The microdata themselves need a login and are added by hand (`traceconomics import`).

- `doc_url(doc, locale)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L52)): Download URL for a document; locale "el" gives the Greek-language file under the same ID. · tests: integration 4
- `document_links(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L65)): (document ID, title) for every document a publication page lists, in page order. · tests: unit 2, integration 37
- `page_content(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L75)): What counts as a change on a publication page: its documents and their titles. · tests: integration 37
- `topic_of(name)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L80)): The topic (cpi, hicp, hbs) a calendar row's indicator name belongs to, or None. · tests: unit 8, integration 32
- class `CalendarPage` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L106)): The release calendar page's rows: those with a readable date, and those without one.
- `read_calendar(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L128)): The calendar page's rows, and the rows whose date can't be read (never dropped silently). · tests: unit 6, integration 32
- `calendar_entries(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L138)): (release date, indicator, reference period) for each row of the release calendar. · tests: unit 3
- `release_dates(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L152)): Release dates per topic (cpi, hicp, hbs) from the calendar page. · tests: unit 3
- `calendar_content(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L157)): The calendar page's readable rows as text, one per line: what counts as a change of the page. · tests: unit 1, integration 32
- `calendar_pdf_links(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L163)): Year -&gt; URL of each yearly calendar PDF the calendar page links. · tests: unit 1, integration 32
- class `ReleaseDays` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L174)): Release days per topic (cpi, hicp, hbs), and the years they cover in full.
- `puf_rows(page)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L183)): The catalogue's rows, e.g. 'Household Budget Survey (HBS) | 2008 - 2024'. · tests: unit 1, integration 31
- `new_documents(archive, http, topic)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L285)): Document IDs the topic's page lists that the archive doesn't hold. · tests: integration 3
- `run(ctx, state)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L299)): Fetch everything due today. · tests: integration 33

**Tests:** 195 lines with code: run by unit tests 54, by integration tests only 88, imported only 45, no test 8 (lines [208–210](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L208-L210), [221](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L221), [223](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L223), [277](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L277), [316–317](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/__init__.py#L316-L317)).

<details><summary>Test cases that run it: unit 15, integration 38</summary>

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
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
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

## `traceconomics.sources.elstat.calendar_pdf`

[src/traceconomics/sources/elstat/calendar_pdf.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/calendar_pdf.py)

ELSTAT's yearly release calendar, published as a PDF.

The calendar page on statistics.gr lists the current year only, and switches to the new year
somewhere between mid-December and mid-January. Next year's dates appear first in a PDF
("Releases Calendar, YYYY (pdf)"), linked from the same page months ahead. Read from the PDF,
January's releases are known before they happen.

Each release is one line of the PDF's text: `dd/mm Name Period`, e.g.
`13/01 Consumer price index December 2026`. The year is the calendar's own. Only the CPI, the
HICP and the household budget survey are read. The checks below make the year provable: every
CPI and HICP row names its reference month, which must be the month before its release, so a
PDF read for the wrong year, or read wrongly, fails instead of giving wrong release days.

- `text_lines(pdf)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/calendar_pdf.py#L44)): Every line of text in the PDF, page after page. · tests: unit 5, integration 6
- `release_dates(pdf, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/calendar_pdf.py#L55)): Release days per topic (cpi, hicp, hbs) in the calendar PDF for `year`. · tests: unit 5, integration 6
- `dates_from_lines(lines, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/calendar_pdf.py#L64)): Release days per topic (cpi, hicp, hbs) from the text lines of the calendar PDF for `year`. · tests: unit 6, integration 6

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

[src/traceconomics/sources/elstat/hbs_tables.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py)

Read ELSTAT's household budget survey table 1.03: average monthly spending per household.

The table gives it by item, for all households and by band of total monthly household income.

The table is the yardstick for our own reading of the survey microdata: rebuilt
from the microdata with the survey weights, the all-households figures must come
out the same.

Two layouts:
- 2008-2023 (.xls): code | label | All households | income bands ...; the rows come in
  blocks by how the goods were acquired, each opened by a total row (code 00, or blank):
  "TOTAL CONSUMPTION", "TOTAL PURCHASES", "FROM OWN PRODUCTION", ...
- 2024 on (.xlsx): YEAR | digits | code | label | way of acquisition (1 = purchases) |
  All households | income bands ...

Only purchases are read: they are what the microdata's "A" columns hold.

- class `Table103` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L36)): One year's table 1.03: households and monthly purchases per item, for all households and each income band.
- `parse(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L77)): `year`: the survey year, from the file's original name (older titles don't state it). · tests: unit 3

**Tests:** 92 lines with code: run by unit tests 63, by integration tests only 0, imported only 22, no test 7 (lines [57](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L57), [70](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L70), [73–74](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L73-L74), [135–137](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/hbs_tables.py#L135-L137)).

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

[src/traceconomics/sources/elstat/history.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/history.py)

Past years of the CPI's table 07, fetched once from ELSTAT's archived month pages.

Table 07 (monthly sub-indices of every CPI item, with that year's weights)
gets a new document ID each year, and only the current year is listed on the
live publication page. Earlier years are listed on the archived page for each
month, e.g. /publication/DKT87/2015-M12. ELSTAT re-issued all years from 2010
in the COICOP 2018 classification with 2020=100, which is the form we need;
each fetched file is checked for that.

This is a one-off, so it is deliberately slow: one request at a time with a
long pause, and nothing already archived is fetched again.

- `table07_doc(page, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/history.py#L27)): (document ID, title) of the given year's table 07 on an archived month page. · tests: unit 1, integration 5
- `check_table07(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/history.py#L41)): Problems that mean the file isn't the COICOP 2018, 2020=100 table for that year. · tests: unit 3, integration 3
- `fetch_years(ctx, years)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/history.py#L63)): Archive each year's month page and table 07 (English and Greek). · tests: integration 5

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

[src/traceconomics/sources/elstat/original07.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/original07.py)

Read ELSTAT's original (pre-recode) CPI table VII, as published for 2008-2010 (Greek files).

Before the 2026 re-issue in COICOP 2018, table VII listed the year's monthly index for every item
in ELSTAT's old national code list (ECOICOP version 1 subclasses, a few split into 6-digit
items), with the item weights and the annual average. Layout:

```text
row 0   title, naming the base ("Έτος βάσης : 2009=100,0")
row 2   headers: codes | items | weights (per mille) | 1 ... 12 | annual average ("ΜΕΣΟΣ")
then    item rows; division headings without numbers; the overall index on a row labelled
        "Γ.Δ.Τ.Κ." (or "ΓΕΝΙΚΟΣ ...") with no code
```

The files survive in the Wayback Machine's copy of ELSTAT's old site; the archive keeps them as
`elstat/cpi07-original-YYYY`.

- class `Original07` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/original07.py#L32)): One year's original table VII: each item's weight (per mille), monthly index, annual average and label.
- `parse(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/original07.py#L52)): Read one year's original table VII (`.xls`); its title must name `year` and the base year. · tests: unit 4

**Tests:** 49 lines with code: run by unit tests 29, by integration tests only 0, imported only 19, no test 1 (lines [73](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/original07.py#L73)).

<details><summary>Test cases that run it: unit 4</summary>

Unit:

- [PY-ORIG-007](Tests-pytest#py-orig-007) a published Greek table VII is read item by item
- [PY-ORIG-008](Tests-pytest#py-orig-008) a table whose title names another year is refused
- [PY-ORIG-009](Tests-pytest#py-orig-009) the reader follows the original files' layout
- [PY-ORIG-010](Tests-pytest#py-orig-010) a file that isn't a whole table VII is refused, never guessed

</details>

## `traceconomics.sources.elstat.parse`

[src/traceconomics/sources/elstat/parse.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py)

Read ELSTAT's CPI table 07: one year's index for every item, with that year's weights.

One file per year (2010 onward, re-issued in COICOP 2018 with 2020=100),
in English and in Greek. `.xls` up to 2025, `.xlsx` from 2026. The layout:

```text
row 1   title, naming the year ("... for 2025 (Base year: 2020=100,0)")
row 3   headers: COICOP18 code | label | Weights (‰) | DEC-2024 | JAN ... DEC | ANNUAL AVERAGE
then    one row per item, grouped by division with blank and heading rows between,
        the divisions repeated in a summary block at the end, and the overall
        index on a row with no code.
```

The December column (the link month) is there from 2014 only; for 2010-2013
the previous December is in the previous year's file, on the same base.
Weights are per mille of the whole basket at every level; indices and weights
are kept at the full precision of the file.

- class `Table07` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L69)): One year's table 07: weights (per mille), monthly indices, annual averages and labels per COICOP 2018 code. · tests: unit 1, integration 1
  - `rows()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L82)): Long form: (freq, unit, code, ref\_period, value). · tests: unit 1, integration 1
- `parse(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L126)): Read one year's table 07 (`.xls` or `.xlsx`, English or Greek); the year and language come from its title. · tests: unit 5, integration 3

**Tests:** 109 lines with code: run by unit tests 78, by integration tests only 0, imported only 28, no test 3 (lines [123](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L123), [150](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L150), [159](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/parse.py#L159)).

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

[src/traceconomics/sources/elstat/table05.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/table05.py)

Read ELSTAT's CPI table 05: the overall index and its twelve-month rate of change, 1959 on.

One file, overwritten every month (`.xlsx`). ELSTAT's own annual inflation rate, as it publishes
it: the site shows it next to the rate we compute from table 07's index levels, and the two are
compared at full precision. The layout, one sheet:

```text
row 1   title, naming the last year and month ("... during the years 1959-2026 (September)")
row 2   the base year ("Base Year :2020=100,0")
then    blocks of eight years side by side, one after the other:
          a row of years, spaced out (" 1 9 5 9 ", "2 0 0 7"), one per pair of columns
          a header row: Month | Index | Rate of change | Index | Rate of change | ...
          a blank row, then months 1 to 12, then " Annual average"
        the last block has empty columns for the years still to come.
```

Rates are fractions (0.05 is 5%), kept as the file holds them, at full precision. Months after the
latest are empty. Cells outside the blocks are ignored: the file has at least one stray number
between two blocks.

- class `Table05` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/table05.py#L58)): Table 05 as read: the overall CPI (2020=100) and its twelve-month rate, by month and as annual averages. · tests: integration 1
  - `rows()` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/table05.py#L67)): Long form: (freq, unit, ref\_period, value). · tests: integration 1
- `parse(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/table05.py#L104)): Read table 05 (`.xlsx`), every block of years, from 1959 to the latest month. · tests: unit 4, integration 1

**Tests:** 90 lines with code: run by unit tests 62, by integration tests only 5, imported only 22, no test 1 (lines [91](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/elstat/table05.py#L91)).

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

[src/traceconomics/sources/eurostat/__init__.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py)

Eurostat datasets, all countries: the HICP, the EU-SILC income limits and the consistency topic's tables.

The income limits are `ilc_di01`; the consistency topic's tables are the ones it lines up against
each other ("same question, different sources").

Each live dataset is downloaded in full (one compressed TSV file) only when
Eurostat's "last data update" time has changed since our last copy. Eurostat
keeps flash and first-final values itself (prc\_hicp\_fpd), so our copies mainly
add later revisions. The ECOICOP v1 datasets are frozen since 2025-12 and are
copied once, in case they are removed. `ilc_di01` (income by fifths and tenths, in euros and in
purchasing power standards) is checked like the HICP, on every run the job makes (a due day, or
one forced by hand): the check is one small request, and the file changes a few times a year.

The consistency topic's tables are checked the same way: household consumption by purpose
(`nama_10_co3_p3`: rent paid, CP041) and household income (`nasa_10_nf_tr`, B6G) from the
national accounts; tenure (`ilc_lvho02`) and mean income (`ilc_di03`) from EU-SILC; unemployment
from the labour force survey (`une_rt_m`, `une_rt_a`). The censuses' household tables by tenure
(2011, 2021) never change and are copied once.

- `bulk_url(dataset, api)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L59)): The URL of a dataset's whole bulk file: compressed TSV, all countries. · tests: unit 1, integration 33
- `dataflow_url(dataset, api, agency)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L64)): The URL of a dataset's dataflow description, which carries its "last data update" time. · tests: unit 2, integration 33
- `last_update(dataflow_xml)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L69)): Eurostat's "last data update" time from a dataflow description. · tests: unit 2, integration 32
- `calendar_url(today)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L75)): The URL of Eurostat's euro indicators release calendar, from 45 days before `today` to 400 days after. · tests: integration 33
- `release_dates(calendar_json)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L84)): Days with an HICP release (flash or full), from Eurostat's release calendar. · tests: unit 1, integration 32
- `calendar_content(calendar_json)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L95)): What counts as a change of the release calendar: each event's start, title and period, sorted. · tests: integration 32
- `run(ctx, state)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L102)): Fetch what changed. · tests: integration 33
- `hicp_updated(archive, http)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L140)): The first HICP dataset whose "last data update" moved since our copy, as a one-item list. · tests: integration 1
- `check_and_fetch(ctx, dataset, *, source, api, agency)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L157)): Download `dataset` in full only if its "last data update" changed since our copy. · tests: unit 2, integration 33

**Tests:** 88 lines with code: run by unit tests 23, by integration tests only 37, imported only 24, no test 4 (lines [112–113](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L112-L113), [150](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L150), [154](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/__init__.py#L154)).

<details><summary>Test cases that run it: unit 5, integration 33</summary>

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
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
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

## `traceconomics.sources.eurostat.parse`

[src/traceconomics/sources/eurostat/parse.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/parse.py)

Read Eurostat's bulk TSV files (one per dataset, all countries) into long form.

The format: the first column holds the series key, comma-separated, under a
header like `freq,unit,coicop18,geo\TIME_PERIOD`; then one column per period.
A cell is a number, a number and flags (`105.23 d`), or `:` for no value,
possibly with flags (`: u`). Empty cells with flags are kept, without a value.

A file has tens of millions of cells, so the work is done in DuckDB SQL
rather than row by row in Python.

The output keeps each value exactly as published (`value_text`) next to the
number, and the flags as published. Two codes are translated on the way in:
countries to ISO 3166 (Greece is EL at Eurostat, GR here), and spending
categories without Eurostat's "CP" prefix, with all items as TOTAL.

- class `Parsed` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/parse.py#L44)): One bulk file parsed into a DuckDB table: the table's name, its counts and its first and last period.
- `header(path)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/parse.py#L54)): (key dimensions, periods) from the first line of a bulk file. · tests: unit 11, integration 20
- `parse(con, path, spec, table)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/parse.py#L64)): Parse one bulk file into `table` (replaced if it exists). · tests: unit 11, integration 20

**Tests:** 81 lines with code: run by unit tests 56, by integration tests only 0, imported only 24, no test 1 (lines [139](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/eurostat/parse.py#L139)).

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

[src/traceconomics/sources/oet_local.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/oet_local.py)

Read the weights tables that the local survey run writes (source `oet-local`) into the store.

The archived files are wide CSV tables, opened by `#` lines (their provenance). In the store each
value is its own row, keyed by the table's dimensions plus a `measure` column: `share`, `se`,
`n_households_unweighted`, `reliability` for the weights; `n_households`, `households_weighted`,
`people_weighted`, `uncovered_purchases_share`, `se_design` for the groups; `limit`, `se`,
`se_design` for the income limits; for the household types ours and ELSTAT's counts
and shares, the households both place alike (`agreement`) and `elstat_status`. Text values ("&lt;20",
"suppressed") stay in `value_text` with no number. Standard library only: the store is built
without the microdata tools installed.

- `rows(path, fmt)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/oet_local.py#L94)): (\*dims, measure, ref\_period, value\_text, value) for every value in the file. · tests: unit 13, integration 2

**Tests:** 36 lines with code: run by unit tests 25, by integration tests only 0, imported only 10, no test 1 (lines [112](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/oet_local.py#L112)).

<details><summary>Test cases that run it: unit 13, integration 2</summary>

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

Integration:

- [PY-OETLOCAL-004](Tests-pytest#py-oetlocal-004) archived weights and groups tables reach the store
- [PY-OETLOCAL-016](Tests-pytest#py-oetlocal-016) a limits file with no rows withdraws the year's earlier limits, rather than failing

</details>

## `traceconomics.sources.terms`

[src/traceconomics/sources/terms.py](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/terms.py)

The publishers' reuse terms, watched for changes.

Everything we publish relies on these terms, so a change must be read by a
person before the next release. The archive keeps every version of a page whose
visible text changed, as fetched. The alert compares only the block that holds the
terms: publishers' pages also carry menus and maintenance banners, and an alert
for every banner trains the reader to skip the one that matters. A change outside
the block is still reported, as a note.

- `run(ctx)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/terms.py#L50)): Fetch every watched terms page; alert when a new copy's terms block changed or can't be found. · tests: integration 33
- `compare(old, new, block)` ([source](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/terms.py#L81)): Whether the new copy's terms block is 'same', 'changed' or 'missing'. · tests: unit 6, integration 2

**Tests:** 25 lines with code: run by unit tests 6, by integration tests only 12, imported only 6, no test 1 (lines [69](https://github.com/agardelakos/traceconomics/blob/8eb9621537ef23366478bcab70608c4ce56f74e5/src/traceconomics/sources/terms.py#L69)).

<details><summary>Test cases that run it: unit 6, integration 33</summary>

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
- [PY-JOB-009](Tests-pytest#py-job-009) a run with failures doesn't count as a good run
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
