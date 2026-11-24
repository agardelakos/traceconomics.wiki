# Mermaid treemap test (temporary, delete after)

Real data from the code-map plan's stage 0 (commit `ef28db8`): 92 Python modules, 42 site files.
Box size: executable statements (Python) or covered lines (site). Colour: the layer that runs most of the
module's lines: blue unit, purple integration, brown repository, pink e2e (Playwright), grey nothing.
Modules per colour: {'e2e': 22, 'integration': 41, 'none': 1, 'unit': 70}.

Check: are labels readable at this size, do the colours show, does pan and zoom help?

```mermaid
treemap-beta
"Back end (Python)"
    "(top level)"
        "__init__.py": 1:::integration
        "__main__.py": 2:::none
        "analytics.py": 118:::integration
        "backfill.py": 215:::integration
        "backup.py": 59:::unit
        "catalog.py": 67:::unit
        "checks.py": 9:::integration
        "cli.py": 696:::unit
        "config.py": 83:::unit
        "heartbeat.py": 23:::unit
        "htmltext.py": 115:::integration
        "job.py": 287:::integration
        "mapping_tables.py": 20:::integration
        "migrate.py": 71:::unit
        "notify.py": 57:::unit
        "quoted_figures.py": 124:::unit
        "release.py": 482:::unit
        "release_decision.py": 107:::unit
        "schedule.py": 70:::unit
        "testresults.py": 73:::unit
    "archive"
        "__init__.py": 2:::integration
        "local_only.py": 20:::unit
        "store.py": 149:::integration
    "engine"
        "__init__.py": 3:::unit
        "chain.py": 79:::unit
        "rates.py": 25:::unit
        "tree.py": 16:::unit
    "export"
        "bibliography.py": 54:::unit
        "calculator.py": 84:::integration
        "labels.py": 59:::unit
        "site.py": 266:::integration
        "skeleton.py": 52:::integration
    "local"
        "bands.py": 164:::unit
        "bootstrap.py": 109:::unit
        "calibration.py": 74:::unit
        "csv_table.py": 16:::unit
        "groups.py": 85:::unit
        "hospital_check.py": 55:::unit
        "inputs.py": 127:::integration
        "mapping.py": 211:::integration
        "mapping_check.py": 110:::unit
        "puf.py": 141:::integration
        "sensitivity.py": 16:::unit
        "shares.py": 65:::unit
        "silc.py": 107:::integration
        "survey_tables.py": 50:::integration
        "tenure_check.py": 57:::unit
        "v2.py": 151:::unit
        "weights.py": 157:::unit
    "module1"
        "attribution.py": 62:::unit
        "availability.py": 108:::integration
        "benchmarks.py": 137:::unit
        "checks.py": 133:::unit
        "combinations.py": 30:::integration
        "combos_check.py": 98:::integration
        "contributions.py": 48:::unit
        "index.py": 72:::integration
        "originals.py": 86:::unit
        "output.py": 192:::integration
        "prices.py": 80:::unit
        "schedule.py": 76:::integration
        "weights_check.py": 34:::unit
        "weights_used.py": 103:::integration
    "module5"
        "cpi.py": 42:::unit
        "hbs.py": 103:::unit
        "questions.py": 60:::unit
        "rebuilds.py": 34:::unit
        "record.py": 63:::unit
        "run.py": 60:::unit
    "references"
        "__init__.py": 29:::integration
    "sources"
        "aade/__init__.py": 17:::integration
        "aade/parse.py": 42:::integration
        "base.py": 137:::integration
        "ec_empl.py": 9:::unit
        "elstat/__init__.py": 195:::integration
        "elstat/calendar_pdf.py": 54:::unit
        "elstat/hbs_tables.py": 92:::unit
        "elstat/history.py": 58:::integration
        "elstat/original07.py": 49:::unit
        "elstat/parse.py": 111:::integration
        "elstat/table05.py": 90:::integration
        "eurostat/__init__.py": 88:::integration
        "eurostat/parse.py": 81:::integration
        "oet_local.py": 36:::integration
        "terms.py": 25:::integration
    "store"
        "build.py": 188:::integration
        "db.py": 10:::unit
        "query.py": 24:::integration
        "registry.py": 33:::integration
    "validate"
        "compare.py": 73:::unit
        "v1.py": 34:::integration
        "v1_cpi.py": 52:::integration
"Front end (site)"
    "src/components"
        "CountryBar.astro (script 0)": 2:::e2e
        "M5CheckCards.astro (script 0)": 2:::e2e
        "SiteHeader.astro (script 0)": 2:::e2e
        "TopicBar.astro (script 0)": 2:::e2e
    "src/layouts"
        "Base.astro (script 0)": 2:::e2e
    "src/lib"
        "analytics.ts": 5:::unit
        "context.ts": 16:::unit
        "data.ts": 116:::unit
        "final-n.mjs": 29:::unit
        "flags.ts": 8:::unit
        "format.ts": 69:::e2e
        "glossary-terms.mjs": 175:::unit
        "glossary.ts": 2:::unit
        "headline.ts": 62:::unit
        "i18n.ts": 25:::unit
        "income.ts": 97:::unit
        "m5-labels.ts": 48:::unit
        "m5-strip.ts": 24:::unit
        "m5.ts": 131:::unit
        "quoted-figures.mjs": 57:::unit
        "references.ts": 70:::unit
        "same-in-both.mjs": 54:::unit
        "sitemap.mjs": 40:::unit
        "structured.ts": 48:::unit
        "topics.ts": 113:::unit
        "twin-terms.mjs": 141:::unit
    "src/lib/engine"
        "calculator.ts": 105:::e2e
        "round.ts": 19:::e2e
    "src/pages"
        "[lang]/[country]/inflation-by-group/calculator.astro (script 0)": 3:::e2e
        "[lang]/[country]/inflation-by-group/explore.astro (script 0)": 3:::e2e
        "[lang]/[country]/inflation-by-group/groups.astro (script 0)": 6:::e2e
        "[lang]/data/[country].astro (script 0)": 9:::e2e
        "[lang]/glossary/index.astro (script 0)": 11:::e2e
    "src/scripts"
        "calculator.ts": 314:::e2e
        "chart.ts": 241:::e2e
        "explore.ts": 591:::e2e
        "finder.ts": 89:::e2e
        "income.ts": 56:::e2e
        "m5-filter.ts": 28:::e2e
        "terms.ts": 29:::e2e
        "theme.ts": 37:::e2e
        "topic-bar.ts": 11:::e2e
classDef unit fill:#1f6feb,color:#ffffff
classDef integration fill:#8250df,color:#ffffff
classDef repository fill:#9a6700,color:#ffffff
classDef e2e fill:#bf3989,color:#ffffff
classDef none fill:#6e7781,color:#ffffff
```
