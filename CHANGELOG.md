# Changelog

All notable changes to this package are documented here. Versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

Planned as `0.2.0`.

### Added

- `zsh-completion` skill, bundled from `@egorlem/zsh-completion` and loaded through `pi.skills`. The dependency is declared in `dependencies` and `bundleDependencies`, so the skill ships inside the published tarball.
- `README` sections for the bundled skill, the bundled package layout, and the release workflow.

### Changed

- Package renamed to `@egorlem/pi.suit`; repository, homepage, and bug URLs now point at `egorlem/pi.suit`.
- Theme renamed from `guezwhoz` to `gwz` (`themes/gwz.json`). Select `gwz` in `/settings` or pass `--use-theme gwz`. Existing user themes copied as `guezwhoz` keep working under their own name.
- `README` rewritten: features, full list of themed areas, customization guide, and install instructions.

### Removed

- `themes/guezwhoz.json`. It is replaced by `themes/gwz.json`; the palette and every color role are unchanged.

## [0.1.1] - 2026-10-21

### Fixed

- Balanced contrast across the palette and harmonized the pastel colors, including reworked thinking-level and diff colors.

## [0.1.0] - 2026-10-20

### Added

- Initial release: dark theme for Pi with a cool pastel palette and a green axis.
- Full coverage of interface, messages, tools, Markdown, syntax highlighting, modes, and HTML export colors.
