# NEXORA: Multilingual AI Content Studio

**Live app: [nexora-five-smoky.vercel.app](https://nexora-five-smoky.vercel.app)** · Web, installable PWA and Android APK

NEXORA turns a YouTube video, a PDF or a rough idea into platform-ready posts for LinkedIn, Instagram, X, YouTube, short-video scripts and newsletters. Posts are written in your brand voice, in English, Hindi, Tamil or Arabic, and can be scheduled to publish automatically.

> This repository is a public overview. The source code is private because NEXORA is a live product. I'm happy to walk through the code in an interview or share read access on request.

## What it does

- **Repurpose anything:** paste an idea or article, or add a YouTube video or PDF as the source. You get structured drafts for each platform.
- **Brand voice:** save your tone, audience and style once, and every draft follows it.
- **Multilingual:** English, Hindi, Tamil and Arabic output.
- **Content calendar and autoposting:** schedule posts and publish them to LinkedIn, Threads, Bluesky and Mastodon through each platform's OAuth or API.
- **Teams, projects and credits:** saved projects, team invites, a credit wallet and plans with Razorpay checkout.
- **Everywhere:** a Next.js web app on Vercel, an installable PWA, and an Android APK built with Capacitor in CI.

## Architecture

```mermaid
flowchart LR
  U[Web / PWA / Android app] --> N[Next.js App Router<br/>server route handlers]
  N --> A[Auth & sessions<br/>Supabase Auth]
  N --> G[Generation service<br/>debit credits, call AI, refund on failure]
  G --> P{AI provider layer}
  P --> GM[Gemini]
  P --> OA[OpenAI]
  P --> AN[Anthropic]
  P --> DM[Deterministic demo mode]
  N --> DB[(Supabase PostgreSQL<br/>row-level security)]
  N --> RL[Upstash Redis<br/>rate limiting]
  N --> C[Cron jobs<br/>ingest and publish]
  C --> S[LinkedIn, Threads,<br/>Bluesky, Mastodon]
  N --> SE[Sentry monitoring]
```

It's a **modular monolith**: one Next.js codebase with a shared platform core (auth, credits, product registry, analytics), so new products can be added without rebuilding the core.

## Engineering highlights

- **Provider-independent LLM layer.** One interface with adapters for Gemini, OpenAI and Anthropic. Every model response is validated against a per-platform schema (Zod) before it's shown, with timeouts and typed errors. With no API key set, a clearly labelled demo mode runs instead.
- **Credits that can't be double-charged.** Credits are deducted in a PostgreSQL function that locks the wallet row and uses an idempotency key. If the AI call fails, an idempotent refund puts the credits back. Every grant, debit and refund goes into an append-only ledger.
- **Security by default.** Row-level security on every user table, credit functions restricted to the server role, no AI keys or service-role keys ever sent to the browser, input sanitising, and sliding-window rate limits on auth, contact and generation endpoints.
- **Honest status reporting.** The app reports whether it's running with live AI or demo mode, and with cloud or local storage, so the UI never pretends a demo is live.
- **37 API route handlers** covering auth, projects, generation, brand voice, calendar, social accounts, teams, billing webhooks and cron jobs.
- **11 SQL migrations** with constraints, indexes, triggers and RLS policies.

## Testing and delivery

- 30 test suites: unit and integration tests with Vitest, end-to-end tests with Playwright.
- GitHub Actions CI runs lint, type checks, tests and the build. A second workflow builds and signs the Android APK.
- Sentry for errors and performance, plus a staging environment, a deployment runbook and a backup-restore drill.

## Tech stack

Next.js (App Router) · TypeScript · React · Tailwind CSS · Supabase (PostgreSQL, Auth) · Upstash Redis · Zod · Gemini / OpenAI / Anthropic APIs · Razorpay · Sentry · Vitest · Playwright · Capacitor · GitHub Actions · Vercel

## Author

**Nahar Singh Rana**, final-year B.Tech Computer Science, VIT Bhopal · [GitHub](https://github.com/SenseiNSR) · [LinkedIn](https://www.linkedin.com/in/nahar-singh-rana-985026342)

Copyright (c) 2026 Nahar Singh Rana. All rights reserved.
