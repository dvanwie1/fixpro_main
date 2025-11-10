<!-- FixPro environment setup documented on 2025-11-09 -->
# FixPro Local Environment Setup

Use this guide to bootstrap the complete FixPro development environment on macOS. It covers the core toolchain (Node 24 with npm, Python 3.11, Docker), optional pnpm via Corepack, required CLIs (Supabase, Railway, Vercel, Skyvern), environment variables, and smoke-test commands for the Next.js frontend, Node worker, and self-hosted Skyvern.

> **Zero tolerance for guesswork.** Follow each step in sequence, replace placeholder secrets before running services, and record deviations in the team runbook.

---

## 1. System Prerequisites

| Requirement | Notes |
|-------------|-------|
| macOS 15 (Sequoia) or newer | All commands assume the default `/bin/zsh` shell. |
| Homebrew | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| Git | `brew install git` (if not preinstalled). |
| VPN/Tunnel to FixPro network | Required to reach the self-hosted Skyvern endpoint `https://skyvern.fixpro.internal/api`. |

Ensure Rosetta is enabled on Apple Silicon when running Intel-only binaries (`softwareupdate --install-rosetta`).

---

## 2. Repository Bootstrap

```bash
git clone git@github.com:fixpro/fix_pro-main.git
cd fix_pro-main
```

Install JavaScript dependencies after the toolchain is ready (see §3). Keep the working tree clean; never commit `.env*` files.

---

## 3. Toolchain Installation

### 3.1 Node.js 24.11.0 + npm (pnpm optional)

```bash
brew install fnm             # or install nvm if preferred
fnm install 24.11.0
fnm use 24.11.0
```

Verify:

```bash
node --version   # v24.11.0
npm --version
```

Optional (if you prefer pnpm workspaces):

```bash
corepack enable
corepack prepare pnpm@9 --activate
pnpm --version   # 9.x
```

### 3.2 Python 3.11 for Skyvern CLI

```bash
brew install python@3.11
python3.11 -m ensurepip --upgrade
python3.11 -m pip install --upgrade pip
```

Optional (recommended) virtual environment for Skyvern tools:

```bash
python3.11 -m venv .venv-skyvern
source .venv-skyvern/bin/activate
pip install skyvern
```

### 3.3 Docker Desktop

Skyvern self-hosting and the Supabase emulator require Docker:

```bash
brew install --cask docker
open -a Docker
```

Ensure Docker resources meet Skyvern requirements (at least 4 CPUs & 6 GB RAM).

### 3.4 CLI Utilities

```bash
brew install supabase/tap/supabase
npm install -g @railway/cli vercel@latest
python3.11 -m pip install --upgrade skyvern   # if not using virtual env above
```

Authenticate each CLI:

```bash
supabase login          # paste personal access token (request from Ops)
railway login           # opens browser
vercel login            # opens browser, pick FixPro org
```

Confirm versions:

```bash
supabase --version
railway --version
vercel --version
skyvern --version
```

---

## 4. Environment Variables

All sensitive values live outside version control. Use the following workflow:

1. Duplicate the template when onboarding (use the sanitized template in `docs/env.local.example`):

   ```bash
   cp docs/env.local.example .env.local
   ```

2. Replace any real secrets in working copies with placeholders before committing or sharing.

3. Store production secrets in 1Password (`FixPro > Environment Secrets`).

4. Sync with cloud environments using CLI helpers:

   ```bash
   vercel env pull .env.local
   railway variables import .env.local
   ```

Required keys (use placeholders where noted):

| Variable | Scope | Description |
|----------|-------|-------------|
| `NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co` | Frontend | Public Supabase URL (no secrets). |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY=<supabase-anon-key>` | Frontend | Browser-safe key; rotate per environment. |
| `SUPABASE_URL=https://<project-ref>.supabase.co` | Server/Worker | Same as above for server contexts. |
| `SUPABASE_SERVICE_ROLE_KEY=<supabase-service-role>` | Server/Worker | Keep server-side only; never expose. |
| `SUPABASE_JWT_SECRET=<jwt-secret>` | Server | Used for webhook verification and custom auth flows. |
| `SUPABASE_STORAGE_BUCKET=inspections` | All | Default bucket name; adjust if new bucket created. |
| `SKYVERN_BASE_URL=https://skyvern.fixpro.internal/api` | All | Self-hosted Skyvern endpoint (VPN required). |
| `SKYVERN_API_KEY=<self-hosted-api-key>` | Server/Worker | Generate from Skyvern self-hosted UI. |
| `SKYVERN_WEBHOOK_URL=http://localhost:3000/api/skyvern-webhook` | Frontend/Worker | Update to public URL when deployed. |
| `SKYVERN_TELEMETRY=false` | Optional | Opt-out flag for self-hosted instance. |
| `CHROME_EXECUTABLE_PATH=/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` | Optional | Enables local Chrome control. |
| `BROWSER_TYPE=cdp-connect` | Optional | Pair with local Chrome control. |
| `ENABLE_OPENROUTER=true` | Frontend/Worker | Signals Skyvern + worker to use OpenRouter. |
| `OPENROUTER_API_KEY=<openrouter-key>` | Server/Worker | Provision via OpenRouter dashboard. |
| `OPENROUTER_API_BASE=https://openrouter.ai/api/v1` | All | Override for compatibility. |
| `OPENROUTER_APP_TITLE=FixPro` | All | Attribution header (non-sensitive). |
| `OPENROUTER_HTTP_REFERER=https://fixpro.app` | All | Attribution header (non-sensitive). |
| `LLM_KEY=OPENROUTER` | All | Points Skyvern to the correct provider. |
| `WORKER_POLL_INTERVAL_MS=5000` | Worker | Queue polling cadence. |
| `LOG_LEVEL=info` | Worker | Controls worker logging verbosity. |
| `PDF_BRAND_NAME=FixPro` | Frontend/Worker | Branding metadata for exports. |
| `PDF_BRAND_LOGO_URL=https://assets.fixpro.app/logo.png` | Frontend/Worker | CDN-hosted brand asset. |
| `ESTIMATE_MARKUP_PERCENT=0.45` | Worker | Cost markup multiplier (decimal). |

> **Secret handling:** Never paste live keys into documentation or pull requests. Mask values in screenshots and logs. Use `vercel env ls`, `railway variables list`, and 1Password to validate the latest rotations.

---

## 5. Self-Hosted Skyvern Bootstrap

1. Local (Docker) quickstart (recommended for development):

   ```bash
   git clone https://github.com/skyvern-ai/skyvern.git skyvern-official
   cd skyvern-official
   cp .env.example .env
   cp skyvern-frontend/.env.example skyvern-frontend/.env
   docker compose up -d
   # UI → http://localhost:8080 | API base → http://localhost:8000
   ```

2. Server/VM (Docker) option (persists when your laptop is off):

   ```bash
   git clone https://github.com/skyvern-ai/skyvern.git
   cd skyvern
   cp .env.example .env
   cp skyvern-frontend/.env.example skyvern-frontend/.env
   # set OPENROUTER_API_KEY and telemetry flags inside .env if you plan real task runs
   docker compose up -d
   ```

3. Access the Skyvern dashboard (`http://localhost:8080` or your server URL) and generate an API key (`Settings → API Keys`). Store it in 1Password and update `SKYVERN_API_KEY` locally.
4. Configure server-side LLM provider inside the Skyvern `.env`:

   ```bash
   ENABLE_OPENROUTER=true
   OPENROUTER_API_KEY=<openrouter-key>         # server-side
   LLM_KEY=OPENROUTER
   SKYVERN_TELEMETRY=false                     # optional
   ```

5. For local Chrome control, set:

   ```bash
   CHROME_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
   BROWSER_TYPE=cdp-connect
   ```

6. Verify connectivity:

   ```bash
   # Local defaults
   export SKYVERN_BASE_URL=http://localhost:8000
   curl -i "$SKYVERN_BASE_URL"
   # Once you have a key (path may vary by version):
   curl -i -H "x-api-key: $SKYVERN_API_KEY" "$SKYVERN_BASE_URL/api/v1/health"
   ```

   A `200` response confirms API availability.

---

## 6. Supabase Project Linking

1. Log in with `supabase login`.
2. Link the project:

   ```bash
   supabase link --project-ref <project-ref>
   ```

3. Pull the latest schema (read-only):

   ```bash
   supabase db pull
   ```

4. Generate types if needed:

   ```bash
   supabase gen types typescript \
     --project-id <project-ref> \
     --schema public > supabase/types/database.ts
   ```

5. Migrations workflow:

   ```bash
   supabase migration new add_new_table
   # optional: npm run lint:sql  (add a script if you lint SQL migrations)
   supabase db push         # applies to linked project
   ```

6. Seeds live in `supabase/seed.sql` (create file if none). Never run destructive migrations against production without approvals.

---

## 7. Railway & Worker Setup

1. From the worker directory (`apps/worker` if using a monorepo layout), link the Railway project:

   ```bash
   cd apps/worker
   railway link --project fixpro-dev
   railway variables set SUPABASE_URL=https://<project-ref>.supabase.co
   railway variables set SUPABASE_SERVICE_ROLE_KEY=<service-role>
   railway variables set SKYVERN_API_KEY=<skyvern-key>
   railway variables set OPENROUTER_API_KEY=<openrouter-key>
   ```

2. Deploy locally with cloud variables injected:

   ```bash
   railway run npm run dev    # or npm run start
   ```

3. Deploy to Railway:

   ```bash
   npm run build              # emits dist/
   railway up --service background-worker
   ```

4. Scheduler example (every 5 minutes):

   ```bash
   railway scheduler create \
     --service background-worker \
     --schedule "*/5 * * * *" \
     --command "node dist/scripts/queue-health.js"
   ```

Refer to `docs/code_snippets/railway_integration.md` for advanced configuration.

---

## 8. Next.js Frontend Setup

1. Install dependencies (from `fixpro-next/`):

   ```bash
   npm install
   ```

   > Prefer npm for this scaffolding (a `package-lock.json` is already committed). If the team moves to pnpm later, run `pnpm import` once and regenerate the lockfile before collaborating.

2. Run lint/build/test scripts as needed:

   ```bash
   npm run lint
   npm run build
   npm run test          # Vitest (jsdom environment)
   npm run biome         # Biome static analysis for TS/JS
   ```

3. Start the dev server:

   ```bash
   npm run dev
   ```

4. Visit `http://localhost:3000` and log in using Supabase Auth (run `supabase auth` CLI to generate magic links for dev).
5. Webhook tunnel (optional):

   ```bash
   npx ngrok http 3000
   export SKYVERN_WEBHOOK_URL=https://<random>.ngrok.io/api/skyvern-webhook
   ```

Keep the Next.js integration guide (`docs/code_snippets/nextjs_integration.md`) handy for component patterns and SSR behavior.

---

## 9. Node Worker Local Run

1. Start the worker after the frontend is running:

   ```bash
   npm install                     # from the worker directory once it exists
   npm run dev                     # or npm start
   ```

2. Check logs for queue polling output (`Worker starting up`).
3. Trigger a test job (via UI or Supabase SQL):

   ```sql
   insert into inspection_jobs (id, owner_id, status, created_at, prompt)
   values ('job_local_test', auth.uid(), 'pending', now(), 'Smoke test prompt');
   ```

4. Confirm the worker updates status to `processing` and eventually `failed` (expected without full pipeline).

See `docs/code_snippets/node_worker_integration.md` for architecture details.

---

## 10. Verification Checklist

| Component | Command | Expected Result |
|-----------|---------|-----------------|
| Dependencies | `npm install` | Completes without errors (run `pnpm import` first if switching to pnpm). |
| Lint | `npm run lint` | Passes (no errors). |
| Build | `npm run build` | Succeeds without warnings. |
| Tests | `npm run test` | Vitest suite passes (jsdom environment). |
| Static analysis | `npm run biome` | Biome reports no errors on app code. |
| Frontend | `npm run dev` | App available at `http://localhost:3000`. |
| Worker | `npm run dev` (from worker directory) | Polling logs visible (worker code pending). |
| Skyvern | `curl $SKYVERN_BASE_URL/v1/health` | HTTP 200. |
| OpenRouter | `curl https://openrouter.ai/api/v1/models` (with key) | HTTP 200 + model list. |

Document failures or network limitations in the summary (see §11).

---

## 11. Troubleshooting & Support

- **VPN issues:** validate DNS resolution for `skyvern.fixpro.internal`; flush DNS cache (`sudo dscacheutil -flushcache`).
- **npm cache errors:** run `npm cache verify` (or `npm cache clean --force`) and retry `npm install`.
- **Supabase auth failures:** ensure `SUPABASE_SERVICE_ROLE_KEY` is correct and not expired; rotate via Supabase dashboard if needed.
- **Skyvern 401 responses:** regenerate API key in Skyvern UI and update `.env.local` / Railway secrets simultaneously.
- **Docker resource limits:** adjust settings in Docker Desktop → Resources.

Escalate blocking issues to the Automation Platform team (`automation@fixpro.dev`) and capture findings in `docs/summary/` reports.

---

## 12. Related Documentation

- `docs/INDEX.md` – master document map.
- `docs/code_snippets/skyvern_integration.md` – Skyvern usage patterns.
- `docs/code_snippets/supabase_integration.md` – Supabase schema, RLS, and CLI workflows.
- `docs/code_snippets/openrouter_integration.md` – OpenRouter API usage and observability.
- `docs/code_snippets/node_worker_integration.md` – Background worker architecture.
- `docs/code_snippets/nextjs_integration.md` – Frontend structure and SSR considerations.
- `docs/code_snippets/vercel_integration.md` – Deployment pipeline (Vercel).
- `docs/code_snippets/railway_integration.md` – Railway deployment and scheduling.

Keep this setup guide updated alongside infrastructure changes.

