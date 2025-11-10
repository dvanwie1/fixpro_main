# Skyvern Integration Guide

> Use this guide as the single reference when wiring Skyvern into the FixPro stack (Next.js 15 + Supabase backend + Node worker). It covers environment setup, API usage, background orchestration, and verification steps.
>
> **Read alongside:** `docs/setup.md` (tooling + env bootstrap) and the sanitized template at `docs/env.local.example`.

---

## 1. Why Skyvern
- Automates browser workflows end-to-end (fills forms, navigates multi-step sites, extracts data).
- Works with natural-language prompts; no brittle selectors.
- Returns structured JSON compatible with FixPro's inspection parsing pipeline.

Key capabilities we rely on:
1. **Task execution** via `run_task` API (async web navigation).
2. **Data extraction schema** to enforce JSON outputs for cost estimators.
3. **Webhook callbacks** for progress + completion events plugged into Supabase.

---

## 2. Accounts & Credentials
We run the **open-source** Skyvern stack ourselves. No cloud account is required.

1. Launch the Docker compose stack (see `docs/setup.md` §5) – the UI listens on `http://localhost:8080`, the API on `http://localhost:8000`.
2. Visit `http://localhost:8080`, sign in (first run prompts for admin credentials), then open **Settings → API Keys** and create a task-run key.
3. Store the key securely (1Password entry: `FixPro > Integrations > Skyvern`) and set the app-side env variables via `.env.local`:
   - `SKYVERN_BASE_URL=http://localhost:8000`
   - `SKYVERN_API_KEY=<your-local-key>`
4. Optional server tuning (edit `skyvern-official/.env` before `docker compose up -d`):
   - `ENABLE_OPENROUTER=true`, `LLM_KEY=OPENROUTER`, `OPENROUTER_API_KEY=<provider-key>` if you want Skyvern to call OpenRouter.
   - `SKYVERN_TELEMETRY=false` to disable telemetry.
   - `CHROME_EXECUTABLE_PATH`, `BROWSER_TYPE=cdp-connect` for local Chrome control.

---

## 3. Required Packages & CLIs
| Component | Install Notes |
|-----------|---------------|
| `skyvern` Python SDK | Only for local task debugging; optional for prod. `pip install skyvern` (Python 3.11+). |
| `dotenv` (Python) | Enables `.env` when running local CLI. |
| No extra JS deps | REST calls handled with native `fetch` in Next.js API route. |

Optional: `skyvern init` CLI to configure local browser automation when reproducing issues outside cloud.

---

## 4. Docker Basics
- **Start/stop**: run `docker compose up -d` / `docker compose down` from the `skyvern-official/` directory.
- **Check status**: `docker compose ps`.
- **Live logs**: `docker compose logs -f skyvern` (API) or `docker compose logs -f skyvern-ui`.
- **Restart API**: `docker compose restart skyvern`.
- **Update config**: edit `.env` (backend) or `skyvern-frontend/.env`, then `docker compose down && docker compose up -d` to reload.

---

## 5. Architecture Touchpoints
```
Next.js Dashboard (App Router)
 ├─ Upload inspection PDF
 ├─ Call internal API → POST /api/skyvern-task
 └─ Shows progress via Supabase realtime

Node Worker (Railway)
 ├─ Listens to Supabase queue (new inspections)
 ├─ Dispatches long-running Skyvern tasks
 └─ Writes results + emits status updates

Supabase
 ├─ Table: inspection_jobs (status, task_id, prompt, payload)
 └─ Webhook endpoint: receives Skyvern callbacks
```

---

## 6. Minimal Next.js Entry Point
Create `app/api/skyvern-task/route.ts`:
```ts
import { NextRequest, NextResponse } from "next/server";

const SKYVERN_BASE_URL =
  process.env.SKYVERN_BASE_URL ?? "http://localhost:8000";
const SKYVERN_URL = `${SKYVERN_BASE_URL.replace(/\/$/, "")}/api/v1/tasks`;

export async function POST(req: NextRequest) {
  const { prompt, webhookUrl, dataExtractionSchema, maxSteps = 35 } =
    await req.json();

  const response = await fetch(SKYVERN_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": process.env.SKYVERN_API_KEY!,
      "x-max-steps-override": String(maxSteps),
    },
    body: JSON.stringify({
      prompt,
      webhook_url: webhookUrl,
      data_extraction_schema: dataExtractionSchema,
      wait_for_completion: false,
    }),
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    return NextResponse.json(
      { error, message: "Skyvern task creation failed" },
      { status: response.status },
    );
  }

  const task = await response.json();
  return NextResponse.json(task);
}
```

**Notes**
- `wait_for_completion: false` defers heavy work to webhooks/worker.
- `x-max-steps-override` ensures predictable credit usage.
- Provide `dataExtractionSchema` from UI so we enforce structured results.
- For self-hosted, ensure `SKYVERN_BASE_URL` points to your backend (K8s ingress often exposes `/api/` as the backend path).

---

## 7. Prompt Template Strategy
Store prompts in `supabase` or config so AI assistants can edit without deploys.

Example context variables:
```json
{
  "inspection_focus": "Roof leak assessment",
  "required_fields": ["issue_summary", "severity", "cost_estimate_low", "cost_estimate_high"],
  "document_url": "https://storage.supabase.co/..."
}
```

Prompt skeleton:
```
You are analyzing a home inspection PDF stored at {{document_url}}.
Identify major and minor issues related to {{inspection_focus}}.
Return JSON that matches {{JSON.stringify(required_fields)}}.
Stop when the final review screen is visible and the data is extracted.
```

Keep prompts short, directive, and include explicit stop condition (reduces extra steps).

---

## 8. Handling Webhooks
Create route `app/api/skyvern-webhook/route.ts` (public URL via Vercel Edge or Supabase Function).

Expected payload shape:
```json
{
  "task_id": "tsk_123",
  "status": "completed",
  "output": {...}, 
  "error": null,
  "steps_taken": 14
}
```

Process:
1. Validate signature if provided (`x-skyvern-signature` HMAC).
2. Upsert row in `inspection_jobs` keyed by `task_id`.
3. Emit Supabase realtime event so dashboard updates.
4. If `status === "completed"`, store parsed JSON into `inspection_results`.

---

## 9. Background Worker Flow (Railway)
Pseudo-code (Node.js):
```ts
import fetch from "node-fetch";
import { getPendingJobs, markQueued } from "./supabase";

const SKYVERN_BASE_URL =
  process.env.SKYVERN_BASE_URL ?? "http://localhost:8000";
const SKYVERN_URL = `${SKYVERN_BASE_URL.replace(/\/$/, "")}/api/v1/tasks`;

export async function processQueue() {
  const jobs = await getPendingJobs();

  for (const job of jobs) {
    await markQueued(job.id);

    await fetch(SKYVERN_URL, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": process.env.SKYVERN_API_KEY!,
      },
      body: JSON.stringify({
        prompt: job.prompt,
        data_extraction_schema: job.schema,
        webhook_url: process.env.SKYVERN_WEBHOOK_URL,
        wait_for_completion: false,
        engine: "skyvern-2.0",
      }),
    });
  }
}
```

Schedule with Railway cron every minute or trigger via Supabase function.

---

## 10. Local Debugging
1. Install Python 3.12 and `pip install skyvern`.
2. Run `skyvern init` to configure local Chrome path.
3. Test prompt locally:
   ```py
   from skyvern import Skyvern
   import asyncio

   skyvern = Skyvern(api_key="YOUR_API_KEY")
   asyncio.run(skyvern.run_task(prompt="Find the top post on hackernews today"))
   ```
4. Use browser replay to validate selectors and final page.
5. To control your own Chrome via local service, set in your `.env` then restart service:
   ```bash
   CHROME_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
   BROWSER_TYPE=cdp-connect
   ```

---

## 11. Error Handling & Retries
- Skyvern task errors surface under `error` key (e.g., `login_failed`). Map to friendly messages in UI.
- Implement backoff retry (max 2) when task returns `network_error` or `max_steps_reached`.
- If webhook fails (non-2xx), Skyvern retries; ensure endpoint responds quickly (<5s) or queue work internally.
- Log `steps_taken` to monitor credit burn and adjust prompts.

---

## 12. Security Checklist
- Never expose `SKYVERN_API_KEY` client side.
- Restrict webhook route to POST + signature validation.
- Use Supabase Row Level Security so only job owner sees results.
- Record prompts + outputs for auditing (PII review).
- For self-hosted, avoid exposing the Skyvern backend publicly without auth; prefer private network or protected ingress.

---

## 13. Testing
| Test | Flow | Expected |
|------|------|----------|
| Smoke | Run simple prompt via Next.js API | Task ID returned, Supabase row created |
| Webhook | Hit webhook with mock payload | Job status updates, UI refresh |
| Data Schema | Provide invalid schema | Skyvern returns validation error, surfaces to UI |
| Timeout | Force long-running task with low `max_steps` | Task fails gracefully, flagged in dashboard |

Automate with Vitest by mocking `fetch` responses for success/error cases.

---

## 14. Operational Tips
- Monitor credits inside Skyvern dashboard; set alerts at 20% remaining.
- Rotate API key quarterly; update environment secrets in lockstep.
- Capture prompt/response samples for future LLM fine-tuning (Grok 4).
- Document known-good workflows (e.g., insurance quote, invoice download) for team reference.

---

## 15. Useful Links
- Quickstart: https://docs.skyvern.com/getting-started/quickstart
- Run Tasks API: https://docs.skyvern.com/running-tasks/run-tasks
- Advanced settings (max steps, TOTP): https://docs.skyvern.com/running-tasks/advanced-features
- Dashboard: https://app.skyvern.com
- Self-host K8s notes: https://github.com/skyvern-ai/skyvern/tree/main/kubernetes-deployment

---

**Last updated:** 2025-11-10  
Owner: Automation Team (contact: ops@fixpro.dev)

