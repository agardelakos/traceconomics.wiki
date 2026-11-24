# Code map SVG test 2 (temporary, delete after)

## How to read the map

| | Layer | The line's fastest test |
|---|---|---|
| 🟦 | **unit** | a unit test runs the line directly (fast, Python or Vitest) |
| 🟪 | **integration** | only tests that run it with its real neighbours (files, the store, generated data) |
| 🟫 | **repository** | only tests that check the repository itself |
| 🟥 | **e2e** | only the browser tests reach it, through the built site (Playwright) |
| ⬜ | **none** | no test runs the line |

- **Box size:** the module's executable lines.
- **Bands inside a box:** each line counts once, for the fastest layer that runs it, so the bands add up to the box.
- **Data:** stage 0 of the code-map plan, commit `ef28db8`. Hover a box for its numbers.

## Overview

<img src="code-map-overview.svg" alt="Treemap of the code's areas, each split by the layer of its fastest test" width="880">

| Area | Lines | 🟦 unit | 🟪 integration | 🟫 repository | 🟥 e2e | ⬜ none |
|---|--:|--:|--:|--:|--:|--:|
| Back end: `(top level)` | 2,679 | 73% | 24% |  |  | 3% |
| Back end: `local` | 1,695 | 75% | 23% |  |  | 1% |
| Back end: `module1` | 1,259 | 67% | 29% |  |  | 4% |
| Back end: `sources` | 1,084 | 52% | 45% |  |  | 3% |
| Back end: `export` | 515 | 20% | 78% |  |  | 2% |
| Back end: `module5` | 362 | 95% | 4% |  |  | 1% |
| Back end: `store` | 255 | 8% | 90% |  |  | 2% |
| Back end: `archive` | 171 | 65% | 33% |  |  | 1% |
| Back end: `validate` | 159 | 25% | 71% |  |  | 4% |
| Back end: `engine` | 123 | 99% |  |  |  | 1% |
| Back end: `references` | 29 | 10% | 86% |  |  | 3% |
| Front end: `scripts` | 1,416 |  |  |  | 99% | 1% |
| Front end: `lib` | 1,345 | 83% | 15% |  | <1% | 1% |
| Front end: `lib/engine` | 124 | 90% | 10% |  |  |  |
| Front end: `pages` | 32 |  |  |  | 100% |  |
| Front end: `components` | 8 |  |  |  | 100% |  |
| Front end: `layouts` | 2 |  |  |  | 100% |  |

## Back end: `module1`

<img src="code-map-module1.svg" alt="Treemap of module1's modules by layer" width="880">

| Module | Lines | 🟦 unit | 🟪 integration | 🟫 repository | 🟥 e2e | ⬜ none |
|---|--:|--:|--:|--:|--:|--:|
| `output.py` | 192 | 40% | 54% |  |  | 6% |
| `benchmarks.py` | 137 | 99% |  |  |  | 1% |
| `checks.py` | 133 | 100% |  |  |  |  |
| `availability.py` | 108 | 69% | 31% |  |  |  |
| `weights_used.py` | 103 | 57% | 34% |  |  | 9% |
| `combos_check.py` | 98 |  | 100% |  |  |  |
| `originals.py` | 86 | 97% |  |  |  | 3% |
| `prices.py` | 80 | 79% | 15% |  |  | 6% |
| `schedule.py` | 76 | 58% | 34% |  |  | 8% |
| `index.py` | 72 | 42% | 47% |  |  | 11% |
| `attribution.py` | 62 | 98% |  |  |  | 2% |
| `contributions.py` | 48 | 100% |  |  |  |  |
| `weights_check.py` | 34 | 94% | 6% |  |  |  |
| `combinations.py` | 30 | 17% | 77% |  |  | 7% |

## Front end: `lib`

<img src="code-map-site-lib.svg" alt="Treemap of the site's lib files by layer" width="880">

| Module | Lines | 🟦 unit | 🟪 integration | 🟫 repository | 🟥 e2e | ⬜ none |
|---|--:|--:|--:|--:|--:|--:|
| `glossary-terms.mjs` | 175 | 100% |  |  |  |  |
| `twin-terms.mjs` | 141 | 100% |  |  |  |  |
| `m5.ts` | 132 | 96% | 3% |  |  | 1% |
| `data.ts` | 124 | 68% | 26% |  |  | 6% |
| `topics.ts` | 113 | 100% |  |  |  |  |
| `income.ts` | 97 | 100% |  |  |  |  |
| `references.ts` | 70 |  | 100% |  |  |  |
| `format.ts` | 69 | 94% |  |  | 6% |  |
| `headline.ts` | 66 |  | 94% |  |  | 6% |
| `quoted-figures.mjs` | 57 | 100% |  |  |  |  |
| `same-in-both.mjs` | 54 | 100% |  |  |  |  |
| `m5-labels.ts` | 49 | 98% |  |  |  | 2% |
| `structured.ts` | 48 | 100% |  |  |  |  |
| `sitemap.mjs` | 40 | 100% |  |  |  |  |
| `final-n.mjs` | 29 | 100% |  |  |  |  |
| `i18n.ts` | 26 | 96% |  |  |  | 4% |
| `m5-strip.ts` | 24 |  | 100% |  |  |  |
| `context.ts` | 16 |  | 100% |  |  |  |
| `flags.ts` | 8 | 100% |  |  |  |  |
| `analytics.ts` | 5 | 100% |  |  |  |  |
| `glossary.ts` | 2 | 100% |  |  |  |  |
