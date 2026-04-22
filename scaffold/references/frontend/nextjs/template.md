# Next.js (App Router)

**When to use:** web app that needs SSR, RSC, or both a frontend and small
server-side API surface.
**Type:** project
**Includes:** backend/testing, devops/github-actions

## Idea

Next.js App Router with React Server Components as the default, client
components only where interactivity requires it (`"use client"` is intentional,
not reflexive). Mutations go through Server Actions or Route Handlers — not
client-side `fetch` to secret-holding endpoints. Env values are validated in
`src/env.ts`, split into `server` and `client` sections so secrets can't leak
into the bundle.

## Conventions

- Layout: `app/` for routes, `components/` for shared components, `lib/` for
  server utilities, `src/env.ts` for the validated env module (use `@t3-oss/env-nextjs`).
- RSC-first. Reach for `"use client"` only when you need state, effects, or
  browser APIs.
- Mutations: Server Actions. Wrap them to return a typed result shape.
- Data fetching: `fetch` in server components with explicit `cache` / `next`
  options. No raw `useEffect` fetching in the browser.
- Images: `next/image`. Fonts: `next/font`.
- TypeScript strict. ESLint with `next/core-web-vitals`.
- Never read `process.env.X` outside `src/env.ts`.
