# guezwhoz for Pi

A dark-only theme for the [Pi coding agent](https://pi.dev), built around a cool pastel palette and a green axis. It keeps messages, tool output, diffs, and syntax highlighting readable through long sessions while letting secondary information recede into the background.

- **Dark-only.** One carefully tuned appearance instead of a light/dark pair.
- **Pastel palette, green axis.** Cyan drives accents, green marks success and structure, pink signals errors.
- **Complete coverage.** Messages, tools, diffs, Markdown, syntax highlighting, thinking levels, scrollbars, and HTML exports.
- **No dependencies.** A single JSON theme distributed as a Pi package.
- **Current release.** `v0.1.1`.

![guezwhoz theme preview](https://raw.githubusercontent.com/egorlem/ultima.workspace/9fd678e50feb9af3b8d5b93260bbfb5d2746d35b/demos/pi-theme-v-0.1.1.png)

## Install

```bash
pi install npm:@egorlem/pi.suit
```

## Enable

Open `/settings`, choose **Theme**, and select `gwz`. To try it for a single run without changing the saved setting:

```bash
pi --use-theme gwz
```

The theme is dark-only. If Pi follows your terminal's appearance, select `gwz` as the dark theme in `/settings`.

## Palette

| Role | Color |
| --- | --- |
| Background | `#1D1D1D` |
| Panels | `#212121` |
| Elevated surfaces | `#222A26` |
| Sunken surfaces | `#24262C` |
| Text | `#D9D9D9` |
| Muted text | `#808080` |
| Cyan accent | `#58D6CE` |
| Blue | `#5AA0D6` |
| Green | `#7AD694` |
| Violet | `#9A90E0` |
| Yellow | `#B7D074` |
| Pink | `#E85181` |

## What gets themed

| Area | Examples |
| --- | --- |
| Interface | Backgrounds, borders, selection, search matches, scrollbars |
| Messages | User and custom messages, thinking text and thinking levels |
| Tools | Tool titles, output, pending/success/error backgrounds, diffs |
| Markdown | Headings, links, quotes, inline code, code blocks |
| Syntax | Keywords, strings, comments, functions, numbers, types, variables |
| Modes | Bash mode, thinking levels from off to max |
| HTML export | Page and card backgrounds |

Pi's [theme schema](https://pi.dev/schemas/theme.schema.json) defines the full list of supported roles.

## Bundled skill

The package also ships the [`zsh-completion`](https://www.npmjs.com/package/@egorlem/zsh-completion) skill. It is declared under `dependencies` and `bundleDependencies`, so npm includes it in the tarball, and `pi.skills` points at `./node_modules/@egorlem/zsh-completion/SKILL.md`. To pick up a newer skill release, bump the dependency version and publish the package again.

## Customize

The theme is a JSON file with reusable colors in `vars` and role assignments in `colors`:

```json
{
  "name": "gwz",
  "vars": {
    "bg": "#1d1d1d",
    "accentCyan": "#58D6CE"
  },
  "colors": {
    "accent": "accentCyan",
    "border": "accentCyan"
  }
}
```

To make a personal variant:

1. Copy `themes/gwz.json` to `~/.pi/agent/themes/my-gwz.json`.
2. Change `name` to `my-gwz` so it matches the filename and does not collide with the package theme.
3. Adjust colors in `vars` or reassign roles in `colors`.
4. Select `my-gwz` in `/settings`.

Pi hot-reloads the active user theme from `~/.pi/agent/themes/<name>.json`. If you load a theme from another location, run `/reload` after changing it.

## Accessibility

The palette targets WCAG 2.1 AA. One deliberate exception is muted text `#808080` at 4.3:1 against the background instead of 4.5:1: it should recede into the background and not compete with useful information.

---
Maintained by [Egor Lem](https://egorlem.com/). Licensed under **WTFPL Ver. III** (see [LICENSE](https://egorlem.com/wtfpl.txt) for details).
