---
name: doctor
description: "Run 10 Vigebit pre-deploy health checks and safely auto-fix standalone, port, pdfkit, and secret-leak issues"
---

# Vigebit Doctor

Audit the current project for Vigebit production readiness:

1. Call `vibegit_detect` and `vibegit_doctor` on the project directory.
2. Present a clear summary of all passing checks, warnings, and blockers (`output: 'standalone'`, `pdfkit` fonts, hardcoded ports, `NEXT_PUBLIC_*` / `VITE_*` secret leaks, `.gitignore`, Edge Runtime, bundle size, and SQL safety).
3. If safe auto-fixes are available, ask or run `vibegit_doctor` with `fix: true` (originals are backed up in `.vgit/backup/`).
4. If hardcoded secrets are found, guide the user through `npx vigebit vault scan` and `npx vigebit vault fix --dry-run`.
