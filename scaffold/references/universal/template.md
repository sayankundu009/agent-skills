# Universal conventions

**When to use:** every scaffold (new project and modify). Read first, before any other template.
**Type:** rules-only

## Environment & secrets
- One validated env module per project; all code reads env through it.
  Never inline `process.env.X` / `os.getenv("X")`.
- Validate on startup; crash with a clear, named error on missing/malformed vars.
- `.env.example` lists every var with a descriptive placeholder and a one-line comment.
  Real secrets are never committed. `.env` is never committed.

## Version control
- `.gitignore` exists and excludes `.env*`, dependency caches, build outputs, coverage
  reports, and OS/IDE junk. Whitelist shareable editor config (e.g. `!.vscode/settings.json`).

## Typing & strictness
- TypeScript: `strict: true`, `noUncheckedIndexedAccess: true`. No `any`; use `unknown` + type guard.
- Python: `mypy --strict`.
- Go: `go vet ./...` and `golangci-lint run` must be green.

## Linting & formatting
- Linter and formatter run in CI. A failing lint fails the build.
- Pick one formatter per language; don't wire competing tools (e.g. ESLint stylistic +
  Prettier). Use `eslint-config-prettier` so they coexist.

## Error handling
- HTTP APIs: one centralized error-handling middleware; controllers throw typed errors.
- CLIs: top-level `try/catch` in `main`; print to stderr; exit with code 1.
- Libraries: propagate; never swallow. If you catch, rethrow or transform into a typed error.
- No silent `catch {}` blocks.

## Project structure
- Projects with fewer than ~5 routes may stay flat.
- Stack-specific layout details live in the stack's pattern template.

## README
- Sections in order: title + one-line description, Prerequisites, Setup, Environment variables
  (table), Scripts (table), API documentation (when applicable). Tailor content; don't drop sections.

## Dependency hygiene
- Pin majors; let minor/patch float.
- Prefer the framework-idiomatic library. Don't add a dep if stdlib does the job.
- Every dependency added must be imported and used.

## Code quality (applies to every file)
- No placeholder code: no `TODO`, no `pass`, no `panic("not implemented")`,
  no `throw new Error("not implemented")`.
- No unused imports.
- No silent `catch {}` blocks.
