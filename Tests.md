# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-12-23 16:38 | ✓ passed | [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81)  | 2761 | 0 | 0 | 174 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/51378193134) |
| Release: full browser suite, before upload: 2026-12-22 11:41 | ✓ passed | [`349d77e`](https://github.com/agardelakos/traceconomics/commit/349d77ecf3ac3f7a21e2c9b09914b57736220731) build `20261222T110214Z` | 585 | 0 | 0 | 12 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-12-22 11:48 | ✓ passed | [`349d77e`](https://github.com/agardelakos/traceconomics/commit/349d77ecf3ac3f7a21e2c9b09914b57736220731) build `20261222T110214Z` | 36 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-12-20 10:51 | ✓ passed | [`349d77e`](https://github.com/agardelakos/traceconomics/commit/349d77ecf3ac3f7a21e2c9b09914b57736220731) build `20261219T235028Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 905 | – |
| [Selenium](Tests-Selenium) | 138 | – |
| [Playwright](Tests-Playwright) | 157 | – |
| [Vitest](Tests-Vitest) | 134 | – |

pytest cases by layer: unit 534, integration 207, repository 164. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Checks](Checks#repository-checks) lists them by file).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-12-23, commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 1 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
