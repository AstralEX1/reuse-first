# reuse-first

An [Agent Skill](https://agentskills.io) for Claude Code and other agents that read `SKILL.md`.

Before the agent builds something new, it checks whether it already exists: GitHub, package registries, Hugging Face, skill, plugin and MCP marketplaces, UI component registries, n8n templates and Show HN. It then gives one verdict and finishes the job:

- **Reuse** a maintained project that covers most of the need.
- **Adapt** someone's code or tool, if the license allows it.
- **Compose** existing parts and write only the glue.
- **Build**, after naming the gap in the closest candidate.

The check is proportional: about a minute for most tasks, deeper only for big builds. It is skipped for bug fixes, one-liners and pure questions.

## Install

With the [skills](https://skills.sh) CLI:

```bash
npx skills add AstralEX1/reuse-first
```

With GitHub CLI (`gh skill` is in preview):

```bash
gh skill install AstralEX1/reuse-first reuse-first
```

As a Claude Code plugin, inside Claude Code:

```text
/plugin marketplace add AstralEX1/reuse-first
/plugin install reuse-first@astralex-reuse-first
```

Or copy `skills/reuse-first/` into `~/.claude/skills/`.

## What is inside

- `SKILL.md`: when to run, how to name the need, how to search, vet and decide.
- `scripts/search.py`: queries several keyless APIs in parallel. Python 3, standard library only.
- `references/`: search sources for code, AI/ML, agent extensions and design. URLs were checked on 2026-11-19 and can move.

Offline self-check of the script's helpers:

```bash
python3 skills/reuse-first/scripts/search.py --selftest
```

## What leaves your machine

The script sends your search query to the sources you select, among them GitHub, npm, Hacker News (Algolia), n8n, Hugging Face, fal.ai, skills.sh, aitmpl.com, the MCP Registry, 21st.dev and shadcn. If `GITHUB_TOKEN` or `GH_TOKEN` is set, it is sent only to `api.github.com`. Do not put private data in a query.

The skill tells the agent not to install or clone anything until you agree.

## License

[MIT](LICENSE)
