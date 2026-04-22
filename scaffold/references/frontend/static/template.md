# Static site

**When to use:** marketing pages, docs, or any site that is truly static HTML/CSS/JS.
**Type:** rules-only

## Idea

Hand-written HTML, CSS, and a small amount of vanilla JS. No framework, no
bundler unless there's a real reason (multi-page asset sharing, TypeScript,
Sass). Optimize for Lighthouse scores and cold-load time — this is the main
reason to pick static over a framework.

## Conventions

- Single `index.html` at the root; additional pages as sibling files
  (`about.html`, `contact.html`).
- Styles in one or two CSS files — no inline `<style>` blocks beyond truly
  critical above-the-fold CSS.
- JS is additive only. The page must render and be usable with JS disabled.
- Assets under `assets/{images,fonts,icons}/`. Images are compressed and
  correctly sized; prefer `webp` or `avif` with a `<picture>` fallback.
- Targets: Lighthouse Performance ≥ 90, Accessibility ≥ 95.
- No tracking / analytics snippets committed — they're injected by the host.
