# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-12-01 19:43 | ✓ passed | [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074)  | 2552 | 0 | 0 | 173 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/46725991993) |
| Release: full browser suite, before upload: 2026-12-10 11:42 | ✓ passed | [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074) build `20261210T110324Z` | 550 | 0 | 0 | 11 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-12-10 11:49 | ✓ passed | [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074) build `20261210T110324Z` | 35 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-12-01 20:37 | ✓ passed | [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074) build `20261201T194627Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 842 | – |
| [Selenium](Tests-Selenium) | 138 | – |
| [Playwright](Tests-Playwright) | 140 | – |
| [Vitest](Tests-Vitest) | 121 | – |

pytest cases by layer: unit 484, integration 207, repository 151. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Checks](Checks#repository-checks) lists them by file).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-12-01, commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 1 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`a620eae`](https://github.com/agardelakos/traceconomics/commit/a620eae11757c5d75b63929d4df959c74b90f074).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
