# agent-skills

A collection of [Agent Skills](https://agentskills.io) that encode engineering
standards. Install them once; every new project and every added feature conforms to the
same conventions.

---

## Skills in this repo

| Skill | What it does |
|---|---|
| [`scaffold`](./scaffold) | Interactive project scaffolder. Starts a new project from scratch, or adds a feature (auth, DB, Swagger, Docker, CI…) to an existing one. Works with any language or framework. |

---

## Install

### Claude Code (recommended)

Install one skill globally, no prompts:

```bash
npx skills add your-org/company-skills --skill scaffold -g -a claude-code -y
```

Flags:

- `-g` — install globally (available in every project).
- `-a claude-code` — target agent.
- `-y` — non-interactive.

### Cursor

```bash
npx skills add your-org/company-skills --skill scaffold -a cursor
```

### Any supported agent

```bash
npx skills add your-org/company-skills --skill scaffold --agent '*'
```

---

## Usage

In any Claude Code (or Cursor) session:

```
/scaffold
```

Or just describe the intent in natural language — the skill auto-triggers on phrases like:

- "start a project"
- "bootstrap a new Next.js app"
- "set up a new service"
- "add auth to my project"
- "add swagger"
- "set up testing"
- "add a database"

The skill will interview you one question at a time, show a confirmation summary of every
file it will create, and only then write anything.

---

## Updating

When conventions change in this repo, pull the latest version with:

```bash
npx skills update scaffold
```

---

## Repository layout

```
company-skills/
├── scaffold/
│   ├── SKILL.md
│   └── references/
│       ├── README.md           # template.md schema + discovery instructions
│       ├── modify-rules.md     # Rules for safely modifying existing projects
│       ├── universal/          # Stack-neutral rules (always read first)
│       ├── frontend/           # Frontend pattern templates
│       ├── backend/            # Backend pattern templates
│       └── devops/             # DevOps pattern templates
└── README.md
```

Additional skills can be added as sibling directories to `scaffold/`.

---

## Contributing

When you change a convention, update the relevant file in `scaffold/references/` and
open a PR. The skill reads these files at runtime, so updates propagate to every
employee on their next `npx skills update`.

Two rules for edits:

1. **Keep `SKILL.md` short.** It's the always-loaded orchestrator. Detailed patterns
   belong in `references/`.
2. **Don't break modify-mode guarantees.** The "never do" list in `modify-rules.md` is
   load-bearing — changing it affects every downstream project.
