# Netlify

**When to use:** hosting a static site or a Next.js app on Netlify.
**Type:** rules-only

## Idea

A `netlify.toml` at the repo root is the single source of truth for build and
deploy configuration. Environment variables are set in the Netlify UI (or via
`netlify env:`), never committed. Redirects and headers live in
`netlify.toml` or `_redirects` / `_headers` files, not scattered across
frameworks.

## Conventions

- `netlify.toml` at repo root declares `[build]` (command, publish dir) and any
  `[context.*]` overrides for deploy previews and branch deploys.
- Secrets and config live in Netlify's env var UI. No `.env` in the repo.
  `.env.example` still ships for local dev.
- Redirects: `_redirects` file for simple cases, `[[redirects]]` blocks in
  `netlify.toml` when conditions (status, query, headers) are needed.
- Custom headers (security headers, CORS, cache-control) go in `_headers` or
  `[[headers]]` in `netlify.toml`.
- Build image pinning: set `[build.environment] NODE_VERSION = "20"` — don't
  rely on the default.
- Functions (when used) live in `netlify/functions/`. One file per function.
  They read secrets from `process.env` via the validated env module, same rule
  as any other backend.
