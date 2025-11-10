# Vitest + Biome Integration Guide

> Use this playbook to wire automated tests (Vitest + Testing Library) and code quality checks (Biome) into the FixPro Next.js 15.5 frontend.

---

## 1. Why These Tools
- **Vitest**: Lightweight test runner compatible with Vite/Next.js; runs fast in watch mode and supports modern ESM.
- **@testing-library/react + jest-dom**: Human-readable assertions for UI components (`toBeInTheDocument`, etc.).
- **Biome**: Combined formatter + linter with sensible defaults, fast CLI, and TS/JS awareness (replaces Prettier + ESLint in one pass if desired).

---

## 2. Installation
Run once inside `fixpro-next/`:
```bash
npm install --save-dev vitest jsdom @testing-library/react @testing-library/jest-dom
npm install --save-dev @biomejs/biome
```

---

## 3. Configuration Files

Create `vitest.config.ts` (jsdom + setup file):
```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./tests/setup.ts"],
    coverage: {
      reporter: ["text", "html"],
    },
  },
});
```

Add `tests/setup.ts` to register jest-dom matchers:
```ts
import "@testing-library/jest-dom/vitest";
```

Optional: extend `tsconfig.json` `"types"` with `"vitest/globals"` for IDE IntelliSense.

Biome config (`biome.json`) limiting lints to source directories:
```json
{
  "$schema": "https://biomejs.dev/schemas/2.3.4/schema.json",
  "files": {
    "includes": [
      "app/**/*.{ts,tsx}",
      "components/**/*.{ts,tsx}",
      "lib/**/*.{ts,tsx}",
      "tests/**/*.{ts,tsx}"
    ],
    "ignoreUnknown": true
  }
}
```

---

## 4. Package Scripts
Update `package.json`:
```json
"scripts": {
  "dev": "next dev --turbopack",
  "build": "next build --turbopack",
  "start": "next start",
  "lint": "eslint",
  "test": "vitest",
  "test:watch": "vitest --watch",
  "biome": "biome check app components lib tests",
  "biome:fix": "biome check app components lib tests --write"
}
```

---

## 5. Sample Test
Add `tests/example.spec.ts`:
```ts
import { describe, expect, it } from "vitest";

describe("smoke", () => {
  it("runs a placeholder test", () => {
    expect(1 + 1).toBe(2);
  });
});
```

---

## 6. Workflow
- **Run once**: `npm run test` (CI friendly) or `npm run test:watch` during development.
- **Static analysis/formatting**: `npm run biome` (check) and `npm run biome:fix` (apply formatting).
- Consider adding both commands to CI before build/deploy.

---

## 7. Troubleshooting
- **jsdom errors**: Ensure `jsdom` is installed and the Vitest config sets `environment: "jsdom"`.
- **Missing matchers (`toBeInTheDocument`)**: Verify `tests/setup.ts` imports `@testing-library/jest-dom/vitest`.
- **Biome complains about Tailwind directives**: Keep CSS/OKLCH tokens excluded via `ignoreUnknown: true` or run Biome only on TS/JS directories as shown.
- **Conflicting formatters**: If using Biome for formatting, disable Prettier to avoid clashing edits.

---

## 8. Next Steps
- Build real component tests (e.g., `<UploadForm />` states).
- Add coverage thresholds in `vitest.config.ts`.
- Configure CI pipeline to run `npm run test` and `npm run biome` before deployment.

Keep this guide updated when upgrading Vitest/Biome or adjusting project structure.

