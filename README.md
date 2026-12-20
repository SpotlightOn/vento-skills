# Vento Skills

[![version](https://img.shields.io/github/v/tag/SpotlightOn/vento-skills?label=version)](https://github.com/SpotlightOn/vento-skills/tags)
[![license](https://img.shields.io/github/license/SpotlightOn/vento-skills?label=license)](LICENSE)
![ventojs](https://img.shields.io/badge/ventojs-2.4.x-ffc107)

Agent skills for [Vento.js](https://vento.js.org) template engine (`.vto` files).

Vento looks like Twig/Jinja/Nunjucks but differs in critical ways: only `{{ }}`
delimiters exist (`{% %}` does **not** work), there is no `macro` tag (use
`function` + `import`/`export`), pipes use `|>`, and autoescaping is off by
default. These skills are written against the Vento source and verified with
the actual engine.

## Available skills

- `vento` — General Vento.js development: syntax reference, Twig→Vento translation, tags/pipes/filters, engine configuration, Node/TS integration pattern (`env.run`/`includes`/data flow), and anti-patterns (no custom loaders/wrappers/TS-side template pre-mapping). Bundles `scripts/check-templates.js`, a static linter that catches Twig syntax and structural errors in `.vto` files (optionally compiles them with the real engine)
- `vento-debugging` — Diagnose rendering problems and cryptic errors, silent undefined variables, path resolution issues, cache staleness; includes debugging techniques
- `vento-migrations` — Upgrade between Vento versions: v1→v2 breaking changes (async API, plugin signatures, path renames) and adopting 2.x features

## Installation

```bash
npx skills add SpotlightOn/vento-skills
```

Then load the skill matching your task, or let your agent discover it via the
skill descriptions.

## Sources

Skill contents were derived from the official docs and verified by executing
templates against the real engine (tokenizer behavior, error messages, tag
semantics).
