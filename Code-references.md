# `traceconomics.references`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`3940e8c`](https://github.com/agardelakos/traceconomics/commit/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f).

What the tests run comes from the coverage of commit [`3940e8c`](https://github.com/agardelakos/traceconomics/commit/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f). A test that runs a line doesn't always check it.

[Code reference](Code) · [`traceconomics.references`](#traceconomicsreferences)

<picture><source media="(prefers-color-scheme: dark)" srcset="code-map-references-dark.svg"><img src="code-map-references-light.svg" alt="Stacked bars: the lines of each module of references, by status" width="880"></picture>

| Module | Lines | unit | integration | imported | none |
|---|--:|--:|--:|--:|--:|
| \_\_init\_\_.py | 29 | 10% | 86% |  | 3% |

## `traceconomics.references`

[src/traceconomics/references/__init__.py](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py)

The bibliography: every source the published numbers and their method rely on.

`references.bib` is BibTeX (biblatex style, UTF-8). The build checks that
every cited key exists here; reading the keys needs no BibTeX library.

- class `Entry` ([source](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py#L19)): One bibliography entry: its type, key and the names of its fields. · tests: integration 1
- `text()` ([source](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py#L27)): The bibliography file's text. · tests: unit 2, integration 3
- `entries()` ([source](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py#L33)): Every bibliography entry, by key. · tests: integration 2
- `missing(cited)` ([source](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py#L50)): The cited keys that aren't in the bibliography, sorted. · tests: unit 2, integration 8

**Tests:** 29 lines with code: run by unit tests 3, by integration tests only 25, imported only 0, no test 1 (lines [45](https://github.com/agardelakos/traceconomics/blob/3940e8ceff1d3b0a8ffb0f825d89ef7f1b0a3b5f/src/traceconomics/references/__init__.py#L45)).

<details><summary>Test cases that run it: unit 4, integration 8</summary>

Unit:

- [PY-BIBEXP-002](Tests-pytest#py-bibexp-002) the project's bibliography parses completely
- [PY-COMBO-008](Tests-pytest#py-combo-008) the published metadata has LF line endings
- [PY-REFS-003](Tests-pytest#py-refs-003) the braces balance
- [PY-REFS-004](Tests-pytest#py-refs-004) missing citation keys are reported

Integration:

- [PY-CLI-036](Tests-pytest#py-cli-036) module1 run computes the chosen settings and writes their files
- [PY-EXPORT-001](Tests-pytest#py-export-001) the first series is exported from the store with its metadata
- [PY-MAP-017](Tests-pytest#py-map-017) the mapping tables are rebuilt from the correspondence, the HICP weights and the surveys
- [PY-SITEDATA-001](Tests-pytest#py-sitedata-001) every setting gets its files, and the shared ones are there
- [PY-SITEEXP-004](Tests-pytest#py-siteexp-004) a setting's series file holds the published values on one month axis
- [PY-SITEEXP-005](Tests-pytest#py-siteexp-005) downloads add a CSV of every table only for the default setting
- [PY-SITEEXP-013](Tests-pytest#py-siteexp-013) a weights timing "U" series file ends with its surveys
- [PY-SITEEXP-015](Tests-pytest#py-siteexp-015) the downloads are written on one thread, and the connection gets its thread count back

</details>
