# Tailwind CSS 4.1 Integration Guide

> Reference for configuring Tailwind CSS 4.1.17 alongside shadcn/ui 3.5 in the FixPro Next.js 15.5 stack.

---

## 1. Why Tailwind 4
- Utility-first styling keeps UI changes fast and consistent across dashboard + marketing.
- Works seamlessly with Shadcn (Radix-based) components; tokens defined in Tailwind feed both.
- Tree-shaking keeps CSS bundle small; content scanning ensures unused classes drop.
- Easy theming (light/dark, brand accents) via CSS variables in `tailwind.config.ts`.

---

## 2. Installation
New projects scaffolding via `npx shadcn@latest init` (Next.js template) already ship with Tailwind 4.1, `@tailwindcss/postcss`, and OKLCH-ready globals. For manual installs or upgrades:
```bash
npm install -D tailwindcss@4.1.17 @tailwindcss/postcss@4.1.17 tw-animate-css@1.4.0
npx tailwindcss init
```

Rename `tailwind.config.js` to `tailwind.config.ts` if you prefer TypeScript (update scripts accordingly).

---

## 3. Project Structure
Place Tailwind entrypoint in global stylesheet:
```
app/
 ├─ globals.css          # includes Tailwind layers + base styles
 ├─ layout.tsx           # wraps app with font + theme providers
components/
 ├─ ui/                  # Shadcn components (use Tailwind classes)
 └─ design-system/       # Custom composites (cards, charts)
lib/
 └─ theme.ts             # Brand color tokens, dark mode helpers
```

Keep shared design tokens in Tailwind theme so both custom components and Shadcn align.

---

## 4. Config Basics
`tailwind.config.ts`:
```ts
import type { Config } from 'tailwindcss';

export default {
  content: [
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './lib/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          DEFAULT: 'hsl(var(--color-brand) / <alpha-value>)',
          foreground: 'hsl(var(--color-brand-foreground) / <alpha-value>)',
        },
        muted: 'hsl(var(--color-muted) / <alpha-value>)',
      },
      fontFamily: {
        sans: ['var(--font-sans)', 'system-ui'],
      },
      borderRadius: {
        xl: '1rem',
      },
    },
  },
  plugins: [],
} satisfies Config;
```

Notes:
- Use CSS variables to swap themes dynamically.
- Add plugin entries later (e.g., `@tailwindcss/typography`, `forms`) as needed.

---

## 5. Global Styles
`app/globals.css` should import Tailwind layers and the new animation util, then declare OKLCH palette + `@theme inline` variables (matches the generated `fixpro-next` app):
```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --font-sans: var(--font-geist-sans);
  --font-mono: var(--font-geist-mono);
}

:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  /* ...other design tokens... */
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

Integrate with the shadcn `ThemeProvider` (or custom theme switcher) to toggle the `.dark` variant.

---

## 6. Shadcn UI Alignment
- Run `npx shadcn@latest init` (already in stack) to keep components referencing Tailwind tokens.
- Update `components.json` (Shadcn config) to match `tailwind.config` if customizing paths.
- When generating new components (`npx shadcn add card`), ensure classes map to defined colors/spacing.
- For consistent spacing/typography, create design tokens in `theme.extend` and reuse via `@apply`.

---

## 7. Dark Mode Strategy
- Use data attribute strategy to align with Shadcn:
  - Root layout sets `<html data-theme="light">`.
  - Toggle button flips to `"dark"`; CSS variables adjust automatically.
- Tailwind 4 custom variants:
  ```css
  @custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
  ```
  Allows `.dark:bg-muted` style usage even with data attributes.

---

## 8. Development Workflow
- Tailwind CLI runs automatically with Next.js dev server; ensure `next dev` picks up config.
- For manual builds (rare), use:
  ```bash
  npx @tailwindcss/cli -i ./app/globals.css -o ./app/tailwind-output.css --watch
  ```
- In CI, rely on Next.js bundler; no extra Tailwind step needed if using PostCSS integration (default).

---

## 9. Utility Conventions
- Use standardized class stacks:
  - Buttons: `btn-primary`, `btn-secondary` defined in `app/globals.css` or separate `components/ui/button.tsx`.
  - Cards: `rounded-xl border bg-card text-card-foreground shadow-sm`.
  - Grill layout: `grid grid-cols-12 gap-6`.
- For spacing, prefer multiples of 4 (`p-4`, `gap-6`).
- Document custom classnames in `docs/design-system.md` (to create).

---

## 10. Responsive & Layout Patterns
- Use `container` plugin or custom `.max-w-6xl mx-auto px-6`.
- Dashboard layout: `lg:grid lg:grid-cols-[280px_1fr]`.
- For sticky sidebars: `lg:sticky lg:top-24`.
- Use `aspect-square` for image placeholders (Tailwind built-in).

---

## 11. Animations & Interactions
- Tailwind 4 supports CSS variable-based animations; define in `theme.extend.animation`.
- Example:
  ```ts
  extend: {
    keyframes: {
      'fade-in': {
        '0%': { opacity: '0', transform: 'translateY(8px)' },
        '100%': { opacity: '1', transform: 'translateY(0)' },
      },
    },
    animation: {
      'fade-in': 'fade-in 160ms ease-out',
    },
  }
  ```
- Apply via `className="animate-fade-in"` for modals, toasts, etc.

---

## 12. Testing & Linting
- Tailwind class ordering: use `prettier-plugin-tailwindcss` to auto-sort.
  ```bash
  npm install -D prettier prettier-plugin-tailwindcss
  ```
- Snapshot tests: prefer semantic selectors (data attributes) so class changes don’t break tests.
- Include visual regression in Playwright if possible (to catch theme regressions).

---

## 13. Performance Tips
- Tailwind automatically purges unused classes via `content` globs; ensure directories are correct.
- Keep dynamic classnames limited (`className={`text-${variant}`}`) since Tailwind cannot extract unknown strings; use utilities like `clsx` with static fallbacks.
- Use CSS variables for colors rather than generating dozens of utility classes.

---

## 14. Accessibility
- Tailwind utilities + Shadcn support good defaults, but verify:
  - Sufficient contrast (use `text-muted-foreground` etc.).
  - Focus states: define visible outlines (`focus-visible:ring-2`).
  - Responsive typography (use `text-sm md:text-base` where needed).

---

## 15. Reference Links
- Tailwind 4 announcement: https://tailwindcss.com/blog/tailwindcss-v4-alpha
- Tailwind Next.js docs: https://nextjs.org/docs/app/building-your-application/styling/tailwind-css
- Shadcn integration guide: https://ui.shadcn.com/docs
- Official CLI docs: https://tailwindcss.com/docs/cli

---

**Last updated:** 2025-11-09  
Owner: Design Systems Team (contact: design@fixpro.dev)

