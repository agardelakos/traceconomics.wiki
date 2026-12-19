# Code map: `traceconomics.references`

> Generated, do not edit. Made from the code map (which tests run each line) on every update of the wiki; a correction goes into the tests or the code, and this page follows.

Made from commit [`5886451`](https://github.com/agardelakos/traceconomics/commit/5886451b01b9af33e930f09f1914bbefc1fb36de).

What the tests run comes from the coverage of commit [`5886451`](https://github.com/agardelakos/traceconomics/commit/5886451b01b9af33e930f09f1914bbefc1fb36de). A test that runs a line doesn't always check it.

[Code map](Code-map) · [Code reference: `traceconomics.references`](Code-references) · [`traceconomics.references`](#traceconomicsreferences)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-references-dark.svg"><img src="code-map-references-light.svg" alt="Stacked bars: the lines of each module of references, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 30 | 10% | 87% |  | 3% |

## `traceconomics.references`

[docs](Code-references#traceconomicsreferences) · [src/traceconomics/references/__init__.py](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/references/__init__.py)

- class `Entry` · tests: integration 1
- `text` · tests: unit 2, integration 3
- `entries` · tests: integration 2
- `missing` · tests: unit 2, integration 8

**Tests:** 30 lines with code: run by unit tests 3, by integration tests only 26, imported only 0, no test 1 (lines [46](https://github.com/agardelakos/traceconomics/blob/5886451b01b9af33e930f09f1914bbefc1fb36de/src/traceconomics/references/__init__.py#L46)).

<details><summary>Test cases that run it: unit 4, integration 8</summary>

Unit:

- [PY-BIBEXP-002](Tests-pytest#py-bibexp-002) the project's bibliography parses completely
- [PY-COMBO-008](Tests-pytest#py-combo-008) the published metadata has LF line endings
- [PY-REFS-003](Tests-pytest#py-refs-003) the braces balance
- [PY-REFS-004](Tests-pytest#py-refs-004) missing citation keys are reported

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) group-inflation run computes the chosen settings and writes their files
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>
