# Front end (site)

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

What the tests run comes from the coverage of commit [`3491c81`](https://github.com/agardelakos/traceconomics/commit/3491c81bd519573a7e5a3ca372bec1f7ab863d81). A test that runs a line doesn't always check it.

The site's own code (`site/src`: the scripts, the build code in `lib`, the components' and pages' script blocks), as the front-end coverage badge counts it. Vitest is measured per test file, so a file's Vitest cases are all the cases of the test files that run it; Playwright per case; Selenium per test. Statuses as on [the code map](Code-map#the-map). An `.astro` file's script block is numbered as the build numbers it; its line numbers count from the block's start.

[Code map](Code-map) · [lib](#lib) · [lib/pagefinder](#libpagefinder) · [scripts](#scripts) · [lib/engine](#libengine) · [pages](#pages) · [components](#components) · [layouts](#layouts) · [Playwright and Selenium compared](#playwright-and-selenium-compared)

## lib

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-lib-dark.svg"><img src="code-map-site-lib-light.svg" alt="Stacked bars: the lines of each file in lib, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `glossary-terms.mjs` | 93 | 100% |  |  |  |
| `twin-terms.mjs` | 86 | 100% |  |  |  |
| `income.ts` | 50 | 100% |  |  |  |
| `m5.ts` | 50 | 98% |  |  | 2% |
| `topics.ts` | 47 | 100% |  |  |  |
| `headline.ts` | 38 |  | 95% |  | 5% |
| `ui-rules.mjs` | 33 | 100% |  |  |  |
| `data.ts` | 32 | 47% | 53% |  |  |
| `quoted-figures.mjs` | 30 | 100% |  |  |  |
| `strips.ts` | 29 | 90% |  |  | 10% |
| `references.ts` | 28 |  | 100% |  |  |
| `m5-labels.ts` | 26 | 100% |  |  |  |
| `same-in-both.mjs` | 26 | 100% |  |  |  |
| `final-n.mjs` | 25 | 100% |  |  |  |
| `i18n.ts` | 22 | 95% |  |  | 5% |
| `sitemap.mjs` | 17 | 100% |  |  |  |
| `format.ts` | 14 | 71% |  | 21% | 7% |
| `structured.ts` | 13 | 100% |  |  |  |
| `flags.ts` | 5 | 100% |  |  |  |
| `analytics.ts` | 4 | 100% |  |  |  |
| `context.ts` | 3 |  | 100% |  |  |
| `glossary.ts` | 1 | 100% |  |  |  |

### `src/lib/glossary-terms.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/glossary-terms.mjs)

**Tests:** 93 lines with code: unit 93, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 4</summary>

Vitest unit:

- `src/lib/glossary-terms.test.ts`: [VT-GLOSS-001](Tests-Vitest#vt-gloss-001) finds an inflected Greek form, whatever its case, and only the first mention, [VT-GLOSS-002](Tests-Vitest#vt-gloss-002) prefers the longest form and respects word edges in Greek, [VT-GLOSS-003](Tests-Vitest#vt-gloss-003) leaves headings and links alone, then marks the next mention, [VT-GLOSS-004](Tests-Vitest#vt-gloss-004) doesn't mark a term on its own page, [VT-GLOSS-005](Tests-Vitest#vt-gloss-005) keeps the text around a term, [VT-GLOSS-006](Tests-Vitest#vt-gloss-006) refuses a form claimed by two terms, [VT-GLOSS-007](Tests-Vitest#vt-gloss-007) loads the real glossary in both languages without clashes, [VT-GLOSS-008](Tests-Vitest#vt-gloss-008) runs only on content pages in a site language and marks each term's first mention, [VT-GLOSS-009](Tests-Vitest#vt-gloss-009) leaves a term's own page unmarked, names steps' popovers by their file and reads each language once
- `src/lib/quoted-figures.test.ts`: [VT-FIGS-001](Tests-Vitest#vt-figs-001) finds numbers with a unit in both languages' ways of writing them, [VT-FIGS-002](Tests-Vitest#vt-figs-002) leaves out numbers without a unit and what a reader never sees, [VT-FIGS-003](Tests-Vitest#vt-figs-003) accepts only the figures listed for each pair, exactly as written, [VT-FIGS-004](Tests-Vitest#vt-figs-004) fails an entry that no longer matches any text and one without a known kind, [VT-FIGS-005](Tests-Vitest#vt-figs-005) finds the site's own text matching its list
- `src/lib/same-in-both.test.ts`: [VT-SAME-001](Tests-Vitest#vt-same-001) reads what a reader sees or hears: text and labels, not scripts or styles, [VT-SAME-002](Tests-Vitest#vt-same-002) compares figures place by place, and names the ones that didn't change and aren't explained, [VT-SAME-003](Tests-Vitest#vt-same-003) goes through every page of both builds and names the pages only one has
- `src/lib/twin-terms.test.ts`: [VT-TWINS-001](Tests-Vitest#vt-twins-001) accepts a Greek twin that uses the term in any form, case or final sigma, [VT-TWINS-002](Tests-Vitest#vt-twins-002) reports a Greek twin that says the concept another way, [VT-TWINS-003](Tests-Vitest#vt-twins-003) finds terms as the popovers do: longest form first, whole words only, [VT-TWINS-004](Tests-Vitest#vt-twins-004) ignores what readers never see: link targets, tags, code and placeholders, [VT-TWINS-005](Tests-Vitest#vt-twins-005) pairs a content page by its shown fields and by section, [VT-TWINS-006](Tests-Vitest#vt-twins-006) pairs a page whole when its headings differ in number, [VT-TWINS-007](Tests-Vitest#vt-twins-007) lists Greek terms the English lacks when asked for that direction, [VT-TWINS-008](Tests-Vitest#vt-twins-008) lets the allow-list only shrink: new misses and stale entries both fail, [VT-TWINS-009](Tests-Vitest#vt-twins-009) pairs every interface string and content page that has a Greek twin, in a fixed order, [VT-TWINS-010](Tests-Vitest#vt-twins-010) loads both languages' glossary terms and the allow-list's entries

</details>

### `src/lib/twin-terms.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/twin-terms.mjs)

**Tests:** 86 lines with code: unit 86, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 3</summary>

Vitest unit:

- `src/lib/quoted-figures.test.ts`: [VT-FIGS-001](Tests-Vitest#vt-figs-001) finds numbers with a unit in both languages' ways of writing them, [VT-FIGS-002](Tests-Vitest#vt-figs-002) leaves out numbers without a unit and what a reader never sees, [VT-FIGS-003](Tests-Vitest#vt-figs-003) accepts only the figures listed for each pair, exactly as written, [VT-FIGS-004](Tests-Vitest#vt-figs-004) fails an entry that no longer matches any text and one without a known kind, [VT-FIGS-005](Tests-Vitest#vt-figs-005) finds the site's own text matching its list
- `src/lib/same-in-both.test.ts`: [VT-SAME-001](Tests-Vitest#vt-same-001) reads what a reader sees or hears: text and labels, not scripts or styles, [VT-SAME-002](Tests-Vitest#vt-same-002) compares figures place by place, and names the ones that didn't change and aren't explained, [VT-SAME-003](Tests-Vitest#vt-same-003) goes through every page of both builds and names the pages only one has
- `src/lib/twin-terms.test.ts`: [VT-TWINS-001](Tests-Vitest#vt-twins-001) accepts a Greek twin that uses the term in any form, case or final sigma, [VT-TWINS-002](Tests-Vitest#vt-twins-002) reports a Greek twin that says the concept another way, [VT-TWINS-003](Tests-Vitest#vt-twins-003) finds terms as the popovers do: longest form first, whole words only, [VT-TWINS-004](Tests-Vitest#vt-twins-004) ignores what readers never see: link targets, tags, code and placeholders, [VT-TWINS-005](Tests-Vitest#vt-twins-005) pairs a content page by its shown fields and by section, [VT-TWINS-006](Tests-Vitest#vt-twins-006) pairs a page whole when its headings differ in number, [VT-TWINS-007](Tests-Vitest#vt-twins-007) lists Greek terms the English lacks when asked for that direction, [VT-TWINS-008](Tests-Vitest#vt-twins-008) lets the allow-list only shrink: new misses and stale entries both fail, [VT-TWINS-009](Tests-Vitest#vt-twins-009) pairs every interface string and content page that has a Greek twin, in a fixed order, [VT-TWINS-010](Tests-Vitest#vt-twins-010) loads both languages' glossary terms and the allow-list's entries

</details>

### `src/lib/income.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/income.ts)

**Tests:** 50 lines with code: unit 50, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1, Playwright 35, Selenium 41</summary>

Vitest unit:

- `src/lib/income.test.ts`: [VT-INCOME-001](Tests-Vitest#vt-income-001) follows the modified OECD scale, [VT-INCOME-002](Tests-Vitest#vt-income-002) refuses nobody aged 14 or over, a negative number of children, or a fractional person, [VT-INCOME-003](Tests-Vitest#vt-income-003) gives every offered type a different size, [VT-INCOME-004](Tests-Vitest#vt-income-004) uses the published cut-offs as they are for one person, [VT-INCOME-005](Tests-Vitest#vt-income-005) scales them by the household's size, [VT-INCOME-006](Tests-Vitest#vt-income-006) refuses a missing cut-off, [VT-INCOME-007](Tests-Vitest#vt-income-007) writes euros the same way in every language, [VT-INCOME-008](Tests-Vitest#vt-income-008) puts an income in its fifth, per adult equivalent, [VT-INCOME-009](Tests-Vitest#vt-income-009) counts a cut-off as the top of its fifth, [VT-INCOME-010](Tests-Vitest#vt-income-010) names the fifth across a limit within 5%, [VT-INCOME-011](Tests-Vitest#vt-income-011) refuses an impossible income, [VT-INCOME-012](Tests-Vitest#vt-income-012) reads amounts typed either language's way, [VT-INCOME-013](Tests-Vitest#vt-income-013) refuses what isn't an amount, [VT-INCOME-014](Tests-Vitest#vt-income-014) counts adults and dependent children as Eurostat does, [VT-INCOME-015](Tests-Vitest#vt-income-015) has no type without an adult, and never counts more dependents than people

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

### `src/lib/m5.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/m5.ts)

**Tests:** 50 lines with code: unit 49, integration 0, e2e 0, none 1 (no test: lines [65](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/m5.ts#L65)).

<details><summary>Tests that run it: Vitest unit 2, Vitest integration 1</summary>

Vitest unit:

- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order
- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/topics.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/topics.ts)

**Tests:** 47 lines with code: unit 47, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 3, Vitest integration 1</summary>

Vitest unit:

- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order
- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone
- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/headline.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/headline.ts)

**Tests:** 38 lines with code: unit 0, integration 36, e2e 0, none 2 (no test: lines [45](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/headline.ts#L45), [60](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/headline.ts#L60)).

<details><summary>Tests that run it: Vitest integration 1</summary>

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/ui-rules.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/ui-rules.mjs)

**Tests:** 33 lines with code: unit 33, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/ui-rules.test.ts`: [VT-UIRULES-001](Tests-Vitest#vt-uirules-001) refuse inline styles other than custom properties, [VT-UIRULES-002](Tests-Vitest#vt-uirules-002) refuse &lt;style&gt; blocks, &lt;nav&gt; in pages and breadcrumb markup outside its component, [VT-UIRULES-003](Tests-Vitest#vt-uirules-003) hold on every .astro file of the site, [VT-UIRULES-004](Tests-Vitest#vt-uirules-004) know which addresses are pages inside a section, [VT-UIRULES-005](Tests-Vitest#vt-uirules-005) require one strip with one current item on a page inside a section

</details>

### `src/lib/data.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/data.ts)

**Tests:** 32 lines with code: unit 15, integration 17, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 2, Vitest integration 1</summary>

Vitest unit:

- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order
- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/quoted-figures.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/quoted-figures.mjs)

**Tests:** 30 lines with code: unit 30, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 2</summary>

Vitest unit:

- `src/lib/quoted-figures.test.ts`: [VT-FIGS-001](Tests-Vitest#vt-figs-001) finds numbers with a unit in both languages' ways of writing them, [VT-FIGS-002](Tests-Vitest#vt-figs-002) leaves out numbers without a unit and what a reader never sees, [VT-FIGS-003](Tests-Vitest#vt-figs-003) accepts only the figures listed for each pair, exactly as written, [VT-FIGS-004](Tests-Vitest#vt-figs-004) fails an entry that no longer matches any text and one without a known kind, [VT-FIGS-005](Tests-Vitest#vt-figs-005) finds the site's own text matching its list
- `src/lib/same-in-both.test.ts`: [VT-SAME-001](Tests-Vitest#vt-same-001) reads what a reader sees or hears: text and labels, not scripts or styles, [VT-SAME-002](Tests-Vitest#vt-same-002) compares figures place by place, and names the ones that didn't change and aren't explained, [VT-SAME-003](Tests-Vitest#vt-same-003) goes through every page of both builds and names the pages only one has

</details>

### `src/lib/strips.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/strips.ts)

**Tests:** 29 lines with code: unit 26, integration 0, e2e 0, none 3 (no test: lines [33–34](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/strips.ts#L33-L34), [38](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/strips.ts#L38)).

<details><summary>Tests that run it: Vitest unit 1, Vitest integration 1</summary>

Vitest unit:

- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/references.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/references.ts)

**Tests:** 28 lines with code: unit 0, integration 28, e2e 0, none 0.

<details><summary>Tests that run it: Vitest integration 1</summary>

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/m5-labels.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/m5-labels.ts)

**Tests:** 26 lines with code: unit 26, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order

</details>

### `src/lib/same-in-both.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/same-in-both.mjs)

**Tests:** 26 lines with code: unit 26, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/same-in-both.test.ts`: [VT-SAME-001](Tests-Vitest#vt-same-001) reads what a reader sees or hears: text and labels, not scripts or styles, [VT-SAME-002](Tests-Vitest#vt-same-002) compares figures place by place, and names the ones that didn't change and aren't explained, [VT-SAME-003](Tests-Vitest#vt-same-003) goes through every page of both builds and names the pages only one has

</details>

### `src/lib/final-n.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/final-n.mjs)

**Tests:** 25 lines with code: unit 25, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/final-n.test.ts`: [VT-FINALN-001](Tests-Vitest#vt-finaln-001) knows which sounds keep the ν, [VT-FINALN-002](Tests-Vitest#vt-finaln-002) accepts the rule's own examples and finds the breaks of «δε(ν)» both ways, [VT-FINALN-003](Tests-Vitest#vt-finaln-003) checks the article «τη(ν)» and «στη(ν)» both ways, [VT-FINALN-004](Tests-Vitest#vt-finaln-004) judges «μη(ν)» and «αυτή(ν)» only where a ν is too many, [VT-FINALN-005](Tests-Vitest#vt-finaln-005) leaves the contrast particle and words in other scripts alone

</details>

### `src/lib/i18n.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/i18n.ts)

**Tests:** 22 lines with code: unit 21, integration 0, e2e 0, none 1 (no test: lines [22](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/i18n.ts#L22)).

<details><summary>Tests that run it: Vitest unit 4, Vitest integration 1</summary>

Vitest unit:

- `src/lib/i18n.test.ts`: [VT-I18N-001](Tests-Vitest#vt-i18n-001) returns a text in each language, with its slots filled, [VT-I18N-002](Tests-Vitest#vt-i18n-002) refuses a missing key, never falling back to the other language, [VT-I18N-003](Tests-Vitest#vt-i18n-003) refuses a missing slot value, [VT-I18N-004](Tests-Vitest#vt-i18n-004) have the same keys, [VT-I18N-005](Tests-Vitest#vt-i18n-005) offer only built languages, at least one, [VT-I18N-006](Tests-Vitest#vt-i18n-006) switch to the other language, [VT-I18N-007](Tests-Vitest#vt-i18n-007) puts a path under its language, with one slash at each end
- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order
- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone
- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/sitemap.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/sitemap.mjs)

**Tests:** 17 lines with code: unit 17, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/structured.test.ts`: [VT-STRUCT-001](Tests-Vitest#vt-struct-001) gives full addresses, the licence's address and each file's media type, [VT-STRUCT-002](Tests-Vitest#vt-struct-002) refuses a licence or a file type it doesn't know, rather than guess, [VT-STRUCT-003](Tests-Vitest#vt-struct-003) can't close its script element, and reads back the same, [VT-STRUCT-004](Tests-Vitest#vt-struct-004) lists each page in an offered language once, sorted, with full addresses, [VT-STRUCT-005](Tests-Vitest#vt-struct-005) writes sitemap.xml into the build's folder for the languages the site offers, [VT-STRUCT-006](Tests-Vitest#vt-struct-006) stops the build when the Astro config has no site address

</details>

### `src/lib/format.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/format.ts)

**Tests:** 14 lines with code: unit 10, integration 0, e2e 3, none 1.

<details><summary>Tests that run it: Vitest unit 5, Vitest integration 1, Playwright 131, Selenium 119</summary>

Vitest unit:

- `src/lib/format.test.ts`: [VT-FMT-001](Tests-Vitest#vt-fmt-001) keeps each language's decimal mark, [VT-FMT-002](Tests-Vitest#vt-fmt-002) splits thousands with a narrow space in both languages
- `src/lib/i18n.test.ts`: [VT-I18N-001](Tests-Vitest#vt-i18n-001) returns a text in each language, with its slots filled, [VT-I18N-002](Tests-Vitest#vt-i18n-002) refuses a missing key, never falling back to the other language, [VT-I18N-003](Tests-Vitest#vt-i18n-003) refuses a missing slot value, [VT-I18N-004](Tests-Vitest#vt-i18n-004) have the same keys, [VT-I18N-005](Tests-Vitest#vt-i18n-005) offer only built languages, at least one, [VT-I18N-006](Tests-Vitest#vt-i18n-006) switch to the other language, [VT-I18N-007](Tests-Vitest#vt-i18n-007) puts a path under its language, with one slash at each end
- `src/lib/m5.test.ts`: [VT-M5-001](Tests-Vitest#vt-m5-001) says where a check stands from its differences alone, [VT-M5-002](Tests-Vitest#vt-m5-002) gives each check an address without its country, and groups findings by page, [VT-M5-003](Tests-Vitest#vt-m5-003) is live for Greece with its four pages, and its texts are Greece's, [VT-M5-004](Tests-Vitest#vt-m5-004) names a period of the survey's spending table by year, column and item, in either language, [VT-M5-005](Tests-Vitest#vt-m5-005) joins the years where everything agrees and puts checks with differences first, [VT-M5-006](Tests-Vitest#vt-m5-006) gives a question's card one chip per kind of source, named by who we take it from, [VT-M5-007](Tests-Vitest#vt-m5-007) names a check's glossary term by its published source, and counts rounding-only figures, [VT-M5-008](Tests-Vitest#vt-m5-008) states the years checked and lists the causes in their fixed order
- `src/lib/strips.test.ts`: [VT-STRIP-001](Tests-Vitest#vt-strip-001) has a row for every section declared with pages of its own, and for no other, [VT-STRIP-002](Tests-Vitest#vt-strip-002) is built only for a page inside a declared section, and refuses a page inside any other, [VT-STRIP-003](Tests-Vitest#vt-strip-003) marks the page being read, or its parent, and only that, [VT-STRIP-004](Tests-Vitest#vt-strip-004) is built for a check's page in each language, from the page's address alone
- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/lib/structured.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/structured.ts)

**Tests:** 13 lines with code: unit 13, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/structured.test.ts`: [VT-STRUCT-001](Tests-Vitest#vt-struct-001) gives full addresses, the licence's address and each file's media type, [VT-STRUCT-002](Tests-Vitest#vt-struct-002) refuses a licence or a file type it doesn't know, rather than guess, [VT-STRUCT-003](Tests-Vitest#vt-struct-003) can't close its script element, and reads back the same, [VT-STRUCT-004](Tests-Vitest#vt-struct-004) lists each page in an offered language once, sorted, with full addresses, [VT-STRUCT-005](Tests-Vitest#vt-struct-005) writes sitemap.xml into the build's folder for the languages the site offers, [VT-STRUCT-006](Tests-Vitest#vt-struct-006) stops the build when the Astro config has no site address

</details>

### `src/lib/flags.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/flags.ts)

**Tests:** 5 lines with code: unit 5, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

</details>

### `src/lib/analytics.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/analytics.ts)

**Tests:** 4 lines with code: unit 4, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

</details>

### `src/lib/context.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/context.ts)

**Tests:** 3 lines with code: unit 0, integration 3, e2e 0, none 0.

<details><summary>Tests that run it: Vitest integration 1</summary>

Vitest integration:

- `src/lib/data-files.test.ts`: [VT-DATA-001](Tests-Vitest#vt-data-001) name a default setting that exists, [VT-DATA-002](Tests-Vitest#vt-data-002) say what is missing when a file isn't there, [VT-DATA-003](Tests-Vitest#vt-data-003) give a series' month axis, one entry per value, [VT-DATA-004](Tests-Vitest#vt-data-004) find the last month with a value, [VT-DATA-005](Tests-Vitest#vt-data-005) carry both the published rate and ours, each with its month, [VT-DATA-006](Tests-Vitest#vt-data-006) price the base month's shopping for the poorest and richest fifth, as the index says, [VT-DATA-007](Tests-Vitest#vt-data-007) draw the faint line inside its 330×112 box, [VT-DATA-008](Tests-Vitest#vt-data-008) formats every entry, with a link where it has a DOI or address, [VT-DATA-009](Tests-Vitest#vt-data-009) refuses an unknown key, [VT-DATA-010](Tests-Vitest#vt-data-010) name the peak's year from the peak month, [VT-DATA-011](Tests-Vitest#vt-data-011) show the poorest fifth's average rate above the richest fifth's, [VT-DATA-012](Tests-Vitest#vt-data-012) give both fifths a food share above zero, [VT-DATA-013](Tests-Vitest#vt-data-013) offer the poorest fifth as a calculator preset, [VT-DATA-014](Tests-Vitest#vt-data-014) list every month across a year boundary, [VT-DATA-015](Tests-Vitest#vt-data-015) list the consistency topic's checks and questions in the bar's third row, the one being read marked

</details>

### `src/lib/glossary.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/glossary.ts)

**Tests:** 1 lines with code: unit 1, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/topics.test.ts`: [VT-TOPICS-001](Tests-Vitest#vt-topics-001) each have a unique slug, and live ones cover at least one country, [VT-TOPICS-002](Tests-Vitest#vt-topics-002) are found by slug, or refused, [VT-TOPICS-003](Tests-Vitest#vt-topics-003) give addresses only for pages that exist, [VT-TOPICS-004](Tests-Vitest#vt-topics-004) give the path inside a language, [VT-TOPICS-005](Tests-Vitest#vt-topics-005) build one page per language and country, [VT-TOPICS-006](Tests-Vitest#vt-topics-006) are the live topics' countries, as two-letter codes, [VT-TOPICS-007](Tests-Vitest#vt-topics-007) have a page and a data page, and an unknown one has neither, [VT-TOPICS-008](Tests-Vitest#vt-topics-008) each have a statistics office, then Eurostat, [VT-TOPICS-009](Tests-Vitest#vt-topics-009) each have a flag, drawn as a hidden SVG; a country without one stops the build, [VT-TOPICS-010](Tests-Vitest#vt-topics-010) have their own written texts, never Greece's borrowed, [VT-TOPICS-011](Tests-Vitest#vt-topics-011) are distinct, [VT-TOPICS-012](Tests-Vitest#vt-topics-012) is on only in release builds, [VT-TOPICS-013](Tests-Vitest#vt-topics-013) loads from Cloudflare over https

</details>

## lib/pagefinder

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-lib-pagefinder-dark.svg"><img src="code-map-site-lib-pagefinder-light.svg" alt="Stacked bars: the lines of each file in lib/pagefinder, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `rules.ts` | 271 | 100% |  |  |  |
| `wordlist.mjs` | 152 | 84% |  |  | 16% |
| `search.ts` | 73 | 100% |  |  |  |
| `synonyms.mjs` | 1 | 100% |  |  |  |

### `src/lib/pagefinder/rules.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts)

**Tests:** 271 lines with code: unit 271, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 3, Playwright 131, Selenium 119</summary>

Vitest unit:

- `src/lib/pagefinder/rules.test.ts`: [VT-FINDER-001](Tests-Vitest#vt-finder-001) reduce a question to the same simplified words as the Python rules, [VT-FINDER-002](Tests-Vitest#vt-finder-002) match the same pairs of words as the Python rules, [VT-FINDER-003](Tests-Vitest#vt-finder-003) answer every saved question as the Python rules do
- `src/lib/pagefinder/search.test.ts`: [VT-FINDER-004](Tests-Vitest#vt-finder-004) completes the word being typed, [VT-FINDER-005](Tests-Vitest#vt-finder-005) never takes a whole small word for the start of another, [VT-FINDER-006](Tests-Vitest#vt-finder-006) says which year it didn't use, [VT-FINDER-007](Tests-Vitest#vt-finder-007) gives the reason when there is no page, or only one that comes near, [VT-FINDER-008](Tests-Vitest#vt-finder-008) links a page in the reader's language, with its settings in the address and in the name
- `src/lib/pagefinder/wordlist.test.ts`: [VT-FINDER-009](Tests-Vitest#vt-finder-009) names only pages the build has, [VT-FINDER-010](Tests-Vitest#vt-finder-010) is refused by the site check when it leads to a page that wasn't built, [VT-FINDER-011](Tests-Vitest#vt-finder-011) says which country a page is about when two pages share a title, [VT-FINDER-012](Tests-Vitest#vt-finder-012) has synonyms only for pages the site's sources can build, [VT-FINDER-013](Tests-Vitest#vt-finder-013) knows the same Explore settings as Explore's own script

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/lib/pagefinder/wordlist.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs)

**Tests:** 152 lines with code: unit 128, integration 0, e2e 0, none 24 (no test: lines [373–377](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L373-L377), [380–381](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L380-L381), [388–392](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L388-L392), [394–398](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L394-L398), [412–413](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L412-L413), [415](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L415), [417–420](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/wordlist.mjs#L417-L420)).

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/pagefinder/wordlist.test.ts`: [VT-FINDER-009](Tests-Vitest#vt-finder-009) names only pages the build has, [VT-FINDER-010](Tests-Vitest#vt-finder-010) is refused by the site check when it leads to a page that wasn't built, [VT-FINDER-011](Tests-Vitest#vt-finder-011) says which country a page is about when two pages share a title, [VT-FINDER-012](Tests-Vitest#vt-finder-012) has synonyms only for pages the site's sources can build, [VT-FINDER-013](Tests-Vitest#vt-finder-013) knows the same Explore settings as Explore's own script

</details>

### `src/lib/pagefinder/search.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts)

**Tests:** 73 lines with code: unit 73, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1, Playwright 131, Selenium 119</summary>

Vitest unit:

- `src/lib/pagefinder/search.test.ts`: [VT-FINDER-004](Tests-Vitest#vt-finder-004) completes the word being typed, [VT-FINDER-005](Tests-Vitest#vt-finder-005) never takes a whole small word for the start of another, [VT-FINDER-006](Tests-Vitest#vt-finder-006) says which year it didn't use, [VT-FINDER-007](Tests-Vitest#vt-finder-007) gives the reason when there is no page, or only one that comes near, [VT-FINDER-008](Tests-Vitest#vt-finder-008) links a page in the reader's language, with its settings in the address and in the name

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/lib/pagefinder/synonyms.mjs`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/synonyms.mjs)

**Tests:** 1 lines with code: unit 1, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1</summary>

Vitest unit:

- `src/lib/pagefinder/wordlist.test.ts`: [VT-FINDER-009](Tests-Vitest#vt-finder-009) names only pages the build has, [VT-FINDER-010](Tests-Vitest#vt-finder-010) is refused by the site check when it leads to a page that wasn't built, [VT-FINDER-011](Tests-Vitest#vt-finder-011) says which country a page is about when two pages share a title, [VT-FINDER-012](Tests-Vitest#vt-finder-012) has synonyms only for pages the site's sources can build, [VT-FINDER-013](Tests-Vitest#vt-finder-013) knows the same Explore settings as Explore's own script

</details>

## scripts

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-scripts-dark.svg"><img src="code-map-site-scripts-light.svg" alt="Stacked bars: the lines of each file in scripts, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `explore.ts` | 203 |  |  | 96% | 4% |
| `calculator.ts` | 106 |  |  | 100% |  |
| `page-search.ts` | 39 |  |  | 100% |  |
| `chart.ts` | 34 |  |  | 100% |  |
| `theme.ts` | 19 |  |  | 100% |  |
| `finder.ts` | 18 |  |  | 100% |  |
| `income.ts` | 17 |  |  | 100% |  |
| `m5-filter.ts` | 15 |  |  | 100% |  |
| `terms.ts` | 13 |  |  | 100% |  |
| `topic-bar.ts` | 13 |  |  | 100% |  |

### `src/scripts/explore.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts)

**Tests:** 203 lines with code: unit 0, integration 0, e2e 195, none 8 (no test: lines [245–246](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L245-L246), [248](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L248), [469](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L469), [477–478](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L477-L478), [482–483](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L482-L483)).

<details><summary>Tests that run it: Playwright 31, Selenium 32</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/scripts/calculator.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/calculator.ts)

**Tests:** 106 lines with code: unit 0, integration 0, e2e 106, none 0.

<details><summary>Tests that run it: Playwright 17, Selenium 20</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/scripts/page-search.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts)

**Tests:** 39 lines with code: unit 0, integration 0, e2e 39, none 0.

<details><summary>Tests that run it: Playwright 131, Selenium 119</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/scripts/chart.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/chart.ts)

**Tests:** 34 lines with code: unit 0, integration 0, e2e 34, none 0.

<details><summary>Tests that run it: Playwright 44, Selenium 47</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/scripts/theme.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/theme.ts)

**Tests:** 19 lines with code: unit 0, integration 0, e2e 19, none 0.

<details><summary>Tests that run it: Playwright 131, Selenium 119</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/scripts/finder.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/finder.ts)

**Tests:** 18 lines with code: unit 0, integration 0, e2e 18, none 0.

<details><summary>Tests that run it: Playwright 24, Selenium 26</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

### `src/scripts/income.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/income.ts)

**Tests:** 17 lines with code: unit 0, integration 0, e2e 17, none 0.

<details><summary>Tests that run it: Playwright 24, Selenium 26</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

### `src/scripts/m5-filter.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/m5-filter.ts)

**Tests:** 15 lines with code: unit 0, integration 0, e2e 15, none 0.

<details><summary>Tests that run it: Playwright 8, Selenium 9</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/scripts/terms.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/terms.ts)

**Tests:** 13 lines with code: unit 0, integration 0, e2e 13, none 0.

<details><summary>Tests that run it: Playwright 131, Selenium 119</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/scripts/topic-bar.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/topic-bar.ts)

**Tests:** 13 lines with code: unit 0, integration 0, e2e 13, none 0.

<details><summary>Tests that run it: Playwright 91, Selenium 92</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

## lib/engine

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-lib-engine-dark.svg"><img src="code-map-site-lib-engine-light.svg" alt="Stacked bars: the lines of each file in lib/engine, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `calculator.ts` | 75 | 85% | 15% |  |  |
| `round.ts` | 17 | 100% |  |  |  |

### `src/lib/engine/calculator.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/engine/calculator.ts)

**Tests:** 75 lines with code: unit 64, integration 11, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1, Vitest integration 1, Playwright 17, Selenium 20</summary>

Vitest unit:

- `src/lib/engine/calculator.test.ts`: [VT-CALCENG-001](Tests-Vitest#vt-calceng-001) rounds an exact halfway case to the even digit, like the pipeline, [VT-CALCENG-002](Tests-Vitest#vt-calceng-002) rounds everything else to the nearest, [VT-CALCENG-003](Tests-Vitest#vt-calceng-003) averages ratios with the weights and chains at December, [VT-CALCENG-004](Tests-Vitest#vt-calceng-004) untouched shares give back the preset exactly, [VT-CALCENG-005](Tests-Vitest#vt-calceng-005) new shares keep each year's mix inside a division

Vitest integration:

- `src/lib/engine/parity.test.ts`: [VT-PARITY-001](Tests-Vitest#vt-parity-001) has the exported files, [VT-PARITY-002](Tests-Vitest#vt-parity-002) index, annual, monthly and annual-average rates match

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/lib/engine/round.ts`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/engine/round.ts)

**Tests:** 17 lines with code: unit 17, integration 0, e2e 0, none 0.

<details><summary>Tests that run it: Vitest unit 1, Vitest integration 1, Playwright 16, Selenium 19</summary>

Vitest unit:

- `src/lib/engine/calculator.test.ts`: [VT-CALCENG-001](Tests-Vitest#vt-calceng-001) rounds an exact halfway case to the even digit, like the pipeline, [VT-CALCENG-002](Tests-Vitest#vt-calceng-002) rounds everything else to the nearest, [VT-CALCENG-003](Tests-Vitest#vt-calceng-003) averages ratios with the weights and chains at December, [VT-CALCENG-004](Tests-Vitest#vt-calceng-004) untouched shares give back the preset exactly, [VT-CALCENG-005](Tests-Vitest#vt-calceng-005) new shares keep each year's mix inside a division

Vitest integration:

- `src/lib/engine/parity.test.ts`: [VT-PARITY-001](Tests-Vitest#vt-parity-001) has the exported files, [VT-PARITY-002](Tests-Vitest#vt-parity-002) index, annual, monthly and annual-average rates match

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

## pages

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-pages-dark.svg"><img src="code-map-site-pages-light.svg" alt="Stacked bars: the lines of each file in pages, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `index.astro (script 0)` | 7 |  |  | 100% |  |
| `[country].astro (script 0)` | 6 |  |  | 100% |  |
| `groups.astro (script 0)` | 4 |  |  | 100% |  |
| `calculator.astro (script 0)` | 2 |  |  | 100% |  |
| `explore.astro (script 0)` | 2 |  |  | 100% |  |

### `src/pages/[lang]/glossary/index.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/pages/[lang]/glossary/index.astro)

**Tests:** 7 lines with code: unit 0, integration 0, e2e 7, none 0.

<details><summary>Tests that run it: Playwright 10, Selenium 13</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page

</details>

### `src/pages/[lang]/data/[country].astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/pages/[lang]/data/[country].astro)

**Tests:** 6 lines with code: unit 0, integration 0, e2e 6, none 0.

<details><summary>Tests that run it: Playwright 8, Selenium 10</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/pages/[lang]/[country]/inflation-by-group/groups.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/pages/[lang]/[country]/inflation-by-group/groups.astro)

**Tests:** 4 lines with code: unit 0, integration 0, e2e 4, none 0.

<details><summary>Tests that run it: Playwright 24, Selenium 26</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

### `src/pages/[lang]/[country]/inflation-by-group/calculator.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/pages/[lang]/[country]/inflation-by-group/calculator.astro)

**Tests:** 2 lines with code: unit 0, integration 0, e2e 2, none 0.

<details><summary>Tests that run it: Playwright 17, Selenium 20</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/pages/[lang]/[country]/inflation-by-group/explore.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/pages/[lang]/[country]/inflation-by-group/explore.astro)

**Tests:** 2 lines with code: unit 0, integration 0, e2e 2, none 0.

<details><summary>Tests that run it: Playwright 31, Selenium 32</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

## components

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-components-dark.svg"><img src="code-map-site-components-light.svg" alt="Stacked bars: the lines of each file in components, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `CountryBar.astro (script 0)` | 1 |  |  | 100% |  |
| `SiteHeader.astro (script 0)` | 1 |  |  | 100% |  |
| `TopicBar.astro (script 0)` | 1 |  |  | 100% |  |
| `M5CheckCards.astro (script 0)` | 1 |  |  | 100% |  |

### `src/components/CountryBar.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/components/CountryBar.astro)

**Tests:** 1 lines with code: unit 0, integration 0, e2e 1, none 0.

<details><summary>Tests that run it: Playwright 90, Selenium 91</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it

</details>

### `src/components/SiteHeader.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/components/SiteHeader.astro)

**Tests:** 1 lines with code: unit 0, integration 0, e2e 1, none 0.

<details><summary>Tests that run it: Playwright 131, Selenium 119</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

### `src/components/TopicBar.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/components/TopicBar.astro)

**Tests:** 1 lines with code: unit 0, integration 0, e2e 1, none 0.

<details><summary>Tests that run it: Playwright 4, Selenium 5</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

### `src/components/topics/official-figures-consistency/M5CheckCards.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/components/topics/official-figures-consistency/M5CheckCards.astro)

**Tests:** 1 lines with code: unit 0, integration 0, e2e 1, none 0.

<details><summary>Tests that run it: Playwright 8, Selenium 9</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads

</details>

## layouts

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-site-layouts-dark.svg"><img src="code-map-site-layouts-light.svg" alt="Stacked bars: the lines of each file in layouts, by status" width="880"></picture>

| File | Lines | unit | integration | e2e | none |
|---|--:|--:|--:|--:|--:|
| `Base.astro (script 0)` | 1 |  |  | 100% |  |

### `src/layouts/Base.astro (script 0)`

[source](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/layouts/Base.astro)

**Tests:** 1 lines with code: unit 0, integration 0, e2e 1, none 0.

<details><summary>Tests that run it: Playwright 131, Selenium 119</summary>

Playwright:

- [PW-A11Y-001](Tests-Playwright#pw-a11y-001) every kind of page passes the accessibility check, in each language, width and colour scheme
- [PW-A11Y-002](Tests-Playwright#pw-a11y-002) the home page passes the accessibility check with each header menu open
- [PW-A11Y-003](Tests-Playwright#pw-a11y-003) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [PW-CALC-001](Tests-Playwright#pw-calc-001) untouched, it shows the published series' latest rate
- [PW-CALC-002](Tests-Playwright#pw-calc-002) another starting group shows its own rate and goes in the address
- [PW-CALC-003](Tests-Playwright#pw-calc-003) a household type is a starting group too
- [PW-CALC-004](Tests-Playwright#pw-calc-004) the group finder's link starts from its group
- [PW-CALC-005](Tests-Playwright#pw-calc-005) moving a slider gives the engine's rate, adjusts the others, and Reset undoes it
- [PW-CALC-006](Tests-Playwright#pw-calc-006) in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares
- [PW-CALC-007](Tests-Playwright#pw-calc-007) it says so instead of showing a number
- [PW-CALC-008](Tests-Playwright#pw-calc-008) an unknown starting group falls back to the default
- [PW-CALC-009](Tests-Playwright#pw-calc-009) a new starting group resets the sliders
- [PW-CALC-010](Tests-Playwright#pw-calc-010) the chart's label names the starting group, then your basket
- [PW-EXPL-001](Tests-Playwright#pw-expl-001) the default view's summary is the default setting's latest values
- [PW-EXPL-002](Tests-Playwright#pw-expl-002) the data table lists every month, newest first, with the file's values
- [PW-EXPL-003](Tests-Playwright#pw-expl-003) groups toggle on and off, up to six, never none, and go in the address
- [PW-EXPL-004](Tests-Playwright#pw-expl-004) changing an option loads that setting, counts the change, and puts only that in the address
- [PW-EXPL-005](Tests-Playwright#pw-expl-005) a shared address opens the same view
- [PW-EXPL-006](Tests-Playwright#pw-expl-006) an option Greece can't have is not offered
- [PW-EXPL-007](Tests-Playwright#pw-expl-007) another measure changes the summary; the gap is for the annual rate only
- [PW-EXPL-008](Tests-Playwright#pw-expl-008) household types are a family of their own: each draws its line from the file
- [PW-EXPL-009](Tests-Playwright#pw-expl-009) the gap note shows when the poorest or richest fifth isn't drawn
- [PW-EXPL-010](Tests-Playwright#pw-expl-010) one group: its latest rate, split by category, with the rest folded
- [PW-EXPL-011](Tests-Playwright#pw-expl-011) two groups: a difference line per category, and the gap between them
- [PW-EXPL-012](Tests-Playwright#pw-expl-012) the files link and the citation follow the setting
- [PW-EXPL-013](Tests-Playwright#pw-expl-013) the chart says so, and Retry tries again
- [PW-EXPL-014](Tests-Playwright#pw-expl-014) full screen shows the chart alone, and the button says how to leave
- [PW-EXPL-015](Tests-Playwright#pw-expl-015) unknown values in a shared address fall back to the defaults
- [PW-EXPL-016](Tests-Playwright#pw-expl-016) an old link asking for an option Greece can't have falls back to the default
- [PW-EXPL-017](Tests-Playwright#pw-expl-017) back at the annual rate, the measure leaves the address
- [PW-EXPL-018](Tests-Playwright#pw-expl-018) with the gap off, the address says so and the gap panel is hidden
- [PW-EXPL-019](Tests-Playwright#pw-expl-019) following the files link opens the data page with the setting's box open
- [PW-EXPL-020](Tests-Playwright#pw-expl-020) months an option leaves out are noted, with the reason
- [PW-EXPL-021](Tests-Playwright#pw-expl-021) the last group can't be unpicked
- [PW-EXPL-022](Tests-Playwright#pw-expl-022) each of the six household types is offered as a group
- [PW-EXPL-023](Tests-Playwright#pw-expl-023) a price source that publishes later says which month it doesn't have yet
- [PW-GRP-001](Tests-Playwright#pw-grp-001) shows the form (not the no-script note) and asks for an income first
- [PW-GRP-002](Tests-Playwright#pw-grp-002) the household type follows Eurostat's dependent-child rule
- [PW-GRP-003](Tests-Playwright#pw-grp-003) places a yearly income in its fifth, and says how big the household counts
- [PW-GRP-004](Tests-Playwright#pw-grp-004) a monthly amount counts as a twelfth of the year
- [PW-GRP-005](Tests-Playwright#pw-grp-005) an income just past a limit says it could be either group
- [PW-GRP-006](Tests-Playwright#pw-grp-006) home and main income add their groups; the links carry the groups, never the income
- [PW-GRP-007](Tests-Playwright#pw-grp-007) without an income, the household type, home and main-income groups
- [PW-GRP-008](Tests-Playwright#pw-grp-008) out-of-range household numbers are kept within bounds for the sums
- [PW-GRP-009](Tests-Playwright#pw-grp-009) the start buttons open the calculator from that group
- [PW-GRP-010](Tests-Playwright#pw-grp-010) each household type shows its ranges and its size
- [PW-GRP-011](Tests-Playwright#pw-grp-011) Other opens the boxes for any household
- [PW-GRP-012](Tests-Playwright#pw-grp-012) purchasing power standards replace euros
- [PW-GRP-013](Tests-Playwright#pw-grp-013) Eurostat's limits are one click away, in both units
- [PW-GRP-014](Tests-Playwright#pw-grp-014) our limits say how they are made
- [PW-GRP-015](Tests-Playwright#pw-grp-015) each type's share of households and its surveyed households, from the file
- [PW-GRP-017](Tests-Playwright#pw-grp-017) for the same income year, a note says how far Eurostat's limits are from ours
- [PW-GRP-019](Tests-Playwright#pw-grp-019) an entry that isn't a positive income is ignored
- [PW-LINK-002](Tests-Playwright#pw-link-002) every page in the sitemap loads, with a heading, and logs no error
- [PW-M5-001](Tests-Playwright#pw-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [PW-M5-002](Tests-Playwright#pw-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [PW-M5-003](Tests-Playwright#pw-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [PW-M5-004](Tests-Playwright#pw-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [PW-M5-005](Tests-Playwright#pw-m5-005) the home page's country card and the data page lead to the topic and its files
- [PW-M5-006](Tests-Playwright#pw-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [PW-M5-007](Tests-Playwright#pw-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [PW-M5-008](Tests-Playwright#pw-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [PW-M5-009](Tests-Playwright#pw-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [PW-M5-010](Tests-Playwright#pw-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [PW-M5-011](Tests-Playwright#pw-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [PW-M5-012](Tests-Playwright#pw-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [PW-M5-013](Tests-Playwright#pw-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [PW-M5-014](Tests-Playwright#pw-m5-014) the Checks page's status buttons show one status's checks at a time
- [PW-M5-015](Tests-Playwright#pw-m5-015) the Checks page gives every check as a card, explained first
- [PW-M5-016](Tests-Playwright#pw-m5-016) the topic's page across countries gives its question and a card per country
- [PW-M5-017](Tests-Playwright#pw-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [PW-M5-018](Tests-Playwright#pw-m5-018) the household-types check names each difference by year and type and leads to its finding
- [PW-M5-019](Tests-Playwright#pw-m5-019) the spending check spans years, names each differing item, and its finding opens
- [PW-M5-020](Tests-Playwright#pw-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [PW-NAV-001](Tests-Playwright#pw-nav-001) the Topics quick list opens, ticks the current topic, and closes with Escape
- [PW-NAV-002](Tests-Playwright#pw-nav-002) the Countries quick list ticks the current country and links to the same page there
- [PW-NAV-003](Tests-Playwright#pw-nav-003) opening one quick list closes the other
- [PW-NAV-004](Tests-Playwright#pw-nav-004) on a section's own page, the header marks its link as the current page
- [PW-NAV-005](Tests-Playwright#pw-nav-005) the breadcrumb leads back home
- [PW-NAV-006](Tests-Playwright#pw-nav-006) the language switch links offered languages to the same page and greys the others
- [PW-NAV-007](Tests-Playwright#pw-nav-007) the root address sends each browser to its language
- [PW-NAV-009](Tests-Playwright#pw-nav-009) the menu button opens the navigation, and its links work
- [PW-NAV-010](Tests-Playwright#pw-nav-010) on a page inside a section, the header marks the section as current
- [PW-NAV-011](Tests-Playwright#pw-nav-011) picking a quick-list entry goes to its page
- [PW-NAV-012](Tests-Playwright#pw-nav-012) on a desktop the navigation shows as a row, with no menu button
- [PW-NAV-013](Tests-Playwright#pw-nav-013) the skip link takes the keyboard to the main content
- [PW-NAV-014](Tests-Playwright#pw-nav-014) on a phone, each row of the topic bar opens scrolled to its current item
- [PW-NAV-015](Tests-Playwright#pw-nav-015) on a method option's page, the bar's third row lists every option and marks the one being read
- [PW-NAV-016](Tests-Playwright#pw-nav-016) the Topics quick list names every live topic and leads to its page
- [PW-NAV-017](Tests-Playwright#pw-nav-017) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [PW-PRIV-001](Tests-Playwright#pw-priv-001) the group finder sends nothing it is told, and stores nothing
- [PW-PRIV-002](Tests-Playwright#pw-priv-002) the calculator sends nothing it is told, and stores nothing
- [PW-PRIV-003](Tests-Playwright#pw-priv-003) the theme is the only thing kept, under one key
- [PW-PRIV-004](Tests-Playwright#pw-priv-004) pages ask nothing of other sites
- [PW-PRIV-005](Tests-Playwright#pw-priv-005) the search box sends nothing that is typed, and stores nothing
- [PW-SEARCH-001](Tests-Playwright#pw-search-001) typing names the page that answers, with nothing to press
- [PW-SEARCH-002](Tests-Playwright#pw-search-002) Enter opens the page found, with its settings made
- [PW-SEARCH-003](Tests-Playwright#pw-search-003) a page that only comes near says why, and Enter doesn't rush past it
- [PW-SEARCH-004](Tests-Playwright#pw-search-004) another country gets the list of countries, not a page about Greece
- [PW-SEARCH-005](Tests-Playwright#pw-search-005) a year that changes nothing is given back as not used
- [PW-SEARCH-006](Tests-Playwright#pw-search-006) nothing found: ways on, and an email only the reader can send
- [PW-SEARCH-007](Tests-Playwright#pw-search-007) the word list is fetched when the box is first used, and once
- [PW-SEARCH-008](Tests-Playwright#pw-search-008) a word list that doesn't load is said, and can be tried again
- [PW-SEARCH-009](Tests-Playwright#pw-search-009) by keyboard: Tab reaches the answer, Escape closes it and keeps the text
- [PW-SEARCH-010](Tests-Playwright#pw-search-010) a click elsewhere closes the answer
- [PW-SEARCH-011](Tests-Playwright#pw-search-011) a screen reader is told the answer once, when the typing stops
- [PW-SEARCH-012](Tests-Playwright#pw-search-012) on a phone the box is the menu's first item, and its answer sits in the menu
- [PW-SEARCH-013](Tests-Playwright#pw-search-013) the box and its answer fit at every width, in each language
- [PW-SEARCH-014](Tests-Playwright#pw-search-014) the open answer passes the accessibility check, in light and dark mode
- [PW-SMOKE-001](Tests-Playwright#pw-smoke-001) each main page loads, shows its heading and logs no error
- [PW-SMOKE-002](Tests-Playwright#pw-smoke-002) the root address moves on to a language
- [PW-TERM-001](Tests-Playwright#pw-term-001) pointing at a term opens its explanation; moving away closes it
- [PW-TERM-002](Tests-Playwright#pw-term-002) the explanation stays open while the pointer moves into it
- [PW-TERM-003](Tests-Playwright#pw-term-003) a click on a term goes to its page
- [PW-TERM-004](Tests-Playwright#pw-term-004) from the keyboard, Enter opens the explanation and Escape closes it
- [PW-TERM-005](Tests-Playwright#pw-term-005) a tap opens the explanation, with its link; a tap elsewhere closes it
- [PW-TERM-006](Tests-Playwright#pw-term-006) filters the terms
- [PW-TERM-007](Tests-Playwright#pw-term-007) with no match, hides every term and category
- [PW-TERM-008](Tests-Playwright#pw-term-008) cleared, brings every term back
- [PW-TERM-009](Tests-Playwright#pw-term-009) ignores Greek accents
- [PW-THEME-001](Tests-Playwright#pw-theme-001) choosing a theme applies it and keeps it in this browser
- [PW-THEME-002](Tests-Playwright#pw-theme-002) the menu says the choice stays in this browser
- [PW-THEME-003](Tests-Playwright#pw-theme-003) the choice holds on the next page, ticked in the menu
- [PW-THEME-004](Tests-Playwright#pw-theme-004) device setting forgets the choice
- [PW-THEME-005](Tests-Playwright#pw-theme-005) a stored choice applies before the page's scripts run
- [PW-THEME-006](Tests-Playwright#pw-theme-006) an unknown stored value means the device setting
- [PW-THEME-007](Tests-Playwright#pw-theme-007) with storage blocked, the choice still applies to this page, without errors
- [PW-THEME-008](Tests-Playwright#pw-theme-008) the menu's copy of the setting works and matches the other
- [PW-THEME-009](Tests-Playwright#pw-theme-009) on a first visit the control starts on the device setting, with nothing stored
- [PW-THEME-010](Tests-Playwright#pw-theme-010) the device setting follows the system
- [PW-THEME-011](Tests-Playwright#pw-theme-011) a choice overrides the device setting

Selenium:

- [SEL-A11Y-005](Tests-Selenium#sel-a11y-005) the consistency topic passes the accessibility check with a status filter applied and a source's definition open
- [SEL-A11Y-001](Tests-Selenium#sel-a11y-001) no serious accessibility problem on a desktop
- [SEL-A11Y-003](Tests-Selenium#sel-a11y-003) no serious accessibility problem with a header menu open
- [SEL-A11Y-002](Tests-Selenium#sel-a11y-002) no serious accessibility problem on a phone
- [SEL-A11Y-004](Tests-Selenium#sel-a11y-004) no serious accessibility problem with the phone menu open
- [SEL-CALC-007](Tests-Selenium#sel-calc-007) a new starting group resets the sliders
- [SEL-CALC-010](Tests-Selenium#sel-calc-010) the chart shows the starting group, then yours
- [SEL-CALC-011](Tests-Selenium#sel-calc-011) data that fails to load says so
- [SEL-CALC-001](Tests-Selenium#sel-calc-001) untouched, the result is the published rate
- [SEL-CALC-002](Tests-Selenium#sel-calc-002) every starting group gives its published rate
- [SEL-CALC-003](Tests-Selenium#sel-calc-003) the address picks the starting group
- [SEL-CALC-005](Tests-Selenium#sel-calc-005) a slider changes the result; Reset restores it
- [SEL-CALC-006](Tests-Selenium#sel-calc-006) each slider says whether it moved
- [SEL-CALC-008](Tests-Selenium#sel-calc-008) spending entered in euros
- [SEL-CALC-004](Tests-Selenium#sel-calc-004) an unknown group in the address is ignored
- [SEL-CALC-009](Tests-Selenium#sel-calc-009) a wrong amount is marked and ignored
- [SEL-M5-002](Tests-Selenium#sel-m5-002) a check's page lists each difference with its cause and offers every period as CSV
- [SEL-M5-009](Tests-Selenium#sel-m5-009) a check whose causes aren't all known says what is open, where it is written up, and asks for ideas
- [SEL-M5-015](Tests-Selenium#sel-m5-015) the Checks page gives every check as a card, explained first
- [SEL-M5-005](Tests-Selenium#sel-m5-005) the home page's country card and the data page lead to the topic and its files
- [SEL-M5-020](Tests-Selenium#sel-m5-020) the data page describes the topic's files for search engines, naming every publisher
- [SEL-M5-003](Tests-Selenium#sel-m5-003) a finding's page tells what happened, links back to its check and lists its sources
- [SEL-M5-008](Tests-Selenium#sel-m5-008) the Groups page leads from tenure and household types to their pages in the consistency topic
- [SEL-M5-018](Tests-Selenium#sel-m5-018) the household-types check names each difference by year and type and leads to its finding
- [SEL-M5-017](Tests-Selenium#sel-m5-017) the Method page explains the checks, invites ideas, and lists its sources
- [SEL-M5-001](Tests-Selenium#sel-m5-001) the overview says why, gives three numbers and leads to each part of the topic
- [SEL-M5-006](Tests-Selenium#sel-m5-006) a question across several sources gives each source's value by year, its definition, and AADE's figures as published
- [SEL-M5-007](Tests-Selenium#sel-m5-007) a question's chart draws every source's values, to scale, without joining years apart
- [SEL-M5-004](Tests-Selenium#sel-m5-004) a question across sources lines up each source's value by year, reached from the Groups page
- [SEL-M5-010](Tests-Selenium#sel-m5-010) the questions page gives each question as a card: its title, a short teaser and a chip per source
- [SEL-M5-011](Tests-Selenium#sel-m5-011) inside a section, the bar's third row lists the section's pages by short name and marks the one being read
- [SEL-M5-012](Tests-Selenium#sel-m5-012) on a phone, the bar's third row opens scrolled to the page being read
- [SEL-M5-019](Tests-Selenium#sel-m5-019) the spending check spans years, names each differing item, and its finding opens
- [SEL-M5-014](Tests-Selenium#sel-m5-014) the Checks page's status buttons show one status's checks at a time
- [SEL-M5-013](Tests-Selenium#sel-m5-013) each status's chip has its own colour, and a consistent check's chip carries a tick
- [SEL-M5-016](Tests-Selenium#sel-m5-016) the topic's page across countries gives its question and a card per country
- [SEL-EXPL-023](Tests-Selenium#sel-expl-023) a price source that publishes later says which month it doesn't have yet
- [SEL-EXPL-009](Tests-Selenium#sel-expl-009) at most six groups
- [SEL-EXPL-012](Tests-Selenium#sel-expl-012) the breakdown view
- [SEL-EXPL-021](Tests-Selenium#sel-expl-021) data that fails to load says so, and Retry tries again
- [SEL-EXPL-001](Tests-Selenium#sel-expl-001) the default view shows the published series
- [SEL-EXPL-003](Tests-Selenium#sel-expl-003) each option goes into the address and out again
- [SEL-EXPL-005](Tests-Selenium#sel-expl-005) the files link leads to the setting's files
- [SEL-EXPL-013](Tests-Selenium#sel-expl-013) full screen
- [SEL-EXPL-020](Tests-Selenium#sel-expl-020) the gap note shows when the poorest or richest fifth isn't drawn
- [SEL-EXPL-011](Tests-Selenium#sel-expl-011) the gap is only for the annual rate
- [SEL-EXPL-014](Tests-Selenium#sel-expl-014) household types are offered and drawn from the series
- [SEL-EXPL-015](Tests-Selenium#sel-expl-015) months an option leaves out are noted, with the reason
- [SEL-EXPL-022](Tests-Selenium#sel-expl-022) one group's breakdown title gives its latest rate, the sum of its parts
- [SEL-EXPL-010](Tests-Selenium#sel-expl-010) an option Greece can't have is not offered
- [SEL-EXPL-004](Tests-Selenium#sel-expl-004) an option loads its setting; the files link and citation follow
- [SEL-EXPL-007](Tests-Selenium#sel-expl-007) a reload restores the state
- [SEL-EXPL-002](Tests-Selenium#sel-expl-002) the data table matches the published series
- [SEL-EXPL-016](Tests-Selenium#sel-expl-016) the gap turned off goes into the address
- [SEL-EXPL-006](Tests-Selenium#sel-expl-006) the groups go into the address
- [SEL-EXPL-019](Tests-Selenium#sel-expl-019) the last group can't be removed
- [SEL-EXPL-017](Tests-Selenium#sel-expl-017) the measure goes into the address and the summary
- [SEL-EXPL-018](Tests-Selenium#sel-expl-018) the view goes into the address
- [SEL-EXPL-008](Tests-Selenium#sel-expl-008) unknown values in the address fall back to defaults
- [SEL-GRP-004](Tests-Selenium#sel-grp-004) home and pension join the groups and the links
- [SEL-GRP-006](Tests-Selenium#sel-grp-006) the finder ignores what is not an income
- [SEL-GRP-007](Tests-Selenium#sel-grp-007) the finder keeps a count out of range in bounds
- [SEL-GRP-011](Tests-Selenium#sel-grp-011) the finder names the household type
- [SEL-GRP-002](Tests-Selenium#sel-grp-002) the finder places the income in its fifth
- [SEL-GRP-013](Tests-Selenium#sel-grp-013) the finder shows no household type when nobody counts as an adult
- [SEL-GRP-001](Tests-Selenium#sel-grp-001) the finder shows once scripts run
- [SEL-GRP-005](Tests-Selenium#sel-grp-005) a start link opens the calculator on its group
- [SEL-GRP-003](Tests-Selenium#sel-grp-003) the finder warns near a limit
- [SEL-GRP-014](Tests-Selenium#sel-grp-014) without an income, the finder shows no income group and offers three start links
- [SEL-GRP-012](Tests-Selenium#sel-grp-012) the household section shows each type's share
- [SEL-GRP-008](Tests-Selenium#sel-grp-008) the income panel for each listed household
- [SEL-GRP-009](Tests-Selenium#sel-grp-009) the income panel for another household, in euros and PPS
- [SEL-GRP-010](Tests-Selenium#sel-grp-010) the income panel starts from our limits and says how they are made
- [SEL-LINK-001](Tests-Selenium#sel-link-001) each listed page loads with no console error
- [SEL-NAV-015](Tests-Selenium#sel-nav-015) on a page inside a section, the section is marked current
- [SEL-NAV-011](Tests-Selenium#sel-nav-011) the breadcrumbs show the trail and lead home
- [SEL-NAV-003](Tests-Selenium#sel-nav-003) the country list keeps the page the reader is on
- [SEL-NAV-005](Tests-Selenium#sel-nav-005) a desktop shows the navigation as a row
- [SEL-NAV-009](Tests-Selenium#sel-nav-009) the language switch on a Greek page
- [SEL-NAV-008](Tests-Selenium#sel-nav-008) the language switch on an English page
- [SEL-NAV-017](Tests-Selenium#sel-nav-017) on a method option's page, the bar's third row lists every option and marks the one being read
- [SEL-NAV-013](Tests-Selenium#sel-nav-013) opening one quick list closes the other
- [SEL-NAV-007](Tests-Selenium#sel-nav-007) a link in the phone menu goes to its page
- [SEL-NAV-006](Tests-Selenium#sel-nav-006) the phone menu opens and closes
- [SEL-NAV-002](Tests-Selenium#sel-nav-002) a quick list entry goes to its page
- [SEL-NAV-001](Tests-Selenium#sel-nav-001) a quick list opens, ticks the current entry and closes with Escape
- [SEL-NAV-014](Tests-Selenium#sel-nav-014) the root address sends the visitor to the browser's language if offered, else English
- [SEL-NAV-004](Tests-Selenium#sel-nav-004) on a section's own page, its link alone is marked as the current page
- [SEL-NAV-010](Tests-Selenium#sel-nav-010) the skip link moves to the content
- [SEL-NAV-019](Tests-Selenium#sel-nav-019) on a phone, each row of the topic bar is centred on its current item once the fonts arrive
- [SEL-NAV-016](Tests-Selenium#sel-nav-016) on a phone, each row of the topic bar opens scrolled to its current item
- [SEL-NAV-018](Tests-Selenium#sel-nav-018) the Topics quick list names every live topic and leads to its page
- [SEL-PRIV-002](Tests-Selenium#sel-priv-002) the calculator keeps the euros in the page
- [SEL-PRIV-003](Tests-Selenium#sel-priv-003) the calculator's sliders stay in the page
- [SEL-PRIV-001](Tests-Selenium#sel-priv-001) the finder keeps the income in the page
- [SEL-PRIV-005](Tests-Selenium#sel-priv-005) the topic page, the data page and the glossary ask nothing of other sites
- [SEL-PRIV-004](Tests-Selenium#sel-priv-004) the theme is the only thing stored
- [SEL-SMOKE-001](Tests-Selenium#sel-smoke-001) each main page loads
- [SEL-SMOKE-002](Tests-Selenium#sel-smoke-002) the root goes to English
- [SEL-TERM-009](Tests-Selenium#sel-term-009) clearing the glossary's search brings every term back
- [SEL-TERM-006](Tests-Selenium#sel-term-006) the glossary's search filters the terms
- [SEL-TERM-007](Tests-Selenium#sel-term-007) the glossary's search ignores accents
- [SEL-TERM-008](Tests-Selenium#sel-term-008) a search that matches nothing hides every term and category
- [SEL-TERM-001](Tests-Selenium#sel-term-001) pointing opens a term's explanation; leaving closes it
- [SEL-TERM-004](Tests-Selenium#sel-term-004) the keyboard opens and closes the explanation
- [SEL-TERM-003](Tests-Selenium#sel-term-003) a mouse click goes to the term's page
- [SEL-TERM-002](Tests-Selenium#sel-term-002) the pointer can move into the explanation
- [SEL-TERM-005](Tests-Selenium#sel-term-005) a tap opens the explanation; a tap elsewhere closes it
- [SEL-THEME-009](Tests-Selenium#sel-theme-009) a choice overrides the device setting
- [SEL-THEME-002](Tests-Selenium#sel-theme-002) a theme choice applies and is stored
- [SEL-THEME-003](Tests-Selenium#sel-theme-003) the choice holds from page to page
- [SEL-THEME-001](Tests-Selenium#sel-theme-001) the control starts on the device setting
- [SEL-THEME-004](Tests-Selenium#sel-theme-004) "device setting" clears the stored choice
- [SEL-THEME-006](Tests-Selenium#sel-theme-006) the device setting follows the system
- [SEL-THEME-008](Tests-Selenium#sel-theme-008) the phone menu's copy stays in step
- [SEL-THEME-005](Tests-Selenium#sel-theme-005) a stored choice applies before the page is drawn
- [SEL-THEME-010](Tests-Selenium#sel-theme-010) the settings menu says the choice is kept in this browser
- [SEL-THEME-007](Tests-Selenium#sel-theme-007) an unknown stored value means the device setting
- [SEL-THEME-011](Tests-Selenium#sel-theme-011) with storage blocked, a choice still applies to the page, without errors

</details>

## Playwright and Selenium compared

Lines one browser suite runs and the other doesn't. Files where both run the same lines are left out.

| File | Playwright runs, Selenium doesn't | Selenium runs, Playwright doesn't |
|---|---|---|
| `src/lib/pagefinder/rules.ts` | 196: [164–171](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L164-L171), [174–185](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L174-L185), [188–189](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L188-L189), [193–200](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L193-L200), [206–209](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L206-L209), [212](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L212), [220–230](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L220-L230), [234–235](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L234-L235), [273–275](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L273-L275), [282–285](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L282-L285), [291–300](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L291-L300), [304](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L304), [306](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L306), [309](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L309), [311](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L311), [320–325](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L320-L325), [327](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L327), [331–335](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L331-L335), [338–344](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L338-L344), [347–348](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L347-L348), [352–354](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L352-L354), [356](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L356), [361–362](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L361-L362), [366–367](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L366-L367), [371–372](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L371-L372), [383–384](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L383-L384), [411–413](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L411-L413), [417](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L417), [421](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L421), [429–430](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L429-L430), [433](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L433), [437–438](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L437-L438), [440–442](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L440-L442), [451](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L451), [455–457](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L455-L457), [461](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L461), [466–469](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L466-L469), [471–473](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L471-L473), [475](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L475), [478–479](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L478-L479), [484–488](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L484-L488), [491](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L491), [501](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L501), [506](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L506), [511–515](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L511-L515), [517](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L517), [519–526](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L519-L526), [528](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L528), [530](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L530), [544–547](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L544-L547), [549–550](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L549-L550), [554–555](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L554-L555), [568](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L568), [571–573](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L571-L573), [575](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L575), [578–579](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L578-L579), [582–583](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L582-L583), [587](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L587), [589–591](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L589-L591), [601–606](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L601-L606), [613–614](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L613-L614), [631–635](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L631-L635), [638–639](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L638-L639), [642–643](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L642-L643), [662–665](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/rules.ts#L662-L665) |  |
| `src/lib/pagefinder/search.ts` | 62: [26–27](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L26-L27), [35–36](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L35-L36), [47–51](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L47-L51), [56–61](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L56-L61), [63–64](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L63-L64), [67–72](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L67-L72), [78–84](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L78-L84), [90–92](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L90-L92), [94–98](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L94-L98), [103](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L103), [105](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L105), [109–110](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L109-L110), [115](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L115), [117](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L117), [119](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L119), [124–128](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L124-L128), [133–137](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L133-L137), [142–146](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L142-L146), [150](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L150), [153](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/lib/pagefinder/search.ts#L153) |  |
| `src/scripts/explore.ts` | 2: [232–233](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/explore.ts#L232-L233) |  |
| `src/scripts/page-search.ts` | 27: [43–44](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L43-L44), [48–51](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L48-L51), [55](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L55), [60](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L60), [78–79](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L78-L79), [87–88](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L87-L88), [91](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L91), [94](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L94), [108–111](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L108-L111), [113–115](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L113-L115), [122](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L122), [133–136](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L133-L136), [143](https://github.com/agardelakos/traceconomics/blob/3491c81bd519573a7e5a3ca372bec1f7ab863d81/site/src/scripts/page-search.ts#L143) |  |
