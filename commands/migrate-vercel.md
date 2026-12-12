---
name: migrate-vercel
description: "Audit and migrate a Vercel / Next.js (and optionally Supabase) project to Vigebit"
---

# Migrate from Vercel to Vigebit

1. Call `vibegit_whoami`, `vibegit_detect`, and `vibegit_migrate` with `from: "vercel"` and `dryRun: true`.
2. If the project uses Supabase, evaluate eligibility and ask the user whether to keep Supabase (Option 1 — hosting only) or migrate both hosting and database (Option 2) before editing any files.
3. Apply safe migration changes via `vibegit_migrate` (`dryRun: false`), migrate `vercel.json` rules to `next.config.*`, remove `@vercel/*` runtime SDKs and `runtime = 'edge'`, and classify `.env` secrets safely into `.vault`.
4. Run `vibegit_doctor`, verify `npm run build`, deploy via `vibegit_deploy`, and remind the user to update OAuth/Supabase Redirect URLs before removing Vercel.
