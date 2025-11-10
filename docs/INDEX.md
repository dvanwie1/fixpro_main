# FixPro Document Index

Use this list to jump directly to project context. Each entry includes the file path, what it covers, and when an AI coder should consult it.

- `docs/setup.md`
  - What: End-to-end FixPro environment bootstrap (toolchain, CLIs, env vars, smoke tests).
  - When: Onboarding new machines, rotating secrets, or validating local setup parity.

- `docs/code_snippets/testing_integration.md`
  - What: Vitest + Testing Library + Biome setup (configs, scripts, sample tests).
  - When: Adding or troubleshooting automated tests and code quality checks.

- `docs/PRD.md`
  - What: Product requirements and updated note that Skyvern runs on FixPro infrastructure.
  - When: Need a business-level overview or confirmation of core features and hosting choices.

- `docs/summary/Env_Foundation_2025-11-09.md`
  - What: Snapshot of environment setup actions, validation results, and outstanding follow-ups dated 2025-11-09.
  - When: Auditing the most recent environment foundation pass or planning follow-up tasks.

- `docs/code_snippets/nextjs_integration.md`
  - What: Next.js 15 app structure, server/client component patterns, Tailwind + Shadcn usage.
  - When: Implementing UI routes, forms, or adjusting rendering/data-fetching logic.

- `docs/code_snippets/react_integration.md`
  - What: React 18 with TypeScript guidelines (hooks, typing, state management, testing).
  - When: Building or modifying component logic or hook utilities.

- `docs/code_snippets/tailwind_integration.md`
  - What: Tailwind CSS 4 theme tokens, class conventions, Shadcn alignment.
  - When: Styling components, updating design tokens, or adding responsive utilities.

- `docs/code_snippets/shadcn_integration.md`
  - What: Shadcn UI setup, CLI usage, theming, and composition patterns.
  - When: Adding new UI primitives or customizing existing Shadcn components.

- `docs/code_snippets/supabase_integration.md`
  - What: Supabase schema strategy, RLS policies, auth helpers, storage, realtime.
  - When: Adjusting database tables, security policies, or server-side auth flows.

- `docs/code_snippets/vercel_integration.md`
  - What: Vercel deployment pipeline, env scoping, preview workflow, observability.
  - When: Managing frontend deployment, preview behavior, or environment secrets.

- `docs/code_snippets/railway_integration.md`
  - What: Railway service layout, build/start commands, secret management, cron jobs.
  - When: Updating worker deployment, scheduling, or Railway environment configuration.

- `docs/code_snippets/openrouter_integration.md`
  - What: OpenRouter API usage, env variables, prompt routing, error handling.
  - When: Tweaking LLM calls, selecting models, or adjusting cost/performance.

- `docs/code_snippets/skyvern_integration.md`
  - What: Skyvern API usage, self-hosted base URL notes, webhook handling, prompt templates.
  - When: Creating tasks, adjusting automation prompts, or verifying self-hosted configuration.

- `docs/code_snippets/node_worker_integration.md`
  - What: Node 24 worker queue polling, job handler patterns, logging, graceful shutdown.
  - When: Modifying background processing or adding new job types.

Keep this index updated whenever a new guide is added or an existing file changes scope.
