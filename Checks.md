> Generated, do not edit. Made from the repository on every wiki run (`tests/catalog/checks_page.py`); a correction goes into the check or into `tests/catalog/checks.toml`, and this page follows.

# Checks

Every check that runs by itself, what it proves, what stops when it fails, and how to run it first. In the terms of [Harness engineering](Harness-engineering), each one is a computational sensor: it observes a change after it is made, and gives the same answer every time. They are grouped by when they run, cheapest and earliest first, as Böckeler's "keep quality left" asks. A **gate** is a place where a failed sensor blocks something: a merge, a release build, a promotion. [Rules: guides and sensors](Rules-guides-and-sensors) says which of them enforce each hard rule; [Test strategy](Test-strategy) says what each test level proves; the [test pages](Tests) list every test case.

## Before a commit

Nothing runs by itself before a commit: the repository has no commit hook. Every check below with a command under "Run it first" runs the same way locally, and `AGENTS.md`'s definition of done says which to run for which change. The formatters are run before a commit to rewrite the code, not only to check it.

## On every change

The pipeline ([`.github/workflows/tests.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/workflows/tests.yml)) runs these jobs side by side on every push and pull request. A pull request merges only when the required ones pass (checked against the branch rules on `main` when this page was made). A job that isn't required still turns the run red.

| Job | Required | What it checks | Run it first |
| --- | --- | --- | --- |
| `python`: Python tests | yes | The pytest suite, offline, on saved publisher files and synthetic data, without the optional `local` extra. | `.venv/bin/python -I -m pytest` |
| `lint`: Code style | yes | Ruff, mypy, Prettier, ESLint and Stylelint in check mode (settings below): nothing to reformat, no likely bug, no type error, no style value outside the tokens. | `.venv/bin/ruff format --check && .venv/bin/ruff check`, then `.venv/bin/mypy`, then `cd site && npm run format:check && npm run lint` |
| `python-local`: Microdata code | no | The tests that need the optional `local` extra (pandas), on synthetic surveys. | `.venv/bin/python -m pip install --require-hashes --no-deps -r requirements-local.txt`, then `.venv/bin/python -I -m pytest` |
| `site`: Site | yes | On made-up data: type check, Vitest, build, the site checks (below), the Playwright suite, and the site's coverage floor. | `cd site && npm run check && npm run test:ui` |
| `coverage`: Coverage by layer | no | Joins the Python runs and fails below the Python coverage floor or when a covered line has a wrong or missing layer. | `.venv/bin/python -I -m coverage run -m pytest`, then `.venv/bin/python -I -m coverage html` |
| `data-states`: Other data states | no | The site's checks and browser tests again on each other state of the made-up data (January, a new survey year, the HICP caught up, Eurostat's income limits behind). | `.venv/bin/python tests/sitedata.py site/public/data --state <state>`, then `cd site && npm run check && npm run test:ui` |
| `same-in-both`: Figures follow the data | no | Builds the site on two different made-up data sets and fails on any figure that is the same in both, that is, typed into a page instead of read from the data. | – |
| `catalog`: Test catalog | yes | Every test in every suite has a well-formed ID, Given/When/Then steps, no reused or duplicate ID, and a valid cross-suite mapping. | `.venv/bin/python -I tests/catalog/collect.py --out /tmp/catalog.json --no-selenium && .venv/bin/python -I tests/catalog/validate.py /tmp/catalog.json` |
| `codeql`: Code scanning | code scanning results | CodeQL on the Python, the TypeScript and the workflows; also weekly, for new queries. | – |

Not a check: `badges` (On main only: writes the README's coverage badges to their own branch.)

### Code style

| Tool | Settings | Configuration |
| --- | --- | --- |
| [Ruff](https://docs.astral.sh/ruff/) (Python) | formatter, width 120; linter, the rule sets in [Ruff's rule sets](#ruffs-rule-sets) below; target `py314` | [`pyproject.toml`](https://github.com/agardelakos/traceconomics/blob/main/pyproject.toml) |
| [mypy](https://mypy.readthedocs.io/) (Python types) | type checker over `src`; Python 3.14; [strict](https://mypy.readthedocs.io/en/stable/config_file.html#confval-strict) in 25 modules and packages (the list only grows): <details><summary>The strict modules</summary>`archive.local_only`, `backfill`, `backup`, `catalog`, `checks`, `engine.*`, `export.bibliography`, `local.bootstrap`, `local.calibration`, `local.groups`, `mapping_tables`, `notify`, `references`, `schedule`, `sources.aade.*`, `sources.ec_empl`, `sources.elstat.calendar_pdf`, `sources.elstat.history`, `sources.elstat.original07`, `sources.oet_local`, `sources.terms`, `store.db`, `store.query`, `testresults`, `validate.compare`</details> | [`pyproject.toml`](https://github.com/agardelakos/traceconomics/blob/main/pyproject.toml) |
| [Prettier](https://prettier.io/docs/options) | width 100; plugins `prettier-plugin-astro`; file types `.astro`, `.cff`, `.css`, `.js`, `.json`, `.jsonc`, `.md`, `.mjs`, `.ts`, `.yml` | [`site/.prettierrc.json`](https://github.com/agardelakos/traceconomics/blob/main/site/.prettierrc.json) |
| [ESLint](https://eslint.org/docs/latest/) (the site's code) | rule sets [`@eslint/js` recommended](https://eslint.org/docs/latest/rules/), [`typescript-eslint` recommendedTypeChecked (with type information)](https://typescript-eslint.io/users/configs/), [`eslint-plugin-astro` recommended](https://ota-meshi.github.io/eslint-plugin-astro/rules/) | [`site/eslint.config.mjs`](https://github.com/agardelakos/traceconomics/blob/main/site/eslint.config.mjs) |
| [Stylelint](https://stylelint.io/user-guide/rules/) (the site's CSS) | extends `stylelint-config-recommended`. The recommended rules (likely mistakes only, like ESLint's; formatting is Prettier's job), then the site's own rules: spacing, control heights, font sizes, font weights and colours come only from src/styles/tokens.css, and the breakpoints are an agreed list. | [`site/stylelint.config.mjs`](https://github.com/agardelakos/traceconomics/blob/main/site/stylelint.config.mjs) |
| [Astro](https://docs.astro.build/en/reference/cli-reference/#astro-check) (types) | `astro check`, in `npm run check` | [`site/tsconfig.json`](https://github.com/agardelakos/traceconomics/blob/main/site/tsconfig.json) |

Nobody formats by hand; a rule switched off for one line names its reason on that line.

### Ruff's rule sets

Each set Ruff checks, with what it catches (the comment on its line in [`pyproject.toml`](https://github.com/agardelakos/traceconomics/blob/main/pyproject.toml)).

| Set | Name | What it catches |
| --- | --- | --- |
| [`E4`, `E7`, `E9`](https://docs.astral.sh/ruff/rules/#pycodestyle-e-w) | pycodestyle, errors only | imports out of place, comparisons like `== None`, code that can't be parsed |
| [`F`](https://docs.astral.sh/ruff/rules/#pyflakes-f) | Pyflakes | unused imports and variables, undefined names |
| [`I`](https://docs.astral.sh/ruff/rules/#isort-i) | isort | imports in one sorted order |
| [`B`](https://docs.astral.sh/ruff/rules/#flake8-bugbear-b) | flake8-bugbear | likely bugs: mutable default arguments, `zip()` without `strict=`, loop variables caught in closures |
| [`UP`](https://docs.astral.sh/ruff/rules/#pyupgrade-up) | pyupgrade | older syntax where Python 3.14 has a plainer form |
| [`TID251`](https://docs.astral.sh/ruff/rules/banned-api/) | banned imports | pandas or numpy outside the microdata code (the banned-api list in this file) |
| [`C4`](https://docs.astral.sh/ruff/rules/#flake8-comprehensions-c4) | flake8-comprehensions | comprehensions and collection calls not written the plain way |
| [`PIE`](https://docs.astral.sh/ruff/rules/#flake8-pie-pie) | flake8-pie | needless `pass`, duplicate keys, redundant prefixes and spreads |
| [`SIM`](https://docs.astral.sh/ruff/rules/#flake8-simplify-sim) | flake8-simplify | conditions and blocks that have a simpler form |
| [`PERF`](https://docs.astral.sh/ruff/rules/#perflint-perf) | Perflint | loops that build a list item by item, needless `list()` and `.items()` calls |
| [`RUF`](https://docs.astral.sh/ruff/rules/#ruff-specific-rules-ruf) | Ruff's own | mutable class defaults, implicit `Optional`, unused `noqa`; look-alike letters allowed: Greek text is intended |
| [`A`](https://docs.astral.sh/ruff/rules/#flake8-builtins-a) | flake8-builtins | names that hide a builtin (`id`, `type`, `input`, ...) |
| [`PTH`](https://docs.astral.sh/ruff/rules/#flake8-use-pathlib-pth) | flake8-use-pathlib | `os.path` and `open()` where `pathlib` does the job |
| [`BLE`](https://docs.astral.sh/ruff/rules/#flake8-blind-except-ble) | flake8-blind-except | `except Exception` where any failure is caught without the reason on the line |
| [`DTZ`](https://docs.astral.sh/ruff/rules/#flake8-datetimez-dtz) | flake8-datetimez | datetimes without a time zone, unless the line says why naive is meant |

### Site checks

Run after every build ([`site/scripts/checks.mjs`](https://github.com/agardelakos/traceconomics/blob/main/site/scripts/checks.mjs)): in the `site` job, in each data state, and in the release step `site-check`. Each failure is listed; any one fails the run.

1. Text: both languages have the same keys; every content page exists in both languages, and each glossary term sits in the same category in both.
2. Sources: every source key in the content exists in the bibliography.
3. Nothing private or internal in the built pages: no decision numbers ("D" and digits), no links to the private notes ("docs/"), no local paths, no e-mail addresses but the project's public support address (a forwarding alias, published on purpose for readers' ideas and reports).
4. Security: no inline scripts (but JSON-LD data blocks, which browsers never run) and no inline style blocks; scripts, styles, fonts and images only from this site, except the visit-count beacon in release builds: that exact file, once per page, with the site's token.
5. Budgets: each page's HTML, CSS and scripts at most 300 KB compressed; any file at most 20 MiB; at most 20,000 files (the hosts' limits).
6. Links: every link to a page or file of this site leads to one that was built, and every page but the root lives under a language (/el/ or /en/), so addresses stay stable; every id is used once per page (popovers and labels find their element by id).
7. For search engines and AI tools: every page names itself as canonical, at its full address; the sitemap lists exactly the pages in the offered languages; robots.txt names the sitemap; every link of this site in llms.txt leads to a page or file that was built, and it links every topic's page for each country and every country's data page (it is written by hand, so a new topic or country fails here until it is described there).
8. security.txt: built at /.well-known/security.txt with a Contact and exactly one Expires that parses as a date. An expiry less than 30 days away, or past, is only a warning: a release of new data must not be held back by a calendar date (renewing it is a yearly task).
9. Terms: where the English uses a glossary term, its Greek twin uses the same term in one of its Greek forms (src/lib/twin-terms.mjs), so one concept is never said two ways. Only the pairs on src/i18n/terms-allow.json may miss, and an entry that no longer misses fails too, so that list only shrinks. `npm run terms:report` lists every miss with both texts.
10. The final ν in the Greek (src/lib/final-n.mjs): «δεν», «την», «στην» keep it before a vowel or κ, π, τ, ξ, ψ, μπ, ντ, γκ and drop it before other consonants; «μην» and «αυτήν» drop it there too.
11. Figures typed into the text (src/lib/quoted-figures.mjs): every number with a unit (%, points, euros, PPS) in the interface strings and the content pages is on src/i18n/figures-allow.json, pair by pair and exactly as written, with its kind; typed figures don't follow the data, so a new or changed one fails until it is looked at and listed, and an entry that no longer matches fails too. `npm run figures:report`.
12. UI rules on the sources (src/lib/ui-rules.mjs): a `style` attribute only sets custom properties; no &lt;style> blocks (CSS lives in src/styles/, where Stylelint checks it); no &lt;nav> in pages (navigation comes from components); breadcrumb markup only in its component.
13. UI rules on the built pages: a page inside a section of a topic for one country shows the bar's third row once, with one item marked as the page being read.
14. The page finder's word lists (/search/&lt;language>.json): every page they can send a reader to was built in that language and has a name to show, and every setting they can make is one Explore offers.

### Repository checks

pytest tests of the repository's own files (layer `repository`), in the `python` job.

| File | What it checks |
| --- | --- |
| [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_catalog.py) | The test catalog's own tooling (tests/catalog/): reading cases, the validator, the run history and the wiki pages. |
| [`tests/test_checks_page.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_checks_page.py) | The wiki page Checks (tests/catalog/checks_page.py): the registry stays complete, the page is right. |
| [`tests/test_code_map.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_code_map.py) | The code map's back end (tests/coverage/code_map.py): which tests run which module and member. |
| [`tests/test_code_map_pages.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_code_map_pages.py) | The wiki's code map (tests/catalog/code_map_pages.py, showcase): which tests run each line, by page. |
| [`tests/test_code_reference.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_code_reference.py) | The wiki's code reference (tests/catalog/code_reference.py): its pages, its Markdown and its limits. |
| [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_coverage.py) | The coverage split by layer: the layer marks every test carries (tests/conftest.py) and the badges' arithmetic and drawing (tests/coverage/overview.py). |
| [`tests/test_docstrings.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_docstrings.py) | Every part of the package's public interface says what it is for, in a docstring. |
| [`tests/test_evals.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_evals.py) | The agent evals' runner (tests/evals/evals.py, showcase): a seeded clone that can't reach GitHub, a score that sees the shortcut however it was taken, and results that are the same bytes for the same run. |
| [`tests/test_fixed_order.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_fixed_order.py) | No matrix product in the package: every sum of products adds in a fixed order. |
| [`tests/test_fixtures.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_fixtures.py) | The untouched fixtures are still byte-identical to what the publishers served. |
| [`tests/test_lint_config.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_lint_config.py) | The formatters and linters never reach files that must stay as they are. |
| [`tests/test_lock_files.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_lock_files.py) | The hashed lock files agree with pyproject.toml's pins. |
| [`tests/test_private_text.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_private_text.py) | Nothing private or internal in the repository's own files: no personal names, e-mail addresses or local paths, no decision numbers or links to private notes, in any tracked file but where `tests/private_text.toml` expects one, with its reason. |
| [`tests/test_rules_page.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_rules_page.py) | The wiki page Rules-guides-and-sensors can't fall behind the rules: the registry `tests/catalog/rules.toml` holds exactly AGENTS.md's hard rules, every test and file it names exists, every rule names a guide, and every rule a machine checks has a sensor test (tests/catalog/rules_page.py). |
| [`tests/test_security_txt.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_security_txt.py) | The site's security.txt (site/public/.well-known/security.txt) follows RFC 9116 and agrees with SECURITY.md. |
| [`tests/test_sensors.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_sensors.py) | The harness tested: each sensor behind a hard rule fires when the rule is broken. |
| [`tests/test_skips.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_skips.py) | The skip ratchet: every skip, skipif, xfail, `test.skip` and `test.fixme` in the test code is on the reviewed list `tests/skips.toml`, with its reason, and the list holds nothing that is gone. |
| [`tests/test_wiki_pages.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/test_wiki_pages.py) | The wiki's hand-written pages (wiki/) stay true to the repository: every path they name is tracked, every link and anchor resolves, every fact taken from the code is a generated block that matches it, and every number typed outside a block is listed with its reason. |

### Checks inside the runs

| Check | What fails | Where |
| --- | --- | --- |
| Every test has a layer | pytest stops before running anything if a test file declares no layer (unit, integration or repository). | [`tests/conftest.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/conftest.py) |
| Python coverage | Fails below the floor, and when a covered line has a wrong or missing layer. Floor: 90%. | [`tests/coverage/overview.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/coverage/overview.py) |
| Site coverage | Vitest and Playwright merged; fails below the floor, or when a file of the site's code is loaded by no test. Floor: 90%. | [`site/scripts/coverage.mjs`](https://github.com/agardelakos/traceconomics/blob/main/site/scripts/coverage.mjs) |
| Catalog rules | The rules the catalog job applies; tests/catalog/strict.toml makes every rule an error in every file. | [`tests/catalog/validate.py`](https://github.com/agardelakos/traceconomics/blob/main/tests/catalog/validate.py) |

## After integration

The [testing showcase](Testing-showcase) ([`.github/workflows/showcase.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/workflows/showcase.yml)) runs after the pipeline on `main`, or by hand: the slower and more expensive sensors. Never on a pull request, never a required check or a release step.

| Job | When | What it checks |
| --- | --- | --- |
| `selenium`: Selenium, every data state | after each pipeline run on main; weekly | The second browser suite on the made-up data, in every state the pipeline tests Playwright on. |
| `compare-main`: The two browser suites, one run | after each pipeline run on main | That run's Playwright and Selenium results side by side on the run's page. |
| `code-map`: Code map | after each pipeline run on main | Which tests run each line, from the pipeline's coverage and Selenium's. |
| `compare`: The two browser suites compared | by hand | Several runs of each suite, in every mode: wall time, failures and flaky tests. |
| `mutation`: Mutation testing | by hand | Small changes to the engine's code, one at a time; each must make a test fail. |
| `pagefinder`: Page finder | weekly; by hand; after a pipeline run on main that changed the page finder | The rules-then-model cascade on both splits of its evaluation set, on an x86 and an Arm CPU; fails if any slice scores worse than the recorded reference. |
| `pagefinder-same`: Page finder, x86 and Arm compared | after the page finder's check | The two runners' answer files, byte for byte apart from the run date; fails on any answer that differs. |

Not a check: `test-history` (Stores the run's results per case on the branch test-history.); `wiki-main` (Updates the wiki from the stored run.); `newer-commit` (Skips the run when a newer push reached main first; that push's run does it all instead.); `wiki` (Updates the wiki with the new mutation score.); `pagefinder-changed` (Whether the commit a pipeline run on main tested changed the page finder, so its check runs.)

## Continuous

Sensors on a timer, outside any change: they catch what drifts while nobody touches the code.

| Workflow | Schedule (UTC, cron) | What it checks |
| --- | --- | --- |
| [`.github/workflows/tests.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/workflows/tests.yml) | `17 4 * * 1` | The whole pipeline, weekly, so the code scan meets CodeQL's new queries even in a quiet week. |
| [`.github/workflows/showcase.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/workflows/showcase.yml) | `41 5 * * 1` | The Selenium suite and the page finder's check on main, so a change outside the repository (a new Chrome for Testing, a dependency) shows in a quiet week. |
| [`.github/workflows/watchdog.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/workflows/watchdog.yml) | `0 13 * * *` | The release server's heartbeat must be recent and report no failed run (a run where only sources feeding no release input failed counts as good); otherwise the workflow fails and its failure email is the alert. GitHub starts it hours late at times. |

Not a check: `wiki.yml` (The release runs' records and the wiki, after the daily release window.)

| Check | When | What it checks | Where |
| --- | --- | --- | --- |
| Dependency updates | monthly | Monthly update proposals for the pinned dependencies (actions, Python, the site), at least 14 days old, no major versions; each one is a pull request that runs the pipeline. | [`.github/dependabot.yml`](https://github.com/agardelakos/traceconomics/blob/main/.github/dependabot.yml) |
| Publishers' reuse terms | every due run | The archive job reads each publisher's terms page on every run it makes (a release day, a catch-up or a forced run), not on the days between, and alerts when it changes. | [`src/traceconomics/sources/terms.py`](https://github.com/agardelakos/traceconomics/blob/main/src/traceconomics/sources/terms.py) |

## Runtime

### In a release build

The release server runs these steps in order ([`src/traceconomics/release.py`](https://github.com/agardelakos/traceconomics/blob/main/src/traceconomics/release.py)). A step that fails stops the build there and the owner gets an alert naming it; nothing reaches the live site without every step passing, and a person or the automatic-promotion rules decide whether it goes live.

| # | Step | Kind | What it does | Run it first |
| --- | --- | --- | --- | --- |
| 1 | `inputs`: Our survey tables match their inputs | check | The survey tables match the code and every file they were built from: a build on stale tables would be wrong. | `.venv/bin/python -I -m traceconomics check inputs` |
| 2 | `store`: Update the store | build | New archived files into the observation store. | – |
| 3 | `series`: Compute the series | build | Inflation by household group, every option combination. | – |
| 4 | `bands`: Compute the bands | build | The uncertainty bands, by bootstrap. | – |
| 5 | `store-bands`: Store the bands | build | The bands into the observation store. | – |
| 6 | `check-v1`: HICP rebuilt | check | The engine rebuilds Eurostat's HICP for Greece from its items, within the stated margins. | `.venv/bin/python -I -m traceconomics check v1` |
| 7 | `check-v1-cpi`: CPI rebuilt | check | The engine rebuilds ELSTAT's CPI from its items, within the stated margins. | `.venv/bin/python -I -m traceconomics check v1-cpi` |
| 8 | `check-combos`: Every combination | check | The identities every option combination must hold, read from the written files: contributions add up to the rate, the default equals the saved earlier build, every series is in the availability table. | – |
| 9 | `check-weights`: Our weights switch | check | Where our own weights change (a new year, a new survey year), the outputs follow the rule for it: nothing published shows that switch. | – |
| 10 | `consistency`: Official figures against their inputs | check | Computes the consistency topic; a difference never fails it (it is what the topic publishes), only an input it can't read. | – |
| 11 | `export`: Export the site's data | build | The files the site reads. | – |
| 12 | `check-figures`: Figures typed into the text | check | Past figures typed into the site's text, against the data just exported: a revision that changes one stops the build. | – |
| 13 | `npm-ci`: Install the site's packages | build | From the lock file. | – |
| 14 | `site-check`: Site | check | Type check, Vitest, build and the site checks, on the real data. | `cd site && npm run check` |
| 15 | `ui-test`: Browser tests | check | The full Playwright suite on the built files, before anything leaves the machine. | `cd site && npm run test:ui` |
| 16 | `upload`: Upload a preview | build | The built site to a private preview address. | – |
| 17 | `smoke`: Smoke tests on the preview | check | The @smoke set on the preview, with the host's real headers. | `cd site && npx wrangler dev --port 8788`, then `BASE_URL=http://127.0.0.1:8788 npm run test:ui -- --grep @smoke` |

### On the live site

| Check | When | What it checks | Where |
| --- | --- | --- | --- |
| The promoted build is served | after every promote | After every promote, the target address must serve the promoted build's own files, byte for byte, within two minutes; otherwise the promote is reported as unconfirmed. | [`src/traceconomics/release.py`](https://github.com/agardelakos/traceconomics/blob/main/src/traceconomics/release.py) |
