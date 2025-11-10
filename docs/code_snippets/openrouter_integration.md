# OpenRouter Integration Guide

> Central reference for wiring OpenRouter into FixPro’s AI layer. Covers credential management, API usage in Next.js 15 and Node workers, prompt management, observability, and testing.
>
> **Setup dependency:** ensure `docs/setup.md` is complete and copy env placeholders from `docs/env.local.example`.

---

## 1. Why OpenRouter
- Single API exposing Grok 4, Claude, Qwen, and community models with consistent request format.
- Lets us compare price/performance per inspection task without re-wiring code.
- Built-in fallbacks and usage metrics to keep FixPro’s automations resilient.

Core features FixPro relies on:
1. **Chat Completions API** for inspection summarization, cost estimation, and user-facing Q&A.
2. **Model catalog** to dynamically pick providers per workflow.
3. **App attribution headers** so FixPro appears on OpenRouter leaderboards (optional but recommended).

---

## 2. Accounts & Credentials
1. Register at [openrouter.ai](https://openrouter.ai) with the shared automation email.
2. Navigate to **Settings → API Keys** and create a key tagged `fixpro-prod` (scoped to chat completions).
3. Store keys in 1Password (`FixPro > Integrations > OpenRouter`).
4. Surface to environments:
- Local dev: `.env.local` (see `docs/env.local.example`) → `OPENROUTER_API_KEY=...`
   - Vercel: project env variables (Production, Preview).
   - Railway worker: add secret `OPENROUTER_API_KEY`.
5. Optional but encouraged: configure `HTTP-Referer` (https://fixpro.app) and `X-Title` (`FixPro`) for attribution.

---

## 3. Dependencies
OpenRouter speaks OpenAI-compatible JSON, so no new runtime dependencies required.

Recommended helpers:
| Package | Purpose |
|---------|---------|
| `openai` (npm) | Official OpenAI SDK v4+ supports custom `baseURL`, enabling drop-in OpenRouter usage. |
| `zod` | Validate responses and enforce schema in TypeScript. |
| `@ai-sdk/openrouter` (optional) | If we adopt Vercel AI SDK streaming utilities. |

---

## 4. Architecture Touchpoints
```
Next.js App Router
 ├─ API route /api/openrouter-chat → synchronous responses for UI
 ├─ Edge function /api/openrouter-stream → streaming UX (future)
 └─ Uses Supabase realtime to broadcast answer updates

Node Worker (Railway)
 ├─ Consumes inspection_queue
 ├─ Sends long-form prompts to OpenRouter (Grok for reasoning, Qwen for cost tables)
 └─ Writes outputs back to Supabase tables

Shared Services
 ├─ Config table stores approved model IDs + temperature defaults
 └─ Observability pipeline logs token usage per job
```

---

## 5. Environment Configuration
- `.env.local`, `.env.production`, Railway secrets must contain:
  ```
  OPENROUTER_API_KEY=sk-or-...
  OPENROUTER_HTTP_REFERER=https://fixpro.app
  OPENROUTER_APP_TITLE=FixPro
  ```
- In Next.js, expose **only** non-sensitive values through `NEXT_PUBLIC_` prefix when needed (avoid with API keys).
- Keep `.env.example` updated for contributors.

---

## 6. Next.js API Route (Synchronous Chat)
Create `app/api/openrouter-chat/route.ts`:
```ts
import { NextRequest, NextResponse } from "next/server";

const OPENROUTER_URL = "https://openrouter.ai/api/v1/chat/completions";

export async function POST(req: NextRequest) {
  const { messages, model = "x-ai/grok-2", temperature = 0.3 } =
    await req.json();

  const response = await fetch(OPENROUTER_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPENROUTER_API_KEY!}`,
      "HTTP-Referer": process.env.OPENROUTER_HTTP_REFERER ?? "",
      "X-Title": process.env.OPENROUTER_APP_TITLE ?? "",
    },
    body: JSON.stringify({
      model,
      temperature,
      messages,
    }),
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    return NextResponse.json(
      { error, message: "OpenRouter request failed" },
      { status: response.status },
    );
  }

  const completion = await response.json();
  return NextResponse.json({
    reply: completion.choices[0]?.message?.content ?? "",
    usage: completion.usage,
    model: completion.model,
  });
}
```

**Usage notes**
- `messages` must be OpenAI-compatible (array with `role`, `content`).
- Surface `usage.tokens` to track costs per inspection.
- Add input validation (`zod`) before hitting the API to guard prompt injection.

---

## 7. Streaming Endpoint (Optional Upgrade)
When UX needs live typing, convert to streaming using `ReadableStream`:
```ts
export async function POST(req: NextRequest) {
  const encoder = new TextEncoder();
  const { messages } = await req.json();

  const response = await fetch(OPENROUTER_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPENROUTER_API_KEY!}`,
    },
    body: JSON.stringify({
      model: "openai/gpt-4o-mini",
      stream: true,
      messages,
    }),
  });

  if (!response.body) {
    return NextResponse.json(
      { error: "Missing stream body" },
      { status: 500 },
    );
  }

  const stream = new ReadableStream({
    async start(controller) {
      const reader = response.body!.getReader();
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        controller.enqueue(value);
      }
      controller.close();
    },
  });

  return new NextResponse(stream);
}
```

Connect to Vercel AI SDK (`useChat`) or custom SSE parser on the client.

---

## 8. Prompt & Model Strategy
- Maintain prompts in Supabase (`ai_prompts` table) with versioning to let non-technical teammates tweak instructions safely.
- Store whitelisted models in config: e.g., `x-ai/grok-2` for reasoning, `qwen/qwen-2.5-32b` for cost tables, `anthropic/claude-3.5-sonnet` for narrative copy.
- Provide fallback chain for critical workflows (e.g., Grok → Claude → GPT-4o).
- Set temperature defaults per use case: `0.0` for deterministic tables, `0.6` for user-facing summaries.

Prompt template example (inspection summary):
```
You are FixPro's inspection assistant.
Summarize the findings in {{document_section}}.
Return JSON: {
  "headline_issue": string,
  "urgency": "low" | "medium" | "high",
  "owner_actions": string[]
}
Keep answers under 120 words.
```

---

## 9. Node Worker Integration (Railway)
Pseudo-code for background jobs:
```ts
import fetch from "node-fetch";
import { getQueuedInspections, setStatus } from "./supabase";

const OPENROUTER_URL = "https://openrouter.ai/api/v1/chat/completions";

export async function processInspectionQueue() {
  const inspections = await getQueuedInspections();

  for (const job of inspections) {
    await setStatus(job.id, "processing");

    const response = await fetch(OPENROUTER_URL, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.OPENROUTER_API_KEY!}`,
      },
      body: JSON.stringify({
        model: job.model ?? "qwen/qwen-2.5-32b",
        messages: job.messages,
        temperature: job.temperature ?? 0.2,
      }),
    });

    const data = await response.json();
    await setStatus(job.id, "completed", {
      output: data.choices[0]?.message?.content,
      usage: data.usage,
    });
  }
}
```

Schedule via Railway cron or trigger on Supabase event.

---

## 10. Error Handling & Retries
- OpenRouter returns structured errors; bubble `error.message` to logs and user-friendly text to UI.
- Implement retry (2 attempts) on network timeouts or 5xx.
- Protect API key by rate limiting `/api/openrouter-chat` (basic IP throttle via middleware).
- Log `response.status !== 200` to Supabase `integration_logs` for monitoring.
- When streaming, handle `data: [DONE]` to close the connection cleanly.

---

## 11. Observability
- Capture `usage.total_tokens`, `model`, and latency into Supabase analytics table.
- Use Vercel Edge logs + Railway metrics to spot spikes.
- Configure OpenRouter usage alerts under account settings (email on spend thresholds).
- For each inspection job, store prompt + model + response to allow future audits / LLM fine-tuning.

---

## 12. Security Checklist
- Keep API key server-side; never expose in client code or `NEXT_PUBLIC_*`.
- Use HTTPS-only endpoints (OpenRouter enforces TLS).
- Rotate keys quarterly; document rotation steps in runbook.
- Apply Supabase Row Level Security so only owners can read LLM outputs.
- Sanitize user-provided input to avoid injection (strip unsupported roles, limit length).

---

## 13. Testing
| Test | Scenario | Expected Result |
|------|----------|-----------------|
| Smoke | POST `/api/openrouter-chat` with simple prompt | 200 with reply content |
| Schema | Prompt requesting JSON; validate with `zod` | Reject malformed responses, log errors |
| Failure | Force invalid model id | API returns 400; UI displays friendly error |
| Streaming | SSE client receives tokens in order | UI updates progressively without errors |
| Load | Run 5 concurrent tasks | Queue respects rate limits, no dropped responses |

Use Vitest/Jest to mock `fetch` and assert fallback behavior.

---

## 14. Operational Tips
- Tag requests with metadata (e.g., `{"metadata": {"jobId": "...", "userId": "..."}}`) for tracing.
- Cache frequent system prompts locally to minimize payload size.
- Maintain a catalog of “known good” prompts/models in Notion for quick reuse.
- Review OpenRouter’s [FAQ](https://openrouter.ai/docs/faq) for rate limit updates quarterly.
- Consider dynamic pricing logic: choose cheaper models for low-stakes summaries.

---

## 15. Reference Links
- OpenRouter Quickstart: https://openrouter.ai/docs/quickstart
- API Reference: https://openrouter.ai/docs/api-reference/overview
- Model Catalog: https://openrouter.ai/api/v1/models
- Dashboard: https://openrouter.ai/dashboard

---

**Last updated:** 2025-11-09  
Owner: AI Platform Team (contact: ai@fixpro.dev)

