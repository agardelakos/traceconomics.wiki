# Code map SVG test 3 (temporary, delete after)

## How to read the map

| | Layer | The line's fastest test |
|---|---|---|
| 🟦 | **unit** | a unit test runs the line directly (fast; pytest or Vitest) |
| 🟧 | **integration** | only tests that run it with its real neighbours (files, the store, generated data) |
| 🟩 | **repository** | only tests that check the repository itself (they run no package code, so this colour never shows) |
| 🟨 | **e2e** | only the browser tests reach it, through the built site (Playwright) |
| ⬜ | **none** | no test runs the line |

- **Bar length:** the module's executable lines, on one scale per chart.
- **Segments:** each line counts once, for the fastest layer that runs it, so the segments add up to the bar.
- **Heatmaps:** a different count. Each cell is the share of the area's lines that suite runs at all, so a line run by several suites counts in each.
- **Data:** stage 0 of the code-map plan, commit `ef28db8`. Selenium per-test coverage isn't measured yet.

## Overview

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-overview-dark.svg"><img src="code-map-overview-light.svg" alt="Stacked bars: lines per area, split by the fastest layer that runs them" width="880"></picture>

| Area | Lines | 🟦 unit | 🟧 integration | 🟩 repository | 🟨 e2e | ⬜ none |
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

## Which suites run each area

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-heat-back-dark.svg"><img src="code-map-heat-back-light.svg" alt="Heatmap: share of each back-end area&#x27;s lines each pytest layer runs" width="880"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-heat-front-dark.svg"><img src="code-map-heat-front-light.svg" alt="Heatmap: share of each front-end area&#x27;s lines each suite runs" width="880"></picture>

## Back end: `module1`

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-module1-dark.svg"><img src="code-map-module1-light.svg" alt="Stacked bars: module1&#x27;s modules by layer" width="880"></picture>

| Module | Lines | 🟦 unit | 🟧 integration | 🟩 repository | 🟨 e2e | ⬜ none |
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

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-lib-dark.svg"><img src="code-map-site-lib-light.svg" alt="Stacked bars: the site&#x27;s lib files by layer" width="880"></picture>

| File | Lines | 🟦 unit | 🟧 integration | 🟩 repository | 🟨 e2e | ⬜ none |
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
