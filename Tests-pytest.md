# pytest cases

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

| ID | Title | Last runs on main | Flakiness | Defects |
|---|---|---|---|---|
| [PY-ANALYT-001](#py-analyt-001) | the analytics export is off without a token | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-002](#py-analyt-002) | a first run with no bookmark stores yesterday only | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-003](#py-analyt-003) | a catch-up fetches the missing days in order | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-004](#py-analyt-004) | an empty day is stored once | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-005](#py-analyt-005) | a GraphQL error fails the export without moving the bookmark | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-006](#py-analyt-006) | a network error fails the export after one request, keeping the bookmark | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-007](#py-analyt-007) | a full page of rows fails the export as possibly truncated | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-008](#py-analyt-008) | the same rows in another order are not stored again | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-009](#py-analyt-009) | a sampled row marks the stored day as sampled | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-010](#py-analyt-010) | exporting one chosen day stores it | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-011](#py-analyt-011) | the downloads export is off without a zone id | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-012](#py-analyt-012) | downloads are stored in their own dataset with their own bookmark | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-013](#py-analyt-013) | a downloads row has request and byte counts, not page views | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-014](#py-analyt-014) | a downloads answer without the zone fails | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-015](#py-analyt-015) | exporting one day of downloads needs the zone id | ···✓✓✓✓ | too few runs |  |
| [PY-ANALYT-016](#py-analyt-016) | two empty days are stored apart | ······✓ | too few runs |  |
| [PY-ARCHIVE-001](#py-archive-001) | a file is stored, then the same bytes are unchanged | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-002](#py-archive-002) | a change is stored, and the index survives a reload | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-003](#py-archive-003) | a content hash ignores noise in the page | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-004](#py-archive-004) | two snapshots in the same second get their own folders | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-005](#py-archive-005) | dedupe "any" matches any earlier snapshot | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-006](#py-archive-006) | unsafe dataset names are rejected | ···✓✓✓✓ | too few runs |  |
| [PY-ARCHIVE-007](#py-archive-007) | listing what was stored since a time | ···✓✓✓✓ | too few runs |  |
| [PY-BACKFILL-001](#py-backfill-001) | a source URL names its archive dataset | ···✓✓✓✓ | too few runs |  |
| [PY-BACKFILL-002](#py-backfill-002) | seeding copies only files whose checksum matches the manifest | ···✓✓✓✓ | too few runs |  |
| [PY-BACKFILL-003](#py-backfill-003) | seeding reads SHA256SUMS and takes the date from the folder name | ···✓✓✓✓ | too few runs |  |
| [PY-BACKFILL-004](#py-backfill-004) | a hand-downloaded file is imported as a manual snapshot | ···✓✓✓✓ | too few runs |  |
| [PY-BANDS-001](#py-bands-001) | the error bands equal the spread of series built one replicate at a time | ···✓✓✓✓ | too few runs |  |
| [PY-BANDS-002](#py-bands-002) | years without replicates get no band | ···✓✓✓✓ | too few runs |  |
| [PY-BANDS-003](#py-bands-003) | bands with same-year weights and tutoring left out match a plain loop | ···✓✓✓✓ | too few runs |  |
| [PY-BENCH-001](#py-bench-001) | KEPE's timing uses the same year's survey, then the one two years before | ···✓✓✓✓ | too few runs |  |
| [PY-BENCH-002](#py-bench-002) | baskets are cut to one level of the tree | ···✓✓✓✓ | too few runs |  |
| [PY-BENCH-003](#py-bench-003) | KEPE's published figures are on file | ···✓✓✓✓ | too few runs |  |
| [PY-BIBEXP-001](#py-bibexp-001) | fields are read through nested braces with LaTeX markup removed | ···✓✓✓✓ | too few runs |  |
| [PY-BIBEXP-002](#py-bibexp-002) | the project's bibliography parses completely | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-001](#py-boot-001) | replicate factors keep each stratum whole and are reproducible | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-002](#py-boot-002) | the bootstrap agrees with the linearised variance of a share | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-003](#py-boot-003) | errors cover every published share and flag high relative errors | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-004](#py-boot-004) | without areas there are no errors | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-005](#py-boot-005) | the design refuses a single-area stratum and an area in two strata | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-006](#py-boot-006) | the CV check passes on our own values | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-007](#py-boot-007) | income-limit errors are reproducible and shrink with more areas | ···✓✓✓✓ | too few runs |  |
| [PY-BOOT-008](#py-boot-008) | without strata the region stands in | ······✓ | too few runs |  |
| [PY-BOOT-009](#py-boot-009) | the CV check fails far from our values | ······✓ | too few runs |  |
| [PY-BOOT-010](#py-boot-010) | without areas, the income limits have no standard errors | ······✓ | too few runs |  |
| [PY-CAT-001](#py-cat-001) | a docstring's case is read into its ID, title, steps and notes | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-002](#py-cat-002) | a docstring that breaks the convention is reported | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-003](#py-cat-003) | a case is read from Playwright annotations and from Vitest meta | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-004](#py-cat-004) | issue numbers are read from a reason | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-005](#py-cat-005) | a real pytest collection reads an outline and a test with no case | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-006](#py-cat-006) | tests generated by a loop in a Playwright listing become one outline | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-007](#py-cat-007) | a copied ID is a duplicate, not an outline | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-008](#py-cat-008) | a missing ID warns, and is an error only in strict files | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-009](#py-cat-009) | the rules that are always errors | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-010](#py-cat-010) | a case without a Then step is reported in a strict file | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-011](#py-cat-011) | browser cases mapped to one shared case pass | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-012](#py-cat-012) | a run record gives each test result to its case | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-013](#py-cat-013) | the microdata job counts as its own suite but feeds pytest cases | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-014](#py-cat-014) | the history keeps the newest runs and never forgets an obsolete ID | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-015](#py-cat-015) | the worse result of an example stands | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-016](#py-cat-016) | Playwright describe titles keep examples apart | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-017](#py-cat-017) | the catalog never loses IDs to an incomplete run | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-018](#py-cat-018) | a run record with an unknown trigger is refused | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-019](#py-cat-019) | a case's flakiness is its share of result changes | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-020](#py-cat-020) | the generated wiki pages replace the old ones and leave hand-written pages alone | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-021](#py-cat-021) | the validator runs from the command line and fails on an error | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-022](#py-cat-022) | release test runs are pulled from the bucket, checked and stored once | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-023](#py-cat-023) | a release run's meta file is checked | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-024](#py-cat-024) | bad objects never stop the pull | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-025](#py-cat-025) | runs pruned from the history are not fetched again | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-026](#py-cat-026) | an outline over pages takes the title given with its case | ···✓✓✓✓ | too few runs |  |
| [PY-CAT-027](#py-cat-027) | unmapped browser cases are a warning, then an error once the mapping must be complete | ······✓ | too few runs |  |
| [PY-CAT-028](#py-cat-028) | a mapping under the wrong suite, or naming an unknown case, is an error | ······✓ | too few runs |  |
| [PY-CAT-029](#py-cat-029) | a shared case in one suite only needs a reason | ······✓ | too few runs |  |
| [PY-CAT-030](#py-cat-030) | a removed test's ID becomes obsolete, and a revert takes it off the list | ······✓ | too few runs |  |
| [PY-CAT-031](#py-cat-031) | an unreachable bucket is one problem, not a crash | ······✓ | too few runs |  |
| [PY-CAT-032](#py-cat-032) | a repeated next-page token ends the listing | ······✓ | too few runs |  |
| [PY-COMBO-001](#py-combo-001) | 48 settings, with the default first | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-002](#py-combo-002) | quality flags follow the price source | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-003](#py-combo-003) | small cells are published only inside a rest row | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-004](#py-combo-004) | series carry their options, and rule U ends with its surveys | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-005](#py-combo-005) | availability greys out what a rule can't cover | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-006](#py-combo-006) | a rest row with one cell is flagged low reliability | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-007](#py-combo-007) | the code fingerprint ignores line endings | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-008](#py-combo-008) | the published metadata has LF line endings | ···✓✓✓✓ | too few runs |  |
| [PY-COMBO-009](#py-combo-009) | Parquet is written with one thread | ···✓✓✓✓ | too few runs |  |
| [PY-CONTRIB-001](#py-contrib-001) | Ribe contributions add up to the annual rate every month | ···✓✓✓✓ | too few runs |  |
| [PY-COV-001](#py-cov-001) | each badge's parts add up to its total, which is rounded down | ·····✓✓ | too few runs |  |
| [PY-COV-002](#py-cov-002) | a split with nothing to count, nothing covered or everything covered | ·····✓✓ | too few runs |  |
| [PY-COV-003](#py-cov-003) | a line run by several layers counts once, for the lowest | ·····✓✓ | too few runs |  |
| [PY-COV-004](#py-cov-004) | the back-end split is read from coverage.py's contexts | ·····✓✓ | too few runs |  |
| [PY-COV-005](#py-cov-005) | a covered line without a layer, or run by a repository test, is a problem | ·····✓✓ | too few runs |  |
| [PY-COV-006](#py-cov-006) | a badge shows its total and each layer's part, self-contained | ·····✓✓ | too few runs |  |
| [PY-COV-007](#py-cov-007) | a test file that names no layer stops the run before any test | ·····✓✓ | too few runs |  |
| [PY-COV-008](#py-cov-008) | coverage records the layer of the test that ran each line | ·····✓✓ | too few runs |  |
| [PY-COV-009](#py-cov-009) | the back-end total is coloured with the site's bounds | ·····✓✓ | too few runs |  |
| [PY-COV-010](#py-cov-010) | with --strict, a back-end total below the ratchet fails the run | ·····✓✓ | too few runs |  |
| [PY-CPIHIST-001](#py-cpihist-001) | the years argument takes ranges and single years | ···✓✓✓✓ | too few runs |  |
| [PY-CPIHIST-002](#py-cpihist-002) | the year's table 07 is found on the archived month page | ···✓✓✓✓ | too few runs |  |
| [PY-CPIHIST-003](#py-cpihist-003) | the table 07 check accepts the right year and flags a wrong one | ···✓✓✓✓ | too few runs |  |
| [PY-CPIHIST-004](#py-cpihist-004) | a past year's page and table are fetched in both languages, once | ···✓✓✓✓ | too few runs |  |
| [PY-CPIHIST-005](#py-cpihist-005) | a year without table 07 is a failure | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-001](#py-elstat-001) | the 2025 English .xls table 07 | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-002](#py-elstat-002) | the 2026 English .xlsx table 07 for part of a year | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-003](#py-elstat-003) | the 2011 Greek .xls table 07 without a link month | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-004](#py-elstat-004) | the table as long rows | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-005](#py-elstat-005) | a file that isn't Excel is refused | ···✓✓✓✓ | too few runs |  |
| [PY-ELSTAT-006](#py-elstat-006) | V1-CPI on the 2025 and 2026 tables | ···✓✓✓✓ | too few runs |  |
| [PY-ENG-001](#py-eng-001) | a code's ancestors stop at the division | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-002](#py-eng-002) | the leaves are the finest codes with a weight | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-003](#py-eng-003) | a negative weight is refused | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-004](#py-eng-004) | weights at one level of the tree | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-005](#py-eng-005) | one link of a two-item basket | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-006](#py-eng-006) | weights in any unit give the same link | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-007](#py-eng-007) | price indices on different bases give the same link | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-008](#py-eng-008) | an item without an index is priced with its parent | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-009](#py-eng-009) | an item with no index anywhere is left out and reported | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-010](#py-eng-010) | the all-items index is never a fallback | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-011](#py-eng-011) | chain-linking at December across a weight change | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-012](#py-eng-012) | the chain stops where a December or a year's weights are missing | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-013](#py-eng-013) | periods limit what is computed | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-014](#py-eng-014) | annual and monthly rates | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-015](#py-eng-015) | the annual average rate compares yearly averages | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-016](#py-eng-016) | rebasing keeps every rate | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-017](#py-eng-017) | each year links to its own file's December | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-018](#py-eng-018) | the pricing map prices an item with another code | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-ENG-019](#py-eng-019) | the pricing map's drop takes an item out and rescales | ✓✓✓✓✓✓✓ | 0% |  |
| [PY-EUROSTAT-001](#py-eurostat-001) | every Eurostat TSV dataset's fixture parses | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-002](#py-eurostat-002) | the EU-SILC income limits parse with their units | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-003](#py-eurostat-003) | values are kept as published | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-004](#py-eurostat-004) | the item weights parse | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-005](#py-eurostat-005) | a flagged empty cell is kept without a value | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-006](#py-eurostat-006) | the release dimension is read | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-007](#py-eurostat-007) | a file with the wrong dimensions is refused | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-008](#py-eurostat-008) | surprises in a file are refused | ···✓✓✓✓ | too few runs |  |
| [PY-EUROSTAT-009](#py-eurostat-009) | an unexpected period column is refused | ···✓✓✓✓ | too few runs |  |
| [PY-EXPORT-001](#py-export-001) | the first series is exported from the store with its metadata | ···✓✓✓✓ | too few runs |  |
| [PY-FIXT-001](#py-fixt-001) | the untouched fixtures match their listed hashes | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-001](#py-groups-001) | household size on the modified OECD scale | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-002](#py-groups-002) | each quintile holds a fifth of the weight | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-003](#py-groups-003) | ties are broken by household id and a straddler goes where its middle is | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-004](#py-groups-004) | a household with no value or no weight gets no quintile | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-005](#py-groups-005) | tenure is renter first, then owner, then housed free | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-006](#py-groups-006) | a household that can't be placed is left out of that grouping only | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-007](#py-groups-007) | the leaves are the finest spending codes | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-008](#py-groups-008) | spending shares are plutocratic and add up | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-009](#py-groups-009) | shares per group count the households that report spending | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-010](#py-groups-010) | reliability tiers by the number of reporting households | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-011](#py-groups-011) | income bands include their top, after rounding to the euro | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-012](#py-groups-012) | households are placed in size bands | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-013](#py-groups-013) | a band whose household count differs fails | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-014](#py-groups-014) | the uncovered share counts absent items whole and cut items in part | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-015](#py-groups-015) | shares leave a household that can't be placed out of that grouping only | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-016](#py-groups-016) | the quintile matrix matches quintiles taken one column at a time | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-017](#py-groups-017) | purchases leave out own production; imputed rent comes from all modes | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-018](#py-groups-018) | deciles hold equal parts, in order | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-019](#py-groups-019) | income limits are midpoints between neighbouring households | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-020](#py-groups-020) | cut points skip households without weight and follow each column | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-021](#py-groups-021) | cut points ignore missing values and mark an empty part | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-022](#py-groups-022) | the limits table rounds the midpoints to the euro | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-023](#py-groups-023) | household types follow Eurostat's dependent-child rule | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-024](#py-groups-024) | household types are a grouping, and households without persons are left out | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-025](#py-groups-025) | the types table compares with ELSTAT's type | ···✓✓✓✓ | too few runs |  |
| [PY-GROUPS-026](#py-groups-026) | a wrong band figure fails that band only | ······✓ | too few runs |  |
| [PY-GROUPS-027](#py-groups-027) | ranking households instead of persons | ······✓ | too few runs |  |
| [PY-GROUPS-028](#py-groups-028) | the types table stops when far from ELSTAT's type | ······✓ | too few runs |  |
| [PY-GROUPS-029](#py-groups-029) | in 2023, ELSTAT's type is marked unusable, not compared | ······✓ | too few runs |  |
| [PY-HBEAT-001](#py-hbeat-001) | the heartbeat sends counts, not details | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-002](#py-hbeat-002) | the heartbeat is off without an address | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-003](#py-hbeat-003) | the backup sends the archive, never microdata, and only what changed | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-004](#py-hbeat-004) | the backup's guard refuses microdata even if the filter misses it | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-005](#py-hbeat-005) | the Linux timer runs the job daily at 13:00 Athens time inside the pinned image | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-006](#py-hbeat-006) | the watchdog's verdict on a heartbeat | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-007](#py-hbeat-007) | the VM's shell command runs the same container as the timer | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-008](#py-hbeat-008) | the units and the shell command run the configured image, else the pinned one | ···✓✓✓✓ | too few runs |  |
| [PY-HBEAT-009](#py-hbeat-009) | a heartbeat that can't be sent is reported as failed | ······✓ | too few runs |  |
| [PY-HBS-001](#py-hbs-001) | HBS table 1.03 in the old layout (2018) | ···✓✓✓✓ | too few runs |  |
| [PY-HBS-002](#py-hbs-002) | HBS table 1.03 in the new layout (2024) | ···✓✓✓✓ | too few runs |  |
| [PY-HBS-003](#py-hbs-003) | the year asked for must match the table's own year | ···✓✓✓✓ | too few runs |  |
| [PY-HBS-004](#py-hbs-004) | the V2 comparison excuses what a known missing item explains | ···✓✓✓✓ | too few runs |  |
| [PY-HBS-005](#py-hbs-005) | the V2 comparison excuses a missing item only in the years it is listed for | ······✓ | too few runs |  |
| [PY-INDEX-001](#py-index-001) | a price rise in one item moves each group by its share | ···✓✓✓✓ | too few runs |  |
| [PY-INDEX-002](#py-index-002) | an item with no index anywhere fails the run | ···✓✓✓✓ | too few runs |  |
| [PY-INDEX-003](#py-index-003) | gap rows use the rates as shown | ···✓✓✓✓ | too few runs |  |
| [PY-INDEX-004](#py-index-004) | values resting on ELSTAT's original tables are flagged | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-001](#py-job-001) | the first run is always due | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-002](#py-job-002) | on a release day the run is due only from the run time | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-003](#py-job-003) | a missed release day is caught up and reported as missed | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-004](#py-job-004) | no run is due without a release since the last good run | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-005](#py-job-005) | extra release dates in the configuration make a run due | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-006](#py-job-006) | a full run stores the sources, and a second run stores nothing new | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-007](#py-job-007) | changed reuse terms raise an alert | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-008](#py-job-008) | a new year in ELSTAT's microdata catalogue is reported | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-009](#py-job-009) | a run with failures doesn't count as a good run | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-010](#py-job-010) | a dry run plans but fetches and stores nothing | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-011](#py-job-011) | a morning run doesn't cover that day's release | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-012](#py-job-012) | marking the backup done leaves nothing stored since the mark | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-013](#py-job-013) | the heartbeat, backup and release build follow a run with new data | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-014](#py-job-014) | release builds are off by default | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-015](#py-job-015) | a day with no run due still exports visit counts and backs them up | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-016](#py-job-016) | a lost analytics bookmark is rebuilt from the archive | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-017](#py-job-017) | a failing analytics export alerts only when days are running out | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-018](#py-job-018) | each analytics feed has its own bookmark and alert | ···✓✓✓✓ | too few runs |  |
| [PY-JOB-019](#py-job-019) | a run with nothing new has no release and no backup | ······✓ | too few runs |  |
| [PY-JOB-020](#py-job-020) | a day with no run due still sends its heartbeat | ······✓ | too few runs |  |
| [PY-LABELS-001](#py-labels-001) | a label loses its notation and keeps its kind | ···✓✓✓✓ | too few runs |  |
| [PY-LABELS-002](#py-labels-002) | EU vocabulary names come first, and ELSTAT capitals take the single child's name | ···✓✓✓✓ | too few runs |  |
| [PY-LABELS-003](#py-labels-003) | a name only in capitals, or a missing name, stops the export | ···✓✓✓✓ | too few runs |  |
| [PY-LOCAL-001](#py-local-001) | ELSTAT microdata files are local-only | ···✓✓✓✓ | too few runs |  |
| [PY-LOCAL-002](#py-local-002) | public files are not local-only | ···✓✓✓✓ | too few runs |  |
| [PY-LOCAL-003](#py-local-003) | a new microdata name is still caught | ···✓✓✓✓ | too few runs |  |
| [PY-LOCAL-004](#py-local-004) | the check refuses a list that includes microdata | ···✓✓✓✓ | too few runs |  |
| [PY-LOCK-001](#py-lock-001) | the hashed lock files match pyproject.toml's pins | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-001](#py-map-001) | RAS fits both row and column totals where the links allow | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-002](#py-map-002) | RAS with conflicting totals keeps the rows exact and reports the misfit | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-003](#py-map-003) | RAS ignores rows and columns without weight | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-004](#py-map-004) | a lone subclass takes its published parent's weight | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-005](#py-map-005) | the COICOP 2018 table records each link's method and share | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-006](#py-map-006) | the bridge from the older code lists | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-007](#py-map-007) | moving a survey to COICOP 2018 keeps each household's total and adds parents | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-008](#py-map-008) | a code with no mapping is refused | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-009](#py-map-009) | the package's mapping tables add up and chain | ···✓✓✓✓ | too few runs |  |
| [PY-MAP-010](#py-map-010) | exposure counts only what a split decided | ···✓✓✓✓ | too few runs |  |
| [PY-MIGRATE-001](#py-migrate-001) | a dry run changes nothing | ···✓✓✓✓ | too few runs |  |
| [PY-MIGRATE-002](#py-migrate-002) | the migration moves the folders, writes the config and copies the password | ···✓✓✓✓ | too few runs |  |
| [PY-MIGRATE-003](#py-migrate-003) | a target folder that already exists is a problem, not a merge | ···✓✓✓✓ | too few runs |  |
| [PY-NOTIFY-001](#py-notify-001) | without email settings a report goes to the outbox | ···✓✓✓✓ | too few runs |  |
| [PY-NOTIFY-002](#py-notify-002) | the Windows scheduled task runs the archive job daily at 13:00, and catches up | ···✓✓✓✓ | too few runs |  |
| [PY-NOTIFY-003](#py-notify-003) | the example configuration parses | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-001](#py-obs-001) | a first load, then a revision and a withdrawal | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-002](#py-obs-002) | observations carry their publication time, its quality and their status | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-003](#py-obs-003) | an incremental store equals a full rebuild | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-004](#py-obs-004) | two files feed one dataset without withdrawing each other | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-005](#py-obs-005) | table 05 is read from the English file only | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-006](#py-obs-006) | an older snapshot arriving late rebuilds the dataset | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-007](#py-obs-007) | a parser change rebuilds the dataset | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-008](#py-obs-008) | a store part without a loaded record is dropped | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-009](#py-obs-009) | as-of rows come in a fixed order | ···✓✓✓✓ | too few runs |  |
| [PY-OBS-010](#py-obs-010) | label files come only from the datasets the store reads | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-001](#py-oetlocal-001) | a weights table becomes one row per value, keeping its text | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-002](#py-oetlocal-002) | files from before the spending dimension read as all modes | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-003](#py-oetlocal-003) | duplicate rows and missing columns are refused | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-004](#py-oetlocal-004) | archived weights and groups tables reach the store | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-005](#py-oetlocal-005) | the CSV writes small counts as text and is repeatable | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-006](#py-oetlocal-006) | a bands file has many periods per series | ···✓✓✓✓ | too few runs |  |
| [PY-OETLOCAL-007](#py-oetlocal-007) | an income limits file is read per fifth | ···✓✓✓✓ | too few runs |  |
| [PY-ORIG-001](#py-orig-001) | the 2005-based file is put on the 2009 base | ···✓✓✓✓ | too few runs |  |
| [PY-ORIG-002](#py-orig-002) | a subclass takes its class's row, else its group's, else its division's | ···✓✓✓✓ | too few runs |  |
| [PY-ORIG-003](#py-orig-003) | old item numbers are never matched to subclasses | ···✓✓✓✓ | too few runs |  |
| [PY-ORIG-004](#py-orig-004) | needing December 2009, a subclass takes only a row that has it | ······✓ | too few runs |  |
| [PY-PARSE-001](#py-parse-001) | document links on ELSTAT's CPI page | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-002](#py-parse-002) | release dates on ELSTAT's calendar | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-003](#py-parse-003) | rows of ELSTAT's microdata catalogue | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-004](#py-parse-004) | a Eurostat dataflow's last update time | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-005](#py-parse-005) | release dates on Eurostat's calendar | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-006](#py-parse-006) | a Eurostat bulk download URL | ···✓✓✓✓ | too few runs |  |
| [PY-PARSE-007](#py-parse-007) | visible text skips scripts and the title | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-001](#py-prices-001) | each year keeps its own December and borrows one only when missing | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-002](#py-prices-002) | two table 07 files for one year are refused | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-003](#py-prices-003) | the price update is chained through each December | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-004](#py-prices-004) | which index prices each leaf | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-005](#py-prices-005) | weights drop and rescale after price-updating | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-006](#py-prices-006) | an item that can't be price-updated is refused | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-007](#py-prices-007) | imputed rent is priced with actual rents even when its cell is small | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-008](#py-prices-008) | tutoring's fraction and exclusion with a COICOP 2018 survey | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-009](#py-prices-009) | tutoring exclusion with an older survey uses the group's split | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-010](#py-prices-010) | a tutoring split of 1 leaves zero, not negative, weights | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-011](#py-prices-011) | tutoring is left out only from 2026 | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-012](#py-prices-012) | HICP blocks keep an item only for years it fully prices | ···✓✓✓✓ | too few runs |  |
| [PY-PRICES-013](#py-prices-013) | a year's ratio is its December-to-December rise | ······✓ | too few runs |  |
| [PY-PRICES-014](#py-prices-014) | final weights are updated over one year only | ······✓ | too few runs |  |
| [PY-PRICES-015](#py-prices-015) | a small tutoring split is covered by tutoring's own leaf alone | ······✓ | too few runs |  |
| [PY-PRICES-016](#py-prices-016) | leaving tutoring out of an older survey needs its split | ······✓ | too few runs |  |
| [PY-PUF-001](#py-puf-001) | every era's PUF layout reads the same | ···✓✓✓✓ | too few runs |  |
| [PY-PUF-002](#py-puf-002) | a total that isn't purchases plus non-monetary spending is refused | ···✓✓✓✓ | too few runs |  |
| [PY-PUF-003](#py-puf-003) | a person without a household is refused | ···✓✓✓✓ | too few runs |  |
| [PY-PUF-004](#py-puf-004) | a year not in the archive says how to add it | ···✓✓✓✓ | too few runs |  |
| [PY-PUF-005](#py-puf-005) | an activity code unknown to that year is refused | ···✓✓✓✓ | too few runs |  |
| [PY-REFS-001](#py-refs-001) | the bibliography's keys are many and tidy | ···✓✓✓✓ | too few runs |  |
| [PY-REFS-002](#py-refs-002) | every entry has a title, an author and a way to find it | ···✓✓✓✓ | too few runs |  |
| [PY-REFS-003](#py-refs-003) | the braces balance | ···✓✓✓✓ | too few runs |  |
| [PY-REFS-004](#py-refs-004) | missing citation keys are reported | ···✓✓✓✓ | too few runs |  |
| [PY-REL-001](#py-rel-001) | a good release build keeps its files and reports the preview | ···✓✓✓✓ | too few runs |  |
| [PY-REL-002](#py-rel-002) | a failed step stops the release build and raises an alert | ···✓✓✓✓ | too few runs |  |
| [PY-REL-003](#py-rel-003) | the upload is a preview version named from the configuration | ···✓✓✓✓ | too few runs |  |
| [PY-REL-004](#py-rel-004) | release builds turn on the visit-count beacon | ···✓✓✓✓ | too few runs |  |
| [PY-REL-005](#py-rel-005) | a failed build can't be promoted | ···✓✓✓✓ | too few runs |  |
| [PY-REL-006](#py-rel-006) | pruning keeps the newest builds and the promoted one | ···✓✓✓✓ | too few runs |  |
| [PY-REL-007](#py-rel-007) | the changes since the last release are counted | ···✓✓✓✓ | too few runs |  |
| [PY-REL-008](#py-rel-008) | only newly stored files that feed the store trigger a release | ···✓✓✓✓ | too few runs |  |
| [PY-REL-009](#py-rel-009) | a promote to production deploys the build and checks it on the public address | ···✓✓✓✓ | too few runs |  |
| [PY-REL-010](#py-rel-010) | a promote to an unknown target is refused | ···✓✓✓✓ | too few runs |  |
| [PY-REL-011](#py-rel-011) | staging and production serve their own builds | ···✓✓✓✓ | too few runs |  |
| [PY-REL-012](#py-rel-012) | a promote record from before targets reads as staging | ···✓✓✓✓ | too few runs |  |
| [PY-REL-013](#py-rel-013) | the browser tests run before the upload and again on the preview | ···✓✓✓✓ | too few runs |  |
| [PY-REL-014](#py-rel-014) | a build held back by its browser tests publishes nothing and keeps its files | ···✓✓✓✓ | too few runs |  |
| [PY-REL-015](#py-rel-015) | a retest runs the remaining steps on the build's own files | ···✓✓✓✓ | too few runs |  |
| [PY-REL-016](#py-rel-016) | a retest after the upload tests the version already uploaded | ···✓✓✓✓ | too few runs |  |
| [PY-REL-017](#py-rel-017) | a retest refuses what a retest can't fix | ···✓✓✓✓ | too few runs |  |
| [PY-REL-018](#py-rel-018) | a promote is confirmed when the target serves the build | ···✓✓✓✓ | too few runs |  |
| [PY-REL-019](#py-rel-019) | a promote to production needs the public address | ···✓✓✓✓ | too few runs |  |
| [PY-REL-020](#py-rel-020) | the public address is read from the configuration without a trailing slash | ···✓✓✓✓ | too few runs |  |
| [PY-REL-021](#py-rel-021) | the failing browser tests are named from their results file | ···✓✓✓✓ | too few runs |  |
| [PY-REL-022](#py-rel-022) | a browser-test failure email names the tests and the report | ···✓✓✓✓ | too few runs |  |
| [PY-REL-023](#py-rel-023) | a promoted good build uploads its own files and becomes the baseline | ······✓ | too few runs |  |
| [PY-REL-024](#py-rel-024) | a promote is refused while the target serves another build | ······✓ | too few runs |  |
| [PY-SCHED-001](#py-sched-001) | final weights where the year before is held, else the newest out in January | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-002](#py-sched-002) | with no survey out in time, the schedule is empty | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-003](#py-sched-003) | the package's release dates load | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-004](#py-sched-004) | rule F's fixed lag starts at the first held survey and never revises | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-005](#py-sched-005) | rule F's 2026 equals rule N's first estimate on the package's dates | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-006](#py-sched-006) | rule U uses the same year and stops at the newest survey | ···✓✓✓✓ | too few runs |  |
| [PY-SCHED-007](#py-sched-007) | a missing survey ends rule F rather than skipping a year | ···✓✓✓✓ | too few runs |  |
| [PY-SITEDATA-001](#py-sitedata-001) | every setting gets its files, and the shared ones are there | ···✓✓✓✓ | too few runs |  |
| [PY-SITEDATA-002](#py-sitedata-002) | the country card's two rates are for the same month and agree | ···✓✓✓✓ | too few runs |  |
| [PY-SITEDATA-003](#py-sitedata-003) | the made-up baskets take the special paths | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-001](#py-siteexp-001) | the calculator file rebuilds every preset exactly | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-002](#py-siteexp-002) | calculator weights are summed under the index that prices them | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-003](#py-siteexp-003) | the calculator refuses inputs that don't rebuild the series | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-004](#py-siteexp-004) | a setting's series file holds the published values on one month axis | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-005](#py-siteexp-005) | downloads add a CSV of every table only for the default setting | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-006](#py-siteexp-006) | the official annual rate is computed from the levels in two years' files | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-007](#py-siteexp-007) | a disagreement with the official rate is reported, not hidden | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-008](#py-siteexp-008) | our rate and the published one keep their own months | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-009](#py-siteexp-009) | the official rate refuses a year without the one before | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-010](#py-siteexp-010) | one EUR/PPS factor for the year, least bent by rounding | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-011](#py-siteexp-011) | the income limits file names the missing Eurostat dataset | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-012](#py-siteexp-012) | the PPS factor refuses limits that don't share one | ···✓✓✓✓ | too few runs |  |
| [PY-SITEEXP-013](#py-siteexp-013) | a weights timing "U" series file ends with its surveys | ······✓ | too few runs |  |
| [PY-TFIVE-001](#py-tfive-001) | the real table 05 for September 2026 | ···✓✓✓✓ | too few runs |  |
| [PY-TFIVE-002](#py-tfive-002) | the published rate is its own index ratio except in eight months | ···✓✓✓✓ | too few runs |  |
| [PY-TFIVE-003](#py-tfive-003) | a made-up file in table 05's layout parses | ···✓✓✓✓ | too few runs |  |
| [PY-TFIVE-004](#py-tfive-004) | a changed layout is refused | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-001](#py-tres-001) | the build's commit is read from git's own files | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-002](#py-tres-002) | a worktree checkout is followed to its repository | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-003](#py-tres-003) | a browser step sends its results first and its meta file last | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-004](#py-tres-004) | a promote check sends its meta file alone | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-005](#py-tres-005) | sending is off without a link | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-006](#py-tres-006) | a release build and its promote send every browser step | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-007](#py-tres-007) | a failed browser step is sent too, and a failed upload is only reported | ···✓✓✓✓ | too few runs |  |
| [PY-TRES-008](#py-tres-008) | a folder with no repository has no commit | ······✓ | too few runs |  |
| [PY-TRES-009](#py-tres-009) | a failed send is returned, not raised, and never repeats the link's secret | ······✓ | too few runs |  |
| [PY-VONE-001](#py-vone-001) | V1 at the finest detail rebuilds Greece's official HICP | ···✓✓✓✓ | too few runs |  |
| [PY-VONE-002](#py-vone-002) | V1 catches a broken engine | ···✓✓✓✓ | too few runs |  |
| [PY-WIKI-001](#py-wiki-001) | the wiki has its home page and sidebar | ···✓✓✓✓ | too few runs |  |
| [PY-WIKI-002](#py-wiki-002) | every path a wiki page names exists in the repository | ···✓✓✓✓ | too few runs |  |
| [PY-WIKI-003](#py-wiki-003) | every link to another wiki page has a page behind it | ···✓✓✓✓ | too few runs |  |

## ANALYT

### PY-ANALYT-001

**the analytics export is off without a token** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L88) · tags: integration

- **Given** no analytics token or account id in the environment, and none passed
- **When** the visits export runs
- **Then** the result is "off"
- **And** the archive holds no dataset

### PY-ANALYT-002

**a first run with no bookmark stores yesterday only** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L112) · tags: integration

- **Given** an empty job state and an API that returns one row
- **When** the visits export runs today
- **Then** the result is ok, for yesterday alone, with one file stored
- **And** the archive holds one snapshot of cloudflare/web-analytics
- **And** exactly one request went to Cloudflare's GraphQL address with the token as a bearer token
- **And** it asked for yesterday, the given account and both of the site's host names

### PY-ANALYT-003

**a catch-up fetches the missing days in order** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L155) · tags: integration

- **Given** a bookmark three days ago
- **When** the visits export runs today
- **Then** the result is ok for the two days since the bookmark, oldest first, with two files stored
- **And** the bookmark moves to yesterday
- **And** the requests asked for those two days in that order

### PY-ANALYT-004

**an empty day is stored once** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L189) · tags: integration

- **Given** an API that returns no rows
- **When** the visits export runs today with no bookmark
- **And** it runs again into the same archive with no bookmark and the same empty answer
- **Then** the first run stores one file, for yesterday
- **And** the second run stores nothing new

### PY-ANALYT-005

**a GraphQL error fails the export without moving the bookmark** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L240) · tags: integration

- **Given** an API whose answer carries a GraphQL error
- **When** the visits export runs today with no bookmark
- **Then** the result is "failed" and the error names yesterday's date
- **And** no bookmark is set
- **And** the archive holds no dataset

### PY-ANALYT-006

**a network error fails the export after one request, keeping the bookmark** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L271) · tags: integration

- **Given** a bookmark three days before today, and an API that cannot be reached
- **When** the visits export runs today
- **Then** the result is "failed"
- **And** exactly one request was tried
- **And** the bookmark is where it was
- **And** the archive holds no dataset

### PY-ANALYT-007

**a full page of rows fails the export as possibly truncated** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L305) · tags: integration

- **Given** an API that returns exactly a page's limit of rows
- **When** the visits export runs today
- **Then** the result is "failed"
- **And** the error says "possibly truncated"

### PY-ANALYT-008

**the same rows in another order are not stored again** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L332) · tags: integration

- **Given** a day's rows already stored
- **When** the visits export runs again and the API returns the same rows in another order
- **Then** the result is ok with nothing stored

### PY-ANALYT-009

**a sampled row marks the stored day as sampled** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L364) · tags: integration

- **Given** an API that returns one unsampled row and one with a sample interval of 10
- **When** the visits export runs today
- **Then** one file is stored
- **And** its manifest says sampled is true

### PY-ANALYT-010

**exporting one chosen day stores it** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L394) · tags: integration

- **Given** an API that returns one row
- **When** yesterday alone is exported
- **Then** the result is ok, with one row and status "stored"
- **And** the request asked for yesterday
- **And** the archive holds the visits dataset

### PY-ANALYT-011

**the downloads export is off without a zone id** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L452) · tags: integration

- **Given** a token and an account id but no zone id in the environment or passed
- **When** the downloads export runs
- **Then** the result is "off"

### PY-ANALYT-012

**downloads are stored in their own dataset with their own bookmark** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L466) · tags: integration

- **Given** a visits bookmark a week ago, no downloads bookmark, and a zone answer with two data-file rows (one from a bot, one not)
- **When** the downloads export runs today
- **Then** the result is ok for yesterday with one file stored
- **And** the downloads bookmark is set to yesterday while the visits bookmark is untouched
- **And** the archive holds only cloudflare/downloads
- **And** the request asked for the zone, yesterday and both host names
- **And** its query reads the zone's request groups for paths under /downloads/
- **And** it asks for no IP address and no full user-agent string
- **And** the stored rows keep their request counts (1 and 3), byte counts and bot categories (none and "AI Crawler")

### PY-ANALYT-013

**a downloads row has request and byte counts, not page views** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L500) · tags: unit

- **Given** a zone answer with one row of 5 requests, 100 bytes and a sample interval of 2
- **When** the day is fetched for the downloads feed
- **Then** there is one row with 5 requests, 100 bytes and sample interval 2
- **And** it has no page-view count

### PY-ANALYT-014

**a downloads answer without the zone fails** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L516) · tags: unit

- **Given** an API answer with no zone in it
- **When** a day is fetched for the downloads feed
- **Then** an AnalyticsError naming the zone is raised

### PY-ANALYT-015

**exporting one day of downloads needs the zone id** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L529) · tags: integration

- **Given** no zone id in the environment or passed
- **When** one day of downloads is exported
- **Then** an AnalyticsError naming CLOUDFLARE_ZONE_ID is raised

### PY-ANALYT-016

**two empty days are stored apart** · [`tests/test_analytics.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_analytics.py#L216) · tags: integration

- **Given** an API that returns no rows, and a bookmark three days before today
- **When** the visits export runs today
- **Then** two days are fetched, and each is stored as its own file


## ARCHIVE

### PY-ARCHIVE-001

**a file is stored, then the same bytes are unchanged** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L14) · tags: unit

- **Given** an empty archive
- **When** the same bytes are stored twice, a day apart
- **Then** the first is "stored" and the second "unchanged"
- **And** the stored file holds the bytes
- **And** its snapshot folder is named for the retrieval time without colons
- **And** its manifest records the URL and the size
- **And** the index records "stored" then "unchanged"
- **And** no temporary file is left behind

### PY-ARCHIVE-002

**a change is stored, and the index survives a reload** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L39) · tags: unit

- **Given** an archive that stored two different versions of a dataset
- **When** the archive is opened again
- **Then** it lists two snapshots
- **And** the latest was retrieved at the second time

### PY-ARCHIVE-003

**a content hash ignores noise in the page** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L55) · tags: unit

- **Given** two pages that differ only in a session token, stored with the same content hash
- **When** both are stored
- **Then** the first is "stored" and the second "unchanged"

### PY-ARCHIVE-004

**two snapshots in the same second get their own folders** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L69) · tags: unit

- **Given** an empty archive
- **When** two different files are stored with the same retrieval time
- **Then** they are in different folders

### PY-ARCHIVE-005

**dedupe "any" matches any earlier snapshot** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L82) · tags: unit

- **Given** an archive holding an old and then a new version of a dataset
- **When** the old bytes are stored again with dedupe "any"
- **Then** the result is "unchanged"

### PY-ARCHIVE-006

**unsafe dataset names are rejected** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L96) · tags: unit

- **Given** a dataset name that climbs out of the archive ("../x")
- **When** a file is stored under it
- **Then** a ValueError is raised

### PY-ARCHIVE-007

**listing what was stored since a time** · [`tests/test_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_store.py#L110) · tags: unit

- **Given** an archive with one stored file
- **When** the files stored since no time and since 9999-01-01 are asked for
- **Then** the first gives one
- **And** the second gives none


## BACKFILL

### PY-BACKFILL-001

**a source URL names its archive dataset** · [`tests/test_backfill.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_backfill.py#L19) · tags: integration

- **Given** ELSTAT document URLs in English and Greek, Eurostat full TSV, full SDMX-CSV and partial-extract URLs, and another publisher's URL
- **When** the dataset for each URL is worked out
- **Then** an ELSTAT document is ("elstat", "doc-<id>"), with "-el" added for the Greek locale
- **And** a full Eurostat TSV is ("eurostat", "<code>"), the same dataset the job downloads
- **And** a full SDMX-CSV is "<code>-full-sdmx-csv" and a partial extract "<code>-extract-sdmx-csv"
- **And** another publisher's URL gives None

### PY-BACKFILL-002

**seeding copies only files whose checksum matches the manifest** · [`tests/test_backfill.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_backfill.py#L37) · tags: integration

- **Given** a research folder whose MANIFEST.md lists a matching ELSTAT file, a changed ELSTAT file and a file from another publisher
- **When** the archive is seeded from it
- **And** it is seeded again
- **Then** only the matching file is stored, as elstat/doc-1
- **And** exactly one file is reported with a bad checksum
- **And** the research file is still in place (copied, not moved)
- **And** the snapshot is of kind "seeded", retrieved at the manifest's download date at midnight UTC
- **And** the second seeding reports one file unchanged

### PY-BACKFILL-003

**seeding reads SHA256SUMS and takes the date from the folder name** · [`tests/test_backfill.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_backfill.py#L71) · tags: integration

- **Given** a folder named for a date holding a Eurostat file, its SHA256SUMS line and a README table with its source URL
- **When** the archive is seeded from it
- **Then** the file is stored as eurostat/prc_hicp_fp
- **And** its snapshot is retrieved on the folder's date

### PY-BACKFILL-004

**a hand-downloaded file is imported as a manual snapshot** · [`tests/test_backfill.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_backfill.py#L93) · tags: integration

- **Given** a file downloaded by hand, with no dataset or URL given
- **When** it is imported for ELSTAT with its download date
- **Then** it is stored under the dataset "puf-" plus the file's name in slug form
- **And** the original file is left in place
- **And** its manifest says kind "manual"


## BANDS

### PY-BANDS-001

**the error bands equal the spread of series built one replicate at a time** · [`tests/test_local_bands.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bands.py#L24) · tags: unit

- **Given** made-up price blocks and five replicate baskets per survey year for group B/Q1
- **And** the point series built from a fixed basket
- **When** the error bands of the annual rate are computed from the replicate shares
- **Then** at 2012-06, 2013-12 and 2026-03 the standard error equals the sample standard deviation of the annual rates of the five series built one replicate at a time

### PY-BANDS-002

**years without replicates get no band** · [`tests/test_local_bands.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bands.py#L51) · tags: unit

- **Given** replicate shares for every survey year except 2011
- **When** the error bands are computed
- **Then** index year 2012, which uses survey 2011, is reported unavailable for B/Q1
- **And** the annual rate has a band at 2011-12 and 2014-06
- **And** no annual rate in 2012 or 2013, which reaches back into 2012, has a band

### PY-BANDS-003

**bands with same-year weights and tutoring left out match a plain loop** · [`tests/test_local_bands.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bands.py#L72) · tags: unit

- **Given** made-up price blocks including division 10, and four replicate baskets per year to 2026 that include tutoring (10501)
- **And** the options weights timing "U" and tutoring "excluded"
- **When** the point series and the error bands are built with those options
- **Then** the series' last link year is 2026 and its 2026 weights leave out 10501
- **And** at 2012-06, 2025-12 and 2026-09 the standard error equals the sample standard deviation of the annual rates of the series built one replicate at a time with the same options


## BENCH

### PY-BENCH-001

**KEPE's timing uses the same year's survey, then the one two years before** · [`tests/test_module1_benchmarks.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_benchmarks.py#L11) · tags: unit

- **Given** index years 2016 to 2025 and surveys 2008 to 2024
- **When** KEPE's weights timing rule is applied
- **Then** 2016 and 2017 use their own year's survey
- **And** from 2022, 2022 uses its own survey and 2023, 2024 and 2025 use the survey two years before

### PY-BENCH-002

**baskets are cut to one level of the tree** · [`tests/test_module1_benchmarks.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_benchmarks.py#L24) · tags: unit

- **Given** a basket with shares at the division, group and subclass levels
- **When** it is cut to divisions only, and to the group level
- **Then** the divisions-only basket holds just 01 and 04
- **And** the group-level basket holds just 011

### PY-BENCH-003

**KEPE's published figures are on file** · [`tests/test_module1_benchmarks.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_benchmarks.py#L37) · tags: unit

- **Given** the package's file of KEPE's published figures
- **When** it is read
- **Then** chart 1's P20 rate for 2022 is 10.4
- **And** the text's P20 minus R10 gap for 2022 is 1.9


## BIBEXP

### PY-BIBEXP-001

**fields are read through nested braces with LaTeX markup removed** · [`tests/test_export_bibliography.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_bibliography.py#L28) · tags: unit

- **Given** a BibTeX sample with braced authors, escaped characters, a "--" dash and a URL with "_" and "&"
- **When** it is parsed for the website
- **Then** the entry type and every field are read in full
- **And** the outer braces, escapes and braces around words are removed, and "--" becomes an en dash
- **And** the URL is kept exactly as written

### PY-BIBEXP-002

**the project's bibliography parses completely** · [`tests/test_export_bibliography.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_bibliography.py#L47) · tags: unit

- **Given** the project's own bibliography
- **When** it is parsed for the website
- **Then** it yields exactly the entries the references module knows
- **And** every entry has an author and a title


## BOOT

### PY-BOOT-001

**replicate factors keep each stratum whole and are reproducible** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L53) · tags: unit

- **Given** a made-up stratified survey of 10 strata with 6 areas each
- **When** 50 replicate factors are drawn twice from the same seed
- **Then** both draws are identical
- **And** in every replicate each stratum's area factors sum to its number of areas (6)
- **And** every household in an area gets the same factor

### PY-BOOT-002

**the bootstrap agrees with the linearised variance of a share** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L74) · tags: unit

- **Given** a made-up stratified survey
- **And** the Taylor-linearised standard error of the food share, without imputed rent
- **When** standard errors are bootstrapped with 4000 replicates
- **Then** the design status is "full"
- **And** the food share's standard error for all households is within 5% of the linearised one

### PY-BOOT-003

**errors cover every published share and flag high relative errors** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L98) · tags: unit

- **Given** a made-up stratified survey, its groups and 200 bootstrap replicates
- **When** the shares are joined with their errors
- **Then** groupings used only for validation have no errors
- **And** every published share has one: positive where the share is positive, zero where it is zero
- **And** the published groupings are all, A, B, C, tenure, pensioners and hhtype
- **And** a share is flagged high where its relative error is 0.25 or more, and the flag is empty where the relative error is undefined
- **And** the design is "full" for every row
- **And** the food share's error is larger for B/Q1 than for all households, since re-ranking adds uncertainty about who is in a quintile

### PY-BOOT-004

**without areas there are no errors** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L126) · tags: unit

- **Given** a made-up survey without areas
- **When** standard errors are computed
- **Then** the design is "unavailable" and there are no errors
- **And** its shares joined with them have no errors and design "unavailable"

### PY-BOOT-005

**the design refuses a single-area stratum and an area in two strata** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L160) · tags: unit

- **Given** a made-up survey where one stratum has a single area, or where one area sits in two strata
- **When** the design is read
- **Then** a FormatError says which: a "single area", or "more than one stratum"

Examples: `single-area stratum`, `area in two strata`

### PY-BOOT-006

**the CV check passes on our own values** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L183) · tags: unit

- **Given** a made-up survey and the coefficients of variation it gives
- **When** they are checked as if published
- **Then** the check passes

### PY-BOOT-007

**income-limit errors are reproducible and shrink with more areas** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L205) · tags: unit

- **Given** a small and a large made-up stratified survey
- **When** the standard errors of the income limits are computed with 200 replicates
- **And** the small survey's are computed again
- **Then** the small survey's design is "full", with 4 positive errors
- **And** the large survey's errors are smaller on average
- **And** the second computation gives the same errors

### PY-BOOT-008

**without strata the region stands in** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L141) · tags: unit

- **Given** a made-up survey without strata
- **When** its design is read
- **Then** the design is "approximate" and its strata are the regions

### PY-BOOT-009

**the CV check fails far from our values** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L194) · tags: unit

- **Given** a made-up survey and the coefficients of variation it gives
- **When** a published CV twice ours for division 01 is checked
- **Then** the check fails

### PY-BOOT-010

**without areas, the income limits have no standard errors** · [`tests/test_local_bootstrap.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_bootstrap.py#L224) · tags: unit

- **Given** a made-up survey without areas
- **When** the standard errors of the income limits are computed
- **Then** there are none (None)


## CAT

### PY-CAT-001

**a docstring's case is read into its ID, title, steps and notes** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L47) · tags: repository

- **Given** a docstring with an ID and title, Given/And/When/Then steps and a closing note
- **When** its case is read
- **Then** the ID and the title are read from the first line
- **And** the Given steps include the And line that follows them
- **And** the When and Then steps are read
- **And** the text after the steps is kept as notes
- **And** no problem is reported

### PY-CAT-002

**a docstring that breaks the convention is reported** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L67) · tags: repository

- **Given** a docstring that is missing, has no "ID: title" first line, puts Given after When, starts with And, or has a line that is not a step
- **When** its case is read
- **Then** the matching problem is reported

Examples: `none`, `no-header`, `order`, `and-first`, `stray-line`, `and-when`

### PY-CAT-003

**a case is read from Playwright annotations and from Vitest meta** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L85) · tags: repository

- **Given** Playwright annotations with an ID, Given/And/When/Then steps and a fixme that names an issue
- **And** Vitest meta with an ID and steps written as a string or a list
- **When** a case is read from each
- **Then** from the annotations the ID is read, the And line joins the Given steps and the issue number is a defect
- **And** from the meta the ID is read and each step becomes a list

### PY-CAT-004

**issue numbers are read from a reason** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L104) · tags: repository

- **Given** a reason naming issues #12 and #7, and two hashes inside other words
- **When** the issue numbers are read
- **Then** they are 7 and 12, sorted, and the hashes inside words are not issues

### PY-CAT-005

**a real pytest collection reads an outline and a test with no case** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L116) · tags: repository

- **Given** a throwaway test file with a parametrized test that has a case and an xfail test that names an issue but has no case
- **When** it is collected through pytest
- **Then** the parametrized test is one case with its ID and both examples
- **And** the other test has no ID and the xfail's issue as a defect

### PY-CAT-006

**tests generated by a loop in a Playwright listing become one outline** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L149) · tags: repository

- **Given** a Playwright listing with the same case in English and Greek, tagged @smoke
- **When** the cases are read and outlines merged
- **Then** there is one case
- **And** its file is the path from the repository root and its examples are both test titles
- **And** its title is the first example, as the titles share too little to name it
- **And** titles that share a long enough tail are named by that tail
- **And** its tag is smoke, with no problem

### PY-CAT-007

**a copied ID is a duplicate, not an outline** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L195) · tags: repository

- **Given** two pytest functions under one ID
- **And** two Playwright tests under one ID with different steps
- **And** two Playwright tests under one ID with the same steps
- **When** outlines are merged and the catalog is validated
- **Then** the two pytest functions give a duplicate-id error
- **And** the Playwright tests with different steps give a duplicate-id error
- **And** the Playwright tests with the same steps merge into one case

### PY-CAT-008

**a missing ID warns, and is an error only in strict files** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L223) · tags: repository

- **Given** a test with no case ID
- **When** the catalog is validated
- **Then** missing-id is a warning
- **And** it is an error when its file is listed as strict
- **And** it is an error when every file is strict

### PY-CAT-009

**the rules that are always errors** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L238) · tags: repository

- **Given** a catalog with no file marked strict
- **When** it is validated
- **Then** an ID with another suite's prefix is a bad-id error
- **And** an ID not in the PREFIX-AREA-NNN form is a bad-id error
- **And** one ID on tests in two files is a duplicate-id error
- **And** an ID that belonged to a removed test with another title or file is a reused-id error
- **And** an ID back on the same test it was removed from (a revert) gives no finding
- **And** a suite that was not collected, when every suite is required, is an incomplete error

### PY-CAT-010

**a case without a Then step is reported in a strict file** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L261) · tags: repository

- **Given** a case with no Then step, in a catalog where every file is strict
- **When** the catalog is validated
- **Then** the only finding is a missing-steps error

### PY-CAT-011

**browser cases mapped to one shared case pass** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L277) · tags: repository

- **Given** a Playwright case and a Selenium case
- **When** they are mapped to one shared case and the catalog is validated
- **Then** there is no finding

### PY-CAT-012

**a run record gives each test result to its case** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L359) · tags: repository

- **Given** a catalog of two pytest cases, and JUnit, Playwright and Vitest result files
- **When** the run record is made
- **Then** a case with one failed example has the result failed, with each example's result
- **And** a skipped test's case is skipped
- **And** a Playwright test passed on retry is flaky, with its total duration and one retry
- **And** the Vitest case passed
- **And** the results with no case are counted per suite
- **And** the pytest suite's totals count passed, failed, flaky and skipped tests and the duration
- **And** the record passes the record check

### PY-CAT-013

**the microdata job counts as its own suite but feeds pytest cases** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L383) · tags: repository

- **Given** JUnit results from the CI job that runs the tests with the microdata extra
- **When** they are read as the pytest-local suite
- **Then** the run has that suite only
- **And** the pytest case's result belongs to that suite

### PY-CAT-014

**the history keeps the newest runs and never forgets an obsolete ID** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L398) · tags: repository

- **Given** a run history that keeps three runs per trigger
- **When** four runs are appended
- **And** a test's case is removed in a later commit and the catalog is updated twice
- **Then** three run files are left
- **And** the obsolete IDs record the removed case's last commit and the commit that removed it

### PY-CAT-015

**the worse result of an example stands** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L420) · tags: repository

- **Given** the same example run in both pytest jobs, failed in one and passed in the other
- **When** the run is finished
- **Then** the case's result is failed

### PY-CAT-016

**Playwright describe titles keep examples apart** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L434) · tags: repository

- **Given** one case with the same test title in two describe blocks, failing in one and passing in the other
- **When** the Playwright results are read
- **Then** each example is named by its block and title and keeps its own result

### PY-CAT-017

**the catalog never loses IDs to an incomplete run** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L455) · tags: repository

- **Given** a stored catalog with a pytest and a Playwright case
- **When** a catalog where Playwright was not collected is stored
- **Then** no ID is obsolete
- **And** both cases are kept

### PY-CAT-018

**a run record with an unknown trigger is refused** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L491) · tags: repository

- **Given** a run record whose trigger is not a known one
- **When** it is appended to the history
- **Then** a ValueError says the trigger is unknown
- **And** the history store is not created

### PY-CAT-019

**a case's flakiness is its share of result changes** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L508) · tags: repository

- **Given** a case's recent results
- **When** its flakiness is computed
- **Then** fewer than five runs give no rate
- **And** steady passes give zero
- **And** one failure among passes gives 0.5 (two changes in four steps)
- **And** skipped runs are left out
- **And** a flaky run counts one change, not two, since flaky back to passed is not a change

### PY-CAT-020

**the generated wiki pages replace the old ones and leave hand-written pages alone** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L526) · tags: repository

- **Given** a run history with one run, and a wiki with a stale generated page, a sidebar with a generated block and a hand-written home page
- **When** the wiki pages are generated
- **Then** a Tests page is written and the stale generated page is deleted
- **And** the hand-written page is untouched
- **And** the sidebar keeps its hand-written part, its generated block is replaced and it links to Tests-Runs
- **And** the pytest page starts with its title and a "Generated, do not edit." note
- **And** it lists each case with its title, last result and "too few runs" for flakiness
- **And** it links the case to its file and line at the catalog's commit

### PY-CAT-021

**the validator runs from the command line and fails on an error** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L556) · tags: repository

- **Given** a catalog with a malformed ID
- **When** the validator runs as a script in isolated mode
- **Then** it exits with code 1
- **And** it prints the bad-id finding

### PY-CAT-022

**release test runs are pulled from the bucket, checked and stored once** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L600) · tags: repository

- **Given** a bucket listed in pages of two, holding a ui-test run, a failed promote check, a smoke run with a bad commit, a smoke run still uploading and the link check's object
- **When** the release runs are pulled
- **Then** the ui-test and promote runs are written as run records
- **And** the only problem is the smoke run's missing commit; the run still uploading and the link check are skipped silently
- **And** the ui-test record carries its trigger, build, start time and environment
- **And** its Playwright case keeps its flaky result
- **And** the promote record counts one failed promote check
- **And** no downloaded results file is left behind
- **And** once those records are in the history, a second pull writes nothing

### PY-CAT-023

**a release run's meta file is checked** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L640) · tags: repository

- **Given** a meta file whose build differs from its folder, whose result is unknown, or whose environment has an unexpected key
- **When** it is checked against its folder
- **Then** the matching problem is reported

Examples: `folder`, `result`, `environment`

### PY-CAT-024

**bad objects never stop the pull** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L656) · tags: repository

- **Given** a bucket with a malformed results file, a meta file that is not an object and one nested too deep
- **When** the release runs are pulled
- **Then** nothing is written
- **And** each bad object is reported as a problem, three in all

### PY-CAT-025

**runs pruned from the history are not fetched again** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L696) · tags: repository

- **Given** a history that keeps one ui-test run and holds one newer than the bucket's
- **When** the release runs are pulled
- **Then** nothing is written and there is no problem

### PY-CAT-026

**an outline over pages takes the title given with its case** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L177) · tags: repository

- **Given** Playwright tests made one per page, whose own titles are the pages' addresses
- **And** their case gives a title
- **When** they are listed and merged
- **Then** the one case carries the given title
- **And** its examples are the addresses

### PY-CAT-027

**unmapped browser cases are a warning, then an error once the mapping must be complete** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L289) · tags: repository

- **Given** a Playwright case and a Selenium case that no shared case lists
- **When** the catalog is validated as the backfill allows, and again with the mapping required to be complete
- **Then** as the backfill allows, they are an "unmapped" warning
- **And** with the mapping required to be complete, they are an "unmapped" error

### PY-CAT-028

**a mapping under the wrong suite, or naming an unknown case, is an error** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L302) · tags: repository

- **Given** a Playwright case and a Selenium case
- **When** the shared case lists the Selenium case under Playwright, and an unknown case under Selenium
- **Then** the catalog has a mapping error

### PY-CAT-029

**a shared case in one suite only needs a reason** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L314) · tags: repository

- **Given** a Playwright case and a Selenium case
- **When** each is mapped to a shared case of its own, one with a reason (`why`) and one without
- **Then** only the one without a reason is reported, asking why it is in one suite only

### PY-CAT-030

**a removed test's ID becomes obsolete, and a revert takes it off the list** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L472) · tags: repository

- **Given** a stored catalog with a pytest and a Playwright case
- **When** a complete catalog without the Playwright case is stored
- **And** then one where the test comes back
- **Then** after the removal its ID is obsolete
- **And** after it comes back no ID is obsolete

### PY-CAT-031

**an unreachable bucket is one problem, not a crash** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L672) · tags: repository

- **Given** a bucket that can't be reached
- **When** the release runs are pulled
- **Then** nothing is written
- **And** the listing's OSError is the one problem

### PY-CAT-032

**a repeated next-page token ends the listing** · [`tests/test_catalog.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_catalog.py#L685) · tags: repository

- **Given** a bucket listing whose next-page token repeats on every page
- **When** the bucket is listed
- **Then** the listing ends, with no objects


## COMBO

### PY-COMBO-001

**48 settings, with the default first** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L30) · tags: unit

- **Given** the module 1 options
- **When** every setting is listed
- **Then** there are 48, the first being the default
- **And** each has its own label
- **And** there are 27 groups: 3 groupings of five fifths, all, 3 tenures, 2 pensioner groups and 6 household types

### PY-COMBO-002

**quality flags follow the price source** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L45) · tags: unit

- **Given** periods on each side of the price sources' limits
- **When** the quality flag of each measure is read
- **Then** the index is "less certain" up to 2010-12 and unflagged from 2011-01
- **And** on HICP prices the index is "coarser detail" up to 2014-12, the annual rate up to 2015-12, the monthly rate up to 2015-01 and the annual average for 2015
- **And** each is unflagged after that, and shares for 2015 are never flagged

### PY-COMBO-003

**small cells are published only inside a rest row** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L62) · tags: unit

- **Given** a year's weights where two small subclasses are priced with their class
- **When** the published weights are made
- **Then** the two small cells appear only as one "0111_REST" row, of weight 0.3, under 0111, covering 2 cells
- **And** the other subclass covers 1 cell
- **And** the published weights sum to 1

### PY-COMBO-004

**series carry their options, and rule U ends with its surveys** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L81) · tags: unit

- **Given** made-up prices and baskets for B/Q1
- **When** the series is built with the default options, with weights timing "U" and with weights timing "F"
- **And** the default and "U" series are turned into output rows
- **Then** the default series has the default options and unit I25
- **And** the "U" series ends at 2024-12, with unit I24
- **And** the "F" series starts at 2010-12, since its first year is 2011
- **And** the index rows carry weights timing N and U, and units I25 and I24

### PY-COMBO-005

**availability greys out what a rule can't cover** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L104) · tags: unit

- **Given** series for B/Q1 and B/Q5 under weights timing N, F and U
- **When** the availability table is built and written
- **Then** rule F is greyed with reason "rule_f_start" for annual rates from 2009-12 to 2011-11
- **And** rule U is greyed with reason "rule_u_end" for the index from 2025-01 to 2026-09, its text naming 2024
- **And** the default series has the hospital footnote for annual rates 2009-12 to 2016-11 and annual averages 2010 to 2016 (weights from surveys 2008-2014)
- **And** the "U" series' hospital footnote ends at 2015-11 and its lockdown footnote covers index year 2020
- **And** the first written file holds the fixed part and the second names "rule_u_end"

### PY-COMBO-006

**a rest row with one cell is flagged low reliability** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L137) · tags: unit

- **Given** a series whose 2015 weights have one small cell (10501) priced with its group
- **When** its weights-used rows are written
- **Then** the 2015 row "105_REST" is flagged "low reliability"

### PY-COMBO-007

**the code fingerprint ignores line endings** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L152) · tags: unit

- **Given** a made-up package with one source file with LF line endings, and its fingerprint
- **When** the file is rewritten with CRLF line endings
- **And** then rewritten with a changed line
- **Then** the CRLF file gives the same fingerprint
- **And** the changed file gives a different one

### PY-COMBO-008

**the published metadata has LF line endings** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L179) · tags: unit

- **Given** an output folder
- **When** the metadata file is written
- **Then** it contains LF and no CR

### PY-COMBO-009

**Parquet is written with one thread** · [`tests/test_module1_combinations.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_combinations.py#L196) · tags: unit

- **Given** the connection used to write Parquet
- **When** its thread setting is read
- **Then** it is 1


## CONTRIB

### PY-CONTRIB-001

**Ribe contributions add up to the annual rate every month** · [`tests/test_module1_contributions.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_contributions.py#L33) · tags: unit

- **Given** made-up prices and B/Q1 baskets whose weights change from year to year
- **When** the series is built and its Ribe contributions computed
- **Then** in every month with an annual rate the contributions sum to it, within 1e-9
- **And** more than 150 months are checked, including 2011-12
- **And** in 2022-06 food contributes more than transport


## COV

### PY-COV-001

**each badge's parts add up to its total, which is rounded down** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L22) · tags: repository

- **Given** 7 lines with code, 2 covered by each of unit, integration and e2e tests
- **When** the total is split
- **Then** the total is 85.7%, rounded down from 85.71%
- **And** the three parts add up to it exactly
- **And** the tenths left by rounding each part down go to the lower layers first on a tie

### PY-COV-002

**a split with nothing to count, nothing covered or everything covered** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L37) · tags: repository

- **Given** no lines with code, then lines none of which are covered, then lines all covered by one layer
- **When** each is split
- **Then** the first two give 0% in total and in every part
- **And** the last gives 100% to that layer alone

### PY-COV-003

**a line run by several layers counts once, for the lowest** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L50) · tags: repository

- **Given** lines run by unit and integration tests, by integration and e2e tests, by e2e tests alone, and by none
- **When** each line's layer is chosen
- **Then** they count for unit, integration and e2e, and the last for none

### PY-COV-004

**the back-end split is read from coverage.py's contexts** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L76) · tags: repository

- **Given** a file of five statements, two run by unit tests, three by integration tests, one of them also by a unit test
- **When** the back-end split is read from the coverage data file
- **Then** the file has five lines with code, two for unit and two for integration
- **And** no problem is reported

### PY-COV-005

**a covered line without a layer, or run by a repository test, is a problem** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L90) · tags: repository

- **Given** a line run with no context and a line run by a repository test
- **When** the back-end split is read
- **Then** both lines are reported as problems
- **And** neither counts for a layer

### PY-COV-006

**a badge shows its total and each layer's part, self-contained** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L106) · tags: repository

- **Given** a front-end result of 92.4% split into unit, integration and e2e parts
- **When** its badge is drawn
- **Then** the SVG parses, with one segment for the label, one for the total and one per layer
- **And** its title gives the total, each part and the rule for lines run by several layers
- **And** it has no script and refers to no other file or site

### PY-COV-007

**a test file that names no layer stops the run before any test** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L194) · tags: repository

- **Given** a test file with no `pytestmark` layer next to one that has it
- **When** pytest runs
- **Then** it stops with a usage error naming the file without a layer
- **And** no test runs

### PY-COV-008

**coverage records the layer of the test that ran each line** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L212) · tags: repository

- **Given** a unit test file calling one function and an integration test in it, marked to override its file, calling another
- **When** the tests run under coverage
- **Then** the first function's body is recorded under unit and the second's under integration
- **And** the module-level lines, run when the file is imported, are recorded under the file's layer

### PY-COV-009

**the back-end total is coloured with the site's bounds** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L130) · tags: repository

- **Given** back-end totals just below 90%, at 90%, just below 95% and at 95%
- **When** each total's standing is read
- **Then** they are low, fair, fair and good
- **And** the ratchet the run fails below is no higher than the 90% aim

### PY-COV-010

**with --strict, a back-end total below the ratchet fails the run** · [`tests/test_coverage.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_coverage.py#L149) · tags: repository

- **Given** a back-end with 3 of 5 lines covered (60%), below the ratchet
- **And** the same back-end with all 5 covered
- **When** the split is run with --strict, and the first also without it
- **Then** the 60% run fails with --strict and passes without it, its badge drawn either way
- **And** the fully covered run passes with --strict


## CPIHIST

### PY-CPIHIST-001

**the years argument takes ranges and single years** · [`tests/test_history.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_history.py#L39) · tags: unit

- **Given** the years argument "2011-2013,2015"
- **When** it is read
- **Then** it gives 2011, 2012, 2013 and 2015

### PY-CPIHIST-002

**the year's table 07 is found on the archived month page** · [`tests/test_history.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_history.py#L49) · tags: unit

- **Given** ELSTAT's archived month page listing tables 06, 07 and 08
- **When** table 07 is looked for, for 2015 and for 2016
- **Then** 2015 gives document 114865
- **And** 2016, which the page doesn't list, gives None

### PY-CPIHIST-003

**the table 07 check accepts the right year and flags a wrong one** · [`tests/test_history.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_history.py#L61) · tags: unit

- **Given** the real CPI table 07 for 2025
- **When** it is checked as 2025 and as 2024
- **Then** checking it as 2025 finds no problems
- **And** checking it as 2024 reports a problem naming 2024

### PY-CPIHIST-004

**a past year's page and table are fetched in both languages, once** · [`tests/test_history.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_history.py#L78) · tags: integration

- **Given** a fake ELSTAT serving the 2015 month page and a table 07 file
- **When** the history for 2015 is fetched
- **And** fetched again into the same archive
- **Then** the first fetch stores the month page and the table in English and Greek are stored
- **And** the Greek table is requested with "_locale=el"
- **And** two alerts are raised, the first naming 2015, since the file is in fact the 2025 table
- **And** the second fetch requests no document

### PY-CPIHIST-005

**a year without table 07 is a failure** · [`tests/test_history.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_history.py#L106) · tags: integration

- **Given** a month page for 2016 that doesn't list a 2016 table 07
- **When** the history for 2016 is fetched
- **Then** a failure naming 2016 is recorded


## ELSTAT

### PY-ELSTAT-001

**the 2025 English .xls table 07** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L16) · tags: unit

- **Given** ELSTAT's CPI table 07 for 2025 in English (.xls)
- **When** it is parsed
- **Then** it is read as 2025, English
- **And** 01111 is labelled "CEREALS", with its weight at full precision
- **And** the December 2024 column gives 01111's link-month index, and the all-items index has the link month
- **And** the division weights sum to 1000 within 0.5
- **And** there is an annual average for all items

### PY-ELSTAT-002

**the 2026 English .xlsx table 07 for part of a year** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L37) · tags: unit

- **Given** ELSTAT's CPI table 07 for 2026 in English (.xlsx), January to September
- **When** it is parsed
- **Then** it is read as 2026, English
- **And** the all-items index has the nine months from 2026-01
- **And** there is no all-items annual average before December

### PY-ELSTAT-003

**the 2011 Greek .xls table 07 without a link month** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L53) · tags: unit

- **Given** ELSTAT's CPI table 07 for 2011 in Greek (.xls), from the years whose files carry no December column
- **When** it is parsed
- **Then** it is read as 2011, Greek
- **And** the all-items index has twelve months and no December 2010
- **And** all items are labelled starting "ΓΕΝΙΚΟΣ ΔΕΙΚΤΗΣ"
- **And** a label containing "ΓΕΝΙΚΑ" ("in general") is kept on its own code, not taken for all items

### PY-ELSTAT-004

**the table as long rows** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L72) · tags: unit

- **Given** the 2025 table 07
- **When** it is turned into long rows
- **Then** they include 01111's annual weight (A, PM, 2025)
- **And** all items' monthly index for 2025-06 (M, I20)

### PY-ELSTAT-005

**a file that isn't Excel is refused** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L86) · tags: unit

- **Given** a CSV file
- **When** it is parsed as table 07
- **Then** a FormatError is raised

### PY-ELSTAT-006

**V1-CPI on the 2025 and 2026 tables** · [`tests/test_parse_elstat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat.py#L99) · tags: integration

- **Given** the 2025 and 2026 tables 07
- **When** V1-CPI is run on them
- **Then** there are no earlier results and no disagreements
- **And** the check has no failures
- **And** 9 links are checked (2026's months linked to December 2025), the worst off by less than 1e-3


## ENG

### PY-ENG-001

**a code's ancestors stop at the division** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L18) · tags: unit

- **Given** a five-digit COICOP code and a division code
- **When** their ancestors are listed
- **Then** the subclass lists its class, group and division, nearest first
- **And** a division has no ancestors (TOTAL is never one)

### PY-ENG-002

**the leaves are the finest codes with a weight** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L30) · tags: unit

- **Given** weights at several levels, a zero-weight group and a special aggregate
- **When** the leaves are taken
- **Then** only the finest weighted codes remain
- **And** a parent's uncovered share is left out, not priced with the parent
- **And** TOTAL and special aggregates are never leaves

### PY-ENG-003

**a negative weight is refused** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L43) · tags: unit

- **Given** a weight below zero
- **When** the leaves are taken
- **Then** a ValueError is raised

### PY-ENG-004

**weights at one level of the tree** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L54) · tags: unit

- **Given** weights at the division, group and class levels
- **When** the group level is asked for
- **Then** only the three-digit codes are returned

### PY-ENG-005

**one link of a two-item basket** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L66) · tags: unit

- **Given** 60% food up 10% and 40% clothing flat between December and January
- **When** the January link is computed
- **Then** it is 0.6 × 1.10 + 0.4 × 1.00 = 1.06

### PY-ENG-006

**weights in any unit give the same link** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L78) · tags: unit

- **Given** the two-item basket with weights 3 and 2 instead of 600 and 400
- **When** the link is computed
- **Then** it is still 1.06

### PY-ENG-007

**price indices on different bases give the same link** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L89) · tags: unit

- **Given** food on one base year and clothing on another, with the same movements
- **When** the link is computed
- **Then** it is still 1.06: only price ratios matter

### PY-ENG-008

**an item without an index is priced with its parent** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L101) · tags: unit

- **Given** a class with two subclasses, one of which has no index
- **When** the year is chained
- **Then** the subclass without an index moves with its class
- **And** the basket counts as fully covered
- **And** the fallback is reported once, from the subclass to its class

### PY-ENG-009

**an item with no index anywhere is left out and reported** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L118) · tags: unit

- **Given** a basket where one division has no index at any level
- **When** the year is chained
- **Then** the link uses the other items alone
- **And** the coverage drops to their share
- **And** the item is reported with no index used

### PY-ENG-010

**the all-items index is never a fallback** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L134) · tags: unit

- **Given** an item without an index and an all-items index that moved
- **When** the year is chained
- **Then** the item is left out rather than priced with the all-items index

### PY-ENG-011

**chain-linking at December across a weight change** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L148) · tags: unit

- **Given** two years with different weights and prices that move in December and January
- **When** the two years are chained
- **Then** December 2025 is 112.0 on the old weights
- **And** January 2026 is linked to December 2025 with the new weights (× 1.075)

### PY-ENG-012

**the chain stops where a December or a year's weights are missing** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L169) · tags: unit

- **Given** prices without December 2025
- **When** two years are chained, then again without the second year's weights
- **Then** the index ends at November 2025 the first time
- **And** January 2026 is missing both times

### PY-ENG-013

**periods limit what is computed** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L184) · tags: unit

- **Given** prices for two months
- **When** the chain is asked for January only
- **Then** only January's link is computed

### PY-ENG-014

**annual and monthly rates** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L202) · tags: unit

- **Given** an index flat at 100 in 2024 that rises by one point a month in 2025
- **When** the rates are computed
- **Then** the June annual rate is 6.0%
- **And** the monthly rate compares with the month before, December for January
- **And** an annual rate without the year before is missing

### PY-ENG-015

**the annual average rate compares yearly averages** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L217) · tags: unit

- **Given** two years of monthly index levels
- **When** the annual average rate is computed
- **Then** it compares the two years' average levels
- **And** it is missing without a full year
- **And** it differs from the mean of the twelve annual rates once the year before isn't flat

### PY-ENG-016

**rebasing keeps every rate** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L238) · tags: unit

- **Given** an index
- **When** it is rebased to 2025 = 100
- **Then** 2025 averages 100
- **And** the annual rates are unchanged

### PY-ENG-017

**each year links to its own file's December** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L253) · tags: unit

- **Given** December 2024 printed on different bases in the 2024 and the 2025 files
- **When** the years are chained with prices by year
- **Then** 2025 links to the December of its own file
- **And** December 2025 is 110, not 55

### PY-ENG-018

**the pricing map prices an item with another code** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L270) · tags: unit

- **Given** a pricing map that sends one item to its parent and another to a different class
- **When** the year is chained
- **Then** each item moves with the index the map names
- **And** both are reported as fallbacks

### PY-ENG-019

**the pricing map's drop takes an item out and rescales** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_engine.py#L287) · tags: unit

- **Given** an item mapped to drop
- **When** the year is chained
- **Then** the item is left out and the rest rescaled, with full coverage
- **And** without the rule the item would be priced with its parent


## EUROSTAT

### PY-EUROSTAT-001

**every Eurostat TSV dataset's fixture parses** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L28) · tags: unit

- **Given** the trimmed fixture of a Eurostat TSV dataset the catalog lists
- **When** it is parsed
- **Then** it gives at least one row and one series
- **And** Greece is coded GR, never EL
- **And** where the dataset has a COICOP dimension, TOTAL is present and no code keeps the "CP" prefix

Examples: `eurostat:ilc_di01`, `eurostat:prc_hicp_fp`, `eurostat:prc_hicp_fpd`, `eurostat:prc_hicp_inw`, `eurostat:prc_hicp_iw`, `eurostat:prc_hicp_midx`, `eurostat:prc_hicp_minr`

### PY-EUROSTAT-002

**the EU-SILC income limits parse with their units** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L48) · tags: unit

- **Given** the ilc_di01 fixture
- **When** it is parsed
- **Then** Greece's 2025 first-quintile top cut-off is 7110 in EUR and national currency, and 8272 in PPS

### PY-EUROSTAT-003

**values are kept as published** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L61) · tags: unit

- **Given** the HICP monthly index fixture
- **When** it is parsed
- **Then** Greece's 2026-09 all-items index has text "106.10", value 106.1 and no flags

### PY-EUROSTAT-004

**the item weights parse** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L74) · tags: unit

- **Given** the HICP item weights fixture
- **When** it is parsed
- **Then** Greece's 2026 all-items weight is 1000.0

### PY-EUROSTAT-005

**a flagged empty cell is kept without a value** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L85) · tags: unit

- **Given** the HICP monthly index fixture
- **When** it is parsed
- **Then** there are rows without a value
- **And** every one of them carries a flag

### PY-EUROSTAT-006

**the release dimension is read** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L98) · tags: unit

- **Given** the HICP flash estimate fixture
- **When** it is parsed
- **Then** its releases are FIN and FLS

### PY-EUROSTAT-007

**a file with the wrong dimensions is refused** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L119) · tags: unit

- **Given** the item weights fixture
- **When** it is parsed as the monthly index dataset
- **Then** a FormatError about the "key dimensions" is raised

### PY-EUROSTAT-008

**surprises in a file are refused** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L130) · tags: unit

- **Given** a made-up weights file with one surprise: an unknown flag, a value that isn't a number, an unknown country code or a series that appears twice
- **When** it is parsed
- **Then** a FormatError naming that surprise is raised

Examples: `A,CP01,IW,EL\t1.0 \t2.0 zz\n-unknown observation flags`, `A,CP01,IW,EL\t1.0 \tabc \n-aren't numbers`, `A,CP01,IW,ZZZ\t1.0 \t2.0 \n-unknown country codes`, `A,CP01,IW,EL\t1.0 \t2.0 \nA,CP01,IW,EL\t1.0 \t2.0 \n-appear twice`

### PY-EUROSTAT-009

**an unexpected period column is refused** · [`tests/test_parse_eurostat.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_eurostat.py#L148) · tags: unit

- **Given** a made-up annual weights file with a monthly period column
- **When** it is parsed
- **Then** a FormatError about the "period columns" is raised


## EXPORT

### PY-EXPORT-001

**the first series is exported from the store with its metadata** · [`tests/test_export.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export.py#L22) · tags: integration

- **Given** an archive holding the Eurostat HICP monthly rates and item weights for Greece
- **And** a store updated from those two datasets
- **When** the skeleton series is exported
- **Then** the CSV runs from 2015-01 to 2026-09
- **And** at least 100 months have both our annual rate and the official one, and no gap between them exceeds 0.1 points
- **And** the metadata gives the CC BY 4.0 licence and attributes Eurostat
- **And** every source it lists is in the bibliography
- **And** it states the data as published by Eurostat, in UTC (2026-10-16T21:00Z)


## FIXT

### PY-FIXT-001

**the untouched fixtures match their listed hashes** · [`tests/test_fixtures.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_fixtures.py#L23) · tags: repository

- **Given** the fixtures README, which lists the SHA-256 of each untouched fixture
- **When** each listed file is hashed
- **Then** exactly 8 files are listed
- **And** every file's SHA-256 matches the one listed


## GROUPS

### PY-GROUPS-001

**household size on the modified OECD scale** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L46) · tags: unit

- **Given** made-up households of one adult; two adults, a 13-year-old and a 3-year-old; and two children with no adult
- **When** their sizes are worked out
- **Then** the single adult counts 1 person and 1.0 adult equivalent
- **And** the second household is 4 persons and 1 + 0.5 + 0.3 + 0.3 equivalents, the 13-year-old counting as a child
- **And** the household of children is 2 persons and 1.3 equivalents, the first child counting 1

### PY-GROUPS-002

**each quintile holds a fifth of the weight** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L63) · tags: unit

- **Given** ten households of equal weight with values from 10 down to 1
- **When** they are put in quintiles
- **Then** the two highest are in quintile 5, the next two in 4, and so on down to 1

### PY-GROUPS-003

**ties are broken by household id and a straddler goes where its middle is** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L74) · tags: unit

- **Given** four households, two with the same value, and one with double weight
- **When** they are put in quintiles
- **Then** the tied households are ordered by id
- **And** each household falls in the quintile where the middle of its weight lies (4, 3, 2, 5)

### PY-GROUPS-004

**a household with no value or no weight gets no quintile** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L88) · tags: unit

- **Given** three households: one complete, one without a value and one with zero weight
- **When** they are put in quintiles
- **Then** the complete household, alone, has its middle at 50% and is in quintile 3
- **And** the other two have no quintile

### PY-GROUPS-005

**tenure is renter first, then owner, then housed free** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L100) · tags: unit

- **Given** households paying rent and imputed rent, imputed rent as owners, imputed rent as housed free, and no rent of any kind
- **When** their tenure is read
- **Then** they are renter, owner and rent_free in that order
- **And** the household with no rent has no tenure

### PY-GROUPS-006

**a household that can't be placed is left out of that grouping only** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L118) · tags: unit

- **Given** ten complete households, four of them living mainly on pensions
- **And** one more with no persons, no rent and no income source
- **When** the groups are assigned
- **Then** the odd household is in A's Q1, which needs only income and weight, and in "all"
- **And** it has no B, C, tenure or pensioners group
- **And** B's labels are Q1 to Q5 next to the missing one
- **And** exactly four households are pensioners

### PY-GROUPS-007

**the leaves are the finest spending codes** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L150) · tags: unit

- **Given** a list of codes from the total down to subclasses
- **When** the leaves are taken
- **Then** only the codes with no child in the list remain

### PY-GROUPS-008

**spending shares are plutocratic and add up** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L160) · tags: unit

- **Given** three made-up households with weights and spending on food, rent, imputed rent and energy
- **When** the spending shares are computed
- **Then** for all households, with imputed rent (option 2), food is 1300/4500 and actual plus imputed rent (042) 1400/4500
- **And** without imputed rent (option 1) food is 1300/3100, and the imputed rent codes are absent
- **And** in every group and option the leaves sum to 1, and so do the divisions
- **And** division 04 is the sum of its groups

### PY-GROUPS-009

**shares per group count the households that report spending** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L185) · tags: unit

- **Given** the three made-up households, one of them pensioners with weight 2
- **When** the spending shares are computed
- **Then** the pensioners' rent share is 0.6, from 1 household with weighted count 2
- **And** among the others, 1 household reports energy and 2 report imputed rent (042)
- **And** every row is "suppressed", since there are only 3 households

### PY-GROUPS-010

**reliability tiers by the number of reporting households** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L203) · tags: unit

- **Given** a number of reporting households
- **When** its reliability tier is read
- **Then** under 20 is "suppressed", 20 to 49 "flagged" and 50 or more "normal"

Examples: `19-suppressed`, `20-flagged`, `49-flagged`, `50-normal`

### PY-GROUPS-011

**income bands include their top, after rounding to the euro** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L222) · tags: unit

- **Given** made-up households with monthly incomes of 500, 750, 750.52 and 2000
- **And** a published table with bands up to 750, 751-1100 and 1101 and over
- **When** the households are placed in income bands
- **And** each band is compared with the table
- **Then** 500 and 750 are in the first band, 750.52 (rounded to 751) in the second and 2000 in the third
- **And** each band's food figure matches the table, with one match per band

### PY-GROUPS-012

**households are placed in size bands** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L257) · tags: unit

- **Given** made-up households of 1, 2 and 4 members, and a table with size bands
- **When** the households are placed in size bands
- **Then** each household is in its own band: "1 member", "2 members", "3 members and over"

### PY-GROUPS-013

**a band whose household count differs fails** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L283) · tags: unit

- **Given** a table whose household count for the top income band differs from the survey's
- **When** that band is compared
- **Then** it fails

### PY-GROUPS-014

**the uncovered share counts absent items whole and cut items in part** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L298) · tags: unit

- **Given** a published table with an item absent from the survey and an item cut short in it
- **And** a list of missing items by year, one listed only for another year
- **When** the uncovered spending is worked out for the table's year
- **Then** the absent item counts its whole published figure (2.0) and the cut item the part missing (3.0)
- **And** the item listed for another year is not counted
- **And** the uncovered share is 5% of total spending

### PY-GROUPS-015

**shares leave a household that can't be placed out of that grouping only** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L317) · tags: unit

- **Given** five complete households and one with no persons and no income source
- **When** the spending shares are computed without imputed rent
- **Then** the all-households food share includes it (1400/1650), counting 6 households
- **And** the B and pensioners groupings count only 5 households

### PY-GROUPS-016

**the quintile matrix matches quintiles taken one column at a time** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L335) · tags: unit

- **Given** values, one of them missing, and two columns of replicate weights
- **When** quintiles are taken for all columns at once
- **Then** the household with a missing value is 0 in both columns
- **And** in each column every household with a quintile has the same one as quintiles taken for that column alone

### PY-GROUPS-017

**purchases leave out own production; imputed rent comes from all modes** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L356) · tags: unit

- **Given** the three made-up households, one of which grew part of its food, and purchases with no imputed rent
- **When** shares are computed from purchases and from all modes
- **Then** without imputed rent food is 1100/2900 from purchases and 1300/3100 from all modes
- **And** with imputed rent the 042 share adds the survey's imputed rent in either concept: 1400/4300 and 1400/4500

### PY-GROUPS-018

**deciles hold equal parts, in order** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L380) · tags: unit

- **Given** twenty values of equal weight
- **When** the values are ranked into ten parts
- **Then** the deciles hold two values each, in order

### PY-GROUPS-019

**income limits are midpoints between neighbouring households** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L411) · tags: unit

- **Given** ten households of equal weight with values 10 to 100
- **When** the quintile cut points are taken
- **Then** they are 25, 45, 65 and 85
- **And** none is any household's own value

### PY-GROUPS-020

**cut points skip households without weight and follow each column** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L429) · tags: unit

- **Given** the ten households and two weight columns, the second with one household at zero weight
- **When** the cut points are taken
- **Then** the first column gives 25, 45, 65 and 85
- **And** the second column's first limit moves, and none of its limits is missing

### PY-GROUPS-021

**cut points ignore missing values and mark an empty part** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L448) · tags: unit

- **Given** three households, one without a value
- **When** the quintile cut points are taken
- **Then** at least one limit is missing, since two households can't fill five parts

### PY-GROUPS-022

**the limits table rounds the midpoints to the euro** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L462) · tags: unit

- **Given** twenty made-up single-adult households with incomes 1000.25 to 20000.25
- **When** the income limits table is made without replicates
- **Then** it has limits for Q1 to Q4 in euros per adult equivalent a year
- **And** the limits are 4500, 8500, 12500 and 16500
- **And** none has a standard error

### PY-GROUPS-023

**household types follow Eurostat's dependent-child rule** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L483) · tags: unit

- **Given** made-up households: one adult; a parent and a child under 16; a couple with a 20-year-old student child; the same with the child working; a couple with a student nephew; a couple with a parent and a 25-year-old student child; and a child alone
- **When** their household types are read
- **Then** they are A1, A1_DCH, A2_DCH, A_GE3, A_GE3 and A_GE3
- **And** the household with no adult has no type

### PY-GROUPS-024

**household types are a grouping, and households without persons are left out** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L507) · tags: unit

- **Given** three made-up households, the last with no person records
- **When** the groups are assigned
- **Then** the first two are A1 and A1_DCH under hhtype
- **And** the third has no household type

### PY-GROUPS-025

**the types table compares with ELSTAT's type** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L529) · tags: unit

- **Given** ten made-up single adults, with ELSTAT's type agreeing for nine of them
- **When** the household types table is made for 2015
- **Then** its A1 row shows "<20" households, a household share of 1.0 and ELSTAT's share of 0.9
- **And** agreement is 0.9 and every row is "compared"

### PY-GROUPS-026

**a wrong band figure fails that band only** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L268) · tags: unit

- **Given** made-up households of 1, 2 and 4 members, and a table whose figure for "3 members and over" is wrong
- **When** the last band is compared with the table, and all households are compared with it
- **Then** the last band fails with one mismatch: published 99.0 against our 30.0 for 0111
- **And** the comparison of all households passes

### PY-GROUPS-027

**ranking households instead of persons** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L393) · tags: unit

- **Given** ten made-up households, the three poorest with three children each
- **When** the households' groups are assigned
- **Then** ranking households puts 2 in Q1 (BH) while ranking persons puts 1 (B)
- **And** B10 uses only labels D1 to D10, and exactly one household is in BH10's D10

### PY-GROUPS-028

**the types table stops when far from ELSTAT's type** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L545) · tags: unit

- **Given** ten made-up single adults, with ELSTAT's type agreeing for none of them
- **When** the household types table is made for 2015
- **Then** a FormatError says they "agree with ELSTAT's on 0.0%"

### PY-GROUPS-029

**in 2023, ELSTAT's type is marked unusable, not compared** · [`tests/test_local_groups.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_groups.py#L559) · tags: unit

- **Given** ten made-up single adults, with ELSTAT's type agreeing for none of them
- **When** the household types table is made for 2023
- **Then** no error is raised, and the ELSTAT status starts with "unusable"


## HBEAT

### PY-HBEAT-001

**the heartbeat sends counts, not details** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L38) · tags: unit

- **Given** a local storage stand-in and a run record with its failures list, report channel and release days
- **When** the heartbeat is sent to it
- **Then** the result is "sent"
- **And** the uploaded heartbeat holds only the start time, the result, the stored count and the number of failures

### PY-HBEAT-002

**the heartbeat is off without an address** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L54) · tags: unit

- **Given** a heartbeat to send
- **When** it is sent with no heartbeat address in the environment
- **Then** the result is "off"

### PY-HBEAT-003

**the backup sends the archive, never microdata, and only what changed** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L87) · tags: unit

- **Given** a local storage stand-in and an archive holding prices, HBS microdata, the microdata catalogue page and an outbox report
- **When** the archive is backed up
- **Then** the result is ok with 4 files sent
- **And** no microdata file was sent
- **And** the catalogue page (not microdata) was sent
- **And** nothing from the outbox was sent
- **And** a second backup sends nothing
- **And** after the index changes, a backup sends just that one file

### PY-HBEAT-004

**the backup's guard refuses microdata even if the filter misses it** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L113) · tags: unit

- **Given** an archive holding HBS microdata
- **And** a broken filter that marks nothing as local-only
- **When** the backup is planned
- **Then** a LocalOnlyError is raised

### PY-HBEAT-005

**the Linux timer runs the job daily at 13:00 Athens time inside the pinned image** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L127) · tags: unit

- **Given** a configuration with the run at 13:00 and the VM's user, folders and env file
- **When** the systemd units are written
- **Then** the timer fires daily at 13:00 Europe/Athens and catches up missed runs (Persistent=true)
- **And** the service is a oneshot
- **And** it runs the pinned image, which is pinned by digest
- **And** it runs as the given user and group, with the home folder mounted
- **And** it loads the env file
- **And** its command ends with the venv's Python running the archive job in isolated mode

### PY-HBEAT-006

**the watchdog's verdict on a heartbeat** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L163) · tags: unit

- **Given** the watchdog at 13:00 UTC
- **When** it judges a heartbeat
- **Then** a fresh heartbeat with result ok passes
- **And** a fresh heartbeat with result not-due passes
- **And** one 26 hours old fails, saying "26 hours"
- **And** a fresh one reporting failures fails, saying "failures"
- **And** one with no time fails with "the heartbeat has no time"

### PY-HBEAT-007

**the VM's shell command runs the same container as the timer** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L186) · tags: unit

- **Given** the VM's user, folders and env file
- **When** the shell command script and the systemd units are written
- **Then** the script is a POSIX shell script with LF line endings
- **And** its last line runs docker and passes its arguments to the traceconomics module
- **And** that command matches the timer's command, less its "archive" argument

### PY-HBEAT-008

**the units and the shell command run the configured image, else the pinned one** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L208) · tags: unit

- **Given** a configuration with a browser image, and one with no image
- **When** the units and the shell command are written for each
- **Then** the service and the command both run the configured image when one is set
- **And** both run the pinned image when none is set

### PY-HBEAT-009

**a heartbeat that can't be sent is reported as failed** · [`tests/test_heartbeat_backup.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_heartbeat_backup.py#L65) · tags: unit

- **Given** a heartbeat to send
- **When** it is sent to an address that refuses connections
- **Then** the result starts with "failed:", and nothing is raised


## HBS

### PY-HBS-001

**HBS table 1.03 in the old layout (2018)** · [`tests/test_hbs_tables.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_hbs_tables.py#L15) · tags: unit

- **Given** ELSTAT's published HBS table 1.03 for 2018, in the old .xls layout
- **When** it is parsed for 2018
- **Then** it gives 4,085,310 households for all households
- **And** total purchases (the row with a blank code) of 1442.35 a month
- **And** a positive figure and a label for 01111, its leading zero kept
- **And** codes in division 10, which the file stores as numbers
- **And** 9 groups, the second starting "up 750"

### PY-HBS-002

**HBS table 1.03 in the new layout (2024)** · [`tests/test_hbs_tables.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_hbs_tables.py#L34) · tags: unit

- **Given** ELSTAT's published HBS table 1.03 for 2024, in the new .xlsx layout
- **When** it is parsed for 2024
- **Then** it gives 4,298,999 households for all households
- **And** total purchases of 1724.54 and 17.81 for 07242
- **And** no anomalies are reported

### PY-HBS-003

**the year asked for must match the table's own year** · [`tests/test_hbs_tables.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_hbs_tables.py#L50) · tags: unit

- **Given** the 2024 table
- **When** it is parsed as 2023
- **Then** a FormatError saying the table "says 2024" is raised

### PY-HBS-004

**the V2 comparison excuses what a known missing item explains** · [`tests/test_hbs_tables.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_hbs_tables.py#L76) · tags: unit

- **Given** a made-up two-household survey with annual purchases, and a published table with monthly means per household
- **And** item 07242 published but absent from the survey, so 07, 072 and the total come out short
- **When** the survey is compared with the table, with 07242 listed as missing for that year
- **Then** one code is matched, the total, 07, 072 and 07242 are excused, and the comparison passes

### PY-HBS-005

**the V2 comparison excuses a missing item only in the years it is listed for** · [`tests/test_hbs_tables.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_hbs_tables.py#L95) · tags: unit

- **Given** the same made-up survey and table, item 07242 absent from the survey
- **When** the survey is compared with the table, with 07242 listed as missing only for another year
- **Then** the comparison fails, with the total, 07, 072 and 07242 as mismatches


## INDEX

### PY-INDEX-001

**a price rise in one item moves each group by its share** · [`tests/test_module1_index.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_index.py#L33) · tags: unit

- **Given** made-up prices where food rises 10% through 2022 and nothing else moves
- **And** baskets for surveys 2008 to 2024 with food at 60% for Q1 and 20% for Q5
- **When** the B/Q1 and B/Q5 series are built
- **Then** Q1's annual rate at 2022-12 is about 6.0 and Q5's about 2.0 (within 0.05)
- **And** Q1's links run from 2009 to 2026
- **And** 2026's link is a "first" estimate on survey 2023, the newest out on 2026-01-01
- **And** Q1's index averages 100 over 2025

### PY-INDEX-002

**an item with no index anywhere fails the run** · [`tests/test_module1_index.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_index.py#L56) · tags: unit

- **Given** baskets with an item (05) whose price index stops after 2014
- **When** the series is built
- **Then** a FormatError is raised

### PY-INDEX-003

**gap rows use the rates as shown** · [`tests/test_module1_index.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_index.py#L71) · tags: unit

- **Given** the B/Q1 and B/Q5 series
- **When** their output rows are made
- **Then** there is one Q1-Q5 annual-rate gap row for 2022-12, with value text "4.0"

### PY-INDEX-004

**values resting on ELSTAT's original tables are flagged** · [`tests/test_module1_index.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_index.py#L84) · tags: unit

- **Given** periods on each side of the end of the original tables
- **When** the quality flag of each measure is read
- **Then** the index is "less certain" up to 2010-12, the annual rate up to 2011-12, the monthly rate up to 2011-01 and the annual average for 2011
- **And** each is unflagged from the next period


## JOB

### PY-JOB-001

**the first run is always due** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L33) · tags: integration

- **Given** no job state (no good run yet)
- **When** the scheduled job checks whether a run is due, in the morning before the run time
- **Then** a run is due

### PY-JOB-002

**on a release day the run is due only from the run time** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L43) · tags: integration

- **Given** a known release day after the last good run
- **When** the scheduled job checks that day, at 12:59 or at 13:00 Greek time
- **Then** at 12:59 no run is due
- **And** at 13:00 a run is due for that release day, with no missed days

Examples: `12:59`, `13:00`

### PY-JOB-003

**a missed release day is caught up and reported as missed** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L59) · tags: integration

- **Given** a release day that passed with no run since the last good run
- **When** the scheduled job checks two days later, before the run time
- **And** the run's report is written
- **Then** a run is due
- **And** that release day is listed as missed
- **And** the report has a MISSED line naming that day

### PY-JOB-004

**no run is due without a release since the last good run** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L79) · tags: integration

- **Given** a last good run on the latest known release day
- **When** the scheduled job checks the next day after the run time
- **Then** no run is due

### PY-JOB-005

**extra release dates in the configuration make a run due** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L90) · tags: integration

- **Given** no known release dates but an extra release date in the configuration
- **When** the scheduled job checks on that date after the run time
- **Then** a run is due

### PY-JOB-006

**a full run stores the sources, and a second run stores nothing new** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L156) · tags: integration

- **Given** fake publishers serving trimmed real pages and files
- **When** the scheduled job runs for the first time
- **And** a forced second run follows the same day
- **Then** the first run is ok with more than 10 files stored
- **And** its report in the outbox lists the files to back up
- **And** the second run is ok with nothing stored
- **And** Eurostat's data files were downloaded only once each, since their last update didn't change

### PY-JOB-007

**changed reuse terms raise an alert** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L180) · tags: integration

- **Given** a first run that stored a publisher's reuse terms page
- **When** the page changes and a forced run follows
- **Then** the latest outbox message is an alert
- **And** it says the reuse terms changed

### PY-JOB-008

**a new year in ELSTAT's microdata catalogue is reported** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L197) · tags: integration

- **Given** a first run that stored ELSTAT's microdata catalogue listing HBS 2008 - 2024
- **When** the catalogue lists 2008 - 2025 and a forced run follows
- **Then** the latest outbox message names the new listing, "Household Budget Survey (HBS) \| 2008 - 2025"

### PY-JOB-009

**a run with failures doesn't count as a good run** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L212) · tags: integration

- **Given** fake publishers where the microdata catalogue page is missing
- **When** the scheduled job runs
- **Then** the result is "failures"
- **And** no last good run is saved in the job state

### PY-JOB-010

**a dry run plans but fetches and stores nothing** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L227) · tags: integration

- **Given** fake publishers
- **When** the scheduled job runs as a dry run
- **Then** the result is "dry-run" with a non-empty plan
- **And** no request was made
- **And** the archive has no index

### PY-JOB-011

**a morning run doesn't cover that day's release** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L243) · tags: integration

- **Given** fake publishers
- **When** a forced run happens at 09:00, before the run time
- **Then** the last good run saved is the day before

### PY-JOB-012

**marking the backup done leaves nothing stored since the mark** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L255) · tags: integration

- **Given** an archive filled by a run
- **When** the backup is marked done
- **Then** the archive lists no file stored since that mark

### PY-JOB-013

**the heartbeat, backup and release build follow a run with new data** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L282) · tags: integration

- **Given** release builds turned on, and stand-ins for the heartbeat, the backup and the release build
- **When** the scheduled job runs and stores new files
- **Then** the heartbeat is sent, the backup is ok and the release build's id is recorded
- **And** there was one release build, and its reason names the Eurostat HICP dataset
- **And** one heartbeat, for an ok run

### PY-JOB-014

**release builds are off by default** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L335) · tags: integration

- **Given** a configuration with no release section
- **When** the scheduled job runs and stores new files
- **Then** no release build starts
- **And** the run record has no release

### PY-JOB-015

**a day with no run due still exports visit counts and backs them up** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L357) · tags: integration

- **Given** a job state with no release due, an analytics stand-in that stores one day of visits and has downloads off, and stand-ins for the backup and heartbeat
- **When** the scheduled job runs
- **Then** the result is "not-due", with one analytics file stored and the backup ok
- **And** the downloads export is "off"
- **And** the visits export ran once, for today, and the backup ran once
- **And** the saved visits bookmark is the stored day

### PY-JOB-016

**a lost analytics bookmark is rebuilt from the archive** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L390) · tags: integration

- **Given** no bookmark in the job state, and stored visit days of which one was a later manual fill of an older day and one is today's
- **When** the analytics export runs
- **Then** the bookmark it is given is the latest finished day in the archive, not the last stored nor today's

### PY-JOB-017

**a failing analytics export alerts only when days are running out** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L409) · tags: integration

- **Given** a visits bookmark that is recent, several days old, or missing
- **And** an analytics export that fails
- **When** the analytics export runs
- **Then** an alert is sent only for the old or missing bookmark, never for the recent one
- **And** every alert's subject starts with "ALERT: analytics export"

Examples: `2026-11-10-0`, `2026-11-07-1`, `None-1`

### PY-JOB-018

**each analytics feed has its own bookmark and alert** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L427) · tags: integration

- **Given** a visits bookmark, no downloads bookmark and a stored downloads day five days back
- **And** a downloads export that fails
- **When** the downloads export runs
- **Then** it is given the visits bookmark untouched plus a downloads bookmark rebuilt from the archive
- **And** one alert is sent, titled "ALERT: analytics export (downloads) failing, 4 days not copied"
- **And** its body says how many days Cloudflare keeps (31) and gives the command with "--feed downloads"

### PY-JOB-019

**a run with nothing new has no release and no backup** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L298) · tags: integration

- **Given** release builds turned on, stand-ins for the follow-ups, and an archive filled by a run
- **When** a forced run the same day stores nothing new
- **Then** its record has no release and no backup
- **And** no release build started after the first run's
- **And** its heartbeat is sent, for an ok run

### PY-JOB-020

**a day with no run due still sends its heartbeat** · [`tests/test_job.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_job.py#L316) · tags: integration

- **Given** release builds turned on, stand-ins for the follow-ups, and an archive filled by a run
- **When** the next day's job finds no run due
- **Then** its result is "not-due" and its heartbeat is sent, for a not-due day
- **And** no release build started after the first run's


## LABELS

### PY-LABELS-001

**a label loses its notation and keeps its kind** · [`tests/test_export_labels.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_labels.py#L14) · tags: unit

- **Given** category labels in English and Greek with a leading code and an optional kind marker
- **When** each label is cleaned
- **Then** the code and the marker are taken off the name
- **And** the marker becomes its kind ("(ND)" non-durable, "(Υ)" service)
- **And** a label without a marker has no kind

### PY-LABELS-002

**EU vocabulary names come first, and ELSTAT capitals take the single child's name** · [`tests/test_export_labels.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_labels.py#L47) · tags: unit

- **Given** an EU vocabulary name for one code
- **And** ELSTAT HBS tables in English and Greek where another code's name is all capitals and its single child has the same words
- **When** the labels are built for both codes
- **Then** the first code has the EU vocabulary's names, its kind and source "eu-vocabularies"
- **And** the second code has its child's Greek name, with source "elstat-hbs"

### PY-LABELS-003

**a name only in capitals, or a missing name, stops the export** · [`tests/test_export_labels.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_labels.py#L64) · tags: unit

- **Given** a code whose ELSTAT name is all capitals and whose single child has different words (014)
- **And** a code with no name anywhere (099)
- **When** labels are built for one of them
- **Then** a FormatError naming that code is raised

Examples: `only in capitals`, `no name`


## LOCAL

### PY-LOCAL-001

**ELSTAT microdata files are local-only** · [`tests/test_local_only.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_only.py#L10) · tags: unit

- **Given** an ELSTAT microdata dataset name
- **When** it is checked
- **Then** it is local-only

Examples: `puf-hbs-2024`, `puf-lfs-puf-2025a-gr`, `puf-statistics-on-income-and-living-conditions-silc-2025`

### PY-LOCAL-002

**public files are not local-only** · [`tests/test_local_only.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_only.py#L21) · tags: unit

- **Given** a public dataset, including ELSTAT's microdata catalogue page
- **When** it is checked
- **Then** it is not local-only

Examples: `elstat-puf-catalogue`, `elstat-doc-585819`, `eurostat-prc_hicp_minr`

### PY-LOCAL-003

**a new microdata name is still caught** · [`tests/test_local_only.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_only.py#L36) · tags: unit

- **Given** an ELSTAT microdata dataset name not yet in use
- **When** it is checked
- **Then** it is local-only

### PY-LOCAL-004

**the check refuses a list that includes microdata** · [`tests/test_local_only.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_only.py#L46) · tags: unit

- **Given** a list of public datasets
- **And** a list that also includes puf-hbs-2024
- **When** each is checked
- **Then** the public list passes
- **And** the other raises a LocalOnlyError naming puf-hbs-2024


## LOCK

### PY-LOCK-001

**the hashed lock files match pyproject.toml's pins** · [`tests/test_lock_files.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_lock_files.py#L37) · tags: repository

- **Given** pyproject.toml's base dependencies and extras
- **And** the dev, local and selenium lock files
- **When** each lock file is read
- **Then** every requirement line in it carries a SHA-256 hash
- **And** every base pin and every pin of its extras is locked at the same version
- **And** setuptools is locked, since the project installs without build isolation
- **And** the file's header says it was compiled for each of its extras


## MAP

### PY-MAP-001

**RAS fits both row and column totals where the links allow** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L19) · tags: unit

- **Given** links A→x, A→y and B→y with row totals A 3, B 1 and column totals x 2, y 2
- **When** the weights are fitted by RAS
- **Then** A→x is 2, A→y 1 and B→y 1
- **And** the largest column error is below 1e-8, with one connected group of links

### PY-MAP-002

**RAS with conflicting totals keeps the rows exact and reports the misfit** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L34) · tags: unit

- **Given** two separate link groups whose row and column totals differ
- **And** linked totals that no fit can meet (y wants 1.8 but only B, with 1.0, can give to it)
- **When** the weights are fitted by RAS for each
- **Then** each separate group is scaled to its own row total, with two groups reported and no column error
- **And** for the linked totals, row A still sums exactly to its total
- **And** the largest column error and B's reported misfit are both above 0.5

### PY-MAP-003

**RAS ignores rows and columns without weight** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L58) · tags: unit

- **Given** links where one source row and one target column have zero weight
- **When** the weights are fitted by RAS
- **Then** only the link between the two weighted codes remains

### PY-MAP-004

**a lone subclass takes its published parent's weight** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L70) · tags: unit

- **Given** published weights at class and subclass levels, and the list of COICOP 2018 subclasses
- **When** the subclass weights are worked out
- **Then** a class with a single subclass passes its weight to it, and published subclasses keep theirs
- **And** the two subclasses of an unsplit class get 0

### PY-MAP-005

**the COICOP 2018 table records each link's method and share** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L84) · tags: unit

- **Given** links of four kinds: a single link, links needing RAS, links whose source has no weight, and links with no weights at all
- **When** the old-to-2018 table is built from the two sets of weights
- **Then** the single link is marked "single link"
- **And** a RAS link has share 0.75 and method "RAS on 2025 weights"
- **And** where the source has no weight, the split follows the targets' 2025 weights (share 0.75)
- **And** with no weights at all the split is equal (0.5)
- **And** every source code's shares sum to 1

### PY-MAP-006

**the bridge from the older code lists** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L112) · tags: unit

- **Given** older codes with their labels by year, the newer labels and 2015 spending
- **When** the bridge to the newer list is built
- **Then** a code with the same number and label maps by "same code and label"
- **And** codes whose numbers were reused share the rest of their class by 2015 spending (0.6), never the code already taken
- **And** an older 3-digit group maps whole to its subclass, its method naming the group
- **And** a code with nothing under it is split equally over its group

### PY-MAP-007

**moving a survey to COICOP 2018 keeps each household's total and adds parents** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L151) · tags: unit

- **Given** a made-up two-household survey in an older classification
- **When** it is moved to COICOP 2018
- **And** the result is moved again
- **Then** its classification is "coicop2018"
- **And** every household's total over the leaves is unchanged
- **And** every division equals the sum of its leaves
- **And** the second move returns the same survey

Examples: `2016-columns0`, `2010-columns1`

### PY-MAP-008

**a code with no mapping is refused** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L179) · tags: unit

- **Given** a made-up survey with a code missing from the mapping tables
- **When** it is moved to COICOP 2018
- **Then** a FormatError saying "no mapping" is raised

### PY-MAP-009

**the package's mapping tables add up and chain** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L191) · tags: unit

- **Given** the package's two mapping tables
- **When** they are loaded
- **Then** in each table every source code's shares add up to 1
- **And** every target of the older-codes table is a source in the COICOP 2018 table
- **And** every code in the COICOP 2018 table has five digits

### PY-MAP-010

**exposure counts only what a split decided** · [`tests/test_local_mapping.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_mapping.py#L210) · tags: unit

- **Given** a made-up survey and a table sending 90% of one code to division 01 and 10% to division 02
- **When** the exposure of each division to the split is worked out
- **Then** division 01's is 3/27, the smaller share's part of the code's spending over the division's total
- **And** division 02's is 1.0, since all of it came from the split


## MIGRATE

### PY-MIGRATE-001

**a dry run changes nothing** · [`tests/test_migrate.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_migrate.py#L42) · tags: unit

- **Given** a made-up home with the earlier name's archive, store, config and keyring password
- **When** the migration is run as a dry run
- **Then** its plan includes a rename and reports no problems
- **And** the old archive is still there and no new one exists
- **And** no new config folder or keyring entry is made

### PY-MIGRATE-002

**the migration moves the folders, writes the config and copies the password** · [`tests/test_migrate.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_migrate.py#L59) · tags: unit

- **Given** a made-up home with the earlier name's archive, store, config and keyring password
- **When** the migration is run
- **Then** it reports no problems
- **And** the archive (with its index) and the store are under the new names, and the old archive is gone
- **And** the new config points to the new archive and uses the new user agent, keyring service and password variable, with no "oet" left
- **And** the old config file is kept unchanged
- **And** the password is copied to the new keyring service
- **And** no step of the plan shows the password

### PY-MIGRATE-003

**a target folder that already exists is a problem, not a merge** · [`tests/test_migrate.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_migrate.py#L85) · tags: unit

- **Given** a made-up home where the new archive folder already exists
- **When** the migration is run
- **Then** it reports a problem
- **And** the old archive is left in place


## NOTIFY

### PY-NOTIFY-001

**without email settings a report goes to the outbox** · [`tests/test_notify_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_notify_schedule.py#L16) · tags: unit

- **Given** a configuration with no email settings
- **When** a report titled "hello" is sent
- **Then** it is written to a file in the outbox
- **And** the file starts with the subject line "Subject: [Traceconomics] hello"

### PY-NOTIFY-002

**the Windows scheduled task runs the archive job daily at 13:00, and catches up** · [`tests/test_notify_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_notify_schedule.py#L29) · tags: unit

- **Given** a default configuration and a Windows Python interpreter
- **When** the Task Scheduler XML is written
- **Then** it parses as XML
- **And** its trigger repeats every day
- **And** the task starts when available if a run was missed
- **And** its start boundary is at 13:00
- **And** it runs the archive command with Python's isolated mode ("-I -m traceconomics archive")

### PY-NOTIFY-003

**the example configuration parses** · [`tests/test_notify_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_notify_schedule.py#L49) · tags: unit

- **Given** the repository's config.example.toml
- **When** it is parsed
- **Then** the run time is at hour 13
- **And** email is off
- **And** the archive folder is an absolute path


## OBS

### PY-OBS-001

**a first load, then a revision and a withdrawal** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L66) · tags: integration

- **Given** an archive with one snapshot of Eurostat's HICP monthly indices
- **When** the store is updated
- **And** a second snapshot is archived with Greece's 2026-08 all-items index revised and Cyprus's food series withdrawn
- **And** the store is updated again, queried as of 2026-10-01 and as of now, and then updated once more with nothing new
- **Then** the first update reads 1 snapshot, adds more than 1000 rows and withdraws none
- **And** the second reads 1 snapshot, adds 1 row and withdraws every Cyprus food observation (half the rows stored under its key)
- **And** as of 2026-10-01 Greece's 2026-08 value is "104.12", and as of now "104.20"
- **And** the withdrawn series is missing as of now but present as of 2026-10-01
- **And** the last update reads no snapshot

### PY-OBS-002

**observations carry their publication time, its quality and their status** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L103) · tags: integration

- **Given** an archive with one HICP snapshot whose Eurostat update time is 2026-09-16 23:00 +02:00
- **When** the store is updated
- **Then** Greece's all-items rows are published at 2026-09-16 21:00 UTC, with quality "dataset"
- **And** 2025-12 is "backcast" and 2026-01 "final"

### PY-OBS-003

**an incremental store equals a full rebuild** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L123) · tags: integration

- **Given** an archive with two HICP snapshots
- **When** one store is updated after each snapshot
- **And** another is rebuilt in full from both
- **Then** both hold the same observations, publication time aside

### PY-OBS-004

**two files feed one dataset without withdrawing each other** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L142) · tags: integration

- **Given** an archive with CPI table 07 for 2025 and for 2026, each its own archive dataset
- **When** the store is updated for elstat:cpi07
- **Then** it reads 2 snapshots and withdraws nothing
- **And** December 2025's all-items index comes from both files (as a month of 2025 and as 2026's link month)
- **And** the English label of 01111 is "CEREALS" and the Greek one is missing, since no Greek file is archived

### PY-OBS-005

**table 05 is read from the English file only** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L164) · tags: integration

- **Given** an archive with CPI table 05 in English and in Greek
- **When** the store is updated for elstat:cpi05
- **Then** it reads 1 snapshot
- **And** the 2026-09 twelve-month rate is stored at full precision, as value and as text (0.05049184623573861)

### PY-OBS-006

**an older snapshot arriving late rebuilds the dataset** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L184) · tags: integration

- **Given** a store updated from the newer HICP snapshot
- **When** an older snapshot is archived and the store is updated
- **Then** the dataset is rebuilt, the reason naming the "older snapshot"
- **And** both snapshots are read

### PY-OBS-007

**a parser change rebuilds the dataset** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L200) · tags: integration

- **Given** a store updated from one HICP snapshot
- **When** the Eurostat TSV parser's version changes and the store is updated
- **Then** the dataset is rebuilt, the reason naming the "parser version"
- **And** 1 snapshot is read

### PY-OBS-008

**a store part without a loaded record is dropped** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L216) · tags: integration

- **Given** a store updated from one HICP snapshot
- **And** an extra Parquet part with no record in loaded.jsonl, as if a crash came before logging
- **When** the store is updated
- **Then** the extra part is deleted

### PY-OBS-009

**as-of rows come in a fixed order** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L234) · tags: integration

- **Given** an archive with one HICP snapshot
- **When** the store is updated and read as of now on a 1-thread and a 4-thread connection
- **Then** both give the same keys and periods, in sorted order
- **And** there are more than 1000 rows

### PY-OBS-010

**label files come only from the datasets the store reads** · [`tests/test_observation_store.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_observation_store.py#L258) · tags: integration

- **Given** an archive with a Greek table 07 document and an old original table whose file name the label pattern also matches
- **When** the label files for elstat:cpi07 are listed
- **Then** only the Greek table 07 document is listed


## OETLOCAL

### PY-OETLOCAL-001

**a weights table becomes one row per value, keeping its text** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L34) · tags: unit

- **Given** a made-up weights CSV with a spending column, including a "<20" count and an empty standard error
- **When** it is read as oet-weights
- **Then** a share keeps its text "0.25" and its value 0.25
- **And** the "<20" count keeps its text and has no value
- **And** the reliability is kept as text ("suppressed")
- **And** an empty cell gives no row
- **And** every row has reference period 2016 and spending "purchases"

### PY-OETLOCAL-002

**files from before the spending dimension read as all modes** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L58) · tags: unit

- **Given** a made-up weights CSV without a spending column
- **When** it is read as oet-weights
- **Then** every row's spending is "all"

### PY-OETLOCAL-003

**duplicate rows and missing columns are refused** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L70) · tags: unit

- **Given** a made-up weights CSV with a row repeated
- **And** a made-up groups CSV missing the people_weighted column
- **When** each is read
- **Then** the weights CSV raises a FormatError about a "duplicate"
- **And** the groups CSV raises a FormatError naming people_weighted

### PY-OETLOCAL-004

**archived weights and groups tables reach the store** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L89) · tags: integration

- **Given** made-up weights and groups tables archived under oet-local
- **When** the store is updated from them
- **Then** 11 weights rows and 5 groups rows are added (one standard error is empty)
- **And** the all-households share reads back as 0.25 for 01 in 2016
- **And** the uncovered purchases share reads back as 0.0355

### PY-OETLOCAL-005

**the CSV writes small counts as text and is repeatable** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L114) · tags: unit

- **Given** counts of 19 and 20, and a table with a missing number and a missing text
- **When** the counts are formatted and the table is written twice as CSV with a header
- **Then** 19 is written "<20" and 20 as "20"
- **And** both writes are the same bytes, the header as a comment and missing values as empty cells

### PY-OETLOCAL-006

**a bands file has many periods per series** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L131) · tags: unit

- **Given** a made-up bands CSV with one series over two months
- **And** one with the same month twice
- **When** each is read as oet-bands
- **Then** the first gives rows for 2022-01 and 2022-02
- **And** the second raises a FormatError about a "duplicate"

### PY-OETLOCAL-007

**an income limits file is read per fifth** · [`tests/test_oet_local.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_oet_local.py#L150) · tags: unit

- **Given** a made-up limits CSV for Q1 and Q2, Q2 without a standard error
- **When** it is read as oet-limits
- **Then** Q1's limit is a row with text "7400" and value 7400.0
- **And** Q2's design "unavailable" is a row with text only
- **And** Q2 has no standard error row


## ORIG

### PY-ORIG-001

**the 2005-based file is put on the 2009 base** · [`tests/test_module1_originals.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_originals.py#L24) · tags: unit

- **Given** a made-up 2009 original table on the 2005 base
- **When** it is put on the 2009 base
- **Then** a class's monthly levels average 100 over 2009

### PY-ORIG-002

**a subclass takes its class's row, else its group's, else its division's** · [`tests/test_module1_originals.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_originals.py#L36) · tags: unit

- **Given** a made-up 2010 original table with a class, a group and a division row
- **When** the row for each COICOP 2018 subclass is chosen
- **Then** subclasses take their class's, group's or division's row in that order

### PY-ORIG-003

**old item numbers are never matched to subclasses** · [`tests/test_module1_originals.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_originals.py#L64) · tags: unit

- **Given** a made-up 2010 table where old item 07222 (lubricants) is flat while its class (car fuels) rises 30%
- **When** the table is carried to COICOP 2018
- **Then** COICOP 2018's 07222 (petrol) follows the class: 130.0 in 2010-06
- **And** the class keeps its December 2009 level of 100.0
- **And** 07222 is among the five-digit codes

### PY-ORIG-004

**needing December 2009, a subclass takes only a row that has it** · [`tests/test_module1_originals.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_originals.py#L49) · tags: unit

- **Given** a made-up 2010 original table with a class, a group and a division row
- **And** earlier levels with a December 2009 for the group only
- **When** the row for each subclass is chosen where a December 2009 level is needed
- **Then** the subclass under the group still gets the group's row
- **And** the subclass whose class, group and division have no December 2009 gets none


## PARSE

### PY-PARSE-001

**document links on ELSTAT's CPI page** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L11) · tags: unit

- **Given** a saved copy of ELSTAT's CPI page
- **When** its document links are read
- **Then** there are 6
- **And** they include document 591429 with its full title (SIMS v2.0)

### PY-PARSE-002

**release dates on ELSTAT's calendar** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L24) · tags: unit

- **Given** a saved copy of ELSTAT's release calendar
- **When** its release dates are read
- **Then** the CPI's first two are 2026-01-13 and 2026-02-12
- **And** the HICP's first is 2026-01-13
- **And** the HBS has only 2026-09-25

### PY-PARSE-003

**rows of ELSTAT's microdata catalogue** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L39) · tags: unit

- **Given** a saved copy of ELSTAT's microdata (PUF) catalogue page
- **When** its rows are read
- **Then** they include "Household Budget Survey (HBS) \| 2008 - 2024"
- **And** no row is the table's header

### PY-PARSE-004

**a Eurostat dataflow's last update time** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L52) · tags: unit

- **Given** a saved Eurostat dataflow for prc_hicp_minr
- **When** its last update is read
- **Then** it is "2026-10-16T23:00:00+0200"

### PY-PARSE-005

**release dates on Eurostat's calendar** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L62) · tags: unit

- **Given** a saved copy of Eurostat's release calendar
- **When** its release dates are read
- **Then** they are 2026-10-02, 2026-10-16, 2026-11-04 and 2026-11-18

### PY-PARSE-006

**a Eurostat bulk download URL** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L73) · tags: unit

- **Given** the dataset code prc_hicp_minr
- **When** its bulk URL is made
- **Then** it ends "/data/PRC_HICP_MINR/?format=TSV&compressed=true"

### PY-PARSE-007

**visible text skips scripts and the title** · [`tests/test_parsers.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parsers.py#L83) · tags: unit

- **Given** an HTML page with a title, a script and a paragraph with bold text
- **When** its visible text is taken
- **Then** it is "Hello world"


## PRICES

### PY-PRICES-001

**each year keeps its own December and borrows one only when missing** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L36) · tags: unit

- **Given** CPI table 07 rows for 2012 and 2013 from files with no link month, and 2014 from a file with its own December 2013 on another base
- **When** the CPI blocks are built
- **Then** 2013's block borrows December 2012 (100) from the 2012 file
- **And** 2014's block keeps its own December 2013 (48), not the 2013 file's 110
- **And** 2012's block has no December 2013

### PY-PRICES-002

**two table 07 files for one year are refused** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L53) · tags: unit

- **Given** CPI rows for 2014 from two different files
- **When** the CPI blocks are built
- **Then** a FormatError about "two table 07 files" is raised

### PY-PRICES-003

**the price update is chained through each December** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L73) · tags: unit

- **Given** blocks where 2021 averages 110 and ends at 220, and 2022 and 2023 each rise 10% December to December
- **When** a subclass priced through division 01 is updated from survey 2021 to index year 2024
- **Then** the factor is 220/110 × 1.1 × 1.1, priced through 01 at each step

### PY-PRICES-004

**which index prices each leaf** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L104) · tags: unit

- **Given** a basket with games of chance, education not by level, and suppressed food cells
- **And** a price source with no index for games of chance or education not by level
- **When** the pricing map is made
- **Then** games of chance are dropped, 10501 is priced with 1020, and 01111 with 011, its nearest ancestor that isn't suppressed
- **And** with a source that prices games of chance, they are no longer in the map

### PY-PRICES-005

**weights drop and rescale after price-updating** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L122) · tags: unit

- **Given** a basket with food, games of chance and a flat item, and a source with no index for games of chance
- **When** the 2022 weights are worked out from survey 2021 as final weights
- **Then** games of chance are dropped with their share of 0.1
- **And** food's weight is 0.6 × 2 / (0.6 × 2 + 0.3)
- **And** the weights sum to 1

### PY-PRICES-006

**an item that can't be price-updated is refused** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L141) · tags: unit

- **Given** a basket with an item that has no price index
- **When** the 2024 weights are worked out from survey 2021
- **Then** a FormatError saying there is "no index to price-update" is raised

### PY-PRICES-007

**imputed rent is priced with actual rents even when its cell is small** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L153) · tags: unit

- **Given** a basket whose imputed rent subclasses include a suppressed cell
- **When** the pricing map is made
- **Then** both imputed rent classes are priced with actual rents (0411)

### PY-PRICES-008

**tutoring's fraction and exclusion with a COICOP 2018 survey** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L167) · tags: unit

- **Given** a basket coded in COICOP 2018 with education by level and not by level
- **And** leaves including 10501
- **When** the tutoring fraction is taken and tutoring is excluded with no split
- **Then** the fraction is 10.5's share of 10.1 + 10.2 + 10.5 (0.5)
- **And** all of 10501 is removed and every other leaf is kept as it was

### PY-PRICES-009

**tutoring exclusion with an older survey uses the group's split** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L183) · tags: unit

- **Given** education leaves totalling 0.10, with a tutoring split of 0.5
- **When** tutoring is excluded
- **Then** all of 10501 goes and 0.03 more comes from 10.1 and 10.2, 0.05 in all
- **And** 10.1's and 10.2's leaves shrink in proportion
- **And** food is untouched

### PY-PRICES-010

**a tutoring split of 1 leaves zero, not negative, weights** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L215) · tags: unit

- **Given** education leaves whose shares round badly, with a tutoring split of 1.0
- **When** tutoring is excluded
- **Then** 10101, 10102 and 10200 are exactly 0.0
- **And** every education leaf's whole share is removed
- **And** the leaves left for the engine are only food

### PY-PRICES-011

**tutoring is left out only from 2026** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L241) · tags: unit

- **Given** a basket with tutoring and the option tutoring "excluded"
- **When** the weights are worked out for 2025 and for 2026 from same-year surveys
- **Then** 2025 keeps tutoring
- **And** 2026 drops it (0.1), leaving food at 1.0

### PY-PRICES-012

**HICP blocks keep an item only for years it fully prices** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L287) · tags: unit

- **Given** HICP rows for food over 2014-2015, an item that stops in 2014-12 and one that starts in 2015-12
- **When** the HICP blocks are built
- **Then** the item that stops is in 2014's block but not 2015's
- **And** the item that starts in a December is not in 2015's block
- **And** food's 2015 block holds December 2014 and the twelve months of 2015

### PY-PRICES-013

**a year's ratio is its December-to-December rise** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L84) · tags: unit

- **Given** blocks where 2022 rises 10% December to December
- **When** the year ratio for 2022 is taken for division 01
- **Then** it is 1.1

### PY-PRICES-014

**final weights are updated over one year only** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L94) · tags: unit

- **Given** blocks where 2021 averages 110 and ends at 220
- **When** division 01 is updated from survey 2021 to index year 2022
- **Then** the factor is 2.0: December 2021 over 2021's average, with no year after it

### PY-PRICES-015

**a small tutoring split is covered by tutoring's own leaf alone** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L203) · tags: unit

- **Given** education leaves totalling 0.10, with a tutoring split of 0.1
- **When** tutoring is excluded
- **Then** 10.5 alone covers it, and 10200 keeps its 0.04

### PY-PRICES-016

**leaving tutoring out of an older survey needs its split** · [`tests/test_module1_prices.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_prices.py#L260) · tags: unit

- **Given** a basket with tutoring and the option tutoring "excluded"
- **When** the weights for 2026 are worked out from survey 2023, with no tutoring split given
- **Then** a FormatError says the "tutoring split" is needed


## PUF

### PY-PUF-001

**every era's PUF layout reads the same** · [`tests/test_local_puf.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_puf.py#L77) · tags: integration

- **Given** a synthetic HBS PUF of 120 households of two persons, written in one era's layout and archive format
- **When** the year is read from the archive
- **Then** the person link is the one that era uses
- **And** every household and both persons of each are read, with no household left without persons
- **And** a decimal comma is read as a decimal (weight 1001.0)
- **And** division 01 is 150.0 in all modes and 120.0 in purchases
- **And** 12704 is derived as a total, 6.0 for the first household
- **And** the design is "full"
- **And** the persons' relation and activity are read, 2020's codes taken as the older ones where they mean the same
- **And** every household has ELSTAT's household type "4"
- **And** the classification is "coicop2018" from 2024 and "ecoicop1" before

Examples: `2016-2016-7z-MA04 = household + person number`, `2020-2020-zip-MA04 is the household`, `2023-2023-zip-cluster - household number in MA04`, `2024-2024-zip-cluster + 2 digits of MA04`

### PY-PUF-002

**a total that isn't purchases plus non-monetary spending is refused** · [`tests/test_local_puf.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_puf.py#L114) · tags: integration

- **Given** a synthetic 2016 PUF where one household's division 01 total is off by 1
- **When** it is read
- **Then** a FormatError saying the total "isn't purchases" plus the rest is raised

### PY-PUF-003

**a person without a household is refused** · [`tests/test_local_puf.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_puf.py#L127) · tags: integration

- **Given** a synthetic 2016 PUF with a person whose household doesn't exist
- **When** it is read
- **Then** a FormatError about the person link is raised

### PY-PUF-004

**a year not in the archive says how to add it** · [`tests/test_local_puf.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_puf.py#L140) · tags: integration

- **Given** an empty archive
- **When** the 2030 survey is read
- **Then** a FormatError pointing to "traceconomics import" is raised

### PY-PUF-005

**an activity code unknown to that year is refused** · [`tests/test_local_puf.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_local_puf.py#L151) · tags: integration

- **Given** a synthetic 2016 PUF with a 2020-style activity code
- **When** it is read
- **Then** a FormatError about the ME01 codes is raised


## REFS

### PY-REFS-001

**the bibliography's keys are many and tidy** · [`tests/test_references.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_references.py#L14) · tags: unit

- **Given** the project's bibliography
- **When** its entries are read
- **Then** there are at least 40
- **And** every key is lower-case words joined by hyphens

### PY-REFS-002

**every entry has a title, an author and a way to find it** · [`tests/test_references.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_references.py#L28) · tags: unit

- **Given** the project's bibliography
- **When** each entry is checked
- **Then** it has a title, an author and a URL or DOI
- **And** an entry with a URL has the date it was checked

### PY-REFS-003

**the braces balance** · [`tests/test_references.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_references.py#L44) · tags: unit

- **Given** the bibliography's text
- **When** its braces are counted in order
- **Then** the depth never goes below zero
- **And** it ends at zero

### PY-REFS-004

**missing citation keys are reported** · [`tests/test_references.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_references.py#L59) · tags: unit

- **Given** two keys in the bibliography and one that isn't
- **When** the missing keys are asked for
- **Then** only the unknown key is returned


## REL

### PY-REL-001

**a good release build keeps its files and reports the preview** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L73) · tags: unit

- **Given** a configuration with release builds on and steps that all succeed
- **When** a release build runs
- **Then** it is ok, with an id from the build's UTC time
- **And** the steps run in order: store, series, bands, store-bands, check-v1, check-v1-cpi, check-combos, export, npm-ci, site-check, ui-test, upload, smoke
- **And** the preview address is the build's alias address
- **And** the build folder's SHA256SUMS lists the site files and the outputs
- **And** its release.json records the result ok
- **And** the email says the build is ready for review and gives the promote command for it

### PY-REL-002

**a failed step stops the release build and raises an alert** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L100) · tags: unit

- **Given** steps where check-v1 fails
- **When** a release build runs
- **Then** it fails at check-v1
- **And** no step runs after it, so nothing is uploaded
- **And** the record keeps the tail of the step's log
- **And** an alert email names the failed step

### PY-REL-003

**the upload is a preview version named from the configuration** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L119) · tags: unit

- **Given** a release configuration
- **When** the steps of a build are listed
- **Then** the upload step runs wrangler's "versions upload" through npx without installing
- **And** its preview alias is the lower-cased build id with a "build-" prefix
- **And** it uploads to the worker named traceconomics
- **And** it uploads the site's built files

### PY-REL-004

**release builds turn on the visit-count beacon** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L137) · tags: unit

- **Given** no analytics setting in the environment
- **When** a release step's environment is made
- **Then** TRACECONOMICS_ANALYTICS is "on"

### PY-REL-005

**a failed build can't be promoted** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L149) · tags: unit

- **Given** a build that failed at the series step
- **When** it is promoted to staging
- **Then** the promote is refused
- **And** no promote record is written

### PY-REL-006

**pruning keeps the newest builds and the promoted one** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L184) · tags: unit

- **Given** a configuration that keeps two builds
- **And** a promoted build followed by three more
- **When** the builds are pruned after each build
- **Then** the promoted build and the two newest are left

### PY-REL-007

**the changes since the last release are counted** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L202) · tags: unit

- **Given** an old and a new set of rate outputs, where the new one revises one month by 0.1 points and adds a month
- **When** the changes are computed
- **Then** the latest period is the added month, listed as the one new period, with one new value
- **And** one value was revised, by 0.1 points at most

### PY-REL-008

**only newly stored files that feed the store trigger a release** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L224) · tags: unit

- **Given** a run that stored a HICP file and a calendar page, and found another HICP file unchanged
- **When** the files that feed the store are picked
- **Then** only the stored HICP dataset is listed

### PY-REL-009

**a promote to production deploys the build and checks it on the public address** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L241) · tags: unit

- **Given** a good build, and a configuration whose public address is https://example.org
- **When** it is promoted to production
- **Then** the last command is wrangler's deploy through npx without installing, not a preview upload
- **And** the promote is checked on the public address, and recorded with it

### PY-REL-010

**a promote to an unknown target is refused** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L260) · tags: unit

- **Given** a good build
- **When** it is promoted to "preview", which is not a target
- **Then** the promote is refused
- **And** no promote record is written

### PY-REL-011

**staging and production serve their own builds** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L275) · tags: unit

- **Given** two good builds, the first promoted to production and the second to staging
- **When** the promote records are read
- **Then** production shows the first build and staging the second
- **And** the baseline for the next build is the production build
- **And** the status lists each build with the target it is on
- **And** after three more builds and pruning, both promoted builds are still kept

### PY-REL-012

**a promote record from before targets reads as staging** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L301) · tags: unit

- **Given** an old single promote record
- **When** the promote records are read
- **Then** it shows as the staging build
- **And** it is the baseline

### PY-REL-013

**the browser tests run before the upload and again on the preview** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L316) · tags: unit

- **Given** steps that all succeed
- **When** a release build runs
- **Then** the ui-test step has no BASE_URL, so it tests the built files on a local server
- **And** it runs the full suite, with no --grep
- **And** the smoke step runs only the tests tagged @smoke
- **And** it runs against the build's preview address
- **And** it writes its report into the build's folder

### PY-REL-014

**a build held back by its browser tests publishes nothing and keeps its files** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L339) · tags: unit

- **Given** steps where ui-test fails
- **When** a release build runs
- **Then** it fails at ui-test and nothing is uploaded
- **And** the build folder keeps its site files
- **And** the email says it failed at ui-test, that nothing was published, and points to release retest
- **And** a promote of the build is refused

### PY-REL-015

**a retest runs the remaining steps on the build's own files** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L360) · tags: unit

- **Given** a build held back at ui-test
- **And** a later build's files left in the site folder
- **When** the build is retested
- **Then** ui-test, upload and smoke run, and ui-test sees the held-back build's files
- **And** the build is now ok, with no failed step and a passing retest recorded
- **And** its preview address is the build's alias address
- **And** the email says it passed its retest
- **And** it can then be promoted to staging

### PY-REL-016

**a retest after the upload tests the version already uploaded** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L387) · tags: unit

- **Given** a build that failed at smoke, after its upload
- **When** it is retested
- **Then** only ui-test and smoke run, with no new upload

### PY-REL-017

**a retest refuses what a retest can't fix** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L401) · tags: unit

- **Given** a good build, a build that failed at check-v1, an unknown build id
- **And** a build held back at ui-test whose browser tests have changed since
- **When** each is retested
- **Then** the good build is refused as already passed
- **And** the check-v1 failure is refused with advice to build again
- **And** the unknown id is refused as no release
- **And** the held-back build is refused because the tests are not the ones it ran

### PY-REL-018

**a promote is confirmed when the target serves the build** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L427) · tags: unit

- **Given** a good build and a host that serves each promoted build's files
- **When** it is promoted to production
- **Then** the promote's address is the public address and it is confirmed
- **And** the only address checked was the public address's build metadata for that build

### PY-REL-019

**a promote to production needs the public address** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L463) · tags: unit

- **Given** a good build and a release configuration with no production address
- **When** it is promoted to production
- **Then** the promote is refused, naming production_url
- **And** no step ran, so nothing was uploaded

### PY-REL-020

**the public address is read from the configuration without a trailing slash** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L481) · tags: unit

- **Given** a configuration whose production address ends in a slash
- **When** it is parsed
- **Then** the production address has no trailing slash
- **And** a configuration with no release section has no production address

### PY-REL-021

**the failing browser tests are named from their results file** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L508) · tags: unit

- **Given** a Playwright results file with a passing test, a failing nested test and an error outside the tests
- **When** the failures are read
- **Then** the failing test is named by its file, suite and title, with its error's first line free of colour codes
- **And** the error outside the tests is listed as such
- **And** a missing results file gives no failures

### PY-REL-022

**a browser-test failure email names the tests and the report** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L526) · tags: unit

- **Given** steps where ui-test fails and writes a results file
- **When** a release build runs
- **Then** the record points to the HTML report in the build's folder
- **And** the alert email lists the failing browser tests and the report's path
- **And** after a retest that passes, the record no longer has failures or a report

### PY-REL-023

**a promoted good build uploads its own files and becomes the baseline** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L165) · tags: unit

- **Given** a build that failed at the series step, then a good build
- **When** the good build is promoted to staging
- **Then** the promote records staging and its preview alias address
- **And** the last command uploads that build's own files as a version
- **And** that build, not the failed one, is the baseline for the next build

### PY-REL-024

**a promote is refused while the target serves another build** · [`tests/test_release.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_release.py#L442) · tags: unit

- **Given** a good build, already promoted to production and confirmed there
- **When** it is promoted to staging while the host serves another build
- **Then** the promote is refused, saying the target doesn't serve it
- **And** it waited the confirm interval for the whole confirm time between checks
- **And** the staging record is unconfirmed while production stays confirmed


## SCHED

### PY-SCHED-001

**final weights where the year before is held, else the newest out in January** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L16) · tags: unit

- **Given** surveys 2021 to 2024 and release dates for 2023 and 2024
- **When** rule N is applied to index years 2022 to 2026
- **Then** 2022 to 2025 use the year before's survey as final weights
- **And** 2026 uses survey 2023 as a first estimate, valid from 2026-01, its basis naming 2023's release date

### PY-SCHED-002

**with no survey out in time, the schedule is empty** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L31) · tags: unit

- **Given** only survey 2024, released on 2026-04-01
- **When** rule N is applied to index years 2026 to 2028
- **Then** the schedule is empty, since nothing was out on 2026-01-01

### PY-SCHED-003

**the package's release dates load** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L42) · tags: unit

- **Given** the package's survey release dates
- **When** they are loaded
- **Then** survey 2024 was available on 2026-04-01, on basis "folder"

### PY-SCHED-004

**rule F's fixed lag starts at the first held survey and never revises** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L53) · tags: unit

- **Given** surveys 2008 to 2024
- **When** rule F is applied to index years 2009 to 2026
- **Then** it starts at 2011 with survey 2008
- **And** it ends with 2024, 2025 and 2026 on surveys 2021, 2022 and 2023
- **And** every entry is final

### PY-SCHED-005

**rule F's 2026 equals rule N's first estimate on the package's dates** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L69) · tags: unit

- **Given** surveys 2008 to 2024 and the package's release dates
- **When** rules N and F are applied to index years 2009 to 2026
- **Then** rule N's 2026 is a first estimate
- **And** both use survey 2023 for 2026

### PY-SCHED-006

**rule U uses the same year and stops at the newest survey** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L84) · tags: unit

- **Given** surveys 2008 to 2024
- **When** rule U is applied to index years 2009 to 2026
- **Then** it runs from 2009 on survey 2009 to 2024
- **And** every year uses its own year's survey

### PY-SCHED-007

**a missing survey ends rule F rather than skipping a year** · [`tests/test_module1_schedule.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_module1_schedule.py#L98) · tags: unit

- **Given** surveys 2008, 2009, 2011 and 2012
- **When** rule F is applied to index years 2011 to 2019
- **Then** only 2011 and 2012 are scheduled, since 2013 needs the missing 2010


## SITEDATA

### PY-SITEDATA-001

**every setting gets its files, and the shared ones are there** · [`tests/test_sitedata.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_sitedata.py#L23) · tags: integration

- **Given** the made-up site data generated through the real export
- **When** its files are listed
- **Then** every setting has a series file and a contributions file
- **And** the calculator, availability, official, settings and metadata files and SHA256SUMS are there
- **And** the COICOP labels and the references file are there

### PY-SITEDATA-002

**the country card's two rates are for the same month and agree** · [`tests/test_sitedata.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_sitedata.py#L40) · tags: integration

- **Given** the made-up site data, whose published rates are made from its own overall index
- **When** its official rate file is read
- **Then** our rate and the published one are for the same month
- **And** they differ by no more than the agreement tolerance, and the comparison says they agree
- **And** the two rates the card shows, to one decimal, are equal

### PY-SITEDATA-003

**the made-up baskets take the special paths** · [`tests/test_sitedata.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_sitedata.py#L60) · tags: integration

- **Given** the made-up site data's weights-used downloads
- **When** they are read for three settings
- **Then** a small cell is published in a "_REST" row
- **And** with imputed rent, 0421 is priced with actual rents (0411)
- **And** tutoring (1050), with no index of its own, is priced with secondary education (1020)


## SITEEXP

### PY-SITEEXP-001

**the calculator file rebuilds every preset exactly** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L41) · tags: integration

- **Given** made-up price blocks for 2008 to 2026-09 and baskets for every calculator preset
- **And** the index series built for each preset
- **When** the calculator file is built from 2019 with 12 digits
- **Then** it starts in 2019 and holds one entry per preset
- **And** the B/Q1 weights and the price ratios in the file rebuild that series' published values to 2 decimals for every month from 2019-01
- **And** the 2026 ratios have at most 9 months: months not out yet are left off

### PY-SITEEXP-002

**calculator weights are summed under the index that prices them** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L63) · tags: integration

- **Given** a preset series whose 2020 weights price class 012 with the index of 011
- **When** the preset's 2020 weights are taken for the calculator
- **Then** 012 has no weight of its own
- **And** 011's weight is the sum of the two classes' weights

### PY-SITEEXP-003

**the calculator refuses inputs that don't rebuild the series** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L78) · tags: integration

- **Given** preset series where one published month is changed by 0.5
- **When** the calculator file is built
- **Then** a FormatError saying the inputs "don't rebuild" the series is raised

### PY-SITEEXP-004

**a setting's series file holds the published values on one month axis** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L106) · tags: integration

- **Given** module 1 outputs written for three groups under the default setting
- **And** a standard error for the B Q1-Q5 annual gap in 2015-06
- **When** the series file is made for the default setting
- **Then** group B/Q1's annual rate at 2022-12 on the shared month axis is the series' rate rounded to 1 decimal
- **And** the gap's standard error sits at 2015-06 on that axis
- **And** the first flag is "less certain", with annual rates flagged up to 2011-12
- **And** the file serialises to plain JSON

### PY-SITEEXP-005

**downloads add a CSV of every table only for the default setting** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L142) · tags: integration

- **Given** module 1 outputs written for the default setting and for weights timing "U"
- **When** the download files are written for the non-default setting
- **And** for the default setting, with a checksum file
- **Then** the non-default downloads include the weights-used table as Parquet but not as CSV, and the rates as CSV
- **And** the default downloads also have the weights-used table as CSV
- **And** their checksum file lists the rates CSV and has 8 lines

### PY-SITEEXP-006

**the official annual rate is computed from the levels in two years' files** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L162) · tags: integration

- **Given** two years' CPI files, each holding its own months and the previous December
- **And** ELSTAT's published twelve-month rates for 2026-08 and 2026-09
- **When** the official rate is compared
- **Then** ours and ELSTAT's are both for 2026-09
- **And** ours is computed at full precision from the 2025-09 and 2026-09 levels (5.049184623573844, not 5.0467 from rounded indices)
- **And** both round to 5.0, with sources elstat:cpi07 and elstat:cpi05
- **And** the comparison says they agree

### PY-SITEEXP-007

**a disagreement with the official rate is reported, not hidden** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L188) · tags: integration

- **Given** levels that give 5.0% and a published rate of 5.1% for the same month
- **When** the official rate is compared
- **Then** ours is 5.0 and ELSTAT's 5.1
- **And** the comparison says they disagree, with a difference of -0.1

### PY-SITEEXP-008

**our rate and the published one keep their own months** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L203) · tags: integration

- **Given** levels up to 2026-09 and published rates up to 2026-10
- **When** the official rate is compared
- **Then** ours is for 2026-09 and ELSTAT's for 2026-10
- **And** no comparison is made

### PY-SITEEXP-009

**the official rate refuses a year without the one before** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L220) · tags: integration

- **Given** CPI levels for 2026 only
- **When** the official rate is compared
- **Then** a FormatError is raised

### PY-SITEEXP-010

**one EUR/PPS factor for the year, least bent by rounding** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L231) · tags: integration

- **Given** Eurostat's 2025 EU-SILC income limits for Greece in euros and in PPS, each rounded to a whole unit
- **When** the PPS factor is worked out
- **Then** it is the sum of the euro limits over the sum of the PPS limits (47619 / 55400)
- **And** every limit in PPS times the factor is within 1 euro of the euro limit

### PY-SITEEXP-011

**the income limits file names the missing Eurostat dataset** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L247) · tags: integration

- **Given** a store whose observations hold our own HBS limits but no eurostat:ilc_di01 rows
- **When** the income limits file is made
- **Then** a FormatError naming eurostat:ilc_di01 is raised, not an unknown-column error

### PY-SITEEXP-012

**the PPS factor refuses limits that don't share one** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L270) · tags: integration

- **Given** euro and PPS limits whose ratios differ by more than rounding allows, or limits of different quintiles
- **When** the PPS factor is worked out
- **Then** a FormatError says why: there is no "one factor", or the quintiles "don't match"

Examples: `ratios differ`, `different quintiles`

### PY-SITEEXP-013

**a weights timing "U" series file ends with its surveys** · [`tests/test_export_site.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_export_site.py#L130) · tags: integration

- **Given** module 1 outputs written with weights timing "U"
- **When** the series file is made for that setting
- **Then** it ends in 2024-12, with unit "I24"


## TFIVE

### PY-TFIVE-001

**the real table 05 for September 2026** · [`tests/test_parse_elstat_table05.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat_table05.py#L18) · tags: unit

- **Given** ELSTAT's CPI table 05 as published for September 2026
- **When** it is parsed
- **Then** its last month is 2026-09
- **And** the index runs every month from 1959-01 to 2026-09
- **And** the twelve-month rate runs from 1960-01, with none in the first year
- **And** the 2026-09 rate is the fraction 0.05049184623573861, at full precision
- **And** the 2026-09 index is 128.223356317791, the same level as table 07
- **And** there is no annual average for 2026 or 2027, since December isn't out
- **And** the 2025 annual rate is about 0.024816205454631677

### PY-TFIVE-002

**the published rate is its own index ratio except in eight months** · [`tests/test_parse_elstat_table05.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat_table05.py#L48) · tags: unit

- **Given** the real table 05 for September 2026
- **When** each published twelve-month rate is compared with the ratio of its index levels
- **Then** they agree within 1e-12 except June-December 1999 and June 2001
- **And** each 1999 rate equals the ratio rounded to one decimal, in percent

### PY-TFIVE-003

**a made-up file in table 05's layout parses** · [`tests/test_parse_elstat_table05.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat_table05.py#L92) · tags: unit

- **Given** a made-up table 05 for 1959 to March 1960
- **When** it is parsed
- **Then** its last month is 1960-03
- **And** it has 15 months of index and rates for 1960-01 to 1960-03

### PY-TFIVE-004

**a changed layout is refused** · [`tests/test_parse_elstat_table05.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_parse_elstat_table05.py#L104) · tags: unit

- **Given** a made-up table 05 with one thing changed: another table's title, another base year, another rate header, months out of order, or a title whose last month doesn't match the data
- **When** it is parsed
- **Then** a FormatError is raised

Examples: `change0`, `change1`, `change2`, `change3`, `change4`


## TRES

### PY-TRES-001

**the build's commit is read from git's own files** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L43) · tags: unit

- **Given** a repository whose HEAD points to a branch, laid out one of four ways
- **When** the commit is read
- **Then** without a ref for the branch there is no commit
- **And** with the branch in packed-refs alone, the packed commit is read
- **And** with a loose ref too, the loose ref wins
- **And** with HEAD detached, its commit is read

Examples: `no ref`, `packed only`, `loose wins`, `detached`

### PY-TRES-002

**a worktree checkout is followed to its repository** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L73) · tags: unit

- **Given** a worktree whose .git file points into the main repository, on a branch whose ref is kept there
- **When** the worktree's commit is read
- **Then** it is the branch's commit

### PY-TRES-003

**a browser step sends its results first and its meta file last** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L91) · tags: unit

- **Given** a ui-test step run with a results file and a bucket link
- **When** its test results are sent
- **Then** the result is ok, with the folder named by the build, the step and the step's start time
- **And** the results file is sent first, as playwright.json, then meta.json
- **And** the meta file holds the schema version, build, commit, step, start time, environment and result
- **And** the environment says the data are real

### PY-TRES-004

**a promote check sends its meta file alone** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L115) · tags: unit

- **Given** a promote check with no results file
- **When** its test results are sent
- **Then** the result is ok
- **And** only meta.json is sent

### PY-TRES-005

**sending is off without a link** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L129) · tags: unit

- **Given** a step's test results to send
- **When** they are sent with no bucket link in the environment
- **Then** the result is "off"

### PY-TRES-006

**a release build and its promote send every browser step** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L205) · tags: unit

- **Given** a release build whose browser steps write results files, and uploads that succeed
- **When** the release build runs
- **And** the build is promoted after the repository has moved on
- **Then** the build records the repository's commit
- **And** its ui-test and smoke results are sent, both passed, with that commit
- **And** both uploads are recorded as ok
- **And** the promote check is sent as passed
- **And** it carries the build's commit, not the repository's new one
- **And** its upload is recorded as ok

### PY-TRES-007

**a failed browser step is sent too, and a failed upload is only reported** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L231) · tags: unit

- **Given** uploads that always fail
- **And** a release build where ui-test fails
- **When** the release build runs
- **And** a later build's steps all pass
- **Then** the first build's ui-test results are sent as failed, and nothing after it
- **And** that build fails at ui-test, not at the upload
- **And** its alert email says the test results were not sent to the run history, with the step and the upload's error
- **And** the later build is ok despite the failed uploads

### PY-TRES-008

**a folder with no repository has no commit** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L63) · tags: unit

- **Given** a folder with no git repository in it
- **When** the commit is read
- **Then** there is no commit

### PY-TRES-009

**a failed send is returned, not raised, and never repeats the link's secret** · [`tests/test_testresults.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_testresults.py#L156) · tags: unit

- **Given** a step's test results to send, with a bucket link whose path holds a secret
- **And** one failure: the bucket refuses, the commit is unknown, the link doesn't end in /o/ or start with https://, the upload breaks off with an error that is not an OSError, or the upload's error quotes the address
- **When** they are sent
- **Then** the result is "failed", with an error that says what went wrong
- **And** the error never repeats the link's secret

Examples: `refused`, `unknown commit`, `not ending in /o/`, `not https`, `broken off`, `error quotes the address`


## VONE

### PY-VONE-001

**V1 at the finest detail rebuilds Greece's official HICP** · [`tests/test_v1.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_v1.py#L21) · tags: integration

- **Given** a committed Greek extract of the HICP indices and item weights
- **When** V1 is run
- **Then** the finest-detail run passes
- **And** it covers at least 100 months, its worst annual-rate gap is at most 0.1 and its worst link is off by less than 1e-3

### PY-VONE-002

**V1 catches a broken engine** · [`tests/test_v1.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_v1.py#L39) · tags: integration

- **Given** the Greek extract with food dropped from every year's basket
- **When** the index is chained and compared with the official one
- **Then** the comparison fails


## WIKI

### PY-WIKI-001

**the wiki has its home page and sidebar** · [`tests/test_wiki_pages.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_wiki_pages.py#L41) · tags: repository

- **Given** the hand-written wiki pages in wiki/
- **When** their names are listed
- **Then** they include Home and _Sidebar

### PY-WIKI-002

**every path a wiki page names exists in the repository** · [`tests/test_wiki_pages.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_wiki_pages.py#L51) · tags: repository

- **Given** a hand-written wiki page
- **When** the backticked file and folder names in it are collected (with a slash or a known extension, no placeholders)
- **Then** each one exists: a bare file name anywhere in the repository outside skipped folders, a path under the root, the package, its sources or the site

Examples: `Adding-a-source-or-country.md`, `Architecture.md`, `Design-principles.md`, `Future.md`, `Home.md`, `Test-management-as-code.md`, `Test-strategy.md`, `_Sidebar.md`

### PY-WIKI-003

**every link to another wiki page has a page behind it** · [`tests/test_wiki_pages.py`](https://github.com/agardelakos/traceconomics/blob/1a026f1c019bfe0dd583ec6d21fa4495a8c79a0c/tests/test_wiki_pages.py#L63) · tags: repository

- **Given** a hand-written wiki page
- **When** its links to other wiki pages are collected (not URLs, absolute paths, relative files or anchors)
- **Then** each one has a page in wiki/, or is one of the generated Tests pages

Examples: `Adding-a-source-or-country.md`, `Architecture.md`, `Design-principles.md`, `Future.md`, `Home.md`, `Test-management-as-code.md`, `Test-strategy.md`, `_Sidebar.md`
