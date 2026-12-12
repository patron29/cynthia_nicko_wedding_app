# SKILLS.md — cynthia_nicko_wedding_app skills system index

Single-page guest photo-share app for Cynthia & Nicko's wedding (August 29, 2025): guests upload photos/videos, browse a shared gallery, and leave guestbook messages. One self-contained `index.html` (990 lines) backed by the live Firebase project `cynthia-nicko-wedding`.
Start here, then read the rules in `.skills/rules/` before editing.
Think of this file as the table of contents: the entry point to
everything an agent needs for this repo.

## What `.skills/` holds

- [`.skills/config.yaml`](.skills/config.yaml) — system config: project and
  version, inventory of rules/agents/prompts paths, pre-submit gates,
  schedules, and protected paths.
- [`.skills/rules/`](.skills/rules) — always-on working rules (see below).
- [`.skills/agents/`](.skills/agents) — task agents:
  - [code-reviewer](.skills/agents/code-reviewer.md) — review gate
  - [test-generator](.skills/agents/test-generator.md) — test author
  - [refactor-specialist](.skills/agents/refactor-specialist.md) — safe refactors
  - [security-auditor](.skills/agents/security-auditor.md) — security checklist audit
- [`.skills/prompts/`](.skills/prompts) — reusable prompts:
  - [adr-generator](.skills/prompts/adr-generator.prompt.md) — draft a new ADR
  - [bug-analysis](.skills/prompts/bug-analysis.prompt.md) — diagnose a bug
  - [cynthia_nicko_wedding_app](.skills/prompts/skills/cynthia_nicko_wedding_app.md) — project-level skill playbook

## How rules, agents, and prompts are used

- **Rules** apply to every change: follow
  [coding-standards](.skills/rules/coding-standards.md),
  [testing-guidelines](.skills/rules/testing-guidelines.md), and
  [security-rules](.skills/rules/security-rules.md) before editing, and
  re-check the protected paths in `.skills/config.yaml` before submitting.
- **Agents** are picked per task: an upload/gallery/guestbook change gets code-reviewer
  plus security-auditor; new behavior gets test-generator; cleanup gets
  refactor-specialist. Open the agent file, follow its checklist, and
  report in its output format.
- **Prompts** are copy-in starters for recurring jobs: fill the variables
  at the top of the prompt file, then run its steps in order.

## Exact commands

There is no package.json, no build step, and no test or lint command in
this repo. Local preview only (needs internet: Firebase CDN SDKs plus the
live Firebase project):

```bash
cd /Users/npatron/projects/cynthia_nicko_wedding_app
python3 -m http.server 8000
# open http://localhost:8000/ and click Upload / Gallery / Guestbook
```

Before submitting any change, preview all three tabs in a browser and
watch the dev console for Firebase/permission errors — that manual check
is the only verification gate this repo has.

## Links

Rules:

- [coding-standards](.skills/rules/coding-standards.md)
- [testing-guidelines](.skills/rules/testing-guidelines.md)
- [security-rules](.skills/rules/security-rules.md)

Agents and prompts:

- [code-reviewer](.skills/agents/code-reviewer.md)
- [test-generator](.skills/agents/test-generator.md)
- [refactor-specialist](.skills/agents/refactor-specialist.md)
- [security-auditor](.skills/agents/security-auditor.md)
- [adr-generator](.skills/prompts/adr-generator.prompt.md)
- [bug-analysis](.skills/prompts/bug-analysis.prompt.md)
- [cynthia_nicko_wedding_app project skill](.skills/prompts/skills/cynthia_nicko_wedding_app.md)

Repo docs:

- [SKILLS.md](SKILLS.md) — this index, read first
- [index.html](index.html) — the entire app (990 lines)
- `.muse/skills/cynthia_nicko_wedding_app/SKILL.md` — agent working playbook
  (prime source; read alongside this index)
