# Changelog

All notable changes to this package are documented here. Versions follow [Semantic Versioning](https://semver.org/).

## [0.3.0] - 2026-12-02

### Added

- `pi.zsh` extension, bundled from `@egorlem/pi.zsh` 0.4.0: the native `zsh` tool and the `/zsh` command that toggles the permission gate. One `pi install` now brings the skill, the tool, and the theme.

### Changed

- `zsh-completion` dependency raised from `^1.2.2` to `^1.3.0`; the bundled skill was 1.2.2.
- `package.json` keywords: `zsh` and `zsh-tool` added.

### Documentation

- README: `pi.zsh` row in the contents table and the zsh requirement for the tool.

## [0.2.0] - 2026-11-28

### Added

- `zsh-completion` skill, bundled from `@egorlem/zsh-completion`.

### Changed

- Package renamed to `@egorlem/pi.suit`; repository, homepage, and bug URLs now point at `egorlem/pi.suit`.
- `package.json` description and keywords now describe the whole set — skills, extensions, and themes — instead of the theme only.
- Theme renamed from `guezwhoz` to `gwz` (`themes/gwz.json`). Select `gwz` in `/settings` or pass `--use-theme gwz`. Existing user themes copied as `guezwhoz` keep working under their own name.

### Removed

- `themes/guezwhoz.json`. It is replaced by `themes/gwz.json`; the palette and every color role are unchanged.

### Documentation

- README rewritten as a package overview: what is inside, install, updates and versions. The palette tables, the themed-areas table, and the theme customization guide were removed; the theme is now described as an extra.

## [0.1.1] - 2026-10-21

### Fixed

- Balanced contrast across the palette and harmonized the pastel colors, including reworked thinking-level and diff colors.

## [0.1.0] - 2026-10-20

### Added

- Initial release: dark theme for Pi with a cool pastel palette and a green axis.
- Full coverage of interface, messages, tools, Markdown, syntax highlighting, modes, and HTML export colors.
