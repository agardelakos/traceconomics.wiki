# Selenium cases

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

Selenium is part of the maintainer's [testing showcase](Testing-showcase): contributors never have to keep it in step, and the maintainer follows up. Selenium ran on the newest recorded run on `main` (2026-12-12, commit [`f2e02c9`](https://github.com/agardelakos/traceconomics/commit/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c)): all passed. Every Playwright case is mapped to its Selenium case, or says why it has none.

| ID | Title | Last runs on main | Flakiness | Defects |
|---|---|---|---|---|
| [SEL-A11Y-001](#sel-a11y-001) | no serious accessibility problem on a desktop | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-A11Y-002](#sel-a11y-002) | no serious accessibility problem on a phone | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-A11Y-003](#sel-a11y-003) | no serious accessibility problem with a header menu open | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-A11Y-004](#sel-a11y-004) | no serious accessibility problem with the phone menu open | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-A11Y-005](#sel-a11y-005) | the consistency topic passes the accessibility check with a status filter applied and a source's definition open | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-001](#sel-calc-001) | untouched, the result is the published rate | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-002](#sel-calc-002) | every starting group gives its published rate | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-003](#sel-calc-003) | the address picks the starting group | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-004](#sel-calc-004) | an unknown group in the address is ignored | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-005](#sel-calc-005) | a slider changes the result; Reset restores it | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-006](#sel-calc-006) | each slider says whether it moved | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-007](#sel-calc-007) | a new starting group resets the sliders | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-008](#sel-calc-008) | spending entered in euros | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-009](#sel-calc-009) | a wrong amount is marked and ignored | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-010](#sel-calc-010) | the chart shows the starting group, then yours | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-CALC-011](#sel-calc-011) | data that fails to load says so | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-001](#sel-expl-001) | the default view shows the published series | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-002](#sel-expl-002) | the data table matches the published series | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-003](#sel-expl-003) | each option goes into the address and out again | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-004](#sel-expl-004) | an option loads its setting; the files link and citation follow | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-005](#sel-expl-005) | the files link leads to the setting's files | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-006](#sel-expl-006) | the groups go into the address | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-007](#sel-expl-007) | a reload restores the state | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-008](#sel-expl-008) | unknown values in the address fall back to defaults | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-009](#sel-expl-009) | at most six groups | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-010](#sel-expl-010) | an option Greece can't have is not offered | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-011](#sel-expl-011) | the gap is only for the annual rate | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-012](#sel-expl-012) | the breakdown view | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-013](#sel-expl-013) | full screen | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-014](#sel-expl-014) | household types are offered and drawn from the series | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-015](#sel-expl-015) | months an option leaves out are noted, with the reason | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-016](#sel-expl-016) | the gap turned off goes into the address | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-017](#sel-expl-017) | the measure goes into the address and the summary | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-018](#sel-expl-018) | the view goes into the address | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-019](#sel-expl-019) | the last group can't be removed | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-020](#sel-expl-020) | the gap note shows when the poorest or richest fifth isn't drawn | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-021](#sel-expl-021) | data that fails to load says so, and Retry tries again | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-022](#sel-expl-022) | one group's breakdown title gives its latest rate, the sum of its parts | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-EXPL-023](#sel-expl-023) | a price source that publishes later says which month it doesn't have yet | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-001](#sel-grp-001) | the finder shows once scripts run | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-002](#sel-grp-002) | the finder places the income in its fifth | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-003](#sel-grp-003) | the finder warns near a limit | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-004](#sel-grp-004) | home and pension join the groups and the links | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-005](#sel-grp-005) | a start link opens the calculator on its group | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-006](#sel-grp-006) | the finder ignores what is not an income | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-007](#sel-grp-007) | the finder keeps a count out of range in bounds | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-008](#sel-grp-008) | the income panel for each listed household | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-009](#sel-grp-009) | the income panel for another household, in euros and PPS | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-010](#sel-grp-010) | the income panel starts from our limits and says how they are made | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-011](#sel-grp-011) | the finder names the household type | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-012](#sel-grp-012) | the household section shows each type's share | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-013](#sel-grp-013) | the finder shows no household type when nobody counts as an adult | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-GRP-014](#sel-grp-014) | without an income, the finder shows no income group and offers three start links | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-HOST-001](#sel-host-001) | pages carry the security headers | –––––––––– | too few runs |  |
| [SEL-HOST-002](#sel-host-002) | data files are open to other sites | –––––––––– | too few runs |  |
| [SEL-HOST-003](#sel-host-003) | no page breaks the Content Security Policy | –––––––––– | too few runs |  |
| [SEL-HOST-004](#sel-host-004) | Explore breaks no policy after changes | –––––––––– | too few runs |  |
| [SEL-HOST-005](#sel-host-005) | security.txt is served as plain text | –––––––––– | too few runs |  |
| [SEL-HOST-006](#sel-host-006) | every kind of data file is served with its content type | ··–––––––– | too few runs |  |
| [SEL-LINK-001](#sel-link-001) | each listed page loads with no console error | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-LINK-002](#sel-link-002) | the sitemap lists only offered languages | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-LINK-003](#sel-link-003) | every internal link answers | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-LINK-004](#sel-link-004) | canonical and alternate links point to built pages | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-LINK-005](#sel-link-005) | the sitemap lists more than 20 pages | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-001](#sel-m5-001) | the overview says why, gives three numbers and leads to each part of the topic | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-002](#sel-m5-002) | a check's page lists each difference with its cause and offers every period as CSV | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-003](#sel-m5-003) | a finding's page tells what happened, links back to its check and lists its sources | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-004](#sel-m5-004) | a question across sources lines up each source's value by year, reached from the Groups page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-005](#sel-m5-005) | the home page's country card and the data page lead to the topic and its files | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-006](#sel-m5-006) | a question across several sources gives each source's value by year, its definition, and AADE's figures as published | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-007](#sel-m5-007) | a question's chart draws every source's values, to scale, without joining years apart | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-008](#sel-m5-008) | the Groups page leads from tenure and household types to their pages in the consistency topic | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-009](#sel-m5-009) | a check whose causes aren't all known says what is open, where it is written up, and asks for ideas | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-010](#sel-m5-010) | the questions page gives each question as a card: its title, a short teaser and a chip per source | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-011](#sel-m5-011) | inside a section, the bar's third row lists the section's pages by short name and marks the one being read | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-012](#sel-m5-012) | on a phone, the bar's third row opens scrolled to the page being read | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-013](#sel-m5-013) | each status's chip has its own colour, and a consistent check's chip carries a tick | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-014](#sel-m5-014) | the Checks page's status buttons show one status's checks at a time | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-015](#sel-m5-015) | the Checks page gives every check as a card, explained first | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-016](#sel-m5-016) | the topic's page across countries gives its question and a card per country | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-017](#sel-m5-017) | the Method page explains the checks, invites ideas, and lists its sources | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-018](#sel-m5-018) | the household-types check names each difference by year and type and leads to its finding | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-019](#sel-m5-019) | the spending check spans years, names each differing item, and its finding opens | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-M5-020](#sel-m5-020) | the data page describes the topic's files for search engines, naming every publisher | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-001](#sel-nav-001) | a quick list opens, ticks the current entry and closes with Escape | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-002](#sel-nav-002) | a quick list entry goes to its page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-003](#sel-nav-003) | the country list keeps the page the reader is on | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-004](#sel-nav-004) | on a section's own page, its link alone is marked as the current page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-005](#sel-nav-005) | a desktop shows the navigation as a row | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-006](#sel-nav-006) | the phone menu opens and closes | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-007](#sel-nav-007) | a link in the phone menu goes to its page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-008](#sel-nav-008) | the language switch on an English page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-009](#sel-nav-009) | the language switch on a Greek page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-010](#sel-nav-010) | the skip link moves to the content | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-011](#sel-nav-011) | the breadcrumbs show the trail and lead home | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-012](#sel-nav-012) | a missing page answers 404 | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-013](#sel-nav-013) | opening one quick list closes the other | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-014](#sel-nav-014) | the root address sends the visitor to the browser's language if offered, else English | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-015](#sel-nav-015) | on a page inside a section, the section is marked current | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-016](#sel-nav-016) | on a phone, each row of the topic bar opens scrolled to its current item | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-017](#sel-nav-017) | on a method option's page, the bar's third row lists every option and marks the one being read | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-018](#sel-nav-018) | the Topics quick list names every live topic and leads to its page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NAV-019](#sel-nav-019) | on a phone, each row of the topic bar is centred on its current item once the fonts arrive | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-001](#sel-nojs-001) | scripts are really off | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-002](#sel-nojs-002) | Explore says it needs scripts | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-003](#sel-nojs-003) | the calculator says it needs scripts | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-004](#sel-nojs-004) | the finder stays hidden; the income table is written | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-005](#sel-nojs-005) | the topic page shows its figures | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-006](#sel-nojs-006) | menus work without scripts | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-007](#sel-nojs-007) | the root offers the languages | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-NOJS-008](#sel-nojs-008) | without scripts, a term's explanation still opens, with its link | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-PRIV-001](#sel-priv-001) | the finder keeps the income in the page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-PRIV-002](#sel-priv-002) | the calculator keeps the euros in the page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-PRIV-003](#sel-priv-003) | the calculator's sliders stay in the page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-PRIV-004](#sel-priv-004) | the theme is the only thing stored | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-PRIV-005](#sel-priv-005) | the topic page, the data page and the glossary ask nothing of other sites | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-SMOKE-001](#sel-smoke-001) | each main page loads | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-SMOKE-002](#sel-smoke-002) | the root goes to English | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-001](#sel-term-001) | pointing opens a term's explanation; leaving closes it | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-002](#sel-term-002) | the pointer can move into the explanation | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-003](#sel-term-003) | a mouse click goes to the term's page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-004](#sel-term-004) | the keyboard opens and closes the explanation | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-005](#sel-term-005) | a tap opens the explanation; a tap elsewhere closes it | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-006](#sel-term-006) | the glossary's search filters the terms | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-007](#sel-term-007) | the glossary's search ignores accents | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-008](#sel-term-008) | a search that matches nothing hides every term and category | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-TERM-009](#sel-term-009) | clearing the glossary's search brings every term back | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-001](#sel-theme-001) | the control starts on the device setting | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-002](#sel-theme-002) | a theme choice applies and is stored | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-003](#sel-theme-003) | the choice holds from page to page | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-004](#sel-theme-004) | "device setting" clears the stored choice | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-005](#sel-theme-005) | a stored choice applies before the page is drawn | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-006](#sel-theme-006) | the device setting follows the system | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-007](#sel-theme-007) | an unknown stored value means the device setting | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-008](#sel-theme-008) | the phone menu's copy stays in step | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-009](#sel-theme-009) | a choice overrides the device setting | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-010](#sel-theme-010) | the settings menu says the choice is kept in this browser | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |
| [SEL-THEME-011](#sel-theme-011) | with storage blocked, a choice still applies to the page, without errors | ✓✓✓✓✓✓✓✓✓✓ | 0% |  |

## A11Y

### SEL-A11Y-001

**no serious accessibility problem on a desktop** · [`tests/selenium/test_a11y.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_a11y.py#L56)

- **Given** one of the main pages, in English or Greek, with the light or dark theme chosen, on a desktop
- **And** a page that draws a chart has drawn it
- **When** axe checks it against WCAG 2.0 to 2.2, A and AA
- **Then** it finds no serious or critical problem

Examples: `-en-light`, `-en-dark`, `-el-light`, `-el-dark`, `about/-en-light`, `about/-en-dark`, `about/-el-light`, `about/-el-dark`, `countries/-en-light`, `countries/-en-dark`, `countries/-el-light`, `countries/-el-dark`, `topics/-en-light`, `topics/-en-dark`, `topics/-el-light`, `topics/-el-dark`, `glossary/-en-light`, `glossary/-en-dark`, `glossary/-el-light`, `glossary/-el-dark`, `glossary/quintile/-en-light`, `glossary/quintile/-en-dark`, `glossary/quintile/-el-light`, `glossary/quintile/-el-dark`, `data/-en-light`, `data/-en-dark`, `data/-el-light`, `data/-el-dark`, `data/gr/-en-light`, `data/gr/-en-dark`, `data/gr/-el-light`, `data/gr/-el-dark`, `inflation-by-group/-en-light`, `inflation-by-group/-en-dark`, `inflation-by-group/-el-light`, `inflation-by-group/-el-dark`, `gr/-en-light`, `gr/-en-dark`, `gr/-el-light`, `gr/-el-dark`, `gr/inflation-by-group/-en-light`, `gr/inflation-by-group/-en-dark`, `gr/inflation-by-group/-el-light`, `gr/inflation-by-group/-el-dark`, `gr/inflation-by-group/method/-en-light`, `gr/inflation-by-group/method/-en-dark`, `gr/inflation-by-group/method/-el-light`, `gr/inflation-by-group/method/-el-dark`, `gr/inflation-by-group/method/weights-timing/-en-light`, `gr/inflation-by-group/method/weights-timing/-en-dark`, `gr/inflation-by-group/method/weights-timing/-el-light`, `gr/inflation-by-group/method/weights-timing/-el-dark`, `gr/inflation-by-group/groups/-en-light`, `gr/inflation-by-group/groups/-en-dark`, `gr/inflation-by-group/groups/-el-light`, `gr/inflation-by-group/groups/-el-dark`, `gr/inflation-by-group/explore/-en-light`, `gr/inflation-by-group/explore/-en-dark`, `gr/inflation-by-group/explore/-el-light`, `gr/inflation-by-group/explore/-el-dark`, `gr/inflation-by-group/calculator/-en-light`, `gr/inflation-by-group/calculator/-en-dark`, `gr/inflation-by-group/calculator/-el-light`, `gr/inflation-by-group/calculator/-el-dark`, `official-figures-consistency/-en-light`, `official-figures-consistency/-en-dark`, `official-figures-consistency/-el-light`, `official-figures-consistency/-el-dark`, `gr/official-figures-consistency/-en-light`, `gr/official-figures-consistency/-en-dark`, `gr/official-figures-consistency/-el-light`, `gr/official-figures-consistency/-el-dark`, `gr/official-figures-consistency/method/-en-light`, `gr/official-figures-consistency/method/-en-dark`, `gr/official-figures-consistency/method/-el-light`, `gr/official-figures-consistency/method/-el-dark`, `gr/official-figures-consistency/checks/-en-light`, `gr/official-figures-consistency/checks/-en-dark`, `gr/official-figures-consistency/checks/-el-light`, `gr/official-figures-consistency/checks/-el-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-en-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-en-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-el-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-el-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-en-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-en-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-el-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-el-dark`, `gr/official-figures-consistency/same-question/-en-light`, `gr/official-figures-consistency/same-question/-en-dark`, `gr/official-figures-consistency/same-question/-el-light`, `gr/official-figures-consistency/same-question/-el-dark`, `gr/official-figures-consistency/same-question/renters/-en-light`, `gr/official-figures-consistency/same-question/renters/-en-dark`, `gr/official-figures-consistency/same-question/renters/-el-light`, `gr/official-figures-consistency/same-question/renters/-el-dark`, `gr/official-figures-consistency/same-question/rent-paid/-en-light`, `gr/official-figures-consistency/same-question/rent-paid/-en-dark`, `gr/official-figures-consistency/same-question/rent-paid/-el-light`, `gr/official-figures-consistency/same-question/rent-paid/-el-dark`

### SEL-A11Y-002

**no serious accessibility problem on a phone** · [`tests/selenium/test_a11y.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_a11y.py#L72) · tags: phone

- **Given** one of the main pages, in English or Greek, with the light or dark theme chosen, on a phone
- **And** a page that draws a chart has drawn it
- **When** axe checks it against WCAG 2.0 to 2.2, A and AA
- **Then** it finds no serious or critical problem

Examples: `-en-light`, `-en-dark`, `-el-light`, `-el-dark`, `about/-en-light`, `about/-en-dark`, `about/-el-light`, `about/-el-dark`, `countries/-en-light`, `countries/-en-dark`, `countries/-el-light`, `countries/-el-dark`, `topics/-en-light`, `topics/-en-dark`, `topics/-el-light`, `topics/-el-dark`, `glossary/-en-light`, `glossary/-en-dark`, `glossary/-el-light`, `glossary/-el-dark`, `glossary/quintile/-en-light`, `glossary/quintile/-en-dark`, `glossary/quintile/-el-light`, `glossary/quintile/-el-dark`, `data/-en-light`, `data/-en-dark`, `data/-el-light`, `data/-el-dark`, `data/gr/-en-light`, `data/gr/-en-dark`, `data/gr/-el-light`, `data/gr/-el-dark`, `inflation-by-group/-en-light`, `inflation-by-group/-en-dark`, `inflation-by-group/-el-light`, `inflation-by-group/-el-dark`, `gr/-en-light`, `gr/-en-dark`, `gr/-el-light`, `gr/-el-dark`, `gr/inflation-by-group/-en-light`, `gr/inflation-by-group/-en-dark`, `gr/inflation-by-group/-el-light`, `gr/inflation-by-group/-el-dark`, `gr/inflation-by-group/method/-en-light`, `gr/inflation-by-group/method/-en-dark`, `gr/inflation-by-group/method/-el-light`, `gr/inflation-by-group/method/-el-dark`, `gr/inflation-by-group/method/weights-timing/-en-light`, `gr/inflation-by-group/method/weights-timing/-en-dark`, `gr/inflation-by-group/method/weights-timing/-el-light`, `gr/inflation-by-group/method/weights-timing/-el-dark`, `gr/inflation-by-group/groups/-en-light`, `gr/inflation-by-group/groups/-en-dark`, `gr/inflation-by-group/groups/-el-light`, `gr/inflation-by-group/groups/-el-dark`, `gr/inflation-by-group/explore/-en-light`, `gr/inflation-by-group/explore/-en-dark`, `gr/inflation-by-group/explore/-el-light`, `gr/inflation-by-group/explore/-el-dark`, `gr/inflation-by-group/calculator/-en-light`, `gr/inflation-by-group/calculator/-en-dark`, `gr/inflation-by-group/calculator/-el-light`, `gr/inflation-by-group/calculator/-el-dark`, `official-figures-consistency/-en-light`, `official-figures-consistency/-en-dark`, `official-figures-consistency/-el-light`, `official-figures-consistency/-el-dark`, `gr/official-figures-consistency/-en-light`, `gr/official-figures-consistency/-en-dark`, `gr/official-figures-consistency/-el-light`, `gr/official-figures-consistency/-el-dark`, `gr/official-figures-consistency/method/-en-light`, `gr/official-figures-consistency/method/-en-dark`, `gr/official-figures-consistency/method/-el-light`, `gr/official-figures-consistency/method/-el-dark`, `gr/official-figures-consistency/checks/-en-light`, `gr/official-figures-consistency/checks/-en-dark`, `gr/official-figures-consistency/checks/-el-light`, `gr/official-figures-consistency/checks/-el-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-en-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-en-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-el-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-el-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-en-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-en-dark`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-el-light`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-el-dark`, `gr/official-figures-consistency/same-question/-en-light`, `gr/official-figures-consistency/same-question/-en-dark`, `gr/official-figures-consistency/same-question/-el-light`, `gr/official-figures-consistency/same-question/-el-dark`, `gr/official-figures-consistency/same-question/renters/-en-light`, `gr/official-figures-consistency/same-question/renters/-en-dark`, `gr/official-figures-consistency/same-question/renters/-el-light`, `gr/official-figures-consistency/same-question/renters/-el-dark`, `gr/official-figures-consistency/same-question/rent-paid/-en-light`, `gr/official-figures-consistency/same-question/rent-paid/-en-dark`, `gr/official-figures-consistency/same-question/rent-paid/-el-light`, `gr/official-figures-consistency/same-question/rent-paid/-el-dark`

### SEL-A11Y-003

**no serious accessibility problem with a header menu open** · [`tests/selenium/test_a11y.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_a11y.py#L89)

- **Given** the topic page in English, with the light or dark theme chosen, on a desktop
- **When** one of the header's menus (settings, topics or countries) is opened
- **And** axe checks the page against WCAG 2.0 to 2.2, A and AA
- **Then** it finds no serious or critical problem

Examples: `#settings-menu-light`, `#settings-menu-dark`, `#topic-menu-light`, `#topic-menu-dark`, `#country-menu-light`, `#country-menu-dark`

### SEL-A11Y-004

**no serious accessibility problem with the phone menu open** · [`tests/selenium/test_a11y.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_a11y.py#L106) · tags: phone

- **Given** the topic page in English, with the light or dark theme chosen, on a phone
- **When** the menu is opened
- **And** axe checks the page against WCAG 2.0 to 2.2, A and AA
- **Then** it finds no serious or critical problem

Examples: `light`, `dark`

### SEL-A11Y-005

**the consistency topic passes the accessibility check with a status filter applied and a source's definition open** · [`tests/selenium/test_a11y.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_a11y.py#L123)

- **Given** the consistency topic's Checks page and a question's page, in English or Greek, with the light or dark theme chosen, on a desktop
- **When** each status button on the Checks page is pressed in turn
- **And** on the rent-paid question, a source's definition is opened
- **Then** axe finds no serious or critical problem in each state

Examples: `en-light`, `en-dark`, `el-light`, `el-dark`


## CALC

### SEL-CALC-001

**untouched, the result is the published rate** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L49)

- **Given** the calculator, opened with nothing changed
- **When** the result is drawn
- **Then** your rate and the poorest fifth's rate are its published latest annual rate, for its month
- **And** the all-households rate is shown
- **And** it says your basket is the group's, with no Reset

Examples: `en`, `el`

### SEL-CALC-002

**every starting group gives its published rate** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L72)

- **Given** the calculator in English
- **When** a starting group is picked
- **Then** the result is that group's published latest rate, under its name
- **And** the address carries the group

Examples: `all/all`, `B/Q1`, `B/Q2`, `B/Q3`, `B/Q4`, `B/Q5`, `tenure/renter`, `tenure/owner`, `tenure/rent_free`, `pensioners/pensioners`, `pensioners/other`, `hhtype/A1`, `hhtype/A1_DCH`, `hhtype/A2`, `hhtype/A2_DCH`, `hhtype/A_GE3`, `hhtype/A_GE3_DCH`

### SEL-CALC-003

**the address picks the starting group** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L90)

- **Given** an address with `?from=pensioners/pensioners`
- **When** the calculator opens
- **Then** pensioner households are the starting group, with their published rate

### SEL-CALC-004

**an unknown group in the address is ignored** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L103)

- **Given** an address with `?from=nobody`
- **When** the calculator opens
- **Then** the starting group is the default, the poorest fifth

### SEL-CALC-005

**a slider changes the result; Reset restores it** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L115)

- **Given** the calculator at the poorest fifth's basket
- **When** the first category goes up 5 points
- **And** Reset is pressed
- **Then** the other categories are rescaled so the shares still add up to 100%, and a notice says so
- **And** the difference from the group is stated
- **And** Reset brings back the group's rate and every slider

### SEL-CALC-006

**each slider says whether it moved** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L158)

- **Given** the calculator at a starting group's basket, every slider saying it is the group's
- **When** one slider moves
- **Then** that slider says you changed it
- **And** at least one other says it was adjusted to keep 100%

### SEL-CALC-007

**a new starting group resets the sliders** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L175)

- **Given** a slider moved away from the group's basket
- **When** renters are picked as the starting group
- **Then** the result is the renters' published rate
- **And** Reset is gone: nothing is changed any more

### SEL-CALC-008

**spending entered in euros** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L193)

- **Given** the calculator switched to euros a month
- **When** three categories get 100, 200 and 100 euros
- **And** it switches back to shares
- **Then** the total and each category's share follow from the amounts
- **And** the result is marked as changed
- **And** the sliders start from the euros' shares

### SEL-CALC-009

**a wrong amount is marked and ignored** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L227)

- **Given** the calculator in euros
- **When** an amount that isn't a number is typed, then a valid one
- **And** the amounts are cleared
- **Then** the wrong amount is marked invalid and counts as nothing
- **And** the valid one is accepted and totalled
- **And** clearing empties the amounts

### SEL-CALC-010

**the chart shows the starting group, then yours** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L256)

- **Given** the calculator drawn
- **When** a slider moves
- **Then** the chart's label names the starting group alone at first
- **And** then the group and your basket

### SEL-CALC-011

**data that fails to load says so** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_calculator.py#L276) · tags: console_errors

- **Given** the calculator's data file blocked
- **When** the calculator opens
- **Then** it says the data couldn't be loaded, and shows no result


## EXPL

### SEL-EXPL-001

**the default view shows the published series** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L95)

- **Given** Explore, opened with nothing changed
- **When** it has loaded
- **Then** the summary gives the latest annual rates of the poorest fifth, the richest fifth and all households, for their month, from the default setting's published series
- **And** the chart is drawn, its label the same sentence
- **And** those three groups are picked, and the count says 3 of at most 6
- **And** it says every option is at its default
- **And** the address carries only the groups

Examples: `en`, `el`

### SEL-EXPL-002

**the data table matches the published series** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L121)

- **Given** Explore with nothing changed
- **When** the data table is unfolded
- **Then** its columns are the month, each of the three groups and the gap
- **And** it has one row per month from the first month with a value
- **And** its first row (the latest month) and last row (the earliest) hold the published rates and gap, a dash where there is none

### SEL-EXPL-003

**each option goes into the address and out again** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L154)

- **Given** Explore with nothing changed
- **When** an option is set to a value other than its default
- **And** then back to its default
- **Then** the address carries the option's value, and it says one option is changed
- **And** at its default the option leaves the address, and it says every option is at its default

Examples: `spending`, `imputed_rent`, `price_source`, `weights_timing`, `tutoring`, `grouping`

### SEL-EXPL-004

**an option loads its setting; the files link and citation follow** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L177)

- **Given** Explore with nothing changed
- **When** the spending option is set to all spending
- **Then** the summary comes from that setting's published series
- **And** the files link points to that setting's files on the data page
- **And** the citation names the option and carries the page's address

### SEL-EXPL-005

**the files link leads to the setting's files** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L202)

- **Given** Explore with nothing changed
- **When** the link to this setting's files is unfolded and followed
- **Then** the browser goes to the data page for Greece
- **And** the default setting's box is open, with files to download

### SEL-EXPL-006

**the groups go into the address** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L219)

- **Given** Explore with nothing changed
- **When** the richest fifth is removed and renters are added
- **Then** after the removal the address carries the two groups left
- **And** after the addition it carries renters last

### SEL-EXPL-007

**a reload restores the state** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L279)

- **Given** an address asking for all spending, tutoring excluded, three groups, the index as measure and no gap
- **When** Explore opens
- **And** the page is reloaded
- **Then** those groups, the measure, the gap off and both options are picked
- **And** the summary gives the three groups' index values from that setting's published series
- **And** after the reload the summary is the same and the address still carries the state

### SEL-EXPL-008

**unknown values in the address fall back to defaults** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L305)

- **Given** an address with an unknown spending option, an unknown group beside all households, and an unknown measure and view
- **When** Explore opens
- **Then** all households is the only group picked
- **And** the default spending option is picked
- **And** the measure is the annual rate, and the chart over time shows, not the breakdown
- **And** the summary gives all households' latest annual rate from the default setting's series
- **And** the address keeps only the known group, and drops the spending, measure and view

### SEL-EXPL-009

**at most six groups** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L330)

- **Given** Explore with its three default groups
- **When** three more fifths are added
- **Then** the count says 6 of at most 6
- **And** no other group can be picked

### SEL-EXPL-010

**an option Greece can't have is not offered** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L361)

- **Given** Explore with its options unfolded
- **When** an old link asking for imputed rent by user cost is opened
- **Then** imputed rent by user cost was not among the choices
- **And** the address drops it

### SEL-EXPL-011

**the gap is only for the annual rate** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L380)

- **Given** Explore with nothing changed
- **When** the index is picked as the measure
- **Then** the gap's title showed at first
- **And** the gap can no longer be turned on, with the reason that it is for the annual rate only
- **And** the gap's title is hidden

### SEL-EXPL-012

**the breakdown view** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L422)

- **Given** Explore with the poorest and richest fifths
- **When** the breakdown view is picked
- **Then** it shows instead of the chart over time
- **And** the measure can't be changed, with its reason
- **And** the title is the one for several groups
- **And** with more than five categories, five show and a button shows the rest
- **And** the bars explain the difference

### SEL-EXPL-013

**full screen** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L452)

- **Given** Explore with nothing changed
- **When** the full screen button is pressed
- **And** pressed again
- **Then** the chart's figure fills the screen, and the button offers to leave full screen
- **And** full screen ends, and the button offers full screen again

### SEL-EXPL-014

**household types are offered and drawn from the series** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L475)

- **Given** an address asking for single adults and two adults with dependent children
- **When** Explore opens
- **Then** all six household types are offered as groups
- **And** the summary gives the two groups' latest annual rates from the published series

### SEL-EXPL-015

**months an option leaves out are noted, with the reason** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L398)

- **Given** Explore with nothing changed, and weights timing rule F, which leaves out months before its first survey
- **When** rule F is picked
- **Then** a notice above the chart gives the reason, as the availability file names it
- **And** the option's own note gives the same reason

### SEL-EXPL-016

**the gap turned off goes into the address** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L235)

- **Given** Explore with nothing changed
- **When** the gap is turned off
- **Then** the address carries gap=0

### SEL-EXPL-017

**the measure goes into the address and the summary** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L248)

- **Given** Explore with nothing changed
- **When** the monthly rate is picked as the measure
- **Then** the address carries m=rch_m
- **And** the summary gives the three default groups' monthly rates from the published series

### SEL-EXPL-018

**the view goes into the address** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L266)

- **Given** Explore with nothing changed
- **When** the breakdown view is picked
- **Then** the address carries view=parts

### SEL-EXPL-019

**the last group can't be removed** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L347)

- **Given** Explore opened with the poorest fifth as its only group
- **When** the poorest fifth is pressed
- **Then** it stays picked

### SEL-EXPL-020

**the gap note shows when the poorest or richest fifth isn't drawn** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L492)

- **Given** an address picking the poorest fifth and all households, but not the richest fifth
- **When** Explore opens from it
- **Then** the note about the gap is shown

### SEL-EXPL-021

**data that fails to load says so, and Retry tries again** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L521) · tags: console_errors

- **Given** the chart's series files blocked
- **When** Explore opens
- **And** the files are unblocked and Retry is pressed
- **Then** the chart shows an alert saying the data couldn't be loaded, with a Retry button
- **And** after Retry, the alert goes and the summary is drawn

### SEL-EXPL-022

**one group's breakdown title gives its latest rate, the sum of its parts** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L504)

- **Given** an address opening the breakdown view for the poorest fifth alone
- **When** Explore opens from it
- **Then** the title gives the poorest fifth's latest annual rate: the sum of its categories' parts in the published contributions file

### SEL-EXPL-023

**a price source that publishes later says which month it doesn't have yet** · [`tests/selenium/test_explore.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_explore.py#L546)

- **Given** Explore in each language, and data whose HICP ends either a month before the CPI (for about a week every month) or with it
- **When** the HICP is chosen as the price source
- **Then** if the HICP ends earlier, the option's note says it isn't published yet for the CPI's last month, named in that language
- **And** if it ends with the CPI, the note says no month isn't published yet
- **And** the chart's summary is written, for the HICP's own last month
- **And** the page logs no error


## GRP

### SEL-GRP-001

**the finder shows once scripts run** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L31)

- **Given** the Groups page in English
- **When** it has loaded
- **Then** the finder's form shows and its no-script line is hidden
- **And** it asks for the income
- **And** the only group found is the household type of the form as it starts, a single adult, with one calculator link for it

### SEL-GRP-002

**the finder places the income in its fifth** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L49)

- **Given** the group finder
- **When** a household is entered (people aged 14 or over, children)
- **And** an income is typed, for a year or a month
- **Then** the household's size on the equivalence scale is shown
- **And** the income's fifth, from the published limits, is named
- **And** a warning about a nearby limit shows exactly when the income is within 5% of one
- **And** the calculator links start from that fifth and from the household's type

Examples: `1-0-9000-9000-year-en`, `1-0-9000-9000-year-el`, `2-1-1500-1500-month-en`, `2-1-1500-1500-month-el`, `2-2-45000-45000-year-en`, `2-2-45000-45000-year-el`, `3-0-2.000-2000-month-en`, `3-0-2.000-2000-month-el`

### SEL-GRP-003

**the finder warns near a limit** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L87)

- **Given** the group finder, for a single adult
- **When** a yearly income 2% under the limit between the second and third fifths is typed
- **Then** the income is placed in the second fifth
- **And** it warns that the income is near the third fifth

### SEL-GRP-004

**home and pension join the groups and the links** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L103)

- **Given** the group finder, for a single adult with a yearly income
- **When** renting is chosen, and a pension as the main income
- **And** the link to compare the groups in Explore is followed
- **Then** the finder names renters and pensioner households
- **And** it offers calculator links for the income's fifth, the household type, renters and pensioners, in that order
- **And** the comparison link carries the same four groups
- **And** Explore opens with those four groups in its address

### SEL-GRP-005

**a start link opens the calculator on its group** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L133)

- **Given** the group finder
- **When** owning the home is chosen
- **And** the calculator link for owners is followed
- **Then** the calculator opens with owners as its starting group

### SEL-GRP-006

**the finder ignores what is not an income** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L150)

- **Given** the group finder
- **When** something that isn't a positive income is typed
- **Then** it still asks for the income
- **And** no income group is shown

Examples: `abc`, `1,50,0`, `-5`, `0`

### SEL-GRP-007

**the finder keeps a count out of range in bounds** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L166)

- **Given** the group finder
- **When** far more people than allowed are entered as aged 14 or over
- **Then** the household's size is that of the most the form allows, 12

### SEL-GRP-008

**the income panel for each listed household** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L233)

- **Given** the Groups page, in English or Greek
- **When** one of the listed households is chosen in the income panel
- **Then** its size on the equivalence scale is shown
- **And** each fifth's yearly and monthly income range, in euros, follows from our published limits for that size

Examples: `one-1-0-en`, `one-1-0-el`, `two-2-0-en`, `two-2-0-el`, `two_child-2-1-en`, `two_child-2-1-el`, `two_children-2-2-en`, `two_children-2-2-el`, `one_child-1-1-en`, `one_child-1-1-el`, `three-3-0-en`, `three-3-0-el`

### SEL-GRP-009

**the income panel for another household, in euros and PPS** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L260)

- **Given** the income panel, its other-household fields hidden
- **When** another household is chosen, and four people aged 14 or over and three children entered
- **And** Eurostat's limits are picked, then PPS, then our limits again
- **Then** the other-household fields show
- **And** the ranges in euros follow from our limits for that size, then from Eurostat's
- **And** in PPS they follow from Eurostat's limits in PPS
- **And** back on our limits they follow from ours in PPS, or, with no PPS for our year, PPS is greyed with its reason and the ranges are in euros
- **And** with no PPS for our year, PPS is greyed with its reason from the moment the page opens

### SEL-GRP-010

**the income panel starts from our limits and says how they are made** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L298)

- **Given** the published limits, ours and Eurostat's
- **When** the Groups page opens
- **Then** our limits are picked, and Eurostat's can be picked
- **And** a note gives our limits' survey year, income year and range of standard errors
- **And** a note gives Eurostat's survey and income years
- **And** if both are for the same income year, the poorest fifth's limits are compared in numbers, with the gap in percent
- **And** if not, there is no comparison and no link to every year side by side in the consistency topic

### SEL-GRP-011

**the finder names the household type** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L357)

- **Given** the group finder
- **When** people aged 14 or over, children and dependants among the older ones are entered, with at least one adult
- **Then** the household's type is named

Examples: `3-0-0`, `3-0-1`, `1-1-0`

### SEL-GRP-012

**the household section shows each type's share** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L385)

- **Given** the published household-type file
- **When** the Groups page opens
- **Then** each type's share of households and its count are shown
- **And** the comparison link carries every type, in the file's order

### SEL-GRP-013

**the finder shows no household type when nobody counts as an adult** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L371)

- **Given** the group finder
- **When** two people aged 14 or over are entered, both dependants, and no children
- **Then** no household type is shown

### SEL-GRP-014

**without an income, the finder shows no income group and offers three start links** · [`tests/selenium/test_groups.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_groups.py#L402)

- **Given** the group finder, with no income entered
- **When** owning the home is picked, and a pension is not the main income
- **Then** no income group is shown
- **And** it offers three links to start from


## HOST

### SEL-HOST-001

**pages carry the security headers** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L37) · tags: host, smoke

- **Given** a page served by a host that applies the site's headers file
- **When** it is fetched
- **Then** every header the file sets for all pages comes back with the file's value

Examples: `/en/`, `/en/gr/inflation-by-group/explore/`, `/en/data/gr/`

### SEL-HOST-002

**data files are open to other sites** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L52) · tags: host, smoke

- **Given** the default setting's series file, served by the host
- **When** it is fetched
- **Then** any site may read it (open CORS)
- **And** the browser is told not to guess its type

### SEL-HOST-003

**no page breaks the Content Security Policy** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L108) · tags: host, smoke

- **Given** a page the sitemap lists, served by the host
- **When** it opens in the browser
- **Then** the console reports no Content Security Policy violation

Examples: `/el/`, `/el/about/`, `/el/countries/`, `/el/data/`, `/el/data/gr/`, `/el/glossary/`, `/el/glossary/actual-rent/`, `/el/glossary/annual-average/`, `/el/glossary/annual-rate/`, `/el/glossary/bootstrap/`, `/el/glossary/chain-linking/`, `/el/glossary/coicop/`, `/el/glossary/consumer-price-index/`, `/el/glossary/contribution/`, `/el/glossary/democratic-weighting/`, `/el/glossary/dependent-child/`, `/el/glossary/equivalence-scale/`, `/el/glossary/equivalised-income/`, `/el/glossary/gap/`, `/el/glossary/hicp/`, `/el/glossary/household-budget-survey/`, `/el/glossary/imputed-rent/`, `/el/glossary/inflation/`, `/el/glossary/laspeyres-index/`, `/el/glossary/microdata/`, `/el/glossary/monthly-rate/`, `/el/glossary/pensioner-household/`, `/el/glossary/percentage-point/`, `/el/glossary/plutocratic-weighting/`, `/el/glossary/price-index/`, `/el/glossary/price-updating/`, `/el/glossary/purchasing-power-standard/`, `/el/glossary/quintile/`, `/el/glossary/reliability/`, `/el/glossary/spending-concept/`, `/el/glossary/standard-error/`, `/el/glossary/tenure/`, `/el/glossary/tutoring/`, `/el/glossary/weights-timing/`, `/el/glossary/weights/`, `/el/gr/`, `/el/gr/inflation-by-group/`, `/el/gr/inflation-by-group/calculator/`, `/el/gr/inflation-by-group/explore/`, `/el/gr/inflation-by-group/groups/`, `/el/gr/inflation-by-group/method/`, `/el/gr/inflation-by-group/method/grouping/`, `/el/gr/inflation-by-group/method/imputed-rent/`, `/el/gr/inflation-by-group/method/price-source/`, `/el/gr/inflation-by-group/method/spending/`, `/el/gr/inflation-by-group/method/tutoring/`, `/el/gr/inflation-by-group/method/weights-timing/`, `/el/gr/official-figures-consistency/`, `/el/gr/official-figures-consistency/checks/`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/`, `/el/gr/official-figures-consistency/checks/cpi-rates-rebuilt/`, `/el/gr/official-figures-consistency/checks/cpi-rebuilt-items/`, `/el/gr/official-figures-consistency/checks/hbs-household-types/`, `/el/gr/official-figures-consistency/checks/hbs-household-types/household-type-rules/`, `/el/gr/official-figures-consistency/checks/hbs-spending/`, `/el/gr/official-figures-consistency/checks/hbs-spending/survey-weights/`, `/el/gr/official-figures-consistency/method/`, `/el/gr/official-figures-consistency/same-question/`, `/el/gr/official-figures-consistency/same-question/household-income/`, `/el/gr/official-figures-consistency/same-question/income-limits/`, `/el/gr/official-figures-consistency/same-question/rent-change/`, `/el/gr/official-figures-consistency/same-question/rent-paid/`, `/el/gr/official-figures-consistency/same-question/rent-weight/`, `/el/gr/official-figures-consistency/same-question/renters/`, `/el/gr/official-figures-consistency/same-question/unemployment/`, `/el/inflation-by-group/`, `/el/official-figures-consistency/`, `/el/topics/`, `/en/`, `/en/about/`, `/en/countries/`, `/en/data/`, `/en/data/gr/`, `/en/glossary/`, `/en/glossary/actual-rent/`, `/en/glossary/annual-average/`, `/en/glossary/annual-rate/`, `/en/glossary/bootstrap/`, `/en/glossary/chain-linking/`, `/en/glossary/coicop/`, `/en/glossary/consumer-price-index/`, `/en/glossary/contribution/`, `/en/glossary/democratic-weighting/`, `/en/glossary/dependent-child/`, `/en/glossary/equivalence-scale/`, `/en/glossary/equivalised-income/`, `/en/glossary/gap/`, `/en/glossary/hicp/`, `/en/glossary/household-budget-survey/`, `/en/glossary/imputed-rent/`, `/en/glossary/inflation/`, `/en/glossary/laspeyres-index/`, `/en/glossary/microdata/`, `/en/glossary/monthly-rate/`, `/en/glossary/pensioner-household/`, `/en/glossary/percentage-point/`, `/en/glossary/plutocratic-weighting/`, `/en/glossary/price-index/`, `/en/glossary/price-updating/`, `/en/glossary/purchasing-power-standard/`, `/en/glossary/quintile/`, `/en/glossary/reliability/`, `/en/glossary/spending-concept/`, `/en/glossary/standard-error/`, `/en/glossary/tenure/`, `/en/glossary/tutoring/`, `/en/glossary/weights-timing/`, `/en/glossary/weights/`, `/en/gr/`, `/en/gr/inflation-by-group/`, `/en/gr/inflation-by-group/calculator/`, `/en/gr/inflation-by-group/explore/`, `/en/gr/inflation-by-group/groups/`, `/en/gr/inflation-by-group/method/`, `/en/gr/inflation-by-group/method/grouping/`, `/en/gr/inflation-by-group/method/imputed-rent/`, `/en/gr/inflation-by-group/method/price-source/`, `/en/gr/inflation-by-group/method/spending/`, `/en/gr/inflation-by-group/method/tutoring/`, `/en/gr/inflation-by-group/method/weights-timing/`, `/en/gr/official-figures-consistency/`, `/en/gr/official-figures-consistency/checks/`, `/en/gr/official-figures-consistency/checks/cpi-rates-own-index/`, `/en/gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/`, `/en/gr/official-figures-consistency/checks/cpi-rates-rebuilt/`, `/en/gr/official-figures-consistency/checks/cpi-rebuilt-items/`, `/en/gr/official-figures-consistency/checks/hbs-household-types/`, `/en/gr/official-figures-consistency/checks/hbs-household-types/household-type-rules/`, `/en/gr/official-figures-consistency/checks/hbs-spending/`, `/en/gr/official-figures-consistency/checks/hbs-spending/survey-weights/`, `/en/gr/official-figures-consistency/method/`, `/en/gr/official-figures-consistency/same-question/`, `/en/gr/official-figures-consistency/same-question/household-income/`, `/en/gr/official-figures-consistency/same-question/income-limits/`, `/en/gr/official-figures-consistency/same-question/rent-change/`, `/en/gr/official-figures-consistency/same-question/rent-paid/`, `/en/gr/official-figures-consistency/same-question/rent-weight/`, `/en/gr/official-figures-consistency/same-question/renters/`, `/en/gr/official-figures-consistency/same-question/unemployment/`, `/en/inflation-by-group/`, `/en/official-figures-consistency/`, `/en/topics/`

### SEL-HOST-004

**Explore breaks no policy after changes** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L122) · tags: host, smoke

- **Given** Explore, served by the host
- **When** renters are added, the breakdown view is shown and then the view over time
- **And** the data table is unfolded
- **Then** the address carries the groups
- **And** the console reports no Content Security Policy violation

### SEL-HOST-005

**security.txt is served as plain text** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L67) · tags: host, smoke

- **Given** a host that serves the site
- **When** /.well-known/security.txt is fetched
- **Then** it is served as plain text
- **And** it is the repository's file, byte for byte

### SEL-HOST-006

**every kind of data file is served with its content type** · [`tests/selenium/test_host.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_host.py#L83) · tags: host, smoke

- **Given** m1's published checksum list, served by the host
- **When** the checksum list, metadata.json, and the first CSV and Parquet files it lists are fetched
- **Then** each is served
- **And** the checksum list is plain text, metadata.json is JSON and the CSV file is CSV
- **And** the Parquet file has Parquet's registered type, application/vnd.apache.parquet


## LINK

### SEL-LINK-001

**each listed page loads with no console error** · [`tests/selenium/test_links.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_links.py#L61)

- **Given** a page the sitemap lists, or its Greek twin
- **When** it opens in the browser
- **Then** it has its main content
- **And** the browser's console holds no error

Examples: `/el/0`, `/el/about/0`, `/el/countries/0`, `/el/data/0`, `/el/data/gr/0`, `/el/glossary/0`, `/el/glossary/actual-rent/0`, `/el/glossary/annual-average/0`, `/el/glossary/annual-rate/0`, `/el/glossary/bootstrap/0`, `/el/glossary/chain-linking/0`, `/el/glossary/coicop/0`, `/el/glossary/consumer-price-index/0`, `/el/glossary/contribution/0`, `/el/glossary/democratic-weighting/0`, `/el/glossary/dependent-child/0`, `/el/glossary/equivalence-scale/0`, `/el/glossary/equivalised-income/0`, `/el/glossary/gap/0`, `/el/glossary/hicp/0`, `/el/glossary/household-budget-survey/0`, `/el/glossary/imputed-rent/0`, `/el/glossary/inflation/0`, `/el/glossary/laspeyres-index/0`, `/el/glossary/microdata/0`, `/el/glossary/monthly-rate/0`, `/el/glossary/pensioner-household/0`, `/el/glossary/percentage-point/0`, `/el/glossary/plutocratic-weighting/0`, `/el/glossary/price-index/0`, `/el/glossary/price-updating/0`, `/el/glossary/purchasing-power-standard/0`, `/el/glossary/quintile/0`, `/el/glossary/reliability/0`, `/el/glossary/spending-concept/0`, `/el/glossary/standard-error/0`, `/el/glossary/tenure/0`, `/el/glossary/tutoring/0`, `/el/glossary/weights-timing/0`, `/el/glossary/weights/0`, `/el/gr/0`, `/el/gr/inflation-by-group/0`, `/el/gr/inflation-by-group/calculator/0`, `/el/gr/inflation-by-group/explore/0`, `/el/gr/inflation-by-group/groups/0`, `/el/gr/inflation-by-group/method/0`, `/el/gr/inflation-by-group/method/grouping/0`, `/el/gr/inflation-by-group/method/imputed-rent/0`, `/el/gr/inflation-by-group/method/price-source/0`, `/el/gr/inflation-by-group/method/spending/0`, `/el/gr/inflation-by-group/method/tutoring/0`, `/el/gr/inflation-by-group/method/weights-timing/0`, `/el/gr/official-figures-consistency/0`, `/el/gr/official-figures-consistency/checks/0`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/0`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/0`, `/el/gr/official-figures-consistency/checks/cpi-rates-rebuilt/0`, `/el/gr/official-figures-consistency/checks/cpi-rebuilt-items/0`, `/el/gr/official-figures-consistency/checks/hbs-household-types/0`, `/el/gr/official-figures-consistency/checks/hbs-household-types/household-type-rules/0`, `/el/gr/official-figures-consistency/checks/hbs-spending/0`, `/el/gr/official-figures-consistency/checks/hbs-spending/survey-weights/0`, `/el/gr/official-figures-consistency/method/0`, `/el/gr/official-figures-consistency/same-question/0`, `/el/gr/official-figures-consistency/same-question/household-income/0`, `/el/gr/official-figures-consistency/same-question/income-limits/0`, `/el/gr/official-figures-consistency/same-question/rent-change/0`, `/el/gr/official-figures-consistency/same-question/rent-paid/0`, `/el/gr/official-figures-consistency/same-question/rent-weight/0`, `/el/gr/official-figures-consistency/same-question/renters/0`, `/el/gr/official-figures-consistency/same-question/unemployment/0`, `/el/inflation-by-group/0`, `/el/official-figures-consistency/0`, `/el/topics/0`, `/en/`, `/en/about/`, `/en/countries/`, `/en/data/`, `/en/data/gr/`, `/en/glossary/`, `/en/glossary/actual-rent/`, `/en/glossary/annual-average/`, `/en/glossary/annual-rate/`, `/en/glossary/bootstrap/`, `/en/glossary/chain-linking/`, `/en/glossary/coicop/`, `/en/glossary/consumer-price-index/`, `/en/glossary/contribution/`, `/en/glossary/democratic-weighting/`, `/en/glossary/dependent-child/`, `/en/glossary/equivalence-scale/`, `/en/glossary/equivalised-income/`, `/en/glossary/gap/`, `/en/glossary/hicp/`, `/en/glossary/household-budget-survey/`, `/en/glossary/imputed-rent/`, `/en/glossary/inflation/`, `/en/glossary/laspeyres-index/`, `/en/glossary/microdata/`, `/en/glossary/monthly-rate/`, `/en/glossary/pensioner-household/`, `/en/glossary/percentage-point/`, `/en/glossary/plutocratic-weighting/`, `/en/glossary/price-index/`, `/en/glossary/price-updating/`, `/en/glossary/purchasing-power-standard/`, `/en/glossary/quintile/`, `/en/glossary/reliability/`, `/en/glossary/spending-concept/`, `/en/glossary/standard-error/`, `/en/glossary/tenure/`, `/en/glossary/tutoring/`, `/en/glossary/weights-timing/`, `/en/glossary/weights/`, `/en/gr/`, `/en/gr/inflation-by-group/`, `/en/gr/inflation-by-group/calculator/`, `/en/gr/inflation-by-group/explore/`, `/en/gr/inflation-by-group/groups/`, `/en/gr/inflation-by-group/method/`, `/en/gr/inflation-by-group/method/grouping/`, `/en/gr/inflation-by-group/method/imputed-rent/`, `/en/gr/inflation-by-group/method/price-source/`, `/en/gr/inflation-by-group/method/spending/`, `/en/gr/inflation-by-group/method/tutoring/`, `/en/gr/inflation-by-group/method/weights-timing/`, `/en/gr/official-figures-consistency/`, `/en/gr/official-figures-consistency/checks/`, `/en/gr/official-figures-consistency/checks/cpi-rates-own-index/`, `/en/gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/`, `/en/gr/official-figures-consistency/checks/cpi-rates-rebuilt/`, `/en/gr/official-figures-consistency/checks/cpi-rebuilt-items/`, `/en/gr/official-figures-consistency/checks/hbs-household-types/`, `/en/gr/official-figures-consistency/checks/hbs-household-types/household-type-rules/`, `/en/gr/official-figures-consistency/checks/hbs-spending/`, `/en/gr/official-figures-consistency/checks/hbs-spending/survey-weights/`, `/en/gr/official-figures-consistency/method/`, `/en/gr/official-figures-consistency/same-question/`, `/en/gr/official-figures-consistency/same-question/household-income/`, `/en/gr/official-figures-consistency/same-question/income-limits/`, `/en/gr/official-figures-consistency/same-question/rent-change/`, `/en/gr/official-figures-consistency/same-question/rent-paid/`, `/en/gr/official-figures-consistency/same-question/rent-weight/`, `/en/gr/official-figures-consistency/same-question/renters/`, `/en/gr/official-figures-consistency/same-question/unemployment/`, `/en/inflation-by-group/`, `/en/official-figures-consistency/`, `/en/topics/`, `/el/1`, `/el/about/1`, `/el/countries/1`, `/el/data/1`, `/el/data/gr/1`, `/el/glossary/1`, `/el/glossary/actual-rent/1`, `/el/glossary/annual-average/1`, `/el/glossary/annual-rate/1`, `/el/glossary/bootstrap/1`, `/el/glossary/chain-linking/1`, `/el/glossary/coicop/1`, `/el/glossary/consumer-price-index/1`, `/el/glossary/contribution/1`, `/el/glossary/democratic-weighting/1`, `/el/glossary/dependent-child/1`, `/el/glossary/equivalence-scale/1`, `/el/glossary/equivalised-income/1`, `/el/glossary/gap/1`, `/el/glossary/hicp/1`, `/el/glossary/household-budget-survey/1`, `/el/glossary/imputed-rent/1`, `/el/glossary/inflation/1`, `/el/glossary/laspeyres-index/1`, `/el/glossary/microdata/1`, `/el/glossary/monthly-rate/1`, `/el/glossary/pensioner-household/1`, `/el/glossary/percentage-point/1`, `/el/glossary/plutocratic-weighting/1`, `/el/glossary/price-index/1`, `/el/glossary/price-updating/1`, `/el/glossary/purchasing-power-standard/1`, `/el/glossary/quintile/1`, `/el/glossary/reliability/1`, `/el/glossary/spending-concept/1`, `/el/glossary/standard-error/1`, `/el/glossary/tenure/1`, `/el/glossary/tutoring/1`, `/el/glossary/weights-timing/1`, `/el/glossary/weights/1`, `/el/gr/1`, `/el/gr/inflation-by-group/1`, `/el/gr/inflation-by-group/calculator/1`, `/el/gr/inflation-by-group/explore/1`, `/el/gr/inflation-by-group/groups/1`, `/el/gr/inflation-by-group/method/1`, `/el/gr/inflation-by-group/method/grouping/1`, `/el/gr/inflation-by-group/method/imputed-rent/1`, `/el/gr/inflation-by-group/method/price-source/1`, `/el/gr/inflation-by-group/method/spending/1`, `/el/gr/inflation-by-group/method/tutoring/1`, `/el/gr/inflation-by-group/method/weights-timing/1`, `/el/gr/official-figures-consistency/1`, `/el/gr/official-figures-consistency/checks/1`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/1`, `/el/gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/1`, `/el/gr/official-figures-consistency/checks/cpi-rates-rebuilt/1`, `/el/gr/official-figures-consistency/checks/cpi-rebuilt-items/1`, `/el/gr/official-figures-consistency/checks/hbs-household-types/1`, `/el/gr/official-figures-consistency/checks/hbs-household-types/household-type-rules/1`, `/el/gr/official-figures-consistency/checks/hbs-spending/1`, `/el/gr/official-figures-consistency/checks/hbs-spending/survey-weights/1`, `/el/gr/official-figures-consistency/method/1`, `/el/gr/official-figures-consistency/same-question/1`, `/el/gr/official-figures-consistency/same-question/household-income/1`, `/el/gr/official-figures-consistency/same-question/income-limits/1`, `/el/gr/official-figures-consistency/same-question/rent-change/1`, `/el/gr/official-figures-consistency/same-question/rent-paid/1`, `/el/gr/official-figures-consistency/same-question/rent-weight/1`, `/el/gr/official-figures-consistency/same-question/renters/1`, `/el/gr/official-figures-consistency/same-question/unemployment/1`, `/el/inflation-by-group/1`, `/el/official-figures-consistency/1`, `/el/topics/1`

### SEL-LINK-002

**the sitemap lists only offered languages** · [`tests/selenium/test_links.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_links.py#L74)

- **Given** the built sitemap
- **When** its pages are read
- **Then** it lists at least one page
- **And** every page it lists is in a language the site offers

### SEL-LINK-003

**every internal link answers** · [`tests/selenium/test_links.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_links.py#L88)

- **Given** every page the sitemap lists and its Greek twin, each answering 200
- **When** each link on them to the site itself is fetched
- **Then** every one answers 200
- **And** every link to a `#somewhere` on a page finds that id there
- **And** data-file links were among those checked

### SEL-LINK-004

**canonical and alternate links point to built pages** · [`tests/selenium/test_links.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_links.py#L124)

- **Given** every page the sitemap lists and its Greek twin
- **When** their canonical and alternate links are read
- **Then** each page has exactly one canonical link, to its own address
- **And** every canonical and alternate link answers 200

### SEL-LINK-005

**the sitemap lists more than 20 pages** · [`tests/selenium/test_links.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_links.py#L147)

- **Given** a built site
- **When** its sitemap is read
- **Then** it lists more than 20 pages


## M5

### SEL-M5-001

**the overview says why, gives three numbers and leads to each part of the topic** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L46)

- **Given** the consistency topic's overview for Greece, in English or Greek
- **When** it is opened
- **Then** its heading is the topic's question
- **And** it gives the number of checks, the figures compared with the years they span, and the share that agree, rounded down
- **And** it leads to the Method, Checks and Same question pages, one card each, and lists no check itself
- **And** the topic's tabs read Overview, Method, Checks, Same question, as in the other topic

Examples: `en`, `el`

### SEL-M5-002

**a check's page lists each difference with its cause and offers every period as CSV** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L81)

- **Given** the page of the check of the CPI's rates against its own index
- **When** it is opened and its download link is fetched
- **Then** its heading is the check's question in plain words, with its technical name under it
- **And** it gives the check's count
- **And** its table of what was compared joins the years where all agree and sums to the count
- **And** its table has one row per difference, each with its cause
- **And** it links to the finding with its own page
- **And** it leads to the topic's section of the Data page, which lists the check's CSV
- **And** the CSV has a header and one row per period compared

### SEL-M5-003

**a finding's page tells what happened, links back to its check and lists its sources** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L120)

- **Given** the June 2001 finding's page, reached from its check
- **When** it is opened and its sources are unfolded
- **Then** its heading is the finding's title
- **And** it links back to the check's page
- **And** its sources list is not empty

### SEL-M5-004

**a question across sources lines up each source's value by year, reached from the Groups page** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L142)

- **Given** the Groups page for Greece, whose two income limits are for the same year
- **When** its link to every year is followed
- **Then** the question's page opens
- **And** its table has a row per income year with both sources' poorest-fifth limits and the gap
- **And** the values match checks.json

### SEL-M5-005

**the home page's country card and the data page lead to the topic and its files** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L179)

- **Given** the home page and Greece's data page
- **When** each is opened
- **Then** Greece's card links to the consistency topic
- **And** the data page has a section for the topic listing checks.json and each check's CSV
- **And** every file listed there answers with success

### SEL-M5-006

**a question across several sources gives each source's value by year, its definition, and AADE's figures as published** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L199)

- **Given** the rent-paid question's page for Greece
- **When** it is opened
- **Then** its table has one column per source and one row per year in checks.json, values in billions of euros
- **And** pointing at each source's name in the table's header opens what it counts
- **And** AADE's figures are also given exactly as published, one row a year
- **And** the notice of each publisher whose terms ask for one (AADE, the European Commission) is shown, and no other

### SEL-M5-007

**a question's chart draws every source's values, to scale, without joining years apart** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L237)

- **Given** the renters question's page for Greece
- **When** it is opened
- **Then** its chart has an accessible label naming the question and its unit
- **And** the legend lists every source in order
- **And** there is one dot per value in checks.json
- **And** a line joins only values of consecutive years

### SEL-M5-008

**the Groups page leads from tenure and household types to their pages in the consistency topic** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L264)

- **Given** the Groups page for Greece, and checks.json with the renters and rent-weight questions and the household-types check
- **When** it is opened and the household-types link is followed
- **Then** the tenure section links to the renters and the rent-weight questions
- **And** the household-types section links to the household-types check
- **And** following that link opens the check's page

### SEL-M5-009

**a check whose causes aren't all known says what is open, where it is written up, and asks for ideas** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L286)

- **Given** the spending table check, whose differences have no known cause and link to a finding
- **When** it is opened
- **Then** a section says how many differences have no known cause yet
- **And** it links to the finding that says what was looked at
- **And** it invites ideas by email to the project's support address

### SEL-M5-010

**the questions page gives each question as a card: its title, a short teaser and a chip per source** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L303)

- **Given** the "Same question, different sources" page for Greece and the questions in checks.json
- **When** it is opened
- **Then** there is one card per question, each linking to its page with its title and teaser
- **And** each card has a chip per kind of source, none repeated, the rent-paid card naming tax returns (AADE) and the national accounts (Eurostat)

### SEL-M5-011

**inside a section, the bar's third row lists the section's pages by short name and marks the one being read** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L327)

- **Given** a check's page, a finding of that check, and a question's page, with the checks and questions in checks.json
- **When** each is opened
- **Then** on the check's page the row lists every check in the overview's order, the check being read as plain text marked current and the others as links to their pages
- **And** the Checks tab is marked as the current section, not the current page
- **And** on the finding's page the same row marks its check as current
- **And** on the question's page the row lists every question, that question marked current

### SEL-M5-012

**on a phone, the bar's third row opens scrolled to the page being read** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L360) · tags: phone

- **Given** a phone-sized screen
- **And** a question's page whose row of questions is wider than the screen, the question being read far along it
- **When** it is opened
- **Then** the row is wider than the screen
- **And** the question being read is wholly inside the row's visible part

### SEL-M5-013

**each status's chip has its own colour, and a consistent check's chip carries a tick** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L384)

- **Given** the consistency topic's Checks page, with consistent, explained and unexplained checks
- **When** it is opened
- **Then** chips of different statuses have different background colours
- **And** the Consistent chip is drawn with a tick that is not part of its text

### SEL-M5-014

**the Checks page's status buttons show one status's checks at a time** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L404)

- **Given** the consistency topic's Checks page, with explained, unexplained and consistent checks and none partly explained
- **When** the Explained button is pressed
- **And** it is pressed again
- **Then** at first every card shows, All is pressed, and there is a button only for each status some check has, with its count
- **And** after the first press only the explained cards and the key's explained line show, and the count shown is announced
- **And** after the second press every card shows again and All is pressed

### SEL-M5-015

**the Checks page gives every check as a card, explained first** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L440)

- **Given** the consistency topic's Checks page for Greece, in English, and the checks in checks.json
- **When** it is opened
- **Then** there is one card per check: explained first, then partly explained, reason not known yet, consistent, each group in file order
- **And** each card asks its question in plain words, linking to the check's page, with its status, "N of M match" and the years actually checked
- **And** a consistent card whose other figures differ only by rounding says how many, in a note

### SEL-M5-016

**the topic's page across countries gives its question and a card per country** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L472)

- **Given** the consistency topic's page across countries, and the checks in Greece's checks.json
- **When** it is opened
- **Then** its heading is the topic's name, with its question under it
- **And** Greece's card links to Greece's overview and says how many checks it has

### SEL-M5-017

**the Method page explains the checks, invites ideas, and lists its sources** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L491)

- **Given** the consistency topic's Method page for Greece
- **When** it is opened and its sources are unfolded
- **Then** the Method tab is marked as the current page
- **And** it says what "agree" means and what a check can tell you, under their own headings
- **And** it gives the support address for ideas
- **And** its sources list is not empty

### SEL-M5-018

**the household-types check names each difference by year and type and leads to its finding** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L511)

- **Given** the household-types check's page for Greece, whose year with an unusable ELSTAT type differs, and its differences in checks.json
- **When** it is opened
- **Then** each difference's period reads as the year and the household type's name
- **And** it links to the household-type finding, in its findings and in what is still open

### SEL-M5-019

**the spending check spans years, names each differing item, and its finding opens** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L530)

- **Given** the spending table check's page for Greece and its differences in checks.json
- **When** it is opened and its finding is followed
- **Then** its count gives the years checked, not periods within them
- **And** each difference shown (the first 60, the rest counted in a line) names its year, its column and its item, with ELSTAT's name for the item
- **And** the finding on the weights opens, its heading naming the three years

### SEL-M5-020

**the data page describes the topic's files for search engines, naming every publisher** · [`tests/selenium/test_consistency.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_consistency.py#L559)

- **Given** Greece's data page, the topic's checks.json and the bibliography
- **When** its structured data for search engines is read
- **Then** one Dataset describes the consistency topic's files: checks.json and each check's and question's CSV
- **And** its sources include AADE's and the European Commission's datasets, by their cited addresses


## NAV

### SEL-NAV-001

**a quick list opens, ticks the current entry and closes with Escape** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L26)

- **Given** Explore, in English or Greek
- **When** the arrow next to Topics or Countries is pressed
- **And** Escape is pressed
- **Then** the quick list opens
- **And** exactly one entry is marked current, the page's own topic or country, with a tick
- **And** the list closes

Examples: `topics-#topic-menu-inflation-by-group-en`, `topics-#topic-menu-inflation-by-group-el`, `countries-#country-menu-gr-en`, `countries-#country-menu-gr-el`

### SEL-NAV-002

**a quick list entry goes to its page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L54)

- **Given** the About page
- **When** the countries' quick list is opened and Greece is picked
- **Then** the browser goes to the Greece page

### SEL-NAV-003

**the country list keeps the page the reader is on** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L68)

- **Given** the calculator for Greece
- **When** the countries' quick list is opened
- **Then** the current country's entry shows
- **And** it links to this same calculator page

### SEL-NAV-004

**on a section's own page, its link alone is marked as the current page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L84)

- **Given** the glossary
- **When** its header's navigation is read
- **Then** the Glossary link alone is marked as the current page

### SEL-NAV-005

**a desktop shows the navigation as a row** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L108)

- **Given** a desktop
- **When** the home page opens
- **Then** the navigation and the theme control show
- **And** the phone's menu button doesn't

### SEL-NAV-006

**the phone menu opens and closes** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L122) · tags: phone

- **Given** the About page on a phone
- **When** the menu button is pressed
- **And** Escape is pressed
- **Then** the navigation is hidden at first
- **And** the menu opens, with links to Home and About and the theme control
- **And** the menu closes

### SEL-NAV-007

**a link in the phone menu goes to its page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L146) · tags: phone

- **Given** the home page on a phone, with the menu open
- **When** the Glossary link is picked
- **Then** the browser goes to the glossary

### SEL-NAV-008

**the language switch on an English page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L160)

- **Given** an English page: the home page, About or Explore
- **When** the language switch is read
- **Then** English is linked and marked current
- **And** each other offered language links to the same page in that language
- **And** a language not yet offered is shown but not linked

Examples: `home`, `about`, `explore`

### SEL-NAV-009

**the language switch on a Greek page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L187)

- **Given** the Greek About page
- **When** English is picked in the language switch
- **Then** Greek was marked current in it
- **And** the browser goes to the English About page

### SEL-NAV-010

**the skip link moves to the content** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L202)

- **Given** the About page
- **When** Tab is pressed once
- **And** Enter is pressed on what has focus
- **Then** the skip link has focus and shows
- **And** the address moves to the main content

### SEL-NAV-011

**the breadcrumbs show the trail and lead home** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L220)

- **Given** a page below the home page
- **When** its breadcrumbs are read
- **And** their first link is followed
- **Then** they show the expected trail, each step linked but the page itself
- **And** the browser goes to the home page

Examples: `/en/glossary/-trail0`, `/en/data/gr/-trail1`

### SEL-NAV-012

**a missing page answers 404** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L245)

- **Given** an address the site doesn't have
- **When** it is fetched
- **Then** it answers 404

### SEL-NAV-013

**opening one quick list closes the other** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L257)

- **Given** the home page, with the Topics quick list open
- **When** the Countries quick list is opened
- **Then** the Countries list is shown
- **And** the Topics list is closed

### SEL-NAV-014

**the root address sends the visitor to the browser's language if offered, else English** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L274)

- **Given** a browser set to Greek, US English or German
- **When** the site's root address is opened
- **Then** the visitor is sent to the home page in the browser's language if the site offers it, else in English

Examples: `el-GR`, `en-US`, `de-DE`

### SEL-NAV-015

**on a page inside a section, the section is marked current** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L96)

- **Given** the topic page for Greece, which is inside Countries
- **When** its header's navigation is read
- **Then** the Countries link is marked as the current section ("true")

### SEL-NAV-016

**on a phone, each row of the topic bar opens scrolled to its current item** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L296) · tags: phone

- **Given** a phone-sized screen
- **And** Greece's page of the consistency topic, whose row of topics is wider than the screen with the current topic last
- **When** it is opened
- **Then** in every row of the bar wider than the screen, the current item is wholly inside the row's visible part

### SEL-NAV-017

**on a method option's page, the bar's third row lists every option and marks the one being read** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L378)

- **Given** the method page, which lists every option, and one option's page
- **When** the option's page is opened from the method page
- **Then** the bar's third row lists the options in the method page's order, by their titles
- **And** the option being read is plain text marked current; the others link to their pages
- **And** the Method tab is marked as the current section

### SEL-NAV-018

**the Topics quick list names every live topic and leads to its page** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L401)

- **Given** Greece's page of the consistency topic
- **When** the arrow beside Topics in the header is pressed
- **Then** the list links to both live topics, inflation by household and the consistency of official figures, each to its page
- **And** the consistency topic is marked as the current one

### SEL-NAV-019

**on a phone, each row of the topic bar is centred on its current item once the fonts arrive** · [`tests/selenium/test_nav.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_nav.py#L338) · tags: phone

- **Given** a phone-sized screen
- **And** the site's font files arriving a second after the page, so the bar is first laid out in the fallback font
- **And** three pages whose bars have rows wider than the screen: the Greek overview of inflation by household and the consistency topic's checks page (the fallback font would misplace the current item), and a method option's page (its row of options gets narrower when the fonts arrive, and the browser moves it by itself)
- **When** each is opened and the fonts have arrived
- **Then** in every row wider than the screen, the current item sits in the row's middle (to a pixel, or as near as the row can scroll), measured in the site's own font


## NOJS

### SEL-NOJS-001

**scripts are really off** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L10)

- **Given** the browser with scripts turned off
- **When** the English home page opens
- **Then** no theme has been applied to the page
- **And** the theme control, which needs a script, is hidden

### SEL-NOJS-002

**Explore says it needs scripts** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L23)

- **Given** the browser with scripts turned off
- **When** Explore opens
- **Then** a line says it needs scripts and links to the Greek data files page
- **And** the loading message, the chart view and the failure message are hidden

### SEL-NOJS-003

**the calculator says it needs scripts** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L40)

- **Given** the browser with scripts turned off
- **When** the calculator opens
- **Then** a line says it needs scripts
- **And** the loading message, the result, the sliders and the chart over time are hidden

### SEL-NOJS-004

**the finder stays hidden; the income table is written** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L55)

- **Given** the browser with scripts turned off
- **When** the Groups page opens
- **Then** a line says the finder needs scripts, and its form is hidden
- **And** the income table shows the poorest fifth's yearly limit for one adult, from the published limits
- **And** every yearly and monthly cell of the table has text

### SEL-NOJS-005

**the topic page shows its figures** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L74)

- **Given** the browser with scripts turned off
- **When** the topic page opens
- **Then** its content shows figures in percent

### SEL-NOJS-006

**menus work without scripts** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L85)

- **Given** the browser with scripts turned off, on the About page
- **When** the arrow next to Topics is pressed
- **Then** the quick list of topics opens

### SEL-NOJS-007

**the root offers the languages** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L99)

- **Given** the browser with scripts turned off
- **When** the site's root address opens
- **Then** it stays at the root instead of redirecting
- **And** it shows a link to the English pages

### SEL-NOJS-008

**without scripts, a term's explanation still opens, with its link** · [`tests/selenium/test_noscript.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_noscript.py#L113)

- **Given** a browser with scripts turned off, on the method page
- **When** the first explained term is pressed
- **Then** its explanation opens
- **And** the explanation shows its link


## PRIV

### SEL-PRIV-001

**the finder keeps the income in the page** · [`tests/selenium/test_privacy.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_privacy.py#L54)

- **Given** the group finder
- **When** an income is typed and renting is chosen
- **And** the link to compare the groups in Explore is followed
- **Then** no link the finder offers carries the income
- **And** neither Explore's address nor any request the pages sent carries it
- **And** the pages talked only to their own site
- **And** nothing but the theme is stored, and no cookie is set

### SEL-PRIV-002

**the calculator keeps the euros in the page** · [`tests/selenium/test_privacy.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_privacy.py#L82)

- **Given** the calculator, switched to euros a month
- **When** two amounts are typed and totalled
- **Then** the address carries nothing but the starting group, and neither amount
- **And** no request the page sent carries either amount
- **And** the page talked only to its own site
- **And** nothing but the theme is stored, and no cookie is set

### SEL-PRIV-003

**the calculator's sliders stay in the page** · [`tests/selenium/test_privacy.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_privacy.py#L107)

- **Given** the calculator
- **When** the first slider moves
- **Then** the address doesn't carry its new value
- **And** the page sent nothing but GET requests
- **And** nothing is stored

### SEL-PRIV-004

**the theme is the only thing stored** · [`tests/selenium/test_privacy.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_privacy.py#L128)

- **Given** the English home page
- **When** the dark theme is picked
- **And** the About page, Explore and the calculator are opened in turn, each left to load its data
- **Then** on each page the only thing stored is the theme, dark, and no cookie is set
- **And** no page talked to another site, each page's own requests checked apart so a failure names the page

### SEL-PRIV-005

**the topic page, the data page and the glossary ask nothing of other sites** · [`tests/selenium/test_privacy.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_privacy.py#L163)

- **Given** the inflation-by-group page for Greece, the data page for Greece, or the glossary
- **When** it opens and finishes loading
- **Then** no request it sent goes to another site

Examples: `topic page`, `data page`, `glossary`


## SMOKE

### SEL-SMOKE-001

**each main page loads** · [`tests/selenium/test_smoke.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_smoke.py#L32) · tags: smoke

- **Given** one of the main pages, in English or Greek
- **When** it opens
- **Then** the page is in that language
- **And** its title carries the site's name
- **And** it shows the main content and a heading with text
- **And** the browser's console holds no error

Examples: `-en`, `-el`, `about/-en`, `about/-el`, `countries/-en`, `countries/-el`, `topics/-en`, `topics/-el`, `glossary/-en`, `glossary/-el`, `data/-en`, `data/-el`, `data/gr/-en`, `data/gr/-el`, `inflation-by-group/-en`, `inflation-by-group/-el`, `gr/-en`, `gr/-el`, `gr/inflation-by-group/-en`, `gr/inflation-by-group/-el`, `gr/inflation-by-group/method/-en`, `gr/inflation-by-group/method/-el`, `gr/inflation-by-group/groups/-en`, `gr/inflation-by-group/groups/-el`, `gr/inflation-by-group/explore/-en`, `gr/inflation-by-group/explore/-el`, `gr/inflation-by-group/calculator/-en`, `gr/inflation-by-group/calculator/-el`, `official-figures-consistency/-en`, `official-figures-consistency/-el`, `gr/official-figures-consistency/-en`, `gr/official-figures-consistency/-el`, `gr/official-figures-consistency/checks/-en`, `gr/official-figures-consistency/checks/-el`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-en`, `gr/official-figures-consistency/checks/cpi-rates-own-index/-el`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-en`, `gr/official-figures-consistency/checks/cpi-rates-own-index/june-2001/-el`, `gr/official-figures-consistency/same-question/-en`, `gr/official-figures-consistency/same-question/-el`, `gr/official-figures-consistency/method/-en`, `gr/official-figures-consistency/method/-el`

### SEL-SMOKE-002

**the root goes to English** · [`tests/selenium/test_smoke.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_smoke.py#L52) · tags: smoke

- **Given** the site's root address
- **When** it opens
- **Then** the visitor lands on the English home page


## TERM

### SEL-TERM-001

**pointing opens a term's explanation; leaving closes it** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L21)

- **Given** a term with an explanation on the Groups page
- **When** the mouse points at it
- **And** then moves away to the heading
- **Then** the explanation opens
- **And** it closes again

### SEL-TERM-002

**the pointer can move into the explanation** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L38)

- **Given** a term's explanation opened by pointing at the term
- **When** the mouse moves into the explanation
- **Then** the explanation stays open, with the pointer over it

### SEL-TERM-003

**a mouse click goes to the term's page** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L55)

- **Given** a term with an explanation on the Groups page
- **When** it is clicked with the mouse
- **Then** the browser goes to the page its explanation links to

### SEL-TERM-004

**the keyboard opens and closes the explanation** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L68)

- **Given** a term on the Groups page, focused from the keyboard
- **When** Enter is pressed
- **And** then a closing key is pressed
- **Then** the explanation opens and the page stays where it is
- **And** the closing key closes it

Examples: `escape`, `enter`

### SEL-TERM-005

**a tap opens the explanation; a tap elsewhere closes it** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L88) · tags: phone

- **Given** a term on the Groups page, on a phone
- **When** the term is tapped
- **And** then the heading is tapped
- **Then** the explanation opens, showing its link, and the page stays where it is
- **And** it closes again

### SEL-TERM-006

**the glossary's search filters the terms** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L113)

- **Given** the English glossary, every term shown
- **When** "quintile" is typed in the search
- **Then** fewer terms show, each one containing "quintile"

### SEL-TERM-007

**the glossary's search ignores accents** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L159)

- **Given** the Greek glossary
- **When** the Greek word for inflation is typed without its accent
- **Then** the accented term still shows, among fewer terms than before

### SEL-TERM-008

**a search that matches nothing hides every term and category** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L127)

- **Given** the English glossary
- **When** letters that match no term are typed in the search
- **Then** no term shows
- **And** no empty category stays

### SEL-TERM-009

**clearing the glossary's search brings every term back** · [`tests/selenium/test_terms.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_terms.py#L141)

- **Given** the English glossary, filtered by "quintile"
- **When** the search is cleared
- **Then** every term is back


## THEME

### SEL-THEME-001

**the control starts on the device setting** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L31)

- **Given** a first visit
- **When** the English home page opens
- **Then** the theme control shows, with "device setting" picked
- **And** no theme is applied or stored

### SEL-THEME-002

**a theme choice applies and is stored** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L45)

- **Given** the About page, in English or Greek
- **When** a theme, light or dark, is picked in the settings menu
- **Then** the page takes that theme and it is stored
- **And** the control shows it picked

Examples: `light-en`, `light-el`, `dark-en`, `dark-el`

### SEL-THEME-003

**the choice holds from page to page** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L61)

- **Given** the dark theme picked on the home page
- **When** the Glossary link in the header is followed
- **Then** the glossary is dark, with dark still stored
- **And** the control shows dark picked

### SEL-THEME-004

**"device setting" clears the stored choice** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L78)

- **Given** the light theme picked
- **When** "device setting" is picked
- **Then** no theme is applied or stored
- **And** nothing at all is stored

### SEL-THEME-005

**a stored choice applies before the page is drawn** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L94)

- **Given** dark stored as the theme
- **When** the page loads again
- **Then** the page is dark as soon as it has loaded

### SEL-THEME-006

**the device setting follows the system** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L116)

- **Given** the home page on the device setting, with a light background
- **When** the device switches to dark
- **Then** the background changes with the device

### SEL-THEME-007

**an unknown stored value means the device setting** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L149)

- **Given** a theme stored that doesn't exist
- **When** the page loads again
- **Then** no theme is applied
- **And** the control shows "device setting" picked

### SEL-THEME-008

**the phone menu's copy stays in step** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L164) · tags: phone

- **Given** the home page on a phone, with the menu open
- **When** dark is picked in the menu's theme control
- **Then** the page is dark and dark is stored
- **And** both the menu's and the header's controls show dark picked

### SEL-THEME-009

**a choice overrides the device setting** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L129)

- **Given** the home page on the device setting, its light background noted, then the device switched to dark
- **When** light is picked
- **And** then dark is picked
- **Then** light brings back the light background, though the device is dark
- **And** dark brings back the device's dark background

### SEL-THEME-010

**the settings menu says the choice is kept in this browser** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L182)

- **Given** the home page
- **When** the header's settings menu is opened
- **Then** it says the choice is kept in this browser

### SEL-THEME-011

**with storage blocked, a choice still applies to the page, without errors** · [`tests/selenium/test_theme.py`](https://github.com/agardelakos/traceconomics/blob/f2e02c9cafdd3f341d5ee5fdce41ad9a2fcd869c/tests/selenium/test_theme.py#L196)

- **Given** a browser that refuses the site any storage
- **When** the dark theme is picked on the home page
- **Then** the page turns dark
- **And** the browser logs no error
