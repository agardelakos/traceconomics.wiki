# `traceconomics.sources`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`c7b9899`](https://github.com/agardelakos/traceconomics/commit/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8).

What the tests run, module by module: [Code map: `traceconomics.sources`](Code-map-sources).

[Code reference](Code) · [`traceconomics.sources`](#traceconomicssources) · [`traceconomics.sources.aade`](#traceconomicssourcesaade) · [`traceconomics.sources.aade.parse`](#traceconomicssourcesaadeparse) · [`traceconomics.sources.base`](#traceconomicssourcesbase) · [`traceconomics.sources.ec_empl`](#traceconomicssourcesec_empl) · [`traceconomics.sources.elstat`](#traceconomicssourceselstat) · [`traceconomics.sources.elstat.calendar_pdf`](#traceconomicssourceselstatcalendar_pdf) · [`traceconomics.sources.elstat.hbs_tables`](#traceconomicssourceselstathbs_tables) · [`traceconomics.sources.elstat.history`](#traceconomicssourceselstathistory) · [`traceconomics.sources.elstat.original07`](#traceconomicssourceselstatoriginal07) · [`traceconomics.sources.elstat.parse`](#traceconomicssourceselstatparse) · [`traceconomics.sources.elstat.table05`](#traceconomicssourceselstattable05) · [`traceconomics.sources.eurostat`](#traceconomicssourceseurostat) · [`traceconomics.sources.eurostat.parse`](#traceconomicssourceseurostatparse) · [`traceconomics.sources.oet_local`](#traceconomicssourcesoet_local) · [`traceconomics.sources.terms`](#traceconomicssourcesterms)

## `traceconomics.sources`

[src/traceconomics/sources/__init__.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/__init__.py)

Source adapters: how each publisher's files are found and fetched.

## `traceconomics.sources.aade`

[src/traceconomics/sources/aade/__init__.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/aade/__init__.py)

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

- `workbook_links(page_html)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/aade/__init__.py#L26)): Every yearly workbook linked from the statistics page, as absolute addresses, in page order.
- `dataset_for(url)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/aade/__init__.py#L37)): One archive dataset per workbook: `pit-<file name>`, e.g. pit-sd-fp-22f-3.

## `traceconomics.sources.aade.parse`

[src/traceconomics/sources/aade/parse.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/aade/parse.py)

AADE's yearly personal income tax statistics: table 1 (Π1), the all-regions totals.

Table 1 has one block of columns per region, each with three columns (per return, taxpayer,
spouse), and a last block "Σύνολο Περιφεριών" (all regions). We read only that block's "per
return" column ("Δήλωση"): AADE's own national totals, as published. AADE's terms forbid
modifying its information, so nothing here adds regions up or rescales a figure; the text of
each value is kept as the file holds it.

The layout checked is that of tax years 2019 to 2022 (workbooks published 2021-2024); anything
else is refused, never guessed.

- `rows(path)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/aade/parse.py#L45)): (measure, unit, ref\_period, value\_text, value) for each kept row of table 1, all regions.

## `traceconomics.sources.base`

[src/traceconomics/sources/base.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py)

What every source adapter shares: a polite HTTP client and the run context.

Polite fetching means: one request at a time, a pause between requests, a
User-Agent that names the project, retries with growing waits, and respect
for each host's robots.txt, wherever a redirect leads.

Limits, so a broken or hostile server can't fill the disk or hold the run: a download stops at a
size limit and a total deadline, and a redirect may not go from https to http.

- class `FetchError` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L39)): A download that failed after its retries, or that the host's robots.txt doesn't allow.
- class `Response` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L48)): One completed download: the URL asked for, the status, the headers worth keeping and when it ended.
  - `filename()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L61)): File name from Content-Disposition, if the server sent one.
  - `manifest()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L71)): The status and headers, as kept in a snapshot's manifest, and where a redirect led, if it did.
- class `HttpClient` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L97)): A polite HTTP client: one request at a time, a pause between them, retries, robots.txt respected.
  - `download(url, dest)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L119)): Stream a URL to a file.
  - `get_bytes(url, tmp)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L143)): Download a URL through the file `tmp` and return the response and the bytes; `tmp` is deleted.
- class `RunContext` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L213)): Everything an adapter needs for one run, plus what it reports back.
  - `fail(source, dataset, detail)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L236)): Report a failure of one archived dataset (every failure goes through here).
  - `fetch_and_store(source, dataset, url, *, ext, content_of, extra)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L241)): Download a URL and store it.
- `guess_ext(resp)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/base.py#L292)): A file extension for a download: from the server's file name, else from its content type, else empty.

## `traceconomics.sources.ec_empl`

[src/traceconomics/sources/ec_empl.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/ec_empl.py)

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

- `run(ctx)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/ec_empl.py#L25)): Fetch each LMP table in full, but only if its "last data update" changed since the archived copy.

## `traceconomics.sources.elstat`

[src/traceconomics/sources/elstat/__init__.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py)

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

Between release days the daily check (`check`) downloads the CPI and HICP pages and every
document they list each day, and the survey's page once a week, so a file corrected in place is
archived the day after, before the next release overwrites it.

- `doc_url(doc, locale)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L56)): Download URL for a document; locale "el" gives the Greek-language file under the same ID.
- `document_links(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L69)): (document ID, title) for every document a publication page lists, in page order.
- `page_content(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L79)): What counts as a change on a publication page: its documents and their titles.
- `topic_of(name)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L84)): The topic (cpi, hicp, hbs) a calendar row's indicator name belongs to, or None.
- class `CalendarPage` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L110)): The release calendar page's rows: those with a readable date, and those without one.
- `read_calendar(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L132)): The calendar page's rows, and the rows whose date can't be read (never dropped silently).
- `calendar_entries(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L142)): (release date, indicator, reference period) for each row of the release calendar.
- `release_dates(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L156)): Release dates per topic (cpi, hicp, hbs) from the calendar page.
- `calendar_content(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L161)): The calendar page's readable rows as text, one per line: what counts as a change of the page.
- `calendar_pdf_links(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L167)): Year -&gt; URL of each yearly calendar PDF the calendar page links.
- class `ReleaseDays` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L178)): Release days per topic (cpi, hicp, hbs), and the years they cover in full.
- `puf_rows(page)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L187)): The catalogue's rows, e.g. 'Household Budget Survey (HBS) | 2008 - 2024'.
- `new_documents(archive, http, topic)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L289)): Document IDs the topic's page lists that the archive doesn't hold.
- class `PageRead` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L312)): What reading one publication page's documents found.
- `run(ctx, state)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L357)): Fetch everything due today.
- `check(ctx, state)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/__init__.py#L407)): The daily check between release days: each page due today, and every document it lists.

## `traceconomics.sources.elstat.calendar_pdf`

[src/traceconomics/sources/elstat/calendar_pdf.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/calendar_pdf.py)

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

- `text_lines(pdf)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/calendar_pdf.py#L44)): Every line of text in the PDF, page after page.
- `release_dates(pdf, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/calendar_pdf.py#L55)): Release days per topic (cpi, hicp, hbs) in the calendar PDF for `year`.
- `dates_from_lines(lines, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/calendar_pdf.py#L64)): Release days per topic (cpi, hicp, hbs) from the text lines of the calendar PDF for `year`.

## `traceconomics.sources.elstat.hbs_tables`

[src/traceconomics/sources/elstat/hbs_tables.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/hbs_tables.py)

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

- class `Table103` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/hbs_tables.py#L36)): One year's table 1.03: households and monthly purchases per item, for all households and each income band.
- `parse(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/hbs_tables.py#L78)): `year`: the survey year, from the file's original name (older titles don't state it).

## `traceconomics.sources.elstat.history`

[src/traceconomics/sources/elstat/history.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/history.py)

Past years of the CPI's table 07, fetched once from ELSTAT's archived month pages.

Table 07 (monthly sub-indices of every CPI item, with that year's weights)
gets a new document ID each year, and only the current year is listed on the
live publication page. Earlier years are listed on the archived page for each
month, e.g. /publication/DKT87/2015-M12. ELSTAT re-issued all years from 2010
in the COICOP 2018 classification with 2020=100, which is the form we need;
each fetched file is checked for that.

This is a one-off, so it is deliberately slow: one request at a time with a
long pause, and nothing already archived is fetched again.

- `table07_doc(page, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/history.py#L27)): (document ID, title) of the given year's table 07 on an archived month page.
- `check_table07(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/history.py#L41)): Problems that mean the file isn't the COICOP 2018, 2020=100 table for that year.
- `fetch_years(ctx, years)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/history.py#L63)): Archive each year's month page and table 07 (English and Greek).

## `traceconomics.sources.elstat.original07`

[src/traceconomics/sources/elstat/original07.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/original07.py)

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

- class `Original07` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/original07.py#L32)): One year's original table VII: each item's weight (per mille), monthly index, annual average and label.
- `parse(path, year)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/original07.py#L52)): Read one year's original table VII (`.xls`); its title must name `year` and the base year.

## `traceconomics.sources.elstat.parse`

[src/traceconomics/sources/elstat/parse.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/parse.py)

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

- class `Table07` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/parse.py#L69)): One year's table 07: weights (per mille), monthly indices, annual averages and labels per COICOP 2018 code.
  - `rows()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/parse.py#L82)): Long form: (freq, unit, code, ref\_period, value).
- `parse(path)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/parse.py#L126)): Read one year's table 07 (`.xls` or `.xlsx`, English or Greek); the year and language come from its title.

## `traceconomics.sources.elstat.table05`

[src/traceconomics/sources/elstat/table05.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/table05.py)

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

- class `Table05` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/table05.py#L58)): Table 05 as read: the overall CPI (2020=100) and its twelve-month rate, by month and as annual averages.
  - `rows()` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/table05.py#L67)): Long form: (freq, unit, ref\_period, value).
- `parse(path)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/elstat/table05.py#L104)): Read table 05 (`.xlsx`), every block of years, from 1959 to the latest month.

## `traceconomics.sources.eurostat`

[src/traceconomics/sources/eurostat/__init__.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py)

Eurostat datasets, all countries: the HICP, the EU-SILC income limits and the consistency topic's tables.

The income limits are `ilc_di01`; the consistency topic's tables are the ones it lines up against
each other ("same question, different sources").

Each live dataset is downloaded in full (one compressed TSV file) only when
Eurostat's "last data update" time has changed since our last copy. Eurostat
keeps flash and first-final values itself (prc\_hicp\_fpd), so our copies mainly
add later revisions. The ECOICOP v1 datasets are frozen since 2025-12 and are
copied once, in case they are removed. `ilc_di01` (income by fifths and tenths, in euros and in
purchasing power standards) is checked like the HICP. Every live dataset is checked on every run
the job makes (a due day, or one forced by hand) and, where the daily check is on, on every other
day too: the check is one small request, and the file is downloaded only when it changed.

The consistency topic's tables are checked the same way: household consumption by purpose
(`nama_10_co3_p3`: rent paid, CP041) and household income (`nasa_10_nf_tr`, B6G) from the
national accounts; tenure (`ilc_lvho02`) and mean income (`ilc_di03`) from EU-SILC; unemployment
from the labour force survey (`une_rt_m`, `une_rt_a`). The censuses' household tables by tenure
(2011, 2021) never change and are copied once.

- `bulk_url(dataset, api)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L60)): The URL of a dataset's whole bulk file: compressed TSV, all countries.
- `dataflow_url(dataset, api, agency)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L65)): The URL of a dataset's dataflow description, which carries its "last data update" time.
- `last_update(dataflow_xml)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L70)): Eurostat's "last data update" time from a dataflow description.
- `calendar_url(today)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L76)): The URL of Eurostat's euro indicators release calendar, from 45 days before `today` to 400 days after.
- `release_dates(calendar_json)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L85)): Days with an HICP release (flash or full), from Eurostat's release calendar.
- `calendar_content(calendar_json)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L96)): What counts as a change of the release calendar: each event's start, title and period, sorted.
- `run(ctx, state)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L103)): Fetch what changed.
- `hicp_updated(archive, http)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L141)): The first HICP dataset whose "last data update" moved since our copy, as a one-item list.
- `check_and_fetch(ctx, dataset, *, source, api, agency)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/__init__.py#L158)): Download `dataset` in full only if its "last data update" changed since our copy.

## `traceconomics.sources.eurostat.parse`

[src/traceconomics/sources/eurostat/parse.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/parse.py)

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

- class `Parsed` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/parse.py#L45)): One bulk file parsed into a DuckDB table: the table's name, its counts and its first and last period.
- `header(path)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/parse.py#L55)): (key dimensions, periods) from the first line of a bulk file.
- `parse(con, path, spec, table)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/eurostat/parse.py#L65)): Parse one bulk file into `table` (replaced if it exists).

## `traceconomics.sources.oet_local`

[src/traceconomics/sources/oet_local.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/oet_local.py)

Read the weights tables that the local survey run writes (source `oet-local`) into the store.

The archived files are wide CSV tables, opened by `#` lines (their provenance). In the store each
value is its own row, keyed by the table's dimensions plus a `measure` column: `share`, `se`,
`n_households_unweighted`, `reliability` for the weights; `n_households`, `households_weighted`,
`people_weighted`, `uncovered_purchases_share`, `se_design` for the groups; `limit`, `se`,
`se_design` for the income limits; for the household types ours and ELSTAT's counts
and shares, the households both place alike (`agreement`) and `elstat_status`. Text values ("&lt;20",
"suppressed") stay in `value_text` with no number. Standard library only: the store is built
without the microdata tools installed.

- `rows(path, fmt)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/oet_local.py#L96)): (\*dims, measure, ref\_period, value\_text, value) for every value in the file.

## `traceconomics.sources.terms`

[src/traceconomics/sources/terms.py](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/terms.py)

The publishers' reuse terms, watched for changes.

Everything we publish relies on these terms, so a change must be read by a
person before the next release. The archive keeps every version of a page whose
visible text changed, as fetched. The alert compares only the block that holds the
terms: publishers' pages also carry menus and maintenance banners, and an alert
for every banner trains the reader to skip the one that matters. A change outside
the block is still reported, as a note.

- `run(ctx)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/terms.py#L50)): Fetch every watched terms page; alert when a new copy's terms block changed or can't be found.
- `compare(old, new, block)` ([source](https://github.com/agardelakos/traceconomics/blob/c7b98995a18f7a8cb70d673e7bd003b769a9a5a8/src/traceconomics/sources/terms.py#L81)): Whether the new copy's terms block is 'same', 'changed' or 'missing'.
