---
name: vigebit-deploy
description: "Build locally and deploy Next.js, Vite, React, Vue, Svelte, Astro, or static web apps to Vigebit (vigebit.com) using Artifact-First builds, pre-deploy health checks, encrypted .vault secrets, live verification, runtime logs, and instant rollbacks. Use when the user asks to deploy an app to Vigebit, scaffold a new Vigebit app from templates, check deployment status or logs, troubleshoot a failed build, or roll back a release."
---

# Vigebit Deploy Workflow (Artifact-First)

Vigebit builds apps **locally on the user's machine** and uploads only the
compiled build artifact (zero server build CPU, bundle budget `< 35 MB`).
Prefer the bundled Vigebit MCP tools (`vibegit_*`) whenever connected; fall
back to `npx vigebit <command>` (or `vgit <command>`) if needed.

## Standard Deployment Procedure

1. **Verify authentication and inspect the project**
   - Call `vibegit_whoami`.
   - If not signed in, do **not** ask for passwords or tokens. Instruct the
     user to run `npx vigebit login --web` in a terminal to complete browser
     sign-in, then continue.
   - If `canDeploy` is `false` (`TERMS_REQUIRED`), share the returned legal URL
     so the user can accept the terms before deploying.
   - Call `vibegit_detect` on the project folder to inspect the framework,
     package manager, build output folder, `.env` files, database usage, and
     monorepo subfolders.

2. **New app from scratch (optional)**
   - Call `vibegit_templates` (pass `lang: "vi"` if the user is speaking
     Vietnamese, otherwise `"en"`) to browse the 5 base starters (`landing`,
     `blog`, `crud`, `form`, `nextjs`) and the complete web template library.
   - Call `vibegit_create` with the chosen `template`, lowercase kebab-case
     `name`, and parent `dir`.
   - Customize brand copy, imagery, and tables to match the user's request
     before deploying the returned app directory.

3. **Run pre-deploy health checks**
   - Call `vibegit_doctor` on the project folder.
   - If safe auto-fixes are reported (Next.js `output: "standalone"`, `pdfkit`
     font tracing, hardcoded server ports, `.gitignore`), re-run
     `vibegit_doctor` with `fix: true` (originals are backed up in
     `.vgit/backup/`).
   - For framework-specific constraints (Vite, Next.js standalone, CRA, Astro,
     SvelteKit, Nuxt, Angular, Remix, unsupported stacks), consult
     [references/framework-rules.md](./references/framework-rules.md).

4. **Check secrets and build locally**
   - Ensure no API keys are hardcoded in source code and no secrets use
     `NEXT_PUBLIC_*` / `VITE_*` prefixes. If hardcoded keys exist, follow the
     `vigebit-vault` skill (`vgit vault scan` / `vgit vault fix`).
   - Verify `npm run build` succeeds locally with zero TypeScript or bundler
     errors.

5. **Deploy and handle errors iteratively**
   - Call `vibegit_deploy` (pass `subdir` when deploying a subfolder inside a
     monorepo; pass `reloadEnv: true` if `.env*` values changed after the
     initial deploy).
   - If deployment fails, inspect the returned error report or call
     `vibegit_last_error` (reads `.vgit/last-error.md`), fix the root cause
     locally, and re-run `vibegit_deploy`. Stop and report to the user after at
     most 5 failed attempts.

6. **Verify live status and share URLs**
   - Confirm `🟢 RUNNING (HTTP 200)` and run `vibegit_app_status` to check HTTP
     response, active build, domains, database, and recent logs.
   - Share the live HTTPS URL (`https://<app>-<code>.vigebit.app` or custom
     domain) with the user. For static apps, also share the commit preview and
     review link (`/preview/<user>/<app>/<code>`) when the user needs
     stakeholder feedback.

## Post-Deploy Operations

- **Inspect runtime logs (Next.js / Node):** Call `vibegit_logs` (static apps
  do not emit server logs).
- **Check apps & plan quotas:** Call `vibegit_apps` and `vibegit_resources` to
  review RAM, CPU seconds, artifact size, database usage, VibeFiles usage, and
  plan limits.
- **Instant rollback (1 second, no rebuild):**
  1. Call `vibegit_history` to list saved builds and their `versionId`.
  2. Present the target version to the user and obtain **explicit
     confirmation** before calling `vibegit_rollback`.
- **Collaborator deploys:** When deploying to another owner's app as an invited
  `maintainer`, link first via `npx vigebit init <owner> <app-slug>`, then
  deploy.
- **3-Tier Hybrid Build (`--docker`, BYO-CI & Team Guards):**
  - If the project uses native addons (`sharp`, `prisma`, `bcrypt`, `better-sqlite3`) on Windows/macOS, run `npx vigebit doctor --fix` (11 checks incl. Prisma `binaryTargets`) or build in a Linux container via `npx vigebit deploy --docker`.
  - For teams or monorepos, generate a Node 22 GitHub Actions workflow (concurrency lock + PR preview) via `npx vigebit init <user> <app> <dir> --ci`.
  - If deploy returns `403 CI_ONLY_PRODUCTION` or `400 GIT_COMMIT_REQUIRED`, commit cleanly and push via GitHub Actions (or use `--preview` for local review links).
