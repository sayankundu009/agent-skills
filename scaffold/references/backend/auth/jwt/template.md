# Auth — JWT Bearer

**When to use:** stateless auth for an HTTP API.
**Type:** feature

## Idea

Three endpoints (`register`, `login`, `me`), password hashing, a signed JWT
returned on success, and middleware that validates the `Authorization: Bearer`
header on protected routes. Keep token payloads minimal — only identity.

## Endpoints

| Method | Path             | Auth   | Purpose                                  |
|--------|------------------|--------|------------------------------------------|
| POST   | `/auth/register` | public | Create user, return access token         |
| POST   | `/auth/login`    | public | Verify credentials, return access token  |
| GET    | `/auth/me`       | bearer | Return the authenticated user            |

## Required pieces

- **JWT util** — `signToken`, `verifyToken`, `extractBearer`.
- **Password util** — bcrypt (cost ≥ 12) or argon2id: `hashPassword`, `verifyPassword`.
- **Auth middleware** — reads the header, verifies, attaches `{ userId, email }`
  to request context; 401 `{ error: 'Unauthorized' }` on failure.
- **Register controller** — validate body (`email` valid, `password` min 8 with
  letter + number). 409 on duplicate. Hash, persist, return `{ token, user }`.
- **Login controller** — validate body. On missing user OR bad password, return
  a generic 401 `"Invalid credentials"`. Never reveal which was wrong.

## Non-negotiables

- Never store raw passwords.
- Never put PII / roles / feature flags in the JWT payload.
- Never validate tokens in a controller — always in middleware.
- The JWT secret comes from the validated env module, not `process.env` directly.
- Access token lifetime: 15 minutes. Refresh token (when enabled): 7 days, stored
  server-side and revocable. Simple single-token mode (no refresh): 7-day access token.
- `JWT_SECRET` is at least 32 characters; enforce this in the env schema.

## Canonical JWT utility (TypeScript, `jsonwebtoken`)

```ts
// src/lib/jwt.ts
import jwt from 'jsonwebtoken';
import { env } from '../config/env.js';

export interface TokenPayload {
  sub: string;
  email: string;
}

export function signToken(payload: TokenPayload): string {
  return jwt.sign(payload, env.JWT_SECRET, { expiresIn: env.JWT_EXPIRES_IN });
}

export function verifyToken(token: string): TokenPayload {
  const decoded = jwt.verify(token, env.JWT_SECRET);
  if (
    typeof decoded !== 'object' ||
    decoded === null ||
    typeof decoded.sub !== 'string' ||
    typeof (decoded as { email?: unknown }).email !== 'string'
  ) {
    throw new Error('Malformed token payload');
  }
  return { sub: decoded.sub, email: (decoded as { email: string }).email };
}

export function extractBearer(header: string | undefined): string | null {
  if (!header) return null;
  const [scheme, token] = header.split(' ');
  return scheme === 'Bearer' && token ? token : null;
}
```

Adapt to the stack: Python → `python-jose` + `passlib[bcrypt]`; Go →
`github.com/golang-jwt/jwt/v5` + `golang.org/x/crypto/bcrypt`.

## Clarifying questions

- Refresh tokens enabled, or single-token only?
