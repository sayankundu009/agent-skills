# Scaffold patterns

Each pattern lives in its own folder as a `template.md`. Patterns are composable:
a **project** pattern lists the **feature** patterns it pulls in by default, so the
agent doesn't have to re-ask the user for every piece.

Patterns are **discovered at runtime** — there is no index to keep in sync.
Run `find references -name template.md` (or `ls -R references/`) to see what exists.

## `template.md` schema

Keep it short. A pattern can be pure prose, pure rules, or include canonical code —
whatever communicates the idea best.

```md
# <Pattern name>

**When to use:** <one-line trigger>
**Type:** project | feature | rules-only
**Applies to:** backend | frontend | any       (optional; see below)
**Includes:** <optional, comma-separated template paths relative to references/>

## Idea
Short prose. Explain intent and the shape of the result. The agent derives
specifics from this — exhaustive code is not required.

## Conventions / Non-negotiables
- bullet rules (optional)

## Clarifying questions
- One question per line, only for decisions the agent should ask the user
  at interview time (optional).

## Code (optional)
Only when a snippet is truly canonical for the pattern.
```

### Types

- **project** — a top-level recipe (e.g. `backend/node/express`). Its `Includes:`
  list is the default feature set; the agent pulls those in unless the user opts
  out in the interview.
- **feature** — a composable building block.
- **rules-only** — conventions with no code template.

### `Applies to` (optional)

Controls which project types see a **feature** in the Stage 3 checklist. When
absent, the agent infers from the path:

| Path             | Inferred `Applies to` |
|------------------|-----------------------|
| `universal/*`    | always (not selectable; always read) |
| `backend/*`      | backend |
| `frontend/*`     | frontend |
| `devops/*`       | any |

Set the field explicitly only to override the path-based default.

## How the agent uses the tree

0. **Discover**: `find references -name template.md`. Each hit is one pattern.
1. Always read `universal/template.md` first — it applies to every scaffold.
2. From the interview answers, pick the best matching `Type: project` template
   from the discovered list (judge by path + `When to use:` line).
3. Read that template. Its `Includes:` list is the default feature set.
4. Merge in any extra features the user picked; drop any they opted out of.
5. Read every resolved `template.md` before generating.

## Adding a new pattern

1. Create `references/<domain>/<name>/template.md`. Nest deeper for variants
   (e.g. `backend/auth/jwt/`, `frontend/nextjs/auth/`).
2. Follow the schema above.

That's it. No index, no registration, no other file to update — the agent
discovers your pattern the next time it runs.
