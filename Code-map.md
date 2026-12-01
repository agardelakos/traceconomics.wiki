# Code map

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074). Part of the [testing showcase](Testing-showcase): which tests run each line of the code, from the last coverage run on `main`. What the code is for is the [code reference](Code).

What the tests run comes from the coverage of commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074). A test that runs a line doesn't always check it.

A line is *run by a test* when a test's own work runs it. Lines that run only while the tests are being loaded (imports, `def` and `class` lines, constants) are *imported only*: the README's coverage badge counts those as covered, so its figure is higher.

| Package | What it is for | Lines with code | Run by a test | Imported only | No test |
|---|---|--:|--:|--:|--:|
| [Top-level modules](Code-map-top-level) | The modules directly in the package: the command line, the job, releases. | 2,979 | 2,347 (79%) | 563 (19%) | 69 (2%) |
| [`traceconomics.archive`](Code-map-archive) | The raw archive: every source file exactly as received, kept for good. | 171 | 110 (64%) | 59 (35%) | 2 (1%) |
| [`traceconomics.consistency`](Code-map-consistency) | Consistency of official figures: checks whether the official figures add up. | 366 | 243 (66%) | 122 (33%) | 1 (<1%) |
| [`traceconomics.data`](Code-map-data) | The package's reference data files (TOML and CSV), read through `importlib.resources`. | 0 | 0 | 0 | 0 |
| [`traceconomics.engine`](Code-map-engine) | The aggregation engine: weights and item price indices in, an aggregate index out. | 125 | 82 (66%) | 43 (34%) | 0 (0%) |
| [`traceconomics.export`](Code-map-export) | Published files: what the website and downloads read. | 516 | 404 (78%) | 101 (20%) | 11 (2%) |
| [`traceconomics.group_inflation`](Code-map-group_inflation) | Inflation by household group, built from the store and the local weights. | 1,271 | 974 (77%) | 273 (21%) | 24 (2%) |
| [`traceconomics.local`](Code-map-local) | Code that reads microdata and therefore runs only on the owner's machine. | 1,792 | 1,241 (69%) | 528 (29%) | 23 (1%) |
| [`traceconomics.references`](Code-map-references) | The bibliography: every source the published numbers and their method rely on. | 30 | 29 (97%) | 0 (0%) | 1 (3%) |
| [`traceconomics.sources`](Code-map-sources) | Source adapters: how each publisher's files are found and fetched. | 1,153 | 804 (70%) | 320 (28%) | 29 (3%) |
| [`traceconomics.store`](Code-map-store) | The observation store: a cache of every parsed value, rebuilt from the raw archive. | 260 | 190 (73%) | 65 (25%) | 5 (2%) |
| [`traceconomics.validate`](Code-map-validate) | Checks of our arithmetic against official figures. | 162 | 100 (62%) | 56 (35%) | 6 (4%) |

The site's own code, file by file: [Front end (site)](Code-map-site).

## The map

Each line with code counts once, for the first of these that holds (the README's coverage badges count the same way, except that they count *imported* lines for the layer of the file being loaded):

| Status | Colour | The line |
|---|---|---|
| **unit** | blue | a unit test runs it directly (pytest, or Vitest's unit files) |
| **integration** | orange | only tests that run it with its real neighbours: files on disk, the store, the generated data |
| **e2e** | green | front end only: only Playwright reaches it, through the built site |
| **imported** | dark grey | back end only: it ran only while test files were being loaded (imports, `def` lines) |
| **none** | light grey | no test runs it |

The Selenium suite tests the same pages as Playwright with another tool, so it isn't one of the layers; it has its own column below. The charts' numbers are in the table under each one.

### Lines per area

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-overview-dark.svg"><img src="code-map-overview-light.svg" alt="Stacked bars: the lines of each area of the code, by status" width="880"></picture>

| Back end | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| Top-level modules | 2,979 | 60% | 19% | 19% | 2% |
| traceconomics.archive | 171 | 60% | 5% | 35% | 1% |
| traceconomics.consistency | 366 | 62% | 4% | 33% | <1% |
| traceconomics.engine | 125 | 66% |  | 34% |  |
| traceconomics.export | 516 | 15% | 64% | 20% | 2% |
| traceconomics.group\_inflation | 1,271 | 62% | 15% | 21% | 2% |
| traceconomics.local | 1,792 | 55% | 15% | 29% | 1% |
| traceconomics.references | 30 | 10% | 87% |  | 3% |
| traceconomics.sources | 1,153 | 40% | 30% | 28% | 3% |
| traceconomics.store | 260 | 16% | 57% | 25% | 2% |
| traceconomics.validate | 162 | 7% | 55% | 35% | 4% |

| Front end | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| lib | 672 | 86% | 12% | <1% | 1% |
| scripts | 438 |  |  | 98% | 2% |
| lib/engine | 92 | 88% | 12% |  |  |
| pages | 21 |  |  | 100% |  |
| components | 4 |  |  | 100% |  |
| layouts | 1 |  |  | 100% |  |

### Which suites run each area

A different count: each cell is the share of the area's lines that suite runs at all, so a line run by several suites counts in each.

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-heat-back-dark.svg"><img src="code-map-heat-back-light.svg" alt="Heatmap: the share of each back-end area&#x27;s lines each layer runs" width="880"></picture>

| Back end | pytest unit | pytest integration |
|---|--:|--:|
| Top-level modules | 60% | 35% |
| traceconomics.archive | 60% | 58% |
| traceconomics.consistency | 62% | 45% |
| traceconomics.engine | 66% | 62% |
| traceconomics.export | 15% | 75% |
| traceconomics.group\_inflation | 62% | 46% |
| traceconomics.local | 55% | 26% |
| traceconomics.references | 10% | 97% |
| traceconomics.sources | 40% | 61% |
| traceconomics.store | 16% | 71% |
| traceconomics.validate | 7% | 62% |

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-heat-front-dark.svg"><img src="code-map-heat-front-light.svg" alt="Heatmap: the share of each front-end area&#x27;s lines each suite runs" width="880"></picture>

| Front end | Vitest unit | Vitest integration | Playwright | Selenium |
|---|--:|--:|--:|--:|
| lib | 86% | 28% | 9% | 9% |
| scripts | 0% | 0% | 98% | 98% |
| lib/engine | 88% | 85% | 83% | 83% |
| pages | 0% | 0% | 100% | 100% |
| components | 0% | 0% | 100% | 100% |
| layouts | 0% | 0% | 100% | 100% |

### Playwright and Selenium compared

The two browser suites test the same pages. Lines one of them runs and the other doesn't, by folder; each file's lines are on [Front end (site)](Code-map-site#playwright-and-selenium-compared).

| Folder | Lines | Playwright runs, Selenium doesn't | Selenium runs, Playwright doesn't |
|---|--:|--:|--:|
| lib | 672 | 0 | 0 |
| scripts | 438 | 2 | 0 |
| lib/engine | 92 | 0 | 0 |
| pages | 21 | 0 | 0 |
| components | 4 | 0 | 0 |
| layouts | 1 | 0 | 0 |


## Unit and integration tests that run no package code

They test helpers under `tests/` (the made-up site data, the bibliography's reader), or run the package in a separate process, which the coverage doesn't follow.

- [PY-HBEAT-006](Tests-pytest#py-hbeat-006) the watchdog's verdict on a heartbeat (unit)
- [PY-JOB-050](Tests-pytest#py-job-050) no adapter appends to a run's failures directly (integration)
- [PY-PAGECOV-001](Tests-pytest#py-pagecov-001) Each Selenium test's coverage is taken before every navigation and click, and written per test (unit)
- [PY-REFS-001](Tests-pytest#py-refs-001) the bibliography's keys are many and tidy (unit)
- [PY-REFS-002](Tests-pytest#py-refs-002) every entry has a title, an author and a way to find it (unit)
- [PY-SELSRV-001](Tests-pytest#py-selsrv-001) the server's blank page runs nothing and names an empty icon; the build is served as it is (unit)
- [PY-SITEDATA-002](Tests-pytest#py-sitedata-002) the country card's two rates are for the same month and agree (integration)
- [PY-SITEDATA-003](Tests-pytest#py-sitedata-003) the made-up baskets take the special paths (integration)
- [PY-SITEDATA-004](Tests-pytest#py-sitedata-004) the made-up HICP ends a month earlier, and the availability table says why (integration)
- [PY-SITEDATA-005](Tests-pytest#py-sitedata-005) each made-up data state's prices and surveys end where the state says (integration)
- [PY-SITEDATA-006](Tests-pytest#py-sitedata-006) generating another state or value set leaves the module on the defaults, even when it fails (integration)
- [PY-SITEDATA-008](Tests-pytest#py-sitedata-008) the second value set gives the same shapes with other numbers of every kind (integration)
- [PY-TABLES-001](Tests-pytest#py-tables-001) every module the table-building code imports is in its fingerprint or exempted with a reason (unit)
- [PY-TABLES-002](Tests-pytest#py-tables-002) every data file named in the fingerprinted code is in the fingerprint (unit)

## Test runs without a case

None: every test that runs package code has its case.
