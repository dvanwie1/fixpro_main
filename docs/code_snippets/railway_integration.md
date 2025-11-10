# Railway Integration Guide

> Master reference for deploying and running FixPro services on Railway: CLI workflow, configuration management, secrets, cron workers, and observability.
>
> Install the CLI and set up environment variables per `docs/setup.md` (copy from `docs/env.local.example`) before deploying workers from this guide.

---

## 1. Why Railway
- Zero-config deployment for Node.js workers and APIs (auto-detects Next.js, Express, schedulers).
- Managed databases, queues, and Redis available via one-click templates.
- Tight CLI and config-as-code support keeps FixPro’s environments reproducible.
- Built-in logs, metrics, and domains simplify operations without a dedicated DevOps team.

FixPro uses Railway to host:
1. **Background worker** for inspection processing (Skyvern automation, cost estimation).
2. **Cron jobs** to re-run analyses or send reminders.
3. **Shared services** like Postgres or Redis when Supabase isn’t the right fit.

---

## 2. Accounts & Access
1. Sign in at [railway.com](https://railway.com) with the shared FixPro engineering account.
2. Ensure SSO or 2FA is enabled; add team members under **Settings → Members** with least privilege.
3. Create a project per environment: `fixpro-staging`, `fixpro-prod`.
4. Store Railway API tokens in 1Password if automation scripts require them.

---

## 3. CLI Setup
```bash
npm install -g @railway/cli
railway login              # Browser-based auth
railway init               # Initialize project in current repo
railway link               # Re-link if project already exists
```

**Repo structure tip:** Keep worker code under `apps/worker` or similar. Run CLI commands from that directory so `railway up` uploads only relevant files.

---

## 4. Project Layout & Services
```
Railway Project: fixpro-prod
 ├─ Service: background-worker (Node.js)
 │   ├─ Build command: npm run build
 │   └─ Start command: node dist/index.js
 ├─ Service: inspection-cron (optional)
 │   └─ Uses Railway scheduler to trigger command hourly
 ├─ Service: postgres (managed DB if needed)
 └─ Shared Variables: OPENROUTER_API_KEY, SKYVERN_API_KEY
```

For Supabase-managed storage, we still run workers on Railway; the workers read Supabase credentials from environment variables.

---

## 5. Build & Start Commands
Railway auto-detects commands via [Railpack](https://railpack.com), but override when necessary via service settings:

- **Build Command:** `npm run build`  
- **Start Command:** `/bin/sh -c "exec node dist/index.js"`  
  (Wrapping in `/bin/sh -c` ensures env vars such as `$PORT` expand correctly.)

For TypeScript workers:
1. Include `npm run build` script compiling to `dist/`.
2. Confirm `package.json` has `"type": "module"` or `"main"` as needed.

---

## 6. Environment Variables & Secrets
Use Railway’s Variables UI or CLI:

```bash
# Import local env file into service
railway variables import .env.production

# Set individual variable
railway variables set SKYVERN_API_KEY=sk-live-...
```

Common variables for FixPro worker (populate via `railway variables set` or shared variables):
```
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SUPABASE_JWT_SECRET=<jwt-secret>            # optional if worker verifies tokens
SKYVERN_BASE_URL=https://skyvern.fixpro.internal/api
SKYVERN_API_KEY=<self-hosted-api-key>
SKYVERN_WEBHOOK_URL=https://<public-domain>/api/skyvern-webhook
OPENROUTER_API_KEY=<openrouter-key>
OPENROUTER_API_BASE=https://openrouter.ai/api/v1
ENABLE_OPENROUTER=true
LLM_KEY=OPENROUTER
WORKER_POLL_INTERVAL_MS=5000
LOG_LEVEL=info
PDF_BRAND_NAME=FixPro
PDF_BRAND_LOGO_URL=https://assets.fixpro.app/logo.png
ESTIMATE_MARKUP_PERCENT=0.45
```

Best practices:
- Seal secrets for production (`Seal` option in UI) so values remain hidden.
- Use shared variables for API keys used across multiple services.
- Reference managed database credentials via `${{ Postgres.DATABASE_URL }}`.

---

## 7. Deployment Workflow
1. **Local test with environment vars:**
   ```bash
   railway run npm run dev
   ```
   Runs the command locally with Railway variables injected (great for debugging staging issues).

2. **Deploy changes:**
   ```bash
   railway up --service background-worker
   ```
   Uploads current directory, builds, and deploys. Use `--detach` to skip log streaming.

3. **Rollback:**
   ```bash
   railway down --service background-worker
   ```
   Reverts to previous deployment if needed.

4. **View status & logs:**
   ```bash
   railway status
   railway logs --service background-worker
   ```

---

## 8. Scheduled Jobs (Cron)
- Use Railway’s **Schedulers** to run commands periodically.
- Example: run inspection refresh every 6 hours.
  - Command: `node dist/tasks/refresh-inspections.js`
  - Environment: select `fixpro-prod`
  - Timezone: `UTC`
  - Frequency: `0 */6 * * *`
- Ensure scripts exit gracefully (0 on success, non-zero on failure) so Railway reruns on next schedule.

---

## 9. Networking & Domains
- Background workers (no HTTP) don’t need domains.
- For APIs or webhooks deployed on Railway, use `railway domain` or the dashboard to create a public URL.
- `RAILWAY_PUBLIC_DOMAIN` environment variable becomes available post-deploy; reference in other services if needed.

---

## 10. Observability
- Use Railway dashboard logs for build and runtime output; filter by service or environment.
- Enable metrics (CPU, memory) per service to spot resource issues.
- Export logs periodically (e.g., to Supabase storage) if long-term retention is required.
- Add structured logging in Node worker (e.g., `pino`) for clearer analysis.

---

## 11. Security & RBAC
- Restrict team member roles (Viewer, Developer, Admin) based on responsibilities.
- Rotate API keys quarterly; update Railway secrets in coordination with other integrations.
- Seal production variables; avoid printing sensitive info in logs.
- Audit deployment history regularly via the Railway UI.

---

## 12. Testing & CI
- Add GitHub Action that runs `npm run lint && npm run test` before `railway up`.
- For staging, consider automatic deploy from Git `main` branch; promote to prod after QA sign-off using manual `railway up`.
- Smoke test script post-deploy to verify worker connectivity (e.g., `npm run verify:worker` hitting Supabase).

---

## 13. Disaster Recovery
- Keep local backups of `.env` configurations.
- Document manual steps to redeploy worker (this guide + CLI commands).
- For critical queues, ensure tasks can be re-run idempotently if a deployment rolls back.
- If Railway is unavailable, plan fallback (e.g., run worker on local machine or alternative host).

---

## 14. Reference Commands Cheat Sheet
```bash
# Login & link
railway login
railway link <project_id>

# Variables
railway variables list
railway variables set KEY=value

# Deploy & manage services
railway up --service background-worker
railway service rename background-worker prod-worker

# Logs & status
railway logs --service background-worker --environment production
railway status

# Staged changes
railway deploy --dry-run
```

---

## 15. Useful Links
- Railway CLI Docs: https://docs.railway.com/guides/cli
- Build & Start Commands: https://docs.railway.com/reference/build-and-start-commands
- Variables Guide: https://docs.railway.com/guides/variables
- Scheduler Docs: https://docs.railway.com/guides/scheduler
- Templates Marketplace: https://railway.com/templates

---

**Last updated:** 2025-11-09  
Owner: Platform Team (contact: ops@fixpro.dev)

