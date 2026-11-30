# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-30 13:49 | ✓ passed | [`db70733`](https://github.com/agardelakos/traceconomics/commit/db7073340e4e72757f7a4a0f727dc355f0b6715c)  | 2542 | 0 | 0 | 173 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/46429780880) |
| Release: full browser suite, before upload: 2026-11-30 07:28 | ✓ passed | [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e) build `20261130T064827Z` | 550 | 0 | 0 | 11 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-30 07:35 | ✓ passed | [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e) build `20261130T064827Z` | 35 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-30 07:42 | ✓ passed | [`363c5b7`](https://github.com/agardelakos/traceconomics/commit/363c5b784dcf3c945cf6ee9caa7d472e67ffb53e) build `20261130T064827Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 833 | – |
| [Selenium](Tests-Selenium) | 138 | – |
| [Playwright](Tests-Playwright) | 140 | – |
| [Vitest](Tests-Vitest) | 121 | – |

pytest cases by layer: unit 475, integration 207, repository 151. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Checks](Checks#repository-checks) lists them by file).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-11-30, commit [`db70733`](https://github.com/agardelakos/traceconomics/commit/db7073340e4e72757f7a4a0f727dc355f0b6715c)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 1 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`db70733`](https://github.com/agardelakos/traceconomics/commit/db7073340e4e72757f7a4a0f727dc355f0b6715c).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
