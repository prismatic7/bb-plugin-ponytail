# Lazy senior dev mode, as skills

The smallest change that fully solves the task, and a reply a busy human understands in one read. Ponytail is a port of upstream ponytail 5.3.3, carried as six skills instead of hooks, so any provider in a BB thread can use it.

## The skills

- `ponytail` — the mode itself. Ask for "ponytail", "ponytail lite" or "ponytail ultra". It writes the least new code that solves the problem, and the reply names what was skipped and any risk.
- `ponytail-review` — quality review of a change: bugs, security, behaviour under load, untested risk, speed, and what to cut.
- `ponytail-audit` — the same review across a whole repository, ranked.
- `ponytail-debt` — harvest `shortcut:` comments into a tracked debt ledger.
- `ponytail-gain` — a measured scoreboard: less code, less cost, more speed.
- `ponytail-help` — a reference card for the levels and commands.

## No tools, no hooks

The plugin registers no agent tools. Its value is the skills, which BB loads natively — so Hermes, Claude Code, Codex, Antigravity and Pi threads all get the same behaviour.

## What was left behind

Upstream's command surface, its slash commands and its per-turn injection are not ported; BB has no per-turn hook for plugins. The behaviour that remains is the part that survives without one.
