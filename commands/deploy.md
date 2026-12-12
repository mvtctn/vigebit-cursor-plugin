---
name: deploy
description: "Run pre-deploy health checks, build locally, deploy to Vigebit, and verify HTTP 200"
---

# Deploy to Vigebit

Execute the Vigebit Artifact-First deployment workflow for the current project:

1. Call `vibegit_whoami`. If not signed in, instruct the user to run `npx vigebit login --web` and wait for confirmation.
2. Call `vibegit_detect` on the project folder to confirm framework, build directory, `.env` files, and monorepo subfolders.
3. Call `vibegit_doctor` (and re-run with `fix: true` if safe auto-fixes are reported).
4. Verify local `npm run build` succeeds with zero errors and bundle size stays under 35 MB.
5. Call `vibegit_deploy`. On failure, read `vibegit_last_error`, fix locally, and retry up to 5 times.
6. Call `vibegit_app_status` to confirm `🟢 RUNNING (HTTP 200)` and share the live HTTPS URL (and preview review link for static apps).
