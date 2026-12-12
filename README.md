# Vigebit Deploy for Cursor

Deploy full-stack **Next.js**, **Vite / React / Vue / Svelte / Astro**, and static web apps directly from **Cursor** to **[Vigebit](https://vigebit.com)** with **Artifact-First local builds** (zero server build CPU), built-in **PostgreSQL & VibeDB**, **VibeAuth** end-user login, **VibeFiles** uploads, **AES-256-GCM `.vault` secrets**, Vercel migration, runtime logs, and 1-second rollbacks.

## Prerequisites

- **Node.js 18+** (Node 22 LTS recommended) with `npx` available on your `PATH`.
- **One-time Vigebit sign-in** in your terminal (browser device login, no manual token pasting into chat):

  ```bash
  npx vigebit login --web
  ```

- Optional: set `VGIT_LANG=vi` (or run `npx vigebit config lang vi`) to switch CLI and MCP responses from English (default) to Vietnamese.

## Local Installation (Before Marketplace Listing)

1. Clone or copy this plugin into Cursor's local plugin directory:

   ```bash
   git clone https://github.com/mvtctn/vigebit-cursor-plugin ~/.cursor/plugins/local/vigebit-deploy
   ```

2. Restart Cursor or run **Developer: Reload Window**.
3. Open **Customize** in the Cursor sidebar to verify that **Vigebit Deploy** rules, skills, commands, agent, and the `vigebit` MCP server are loaded.

## What Is Included

### Rules (`rules/vigebit-guardrails.mdc`)

Enforces Artifact-First build hygiene (`output: 'standalone'`, `< 35 MB` bundle budget, dynamic `PORT`), Zero-Leak secret handling, idempotent SQL migrations, and mandatory user confirmation before any destructive database action or rollback.

### Skills (`skills/`)

| Skill | Purpose |
| :--- | :--- |
| `vigebit-deploy` | End-to-end Artifact-First workflow: verify login, detect framework, scaffold from templates, run `vibegit_doctor`, deploy live, verify HTTP 200, inspect logs, and roll back safely. |
| `vigebit-database` | Provision and manage PostgreSQL & `window.VibeDB` tables, seed rows, set `VIBEDB_POLICY` (`read-only`, `public`, `rls`), write idempotent `.sql` migrations, and integrate `VibeAuth` & `VibeDB.files`. |
| `vigebit-vault` | Manage AES-256-GCM encrypted `.vault` environment variables, remediate hardcoded API keys (`npx vigebit vault fix`), and call external APIs safely from static apps via `window.VibeDB.proxy`. |
| `vigebit-migrate-vercel` | Audit and migrate Vercel / Next.js projects (and optionally Supabase databases) to Vigebit with automatic backups and migration reports. |

### Commands (`commands/`)

- `/deploy` — Preflight check, build locally, deploy live to Vigebit, and verify HTTP 200.
- `/doctor` — Run 10 Vigebit pre-deploy health checks and safely auto-fix standalone, port, `pdfkit`, and secret-leak issues.
- `/migrate-vercel` — Audit and migrate a Vercel / Next.js (and optionally Supabase) project to Vigebit.

### Agent (`agents/vigebit-deployer.md`)

Dedicated deployment and troubleshooting specialist with diagnostic trees for Next.js standalone builds, Windows-to-Linux native binary issues, SQL migration errors, Zero-Leak secret blocks, and runtime 5xx recovery.

### MCP Server (`mcp.json`)

Bundled via `npx -y vigebit mcp` (`stdio`), exposing **20+ native Vigebit tools** (`vibegit_whoami`, `vibegit_detect`, `vibegit_templates`, `vibegit_create`, `vibegit_doctor`, `vibegit_migrate`, `vibegit_deploy`, `vibegit_last_error`, `vibegit_apps`, `vibegit_app_status`, `vibegit_resources`, `vibegit_logs`, `vibegit_history`, `vibegit_rollback`, `vibegit_env_list`, `vibegit_env_set`, `vibegit_db_schema`, `vibegit_db_create_table`, `vibegit_db_rows`, `vibegit_db_query`).

## Security & Privacy

- **Zero-Leak Secrets:** API keys and secrets are never embedded in client bundles or returned in plaintext. Static apps proxy secret-bearing calls through `window.VibeDB.proxy` with `{{YOUR_API_KEY}}` substitution on the server.
- **Destructive Guardrails:** Rollbacks (`vibegit_rollback`), destructive SQL (`DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`), and row deletions always require explicit user confirmation.
- **Browser Auth Only:** Authentication happens directly in your browser via `npx vigebit login --web`.

## Links

- Website: https://vigebit.com
- MCP & Plugin Guide: https://vigebit.com/guide/mcp
- Support: https://vigebit.com/support
- Privacy Policy: https://vigebit.com/privacy
- Terms of Service: https://vigebit.com/legal
