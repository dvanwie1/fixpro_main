# Vercel Integration Guide

> Canonical playbook for deploying FixPro’s Next.js 15 frontend (and supporting edge functions) on Vercel. Covers account setup, environment configuration, CI/CD, preview flows, and operations.
>
> Complete the machine bootstrap in `docs/setup.md` first; it lists the canonical environment variables (`docs/env.local.example`) and CLI prerequisites.

---

## 1. Why Vercel
- Native support for Next.js 15 App Router, server actions, and edge runtime.
- Automatic preview deployments per git push with shareable links.
- Built-in environment variable management, analytics, and logging.
- Globally distributed edge network for fast delivery and ISR/SSG caching.

FixPro uses Vercel to host:
1. **Public marketing + dashboard UI** (Next.js 15).
2. **Serverless routes** for lightweight APIs/webhooks that complement Supabase.
3. **Edge configs** (future) for feature flags or fast key-value reads.

---

## 2. Accounts & Access
1. Vercel team: `FixPro` (Enterprise or Pro plan recommended for analytics + concurrency).
2. Invite engineers via **Team Settings → Members** with `Developer` role; restrict `Owner` to leads.
3. Enable SSO + 2FA. Store recovery codes in 1Password (`FixPro > Vercel`).
4. Link GitHub organization repository (`fixpro-main`). Ensure Vercel has repo permissions.

---

## 3. Project Setup
1. Create project: **Vercel Dashboard → New Project → Import Git Repository** (`fix_pro-main`).
2. Root directory: `/` (Next.js app at repository root).
3. Framework preset: auto-detected (Next.js).
4. Build & output defaults (from `vercel.json` or detection):
   - Build Command: `npm run build` (or project-specific script).
   - Install Command: `npm install` (use `pnpm` if repo uses it).
   - Output: `.next`.

Optional: configure `vercel.json` for custom headers, rewrites, rate limits.

---

## 4. Environment Variables
Use Vercel dashboard or CLI (`vercel env`) to manage secrets per environment.

Common variables (mirror the local template in `docs/env.local.example`):
```
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SUPABASE_JWT_SECRET=<jwt-secret>
SUPABASE_STORAGE_BUCKET=inspections
SKYVERN_BASE_URL=https://skyvern.fixpro.internal/api
SKYVERN_API_KEY=<self-hosted-api-key>
SKYVERN_WEBHOOK_URL=https://<public-domain>/api/skyvern-webhook
ENABLE_OPENROUTER=true
OPENROUTER_API_KEY=<openrouter-key>
OPENROUTER_API_BASE=https://openrouter.ai/api/v1
OPENROUTER_APP_TITLE=FixPro
OPENROUTER_HTTP_REFERER=https://fixpro.app
LLM_KEY=OPENROUTER
PDF_BRAND_NAME=FixPro
PDF_BRAND_LOGO_URL=https://assets.fixpro.app/logo.png
ESTIMATE_MARKUP_PERCENT=0.45
```

Guidelines:
- Scope Preview vs Production keys (staging vs prod Supabase/OpenRouter API keys).
- Lock sensitive values (`Environment Variable Protection`) to prevent accidental editing.
- Run `vercel env pull .env.local` locally to sync with remote settings; commit only sanitized examples.

---

## 5. Deployment Workflow
### Git-based (recommended)
- Push to any branch → Vercel builds preview (`https://<branch>-fixpro.vercel.app`).
- Merge to `main` → automatic production deploy.
- Protect main branch using GitHub required checks (lint/tests) before merge.

### Manual CLI
```bash
npm install -g vercel
vercel link        # if not already linked
vercel --prod      # deploy current HEAD to production
```

### Rolling back
- From Vercel dashboard → Deployments → Promote previous deployment.
- CLI: `vercel rollback <deployment-url>`.

---

## 6. Preview & Collaboration
- Share preview URLs with design/QA; they reflect exact branch state.
- Use `Preview Comments` (Vercel) or integrate with Linear/Jira.
- Configure `Preview Features` (A/B toggles) using environment vars or Edge Config.

---

## 7. Domains & DNS
1. Add root domain `fixpro.app`.
2. Set DNS via Vercel-managed nameservers or add CNAME/A records from registrar.
3. Configure subdomains:
   - `app.fixpro.app` → production project.
   - `staging.fixpro.app` → optional preview alias.
4. Enable HTTPS (automatic) and HSTS via dashboard → Domains → Security.
5. For custom preview URL pattern, use `vercel domains` CLI or dashboard.

---

## 8. Edge & Serverless Functions
- App Router `route.ts` or `route.js` under `app/api/*` deploy as serverless functions.
- Use `runtime = "edge"` to leverage Vercel Edge Functions when low latency is needed.
- Monitor cold start times; adjust `maxDuration` in `vercel.json` if necessary.
- Keep secrets in environment variables; never embed in client components.

---

## 9. ISR / Caching Strategy
- Utilize Next.js `revalidate` in `fetch` or `generateStaticParams`.
- For user-specific data, ensure `cache: "no-store"` or `revalidate: 0`.
- Use Vercel’s **On-Demand ISR** via `/api/revalidate` endpoint for manual refresh.
- Monitor cache hits/misses in Vercel Analytics (Pro+).

---

## 10. Analytics & Observability
- Enable **Vercel Analytics** for edge performance metrics.
- Use **Vercel Monitoring** to inspect serverless/edge logs.
- Export logs to third-party (Logtail, Datadog) via integrations if longer retention required.
- Watch for 4xx/5xx spikes in Vercel dashboard → Deployments → Functions → Logs.

---

## 11. CI/CD Best Practices
- Run `npm run lint`, `npm run test` in GitHub Actions prior to merge (ensures passing before Vercel build).
- Use `vercel build` in CI for dry runs without deploying (validates before push).
- Configure `Ignore Build Step` (Settings → Git) to skip builds when only docs changed.
- For monorepo setups, ensure `includeFiles` or `rootDirectory` is correct in Vercel project.

---

## 12. Integration with Supabase & Railway
- Client environment variables (prefixed `NEXT_PUBLIC_`) automatically exposed to Next.js.
- Server-only secrets remain on Vercel, consumed by API routes or server components.
- Use webhooks (e.g., Supabase function) pointing to Vercel API routes for notifications.
- Combine with Railway workers by emitting events to Supabase or direct HTTP.

---

## 13. Security & Compliance
- Restrict team access; enable SSO enforcement for production team.
- Review deployment audit logs regularly.
- Use [Access Control](https://vercel.com/docs/access-control) if gating preview deploys.
- Rotate secrets at least quarterly; document rotation steps alongside this guide.

---

## 14. Incident Response
- Maintain `status.vercel.com` bookmark; subscribe to incident notifications.
- Define manual failover plan (e.g., static fallback page) if Vercel outage occurs.
- Keep previous deploy URLs handy for rollback; consider pinned release tags.
- Log major incidents + resolutions in Ops runbook (Notion page).

---

## 15. Useful CLI Commands
```bash
vercel login                  # authenticate CLI
vercel link                   # associate local directory with project
vercel env ls                 # list environment variables
vercel env pull .env.local    # sync env vars locally
vercel env add KEY production # add new secret
vercel inspect <url>          # inspect deployment assets
vercel logs <url> --since 1h  # tail logs for past hour
```

---

## 16. Reference Links
- Vercel Next.js docs: https://vercel.com/docs/frameworks/full-stack/nextjs
- Environments & deployments: https://vercel.com/docs/deployments/environments
- CLI reference: https://vercel.com/docs/cli
- Environment variables: https://vercel.com/docs/environment-variables
- Edge & serverless functions: https://vercel.com/docs/functions
- Analytics: https://vercel.com/docs/analytics

---

**Last updated:** 2025-11-09  
Owner: Frontend Platform Team (contact: frontend@fixpro.dev)

