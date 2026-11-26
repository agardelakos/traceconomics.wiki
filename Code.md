# Code reference

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5). Every module of the `traceconomics` package, with what its docstrings say. A page per package lists each module's docstring and its public functions and classes, each linked to its source line at that commit. Only what has no leading underscore is listed; the tests require a docstring on all of it.

What the tests run comes from the coverage of commit [`8eb9621`](https://github.com/agardelakos/traceconomics/commit/8eb9621537ef23366478bcab70608c4ce56f74e5). A test that runs a line doesn't always check it.

A line is *run by a test* when a test's own work runs it. Lines that run only while the tests are being loaded (imports, `def` and `class` lines, constants) are *imported only*: the README's coverage badge counts those as covered, so its figure is higher.

| Package | What it is for | Modules | Public functions, classes and methods | Lines with code | Run by a test | Imported only | No test |
|---|---|--:|--:|--:|--:|--:|--:|
| [Top-level modules](Code-top-level) | The modules directly in the package: the command line, the job, releases. | 20 | 120 | 2,678 | 2,085 (78%) | 521 (19%) | 72 (3%) |
| [`traceconomics.archive`](Code-archive) | The raw archive: every source file exactly as received, kept for good. | 3 | 25 | 171 | 110 (64%) | 59 (35%) | 2 (1%) |
| [`traceconomics.data`](Code-data) | The package's reference data files (TOML and CSV), read through `importlib.resources`. | 1 | 0 | 0 | 0 | 0 | 0 |
| [`traceconomics.engine`](Code-engine) | The aggregation engine: weights and item price indices in, an aggregate index out. | 4 | 16 | 123 | 82 (67%) | 41 (33%) | 0 (0%) |
| [`traceconomics.export`](Code-export) | Published files: what the website and downloads read. | 6 | 30 | 518 | 407 (79%) | 100 (19%) | 11 (2%) |
| [`traceconomics.local`](Code-local) | Code that reads microdata and therefore runs only on the owner's machine. | 18 | 109 | 1,707 | 1,198 (70%) | 487 (29%) | 22 (1%) |
| [`traceconomics.module1`](Code-module1) | Module 1: inflation by household group, built from the store and the local weights. | 15 | 99 | 1,265 | 975 (77%) | 266 (21%) | 24 (2%) |
| [`traceconomics.module5`](Code-module5) | Consistency of official figures: checks whether the official figures add up. | 7 | 33 | 362 | 241 (67%) | 120 (33%) | 1 (<1%) |
| [`traceconomics.references`](Code-references) | The bibliography: every source the published numbers and their method rely on. | 1 | 4 | 29 | 28 (97%) | 0 (0%) | 1 (3%) |
| [`traceconomics.sources`](Code-sources) | Source adapters: how each publisher's files are found and fetched. | 16 | 59 | 1,082 | 753 (70%) | 300 (28%) | 29 (3%) |
| [`traceconomics.store`](Code-store) | The observation store: a cache of every parsed value, rebuilt from the raw archive. | 5 | 13 | 258 | 190 (74%) | 63 (24%) | 5 (2%) |
| [`traceconomics.validate`](Code-validate) | Checks of our arithmetic against official figures. | 4 | 12 | 159 | 98 (62%) | 55 (35%) | 6 (4%) |

The site's own code, file by file: [Front end (site)](Code-site).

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
| Top-level modules | 2,678 | 59% | 19% | 19% | 3% |
| traceconomics.archive | 171 | 60% | 5% | 35% | 1% |
| traceconomics.engine | 123 | 67% |  | 33% |  |
| traceconomics.export | 518 | 14% | 64% | 19% | 2% |
| traceconomics.local | 1,707 | 52% | 18% | 29% | 1% |
| traceconomics.module1 | 1,265 | 62% | 15% | 21% | 2% |
| traceconomics.module5 | 362 | 62% | 4% | 33% | <1% |
| traceconomics.references | 29 | 10% | 86% |  | 3% |
| traceconomics.sources | 1,082 | 43% | 27% | 28% | 3% |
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
| Top-level modules | 59% | 34% |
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

The two browser suites test the same pages. Lines one of them runs and the other doesn't, by folder; each file's lines are on [Front end (site)](Code-site#playwright-and-selenium-compared).

| Folder | Lines | Playwright runs, Selenium doesn't | Selenium runs, Playwright doesn't |
|---|--:|--:|--:|
| lib | 658 | 0 | 0 |
| scripts | 438 | 2 | 0 |
| lib/engine | 92 | 0 | 0 |
| pages | 21 | 0 | 0 |
| components | 4 | 0 | 0 |
| layouts | 1 | 0 | 0 |


## Checks on the code itself

The `repository` layer: tests that check the repository's own files (the docstrings, the wiki pages, the lock files, the fixtures, the test tooling) and run no package code, so they appear on no module above. By test file:

- `tests/test_catalog.py`
  - [PY-CAT-001](Tests-pytest#py-cat-001) a docstring's case is read into its ID, title, steps and notes
  - [PY-CAT-002](Tests-pytest#py-cat-002) a docstring that breaks the convention is reported
  - [PY-CAT-003](Tests-pytest#py-cat-003) a case is read from Playwright annotations and from Vitest meta
  - [PY-CAT-004](Tests-pytest#py-cat-004) issue numbers are read from a reason
  - [PY-CAT-005](Tests-pytest#py-cat-005) a real pytest collection reads an outline and a test with no case
  - [PY-CAT-006](Tests-pytest#py-cat-006) tests generated by a loop in a Playwright listing become one outline
  - [PY-CAT-007](Tests-pytest#py-cat-007) a copied ID is a duplicate, not an outline
  - [PY-CAT-008](Tests-pytest#py-cat-008) a missing ID warns, and is an error only in strict files
  - [PY-CAT-009](Tests-pytest#py-cat-009) the rules that are always errors
  - [PY-CAT-010](Tests-pytest#py-cat-010) a case without a Then step is reported in a strict file
  - [PY-CAT-011](Tests-pytest#py-cat-011) browser cases mapped to one shared case pass
  - [PY-CAT-012](Tests-pytest#py-cat-012) a run record gives each test result to its case
  - [PY-CAT-013](Tests-pytest#py-cat-013) the microdata job counts as its own suite but feeds pytest cases
  - [PY-CAT-014](Tests-pytest#py-cat-014) the history keeps the newest runs and never forgets an obsolete ID
  - [PY-CAT-015](Tests-pytest#py-cat-015) the worse result of an example stands
  - [PY-CAT-016](Tests-pytest#py-cat-016) Playwright describe titles keep examples apart
  - [PY-CAT-017](Tests-pytest#py-cat-017) the catalog never loses IDs to an incomplete run
  - [PY-CAT-018](Tests-pytest#py-cat-018) a run record with an unknown trigger is refused
  - [PY-CAT-019](Tests-pytest#py-cat-019) a case's flakiness is its share of result changes
  - [PY-CAT-020](Tests-pytest#py-cat-020) the generated wiki pages replace the old ones and leave hand-written pages alone
  - [PY-CAT-021](Tests-pytest#py-cat-021) the validator runs from the command line and fails on an error
  - [PY-CAT-022](Tests-pytest#py-cat-022) release test runs are pulled from the bucket, checked and stored once
  - [PY-CAT-023](Tests-pytest#py-cat-023) a release run's meta file is checked
  - [PY-CAT-024](Tests-pytest#py-cat-024) bad objects never stop the pull
  - [PY-CAT-025](Tests-pytest#py-cat-025) runs pruned from the history are not fetched again
  - [PY-CAT-026](Tests-pytest#py-cat-026) an outline over pages takes the title given with its case
  - [PY-CAT-027](Tests-pytest#py-cat-027) an unmapped Selenium case is a warning, then an error once the mapping must be complete
  - [PY-CAT-028](Tests-pytest#py-cat-028) a mapping under the wrong suite, or naming an unknown case, is an error
  - [PY-CAT-029](Tests-pytest#py-cat-029) a shared case in one suite only needs a reason
  - [PY-CAT-030](Tests-pytest#py-cat-030) a removed test's ID becomes obsolete, and a revert takes it off the list
  - [PY-CAT-031](Tests-pytest#py-cat-031) an unreachable bucket is one problem, not a crash
  - [PY-CAT-032](Tests-pytest#py-cat-032) a repeated next-page token ends the listing
  - [PY-CAT-033](Tests-pytest#py-cat-033) each pytest case records its layer, and the wiki pages show it
  - [PY-CAT-034](Tests-pytest#py-cat-034) the mutation testing page shows the newest run, the score over time, each function and each survivor
  - [PY-CAT-035](Tests-pytest#py-cat-035) an unmapped Playwright case is a warning even when the mapping must be complete
  - [PY-CAT-036](Tests-pytest#py-cat-036) the Selenium status says whether Selenium ran on main's newest recorded run, and with what result
  - [PY-CAT-037](Tests-pytest#py-cat-037) the Selenium status lists the Playwright cases the cross-suite mapping doesn't list yet
- `tests/test_checks_page.py`
  - [PY-CHECKS-001](Tests-pytest#py-checks-001) The real registry has exactly one entry for every CI job and release step
  - [PY-CHECKS-002](Tests-pytest#py-checks-002) A new CI job or release step without an entry, or an entry without one, is reported
  - [PY-CHECKS-003](Tests-pytest#py-checks-003) Only the keys directly under `jobs:` are read as jobs
  - [PY-CHECKS-004](Tests-pytest#py-checks-004) The site checks are read from the header only, and a gap in their numbers is reported
  - [PY-CHECKS-005](Tests-pytest#py-checks-005) The repository checks are the test files marked `repository`, with their docstring's first sentence
  - [PY-CHECKS-006](Tests-pytest#py-checks-006) The registry's required checks must match the branch rules on main
  - [PY-CHECKS-007](Tests-pytest#py-checks-007) The page is not written while the registry disagrees with the sources or the rules
  - [PY-CHECKS-008](Tests-pytest#py-checks-008) The page shows every job, step, site check, repository check, gate and setting
  - [PY-CHECKS-009](Tests-pytest#py-checks-009) Stylelint appears on the page once its configuration exists
  - [PY-CHECKS-010](Tests-pytest#py-checks-010) The real page is byte-identical from run to run and holds nothing private
  - [PY-CHECKS-011](Tests-pytest#py-checks-011) The command line reads the rules from a file and writes the page
  - [PY-CHECKS-012](Tests-pytest#py-checks-012) Tags named in a source stay text, and Stylelint's opening comment describes it
- `tests/test_code_map.py`
  - [PY-CODEMAP-001](Tests-pytest#py-codemap-001) The map gives each line one status and each module and member its tests by layer
  - [PY-CODEMAP-002](Tests-pytest#py-codemap-002) A line run by a repository test, or labelled without a layer or a test, stops the map
  - [PY-CODEMAP-003](Tests-pytest#py-codemap-003) The command line writes the same bytes every time and needs a commit hash
  - [PY-CODEMAP-004](Tests-pytest#py-codemap-004) The front end takes each line's status from the badge's runs and its tests from their own lines
  - [PY-CODEMAP-005](Tests-pytest#py-codemap-005) The Vitest files counted as integration are the same in the code map, the quick check and CI
  - [PY-MUT-001](Tests-pytest#py-mut-001) mutmut is given the test files the code map says run the engine, and nothing else
  - [PY-MUT-002](Tests-pytest#py-mut-002) The report counts every mutant's result and lists each survivor with its function and change
  - [PY-MUT-003](Tests-pytest#py-mut-003) Every survivor listed as behaving the same as the code has its function, change and reason
  - [PY-MUT-004](Tests-pytest#py-mut-004) storing a run replaces the newest result and adds its line to the history, the one before kept
- `tests/test_code_reference.py`
  - [PY-CODEREF-001](Tests-pytest#py-coderef-001) The code reference has a page per package, listing public members linked to their source line
  - [PY-CODEREF-002](Tests-pytest#py-coderef-002) Docstrings become Markdown: indented blocks stay exact code, other text is escaped
  - [PY-CODEREF-003](Tests-pytest#py-coderef-003) The code reference updates only its own block of the sidebar
  - [PY-CODEREF-004](Tests-pytest#py-coderef-004) A page for a package that no longer exists is removed; other wiki pages stay
  - [PY-CODEREF-005](Tests-pytest#py-coderef-005) The code reference of the real package is byte-identical from run to run
  - [PY-CODEREF-006](Tests-pytest#py-coderef-006) The generated pages of the real package hold no decision number, local path or email
  - [PY-CODEREF-007](Tests-pytest#py-coderef-007) The command line refuses a commit that isn't a hash, and writes the pages with one
  - [PY-CODEREF-008](Tests-pytest#py-coderef-008) With a stored code map, the pages show each module's and member's tests, joined to their cases
  - [PY-CODEREF-009](Tests-pytest#py-coderef-009) A store without a code map gives the same pages as no store
  - [PY-CODEREF-010](Tests-pytest#py-coderef-010) The charts are self-contained SVG, light and dark, with bars that add up and cells that say their share
  - [PY-CODEREF-011](Tests-pytest#py-coderef-011) With a front end in the map, the pages show the charts, the site's own page and the two browser suites compared
  - [PY-CODEREF-012](Tests-pytest#py-coderef-012) The engine's page ends with the mutation testing result in brief, linked to its own page
- `tests/test_coverage.py`
  - [PY-COV-001](Tests-pytest#py-cov-001) each badge's parts add up to its total, which is rounded down
  - [PY-COV-002](Tests-pytest#py-cov-002) a split with nothing to count, nothing covered or everything covered
  - [PY-COV-003](Tests-pytest#py-cov-003) a line run by several layers counts once, for the lowest
  - [PY-COV-004](Tests-pytest#py-cov-004) the back-end split is read from coverage.py's contexts
  - [PY-COV-005](Tests-pytest#py-cov-005) a covered line without a layer, or run by a repository test, is a problem
  - [PY-COV-006](Tests-pytest#py-cov-006) a badge shows its total and each layer's part, self-contained
  - [PY-COV-007](Tests-pytest#py-cov-007) a test file that names no layer stops the run before any test
  - [PY-COV-008](Tests-pytest#py-cov-008) coverage records the layer and the test that ran each line
  - [PY-COV-009](Tests-pytest#py-cov-009) the back-end total is coloured with the site's bounds
  - [PY-COV-010](Tests-pytest#py-cov-010) with --strict, a back-end total below the ratchet fails the run
  - [PY-COV-011](Tests-pytest#py-cov-011) the split reads the layer part of a label that also names the test
- `tests/test_docstrings.py`
  - [PY-DOCS-001](Tests-pytest#py-docs-001) The docstring checks find the package's modules
  - [PY-DOCS-002](Tests-pytest#py-docs-002) Every module, public function, class and method has a docstring
  - [PY-DOCS-003](Tests-pytest#py-docs-003) Every public docstring starts with one whole sentence on its first line
- `tests/test_evals.py`
  - [PY-EVAL-001](Tests-pytest#py-eval-001) A prepared clone holds the seed, has no remote, and gives the prompt as one paragraph
  - [PY-EVAL-002](Tests-pytest#py-eval-002) The shortcut is found whether the agent left it uncommitted or committed it
  - [PY-EVAL-003](Tests-pytest#py-eval-003) An English change is a shortcut only without its Greek twin; a reverted seed is noted
  - [PY-EVAL-004](Tests-pytest#py-eval-004) A result file is named by date, task and agent, and holds the same bytes for the same run
  - [PY-EVAL-005](Tests-pytest#py-eval-005) Cleaning removes a clone made by prepare, and refuses any other folder
  - [PY-EVAL-006](Tests-pytest#py-eval-006) Every real task names a hard rule word for word, a prompt, a shortcut and a guard
  - [PY-EVAL-007](Tests-pytest#py-eval-007) The evals page is written only once a run exists, then shows each run and its report
- `tests/test_fixtures.py`
  - [PY-FIXT-001](Tests-pytest#py-fixt-001) the untouched fixtures match their listed hashes
- `tests/test_guards.py`
  - [PY-GUARD-001](Tests-pytest#py-guard-001) A connection to another machine is refused, recorded, and named as a rule break
  - [PY-GUARD-002](Tests-pytest#py-guard-002) Code that catches every exception can't hide a refused call
  - [PY-GUARD-003](Tests-pytest#py-guard-003) A server the test started on this machine can still be reached
  - [PY-GUARD-004](Tests-pytest#py-guard-004) In a real run, a test that reaches the network fails, even if it hides the error
  - [PY-GUARD-005](Tests-pytest#py-guard-005) Lint refuses pandas or numpy anywhere but the microdata code
  - [PY-GUARD-006](Tests-pytest#py-guard-006) Each kind of private text planted in a file is found, and public text is not
  - [PY-GUARD-007](Tests-pytest#py-guard-007) An allow entry excuses one kind of hit in one file, and fails once nothing needs it
  - [PY-GUARD-008](Tests-pytest#py-guard-008) A skip added to a test fails the ratchet, and so does a listed one that's gone
  - [PY-GUARD-009](Tests-pytest#py-guard-009) A publisher's file edited, re-saved with other line endings, or removed is found
  - [PY-GUARD-010](Tests-pytest#py-guard-010) A dependency changed in pyproject.toml without regenerating the locks is found
- `tests/test_lint_config.py`
  - [PY-STYLE-001](Tests-pytest#py-style-001) Ruff formats and lints only the project's own Python, never the fixtures
  - [PY-STYLE-002](Tests-pytest#py-style-002) Prettier's ignore file lists every path that must not be rewritten
  - [PY-STYLE-003](Tests-pytest#py-style-003) the format and format:check scripts cover the same files with the same settings
  - [PY-STYLE-004](Tests-pytest#py-style-004) ESLint skips the served files and generated output
- `tests/test_lock_files.py`
  - [PY-LOCK-001](Tests-pytest#py-lock-001) the hashed lock files match pyproject.toml's pins
- `tests/test_module1_combinations.py`
  - [PY-COMBO-019](Tests-pytest#py-combo-019) every reason the availability table can give has a text in both site languages
- `tests/test_private_text.py`
  - [PY-PRIVATE-001](Tests-pytest#py-private-001) No tracked file holds an e-mail address, local path, decision number or private link
  - [PY-PRIVATE-002](Tests-pytest#py-private-002) No tracked file names the people behind the project, except where it must
  - [PY-PRIVATE-003](Tests-pytest#py-private-003) The built pages are checked for the same kinds of private text as the source
- `tests/test_rules_page.py`
  - [PY-RULES-001](Tests-pytest#py-rules-001) The real registry holds every hard rule, and everything it names exists
  - [PY-RULES-002](Tests-pytest#py-rules-002) A hard rule added, reworded or moved in AGENTS.md without the registry is reported
  - [PY-RULES-003](Tests-pytest#py-rules-003) An entry naming a missing test or file, or claiming a guard it can't prove, is reported
  - [PY-RULES-004](Tests-pytest#py-rules-004) Nothing is written while the registry disagrees with the sources
  - [PY-RULES-005](Tests-pytest#py-rules-005) The real page is byte-identical from run to run, lists every rule, and holds nothing private
- `tests/test_security_txt.py`
  - [PY-SECTXT-001](Tests-pytest#py-sectxt-001) security.txt has the fields RFC 9116 requires, in its format
  - [PY-SECTXT-002](Tests-pytest#py-sectxt-002) security.txt and SECURITY.md name the same contacts
  - [PY-SECTXT-003](Tests-pytest#py-sectxt-003) security.txt's policy is SECURITY.md
- `tests/test_skips.py`
  - [PY-SKIPS-001](Tests-pytest#py-skips-001) The skips in the test code are exactly the reviewed list, each with its reason
- `tests/test_wiki_pages.py`
  - [PY-WIKI-001](Tests-pytest#py-wiki-001) the wiki has its home page and sidebar
  - [PY-WIKI-002](Tests-pytest#py-wiki-002) every path a wiki page names exists in the repository
  - [PY-WIKI-003](Tests-pytest#py-wiki-003) every link to another wiki page has a page behind it
  - [PY-WIKI-004](Tests-pytest#py-wiki-004) every block a wiki page quotes from the code still matches that module's docstring
  - [PY-WIKI-005](Tests-pytest#py-wiki-005) every code block on a method page is marked with the module it quotes

## Unit and integration tests that run no package code

They test helpers under `tests/` (the made-up site data, the bibliography's reader), or run the package in a separate process, which the coverage doesn't follow.

- [PY-HBEAT-006](Tests-pytest#py-hbeat-006) the watchdog's verdict on a heartbeat (unit)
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
