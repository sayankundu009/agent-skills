# Database / ORM

**When to use:** any service that persists state.
**Type:** feature

## Idea

One client singleton exported from a single module, reused everywhere. Schema
changes go through versioned migrations — never ad-hoc `sync`/`push` in
production. The agent picks the idiomatic driver for the stack (Prisma / Drizzle
for Node, SQLAlchemy for Python, GORM or `database/sql` for Go) based on the
user's answers.

## Non-negotiables

- **Singleton client**, exported from one module (e.g. `src/lib/prisma.ts`,
  `app/lib/db.py`). Never construct a new client inside request handlers.
- **Migrations only.** Never use `db.sync()`, `prisma db push`, or equivalent in
  production paths. Generate a migration file (`prisma migrate dev`,
  `alembic revision`, `goose up`, …).
- **No raw SQL from user input.** Use parameterized queries or the query builder.
- **Transactions** for any write that spans more than one table.
- **Indexes** on every foreign key and on columns used in frequent `WHERE`s.
- The connection URL comes from the validated env module.
- The migration command is documented in the README. The skill does not run it.

## Clarifying questions

- Which database? (PostgreSQL, MySQL, SQLite, MongoDB, Redis, ...)
- Which ORM / query builder? (Prisma, Drizzle, TypeORM, SQLAlchemy, Mongoose, ...)
