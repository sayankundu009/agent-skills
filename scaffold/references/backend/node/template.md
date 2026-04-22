# Node.js backend API (stack-neutral)

**When to use:** Node backend API when the HTTP framework isn't decided yet, or
when you want the shared baseline to compose a more specific recipe on top of
(see `backend/node/express`).
**Type:** project
**Includes:** backend/testing, backend/logging, backend/security, devops/github-actions

## Idea

TypeScript, ESM, strict mode. Source under `src/` organized by domain, not by
layer. A validated env module at `src/config/env.ts` (Zod) is the only place
that reads `process.env`. Errors flow through a single centralized error
handler; request handlers throw typed errors rather than writing responses
directly.

## Layout

```
src/
  config/env.ts           validated env (Zod)
  lib/                    framework-agnostic utilities (logger, db client, …)
  middleware/             cross-cutting middleware
  <domain>/               one folder per domain (auth/, users/, orders/, …)
    <domain>.routes.ts
    <domain>.controller.ts
    <domain>.service.ts
    <domain>.schema.ts    request/response Zod schemas
  app.ts                  builds the app (middleware + routes)
  server.ts               boots the HTTP listener
```

Once the project has fewer than ~5 routes total, a flat layout is fine — split
by domain when it starts to hurt.

## Conventions

- TypeScript `strict: true`. No `any`. Use `unknown` + narrowing when needed.
- ESM (`"type": "module"` in `package.json`, `.js` extensions in local imports).
- Validation: Zod on every request body / query / params.
- Error handling: throw typed errors (`BadRequestError`, `NotFoundError`, …);
  one error-handling middleware maps them to HTTP responses.
- No inline `process.env.X` — route everything through `src/config/env.ts`.
- No `.env` committed. Only `.env.example` with descriptive placeholders.
- Package manager: npm unless the team standardizes on pnpm/yarn.
- Scripts in `package.json`: `dev`, `build`, `start`, `lint`, `test`.

## Canonical snippets

### `src/config/env.ts` (Zod)

```ts
// src/config/env.ts
import { z } from 'zod';

const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 characters'),
  JWT_EXPIRES_IN: z.string().default('15m'),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});

const parsed = EnvSchema.safeParse(process.env);
if (!parsed.success) {
  console.error('Invalid environment variables:');
  console.error(parsed.error.flatten().fieldErrors);
  process.exit(1);
}

export const env = Object.freeze(parsed.data);
export type Env = typeof env;
```

Import `env` everywhere config is needed. Adjust the schema to the project's
actual vars; keep the shape (schema -> `safeParse` -> freeze -> export).

### `tsconfig.json` baseline

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2022"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

Merge framework-specific fields on top; never disable `strict`.
