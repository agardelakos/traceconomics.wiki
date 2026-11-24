# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-24 21:02 | ✓ passed | [`d173134`](https://github.com/agardelakos/traceconomics/commit/d1731348e25553c4f44f9e1f6b588feb27a744a0)  | 2288 | 0 | 0 | 178 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/45484354708) |
| Release: full browser suite, before upload: 2026-11-24 19:31 | ✓ passed | [`3940e8c`](https://github.com/agardelakos/traceconomics/commit/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f) build `20261124T190003Z` | 546 | 0 | 0 | 10 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-24 19:38 | ✓ passed | [`3940e8c`](https://github.com/agardelakos/traceconomics/commit/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f) build `20261124T190003Z` | 34 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-24 20:15 | ✓ passed | [`3940e8c`](https://github.com/agardelakos/traceconomics/commit/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f) build `20261124T190003Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 711 | 10 |
| [Selenium](Tests-Selenium) | 136 | – |
| [Playwright](Tests-Playwright) | 135 | – |
| [Vitest](Tests-Vitest) | 108 | – |

pytest cases by layer: unit 442, integration 182, repository 87. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Code reference](Code#checks-on-the-code-itself)).

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-11-24, commit [`d173134`](https://github.com/agardelakos/traceconomics/commit/d1731348e25553c4f44f9e1f6b588feb27a744a0)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

**Mutation testing** of the engine: 100.0% of 269 changes killed, 0 survived ([`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)). [Mutation testing](Tests-Mutation).

Obsolete cases: 0 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`d173134`](https://github.com/agardelakos/traceconomics/commit/d1731348e25553c4f44f9e1f6b588feb27a744a0).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
