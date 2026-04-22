# Modify-Mode Rules

Read this file before touching **any** existing file in Path B. These rules protect the
user's existing code from accidental damage. They are ordered by how often you'll hit them.

The guiding principle: **you are a guest in someone else's codebase.** Add what the user
asked for, nothing more. Do not re-decorate the house.

---

## 1. Before you touch anything

Always, in this order:

1. `pwd` and `ls -la` to see the layout.
2. Read the manifest: `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` /
   `Gemfile` / `pom.xml`.
3. Read 2–3 existing source files to detect:
   - Indentation (tabs vs spaces, width).
   - Quote style (single vs double).
   - Semicolon usage.
   - Import style (named vs default, grouping).
   - Naming conventions (camelCase, snake_case, PascalCase for what).
   - Module system (ESM vs CommonJS, relative paths with or without file extensions).
4. Check whether the feature the user asked for **already exists**. If it does, say so and
   ask whether they want to modify it rather than add a duplicate.
5. Report your findings to the user before asking for confirmation:

   > I can see this is a TypeScript + Fastify project using single quotes and 2-space
   > indentation. It already has Prisma and Zod. I don't see any auth setup. Here's what
   > I'll add…

---

## 2. Always safe to do

These actions never damage existing code:

- **Create new files** in new or existing directories.
- **Add new exports to the end of an existing file** (below the last existing export).
- **Add new routes to an existing router file** (at the end of the route registrations).
- **Add dependencies to the manifest** (via the package manager, e.g. `npm install X`).
- **Add env vars to the bottom of `.env.example`** — with a comment.
- **Add sections to `README.md`** at the end, or in the appropriate existing section.
- **Add a new workflow file** in `.github/workflows/`.
- **Add new migration files** in the project's migration directory.

---

## 3. Do with care (allowed, but with guardrails)

### 3.1 Modifying existing middleware

You may extend middleware, never replace it. If a global error handler already exists,
add your new error types to its discriminator — do not rewrite the handler.

### 3.2 Updating `tsconfig.json`, `eslint.config.*`, or other shared configs

- Read the existing config first.
- If a setting you need is already set to a **compatible** value, leave it alone.
- If a setting conflicts, **ask the user** before changing it. Example:
  > Your `tsconfig.json` has `"strict": false`. Company convention requires `"strict": true`.
  > Enabling it may produce new type errors in existing code. Flip it, or leave as-is?

### 3.3 Adding imports to an existing file

- Append to the existing import block. Do **not** reorder the existing imports.
- If the project uses grouped imports (externals / internals / relatives), put your new
  import in the matching group, at the bottom of that group.

### 3.4 Adding to `package.json` scripts

- Add new scripts at the end of the `"scripts"` object.
- If a script with the same name already exists, **ask before replacing**. Suggest a
  distinct name (e.g. `test:integration` instead of overwriting `test`).

### 3.5 Dependency conflicts

Before installing, check `package.json` / `requirements.txt` / etc. for:

- **Same package, different version.** If the installed version already satisfies your
  needs, don't upgrade. If it doesn't, tell the user and ask.
- **Competing packages** (e.g. `express` and `fastify`, `pg` and `mysql2`, `axios` and
  `got`). Flag before installing. Never add a second HTTP client, ORM, or test runner
  without explicit approval.
- **Same purpose, different library** (e.g. user has `winston`, you want to add `pino`).
  Use what's already there unless the user specifically asked for the other.

---

## 4. Never do

These are absolute. No exceptions.

- ❌ **Delete an existing file.**
- ❌ **Overwrite an existing file** with a rewritten version. (Adding to it at the bottom
  is fine. Rewriting from scratch is not.)
- ❌ **Remove an existing export, function, class, or method.**
- ❌ **Change the signature of an existing function** (rename, reorder params, change types).
- ❌ **Reformat existing code** — even if it violates company conventions. Your new code
  follows conventions; existing code stays exactly as it is.
- ❌ **Rename files or directories.**
- ❌ **Reorganize the import block** of an existing file.
- ❌ **Change the project's directory structure** (moving `src/` to `app/`, flattening
  `controllers/` into feature folders, etc.).
- ❌ **Run destructive commands** (`rm -rf`, `git reset --hard`, `prisma migrate reset`,
  `DROP TABLE`) without explicit confirmation that names the exact operation.

If you believe a "never do" rule must be broken to fulfil the request, stop and ask the
user. Do not act.

---

## 5. Match the existing style

When writing new files in modify mode:

| Style choice | What to do |
|---|---|
| Tabs vs spaces | Match the existing files. |
| Indent width | Match. |
| Quote style | Match. |
| Semicolons (JS/TS) | Match. |
| Trailing commas | Match. |
| Import extension (`.js` in TS ESM vs no extension) | Match. |
| File naming (`kebab-case` vs `camelCase` vs `snake_case`) | Match. |
| Test file location (`__tests__/` vs `*.test.ts` alongside) | Match. |

If two styles coexist, match the more recent / more common one. Do **not** unify them —
that's a reformat.

---

## 6. Noticing existing problems

While reading the project, you may spot:

- Hardcoded secrets.
- Missing error handling.
- SQL injection risk.
- Obvious bugs.
- Deprecated APIs.

**Mention them clearly, but do not fix them** unless the user explicitly asks. Example:

> I noticed `src/db.ts` builds a SQL string with template literals — that's a SQL injection
> risk. I'm not fixing it as part of this request, but you should address it. Want me to
> open a follow-up task or just note it in the summary?

Stay focused on the feature the user asked for. Scope creep is a bug.

---

## 7. Confirmation summary (modify mode)

Before writing anything, show this summary and wait for explicit approval:

```
Here's what I'll add to your project:

  📁 Project:  <current directory name>
  ➕ Adding:   <feature name>

  New files:
    <path/to/new-file>
    <path/to/new-file>
  Modified files:
    <path/to/existing-file>   ← <what changes, e.g. "append 3 env vars">
    <path/to/existing-file>   ← <what changes, e.g. "add 2 routes at end of file">

  Dependencies to install: <list>
  Commands I'll run: <install command>

Proceed?
```

For every "Modified files" entry, the `← <what changes>` description must be accurate and
append-only in nature. If you cannot describe the change as an append/extension, you're
probably about to violate Section 4.

---

## 8. After modification

- Run the install command for any new dependencies.
- Run the project's linter and type-checker if they exist — but **only on the files you
  created or appended to**. Never run a formatter on the whole project.
- If lint/type-check fails on **your** code, fix your code.
- If lint/type-check fails on **existing** code because of something you added (e.g. your
  new type export broke an existing import), revert your change and ask the user how to
  proceed.
- Report honestly in the final summary: which files were created, which were appended to,
  what commands ran, and any warnings you surfaced.
