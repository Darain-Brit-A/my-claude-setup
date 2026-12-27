# My Claude setup

The instructions, plugins and skills I use with Claude Code.

**Web page:** https://darain-brit-a.github.io/my-claude-setup/

## Files

- [CLAUDE.md](CLAUDE.md): my global instructions. Goes in `~/.claude/CLAUDE.md`.
- [settings.json](settings.json): plugins, marketplaces and preferences. Environment values, hooks and plugin keys are removed. Merge it into your own file; do not overwrite.

## Skills

| Skill | What it does |
| --- | --- |
| [caveman](https://github.com/JuliusBrussee/caveman) | Short replies that save tokens. Used on every reply. |
| [graphify](https://github.com/Graphify-Labs/graphify) | Knowledge graph of a codebase. Used for codebase work. |
| [browser-use](https://github.com/browser-use/browser-harness) | Direct control of a real browser. |
| [hallmark (local copy)](https://github.com/Nutlope/hallmark) | Same skill as the hallmark plugin. |
| [ppt-master](https://github.com/hugohe3/ppt-master) | Editable PowerPoint decks from documents. |

Install these by following each repository's instructions.

## Plugins

### Code

| Plugin | What it does |
| --- | --- |
| [ponytail](https://github.com/DietrichGebert/ponytail) | Keeps code small and avoids over-building |
| [superpowers](https://github.com/anthropics/claude-plugins-official) | Workflows for planning, debugging and testing |
| [mattpocock-skills](https://github.com/anthropics/claude-plugins-official) | TypeScript and engineering practice skills |
| [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | Guidelines against common LLM coding mistakes |
| [agent-skills](https://github.com/addyosmani/agent-skills) | Production engineering skills |
| [ecc](https://github.com/affaan-m/ECC) | Large set of agents, commands and skills |

### Design

| Plugin | What it does |
| --- | --- |
| [hallmark](https://github.com/Nutlope/hallmark) | New pages that do not look generated |
| [impeccable](https://github.com/pbakaus/impeccable) | Design, critique and polish of frontends |
| [unslop](https://github.com/heydamir/unslop) | Removes the AI-generated look from a UI |
| [taste-skill](https://github.com/Leonxlnx/taste-skill) | Better visual taste and copy |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI and UX styles, palettes and components |
| [astryx](https://github.com/meta/astryx) | Astryx design system skill |
| [21st](https://github.com/21st-dev/magic-mcp) | UI component search and generation |

### Video and graphics

| Plugin | What it does |
| --- | --- |
| [animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | Animation styles for explainer videos |
| [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Video and motion graphics |
| [pixelfx](https://github.com/patch-gg/pixelfx) | Pixel visual effects |

### Other

| Plugin | What it does |
| --- | --- |
| [brag](https://github.com/latent-spaces/brag) | The brag skill |

## Install the plugins

Run inside Claude Code, one line at a time.

```text
/plugin marketplace add DietrichGebert/ponytail
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin marketplace add addyosmani/agent-skills
/plugin marketplace add https://github.com/affaan-m/ECC.git
/plugin marketplace add Nutlope/hallmark
/plugin marketplace add pbakaus/impeccable
/plugin marketplace add heydamir/unslop
/plugin marketplace add Leonxlnx/taste-skill
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin marketplace add meta/astryx
/plugin marketplace add 21st-dev/magic-mcp
/plugin marketplace add artemnovitckii/claude-animation-skills
/plugin marketplace add lemomo-ai/lemo-opuscar
/plugin marketplace add patch-gg/pixelfx
/plugin marketplace add latent-spaces/brag
/plugin install ponytail@ponytail
/plugin install superpowers@claude-plugins-official
/plugin install mattpocock-skills@claude-plugins-official
/plugin install andrej-karpathy-skills@karpathy-skills
/plugin install agent-skills@addy-agent-skills
/plugin install ecc@ecc
/plugin install hallmark@hallmark
/plugin install impeccable@impeccable
/plugin install unslop@heydamir
/plugin install taste-skill@taste-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
/plugin install astryx@astryx
/plugin install 21st@21st-dev
/plugin install animation-skills@claude-animation-skills
/plugin install lemo-opuscar@lemolab
/plugin install pixelfx@pixelfx
/plugin install brag@brag
```

## Credits

Skills and plugins belong to their authors. This repo only links to them. Check each license before use.
