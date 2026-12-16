# Digital Horizon Systems

**[Live Demo](https://digitalhorizonsystems.vercel.app)** · [Editorial Studio Guide](development-plans/editorial-studio.md) · [Operations Guide](development-plans/operations.md)

[![Code quality](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/code-quality.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/code-quality.yml)
[![Security](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/security.yml)
[![CodeQL](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/dhs-next-web-app/actions/workflows/codeql.yml)

Production marketing platform and private editorial CMS for Digital Horizon Systems, built with **Next.js App Router, React, TypeScript, Tailwind CSS, Chakra UI, Prisma + PostgreSQL, Better Auth, Resend, and Vercel Web Analytics**.

|         Marketing Home (`https://digitalhorizonsystems.vercel.app`)          |                              Private Editorial Studio (`/studio`)                               |
| :--------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------: |
| ![Digital Horizon Systems Home](development-plans/screenshots/home-hero.png) | ![Digital Horizon Systems Editorial Studio](development-plans/screenshots/editorial-studio.png) |

## Architecture & Data Flow

```mermaid
flowchart LR
  Visitor["Visitor Browser"] -->|HTTPS| NextApp["Next.js App Router (Vercel sin1)"]
  Editor["Authenticated Editor"] -->|"/studio (Better Auth + Origin Check)"| NextApp
  NextApp -->|"Published Blogs, Cases & /media/[id]"| Postgres["PostgreSQL (Prisma + @prisma/adapter-pg)"]
  NextApp -->|"POST /api/contact (Validate + Save)"| Postgres
  NextApp -->|"Post-save Inquiry Email"| Resend["Resend API"]
  Visitor -->|"Opt-out Aware Events"| Analytics["Vercel Web Analytics"]
```

## Key Capabilities

- **Public Marketing & Legal Routes:** Home, About, Services, Portfolio (6 native H.264/AAC previews), Contact, Privacy Policy, Cookie Policy, and Terms & Conditions with strict `SITE_*` public configuration whitelisting and zero `NEXT_PUBLIC_*` secret exposure.
- **Private Editorial CMS (`/studio`):** Better Auth sessions (`disableSignUp: true`, DB-backed sign-in rate limits, same-origin mutation guards), draft/published snapshot isolation, optimistic version locking (`HTTP 409`), revision history, automatic permanent slug redirects, safe GFM Markdown rendering, and PostgreSQL-stored WebP cover uploads.
- **SEO & Structured Data:** Dynamic `/sitemap.xml` and `/robots.txt`, canonical overrides, `noindex` controls, UTC article timestamps, computed reading estimates, Open Graph metadata, and escaped `BlogPosting` / `Article` JSON-LD.
- **Inquiry Pipeline & Analytics:** Currency-aware (`PKR`/`USD`) contact form persisted to PostgreSQL with optional Resend email notifications, plus Vercel Web Analytics with a cross-tab `localStorage` opt-out at `/cookie-policy#analytics-choice`.

## Quickstart

Requires **Node.js 24 LTS** (`.nvmrc`) and **npm 11+** (on Windows PowerShell, use `npm.cmd`).

```powershell
npm.cmd ci
npm.cmd run setup
npm.cmd run dev
```

Open `http://localhost:3000`. Marketing pages render without database or email credentials using the bundled fallback catalogue.

To enable PostgreSQL storage and `/studio`, set `DATABASE_URL`, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, and `SITE_URL` in `.env`, then apply migrations and provision an editor:

```powershell
npm.cmd run db:deploy
npm.cmd run studio:admin
```

## Verification & Quality Gates

```powershell
npm.cmd run format
npm.cmd run check
npm.cmd run build
npm.cmd run security:audit
```

`npm run check` runs Prettier and Prisma schema formatting checks, ESLint (`--max-warnings 0`), unit tests (`tests/*.test.ts`), `next typegen && tsc --noEmit`, `prisma validate`, and public asset hash/budget verification (`assets:check`).

## Documentation & License

- [Operations & Environment Guide](development-plans/operations.md) — environment variables, `SITE_*` configuration, Studio setup, CI, and dependency constraints
- [Editorial Studio Guide](development-plans/editorial-studio.md) — publishing lifecycle, media pipeline, and analytics privacy controls
- [Deployment Operations](development-plans/deployment.md) — Vercel & Prisma Postgres environment isolation (`sin1` / `ap-southeast-1`) and Resend notifications
- [Asset Maintenance](development-plans/assets.md) & [Implementation Closeout](development-plans/implementation-closeout.md) — asset budgets, hashes, and production verification records
- [Project Memory](development-plans/project-memory.md) — historical engineering decisions and working rules

Licensed under the [Digital Horizon Systems Proprietary License](LICENSE.md). Third-party packages, fonts, and media retain their respective licenses.
