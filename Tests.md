# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-18 19:38 | ✓ passed | [`6f9a0f9`](https://github.com/agardelakos/traceconomics/commit/6f9a0f9f0d471a77f0ea1106ae367d6d900a6df6)  | 2054 | 0 | 0 | 176 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/44379557930) |
| Release: full browser suite, before upload: 2026-11-18 12:12 | ✗ failed | [`bb7078f`](https://github.com/agardelakos/traceconomics/commit/bb7078f456ad54413ec00a1d6d14d1693b24913f) build `20261118T110152Z` | 545 | 1 | 0 | 9 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-12 18:50 | ✓ passed | [`bb7078f`](https://github.com/agardelakos/traceconomics/commit/bb7078f456ad54413ec00a1d6d14d1693b24913f) build `20261112T164132Z` | 34 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-12 18:56 | ✓ passed | [`bb7078f`](https://github.com/agardelakos/traceconomics/commit/bb7078f456ad54413ec00a1d6d14d1693b24913f) build `20261112T164132Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 580 | 9 |
| [Selenium](Tests-Selenium) | 136 | – |
| [Playwright](Tests-Playwright) | 135 | – |
| [Vitest](Tests-Vitest) | 103 | – |

Obsolete cases: 0 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`6f9a0f9`](https://github.com/agardelakos/traceconomics/commit/6f9a0f9f0d471a77f0ea1106ae367d6d900a6df6).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
