# Test cases and runs

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Every automated test carries its case (an ID and Given/When/Then). How it works: [Test management as code](Test-management-as-code).

## Newest run of each kind

| Started (UTC) | Result | Commit | Passed | Failed | Flaky | Skipped | Environment | |
|---|---|---|---|---|---|---|---|---|
| Push to main (CI, made-up data): 2026-11-11 08:59 | ✓ passed | [`c8f0fcd`](https://github.com/agardelakos/traceconomics/commit/c8f0fcd5bd042c1882b749960365be8651f6dfe5)  | 1995 | 0 | 0 | 175 | linux-x86_64, made-up data | [report](https://github.com/agardelakos/traceconomics/actions/runs/42990027547) |
| Release: full browser suite, before upload: 2026-11-10 23:01 | ✓ passed | [`bd9bab0`](https://github.com/agardelakos/traceconomics/commit/bd9bab0d7aeffe8f2cbc8feae06b8f88b6d9afa6) build `20261110T205511Z` | 546 | 0 | 0 | 8 | linux-aarch64, real data |  |
| Release: smoke set on the preview: 2026-11-10 23:07 | ✓ passed | [`bd9bab0`](https://github.com/agardelakos/traceconomics/commit/bd9bab0d7aeffe8f2cbc8feae06b8f88b6d9afa6) build `20261110T205511Z` | 33 | 0 | 0 | 0 | linux-aarch64, real data |  |
| Release: check after a promote: 2026-11-11 08:04 | ✓ passed | [`bd9bab0`](https://github.com/agardelakos/traceconomics/commit/bd9bab0d7aeffe8f2cbc8feae06b8f88b6d9afa6) build `20261110T205511Z` | 1 | 0 | 0 | 0 | linux-aarch64, real data |  |

## Cases per suite

| Suite | Cases | Results without a case yet (newest push; an outline counts each example) |
|---|---|---|
| [pytest](Tests-pytest) | 539 | 9 |
| [Selenium](Tests-Selenium) | 136 | – |
| [Playwright](Tests-Playwright) | 134 | – |
| [Vitest](Tests-Vitest) | 90 | – |

Obsolete cases: 0 ([list](Tests-Obsolete)). Recent runs: [Tests-Runs](Tests-Runs). Catalog as of commit [`c8f0fcd`](https://github.com/agardelakos/traceconomics/commit/c8f0fcd5bd042c1882b749960365be8651f6dfe5).

Legend: ✓ passed, ✗ failed, ≈ passed on a retry, – skipped, · not in that run.
