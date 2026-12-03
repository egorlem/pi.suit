# pi.suit — a set of resources for the [Pi](https://pi.dev) agent

One `pi install` instead of installing each package separately.

## What's inside

A collection of what I use in Pi. It ships as a single npm package: the skill and the extension come in as dependencies, and the theme is a file under `themes/`.

| Component | Type | What it does |
| --- | --- | --- |
| [`zsh-completion`](https://github.com/egorlem/agent-skills/tree/master/skills/zsh-completion) | skill | Generates, updates, and verifies native zsh completions (`_command`). |
| [`pi.zsh`](https://github.com/egorlem/pi.zsh) | extension | Adds a native `zsh` tool: no bash wrapper, no double parsing, plus the `/zsh` settings command. |
| `gwz` | theme | Dark palette. |

## Install

```bash
pi install npm:@egorlem/pi.suit
```

The skill is available as `/skill:zsh-completion` and requires zsh with `compinit`. The extension registers the `zsh` tool and the `/zsh` command and requires zsh 5.0.8 or newer. Open `/settings`, choose **Theme**, and select `gwz`. For a single run: `pi --use-theme gwz`.

## Updates and versions

New component versions ship with `pi.suit` releases. Update the set:

```bash
pi update --extensions
```

Version `0.x`: names, contents, and structure may change.

## Extra: the `gwz` theme

A dark palette in cool pastels with a green axis. I use it across tools; in `pi.suit` it comes as an extra.

![gwz theme preview](https://raw.githubusercontent.com/egorlem/ultima.workspace/9fd678e50feb9af3b8d5b93260bbfb5d2746d35b/demos/pi-theme-v-0.1.1.png)

---
Maintained by [Egor Lem](https://egorlem.com/). Licensed under **WTFPL Ver. III** (see [LICENSE](https://egorlem.com/wtfpl.txt) for details).
