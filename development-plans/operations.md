# Operations and configuration guide

This guide contains the detailed environment, editorial, asset, formatting, dependency, and hosting runbooks moved out of the root [README](../README.md).

## Environment variables

`.env` and other local environment files are ignored by Git; `.env.example` is committed with empty credentials. Next.js loads `.env` automatically, while Prisma CLI commands load `.env` through `dotenv` in `prisma.config.ts`. Keep database configuration in `.env` or the launching shell.

| Variable                                       | Used by                                  | Purpose                                                                                               |
| ---------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`                                 | `prisma.config.ts`, `src/lib/prisma.ts`  | PostgreSQL URL for database commands, contact persistence, and `/studio`. URL-encode credentials.     |
| `DIRECT_DATABASE_URL`                          | `prisma.config.ts`                       | Optional direct PostgreSQL connection for CLI migrations (`npm run db:deploy`).                       |
| `BETTER_AUTH_URL`                              | `src/lib/auth.ts`, `studio-origin.ts`    | Exact application origin (`http://localhost:3000` locally, HTTPS in production).                      |
| `BETTER_AUTH_SECRET`                           | `src/lib/auth.ts`                        | Random private secret of at least 32 characters for Studio sessions.                                  |
| `SITE_URL`                                     | `src/lib/editorial/seo.ts`, `sitemap.ts` | Public canonical origin for SEO metadata, JSON-LD, Open Graph, and `/sitemap.xml`.                    |
| `STUDIO_ADMIN_EMAIL` / `STUDIO_ADMIN_PASSWORD` | `scripts/studio-admin.ts`                | Bootstrap/reset inputs only; clear after running `npm run studio:admin`.                              |
| `RESEND_API_KEY`                               | `src/lib/contact-notification.ts`        | Optional sending-only Resend API key. Empty skips notifications without blocking inquiry persistence. |
| `CONTACT_EMAIL_FROM`                           | Contact API                              | Verified sender, or `onboarding@resend.dev` (restricted to the Resend account email).                 |
| `CONTACT_EMAIL_TO`                             | Contact API                              | Notification recipient.                                                                               |
| `DEBUG_ERRORS`                                 | Contact API                              | Enables Prisma error codes in error responses; keep `false` in production.                            |
| `NODE_ENV`                                     | Next.js, `server.mjs`                    | Managed by `dev`, `build`, and `start`; do not set in `.env`.                                         |
| `PORT`                                         | Next.js CLI, `server.mjs`                | Optional listen port (default `3000`).                                                                |

No `NEXT_PUBLIC_*` or `import.meta.env` variables are used; database and email credentials remain strictly on the server. When `DATABASE_URL` is empty, valid contact submissions return HTTP `503` and invalid payloads return HTTP `400`.

### Public contact details and outbound links

Public destination and contact fields are whitelisted in `src/lib/site-config.ts` and configured via `SITE_*` variables in `.env.example`:

| Settings                                                  | Behavior                                                                                                            |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `SITE_PHONE`                                              | Display phone number; spaces and punctuation are normalized for the `tel:` link.                                    |
| `SITE_WHATSAPP_NUMBER`                                    | International number with country code; builds the WhatsApp link independently of `SITE_PHONE`.                     |
| `SITE_PUBLIC_EMAIL`                                       | Public email address and `mailto:` link; independent of private notification recipients.                            |
| `SITE_CONSULTATION_URL`                                   | Local route or HTTP(S) booking destination; defaults to `/contact`. The header link permanently opens `/contact`.   |
| `SITE_SOCIAL_*_URL`                                       | Facebook, Instagram, and LinkedIn profile URLs in the footer. Blank/invalid values fall back to platform homepages. |
| `SITE_PARTNER_*`, `SITE_PROJECT_*`                        | Technology partner and portfolio website destinations.                                                              |
| `SITE_ADDRESS`, `SITE_OFFICE_HOURS`, `SITE_MAP_EMBED_URL` | Settings for retained optional contact/map components.                                                              |

Restart development or rebuild production after changing `SITE_*` settings so statically generated pages pick up updates.

### Policy dates

Each legal page reads independent ISO `YYYY-MM-DD` dates (`SITE_TERMS_EFFECTIVE_DATE`, `SITE_TERMS_LAST_REVIEWED_DATE`, `SITE_PRIVACY_EFFECTIVE_DATE`, `SITE_PRIVACY_LAST_REVIEWED_DATE`, `SITE_COOKIES_EFFECTIVE_DATE`, `SITE_COOKIES_LAST_REVIEWED_DATE`). Invalid or missing values fall back deterministically to `2026-10-23`, formatted in UTC.

## Editorial studio operations

1. Run `npm run db:deploy` to apply PostgreSQL migrations.
2. Provision a private editor account (`14–128` character password; public signup is disabled):

   ```powershell
   npm.cmd run studio:admin
   ```

   Clear `STUDIO_ADMIN_EMAIL` and `STUDIO_ADMIN_PASSWORD` afterward. To rotate a password and revoke all existing sessions, run `npm.cmd run studio:admin -- --reset-password`.

3. Optionally import the bundled catalogue (`31` blog entries and `6` case studies):
   - `npm.cmd run studio:import` imports entries as private drafts.
   - `npm.cmd run studio:import -- --publish-current` publishes the existing bundled public catalogue once for a fresh database, preserving dates and `noindex` flags without modifying existing database rows.
4. Once `DATABASE_URL` is configured, public catalogues, detail routes, and `/sitemap.xml` treat PostgreSQL as authoritative (without falling back to bundled JSON).

See [editorial-studio.md](editorial-studio.md) and [publication-dates-and-ci.md](publication-dates-and-ci.md) for revision history, cover uploads, SEO metadata, and date semantics.

## Contact budget & notifications

- **Budget:** The contact form formats optional numeric amounts in `PKR` or `USD` with live thousands grouping and up to two decimal places, storing canonical strings such as `PKR 10,000` or `USD 1,500.50` in `contact.budget`.
- **Notifications:** `src/lib/contact-notification.ts` escapes submitted HTML, attaches plain text, and sends via Resend using environment-scoped idempotency keys (`production` vs `preview`) after inquiry persistence succeeds. Email failures are logged generically without submission contents and do not fail the HTTP response.

## Brand assets, formatting & CI

- **Brand assets:** Vector masters and raster exports live in `public/branding/`. Run `npm run assets:brand` after editing SVG masters to regenerate PNG/JPG variants, favicons, touch icons, and manifest hashes. See [assets.md](assets.md) for size budgets (`5 MiB` per file, `20 MiB` total) and encoding rules.
- **Formatting:**
  - `npm run format` runs `prettier --write .` and `prisma format`.
  - `npm run format:check` runs `prettier --check .` and verifies `prisma/schema.prisma` formatting read-only on a temporary copy.
  - `public/`, `src/generated/`, `.next/`, `.local/`, `package-lock.json`, and `AGENTS.md` are excluded via `.prettierignore`.
- **Checks & CI:** `npm run check` runs formatting checks, ESLint (`--max-warnings 0`), unit tests (`tests/*.test.ts`), `next typegen && tsc --noEmit`, `prisma validate`, and `assets:check`. GitHub Actions runs quality/build matrices on Linux and Windows, disposable PostgreSQL 18 integration (`db:deploy`, `db:drift`, `db:check`, `studio:check`), `npm run security:audit`, full-history Gitleaks, Actionlint, and CodeQL.
- **Dependency constraints:**
  - Prisma ORM, CLI, and `@prisma/adapter-pg` stay aligned on the `7.10.x` stable line (`better-auth` declares `prisma ^5 || ^6 || ^7`, and `@prisma/client` / `@prisma/adapter-pg` have no `8.x` release yet; Dependabot ignores `prisma` major bumps). Targeted overrides pin `@prisma/config`'s `effect` to `3.22.6` (`GHSA-7589-6fvf-x4pw`) and `prisma`'s `mysql2` to `3.27.0` (`GHSA-f763-mv98-7rv9`). Unused optional peer `@react-email/render` was removed to drop the vulnerable `domutils` / `htmlparser2` / `html-to-text` chain.
  - TypeScript stays on `6.0.x` (`<6.1.0`) and ESLint stays on `9.x` while `eslint-config-next` plugins declare those peer bounds.
  - `@types/node` tracks the Node `24.x` LTS line matching `.nvmrc`.

## Hosted environments

- **Production:** `https://digitalhorizonsystems.vercel.app` (Vercel `sin1` region, `dhs-production` Prisma Postgres in `ap-southeast-1`).
- **Preview & Local Dev:** Separate `dhs-preview` database, distinct `BETTER_AUTH_SECRET`, and separate Resend sending-only key. Vercel runs `npm run db:deploy && npm run build` via `vercel.json`.
- For isolated local verification only, set `DATABASE_TEST_ALLOW_WRITE=true` and run `npm run db:deploy`, `npm run db:drift`, `npm run db:check`, and `npm run studio:check` against a non-production database.
