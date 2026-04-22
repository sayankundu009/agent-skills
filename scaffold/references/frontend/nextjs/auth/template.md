# Next.js auth (Auth.js)

**When to use:** authentication in a Next.js App Router project.
**Type:** feature

## Idea

Use Auth.js (NextAuth v5) with a JWT session strategy. Protect routes through
`middleware.ts` at the app root — not per-page guards. The session is read
server-side via `auth()`; never pass raw tokens to client components.

## Conventions

- One `auth.ts` at the project root exporting `{ auth, handlers, signIn, signOut }`.
- `middleware.ts` runs `auth` for protected path prefixes (e.g. `/app/*`).
- Providers: Credentials, OAuth, or a mix — configured from the validated env
  module.
- Session strategy: `jwt` (stateless). Only switch to `database` when you
  genuinely need server-side session invalidation.
- Never expose the JWT to client code. Reads go through `auth()` in server
  components / actions.
- No client-side access to `NEXTAUTH_SECRET` or any OAuth client secret — they
  belong in the `server` half of `src/env.ts`.
- Sign-in / sign-out flows use server actions, not client-side `signIn()` calls,
  where possible.
