FixPro Plan
1. Executive Summary
FixPro is a free online tool that lets homeowners upload their home inspection reports as PDF files, where it automatically reads the document, spots major and minor problems, estimates repair costs, and turns everything into simple spreadsheet or PDF files for easy viewing, downloading, or sharing—all while showing real-time progress on a personal dashboard after a quick sign-up.
2. Core Features
User Account

Sign up and log in to access a personal dashboard.
View and manage past inspection reports tied to your account.

Upload and Processing

Upload home inspection PDF files.
Automatic reading of the PDF to identify issues and estimate costs.

Progress Tracking

See real-time updates on how the processing is going.

Results Handling

Get results as downloadable Branded PDF files with Major/Minor estimate costs 45% amrkup.
Share results with others using simple links.

Payments

No payments needed; the tool is completely free.

3. Suggested Tech Stack

Next.js (version 15): Builds the main website, handles user interactions like uploading files, and manages behind-the-scenes tasks for a smooth experience.
React (version 18.3.1) with TypeScript (version 5.9.3): Creates interactive parts of the site, like buttons and forms, while keeping everything organized and error-free.
Tailwind CSS (version 4.0) and Shadcn UI (version 3.5.0) with Radix UI primitives: Makes the website look clean and user-friendly without needing custom design work.
Supabase (JS client version 2.80.0): Stores user information, files, and progress updates securely, and handles login features.
Node.js (version 24.11.0) Worker: Runs ongoing tasks in the background, like processing files, to keep the site responsive.
Skyvern (version 0.2.20) (self-hosted on FixPro infrastructure) and Handoff.ai: Automates steps like filling out forms or pulling data from other sites to handle the analysis workflow.
Grok 4 via OpenRouter: Uses smart AI to read PDFs, spot problems, and calculate estimates.
Qwen3-VL-3B-Instruct via OpenRouter for Skyvern: Uses advanced AI for vision and language tasks in automation.
Vercel and Railway (version 3): Hosts the website and background tasks online so anyone can access it easily.
Vitest (version 4.0.8)/Jest (version 30.0): Tests the code to ensure everything works correctly.
ESLint (version 9.39.1)/Biome (version 2.3.4): Checks code quality and style for consistency.

4. External Services
Supabase

Stores user accounts and inspection data safely.
Manages file uploads and downloads.
Handles real-time updates so users see progress without refreshing the page.
Provides simple login options for security.

OpenRouter

Connects to AI tools for reading and analyzing PDF content.
Helps classify issues as major or minor.
Assists in generating cost estimates based on the report.
Makes AI features easy to add without building them from scratch.

Skyvern

Automates browser-based tasks, like navigating websites for extra data.
Works in the background to process inspections without user input.
Integrates with other tools for smooth workflows.
Reduces manual work by handling repetitive steps.

Self-hosted Skyvern notes (source of truth for our deployment):

- Our base endpoint is provided by our managed server (e.g., `https://skyvern.fixpro.internal/api`). Use this value in `SKYVERN_BASE_URL` for all environments (local development uses the same host over VPN/tunnel when required).
- Generate and rotate the local `SKYVERN_API_KEY` from the self-hosted UI; never use the cloud key path.
- Configure an LLM provider in the Skyvern server environment (for example, `ENABLE_OPENROUTER=true`, `OPENROUTER_API_KEY=...`, `LLM_KEY=OPENROUTER`).
- Optional local Chrome control: `CHROME_EXECUTABLE_PATH` and `BROWSER_TYPE=cdp-connect`.
- Optional telemetry opt-out: `SKYVERN_TELEMETRY=false`.

Handoff.ai

Runs automated workflows to turn raw reports into final outputs.
Coordinates steps like data extraction and formatting.
Ensures consistent results for every upload.
Speeds up processing by automating complex sequences.

Vercel

Hosts the main website for fast and reliable access.
Automatically updates the site when changes are made.
Handles high traffic without slowing down.
Makes deployment simple for quick launches.

Railway

Runs background jobs like file processing.
Keeps long-running tasks separate from the main site.
Monitors health to ensure everything works smoothly.
Scales easily as more users join.

Tech Stack (current state): Next.js 15.5.6, React 19.1.0 with TypeScript 5.9.3, Tailwind CSS 4.1.17 and shadcn/ui 3.5.0, Supabase 2.80.0, Node.js 24.11.0 worker (not yet implemented in this repo), Skyvern 0.2.20 and Handoff.ai, Grok 4 and Qwen3-VL-3B-Instruct via OpenRouter, Vercel and Railway 3, Vitest 4.0.8/Jest 30.0 (Vitest harness active; Jest optional), ESLint 9.39.1/Biome 2.3.4.

