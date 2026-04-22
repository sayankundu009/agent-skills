# Testing

**When to use:** every project. There is no "no tests" option.
**Type:** feature

## Idea

Three tiers under a single `tests/` tree. Unit tests are fast and mock all I/O.
Integration tests hit a real but isolated test DB via a real HTTP client against
the app factory. E2E is optional — only when a full browser or subprocess run is
actually needed.

```
tests/
  unit/           fast, no I/O
  integration/    real test DB, real HTTP client
  e2e/            optional
```

## Non-negotiables

- Unit tests mock all I/O — no real DB, HTTP, or filesystem.
- Integration tests use a **separate** isolated test database. Never the dev DB.
- Coverage target: **70% minimum**, enforced in CI.
- Prefer in-memory or containerized services (Testcontainers, SQLite in-memory)
  for integration.

## Recommended frameworks

| Stack                | Runner                    | HTTP client           |
|----------------------|---------------------------|-----------------------|
| Node.js (TypeScript) | Vitest                    | Supertest             |
| Python               | pytest + pytest-asyncio   | httpx                 |
| Go                   | stdlib `testing` + testify| `net/http/httptest`   |
| Rust                 | cargo test                | `reqwest`             |

## Clarifying questions

- Unit tests only, or also integration / e2e?
