---
name: vigebit-migrate-vercel
description: "Audit and migrate a Vercel / Next.js (and optionally Supabase) project to Vigebit with automated standalone configuration, Zero-Leak .env classification, backups, and live verification. Use when the user asks to move an existing Vercel app, replace vercel.json or @vercel/* packages, or decide whether to keep or migrate Supabase when moving to Vigebit."
---

# Migrate from Vercel (and Supabase) to Vigebit

## 1. Audit First Without Modifying Code

1. Call `vibegit_whoami` and `vibegit_detect` on the project folder.
2. Call `vibegit_migrate` with `from: "vercel"` and `dryRun: true` to inspect:
   - `next.config.*` (`output: "standalone"` readiness)
   - `vercel.json` (`rewrites`, `redirects`, `headers`, unsupported `crons`)
   - Vercel-specific packages (`@vercel/analytics`, `@vercel/speed-insights`,
     `@vercel/kv`, `@vercel/blob`, `@vercel/postgres`, `@vercel/edge-config`)
   - Edge Runtime (`export const runtime = 'edge'`), `VERCEL_URL`, and `pdfkit`
   - `.env` / `.env.local` secret classification (Zero-Leak)

## 2. If the Project Uses Supabase, Ask the User Before Editing

Never silently decide whether to keep or drop Supabase. First evaluate
eligibility for Option 2, explain any blockers clearly, and ask the user to
choose:

- **Option 1 — Keep Supabase, migrate hosting only (recommended default):**
  Least code change; auth, database, storage, and realtime stay on Supabase.
- **Option 2 — Migrate both hosting and database to Vigebit:**
  Only eligible if the app does **not** depend on Supabase Realtime
  (`.channel()`), Supabase Edge Functions, `pg_cron`/`pg_net`, or
  `supabase.storage` (unless replaced with `VibeDB.files` or S3/R2). Note that
  hashed Supabase Auth passwords cannot be exported, so end users must sign up
  or reset passwords if moving off Supabase Auth (to `VibeAuth` or
  Auth.js/better-auth).

Record the user's decision in `.vgit/MIGRATION.md` so follow-up sessions do not
ask again.

## 3. Execute Migration

1. Run `vibegit_migrate` with `from: "vercel"` and `dryRun: false` (backups
   are written to `.vgit/backup/` and a report to `.vgit/migration-report.md`).
2. Pull environment variables from Vercel if missing locally (ask the user to
   run `vercel env pull .env.local` or copy from Vercel Settings).
3. Move `rewrites`, `redirects`, and `headers` from `vercel.json` into
   `next.config.*`, warn the user if `crons` existed, and remove `vercel.json`.
4. Remove `@vercel/analytics` / `@vercel/speed-insights` components and remove
   `export const runtime = 'edge'`. Replace any `@vercel/kv|blob|postgres`
   usage or flag it to the user.
5. **If Option 1 (keep Supabase):**
   - Keep `@supabase/supabase-js` (`vgit` skips local `.sql` automatically).
   - Verify `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or
     `VITE_*`) exist in `.env.local` before building.
6. **If Option 2 (migrate off Supabase):**
   - Create idempotent `01_schema.sql` (drop `auth.*`, `storage.*`, and
     Supabase-specific RLS policies).
   - For Next.js server DB access, switch to `pg` / Drizzle / Prisma using
     `process.env.DATABASE_URL` (`PRISMA_DATABASE_URL` for Prisma).
   - For static / SPA apps, switch to `window.VibeDB` (plus `window.VibeAuth`
     with `VIBEDB_POLICY=rls` if end-user login is needed).
   - Instruct the user to export existing data themselves with `pg_dump` (never
     handle database passwords directly), remove `@supabase/*`, and deploy with
     `--with-sql`.

## 4. Health Check, Deploy & Cutover Safety

1. Run `vibegit_doctor` (with `fix: true` when safe) and verify local
   `npm run build` passes with zero errors.
2. Call `vibegit_deploy` and verify `vibegit_app_status` returns HTTP 200.
3. Remind the user to add the new live URL
   (`https://<app>-<code>.vigebit.app` and `/**`) to Supabase / OAuth Redirect
   URLs if applicable.
4. **Cutover safety:** Advise the user **not** to delete their existing Vercel
   or Supabase projects until they have verified login, reads, and writes in
   production on Vigebit.
