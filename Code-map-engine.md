# Code map: `traceconomics.engine`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`d000f83`](https://github.com/agardelakos/traceconomics/commit/d000f83ea5eaf78688d44a4d43057743fd65e56c).

What the tests run comes from the coverage of commit [`d000f83`](https://github.com/agardelakos/traceconomics/commit/d000f83ea5eaf78688d44a4d43057743fd65e56c). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.engine`](Code-engine) · [`traceconomics.engine`](#traceconomicsengine) · [`traceconomics.engine.chain`](#traceconomicsenginechain) · [`traceconomics.engine.rates`](#traceconomicsenginerates) · [`traceconomics.engine.tree`](#traceconomicsenginetree)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-engine-dark.svg"><img src="code-map-engine-light.svg" alt="Stacked bars: the lines of each module of engine, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 3 |  |  | 100% |  |
| chain.py | 80 | 69% |  | 31% |  |
| rates.py | 26 | 65% |  | 35% |  |
| tree.py | 16 | 62% |  | 38% |  |

## `traceconomics.engine`

[docs](Code-engine#traceconomicsengine) · [src/traceconomics/engine/__init__.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/engine/__init__.py)

**Tests:** 3 lines with code: run by unit tests 0, by integration tests only 0, imported only 3, no test 0.

## `traceconomics.engine.chain`

[docs](Code-engine#traceconomicsenginechain) · [src/traceconomics/engine/chain.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/engine/chain.py)

- class `Fallback`
- class `ChainResult` · tests: unit 3, integration 15
  - `fallback_summary` · tests: unit 3, integration 15
- `link_month` · tests: unit 40, integration 26
- `months` · tests: unit 42, integration 26
- `link` · tests: unit 36, integration 26
- `chain` · tests: unit 32, integration 26

**Tests:** 80 lines with code: run by unit tests 55, by integration tests only 0, imported only 25, no test 0.

<details><summary>Test cases that run it: unit 48, integration 26</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-005](Tests-pytest#py-eng-005) one link of a two-item basket
- [PY-ENG-006](Tests-pytest#py-eng-006) weights in any unit give the same link
- [PY-ENG-007](Tests-pytest#py-eng-007) price indices on different bases give the same link
- [PY-ENG-008](Tests-pytest#py-eng-008) an item without an index is priced with its parent
- [PY-ENG-009](Tests-pytest#py-eng-009) an item with no index anywhere is left out and reported
- [PY-ENG-010](Tests-pytest#py-eng-010) the all-items index is never a fallback
- [PY-ENG-011](Tests-pytest#py-eng-011) chain-linking at December across a weight change
- [PY-ENG-012](Tests-pytest#py-eng-012) the chain stops where a December or a year's weights are missing
- [PY-ENG-013](Tests-pytest#py-eng-013) periods limit what is computed
- [PY-ENG-017](Tests-pytest#py-eng-017) each year links to its own file's December
- [PY-ENG-018](Tests-pytest#py-eng-018) the pricing map prices an item with another code
- [PY-ENG-019](Tests-pytest#py-eng-019) the pricing map's drop takes an item out and rescales
- [PY-ENG-020](Tests-pytest#py-eng-020) the chain stops at the last year asked for, even with weights and prices after it
- [PY-ENG-021](Tests-pytest#py-eng-021) a year whose link month wasn't computed ends the chain, with no error
- [PY-ENG-022](Tests-pytest#py-eng-022) a year missing from the prices by year ends the chain, with no error
- [PY-ENG-023](Tests-pytest#py-eng-023) the months after one that periods leave out are still computed
- [PY-ENG-024](Tests-pytest#py-eng-024) items after a dropped or unpriced one still count, and each fallback names its month
- [PY-ENG-025](Tests-pytest#py-eng-025) the fallback summary counts the months each fallback was used
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices
- [PY-ORIG-001](Tests-pytest#py-orig-001) the 2005-based file is put on the 2009 base
- [PY-ORIG-003](Tests-pytest#py-orig-003) old item numbers are never matched to subclasses
- [PY-ORIG-005](Tests-pytest#py-orig-005) the archived 2008-2010 original tables become three linked blocks in COICOP 2018
- [PY-PRICES-001](Tests-pytest#py-prices-001) each year keeps its own December and borrows one only when missing
- [PY-PRICES-003](Tests-pytest#py-prices-003) the price update is chained through each December
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-012](Tests-pytest#py-prices-012) HICP blocks keep an item only for years it fully prices
- [PY-PRICES-013](Tests-pytest#py-prices-013) a year's ratio is its December-to-December rise
- [PY-PRICES-014](Tests-pytest#py-prices-014) final weights are updated over one year only

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.engine.rates`

[docs](Code-engine#traceconomicsenginerates) · [src/traceconomics/engine/rates.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/engine/rates.py)

- `annual_rate` · tests: unit 17, integration 27
- `monthly_rate` · tests: unit 7, integration 7
- `annual_average` · tests: unit 19, integration 10
- `annual_average_rate` · tests: unit 9, integration 7
- `rebase` · tests: unit 15, integration 10

**Tests:** 26 lines with code: run by unit tests 17, by integration tests only 0, imported only 9, no test 0.

<details><summary>Test cases that run it: unit 25, integration 30</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-006](Tests-pytest#py-bench-006) Bruegel's method weights each category's year-on-year rate by its share
- [PY-BENCH-007](Tests-pytest#py-bench-007) V4 compares Bruegel's published series with ours, leaving out months built on provisional data
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-014](Tests-pytest#py-eng-014) annual and monthly rates
- [PY-ENG-015](Tests-pytest#py-eng-015) the annual average rate compares yearly averages
- [PY-ENG-016](Tests-pytest#py-eng-016) rebasing keeps every rate
- [PY-ENG-026](Tests-pytest#py-eng-026) rebasing on a year without all twelve months is refused, naming the year
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-M5-001](Tests-pytest#py-m5-001) rates checked against their own index: agreement, rounding, explained and unknown differences
- [PY-M5-002](Tests-pytest#py-m5-002) our rate from table 07 uses each year's own file, with the year before's for the year-ago month
- [PY-MCHK-003](Tests-pytest#py-mchk-003) V-prices measures, per year, how far the CPI's and the HICP's item rates are apart
- [PY-MCHK-004](Tests-pytest#py-mchk-004) V3 compares the official CPI with our two rungs year by year

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-006](Tests-pytest#py-siteexp-006) the official annual rate is computed from the levels in two years' files
- [PY-SITEEXP-007](Tests-pytest#py-siteexp-007) a disagreement with the official rate is reported, not hidden
- [PY-SITEEXP-008](Tests-pytest#py-siteexp-008) our rate and the published one keep their own months
- [PY-SITEEXP-009](Tests-pytest#py-siteexp-009) the official rate refuses a year without the one before
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## `traceconomics.engine.tree`

[docs](Code-engine#traceconomicsenginetree) · [src/traceconomics/engine/tree.py](https://github.com/agardelakos/traceconomics/blob/d000f83ea5eaf78688d44a4d43057743fd65e56c/src/traceconomics/engine/tree.py)

- `is_item` · tests: unit 40, integration 26
- `ancestors` · tests: unit 46, integration 26
- `leaves` · tests: unit 39, integration 26
- `at_level` · tests: unit 1, integration 7

**Tests:** 16 lines with code: run by unit tests 10, by integration tests only 0, imported only 6, no test 0.

<details><summary>Test cases that run it: unit 48, integration 26</summary>

Unit:

- [PY-BANDS-001](Tests-pytest#py-bands-001) the error bands equal the spread of series built one replicate at a time
- [PY-BANDS-002](Tests-pytest#py-bands-002) years without replicates get no band
- [PY-BANDS-003](Tests-pytest#py-bands-003) bands with same-year weights and tutoring left out match a plain loop
- [PY-BANDS-004](Tests-pytest#py-bands-004) the bands run archives a standard error for every rate of every series and of the gap
- [PY-BANDS-005](Tests-pytest#py-bands-005) index years fed by a survey published without its sampling design get no band
- [PY-BENCH-010](Tests-pytest#py-bench-010) V5 walks from Bruegel's published gap to our default, one setting at a time
- [PY-BENCH-012](Tests-pytest#py-bench-012) V5 stops with the year its rebuilt Bruegel chain has no full year for, rather than a type error
- [PY-COMBO-004](Tests-pytest#py-combo-004) series carry their options, and rule U ends with its surveys
- [PY-COMBO-005](Tests-pytest#py-combo-005) availability greys out what a rule can't cover
- [PY-COMBO-006](Tests-pytest#py-combo-006) a rest row with one cell is flagged low reliability
- [PY-COMBO-018](Tests-pytest#py-combo-018) an option whose source publishes later is greyed for the months it lacks
- [PY-CONTRIB-001](Tests-pytest#py-contrib-001) Ribe contributions add up to the annual rate every month
- [PY-ENG-001](Tests-pytest#py-eng-001) a code's ancestors stop at the division
- [PY-ENG-002](Tests-pytest#py-eng-002) the leaves are the finest codes with a weight
- [PY-ENG-003](Tests-pytest#py-eng-003) a negative weight is refused
- [PY-ENG-004](Tests-pytest#py-eng-004) weights at one level of the tree
- [PY-ENG-005](Tests-pytest#py-eng-005) one link of a two-item basket
- [PY-ENG-006](Tests-pytest#py-eng-006) weights in any unit give the same link
- [PY-ENG-007](Tests-pytest#py-eng-007) price indices on different bases give the same link
- [PY-ENG-008](Tests-pytest#py-eng-008) an item without an index is priced with its parent
- [PY-ENG-009](Tests-pytest#py-eng-009) an item with no index anywhere is left out and reported
- [PY-ENG-010](Tests-pytest#py-eng-010) the all-items index is never a fallback
- [PY-ENG-011](Tests-pytest#py-eng-011) chain-linking at December across a weight change
- [PY-ENG-012](Tests-pytest#py-eng-012) the chain stops where a December or a year's weights are missing
- [PY-ENG-013](Tests-pytest#py-eng-013) periods limit what is computed
- [PY-ENG-017](Tests-pytest#py-eng-017) each year links to its own file's December
- [PY-ENG-018](Tests-pytest#py-eng-018) the pricing map prices an item with another code
- [PY-ENG-019](Tests-pytest#py-eng-019) the pricing map's drop takes an item out and rescales
- [PY-ENG-020](Tests-pytest#py-eng-020) the chain stops at the last year asked for, even with weights and prices after it
- [PY-ENG-021](Tests-pytest#py-eng-021) a year whose link month wasn't computed ends the chain, with no error
- [PY-ENG-022](Tests-pytest#py-eng-022) a year missing from the prices by year ends the chain, with no error
- [PY-ENG-023](Tests-pytest#py-eng-023) the months after one that periods leave out are still computed
- [PY-ENG-024](Tests-pytest#py-eng-024) items after a dropped or unpriced one still count, and each fallback names its month
- [PY-ENG-025](Tests-pytest#py-eng-025) the fallback summary counts the months each fallback was used
- [PY-INDEX-001](Tests-pytest#py-index-001) a price rise in one item moves each group by its share
- [PY-INDEX-002](Tests-pytest#py-index-002) an item with no index anywhere fails the run
- [PY-INDEX-003](Tests-pytest#py-index-003) gap rows use the rates as shown
- [PY-INDEX-005](Tests-pytest#py-index-005) an income fifth's series is built without the 2010 survey, the 2009 survey price-updated in its place
- [PY-MCHK-001](Tests-pytest#py-mchk-001) V6 rebuilds Eurostat's euro-area contributions and names the largest difference
- [PY-MCHK-002](Tests-pytest#py-mchk-002) V6 refuses to run without Eurostat's archived contributions
- [PY-MCHK-005](Tests-pytest#py-mchk-005) the seam prices each group's 2010 basket with the original and the re-issued prices
- [PY-PRICES-003](Tests-pytest#py-prices-003) the price update is chained through each December
- [PY-PRICES-004](Tests-pytest#py-prices-004) which index prices each leaf
- [PY-PRICES-005](Tests-pytest#py-prices-005) weights drop and rescale after price-updating
- [PY-PRICES-006](Tests-pytest#py-prices-006) an item that can't be price-updated is refused
- [PY-PRICES-010](Tests-pytest#py-prices-010) a tutoring split of 1 leaves zero, not negative, weights
- [PY-PRICES-013](Tests-pytest#py-prices-013) a year's ratio is its December-to-December rise
- [PY-PRICES-014](Tests-pytest#py-prices-014) final weights are updated over one year only

Integration:

- [PY-CLI-027](Tests-pytest#py-cli-027) check v1 rebuilds Greece's HICP from the archived Eurostat files
- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-CLI-050](Tests-pytest#py-cli-050) check v1 fails when the store holds a month beyond the archived HICP file
- [PY-CLI-051](Tests-pytest#py-cli-051) check v1 reads the store's newest month and passes when it checked up to it
- [PY-COMBO-010](Tests-pytest#py-combo-010) every identity holds on outputs written by the real writer
- [PY-ELSTAT-006](Tests-pytest#py-elstat-006) V1-CPI on the 2025 and 2026 tables
- [PY-ELSTAT-007](Tests-pytest#py-elstat-007) V1-CPI reads the newest archived English table 07 of each year
- [PY-ELSTAT-008](Tests-pytest#py-elstat-008) the fixed-basket years before 2014 are reported apart from the strict check
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-JAN-001](Tests-pytest#py-jan-001) a correct year change passes the build's CPI check, January included
- [PY-JAN-002](Tests-pytest#py-jan-002) linking at the wrong month fails the build's CPI check from January on
- [PY-JAN-003](Tests-pytest#py-jan-003) keeping last year's basket in the new year fails the build's CPI check in January
- [PY-JAN-004](Tests-pytest#py-jan-004) keeping last year's basket fails the CPI check even when the index can't show it
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back
- [PY-VONE-001](Tests-pytest#py-vone-001) V1 at the finest detail rebuilds Greece's official HICP
- [PY-VONE-002](Tests-pytest#py-vone-002) V1 catches a broken engine
- [PY-VONE-003](Tests-pytest#py-vone-003) the comparison keeps every month it compared, consistent with its totals
- [PY-VONE-004](Tests-pytest#py-vone-004) the published HICP check counts the months that agree and labels the rest as rounding
- [PY-VONE-005](Tests-pytest#py-vone-005) V1 fails a year whose item weights repeat the year before's

</details>

## Mutation testing

**100.0%** of 269 changes to the engine's code killed by its tests (commit [`47261f9`](https://github.com/agardelakos/traceconomics/commit/47261f9c635cdd71ff7a6081179ac4013ff39db0)); none survived. Every change, every survivor and the score over time: [Mutation testing](Tests-Mutation).

> The engine's code has changed since this run: the result may no longer hold.
