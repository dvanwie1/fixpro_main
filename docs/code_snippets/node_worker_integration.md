# Node.js 24.11.0 Worker Integration Guide

> How FixPro’s background worker service runs on Node.js 24.11.0 to process inspection jobs, call Skyvern/OpenRouter, and push results back to Supabase.
>
> Complete the tooling steps in `docs/setup.md` and base your environment variables on `docs/env.local.example` before attempting to run the worker.

---

## 1. Why a Node Worker
- Handles long-running tasks (PDF parsing, AI orchestration) off the main Next.js app.
- Keeps dashboard fast by delegating heavy work to Railway-hosted Node process.
- Uses latest Node 24 features (fetch built-in, Web Streams, stable `structuredClone`).
- Integrates with Supabase queues and Skyvern APIs using server-side secrets.

---

## 2. Project Layout
```
apps/
 └─ worker/
     ├─ src/
     │   ├─ index.ts             # Entrypoint
     │   ├─ queue/poller.ts      # Supabase listener
     │   ├─ jobs/                # Job handlers (analyze, regenerate, etc.)
     │   ├─ integrations/        # Skyvern, OpenRouter clients
     │   ├─ lib/                 # Shared utilities (logging, env, schema)
     │   └─ workers/             # Optional worker_threads for CPU-bound work
     ├─ package.json
     ├─ tsconfig.json
     └─ Dockerfile (optional, for container deploys)
```

Use an npm workspace or keep the worker as a standalone package. Railway can run Node directly without Docker.

---

## 3. Environment Variables
Store secrets in Railway project (or `.env` locally):
```
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SKYVERN_BASE_URL=https://skyvern.fixpro.internal/api
SKYVERN_API_KEY=<self-hosted-api-key>
OPENROUTER_API_KEY=<openrouter-api-key>
OPENROUTER_API_BASE=https://openrouter.ai/api/v1
SKYVERN_WEBHOOK_URL=http://localhost:3000/api/skyvern-webhook
WORKER_POLL_INTERVAL_MS=5000
LOG_LEVEL=info
```

Load with `dotenv` in development:
```ts
import 'dotenv/config';
```

Never commit `.env`; document in 1Password.

---

## 4. Entry Point (index.ts)
```ts
import { pollQueue } from './queue/poller';
import { logger } from './lib/logger';

const interval = Number(process.env.WORKER_POLL_INTERVAL_MS ?? 5000);

async function main() {
  logger.info('Worker starting up', { interval });

  setInterval(async () => {
    try {
      await pollQueue();
    } catch (error) {
      logger.error('Queue poll failed', { error });
    }
  }, interval).unref(); // allow process to exit on signals
}

main().catch((error) => {
  logger.fatal('Worker boot failure', { error });
  process.exit(1);
});
```

Use `unref()` so process can exit cleanly on Railway redeploy.

---

## 5. Queue Poller
```ts
import { supabase } from '../lib/supabase';
import { handleJob } from '../jobs/handler';

export async function pollQueue() {
  const { data, error } = await supabase
    .from('inspection_jobs')
    .select('*')
    .eq('status', 'pending')
    .order('created_at', { ascending: true })
    .limit(5);

  if (error) throw error;
  if (!data?.length) return;

  await Promise.all(
    data.map(async (job) => {
      await supabase
        .from('inspection_jobs')
        .update({ status: 'processing', updated_at: new Date().toISOString() })
        .eq('id', job.id);

      try {
        await handleJob(job);
      } catch (err) {
        await supabase
          .from('inspection_jobs')
          .update({
            status: 'failed',
            error: String(err),
            updated_at: new Date().toISOString(),
          })
          .eq('id', job.id);
      }
    }),
  );
}
```

Adjust to use Supabase RPC or edge functions if needed.

---

## 6. Job Handler Skeleton
```ts
import type { Database } from '../types/supabase';
import { runSkyvernTask } from '../integrations/skyvern';
import { generateSummary } from '../integrations/openrouter';
import { supabase } from '../lib/supabase';

type InspectionJob = Database['public']['Tables']['inspection_jobs']['Row'];

export async function handleJob(job: InspectionJob) {
  const task = await runSkyvernTask(job);
  const summary = await generateSummary(task);

  await supabase
    .from('inspection_results')
    .upsert({
      job_id: job.id,
      data: summary,
      updated_at: new Date().toISOString(),
    });

  await supabase
    .from('inspection_jobs')
    .update({
      status: 'completed',
      completed_at: new Date().toISOString(),
    })
    .eq('id', job.id);
}
```

Ensure handler catches and bubbles errors; poller updates job status accordingly.

---

## 7. Supabase Client (service role)
```ts
import { createClient } from '@supabase/supabase-js';
import type { Database } from '../types/supabase';

export const supabase = createClient<Database>(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
  {
    auth: {
      persistSession: false,
    },
  },
);
```

Generate `Database` type via Supabase CLI: `supabase gen types typescript --project-id your-id`.

---

## 8. Worker Threads (optional)
For CPU-heavy tasks (PDF parsing), offload using `worker_threads`.
```ts
import { Worker } from 'node:worker_threads';
import path from 'node:path';

export function parsePdf(buffer: ArrayBuffer) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(path.resolve(__dirname, 'workers/pdf-parser.js'), {
      workerData: buffer,
    });
    worker.once('message', resolve);
    worker.once('error', reject);
    worker.once('exit', (code) => {
      if (code !== 0) reject(new Error(`Worker stopped with code ${code}`));
    });
  });
}
```

Implement `pdf-parser.js` to run heavy libraries isolated from main thread.

---

## 9. Logging & Observability
- Use a structured logger (`pino`, `winston`, or simple console wrapper).
- Include job IDs in log context for traceability.
- Forward logs to Railway logging or external service (e.g., Logtail).
- Consider tracing with OpenTelemetry (optional).

Example `lib/logger.ts`:
```ts
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  transport: process.env.NODE_ENV === 'development' ? { target: 'pino-pretty' } : undefined,
});
```

---

## 10. Graceful Shutdown
```ts
import process from 'node:process';
import { logger } from './lib/logger';

function setupShutdown() {
  const close = (signal: NodeJS.Signals) => {
    logger.info({ signal }, 'Shutting down worker');
    process.exit(0);
  };

  for (const signal of ['SIGINT', 'SIGTERM'] as const) {
    process.on(signal, close);
  }
}

setupShutdown();
```

Railway sends SIGTERM before redeploy; ensure tasks finish or requeue quickly.

---

## 11. Testing
- Unit test handlers with Vitest + Supabase mocking (use `@supabase/supabase-js` stub or intercept fetch).
- Integration tests can run against Supabase staging project or local emulator.
- Example Vitest snippet:
```ts
import { describe, expect, it, vi } from 'vitest';
import { handleJob } from './handler';

vi.mock('../integrations/skyvern', () => ({
  runSkyvernTask: vi.fn().mockResolvedValue({ id: 'task_123', result: {} }),
}));

describe('handleJob', () => {
  it('completes job', async () => {
    await handleJob({ id: 'job_1', status: 'pending', owner_id: 'user', created_at: '', updated_at: '' } as any);
    expect(true).toBe(true);
  });
});
```

---

## 12. Deployment (Railway)
- Add service on Railway: select Node environment, set start command `npm run start` (`node dist/index.js`).
- Configure build step if using TypeScript:
  - `npm install`
  - `npm run build` (emit to `dist/`)
  - Start command: `node dist/index.js`
- Set auto-redeploy on Git pushes to main.
- Use Railway Scheduler for periodic sanity checks (like cleanup jobs).

---

## 13. Performance Tips
- Batch jobs to avoid hitting API rate limits.
- Cache static data (e.g., material price lists) in memory; invalidated via schedule.
- Use `AbortController` to time out external API calls (Skyvern, OpenRouter).
- Track metrics (jobs/hour, failure rate) via Supabase `activity_logs`.

---

## 14. Security Checklist
- Run with minimum env vars; never expose service role key externally.
- Validate inputs before processing (e.g., ensure file references belong to owner).
- Rotate API keys quarterly; plan coordinated updates across worker + frontend.
- Monitor dependency updates for Node 24 compatibility (use Dependabot).

---

## 15. Reference Links
- Node worker_threads docs: https://nodejs.org/api/worker_threads.html
- Node 24 release notes: https://nodejs.org/en/blog/release
- Railway Node guide: https://docs.railway.com/deploy/node
- Supabase JS client: https://supabase.com/docs/reference/javascript

---

**Last updated:** 2025-11-09  
Owner: Automation Platform Team (contact: automation@fixpro.dev)

