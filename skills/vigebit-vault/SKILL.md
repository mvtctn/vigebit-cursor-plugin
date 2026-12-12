---
name: vigebit-vault
description: "Manage AES-256-GCM encrypted .vault environment variables, remediate hardcoded API keys, and call external APIs from static apps via window.VibeDB.proxy with Zero-Leak secret substitution. Use when setting or rotating secrets, fixing secret-scanner deploy blocks, configuring PROXY_ALLOWED_HOSTS, or integrating OpenAI, Gemini, Anthropic, Telegram, PayOS, VietQR, or Resend APIs on Vigebit."
---

# Vigebit Zero-Leak `.vault` & API Proxy

Vigebit encrypts runtime secrets with **AES-256-GCM** inside `.vault` and
blocks deploys if hardcoded API keys appear in source code or build output.

## 1. Classify Environment Variables Correctly

| Kind | Where to Put It | Examples |
| :--- | :--- | :--- |
| Public browser config | `.env.local` with `NEXT_PUBLIC_` or `VITE_` prefix (baked at build time) | `VITE_APP_NAME`, `NEXT_PUBLIC_SUPABASE_URL` |
| Server-only secret (Next.js) | `.vault` via `vibegit_env_set` (no `NEXT_PUBLIC_` prefix) | `OPENAI_API_KEY`, `AUTH_SECRET` |
| Secret used by a static / SPA app | `.vault` + `window.VibeDB.proxy(...)` | `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN` |

Never place secret keys in `NEXT_PUBLIC_*` or `VITE_*` variables.

## 2. Manage `.vault` via MCP

- **Inspect variable names (masked):** Call `vibegit_env_list`.
- **Set or rotate secrets:** Call `vibegit_env_set` with `{ vars: { KEY: "value" } }`.
  - On Next.js / Node apps, call `vibegit_deploy` afterward so the running
    worker reloads the updated environment.
  - On first deploy, `vibegit_deploy` automatically uploads `.env` /
    `.env.local` to `.vault`; to force a reload on later deploys, pass
    `reloadEnv: true`.

## 3. Remediate Hardcoded Secrets (`vgit vault fix`)

If deployment is blocked by the hardcoded secret scanner, never bypass the
check. Remediate safely:

```bash
npx vigebit vault scan               # List masked findings and suggested env names
npx vigebit vault fix --dry-run      # Preview every code change without modifying files
npx vigebit vault fix --yes          # Encrypt into .vault, back up to .vgit/backup/, patch code
```

Remind the user that any key previously committed to Git or pushed to GitHub
must be rotated at the upstream provider and updated via `vibegit_env_set`.

## 4. Call Secret-Bearing External APIs from Static Apps (`window.VibeDB.proxy`)

Use `{{SECRET_NAME}}` placeholders so the Vigebit proxy injects the secret
server-side and redacts secrets from responses:

```js
const res = await window.VibeDB.proxy(
  'https://api.openai.com/v1/chat/completions',
  {
    method: 'POST',
    headers: {
      Authorization: 'Bearer {{YOUR_API_KEY}}',
      'Content-Type': 'application/json',
    },
    body: {
      model: 'gpt-4o-mini',
      messages: [{ role: 'user', content: prompt }],
    },
  },
);
// res = { ok, status, data, error }
```

### Proxy Security & Host Allowlist Rules

- Place `{{SECRET_NAME}}` only in header values, URL paths (e.g., Telegram
  `.../bot{{TELEGRAM_BOT_TOKEN}}/sendMessage`), or query parameter values
  (`?key={{GEMINI_API_KEY}}`).
- Do **not** put secrets in the JSON request body (rejected with HTTP 400).
  If a provider strictly requires a secret in the body (such as an OAuth
  `client_secret`), explicitly allowlist the variable name via
  `vibegit_env_set` with `PROXY_BODY_SECRETS=MY_CLIENT_SECRET`.
- Built-in provider prefixes (`OPENAI_*`, `ANTHROPIC_*`, `CLAUDE_*`,
  `GEMINI_*`, `GOOGLE_AI_*`, `DEEPSEEK_*`, `GROQ_*`, `OPENROUTER_*`,
  `TELEGRAM_*`, `RESEND_*`, `ZALO_*`, `PAYOS_*`, `VIETQR_*`, `SEPAY_*`) route
  automatically to their official HTTPS hosts.
- For custom API hosts, set `PROXY_ALLOWED_HOSTS` in `.vault` using exact host
  bindings (e.g. `api.example.com=MY_API_KEY`). Wildcard hosts never receive
  secrets, and private/localhost targets are blocked against SSRF.
- Respect proxy budgets (60 req/min per app, 20 req/min per IP, 2,000 req/day)
  by caching reusable responses in `VibeDB` instead of calling the proxy on
  every keystroke.
