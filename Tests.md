# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-24 17:37 | ✓ passed | [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)  | 2280 | 0 | 0 | 178 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/45448771266) |
| Release: full browser suite, before upload: 2026-11-22 19:29 | ✓ passed | [`1d15a5f`](https://github.com/agardelakos/traceconomics/commit/1d15a5f1516599a70e2b7086c75d55452dd6143a) build `20261122T185914Z` | 546 | 0 | 0 | 10 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-22 19:35 | ✓ passed | [`1d15a5f`](https://github.com/agardelakos/traceconomics/commit/1d15a5f1516599a70e2b7086c75d55452dd6143a) build `20261122T185914Z` | 34 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-22 19:41 | ✓ passed | [`1d15a5f`](https://github.com/agardelakos/traceconomics/commit/1d15a5f1516599a70e2b7086c75d55452dd6143a) build `20261122T185914Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 706 | 10 |
| [Selenium](Tests-Selenium) | 136 | – |
| [Playwright](Tests-Playwright) | 135 | – |
| [Vitest](Tests-Vitest) | 108 | – |

pytest cases by layer: unit 442, integration 182, repository 82. A unit test runs one of our components on its own, an integration test several of them through a real resource (an archive on disk, the store), a repository test checks the repository's own files and runs no package code ([Code reference](Code#checks-on-the-code-itself)).

Obsolete cases: 0 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
