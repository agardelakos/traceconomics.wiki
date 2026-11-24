# `traceconomics.export`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`d173134`](https://github.com/agardelakos/traceconomics/commit/d1731348e25553c4f44f9e1f6b588feb27a744a0).

What the tests run comes from the coverage of commit [`d173134`](https://github.com/agardelakos/traceconomics/commit/d1731348e25553c4f44f9e1f6b588feb27a744a0). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.export`](#traceconomicsexport) · [`traceconomics.export.bibliography`](#traceconomicsexportbibliography) · [`traceconomics.export.calculator`](#traceconomicsexportcalculator) · [`traceconomics.export.labels`](#traceconomicsexportlabels) · [`traceconomics.export.site`](#traceconomicsexportsite) · [`traceconomics.export.skeleton`](#traceconomicsexportskeleton)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-export-dark.svg"><img src="code-map-export-light.svg" alt="Stacked bars: the lines of each module of export, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| bibliography.py | 54 | 59% | 11% | 22% | 7% |
| calculator.py | 84 |  | 79% | 17% | 5% |
| labels.py | 59 | 73% |  | 27% |  |
| site.py | 269 |  | 84% | 16% | <1% |
| skeleton.py | 52 |  | 65% | 31% | 4% |

## `traceconomics.export`

[src/traceconomics/export/__init__.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/__init__.py)

Published files: what the website and downloads read.

_No lines with code._

## `traceconomics.export.bibliography`

[src/traceconomics/export/bibliography.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py)

The bibliography as plain data for the website: every entry's fields, LaTeX markup taken off.

```text
<out>/v1/references.json   {key: {entrytype, author, title, ...}} for every entry (`entrytype`
                           is BibTeX's @type; a report's own `type` field is kept as `type`)
```

The site formats a reference from these fields; it never parses BibTeX. Only the markup the
bibliography uses is undone: braces that protect case, \\\_ and \\&amp;, and -- for an en dash.

- `plain(value)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L38)): A field's value as plain text: escapes and case-protecting braces off, dashes as Unicode, spaces collapsed. · tests: unit 2, integration 1
- `parse(src)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L45)): {key: {field: value}} for every entry of a BibTeX text, with BibTeX's @type as `entrytype`. · tests: unit 2, integration 1
- `export(out)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L75)): Write the bibliography to `<out>/v1/references.json` and return the file's path. · tests: integration 1

**Tests:** 54 lines with code: run by unit tests 32, by integration tests only 6, imported only 12, no test 4 (lines [35](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L35), [64–65](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L64-L65), [69](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/bibliography.py#L69)).

<details><summary>Test cases that run it: unit 2, integration 1</summary>

Unit:

- [PY-BIBEXP-001](Tests-pytest#py-bibexp-001) fields are read through nested braces with LaTeX markup removed
- [PY-BIBEXP-002](Tests-pytest#py-bibexp-002) the project's bibliography parses completely

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.export.calculator`

[src/traceconomics/export/calculator.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py)

The personal calculator's inputs: everything the browser needs to rebuild a preset's index.

The browser only chains and rebases; every method choice is already made here:

```text
presets  {group: {year: {division: {pricing code: weight}}}}
         each year's weights, price-updated as the series uses them, summed by the index
         that prices them (the "pricing code": an item's own index, or the ancestor or
         substitute the method prices it with). A month's link is the weighted average of
         price ratios, so summing weights that share a ratio changes nothing, and no cell
         smaller than its pricing code is shipped.
ratios   {year: {pricing code: [P(month) / P(December before), one per month]}}
         from that year's own price block, with the engine's fallback to the nearest
         ancestor already applied, so the browser never compares index levels across blocks.
```

A user's own basket keeps each year's mix inside a division and replaces the division shares,
so untouched sliders give back the preset exactly. `rebuild` is the reference for the browser
engine: the export refuses to write a file it can't turn back into the published series.

- `preset_weights(s, years)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L40)): {year: {pricing code: weight}} for one series (the division is the code's first two digits). · tests: integration 4
- `ratios(series, blocks, years)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L56)): {year: {pricing code: monthly ratios to the link month}} for every code the presets use. · tests: integration 3
- `rebuild(weights, ratio, first_year, base_year)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L79)): The index (base\_year = 100, unrounded) from calculator inputs: what the browser computes. · tests: integration 3
- `compact(weights, ratio)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L103)): The file layout: one list of pricing codes, then arrays that refer to it by position. · tests: integration 2
- `build_checked(series, blocks, first_year)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L123)): The smallest number of significant digits (from 8) whose file rebuilds every preset exactly. · tests: integration 1
- `build(series, blocks, first_year, digits)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L134)): The calculator file, checked against its own published index. · tests: integration 3

**Tests:** 84 lines with code: run by unit tests 0, by integration tests only 66, imported only 14, no test 4 (lines [94](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L94), [129–131](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/calculator.py#L129-L131)).

<details><summary>Test cases that run it: integration 4</summary>

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-001](Tests-pytest#py-siteexp-001) the calculator file rebuilds every preset exactly
- [PY-SITEEXP-002](Tests-pytest#py-siteexp-002) calculator weights are summed under the index that prices them
- [PY-SITEEXP-003](Tests-pytest#py-siteexp-003) the calculator refuses inputs that don't rebuild the series

</details>

## `traceconomics.export.labels`

[src/traceconomics/export/labels.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/labels.py)

Names of the spending categories (COICOP 2018 codes) in English and Greek, for the site.

Official wording only, never our own translation, from two sources in order:

1. EU Vocabularies, ECOICOP version 2 (the EU's COICOP 2018), in English and Greek: the EU's
  official translation, in normal case at every level. Its labels start with the dotted
  notation ("01.1.1.1 Cereals (ND)") and may end with a marker of the kind of product:
  (ND) non-durable, (SD) semi-durable, (D) durable, (S) service; in Greek (ΜΔΑ), (ΗΔΑ),
  (ΔΑ), (Υ). The notation and the marker are taken off the name; the marker is kept apart.
2. ELSTAT's household budget survey table 1.03 (COICOP 2018 from 2024), English and Greek
  files, for codes the first source lacks. ELSTAT writes higher levels in capitals, which in
  Greek drops the accents; such a name is replaced by its single child's name when the two
  are the same words (e.g. 01.3 and 01.3.0), and refused otherwise.

A code with no name from either source stops the export: a missing label is an error, not a
blank on the page. ELSTAT's CPI files aren't used: their names are all in capitals.

- `clean(label)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/labels.py#L43)): (name, kind) from a label: notation and marker taken off. · tests: unit 3, integration 1
- `eu_vocabularies(path)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/labels.py#L56)): {code: {en, el, kind, source}} from the EU Vocabularies ECOICOP version 2 labels CSV. · tests: unit 2, integration 1
- `hbs_table(path)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/labels.py#L73)): {code: label} from a table 1.03 in the 2024+ layout (code in column 3, name in column 4). · tests: unit 2, integration 1
- `build(codes, eu_path, hbs_en, hbs_el)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/labels.py#L94)): {code: {en, el, kind, source}} for every code in `codes`; fails on any without a name. · tests: unit 2, integration 1

**Tests:** 59 lines with code: run by unit tests 43, by integration tests only 0, imported only 16, no test 0.

<details><summary>Test cases that run it: unit 3, integration 1</summary>

Unit:

- [PY-LABELS-001](Tests-pytest#py-labels-001) a label loses its notation and keeps its kind
- [PY-LABELS-002](Tests-pytest#py-labels-002) EU vocabulary names come first, and ELSTAT capitals take the single child's name
- [PY-LABELS-003](Tests-pytest#py-labels-003) a name only in capitals, or a missing name, stops the export

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there

</details>

## `traceconomics.export.site`

[src/traceconomics/export/site.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py)

The website's data files, from module 1's outputs: small, per option setting, ready to fetch.

```text
<out>/v1/gr/m1/latest/
    series/<setting>.json        every group's index, rates, error bands and the Q1-Q5 gaps
    contributions/<setting>.json each division's contribution to each group's annual rate
    calculator.json              the personal calculator's inputs (`calculator`)
    downloads/<setting>/<table>.{parquet,csv}
                                 Parquet for every table; CSV for the index and the rates,
                                 and for every table of the default setting (all of it as
                                 CSV would be about 1 GB: the full set is a release file)
    availability.json            which periods each option covers, what is greyed out, and why
                                 (the per-series detail is in each series file's footnotes, and
                                 in full in downloads/availability.json)
    metadata.json                dimensions, units, sources, licence, input manifest
    settings.json                the settings, their file names and labels' keys
    official.json                the official CPI's latest annual rate, the context the site
                                 shows next to the groups' rates: ours from ELSTAT's index
                                 levels and ELSTAT's published one, compared (`official_rate`)
    income-limits.json           each income fifth's upper limit in euros, ours (from the household
                                 budget survey) and Eurostat's (EU-SILC), with years, standard
                                 errors and PPS (`income_limits_file`)
    household-types.json         each household type's share of households, newest survey year
    SHA256SUMS                   a checksum for every file above
<out>/v1/labels/coicop18.json    the spending categories' names in English and Greek (`labels`)
<out>/v1/references.json         the bibliography, for the site's source lists (`bibliography`)
```

A &lt;setting&gt; is `<spending>_<imputed rent>_<price source>_<weights timing>_<tutoring>`, e.g.
`purchases_excluded_cpi_N_priced` (the default). Values are the published, rounded ones
(`value_text`): what a reader sees is what a download holds.

Series arrays run over one month axis per file (`start` to `end`), with null where a value
doesn't exist. Only aggregates are written: nothing here comes from a single household.

- `slug(setting)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L59)): A setting's name in file names: its option values joined by underscores, in `OPTION_KEYS` order. · tests: integration 3
- `bands(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L87)): {(setting slug, grouping, group, unit): {period: se}} from the newest error-band file. · tests: integration 1
- `series_file(con, setting, se, footnotes)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L110)): One setting's series file: each group's index, rates and standard errors, and the Q1-Q5 gaps. · tests: integration 3
- `contributions_file(con, setting)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L186)): One setting's contributions file: each division's contribution to each group's annual rate, by month. · tests: integration 1
- `downloads(con, setting, folder)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L201)): Write one setting's tables to `folder` as Parquet, and as CSV for the index, the rates and the default setting. · tests: integration 3
- `official_rate(blocks, published)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L233)): The official CPI's annual rate in its latest month: ours, and ELSTAT's published one. · tests: integration 5
- `published_rates(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L279)): ELSTAT's twelve-month rates of the overall CPI (table 05), as published: "YYYY-MM" -&gt; fraction. · tests: integration 1
- `official_file(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L294)): `official_rate` on the CPI in the store. · tests: integration 1
- `pps_factor(eur, pps)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L312)): Euros per purchasing power standard, from one year of Eurostat's limits in both units. · tests: integration 3
- `income_limits_file(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L326)): Each income fifth's upper limit, ours and Eurostat's, for the site's Groups page. · tests: integration 2
- `household_types_file(store_con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L411)): Each household type's share of households and its surveyed households, for the Groups page. · tests: integration 1
- `checksums(root)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L442)): Write `SHA256SUMS` in `root`, one line per file below it in path order, and return its path. · tests: integration 3
- `label_sources(archive)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L455)): (EU Vocabularies labels, newest HBS table 1.03 in English, the same year in Greek). · tests: integration 1
- `used_codes(con)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L473)): Every category code the site's files name. · tests: integration 1
- `export(store_con, archive, outputs, out, *, with_downloads, log, blocks, baskets)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L489)): Write the site's data from module 1's outputs folder (`traceconomics module1 run`) and the store. · tests: integration 1
- `export_m5(outputs, out, log)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L575)): Copy the consistency checks (`traceconomics module5 run`) to the site's data, as written. · tests: integration 2

**Tests:** 269 lines with code: run by unit tests 0, by integration tests only 226, imported only 42, no test 1 (lines [502](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/site.py#L502)).

<details><summary>Test cases that run it: integration 13</summary>

Integration:

- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-006](Tests-pytest#py-siteexp-006) the official annual rate is computed from the levels in two years' files
- [PY-SITEEXP-007](Tests-pytest#py-siteexp-007) a disagreement with the official rate is reported, not hidden
- [PY-SITEEXP-008](Tests-pytest#py-siteexp-008) our rate and the published one keep their own months
- [PY-SITEEXP-009](Tests-pytest#py-siteexp-009) the official rate refuses a year without the one before
- [PY-SITEEXP-010](Tests-pytest#py-siteexp-010) one EUR/PPS factor for the year, least bent by rounding
- [PY-SITEEXP-011](Tests-pytest#py-siteexp-011) the income limits file names the missing Eurostat dataset
- [PY-SITEEXP-012](Tests-pytest#py-siteexp-012) the PPS factor refuses limits that don't share one
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-014](Tests-pytest#py-siteexp-014) the consistency checks reach the site's data as written, with their checksums
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>

## `traceconomics.export.skeleton`

[src/traceconomics/export/skeleton.py](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/skeleton.py)

The first published series: Greece's all-households HICP, rebuilt by our engine.

This proves the whole path (raw archive -&gt; store -&gt; engine -&gt; published file
-&gt; website) on a series whose right answer is known. It is the official HICP
rebuilt from Eurostat's own sub-indices and item weights at the finest
published detail; it is not yet the inflation-by-income-group series, which
needs our own household weights.

Writes two files:
  gr\_hicp\_all\_households.csv   one row per month: our index and annual rate,
  next to the official ones
  gr\_hicp\_all\_households.json  what the numbers are, their sources
  (bibliography keys), licence and attribution

- `export(con, out_dir)` ([source](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/skeleton.py#L65)): Write the rebuilt all-households HICP for Greece (CSV) and its metadata (JSON) to `out_dir`; return both paths. · tests: integration 1

**Tests:** 52 lines with code: run by unit tests 0, by integration tests only 34, imported only 16, no test 2 (lines [74](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/skeleton.py#L74), [77](https://github.com/agardelakos/traceconomics/blob/d1731348e25553c4f44f9e1f6b588feb27a744a0/src/traceconomics/export/skeleton.py#L77)).

<details><summary>Test cases that run it: integration 1</summary>

Integration:

- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata

</details>
