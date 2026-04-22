# Rate limiting & security headers

**When to use:** any HTTP API exposed to the internet (directly or behind a CDN).
**Type:** feature

## Idea

Two middlewares wired into the app factory **before** route registration: a rate
limiter and a security-headers middleware. Both read any tunables from the
validated env module.

## Non-negotiables

- **Rate limit default:** 100 requests / 15 minutes / IP. Whitelist health
  endpoints. Override per-route only when justified (e.g. tighter on
  `/auth/login`).
- **Security headers** must include: `Content-Security-Policy`,
  `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`,
  `Referrer-Policy`, `X-Frame-Options`.
- Wire both middlewares **before** routes, so they cover every endpoint.

## Picker

| Stack   | Rate limiter          | Headers                   |
|---------|-----------------------|---------------------------|
| Node.js | `express-rate-limit`  | `helmet`                  |
| Python  | `slowapi`             | `secure`                  |
| Go      | `tollbooth`           | hand-rolled middleware    |
