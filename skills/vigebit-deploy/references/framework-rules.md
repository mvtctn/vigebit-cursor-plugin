# Vigebit Framework & Build Reference

## Supported vs. Unsupported Stacks

- **Supported:**
  - Static & SPA apps: plain HTML (`index.html`), Vite (React, Vue, Svelte),
    Create React App, Astro (static), SvelteKit (`adapter-static`), Nuxt
    (`nuxt generate`), Angular, Remix / React Router 7 (SPA mode).
  - Full-stack Next.js App Router with `output: 'standalone'`.
- **Not supported:** Custom Express/Fastify/Koa standalone servers,
  Python/PHP/Go/Java backends, Dockerfiles, standalone WebSocket/Socket.io
  servers, cron jobs, Edge Runtime (`export const runtime = 'edge'`),
  SQLite/local disk databases, or Vercel-proprietary SDKs (`@vercel/kv`,
  `@vercel/blob`, `@vercel/postgres`, `@vercel/edge-config`, `vercel.json`
  rewrites/crons).

## Project Structure Rules

- One deployable app per directory containing `package.json` (with
  `"scripts": { "build": "..." }` and a lockfile) or `index.html`.
- Artifact bundle budget: **under 35 MB**. Keep large media on a CDN or in
  VibeFiles; avoid shipping `node_modules` (except what Next.js standalone
  traces), `.next/cache`, `.env*`, or `*.pem` / `*.key`.
- Linux production hosts are **case-sensitive**: match exact file casing in
  every import (`./Header` vs `./header`).
- Apps serve from domain root (`/`). Use root-relative asset paths
  (`/images/logo.png`) or bundler imports.

## Vite (React / Vue / Svelte)

- Leave `base` unset or set `base: '/'`. Never hardcode GitHub Pages subpath
  prefixes in routes or asset URLs.
- Use `BrowserRouter` without a hardcoded subpath `basename` (SPA fallback
  serves `index.html` for extensionless routes).
- Public browser env vars use the `VITE_` prefix and must exist in
  `.env` / `.env.local` at build time. Never put secrets in `VITE_*`.
- Build output directory: `dist/`.

## Next.js (App Router Standalone)

- Set `output: 'standalone'` in `next.config.*`. Use `output: 'export'` only
  for purely static exports.
- In monorepos, set `outputFileTracingRoot: path.join(__dirname)` so
  `server.js` lands at the root of `.next/standalone/`.
- Listen on the platform-injected `PORT` and `HOSTNAME` (never hardcode
  port `3000`).
- Pages that query databases or live APIs at request time must export
  `export const dynamic = 'force-dynamic'` so prerendering does not fail.
- Wrap `useSearchParams()` in a `<Suspense>` boundary.
- Remove `export const runtime = 'edge'` and `@vercel/*` analytics or storage
  SDKs.
- Native addons built on Windows (`bcrypt`, `sharp`, `canvas`,
  `better-sqlite3`) may fail on Linux VPS hosts: prefer pure JS alternatives
  (`bcryptjs`) and set `images: { unoptimized: true }` if `next/image`
  optimization fails.
- Server-only secrets belong in `.vault` without `NEXT_PUBLIC_` and are read
  at runtime via `process.env.<KEY>`.

## Other Static Frameworks

| Framework | Requirement | Output Directory |
| :--- | :--- | :--- |
| Create React App | `npm run build` | `build/` |
| Astro | Default static output | `dist/` |
| SvelteKit | `@sveltejs/adapter-static` with `fallback: 'index.html'` | `build/` |
| Nuxt | `"build": "nuxt generate"` | `.output/public` |
| Angular | `ng build` | `dist/<app>/browser` |
| Remix / React Router 7 | SPA mode | `build/client` |
