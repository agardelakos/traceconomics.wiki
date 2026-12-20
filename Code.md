# Code reference

> Generated, do not edit. Made from the code's docstrings on every update of the wiki; a correction goes into the docstring, and this page follows.

Made from commit [`af9c2d9`](https://github.com/agardelakos/traceconomics/commit/af9c2d992f8752efffff1a78c1bbce87f52228f9). Every module of the `traceconomics` package, with what its docstrings say. A page per package lists each module's docstring and its public functions and classes, each linked to its source line at that commit. Only what has no leading underscore is listed; the tests require a docstring on all of it.

Which tests run each part is the [code map](Code-map), part of the [testing showcase](Testing-showcase).

| Package | What it is for | Modules | Public functions, classes and methods |
|---|---|--:|--:|
| [Top-level modules](Code-top-level) | The modules directly in the package: the command line, the job, releases. | 22 | 130 |
| [`traceconomics.archive`](Code-archive) | The raw archive: every source file exactly as received, kept for good. | 3 | 25 |
| [`traceconomics.consistency`](Code-consistency) | Consistency of official figures: checks whether the official figures add up. | 7 | 33 |
| [`traceconomics.data`](Code-data) | The package's reference data files (TOML and CSV), read through `importlib.resources`. | 1 | 0 |
| [`traceconomics.engine`](Code-engine) | The aggregation engine: weights and item price indices in, an aggregate index out. | 4 | 16 |
| [`traceconomics.export`](Code-export) | Published files: what the website and downloads read. | 6 | 30 |
| [`traceconomics.group_inflation`](Code-group_inflation) | Inflation by household group, built from the store and the local weights. | 15 | 99 |
| [`traceconomics.local`](Code-local) | Code that reads microdata and therefore runs only on the owner's machine. | 19 | 117 |
| [`traceconomics.references`](Code-references) | The bibliography: every source the published numbers and their method rely on. | 1 | 4 |
| [`traceconomics.sources`](Code-sources) | Source adapters: how each publisher's files are found and fetched. | 16 | 62 |
| [`traceconomics.store`](Code-store) | The observation store: a cache of every parsed value, rebuilt from the raw archive. | 5 | 13 |
| [`traceconomics.validate`](Code-validate) | Checks of our arithmetic against official figures. | 4 | 12 |
