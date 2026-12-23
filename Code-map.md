# Code map

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81). Part of the [testing showcase](Testing-showcase): which tests run each line of the code, from the last coverage run on `main`. What the code is for is the [code reference](Code).

What the tests run comes from the coverage of commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81). A test that runs a line doesn't always check it.

A line is *run by a test* when a test's own work runs it. Lines that run only while the tests are being loaded (imports, `def` and `class` lines, constants) are *imported only*: the README's coverage badge counts those as covered, so its figure is higher.

| Package | What it is for | Lines with code | Run by a test | Imported only | No test |
|---|---|--:|--:|--:|--:|
| [Top-level modules](Code-map-top-level) | The modules directly in the package: the command line, the job, releases. | 3,027 | 2,384 (79%) | 573 (19%) | 70 (2%) |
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
| Top-level modules | 3,027 | 60% | 19% | 19% | 2% |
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
| lib/pagefinder | 497 | 95% |  |  | 5% |
| scripts | 477 |  |  | 98% | 2% |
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
| lib/pagefinder | 95% | 0% | 60% | 8% |
| scripts | 0% | 0% | 98% | 92% |
| lib/engine | 88% | 85% | 83% | 83% |
| pages | 0% | 0% | 100% | 100% |
| components | 0% | 0% | 100% | 100% |
| layouts | 0% | 0% | 100% | 100% |

### Playwright and Selenium compared

The two browser suites test the same pages. Lines one of them runs and the other doesn't, by folder; each file's lines are on [Front end (site)](Code-map-site#playwright-and-selenium-compared).

| Folder | Lines | Playwright runs, Selenium doesn't | Selenium runs, Playwright doesn't |
|---|--:|--:|--:|
| lib | 672 | 0 | 0 |
| lib/pagefinder | 497 | 258 | 0 |
| scripts | 477 | 29 | 0 |
| lib/engine | 92 | 0 | 0 |
| pages | 21 | 0 | 0 |
| components | 4 | 0 | 0 |
| layouts | 1 | 0 | 0 |


## Unit and integration tests that run no package code

They test helpers under `tests/` (the made-up site data, the bibliography's reader), or run the package in a separate process, which the coverage doesn't follow.

- [PY-HBEAT-006](Tests-pytest#py-hbeat-006) the watchdog's verdict on a heartbeat (unit)
- [PY-JOB-050](Tests-pytest#py-job-050) no adapter appends to a run's failures directly (integration)
- [PY-PAGECOV-001](Tests-pytest#py-pagecov-001) Each Selenium test's coverage is taken before every navigation and click, and written per test (unit)
- [PY-PF-001](Tests-pytest#py-pf-001) The catalog lists every sitemap page by its path without language, with Explore's and the calculator's settings (unit)
- [PY-PF-002](Tests-pytest#py-pf-002) Building the catalog twice from one build gives the same text (unit)
- [PY-PF-003](Tests-pytest#py-pf-003) A build missing a language of a page, or with an unclear default, is refused (unit)
- [PY-PF-004](Tests-pytest#py-pf-004) Comparing two catalogs lists added pages and changed settings, not titles (unit)
- [PY-PF-006](Tests-pytest#py-pf-006) An answer's shape is checked: statuses, pages from the catalog, reasons from the list, settings' types (unit)
- [PY-PF-007](Tests-pytest#py-pf-007) Two answers are the same when only the order of their groups differs, and not otherwise (unit)
- [PY-PF-008](Tests-pytest#py-pf-008) A set of well-formed cases, with an invariance and a directional pair, passes (unit)
- [PY-PF-009](Tests-pytest#py-pf-009) Each kind of broken case is reported with its ID and what is wrong (unit)
- [PY-PF-010](Tests-pytest#py-pf-010) Broken pairs, reused or retired IDs and repeated questions are reported (unit)
- [PY-PF-011](Tests-pytest#py-pf-011) A case's split comes from its ID, about a third go to dev, and both cases of a pair share one split (unit)
- [PY-PF-013](Tests-pytest#py-pf-013) Greek with or without accents and the common Greeklish spellings reduce to one skeleton (unit)
- [PY-PF-014](Tests-pytest#py-pf-014) Two words match when equal, a Greek ending apart, plural, or one typo apart, and not otherwise (unit)
- [PY-PF-015](Tests-pytest#py-pf-015) A phrase matches its words in order, at most three words apart, never across a negator, and "=" words exactly (unit)
- [PY-PF-016](Tests-pytest#py-pf-016) The lexicon takes group names, glossary terms, method titles, page titles and menu labels from the site (unit)
- [PY-PF-017](Tests-pytest#py-pf-017) Another country, the future, an uncovered subject, a missing group, a region and an early year get their status and reason (unit)
- [PY-PF-018](Tests-pytest#py-pf-018) My own goes to the calculator, which group to the groups page, what is to the glossary, how/why to the method, a title to its page (unit)
- [PY-PF-019](Tests-pytest#py-pf-019) Explore's answer has exactly the groups and settings named, defaults left out (unit)
- [PY-PF-020](Tests-pytest#py-pf-020) Chatter, noise and numbers are not questions; a real question with instructions gets the real question's answer (unit)
- [PY-PF-022](Tests-pytest#py-pf-022) An answer is checked field by field: an exact match, a wrong page, a wrong setting, a wrong refusal (unit)
- [PY-PF-023](Tests-pytest#py-pf-023) The Wilson interval equals a hand calculation and never leaves 0–100% (unit)
- [PY-PF-024](Tests-pytest#py-pf-024) The score splits accuracy by slice and language, counts consistent pairs apart from right ones, and tabulates statuses (unit)
- [PY-PF-025](Tests-pytest#py-pf-025) Running a finder over one split twice gives the same bytes, with only that split's cases, in ID order (unit)
- [PY-PF-026](Tests-pytest#py-pf-026) A run on the test split is refused unless it names the review gate it is for (unit)
- [PY-PF-027](Tests-pytest#py-pf-027) The heads' outputs come from the catalog: every page found, the stand-in pages closest, every reason, every group, setting and start (unit)
- [PY-PF-028](Tests-pytest#py-pf-028) Every answer the catalog allows survives encoding and decoding unchanged, and is well formed (unit)
- [PY-PF-029](Tests-pytest#py-pf-029) Whatever the heads output, the decoded answer keeps only what its page reads, within the limits (unit)
- [PY-PF-031](Tests-pytest#py-pf-031) Greeklish uses the readers' spellings, one style per question, and a typo changes one word by one letter (unit)
- [PY-PF-032](Tests-pytest#py-pf-032) A question generated twice keeps one copy; one generated with two answers is dropped entirely (unit)
- [PY-PF-033](Tests-pytest#py-pf-033) The leakage test flags a training question equal to or near an evaluation question, by skeleton, and nothing else (unit)
- [PY-PF-036](Tests-pytest#py-pf-036) The JSON schema for a generative model admits every answer the catalog allows and refuses impossible ones (unit)
- [PY-PF-038](Tests-pytest#py-pf-038) McNemar's exact test counts the questions only one finder gets right and gives the binomial p-value (unit)
- [PY-PF-039](Tests-pytest#py-pf-039) The cascade takes the first finder's answer when it refuses and the second's otherwise, rescored (unit)
- [PY-PF-040](Tests-pytest#py-pf-040) A run with the reference's score passes, also with other answers that cost nothing, and a better slice is noted (unit)
- [PY-PF-041](Tests-pytest#py-pf-041) One more wrong answer in one slice fails the gate and names the slice, even when another slice gains as much (unit)
- [PY-PF-042](Tests-pytest#py-pf-042) The gate's command exits 0 on a run like its reference and 1 on a worse one, and says why (unit)
- [PY-PF-043](Tests-pytest#py-pf-043) Another finder version, another split, a question added, or a question's answer edited fails the gate (unit)
- [PY-PF-044](Tests-pytest#py-pf-044) A malformed answer fails the gate even when the score holds (unit)
- [PY-PF-047](Tests-pytest#py-pf-047) Two folders whose runs differ only in the run date are the same, and the command exits 0 (unit)
- [PY-PF-048](Tests-pytest#py-pf-048) One answer that differs between the machines fails the comparison and is named, even with the same score (unit)
- [PY-PF-049](Tests-pytest#py-pf-049) A run only one machine wrote, a difference outside the answers, or two empty folders fail the comparison (unit)
- [PY-PF-050](Tests-pytest#py-pf-050) The page-list check passes on the build its catalog came from and fails, saying to retrain, when a page is gone (unit)
- [PY-PF-051](Tests-pytest#py-pf-051) The ML Test Score is the lowest section's sum, not the average or the total (unit)
- [PY-PF-052](Tests-pytest#py-pf-052) A missing test, points the rubric doesn't have, or a score without a reason is refused (unit)
- [PY-PF-053](Tests-pytest#py-pf-053) A generated table is padded to its widest cell, numbers to the right (unit)
- [PY-PF-055](Tests-pytest#py-pf-055) A menu label, an everyday word or a place typed alone finds its page; a product's price gets the closest page, not the answer (unit)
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
