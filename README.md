# Skills

[![skills.sh](https://skills.sh/b/amikofalvy/skills)](https://skills.sh/amikofalvy/skills)

Public [Agent Skills](https://agentskills.io) by Andrew Mikofalvy. Each skill is a folder under [`skills/`](skills) holding a `SKILL.md`. They work with Claude Code, Codex, Cursor, Gemini CLI and any other agent that reads Agent Skills.

## Install

Install every skill in this repo with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add amikofalvy/skills
```

Or install just one:

```sh
npx skills add amikofalvy/skills --skill hacs-to-marketplace-readme
```

To install by hand instead, copy a skill's folder into your agent's skills directory, for example `.claude/skills/` or `.agents/skills/`.

## Skills

| Skill | What it does |
|---|---|
| [`hacs-to-marketplace-readme`](skills/hacs-to-marketplace-readme/SKILL.md) | Rewrites a Home Assistant custom integration, card, theme or template README from HACS install steps to the built-in Marketplace that replaced HACS in Home Assistant 2026.11. It adds the one-click My Home Assistant button that also works on older versions, Marketplace steps that use the real UI labels, a collapsed HACS section for older versions, and markers that keep the install steps off the Marketplace page. It also checks the links and labels against Home Assistant's sources. |

### Using `hacs-to-marketplace-readme`

From the root of your Home Assistant repository, ask your agent something like:

> Update the install instructions in this README for the Home Assistant Marketplace.

It has been used on theOrakle/mill#14 (merged), agittins/bermuda#916, nielsfaber/scheduler-component#572, greghesp/ha-bambulab#2453 (merged) and Clooos/Bubble-Card#2746.

## License

[MIT](LICENSE)
