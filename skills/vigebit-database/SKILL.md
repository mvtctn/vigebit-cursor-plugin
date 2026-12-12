---
name: vigebit-database
description: "Provision and manage PostgreSQL schemas, window.VibeDB tables, idempotent .sql migrations, VibeAuth end-user authentication, and VibeDB.files uploads on Vigebit. Use when designing schemas, creating tables, seeding or querying rows, setting VIBEDB_POLICY, connecting Next.js to DATABASE_URL / Prisma, or adding login and file uploads to a Vigebit app."
---

# Vigebit Database, VibeAuth & VibeFiles Workflow

Every Vigebit app receives an isolated PostgreSQL schema and role
(`vgit_<user>_<app>`). Both static `window.VibeDB` tables and full-stack
Next.js PostgreSQL tables run on PostgreSQL and share the account's unified
Database plan quota.

## 1. Choose the Right Storage Pattern

- **Static / SPA apps (HTML, Vite, React, Vue):** Use the auto-injected
  `window.VibeDB` SDK for tables, `window.VibeAuth` for end-user sign-in, and
  `window.VibeDB.files` for file uploads. Always guard for `localhost` where
  `window.VibeDB` is absent.
- **Next.js / Node standalone apps:** Connect server-side code (Route
  Handlers, Server Actions) to the auto-injected `process.env.DATABASE_URL`
  (for `pg`, Drizzle, `postgres`) or `process.env.PRISMA_DATABASE_URL` (for
  Prisma, includes `schema=` and `connection_limit=4`). Keep connection pools
  at `max: 4` (hard cap is 5 connections, 15s statement timeout).
- **Existing Supabase apps:** Keep `@supabase/supabase-js` unless the user
  explicitly requests migrating off Supabase (use `vigebit-migrate-vercel`).

## 2. Inspect, Create, and Seed Tables via MCP

1. **Always inspect first:** Call `vibegit_db_schema` before writing code that
   reads or writes database tables.
2. **Create tables & seed data:** Call `vibegit_db_create_table` with:
   - `table`: lowercase alphanumeric + underscore name (e.g. `leads`, `orders`).
   - `columns`: string array for VibeDB or typed column objects
     (`text`, `integer`, `bigint`, `decimal`, `boolean`, `timestamp`, `date`,
     `json`, `uuid`) for PostgreSQL.
   - `target`: `"auto"` (default — detects static VibeDB vs Node PostgreSQL),
     `"vibedb"`, or `"postgres"`.
   - `seedRows`: optional initial records.
   - `policy`: set `VIBEDB_POLICY` in `.vault` when needed:
     - `"read-only"` (default for new apps): public read, owner-only write.
     - `"public"`: public read/write (use only for non-sensitive public forms,
       waitlists, lead capture, or leaderboards).
     - `"rls"`: per-user isolation tied to `window.VibeAuth` (`_ownerId`).
     - `"authenticated"`: any signed-in `VibeAuth` user can access.
     - `"private"`: app owner only.
3. **Read and mutate rows safely:** Call `vibegit_db_rows` (`action: "list"`,
   `"insert"`, `"update"`, `"delete"`).
4. **Run SQL queries:** Call `vibegit_db_query` (returns up to 1,000 rows,
   15s timeout).

## 3. Destructive SQL & Row Deletion Guardrails

- Destructive operations (`DROP`, `TRUNCATE`, `DELETE` or `UPDATE` without
  `WHERE`, `ALTER ... DROP COLUMN`, or `vibegit_db_rows` with
  `action: "delete"`) are blocked by default until `confirmDestructive: true`
  is passed.
- **Never** set `confirmDestructive: true` or pass `--force-sql` without
  showing the exact statement or row IDs to the user and receiving explicit
  confirmation first.

## 4. Idempotent `.sql` Files, SDK Snippets & Limits

When writing `.sql` migration files (`schema.sql`, `01_tables.sql`,
`prisma/migrations/*/migration.sql`, `drizzle/*.sql`) or integrating
`window.VibeDB`, `window.VibeAuth`, and `window.VibeDB.files`, read
[references/sql-and-sdk.md](./references/sql-and-sdk.md).
