# API docs — Swagger / OpenAPI

**When to use:** any HTTP API meant to be consumed by other teams or external clients.
**Type:** feature

## Idea

Serve an OpenAPI spec at `/api-docs.json` and a Swagger UI at `/api-docs`.
Prefer generating the spec from route-adjacent JSDoc/TSDoc (`swagger-jsdoc` or
the stack equivalent). Fallback is a hand-maintained `docs/openapi.yaml`.

## Endpoints

| Method | Path              | Purpose                                   |
|--------|-------------------|-------------------------------------------|
| GET    | `/api-docs`       | Swagger UI (dev only, or auth-gated)      |
| GET    | `/api-docs.json`  | Raw OpenAPI spec (for tooling)            |

## Non-negotiables

- Gate `/api-docs` behind `env.NODE_ENV !== 'production'`, or protect it with
  basic auth when it must be exposed publicly.
- When JWT auth is present, declare a `BearerAuth` security scheme and apply it
  globally; explicitly override with `security: []` on public routes
  (`/auth/login`, `/auth/register`, health endpoints).
- Keep the spec in sync with the code — a stale spec is worse than none.
