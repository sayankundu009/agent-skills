# Logging

**When to use:** every backend service.
**Type:** feature

## Idea

One structured logger, configured once from the validated env module, used
everywhere. Always log structured key-value data — never concatenated strings.

## Non-negotiables

- Log level comes from the validated env module (`env.LOG_LEVEL`), never from
  `process.env` / `os.getenv` directly.
- JSON output in production; a pretty transport is fine in development only.
- Log structured data: `logger.info({ userId }, 'user logged in')` — not string
  concatenation.
- Never log secrets, tokens, or full request bodies.

## Picker

| Stack   | Default                                              |
|---------|------------------------------------------------------|
| Node.js | `pino` (JSON by default, `pino-pretty` in dev)       |
| Python  | `structlog` (or stdlib `logging` + JSON formatter)   |
| Go      | `log/slog` (stdlib JSON handler)                     |
| Rust    | `tracing` + `tracing-subscriber`                     |

## Clarifying questions

- Use the stack default, or a specific logger preference?
