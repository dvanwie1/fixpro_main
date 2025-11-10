# Supabase Integration Guide

> Source-of-truth for configuring Supabase across FixPro (auth, database, storage, realtime) with the Next.js 15 + Node worker stack.
>
> **Prep:** Follow `docs/setup.md` to install the Supabase CLI and copy `docs/env.local.example` before continuing.

---

## 1. Why Supabase
- Fully managed Postgres with row-level security (RLS) for per-user access control.
- Built-in Auth (email/password + OAuth) with session helpers for Next.js App Router.
- Storage buckets for inspection PDFs and generated assets.
- Realtime channels for dashboard progress updates sourced from workers.
- Rich CLI + migrations so schema changes stay under version control.

FixPro uses Supabase to persist:
1. **User accounts & sessions** for the homeowner dashboard.
2. **Inspection job data** (status, prompts, outputs) that workers process.
3. **File storage** for uploaded inspection PDFs and generated reports.
4. **Realtime events** that broadcast job progress to the UI.

---

## 2. Account & Project Setup
1. Login at [app.supabase.com](https://app.supabase.com) with shared FixPro credentials.
2. Create projects per environment (`fixpro-dev`, `fixpro-staging`, `fixpro-prod`) on the paid plan (required for HIPAA-grade backups + PITR).
3. Set organization-wide SSO + 2FA; grant least-privilege roles (Developers vs. Operators).
4. Record project reference IDs (found in dashboard URL) in the internal runbook.

---

## 3. Environment Variables
Add the following secrets to Vercel (frontend), Railway (worker), and local `.env` files (use `docs/env.local.example` as the canonical template):
```
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SUPABASE_JWT_SECRET=<jwt-secret>     # needed for verifying webhooks or custom auth flows
SUPABASE_STORAGE_BUCKET=inspections
```

Guidelines:
- `anon` key is safe for browser usage; keep `service_role` server-side only.
- Mirror values per environment; label secrets clearly (`*_STAGING`, `*_PROD`).
- Pull variables locally with `vercel env pull` (frontend) or `railway variables` (worker) to keep developers in sync.

---

## 4. CLI & Local Development
Install the Supabase CLI globally:
```bash
npm install -g supabase
supabase login            # use access token from dashboard (Account Settings)
supabase link --project-ref <project-ref>
```

Workflow:
- `supabase db pull` → sync remote schema locally (for reference).
- `supabase migration new add_inspection_table` → create timestamped migration file.
- `supabase db push` → apply migrations to linked project (preferred for dev).
- For local Postgres emulation, `supabase start` launches Dockerized stack (optional; heavy).

Version control: commit all SQL migrations under `supabase/migrations`.

---

## 5. Database Schema Overview
Key tables (use migrations to manage):
| Table | Purpose | Notes |
|-------|---------|-------|
| `profiles` | Extended user metadata | Trigger on `auth.users` insert to auto-create row |
| `inspection_jobs` | Track uploads & processing state | Columns: `owner_id`, `status`, `prompt`, `task_id`, `outputs`, `created_at`, `updated_at` |
| `inspection_results` | Structured AI output (issues, costs) | Store JSONB for flexible schema |
| `activity_logs` | Audit actions (upload, regenerate) | Useful for support + analytics |
| `storage.objects` | Built-in table for bucket files | Controlled via storage policies |

Naming conventions:
- Use `snake_case` for tables/columns.
- Include `owner_id` (UUID) to enforce RLS by Auth user.
- For JSONB blobs, create GIN indexes if performing heavy filtering.

---

## 6. Row-Level Security (RLS) Policies
Enable RLS on all application tables:
```sql
alter table inspection_jobs enable row level security;

create policy "users can read their jobs"
on inspection_jobs for select
using (auth.uid() = owner_id);

create policy "users insert own jobs"
on inspection_jobs for insert
with check (auth.uid() = owner_id);
```

Guidelines:
- Use `auth.jwt()` or `auth.uid()` helpers to bind records to authenticated users.
- Workers acting on behalf of users should connect with `service_role` and restrict operations in application code.
- For shared dashboards (e.g., contractors), create additional policies referencing join tables.

---

## 7. Auth Integration with Next.js 15
- Install helpers: `npm install @supabase/supabase-js @supabase/ssr`.
- Create utility clients:
  - `utils/supabase/client.ts` using `createBrowserClient`.
  - `utils/supabase/server.ts` using `createServerClient` + `cookies()` to support SSR.
- Add middleware (`middleware.ts`) to refresh sessions:
  ```ts
  import { updateSession } from "@/utils/supabase/middleware";
  export async function middleware(request: NextRequest) {
    return updateSession(request);
  }
  export const config = {
    matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
  };
  ```
- Server Components & Route Handlers call `const supabase = await createClient()` to access authenticated data.
- Use `use client` components only when browser interaction is required (e.g., update profile form).

Email templates:
- Customize `Confirm Signup` template to include `token_hash` query param: `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email`.
- Implement `/app/auth/confirm/route.ts` to exchange token for session.

---

## 8. Storage Buckets
Create dedicated bucket for inspections:
```sql
insert into storage.buckets (id, name, public)
values ('inspections', 'inspections', false);
```

Policies:
```sql
create policy "owners can upload inspections"
on storage.objects for insert
with check (
  bucket_id = 'inspections'
  and auth.uid() = owner
);

create policy "owners can read their inspections"
on storage.objects for select
using (
  bucket_id = 'inspections'
  and auth.uid() = owner
);
```

Usage:
- Use Supabase Storage API from browser for upload (signed URLs) or via worker for backend ingestion.
- Consider storing processed reports (CSV/PDF) in same bucket with naming convention `<job_id>/output.pdf`.

---

## 9. Realtime & Messaging
Scenario: worker pushes status updates to dashboard.
- Use `supabase.realtime.channel("job-status:OWNER_ID")`.
- Trigger events by inserting/updating `inspection_jobs` or `job_events`.
- For minimal payload, create `job_events` table with `payload` JSONB and `broadcast` flag.

Example policy to allow user read access:
```sql
create policy "users listen to their events"
on job_events for select
using (auth.uid() = owner_id);
```

On the worker (Node.js on Railway):
```ts
const supabase = createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY);
await supabase.from("job_events").insert({
  owner_id: userId,
  job_id: jobId,
  status: "processing",
  payload: { step: "Extracting roof issues" },
});
```

---

## 10. Webhooks & Workers
Supabase can call HTTP endpoints (Edge Functions or external) on table events.
- Configure via Dashboard → Database → Triggers or use SQL to set up `http.post` triggers.
- Alternative: use Supabase Edge Functions (Deno) for lightweight serverless tasks; store code under `supabase/functions`.
- For long-running tasks (Skyvern), use Railway worker reading from `inspection_jobs` statuses instead of direct triggers.

---

## 11. Backups, PITR, and Migrations
- Enable Point-in-Time Recovery on production project (under Database Backups).
- Schedule daily Logical backups to S3 (Supabase handles storage).
- Document restore process in Ops runbook.
- Before applying breaking migrations:
  1. Run `supabase db pull` to confirm schema state.
  2. Test migration on staging.
  3. Announce maintenance window if downtime expected.

---

## 12. Monitoring & Observability
- Use Supabase dashboard charts (active connections, query latency).
- Enable Log Drains to tools like Logflare or Datadog for longer retention.
- Capture metrics:
  - Number of inspection jobs/hour.
  - Errors from `inspection_jobs` updates (via `EXCEPTION` logs).
  - Storage bucket usage (to manage quotas).
- Periodically review slow queries (`pg_stat_statements`) via SQL.

---

## 13. Security Checklist
- Rotate `service_role` keys quarterly; store in 1Password.
- Restrict `Anon` key usage to Vercel environment; do not embed in public repos.
- Apply RLS to every table; default to `deny`.
- Use Supabase Access Control to limit who can view secrets in dashboard.
- Audit login history and API key usage monthly.
- Enable email domain allowlist for auth (only verified homeowner domains if required).

---

## 14. Testing Strategy
| Test | Description | Tooling |
|------|-------------|---------|
| Schema lint | Validate migrations with `supabase db lint` | Supabase CLI |
| Integration | Call Supabase APIs via mocked `createServerClient` in Vitest | Vitest |
| Auth flow | Cypress test hitting `/login` with Supabase emulator or stubbed responses | Cypress |
| RLS | Use `supabase` CLI `auth signout` / `auth signIn` to ensure policies enforce isolation | Supabase CLI |
| Backup restore drill | Quarterly run `supabase db dump` + `db restore` in staging | Ops checklist |

---

## 15. Reference Links
- Quickstart (Next.js): https://supabase.com/docs/guides/getting-started/tutorials/with-nextjs
- Auth + SSR helper: https://supabase.com/docs/guides/auth/server-side/nextjs
- Storage security: https://supabase.com/docs/guides/storage/security/access-control
- Realtime channels: https://supabase.com/docs/guides/realtime
- CLI docs: https://supabase.com/docs/guides/cli
- RLS overview: https://supabase.com/docs/guides/database/postgres/row-level-security

---

**Last updated:** 2025-11-09  
Owner: Data Platform Team (contact: data@fixpro.dev)

