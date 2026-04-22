# Docker

**When to use:** services that ship as containers (most backends).
**Type:** feature

## Idea

A multi-stage `Dockerfile` at the repo root — a `builder` stage that installs
and compiles, and a minimal `runner` stage that copies only the built artifacts.
Run as a non-root user, pin the base image, and use the smallest idiomatic base
for the stack (`alpine`, `slim`, `distroless`). Add a `docker-compose.yml` only
when the project genuinely has external services (DB, cache, queue) to run
locally.

## Non-negotiables

- **Two stages**: builder + runner. No single-stage images.
- **Pin the base image tag** (e.g. `node:20-alpine`, not `node:latest`).
- **Non-root runtime user** in the runner stage.
- **Copy only what's needed** into the runner — no source, no dev dependencies.
- Expose exactly one port.
- `.dockerignore` must exclude `node_modules`, `.git`, `.env`, build caches.

## Canonical Node.js example

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder --chown=app:app /app/node_modules ./node_modules
COPY --from=builder --chown=app:app /app/dist ./dist
COPY --from=builder --chown=app:app /app/package.json ./package.json
USER app
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

For Python use `python:3.12-slim` with a wheels-install builder stage; for Go
use `golang:1.22-alpine` + `gcr.io/distroless/static:nonroot`.

## `docker-compose.yml` (local dev, only when needed)

Include it when a DB/cache/queue is required locally. Use a named volume for
data and a `healthcheck` so `depends_on: condition: service_healthy` works.

## Clarifying questions

- Just a `Dockerfile`, or also `docker-compose.yml` with local services?
