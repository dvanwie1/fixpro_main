# Next.js 15.5 Integration Guide

> Playbook for building and deploying the FixPro frontend on Next.js 15.5 (React 19.1 + TypeScript 5.9.3) with Tailwind 4.1, shadcn/ui 3.5, and Supabase-backed data.
>
> Before working through these patterns, finish the machine bootstrap in `docs/setup.md` and copy environment variables from `docs/env.local.example`.

---

## 1. Why Next.js 15
- **App Router first**: nested layouts, server components by default, and streaming UI.
- **Server Actions**: mutate data without bespoke API routes; integrates with Supabase securely.
- **Edge-ready**: deploy seamlessly to Vercel edge/network.
- **Built-in optimizations**: image/font optimization, route-level caching, automatic bundling.

FixPro uses Next.js to deliver:
1. Homeowner dashboard (inspection uploads, progress indicators, results).
2. Marketing/landing pages.
3. Lightweight API endpoints (webhooks, web previews) when not handled by Railway workers.

---

## 2. Project Layout
```
app/
 ├─ (marketing)/            # Public pages
 ├─ (dashboard)/            # Authenticated homeowner experience
 │   ├─ upload/page.tsx     # Upload inspection PDFs
 │   ├─ jobs/[id]/page.tsx  # Job progress + results
 │   └─ layout.tsx          # Shared sidebar + auth guard
 ├─ api/
 │   ├─ webhook/route.ts    # Receives Skyvern/Supabase events
 │   └─ previews/route.ts   # Generates share links
 ├─ globals.css             # Tailwind base styles
 └─ layout.tsx              # Root metadata + theming
components/
 ├─ ui/                     # Shadcn primitives
 ├─ charts/                 # Data viz for cost estimates
 └─ jobs/                   # Domain-specific components
utils/
 ├─ supabase/               # Client + server helpers
 ├─ formatting.ts           # Currency/markdown transforms
 └─ auth.ts                 # Route protections
```

Naming tips:
- Use [route groups](https://nextjs.org/docs/app/building-your-application/routing/route-groups) `(marketing)` to split public vs authenticated layouts.
- Keep server-only utilities (e.g., Supabase server client) isolated from client bundles.

---

## 3. TypeScript & ESLint Setup
- Next.js 15.5 ships with TypeScript 5.9.3; ensure `tsconfig.json` includes:
  ```json
  {
    "compilerOptions": {
      "baseUrl": ".",
      "paths": {
        "@/*": ["./*"]
      }
    }
  }
  ```
- Enable strict mode for reliability (`"strict": true`).
- For ESLint/Biome alignment, keep `next lint` in CI; integrate with Biome by extending ruleset or running Biome separately for formatting.

---

## 4. Styling: Tailwind + Shadcn UI
1. Install Tailwind & peer deps:
   ```bash
   npx tailwindcss init -p
   ```
   Configure `tailwind.config.ts` paths to include `app/**/*.{ts,tsx}` and `components/**/*.{ts,tsx}`.
2. Add Shadcn UI:
   ```bash
   npx shadcn@latest init
   npx shadcn@latest add button input dialog toast
   ```
3. Keep design tokens in `tailwind.config.ts` for brand colors/spacing; share with marketing templates.
4. Use CSS variables for theme toggling inside `app/layout.tsx`.

---

## 5. Data Fetching Patterns
- **Server Components** are default; fetch Supabase data via server client inside `async` components.
- **Client Components** opt in with `'use client'`; only when needing state, effects, or event handlers.
- **Route Handlers** in `app/api/.../route.ts` act like serverless endpoints (GET/POST, etc.).
- **Static vs dynamic**:
  - For per-user dashboard pages, set `export const dynamic = 'force-dynamic'` or use `cache: 'no-store'`.
  - Marketing pages can leverage SSG/ISR with `generateMetadata` and `revalidate`.

---

## 6. Server Actions
Use Server Actions for form submissions and Supabase mutations:
```ts
'use server';

import { revalidatePath } from 'next/cache';
import { createClient } from '@/utils/supabase/server';

export async function createJob(formData: FormData) {
  const supabase = await createClient();
  const file = formData.get('file') as File;

  // Upload to Supabase Storage via signed URL helper
  // Create inspection job row

  revalidatePath('/dashboard/jobs');
}
```
Client component usage:
```tsx
'use client';
import { createJob } from '@/app/dashboard/jobs/actions';

export function UploadForm() {
  return (
    <form action={createJob} className="space-y-4">
      <input type="file" name="file" required />
      <button type="submit" className="btn-primary">Upload inspection</button>
    </form>
  );
}
```
Tips:
- Keep validations server-side; treat Server Actions like public APIs.
- Use `revalidatePath` or `revalidateTag` to update cached dashboards.
- Use `useTransition` / `useOptimistic` for better UX on long-running tasks.

---

## 7. Authentication Guard
- Use Supabase session inside layouts to gate dashboard routes:
  ```ts
  export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
    const supabase = await createClient();
    const {
      data: { user },
    } = await supabase.auth.getUser();

    if (!user) redirect('/login');
    return <>{children}</>;
  }
  ```
- For middleware-based protection, run `updateSession` for pages requiring auth; optionally redirect anonymous users to `/login`.

---

## 8. Forms & Validation
- Use `zod` + `react-hook-form` in client components where live validation required.
- For file uploads, wrap input with drag-and-drop (Dropzone) but submit via Server Action to avoid exposing service role keys.
- Provide accessible error states (Shadcn `Form` components).

---

## 9. Testing Strategy
- **Unit**: Vitest (`npm run test`) with `jsdom` environment for client components; add `vitest.config.ts` and `tests/setup.ts` to register `@testing-library/jest-dom`.
- **Integration**: Playwright or Cypress hitting Next.js dev server; mock Supabase with test project or `msw`.
- Add `npm run test` + `npm run lint` + `npm run biome` in CI before Vercel deploy.
- Use `@testing-library/react` for component testing with Shadcn components and `@testing-library/jest-dom` matchers.

---

## 10. Performance & Caching
- Opt into streaming for long-running data fetches using `Suspense`.
- Use `next/image` for inspection thumbnails.
- Prefetch critical routes with `Link` component (`prefetch={true}` by default in viewport).
- Monitor layout shifts with Vercel Analytics; tweak Shadcn transitions accordingly.

---

## 11. Deployment & Environments
- Primary deploy target: Vercel (see `docs/code_snippets/vercel_integration.md`).
- Configure `next.config.ts` to allow Supabase storage domain in `images.remotePatterns`.
- Keep secret management aligned with `docs/setup.md` (`vercel env pull`, `SUPABASE_URL`, `SKYVERN_BASE_URL`, `OPENROUTER_API_KEY`, etc.).
- Use preview deployments for QA; rely on environment variable scoping (Preview vs Production).
- For local parity, run `npm run dev` (or `pnpm dev` if the repo standardises on pnpm) with Supabase CLI connected to staging dataset (readonly) or local emulator.

---

## 12. Accessibility & Localization
- Leverage Radix primitives (via Shadcn) for accessible components out of the box.
- Use `next/font` for brand typography while minimizing layout shifts.
- Plan for localization by centralizing strings in `messages/` or using `next-intl`.

---

## 13. Observability
- Integrate Vercel Analytics + Speed Insights.
- Use Logflare or Sentry for client/server error tracking; wrap App Router error boundaries to capture context.
- Add custom logging in Route Handlers for webhook diagnostics (emit to Supabase `activity_logs` or external logging service).

---

## 14. Security Checklist
- Enforce HTTPS by default; rely on Vercel-managed TLS.
- Sanitize all user inputs before persisting via Supabase (validate file types, sizes).
- Use environment-specific Supabase anon keys and never expose service role client side.
- Review Next.js RSC leaks—avoid passing secrets through props.
- Keep dependencies updated (use Renovate/Dependabot).

---

## 15. Useful References
- Next.js App Router docs: https://nextjs.org/docs/app
- Server Actions guide: https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations
- Styling with Tailwind: https://nextjs.org/docs/app/building-your-application/styling/tailwind-css
- Shadcn UI docs: https://ui.shadcn.com/docs
- Supabase + Next.js tutorial: https://supabase.com/docs/guides/getting-started/tutorials/with-nextjs

---

**Last updated:** 2025-11-09  
Owner: Frontend Platform Team (contact: frontend@fixpro.dev)

