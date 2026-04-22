# React (SPA)

**When to use:** single-page app without SSR needs.
**Type:** project
**Includes:** backend/testing, devops/github-actions

## Idea

Vite + React + TypeScript in strict mode. One component per file, colocated
styles, data fetching through a cache (TanStack Query / SWR) rather than raw
`useEffect`. Env values surface to the browser only through `import.meta.env`
and go through a validated module at `src/config/env.ts`.

## Conventions

- Structure: `src/{components,pages,hooks,lib,config}/` — feature folders are
  fine once the app has real size. No generic `utils/` grab-bag.
- Routing: React Router (data router API). One route file.
- State: component-local first, then React context, then a store (Zustand) only
  when context causes re-render pain. Redux is opt-in, not default.
- Data: TanStack Query for server state. Never put server state in Zustand.
- Styling: either Tailwind or CSS Modules — pick one per project, don't mix.
- TypeScript: `strict: true`. No `any`.
- Testing: Vitest + React Testing Library. No snapshot-only tests.
- Accessibility: every interactive element has an accessible name; use semantic
  HTML before ARIA.
