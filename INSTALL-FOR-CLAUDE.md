# Install reuse-first (instructions for an agent)

Goal: install the skill `reuse-first` v1.1.0 for the user (1) locally for Claude Code and (2) in their claude.ai account. Ask the user before overwriting anything that differs.

## 1. Local (Claude Code)

Preferred, as a plugin (updates via the marketplace):

```
claude plugin marketplace add AstralEX1/reuse-first
claude plugin install reuse-first@astralex-reuse-first
```

(If already added: `claude plugin marketplace update astralex-reuse-first` then `claude plugin update reuse-first@astralex-reuse-first`.)

Or as a plain user skill: download `reuse-first.zip` from https://github.com/AstralEX1/reuse-first/releases/latest, check its SHA-256 against `reuse-first.zip.sha256` in the same release, back up any existing `~/.claude/skills/reuse-first`, then unzip so that `~/.claude/skills/reuse-first/SKILL.md` exists. Don't install both ways at once (duplicate skill).

Verify: `python3 ~/.claude/skills/reuse-first/scripts/search.py --selftest` prints `selftest ok` (plugin path: under `~/.claude/plugins/`), and a new Claude Code session lists `reuse-first`.

## 2. claude.ai account

Upload `reuse-first.zip` (the folder `reuse-first/` with `SKILL.md` at its root) in claude.ai → Settings → Capabilities → Skills → Upload skill. If an older `reuse-first` exists there, replace it. This step needs the user's logged-in browser: either the user clicks it, or you drive their browser if you have a browser tool; never ask for their password.

## Same files on the user's VPS

`/root/skill-handoff/reuse-first/` holds the identical `reuse-first.zip`, its `.sha256`, and the unpacked folder.
