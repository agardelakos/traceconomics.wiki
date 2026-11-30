# `traceconomics.references`

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`da384a8`](https://github.com/agardelakos/traceconomics/commit/da384a8c9ee5904e33d1e3a8779204efb7f7d877).

What the tests run, module by module: [Code map: `traceconomics.references`](Code-map-references).

[Code reference](Code) · [`traceconomics.references`](#traceconomicsreferences)

## `traceconomics.references`

[src/traceconomics/references/__init__.py](https://github.com/agardelakos/traceconomics/blob/da384a8c9ee5904e33d1e3a8779204efb7f7d877/src/traceconomics/references/__init__.py)

The bibliography: every source the published numbers and their method rely on.

`references.bib` is BibTeX (biblatex style, UTF-8). The build checks that
every cited key exists here; reading the keys needs no BibTeX library.

- class `Entry` ([source](https://github.com/agardelakos/traceconomics/blob/da384a8c9ee5904e33d1e3a8779204efb7f7d877/src/traceconomics/references/__init__.py#L19)): One bibliography entry: its type, key and the names of its fields.
- `text()` ([source](https://github.com/agardelakos/traceconomics/blob/da384a8c9ee5904e33d1e3a8779204efb7f7d877/src/traceconomics/references/__init__.py#L27)): The bibliography file's text.
- `entries()` ([source](https://github.com/agardelakos/traceconomics/blob/da384a8c9ee5904e33d1e3a8779204efb7f7d877/src/traceconomics/references/__init__.py#L33)): Every bibliography entry, by key.
- `missing(cited)` ([source](https://github.com/agardelakos/traceconomics/blob/da384a8c9ee5904e33d1e3a8779204efb7f7d877/src/traceconomics/references/__init__.py#L50)): The cited keys that aren't in the bibliography, sorted.
