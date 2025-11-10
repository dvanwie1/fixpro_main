# React 19.1.0 + TypeScript 5.9.3 Integration Guide

> Playbook for building FixPro UI components with modern React features inside the Next.js 15 App Router, using strict TypeScript typing and Tailwind/Shadcn styling.

---

## 1. Why React 19.1
- Concurrent rendering + Suspense / transitions provide smooth loading states for AI-driven data.
- Hooks-based architecture keeps stateful widgets (upload forms, progress bars) simple.
- Server/Client component split enables zero-client JS when not needed.
- TypeScript integration ensures component contracts stay stable as team iterates.

---

## 2. Component Types
| Type | Use Case | Notes |
|------|----------|-------|
| **Server Components** | Data fetching, SSR markup | Default in App Router; avoid client-only hooks. |
| **Client Components** | User interaction, state, effects | Add `'use client'` directive. |
| **Shared UI** | Shadcn components under `components/ui` | Typed props + Tailwind classes. |

Pattern:
```tsx
// app/dashboard/jobs/page.tsx (Server Component)
import { Suspense } from 'react';
import { JobsTable } from '@/components/jobs/jobs-table';

export default async function JobsPage() {
  const data = await fetchJobs(); // server-side call
  return (
    <Suspense fallback={<SkeletonTable />}>
      <JobsTable jobs={data} />
    </Suspense>
  );
}
```

```tsx
// components/jobs/jobs-table.tsx (Client Component)
'use client';

import { useState } from 'react';
import type { Job } from '@/types/jobs';

interface JobsTableProps {
  jobs: Job[];
}

export function JobsTable({ jobs }: JobsTableProps) {
  const [selected, setSelected] = useState<string | null>(null);
  // ...
}
```

---

## 3. TypeScript Configuration
`tsconfig.json` highlights:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "es2022"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "moduleResolution": "bundler",
    "baseUrl": ".",
    "paths": { "@/*": ["./*"] },
    "jsx": "preserve",
    "types": ["jest", "node"]
  },
  "exclude": ["node_modules", ".next", "dist"]
}
```

Guidelines:
- Use `strict` & `noUncheckedIndexedAccess` for safer type inference.
- Prefer `satisfies` over `as` when conforming objects to interfaces.
- colocate `.d.ts` for global types under `types/`.

---

## 4. Props & State Patterns
- Define interfaces near component or in shared `types/`.
- Use discriminated unions for complex states (e.g., job status machine).
- Example:
```ts
type JobStatus = 'pending' | 'processing' | 'completed' | 'failed';

interface Job {
  id: string;
  ownerId: string;
  status: JobStatus;
  createdAt: string;
}

type JobEvent =
  | { type: 'START'; jobId: string }
  | { type: 'COMPLETE'; jobId: string; outputUrl: string }
  | { type: 'FAIL'; jobId: string; reason: string };
```

---

## 5. Hooks Best Practices
- For local state, use `useState`/`useReducer` with typed initial values.
- For async actions (e.g., calling Supabase), wrap inside `useTransition` to keep UI responsive.
- Debounce heavy effects (e.g., live search) using `useEffect` + `setTimeout`.

Example optimistic update:
```tsx
'use client';

import { useOptimistic } from 'react';
import { updateJobName } from '@/app/dashboard/jobs/actions';

export function JobNameForm({ jobId, initialName }: { jobId: string; initialName: string }) {
  const [optimisticName, setOptimisticName] = useOptimistic(initialName);

  async function onSubmit(formData: FormData) {
    const nextName = formData.get('name') as string;
    setOptimisticName(nextName);
    await updateJobName(jobId, nextName);
  }

  return (
    <form action={onSubmit} className="space-y-2">
      <input name="name" defaultValue={optimisticName} />
      <button type="submit">Save</button>
    </form>
  );
}
```

---

## 6. Reusable UI & Shadcn Integration
- Wrap Shadcn components with typed wrappers:
```tsx
import { Button as ShadcnButton, type ButtonProps } from '@/components/ui/button';

export interface ActionButtonProps extends ButtonProps {
  loading?: boolean;
}

export function ActionButton({ loading, children, ...props }: ActionButtonProps) {
  return (
    <ShadcnButton disabled={loading || props.disabled} {...props}>
      {loading ? 'Working…' : children}
    </ShadcnButton>
  );
}
```
- Keep variant tokens in Tailwind theme so component styling stays consistent.

---

## 7. Data Fetching & Caching
- For server components, use `cache()` or `revalidateTag` with Server Actions to maintain freshness.
- Client components should rely on React Query or SWR when working with live updating data (optional).
- Example with `use` hook (React 19 experimental / server context):
```tsx
// server utils
import { cache } from 'react';

export const getInspection = cache(async (id: string) => {
  const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/inspections/${id}`, { cache: 'no-store' });
  return res.json() as Promise<Inspection>;
});

// component
import { getInspection } from '@/lib/data';

export default async function InspectionPage({ params }: { params: { id: string } }) {
  const inspection = await getInspection(params.id);
  return <InspectionDetails inspection={inspection} />;
}
```

---

## 8. Form Handling & Server Actions
- Prefer Server Actions for mutations; TypeScript infers `FormData` values.
- Validate on server using Zod; return typed error objects.
```ts
'use server';

import { z } from 'zod';
import { redirect } from 'next/navigation';

const schema = z.object({
  jobId: z.string().uuid(),
  notes: z.string().max(500),
});

export async function addJobNote(formData: FormData) {
  const parsed = schema.parse(Object.fromEntries(formData));
  await saveNote(parsed.jobId, parsed.notes);
  redirect(`/dashboard/jobs/${parsed.jobId}`);
}
```

---

## 9. Testing
- **Unit/Component**: Vitest + React Testing Library.
  ```tsx
  import { render, screen } from '@testing-library/react';
  import { JobsTable } from './jobs-table';

  it('renders job rows', () => {
    render(<JobsTable jobs={[{ id: '1', ownerId: 'a', status: 'pending', createdAt: '2025-01-01' }]} />);
    expect(screen.getByText('pending')).toBeInTheDocument();
  });
  ```
- **Hooks**: `@testing-library/react` `renderHook`.
- **Integration**: Playwright hitting deployed preview.

---

## 10. Linting & Formatting
- Use ESLint config from Next.js 15; extend with custom rules:
```json
{
  "extends": ["next/core-web-vitals", "plugin:@typescript-eslint/recommended"],
  "rules": {
    "@typescript-eslint/consistent-type-imports": "error",
    "react/jsx-max-props-per-line": ["warn", { "maximum": 3 }]
  }
}
```
- Format with Prettier + `prettier-plugin-tailwindcss` to keep class order consistent.

---

## 11. State Management
- Prefer local state or `useReducer` for component-level logic.
- For cross-page state (e.g., onboarding progress), use React Context with typed value:
```tsx
interface OnboardingContextValue {
  step: number;
  setStep: (step: number) => void;
}

const OnboardingContext = createContext<OnboardingContextValue | undefined>(undefined);
```
- Keep contexts in `context/` directory, export custom hooks (e.g., `useOnboarding`).

---

## 12. Error Boundaries & Suspense
- Use App Router `error.tsx` + `loading.tsx` files per route segment.
- Client-side error boundary example:
```tsx
'use client';

import { Component, type ReactNode } from 'react';

interface Props { children: ReactNode }
interface State { hasError: boolean }

export class ClientErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error: Error) { console.error(error); }
  render() {
    if (this.state.hasError) return <div>Sorry, something broke.</div>;
    return this.props.children;
  }
}
```

---

## 13. Performance Tips
- Memoize expensive components (`React.memo`, `useMemo`) when rerenders hurt.
- Use `useDeferredValue` for search fields to avoid lag while typing.
- Defer non-critical components with `dynamic(() => import(...), { ssr: false })`.

---

## 14. Accessibility
- Shadcn components already accessible; ensure proper `aria-*` attributes when composing.
- Provide keyboard support for custom widgets (e.g., arrow key navigation).
- Test with screen reader snapshots during QA.

---

## 15. Reference Links
- React docs: https://react.dev
- TypeScript React handbook: https://www.typescriptlang.org/docs/handbook/react.html
- Next.js App Router + React details: https://nextjs.org/docs/app/building-your-application/rendering
- Suspense & concurrent docs: https://react.dev/reference/react/Suspense

---

**Last updated:** 2025-11-09  
Owner: Frontend Platform Team (contact: frontend@fixpro.dev)

