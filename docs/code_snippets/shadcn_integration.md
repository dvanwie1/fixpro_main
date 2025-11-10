# shadcn/ui 3.5 Integration Guide

> Step-by-step instructions for using shadcn/ui 3.5 alongside Tailwind 4.1 and Next.js 15.5 (React 19.1) in the FixPro project.

---

## 1. Why Shadcn UI
- Provides accessible, unstyled Radix-based components that inherit FixPro’s Tailwind theme.
- Keeps design tokens centralized; we control the look by editing Tailwind variables.
- CLI scaffolds TypeScript components locally, so we can tweak behavior freely.

---

## 2. Prerequisites
- Tailwind 4.1 configured (`tailwind_integration.md`).
- `components.json` located at project root to store Shadcn config.
- Node 18+ environment (Next.js requirement).

---

## 3. Installation
Initialize (run once from repo root — the canary CLI ships Tailwind v4 + React 19 defaults):
```bash
npx shadcn@latest init --defaults --yes
```

Flags used:
- `--defaults`: selects New York radius, Zinc palette, CSS variables.
- `--yes`: skips interactive prompts (useful for CI-friendly automation).

This command:
- Creates/updates `components.json`.
- Ensures Tailwind config includes Shadcn layers.
- Sets up utilities in `lib/utils.ts` when missing.

---

## 4. Adding Components
Add specific pieces as needed:
```bash
npx shadcn@latest add button input dialog
```

Adds files under `components/ui/` and updates Tailwind config if required (e.g., keyframes).

To fetch all core components (optional):
```bash
npx shadcn@latest add --all --yes --overwrite
```

Review diff before committing—overwrite flag will replace existing UI files.

---

## 5. Directory Structure
```
components/
 ├─ ui/                # CLI-generated base components (Button, Card, Dialog)
 ├─ forms/             # Custom composables built on ui components
 └─ layouts/           # Application wrappers (modals, dashboards)
lib/
 └─ utils.ts           # cn() helper, keyboard utilities provided by Shadcn
```

Guidelines:
- Keep generated UI components unmodified whenever possible; extend via wrappers.
- Place domain-specific compositions in `components/forms` or `components/jobs`.

---

## 6. Theming & Tokens
- Tailwind extends colors using CSS variables defined in `globals.css` (`--background`, `--foreground`, etc.).
- Update `tailwind.config.ts` `theme.extend.colors` to align with brand palette.
- For dark mode, use `[data-theme="dark"]` attribute (matches Tailwind integration doc).
- Example button variant update (`components/ui/button.tsx`):
```ts
const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-lg text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-brand text-brand-foreground hover:bg-brand/90',
        secondary: 'bg-muted text-foreground hover:bg-muted/80',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
      },
      size: {
        sm: 'h-9 px-3 py-2',
        md: 'h-10 px-4 py-2',
        lg: 'h-11 px-6 py-3',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'md',
    },
  }
);
```

---

## 7. Using Components
Example:
```tsx
import { Button } from '@/components/ui/button';

export function UploadCTA() {
  return (
    <div className="flex flex-col gap-3 rounded-xl border p-6 shadow-sm">
      <h2 className="text-lg font-semibold">Upload your inspection</h2>
      <p className="text-sm text-muted-foreground">
        Drag a PDF or click below to start an estimate.
      </p>
      <Button size="lg">Choose file</Button>
    </div>
  );
}
```

Wrap component usage in domain directories to keep UI layer clean.

---

## 8. Custom Components
- Compose base UI pieces for domain needs. Example `components/jobs/job-status-badge.tsx`:
```tsx
import { Badge } from '@/components/ui/badge';
import type { JobStatus } from '@/types/jobs';

const statusStyles: Record<JobStatus, string> = {
  pending: 'bg-muted text-muted-foreground',
  processing: 'bg-brand/10 text-brand',
  completed: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/30 dark:text-emerald-200',
  failed: 'bg-destructive/10 text-destructive',
};

export function JobStatusBadge({ status }: { status: JobStatus }) {
  return <Badge className={statusStyles[status]}>{status}</Badge>;
}
```

- Share tokens via Tailwind to avoid hardcoded colors inside components.

---

## 9. Icons & Utilities
- Install `lucide-react` once (if not already):
  ```bash
  npm install lucide-react
  ```
- Use Shadcn `button` + icon pattern:
```tsx
import { Loader2 } from 'lucide-react';

<Button disabled={loading}>
  {loading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
  Generate PDF
</Button>
```

---

## 10. Testing & QA
- Components are regular React functions—test with React Testing Library.
- Example test:
```tsx
import { render, screen } from '@testing-library/react';
import { Button } from '@/components/ui/button';

it('renders label', () => {
  render(<Button>Upload</Button>);
  expect(screen.getByRole('button', { name: /upload/i })).toBeInTheDocument();
});
```
- For visual regression, capture Storybook/Playwright screenshots (future enhancement).

---

## 11. Maintenance Tips
- Track CLI additions: commit `components.json` updates so team stays aligned.
- Avoid direct modifications to generated components; instead, fork if necessary and document.
- When upgrading Shadcn version, rerun `npx shadcn@latest init` and review diff; the CLI may adjust tokens or utilities.
- Keep `lib/utils.ts` stable—`cn` helper is used widely.

---

## 12. Reference Links
- Official docs: https://ui.shadcn.com
- Next.js install guide: https://ui.shadcn.com/docs/installation/next
- Component gallery: https://ui.shadcn.com/docs/components
- Tailwind tokens (FixPro): see `docs/code_snippets/tailwind_integration.md`

---

**Last updated:** 2025-11-09  
Owner: Design Systems Team (contact: design@fixpro.dev)

