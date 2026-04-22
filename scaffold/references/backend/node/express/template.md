# Node.js + Express API

**When to use:** Node backend API built on Express. Default pick when the user
says "node API", "express backend", or similar without a more specific
framework preference.
**Type:** project
**Includes:** backend/node, backend/auth/jwt, backend/database, backend/api-docs, devops/docker, devops/github-actions

## Idea

A "batteries-included" starting point: the `backend/node` baseline, Express as
the HTTP framework, JWT auth, a relational database, Swagger docs, Docker, and
CI. The user can opt pieces out in the interview; the defaults above are what
most teams want on day one.

## Express-specific conventions

- App factory in `src/app.ts` returns a configured `Express` instance; `src/server.ts`
  calls `app.listen`. This makes integration testing with Supertest trivial.
- Middleware order: security headers → rate limiter → body parsers → logger →
  routes → 404 handler → error handler. Never change this order casually.
- Routers are mounted per domain (`app.use('/auth', authRouter)`). Never define
  routes directly on `app`.
- Async handlers use `express-async-errors` or an `asyncHandler` wrapper so
  thrown errors reach the centralized error middleware.
- Request-scoped data (e.g. `req.auth` set by the JWT middleware) is typed via a
  module-augmentation file at `src/types/express.d.ts` — no `(req as any)`.

## Canonical snippets

### `src/middleware/error.ts`

```ts
// src/middleware/error.ts
import type { ErrorRequestHandler } from 'express';
import { ZodError } from 'zod';
import { HttpError } from '../lib/errors.js';
import { logger } from '../lib/logger.js';

export const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  if (err instanceof ZodError) {
    res.status(400).json({ error: 'ValidationError', details: err.flatten() });
    return;
  }
  if (err instanceof HttpError) {
    res.status(err.status).json({ error: err.name, message: err.message });
    return;
  }
  logger.error({ err }, 'Unhandled error');
  res.status(500).json({ error: 'InternalServerError' });
};
```

Define `HttpError` as a small typed class with `status` and `message` in
`src/lib/errors.ts`. Register `errorHandler` last in the app factory.
