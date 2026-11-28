# Code map

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`9033836`](https://github.com/agardelakos/traceconomics/commit/9033836dd3863687364b72415d480463a479d1e6). Part of the [testing showcase](Testing-showcase): which tests run each line of the code, from the last coverage run on `main`. What the code is for is the [code reference](Code).

What the tests run comes from the coverage of commit [`fe512b5`](https://github.com/agardelakos/traceconomics/commit/fe512b51e201161d517e4e7e0ce91e5b4fb32c65), an earlier commit than this page's: the code may have moved since. A test that runs a line doesn't always check it.

A line is *run by a test* when a test's own work runs it. Lines that run only while the tests are being loaded (imports, `def` and `class` lines, constants) are *imported only*: the README's coverage badge counts those as covered, so its figure is higher.

| Package | What it is for | Lines with code | Run by a test | Imported only | No test |
|---|---|--:|--:|--:|--:|
| [Top-level modules](Code-map-top-level) | The modules directly in the package: the command line, the job, releases. | 2,769 | 2,162 (78%) | 538 (19%) | 69 (2%) |
| [`traceconomics.archive`](Code-map-archive) | The raw archive: every source file exactly as received, kept for good. | 171 | 110 (64%) | 59 (35%) | 2 (1%) |
| [`traceconomics.data`](Code-map-data) | The package's reference data files (TOML and CSV), read through `importlib.resources`. | 0 | 0 | 0 | 0 |
| [`traceconomics.engine`](Code-map-engine) | The aggregation engine: weights and item price indices in, an aggregate index out. | 123 | 82 (67%) | 41 (33%) | 0 (0%) |
| [`traceconomics.export`](Code-map-export) | Published files: what the website and downloads read. | 518 | 407 (79%) | 100 (19%) | 11 (2%) |
| [`traceconomics.local`](Code-map-local) | Code that reads microdata and therefore runs only on the owner's machine. | 1,707 | 1,198 (70%) | 487 (29%) | 22 (1%) |
| [`traceconomics.module1`](Code-map-module1) | Module 1: inflation by household group, built from the store and the local weights. | 1,265 | 975 (77%) | 266 (21%) | 24 (2%) |
| [`traceconomics.module5`](Code-map-module5) | Consistency of official figures: checks whether the official figures add up. | 362 | 241 (67%) | 120 (33%) | 1 (<1%) |
| [`traceconomics.references`](Code-map-references) | The bibliography: every source the published numbers and their method rely on. | 29 | 28 (97%) | 0 (0%) | 1 (3%) |
| [`traceconomics.sources`](Code-map-sources) | Source adapters: how each publisher's files are found and fetched. | 1,086 | 755 (70%) | 302 (28%) | 29 (3%) |
| [`traceconomics.store`](Code-map-store) | The observation store: a cache of every parsed value, rebuilt from the raw archive. | 258 | 190 (74%) | 63 (24%) | 5 (2%) |
| [`traceconomics.validate`](Code-map-validate) | Checks of our arithmetic against official figures. | 159 | 98 (62%) | 55 (35%) | 6 (4%) |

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
| Top-level modules | 2,769 | 59% | 19% | 19% | 2% |
| traceconomics.archive | 171 | 60% | 5% | 35% | 1% |
| traceconomics.engine | 123 | 67% |  | 33% |  |
| traceconomics.export | 518 | 14% | 64% | 19% | 2% |
| traceconomics.local | 1,707 | 52% | 18% | 29% | 1% |
| traceconomics.module1 | 1,265 | 62% | 15% | 21% | 2% |
| traceconomics.module5 | 362 | 62% | 4% | 33% | <1% |
| traceconomics.references | 29 | 10% | 86% |  | 3% |
| traceconomics.sources | 1,086 | 43% | 27% | 28% | 3% |
| traceconomics.store | 258 | 16% | 58% | 24% | 2% |
| traceconomics.validate | 159 | 7% | 55% | 35% | 4% |

| Front end | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| lib | 658 | 86% | 13% | <1% | 1% |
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
| Top-level modules | 59% | 35% |
| traceconomics.archive | 60% | 58% |
| traceconomics.engine | 67% | 63% |
| traceconomics.export | 14% | 76% |
| traceconomics.local | 52% | 27% |
| traceconomics.module1 | 62% | 46% |
| traceconomics.module5 | 62% | 44% |
| traceconomics.references | 10% | 97% |
| traceconomics.sources | 43% | 60% |
| traceconomics.store | 16% | 72% |
| traceconomics.validate | 7% | 62% |

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-heat-front-dark.svg"><img src="code-map-heat-front-light.svg" alt="Heatmap: the share of each front-end area&#x27;s lines each suite runs" width="880"></picture>

| Front end | Vitest unit | Vitest integration | Playwright | Selenium |
|---|--:|--:|--:|--:|
| lib | 86% | 29% | 9% | 9% |
| scripts | 0% | 0% | 98% | 98% |
| lib/engine | 88% | 85% | 83% | 83% |
| pages | 0% | 0% | 100% | 100% |
| components | 0% | 0% | 100% | 100% |
| layouts | 0% | 0% | 100% | 100% |

### Playwright and Selenium compared

The two browser suites test the same pages. Lines one of them runs and the other doesn't, by folder; each file's lines are on [Front end (site)](Code-map-site#playwright-and-selenium-compared).

| Folder | Lines | Playwright runs, Selenium doesn't | Selenium runs, Playwright doesn't |
|---|--:|--:|--:|
| lib | 658 | 0 | 0 |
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
