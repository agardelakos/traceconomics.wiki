# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-28 19:31 | ✓ passed | [`7d1690e`](https://github.com/agardelakos/traceconomics/commit/7d1690e8b7f7aef120412cee7375dfd11f1d6eb5)  | 2459 | 0 | 0 | 168 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/46179997381) |
| Release: full browser suite, before upload: 2026-11-25 21:59 | ✓ passed | [`49697ab`](https://github.com/agardelakos/traceconomics/commit/49697aba9855aa99fe8cc299cb064916943d7d28) build `20261125T212919Z` | 547 | 0 | 0 | 10 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-25 22:05 | ✓ passed | [`49697ab`](https://github.com/agardelakos/traceconomics/commit/49697aba9855aa99fe8cc299cb064916943d7d28) build `20261125T212919Z` | 34 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-26 07:11 | ✓ passed | [`49697ab`](https://github.com/agardelakos/traceconomics/commit/49697aba9855aa99fe8cc299cb064916943d7d28) build `20261125T212919Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 779 | – |
| [Selenium](Tests-Selenium) | 137 | – |
| [Playwright](Tests-Playwright) | 139 | – |
| [Vitest](Tests-Vitest) | 121 | – |

pytest cases by layer: unit 446, integration 189, repository 144. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Checks](Checks#repository-checks) lists them by file).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-11-28, commit [`7d1690e`](https://github.com/agardelakos/traceconomics/commit/7d1690e8b7f7aef120412cee7375dfd11f1d6eb5)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 1 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`7d1690e`](https://github.com/agardelakos/traceconomics/commit/7d1690e8b7f7aef120412cee7375dfd11f1d6eb5).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
