# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-10 13:49 | ✓ passed | [`1e6ea56`](https://github.com/agardelakos/traceconomics/commit/1e6ea563cb0b88ef1a163e6a42e6201237a24684)  | 1515 | 0 | 0 | 77 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/42826817938) |
| Release: full browser suite, before upload: 2026-11-10 11:59 | ✗ failed | [`f6afc31`](https://github.com/agardelakos/traceconomics/commit/f6afc31a01f4d8c1b43c3481c9b621eb2e400e09) build `20261110T110212Z` | 347 | 10 | 0 | 4 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-07 15:45 | ✓ passed | [`f6afc31`](https://github.com/agardelakos/traceconomics/commit/f6afc31a01f4d8c1b43c3481c9b621eb2e400e09) build `20261107T144217Z` | 24 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-07 15:57 | ✓ passed | [`f6afc31`](https://github.com/agardelakos/traceconomics/commit/f6afc31a01f4d8c1b43c3481c9b621eb2e400e09) build `20261107T144217Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 480 | 7 |
| [Selenium](Tests-Selenium) | 111 | – |
| [Playwright](Tests-Playwright) | 109 | – |
| [Vitest](Tests-Vitest) | 70 | – |

Obsolete cases: 0 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`1e6ea56`](https://github.com/agardelakos/traceconomics/commit/1e6ea563cb0b88ef1a163e6a42e6201237a24684).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
