# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-29 10:37 | ✓ passed | [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e)  | 2524 | 0 | 0 | 173 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/46251814673) |
| Release: full browser suite, before upload: 2026-11-29 11:43 | ✓ passed | [`0316e8f`](https://github.com/agardelakos/traceconomics/commit/0316e8f2cda2cff4e9874e9c543f2044d369a294) build `20261129T110324Z` | 550 | 0 | 0 | 10 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-29 11:49 | ✓ passed | [`0316e8f`](https://github.com/agardelakos/traceconomics/commit/0316e8f2cda2cff4e9874e9c543f2044d369a294) build `20261129T110324Z` | 34 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-29 09:01 | ✓ passed | [`0316e8f`](https://github.com/agardelakos/traceconomics/commit/0316e8f2cda2cff4e9874e9c543f2044d369a294) build `20261129T080854Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 822 | – |
| [Selenium](Tests-Selenium) | 138 | – |
| [Playwright](Tests-Playwright) | 140 | – |
| [Vitest](Tests-Vitest) | 121 | – |

pytest cases by layer: unit 469, integration 207, repository 146. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Checks](Checks#repository-checks) lists them by file).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-11-29, commit [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 1 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
