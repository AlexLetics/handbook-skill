# handbook — operations handbook skill for Claude Code

A Claude Code skill that writes and keeps current an **operations handbook**: the document a person needs to run, repair and rebuild a product on a day when no coding agent is available.

It covers components and an architecture sketch, where things live, accounts and permissions, a secrets map (names and locations, never values), troubleshooting by symptom, step-by-step runbooks, an emergency guide with a one-page printable emergency card, security points, the features in plain language, and what the owner must be able to do without AI.

## Principles
- **Evidence, not advice.** Every command, path and setting carries its source (a file, a script, or an answer the user confirmed). What cannot be proven becomes a listed gap — never a plausible guess.
- **Never a secret value.** `.env` files and key files are never read; secrets are documented by name, location and how to replace them.
- **Read-only.** The skill writes only into its handbook folder; it never deploys, restarts or changes anything.
- **One language per project.** On the first run the skill asks: German or English. File names follow the choice (`docs/handbuch/` or `docs/handbook/`). Switch later with `--lang`.
- **Stack-agnostic.** It reads what the project records about itself (registry, manifests, CI, docs, a codebase map if present).

Optional: diagrams rendered with the `archify` skill when installed (Mermaid otherwise), and screenshots via a browser tool — for provider dashboards the user logs in themselves; the skill only looks.

## Install
Copy (or clone) this folder to your Claude Code skills directory:

```
git clone https://github.com/AlexLetics/handbook-skill ~/.claude/skills/handbook
```

For a single project, use `.claude/skills/handbook/` inside the repository instead.

## Use
```
/handbook                 first run (asks for the language) or refresh
/handbook --refresh       refresh only what changed since the last run
/handbook emergency       only the emergency guide and the emergency card
/handbook <chapter>       one chapter, e.g. secrets, troubleshooting
/handbook --lang de|en    choose or switch the language
```

Run it once as soon as something is live, then after every deploy or infrastructure change.

## Files
- `SKILL.md` — the orchestration: language, safety rules, writers, diagrams, screenshots, verification.
- `chapters.md` — the brief for each chapter: file names (English/German), templates, sources, refresh routing.

## License
MIT — see `LICENSE`.
