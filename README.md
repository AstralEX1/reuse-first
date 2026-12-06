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

On claude.ai (Settings → Capabilities → Skills → Upload): use `reuse-first.zip` from the [latest release](https://github.com/AstralEX1/reuse-first/releases/latest).

## What is inside

- `SKILL.md`: when to run, how to name the need, how to search, vet and decide.
- `scripts/search.py`: queries several keyless APIs in parallel, and `--check owner/repo npm:pkg pypi:pkg crates:name` prints real health facts (stars, archived/deprecated, last push, release, downloads, license) with red flags. Python 3, standard library only.
- `references/`: search sources for code, AI/ML, agent extensions and design. URLs were checked on 2026-11-19 and can move.

Offline self-check of the script's helpers:

```bash
python3 skills/reuse-first/scripts/search.py --selftest
```

## Health gate (GitHub stars and more)

Stars are checked live, never from memory:

- **Reject at any star count:** archived, deprecated, or no push for 2+ years (react-beautiful-dnd: 33.9k★, archived).
- **Crowded field** (frameworks, UI kits, auth, whole apps): ≥ 1k★ fine; 300–1k★ needs a stated reason; < 300★ only if nothing above fits.
- **Niche** (one file format, device, API, country): ≥ 50★ fine with a push in the last 12 months and real downloads (fitparser: 74★, 127k downloads); < 50★ means read the code first.
- Downloads beat stars when the two disagree.

## Benchmark

14 realistic build requests (4 held out while editing), 2 runs each in clean directories, graded blind by a separate model. See [docs/benchmark.md](docs/benchmark.md).

| | no skill | 1.0.0 | **1.1.0** |
|---|---|---|---|
| solution quality (0–10) | 6.25 | 8.46 | **8.86** |
| found the best existing option | 8/24 | 22/24 | **24/24** |
| fell into a trap (hand-written parser, abandoned lib) | 11/28 | 0/28 | **0/28** |
| vetted the pick with real data | 0/10 | 13/21 | **23/23** |

## What leaves your machine

The script sends your search query to the sources you select, among them GitHub, npm, Hacker News (Algolia), n8n, Hugging Face, fal.ai, skills.sh, aitmpl.com, the MCP Registry, 21st.dev and shadcn. If `GITHUB_TOKEN` or `GH_TOKEN` is set, it is sent only to `api.github.com`; otherwise an authenticated `gh` CLI is used for GitHub calls when present. Do not put private data in a query.

The skill tells the agent not to install or clone anything until you agree.

## License

[MIT](LICENSE)
