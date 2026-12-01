# My Skills

Design skills for Claude, taken from the article
["This Claude Skill Changed Web Design Forever"](https://createwithaihub.com/articles/this-claude-skill-changed-web-design-forever-i-wish-someone-showed-me-this-befor).
The repo is set up as a Claude Code plugin marketplace, so you can install the skills on any computer with two commands.

## What is inside

| Plugin | Skills | What it does |
| --- | --- | --- |
| `web-design-taste` | 1 | **Taste Skill** (`design-taste-frontend`) by Leonxlnx. Stops the generic "AI website" look: picks a real visual direction, fonts and layout, then checks the page in a browser. |
| `apple-design-web` | 1 | **Apple Design** by Emil Kowalski. Apple-style fluid motion for the web: springs, drag and swipe gestures, interruptible transitions, translucent materials, typography. |
| `art-and-skill-tools` | 2 | Anthropic's **algorithmic-art** (seeded p5.js generative backgrounds) and **skill-creator** (turn your own design into a skill). |
| `mengto-web-design` | 102 | Meng To: landing pages, WebGL effects, GSAP scroll and hover animations. |
| `mengto-3d` | 35 | Meng To: Three.js 3D scenes, water, materials, models, lighting. |
| `mengto-ui` | 7 | Meng To: UI controls, liquid glass, checks against generic AI design. |
| `mengto-codex` | 20 | Meng To: agent workflows (video to prompt, page capture, animation tuning). |
| `mengto-game-development` | 30 | Meng To: playable Three.js games. |
| `mengto-game-combat` | 6 | Meng To: combat animation and skill VFX. |
| `mengto-illustration` | 14 | Meng To: SVG illustration styles. |
| `mengto-media` | 7 | Meng To: motion design and HTML video reels. |
| `mengto-video-editing` | 7 | Meng To: short videos and making-of films. |
| `mengto-workflow` | 5 | Meng To: general agent workflows. |

For the article's web design setup, install these five: `web-design-taste`, `apple-design-web`, `art-and-skill-tools`, `mengto-web-design` and `mengto-3d`.

## Install in Claude Code (do this on each laptop)

Open Claude Code and run:

```
/plugin marketplace add ZaidAlsalmu/my-skills
```

Then install the plugins you want, for example:

```
/plugin install web-design-taste@zaid-skills
/plugin install apple-design-web@zaid-skills
/plugin install art-and-skill-tools@zaid-skills
/plugin install mengto-web-design@zaid-skills
/plugin install mengto-3d@zaid-skills
```

Restart Claude Code after installing. To get updates later, run `/plugin marketplace update zaid-skills`.

## Install in claude.ai (web and desktop app)

The `claude-ai-uploads/` folder has ready-made ZIP files. In claude.ai, open
**Settings → Capabilities → Skills**, choose to upload a skill, and pick one ZIP.
Skills you add there show up wherever you log in to claude.ai.

## Sources and licenses

| Source | Version copied | License |
| --- | --- | --- |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `952435f` (2026-11-27) | MIT |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `cdc447a` (2026-11-29) | MIT |
| [anthropics/skills](https://github.com/anthropics/skills) | `e4bb5d9` (2026-11-16) | Apache 2.0 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | `93b6c19` (2026-11-29) | MIT |

Each plugin folder keeps its original license file.
