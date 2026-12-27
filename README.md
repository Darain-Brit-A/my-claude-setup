# My Claude setup

The instructions, plugins and skills I use with Claude.

**Web page:** https://darain-brit-a.github.io/my-claude-setup/

## Files

- [CLAUDE.md](CLAUDE.md): my global instructions. Goes in `~/.claude/CLAUDE.md`.
- [settings.json](settings.json): Claude Code plugins, marketplaces and preferences. Environment values, hooks and plugin keys are removed. Merge it into your own file; do not overwrite.

## Which one to use

| If | Use |
| --- | --- |
| Small and simple projects | andrej-karpathy-skills |
| You want the agent to control everything | superpowers |
| You want to control everything yourself | mattpocock-skills |
| For everything | ecc |

## Plugins and skills

Includes plugins from Claude Code and from my claude.ai account. Entries without a link have no source link here.

### Code

**[ponytail](https://github.com/DietrichGebert/ponytail)**

Makes the agent write the smallest solution that works.<br>
Prefers the standard library over new dependencies.<br>
Can review a diff or a whole repo for bloat.<br>
Good against over-engineering.

**[superpowers](https://github.com/obra/superpowers)**

A full working method for the agent.<br>
Brainstorms and writes a plan before coding.<br>
Uses test-driven development and careful debugging.<br>
Can hand tasks to subagents and review them.

**[mattpocock-skills](https://github.com/mattpocock/skills)**

Engineering skills you call when you want them.<br>
Questions your idea until the spec is clear.<br>
Covers TDD, code review and domain modelling.<br>
You stay in charge of each step.

**[andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)**

One short set of coding rules.<br>
Keeps changes small and focused.<br>
Makes the agent state its assumptions.<br>
Asks for a clear check that the work is done.

**[agent-skills](https://github.com/addyosmani/agent-skills)**

Production engineering skills from spec to ship.<br>
Covers testing, security, performance and CI.<br>
Includes reviewer and auditor agents.<br>
Useful when code must hold up in real use.

**[ecc](https://github.com/affaan-m/ECC)**

A very large kit of agents, commands and skills.<br>
Has reviewers and build fixers for many languages.<br>
Adds hooks, rules and planning workflows.<br>
Covers almost any kind of task.

**security-audit-skill**

Security review of code, APIs and services.<br>
Can check one change or a whole codebase.<br>
Looks for vulnerabilities and explains them.<br>
Full audits run only when asked.

**[caveman](https://github.com/JuliusBrussee/caveman)**

Short replies with no filler.<br>
Uses fewer tokens per answer.<br>
Code, commands and errors stay exact.<br>
Also has small coding workflow skills.

**[graphify](https://github.com/Graphify-Labs/graphify)**

Turns a folder into a knowledge graph.<br>
Reads code, docs, papers, images and videos.<br>
Shows how files and ideas connect.<br>
Saves searching through files again.

**[vercel](https://github.com/vercel/vercel-plugin)**

Guides for building and deploying on Vercel.<br>
Covers Next.js, AI SDK and functions.<br>
Helps with env variables and domains.<br>
Also covers building agents.

### Research and data

**[apify](https://github.com/apify/apify-claude-code-plugin)**

Web scraping with ready-made Apify Actors.<br>
Gets data from websites and social media.<br>
Helps build your own Actors.<br>
Needs an Apify account.

**[exa](https://github.com/exa-labs/exa-mcp-server)**

Web search made for AI agents.<br>
Fetches full page content.<br>
Runs research with several steps.<br>
Good for finding current information.

### Design

**[frontend-design](https://github.com/anthropics/claude-plugins-official)**

Anthropic's frontend design skill.<br>
Picks a clear visual direction.<br>
Writes working UI code.<br>
Avoids the usual generic AI look.

**[design](https://github.com/anthropics/knowledge-work-plugins)**

Helpers for designers.<br>
Design critique and accessibility review.<br>
UX writing and research summaries.<br>
Handoff notes for developers.

**[hallmark](https://github.com/Nutlope/hallmark)**

Designs new websites and pages.<br>
Blocks the usual AI design habits.<br>
Gives each build its own direction.<br>
Can also audit or redesign a page.

**[impeccable](https://github.com/pbakaus/impeccable)**

Improves the quality of frontends.<br>
Commands for critique, audit and polish.<br>
Detects common design mistakes.<br>
Works on websites and apps.

**[unslop](https://github.com/heydamir/unslop)**

Fixes UI that looks AI-made.<br>
Corrects spacing, color, icons and type.<br>
Finds a direction from the product itself.<br>
Works on React, Tailwind, HTML and CSS.

**[taste-skill](https://github.com/Leonxlnx/taste-skill)**

Builds and reviews distinctive websites.<br>
Gives each brief its own art direction.<br>
Writes plain interface copy.<br>
Checks the result in a browser.

**[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**

A searchable UI and UX library.<br>
Styles, color palettes and font pairs.<br>
Supports React, Vue, Flutter and more.<br>
Also does banners, brands and slides.

**[astryx](https://github.com/meta/astryx)**

Connects the agent to the Astryx design system.<br>
Used when building or changing UI.<br>
Helps choose components and themes.<br>
Works through the astryx command.

**[21st](https://github.com/21st-dev/magic-mcp)**

Finds UI components on 21st.dev.<br>
Gets their code into your project.<br>
Helps explore and review UI.<br>
Includes the 21st MCP server.

### Video, graphics and sound

**[animation-skills](https://github.com/artemnovitckii/claude-animation-skills)**

Sixteen animation styles for reels.<br>
Includes PS2, Minecraft, Vox and more.<br>
No video footage needed.<br>
Animations are made with code.

**[lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)**

Makes short films entirely in code.<br>
Many art styles, such as watercolor.<br>
The agent directs, draws and scores.<br>
Good for explainers and promos.

**[pixelfx](https://github.com/patch-gg/pixelfx)**

Pixel art effects written as code.<br>
Hundreds of ready-made effects.<br>
Exports sprite sheets for games.<br>
Can also create new effects.

**video-shotcraft**

Cinematic product videos with Remotion.<br>
Captures real pages from your app.<br>
Uses shot cards and a promo template.<br>
Syncs cuts to music and sound.

**[brag](https://github.com/latent-spaces/brag)**

Turns your project into a launch video.<br>
Reads the project code directly.<br>
Adds music and motion.<br>
Also writes text to share with it.

**anidoodle**

Drawings and animations made with code.<br>
Offers 32 visual styles.<br>
Adds scores, narration and subtitles.<br>
Also gives drawing lessons.

**earshot**

Creates sound for apps, games and videos.<br>
Clicks, footsteps, rain and many more.<br>
Can build a soundtrack from licensed recordings.<br>
Useful when no audio file is at hand.

**moneyprinterturbo**

Makes a finished video from a topic.<br>
Also works from your own script.<br>
Adds voice-over and stock footage.<br>
Uses the MoneyPrinterTurbo tool.

**[youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill)**

Eleven skills for running a YouTube channel.<br>
Scripts, titles and thumbnails.<br>
Finds where viewers stop watching.<br>
Cuts Shorts and plans the week.

**blender-skills**

95 Blender guides in one skill.<br>
Modelling, materials and lighting.<br>
Rigging and animation.<br>
Also covers game assets.

### Documents and browser

**[ppt-master](https://github.com/hugohe3/ppt-master)**

Makes editable PowerPoint decks.<br>
Starts from PDF, DOCX, URL or Markdown.<br>
Uses real shapes and charts.<br>
Can fill your own template.

**[browser-use](https://github.com/browser-use/browser-harness)**

Controls a real browser.<br>
Clicks, types and takes screenshots.<br>
Useful for testing and site tasks.<br>
A local skill, not a plugin.

## Install the Claude Code plugins

Run inside Claude Code, one line at a time. These cover the Claude Code plugins only.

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
