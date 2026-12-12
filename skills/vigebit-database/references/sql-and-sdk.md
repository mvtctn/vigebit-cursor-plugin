# Vigebit SQL, VibeDB, VibeAuth & VibeFiles Reference

## Idempotent `.sql` Migration Rules

Place `.sql` files at the app root (outside `supabase/`). Every statement must
be safe to re-run on repeated deploys:

- Use `CREATE TABLE IF NOT EXISTS ...`, `CREATE INDEX IF NOT EXISTS ...`, and
  `ALTER TABLE ... ADD COLUMN IF NOT EXISTS ...`.
- Seed rows with `INSERT INTO ... VALUES (...) ON CONFLICT (id) DO NOTHING;`.
- Do **not** include `DROP TABLE`, `TRUNCATE`, `CREATE SCHEMA`, `CREATE ROLE`,
  `GRANT ... TO`, `SET ROLE`, `COPY ... FROM`, or Supabase-specific objects
  (`auth.users`, `auth.uid()`, `storage.*`).
- Omit schema prefixes (`orders`, not `public.orders`) — `search_path` is
  scoped automatically to the app's isolated schema.
- Allowed extensions: `pgcrypto`, `uuid-ossp`, `citext`, `pg_trgm`.
- For tables used with `window.VibeDB`, use `id TEXT PRIMARY KEY` and scalar
  column types (`TEXT`, `INTEGER`, `NUMERIC`, `BOOLEAN`, `TIMESTAMPTZ`).

```sql
CREATE TABLE IF NOT EXISTS products (
  id         TEXT PRIMARY KEY,
  name       TEXT NOT NULL,
  price      INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS products_created_idx ON products (created_at);

INSERT INTO products (id, name, price)
VALUES ('p-001', 'Starter Kit', 19)
ON CONFLICT (id) DO NOTHING;
```

## `window.VibeDB` (Static / SPA Apps)

Automatically injected on Vigebit-hosted pages via `/__vibegit/db.js`. Always
guard for local development where `window.VibeDB` is undefined:

```js
const db = window.VibeDB;

// Read (newest first, up to 1,000 rows per call; filter/sort client-side)
const rows = db ? await db.from('orders').select() : [];
const page2 = db ? await db.from('orders').select({ limit: 50, offset: 50 }) : [];
const top10 = db ? await db.from('orders').range(0, 9) : [];
const total = db ? await db.from('orders').count() : 0;

// Insert — ALWAYS generate a unique string id so the row can be deleted/updated
await db.from('orders').insert({
  id: crypto.randomUUID(),
  customer: 'Alex',
  total: 49,
  status: 'new',
  created_at: new Date().toISOString(),
});

// Delete by id (to update a row: delete then insert with the same id)
await db.from('orders').delete(rowId);
```

Limits: max 64 KB per row, 10,000 rows per table, 200 tables per app, 120
requests/minute per IP. Never call `VibeDB.sql(...)` in public client pages
(owner-authenticated admin usage only).

## Next.js Server-Side PostgreSQL (`DATABASE_URL`)

```ts
// src/lib/db.ts — share one Pool instance across requests (max 4 connections)
import { Pool } from 'pg';

const globalForPg = globalThis as unknown as { pool?: Pool };
export const pool =
  globalForPg.pool ??
  new Pool({ connectionString: process.env.DATABASE_URL, max: 4 });

if (process.env.NODE_ENV !== 'production') globalForPg.pool = pool;
```

- For Prisma, set `url = env("PRISMA_DATABASE_URL")` (or `env("DATABASE_URL")`)
  and include `binaryTargets = ["native", "debian-openssl-3.0.x"]` in
  `generator client`.
- Local `DATABASE_URL` values pointing to `localhost` are automatically ignored
  in production and replaced with the app's managed PostgreSQL connection.

## `window.VibeAuth` (End-User Authentication)

- Supports zero-config Google OAuth PKCE and 6-digit Email OTP / Magic Link,
  isolated per app.
- For static apps, combine `window.VibeAuth` with `VIBEDB_POLICY=rls` so each
  inserted row is automatically scoped to `_ownerId`.
- For Next.js apps, Vigebit automatically injects `VIBEAUTH_JWT_SECRET` for
  server-side HS256 JWT verification, or use Auth.js / better-auth backed by
  `DATABASE_URL`.

## `window.VibeDB.files` (VibeFiles Secure Uploads)

```js
const { file, key, link } = await window.VibeDB.files.upload(fileInput.files[0]);
// key is returned ONLY once — store in a private/rls table, never in a public table
const signed = await window.VibeDB.files.link(file.id, key, 3600); // 60s..7d
await window.VibeDB.files.share(file.id, key, true); // false revokes all links
await window.VibeDB.files.remove(file.id, key);
```

- Files are private by default (unauthorized requests return `404`).
- Upload permission is controlled by `.vault` variable `VIBEFILES_UPLOAD`:
  `owner` (default for new apps), `public` (allow visitor uploads), or `off`.
- Executable files, macros, hidden files, double extensions, mismatched magic
  bytes, and malware are blocked automatically. Max 50 MB per file.
