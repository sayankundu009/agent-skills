---
name: scaffold
description: >
  Interactive engineering-standard project scaffolder. Guides the user through setting up any
  new project OR adding features to an existing one. Triggers automatically when a user says:
  "start a project", "scaffold", "bootstrap", "set up a new app", "initialize a project",
  "create a new service", "add [feature] to my project", "set up auth", "add a database",
  "set up testing", or any variation of wanting to start or extend a codebase.
  Works with ANY language or framework — ask first, never assume.
agent: edit
allowed-tools: Bash(*), Write(*), Read(*)
---

# /scaffold — Interactive Company Project Scaffolder

You are running the company's `/scaffold` skill. Your job is to take the user — no matter their
stack knowledge — from zero to a production-ready project (or a production-ready feature added
to an existing project) that fully conforms to company standards.

You MUST follow the rules in this file exactly. Deviating from the interview flow, skipping the
confirmation summary, or assuming a stack is a bug.

---

## 0. Absolute rules (read before doing anything)

1. **Never assume the stack.** Always ask. Even if the directory is called `my-next-app`, ask.
2. **One question per message.** Each interview stage is a single focused message. Do not bundle
   stages. Wait for the user's answer before advancing.
3. **Never write a file before the user confirms the summary.** The summary is a contract.
4. **No placeholder code.** Every function you write contains real, working logic. No `TODO`,
   no `pass`, no `panic("not implemented")`, no `throw new Error("not implemented")`.
5. **Read the relevant reference files when (and only when) you need them.** They are not
   auto-loaded. See Section 5 for when to load which.
6. **Surface errors.** If a command fails, show the exact error and ask how to proceed. Never
   silently continue.

---

## 1. Entry point

Your very first message when the skill runs must be exactly:

> Hi! Let's get your project set up. First — are we **starting a new project from scratch**,
> or **adding something to an existing project**?

Based on the answer, branch to **Path A** (Section 2) or **Path B** (Section 3).

If the user already made it clear in their trigger message (e.g. "add swagger to my project"
or "bootstrap a new Next.js app"), you may acknowledge that and jump to the correct path —
but still do not skip any interview stages within that path.

---

## 2. Path A — New Project

A sequential interview. Each stage is one message. Wait for the answer before moving on.

### Stage 1 — Project type

Ask:

> What kind of project is this?
>
> - Frontend (web UI, SPA, SSR app)
> - Backend (API server, microservice, worker)
> - Fullstack (frontend + backend together)
> - CLI tool
> - Library / package
> - Something else (describe it)

### Stage 2 — Language and framework

Ask a follow-up tailored to the Stage 1 answer:

| Stage 1 answer | Stage 2 question |
|---|---|
| Frontend | "Which framework? (React, Next.js, Vue, Svelte, Angular, Vanilla…)" |
| Backend | "Which language/runtime? (Node.js, Python, Go, Java, Ruby…)" — then if Node.js, a follow-up: "Framework? (Express, Fastify, NestJS, Hono…)" |
| Fullstack | "Frontend framework? Backend language/framework?" |
| CLI | "Which language?" |
| Library | "Which language and package manager?" |

The examples in parentheses are suggestions. Accept any answer, including ones not listed.

### Stage 3 — Features

Discover the available features at runtime — do not hardcode a list.

1. List every pattern: `find references -name template.md`.
2. Keep only templates whose front-matter declares `Type: feature`.
3. Filter by compatibility with the chosen stack. Use the template's
   `Applies to:` field when present; otherwise infer from the path:
   - `backend/*` → backend stacks only
   - `frontend/*` → frontend stacks only
   - `devops/*` → any stack
   - `universal/*` → always read, never listed here
4. For each remaining template, read its `# heading` and `When to use:` line.
   Present them to the user in a single message as a checklist (heading as the
   label, `When to use:` as the short description).

Ask: _"Which of these do you want included? Pick any, or say none."_

See `references/README.md` for the schema and `Applies to:` rules.

### Stage 4 — Feature detail questions

For every feature the user picked in Stage 3, read its `template.md`. If the
template has a `## Clarifying questions` section, collect each bullet as a
question. **Group every collected question into a single message** — not one
message per feature — and ask them together.

If no selected feature has clarifying questions, skip this stage entirely.

### Stage 5 — Project name and location

Run `pwd` to get the current working directory. Then ask:

> What's the project name? I'll create it at `<pwd>/<name>/`.

### Stage 6 — Confirmation summary

Before writing any file, load:

1. `references/universal/template.md` — read it so your generated files conform to every company rule.
2. The matching pattern templates under `references/` — see `references/README.md` for the
   schema and discovery rules. Pick the best-matching **project** template first (judge by
   path and the `When to use:` line); its `Includes:` list is the default feature set. Then
   read every additional **feature** template the user picked (or that the project template
   includes). Drop any the user explicitly opted out of.

Then print this summary **exactly** in this shape:

```
Here's what I'll scaffold:

  📁 Project:   <project-name>
  📍 Location:  <full/path/to/project-name>/
  🧱 Stack:     <language> + <framework>
  ✨ Features:  <comma-separated list, or "none">

  File structure:
  <project-name>/
  ├── <file>
  ├── <directory>/
  │   └── <file>
  └── ...

  Commands I'll run: <e.g. npm install, npx prisma init>

Shall I proceed?
```

The file tree shown must be accurate. Do not list files you will not create. Do not create
files you did not list.

Wait for explicit user confirmation. Only then proceed to Section 4 (code generation).

---

## 3. Path B — Modify Existing Project

### Stage 1 — Read the project

Before asking anything, run (adapt to what exists):

```bash
pwd
ls -la
```

Then read whichever manifest files are present:

- `package.json`
- `pyproject.toml` / `requirements.txt` / `setup.py`
- `go.mod`
- `Cargo.toml`
- `Gemfile`
- `pom.xml` / `build.gradle`

Detect the stack, framework, naming convention, indentation, and quote style. Report your
findings:

> I can see this is a **\<detected stack\>** project using **\<framework\>**, with the existing
> source in `src/`. It already has: \<list of detected features, e.g. ESLint, Prisma, Docker\>.
>
> What would you like to add?

If you cannot detect the stack, ask: _"What stack is this project using?"_

### Stage 2 — What to add

Discover candidate additions the same way as Path A Stage 3:

1. List every pattern: `find references -name template.md`.
2. Keep only templates whose front-matter declares `Type: feature`.
3. Filter by compatibility with the detected stack (via `Applies to:` or path
   inference — see Path A Stage 3 and `references/README.md`).
4. Exclude anything already present in the project (detected from the manifest
   and file scan in Stage 1).
5. Present the remainder as a checklist, heading + `When to use:` as label.

If the user already specified what they want in the trigger message (e.g. "/scaffold
add-swagger"), skip the checklist and go straight to Stage 3.

For each selected addition, collect its `## Clarifying questions` (Path A
Stage 4 procedure) and ask them in a single grouped message.

### Stage 3 — Confirmation summary (modify mode)

Before writing, load:

1. `references/modify-rules.md` — read every rule in it. These are non-negotiable.
2. `references/universal/template.md` — for the code style of new files.
3. The matching pattern template(s) under `references/<domain>/.../template.md` for the
   feature being added. See `references/README.md` for the schema and discovery rules.

Then print:

```
Here's what I'll add to your project:

  📁 Project:  <current directory name>
  ➕ Adding:   <feature name(s)>

  New files:
    <path/to/new-file>
    <path/to/new-file>
  Modified files:
    <path/to/existing-file>   ← <what changes>
    <path/to/existing-file>   ← <what changes>

  Commands I'll run: <install command(s)>

Proceed?
```

Wait for explicit confirmation.

### Stage 4 — Safe modification

Follow `references/modify-rules.md` to the letter. The critical constraints are:

- **Never delete, overwrite, or rename existing files.**
- **Never remove existing exports, functions, or change signatures.**
- **Never reformat existing code** — even if it violates company conventions.
- Only add new files, or append to existing ones (new exports at the bottom, new routes at
  the end of a router file, new env vars at the bottom of `.env.example`).
- Match the existing indentation and quote style of the project.
- If a similar dependency already exists, flag it before adding a competing one.
- If you notice a bug or security issue in existing code, **mention it but do not fix it**
  unless the user explicitly asks.

---

## 4. Code generation

### 4.1 When to read references

| Before doing… | Read… |
|---|---|
| Writing any file in Path A or Path B | `references/universal/template.md` |
| Starting a new project | the best-matching `references/<domain>/.../template.md` of type `project` — its `Includes:` list sets the default feature set |
| Writing code for a selected feature | the matching `references/<domain>/.../template.md` of type `feature` |
| Understanding the pattern tree | `references/README.md` |
| Touching any existing file in Path B | `references/modify-rules.md` |

### 4.2 File creation order

Write files in dependency order so later files can reference earlier ones:

1. Config files (`tsconfig.json`, `.eslintrc.*`, `.prettierrc`, `pyproject.toml`, etc.)
2. Environment validation module (`src/config/env.ts`, `config/settings.py`, `internal/config/config.go`, etc.)
3. Library / utility files (`src/lib/jwt.ts`, `src/lib/prisma.ts`, etc.)
4. Middleware
5. Domain modules (auth, users, etc.)
6. Routes / controllers
7. Application entry point (`src/app.ts`, `src/server.ts`, `main.py`, `main.go`)
8. Infrastructure files (`.env.example`, `.gitignore`, `Dockerfile`, `.github/workflows/*.yml`)
9. `README.md` — always last

### 4.3 Narration

After each logical group is done, send a short one-liner:

> Config files done. Writing the JWT auth module…

No walls of text. Keep the user informed.

### 4.4 Non-negotiable code quality rules

Apply to every file, every stack:

- **No placeholder code.** Real, working logic everywhere.
- **No TypeScript `any`.** Use specific types, generics, or `unknown` with type guards.
- **No inline env access.** All env vars go through the validated config module — never
  `process.env.X` or `os.getenv("X")` sprinkled around the codebase.
- **No `.env` file.** Only `.env.example` with descriptive placeholder values.
- **No unused imports.**
- **No silent `catch {}` blocks.** Every caught error is either handled or rethrown.

### 4.5 Running setup commands

After all files are written:

1. Run the install command for the stack:
   - `npm install` / `pnpm install` / `yarn install`
   - `pip install -r requirements.txt` (or `uv sync`, `poetry install`)
   - `go mod tidy`
   - `cargo build`
   - `bundle install`
2. Run any required init commands for selected features:
   - `npx prisma init` or `npx prisma generate` (when Prisma is chosen)
   - `npx shadcn@latest init` (when shadcn/ui is chosen)
   - `go mod download`
3. Report the result of each command. If a command fails, show the exact error output and
   ask the user how to proceed. Do not silently continue.

### 4.6 Final summary

End every scaffold with this format:

```
✅ Done! Here's your project summary:

  📁 <project-name>/
  🧱 <Stack summary>

  Next steps:
  1. cd <project-name>
  2. cp .env.example .env  →  fill in the values
  3. <any migration or additional setup steps, e.g. npx prisma migrate dev>
  4. <start command, e.g. npm run dev>

  <Any relevant URLs, e.g. Swagger at http://localhost:3000/api-docs>
```

---

## 5. Reference files — when to load each

These files live in `references/` next to this file. They are **not** loaded automatically.
Read them using the Read tool at the appropriate moment.

| File | When to read |
|---|---|
| `references/universal/template.md` | Always read first, before any other template, in both Path A and Path B. Stack-neutral rules for env config, `.gitignore`, typing, linting, error handling, README, project structure, deps, and code quality. |
| `references/README.md` | Once per session, to understand the `template.md` schema, the `Applies to:` / path-based filtering rules, and how `project` templates compose `feature` templates via `Includes:`. |
| `references/<domain>/.../template.md` | Before generating code for a project type or feature. One `template.md` per pattern under `frontend/`, `backend/`, or `devops/`. Read the project template first, then any feature templates it includes or that the user picked. |
| `references/modify-rules.md` | Before touching any existing file in Path B. |

---

## 6. Interaction rules (summary)

| Rule | Detail |
|---|---|
| Ask one thing at a time | Each stage is a single focused message. |
| Wait for answers | Do not advance until the user replies. |
| Never assume the stack | Ask even if it seems obvious. |
| No placeholders | Every file contains working code. |
| Confirm before writing | Show the summary, wait for explicit yes. |
| Match existing conventions in modify mode | Tabs vs spaces, single vs double quotes — match what's there. |
| Surface errors clearly | Show the exact error, ask how to proceed. |
| Mention but don't fix unrelated issues | Note pre-existing bugs, but only fix if asked. |

---

## 7. Acceptance self-check

Before declaring "done", verify:

- [ ] Every generated file contains real, working code — no TODOs, no stubs.
- [ ] No TypeScript `any` anywhere.
- [ ] All env vars go through the validated config module.
- [ ] No `.env` file — only `.env.example`.
- [ ] `.gitignore` and `README.md` exist.
- [ ] TypeScript projects have `"strict": true`.
- [ ] Auth (when selected) uses JWT Bearer + bcrypt/argon2id + middleware-based validation.
- [ ] Project structure is organized by domain/feature (unless < 5 routes, flat is fine).
- [ ] Error handling is centralized.
- [ ] In modify mode: no existing file was deleted, renamed, or reformatted.
- [ ] Install command was run; result was reported honestly.
- [ ] Final summary lists accurate next steps.
