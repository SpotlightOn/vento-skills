# Changelog

All notable changes to these skills are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions use
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- README badges for version, license and tested VentoJS version.

### Changed

- Skill metadata now includes `tested_ventojs` (2.4.0-2.4.2).

## [0.8.0] - 2026-12-20

First versioned release.

### Added

- `vento`, `vento-debugging` and `vento-migrations` skills.
- `evals/evals.json` for every skill.
- `metadata.version` in every `SKILL.md`.
- Release workflow that creates a GitHub release on `v*` tags.

### Changed

- vento: the `default` example now shows that the variable must be printed.
- vento-debugging: description covers regex errors and stale renders.
- vento-debugging: `Invalid regular expression` is attributed to a stray
  closing tag, verified on ventojs 2.4.0-2.4.2.
- vento-migrations and api reference: npm module paths corrected to
  `core/errors.js` and `plugins/mod.js`.

### Removed

- The unverified warning that `default` inside a layout block fails to
  compile, and the corresponding linter rule `E007`.
