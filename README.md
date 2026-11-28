# Exhibition Visitor-Scanning & Management Platform

An offline-first platform that lets exhibitors at an event capture visitor details simply by scanning badge QR codes (or entering a 6-digit short code). QR codes and print-ready PDF badges are generated automatically in the Admin Panel, and any organization can reskin both apps live by uploading its logo—the brand color palette is extracted automatically and applied with no redeploy required.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [Testing the App](#testing-the-app)
- [Deployment](#deployment)
- [Documentation](#documentation)

---

## Features

**Exhibitor PWA** (mobile-first, installable, offline-first)
- Camera QR scanning with an iOS-safe fallback decoder (native `BarcodeDetector` isn't reliable on Safari/WebKit, so a JS/WASM decoder is always kept live).
- Manual 6-digit short-code lookup as a fallback for damaged or unscannable badges.
- Scan-first architecture: every scan is written to an on-device outbox (IndexedDB) immediately, even before login or with no network connection.
- Automatic background sync once the exhibitor is authenticated and online, with idempotent server-side upserts so retries or duplicates never double-count.
- Pre-login scan preservation: signing in flushes the entire local outbox to the server in one go—nothing scanned before login is lost.
- Cached visitor lookups (IndexedDB) so previously scanned visitors open instantly, online or offline.
- Personal "scanned visitors" list with search, details view, and delete (with undo toast), plus CSV/PDF export of your own leads.
- Signup/login, profile page, light/dark theme toggle, bilingual UI (English & Persian/Farsi with RTL support), and a live sync-status indicator (`saved offline` / `syncing…` / `synced`).

**Admin Panel**
- Visitor management: manual add, full CRUD, and bulk import from CSV/XLSX with per-row validation and partial-success commit (valid rows commit while invalid rows are reported for correction).
- Guest badge generation: bulk-create any number of blank "guest" visitor rows with QR codes and 6-digit short codes pre-assigned, with details filled in later.
- Automatic QR token + 6-digit short code generation on every visitor-creating path—never a manual step.
- Print-ready PDF badge export (`@react-pdf/renderer`) with separate templates for invited vs. guest visitors, laid out multiple-per-page with cut guides and full Persian/Farsi typography support.
- Live event branding: upload a logo and the app automatically extracts a brand color palette (`node-vibrant`) and applies it across both apps via CSS custom properties—no redeploy needed to rebrand for a new event. Colors can also be overridden manually.
- Exhibitor account management (create, soft-deactivate to preserve analytics, and instantly revoke active sessions).
- Multi-admin support with independent accounts and bilingual UI (English & Persian/Farsi).
- Dashboard with summary metrics, an exhibitor leaderboard by scan count, and a searchable visitors table (Recharts + TanStack Table).
- CSV/XLSX/JSON data export for visitors, exhibitors, and visits.

**Platform-wide & Security**
- Two fully isolated auth realms (`admins` vs. `exhibitors`)—separate tables, session secrets, cookies, and TTLs.
- Argon2id password hashing everywhere; JWT session cookies (`HttpOnly`, `Secure`, `SameSite=Lax`).
- Defense-in-depth auth: `proxy.ts` provides UX redirects, while every Server Action and Route Handler independently verifies auth and `Origin` headers on state-changing requests.
- Atomic PostgreSQL-backed rate limiting on auth routes and the public visitor-lookup endpoint.
- Hardened containers and probes: read-only root filesystems, dropped Linux capabilities, `/api/health/live` and `/api/health/ready` health checks, plus Caddy handling automatic TLS, request size limits, and admin IP allowlisting (`ADMIN_ALLOWED_CIDRS`) in production.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Monorepo & Tooling | Turborepo, pnpm, TypeScript 5.9, Biome, Vitest |
| Frontend & PWA | Next.js 16 (App Router, Turbopack), React 19, Tailwind CSS v4, Serwist (`@serwist/turbopack`), `idb` |
| Database & Validation | PostgreSQL 18, Drizzle ORM, Zod v4 |
| Auth & Security | Argon2id (`@node-rs/argon2`), `jose` (JWT), Caddy 2 |
| QR, Media & Exports | `qr-scanner`, `jsqr`, `qrcode`, `@react-pdf/renderer`, `node-vibrant`, `sharp`, `papaparse`, `xlsx`, Recharts, TanStack Table |

---

## Architecture

A Turborepo monorepo with two Next.js 16 (App Router) apps sharing one PostgreSQL database through Drizzle ORM.

```text
apps/
  exhibitor/    Mobile-first PWA for exhibitors — badge scanning, offline outbox, scanned leads
  admin/        Admin dashboard — visitors, exhibitors, badges, branding, imports/exports
packages/
  db/           Drizzle schema, queries, migrations, seed/provisioning scripts, atomic rate limiting
  shared/       Zod schemas, Argon2id password hashing, JWT session handling
deploy/
  Caddyfile     Production reverse proxy: automatic TLS, compression, admin IP allowlist
docs/           Deployment, security, and mobile-testing runbooks (see Documentation below)
```

Key architectural invariants:

- **App Router only** — no `pages/`, no `getServerSideProps`. Route guarding lives in `proxy.ts` as a UX redirect layer; every Server Action and Route Handler re-checks auth independently.
- **Isolated auth realms** — `admins` and `exhibitors` live in separate tables with separate session secrets, cookies, and TTLs.
- **UUIDv7 primary keys** — visitor QR tokens are separate, high-entropy identifiers completely decoupled from database row IDs.
- **Offline-first** — the exhibitor PWA writes scans to IndexedDB immediately and syncs idempotently when authenticated and online.

---

## Prerequisites

- Node.js `>=22`
- pnpm `11.18.0` (`corepack enable && corepack prepare pnpm@11.18.0 --activate`)
- Docker & Docker Compose (for local PostgreSQL or containerized runs)

---

## Getting Started

```bash
git clone https://github.com/TitapTheBuilder/bye-event.git
cd bye-event
pnpm install
```

Create a `.env` file at the repo root from [.env.development.example](.env.development.example), then copy it into each app:

```bash
cp .env.development.example .env
cp .env apps/admin/.env
cp .env apps/exhibitor/.env
```

Start PostgreSQL (mapped to `127.0.0.1:5433` locally) and apply migrations:

```bash
docker compose -f compose.dev.yml up -d postgres
pnpm db:migrate
```

Seed an initial admin account and (optionally) an exhibitor account:

```bash
ADMIN_NAME="System Admin" ADMIN_EMAIL="admin@example.com" ADMIN_PASSWORD="Password123!" \
  pnpm --filter @repo/db seed

EXHIBITOR_FIRST_NAME="Jane" EXHIBITOR_LAST_NAME="Doe" EXHIBITOR_USERNAME="janedoe" \
  EXHIBITOR_PHONE="09120000000" EXHIBITOR_PASSWORD="Password123!" \
  pnpm --filter @repo/db create-exhibitor
```

Run both apps in development mode:

```bash
pnpm dev
```

- **Exhibitor PWA:** [http://localhost:3000](http://localhost:3000)
- **Admin Portal:** [http://localhost:3001](http://localhost:3001)

> **Alternative (full local Docker stack):** You can also run Postgres, migrations, and both apps in containers locally with `docker compose -f compose.dev.yml up --build` (development credentials only—never use `compose.dev.yml` in production).

---

## Environment Variables

Templates are provided in [.env.development.example](.env.development.example) and [.env.production.example](.env.production.example) (plus per-app examples in `apps/*/.env.example`).

| Variable | Scope | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Apps (dev) | PostgreSQL connection URL |
| `EXHIBITOR_DATABASE_URL` / `ADMIN_DATABASE_URL` / `MIGRATION_DATABASE_URL` | Production | Least-privilege PostgreSQL URLs per service (`sslmode=verify-full` recommended) |
| `ADMIN_SESSION_SECRET` / `EXHIBITOR_SESSION_SECRET` | Both | Independent random secrets (≥32 chars; validated at startup in production) |
| `ADMIN_PUBLIC_ORIGIN` / `EXHIBITOR_PUBLIC_ORIGIN` | Both | Canonical origin for CSRF/origin checks (must be `https://` in production) |
| `TRUST_PROXY` | Both | Set to `1` behind a reverse proxy (Caddy), `0` in direct local dev |
| `ALLOW_INSECURE_DATABASE` | Both | Set to `1` for local non-TLS Postgres, `0` in production |
| `UPLOADS_DIR` | Apps | Shared directory/volume for uploaded event logos |
| `EXHIBITOR_DOMAIN` / `ADMIN_DOMAIN` / `ACME_EMAIL` / `ADMIN_ALLOWED_CIDRS` | Production Caddy | Public domains, Let's Encrypt contact email, and allowed IP CIDRs for Admin access |

---

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Run all apps in development mode |
| `pnpm build` | Build production bundles |
| `pnpm start` | Run production bundles |
| `pnpm lint` | Lint with Biome |
| `pnpm typecheck` | Type-check the whole monorepo |
| `pnpm test` | Run all Vitest test suites |
| `pnpm format` | Format with Biome |
| `pnpm db:generate` | Generate a Drizzle migration from schema changes |
| `pnpm db:migrate` | Apply database migrations |
| `pnpm db:studio` | Open Drizzle Studio |
| `pnpm --filter @repo/db seed` | Bootstrap the initial admin account |
| `pnpm --filter @repo/db create-exhibitor` | Provision an exhibitor account via CLI |
| `pnpm --filter @repo/exhibitor dev:mobile` | Run the Exhibitor PWA over HTTPS for phone camera testing |

---

## Testing the App

- **Automated checks:** Run `pnpm lint && pnpm typecheck && pnpm test && pnpm build` (same pipeline as [.github/workflows/ci.yml](.github/workflows/ci.yml)).
- **Camera QR scanning on a phone:** Mobile browsers require HTTPS for camera access and service workers on LAN IPs. Follow [docs/mobile-testing.md](docs/mobile-testing.md) to generate a local `mkcert` certificate in `apps/exhibitor/.certs/` and run `pnpm --filter @repo/exhibitor dev:mobile`.
- **Offline sync:** Open `/scan`, switch DevTools Network to **Offline**, save a scan, verify it appears in IndexedDB (`visitOutbox`), then go back online and watch it flush via `/api/visits/sync`.

---

## Deployment

Production runs both apps as hardened standalone Next.js containers behind Caddy (automatic TLS, compression, request size limits, and IP allowlisting for the Admin Panel):

```bash
# 1. Create and fill .env.production from .env.production.example (or inject via a secret manager)
cp .env.production.example .env.production

# 2. Run database migrations, then start the stack
docker compose -f compose.production.yml --env-file .env.production run --rm migrate
docker compose -f compose.production.yml --env-file .env.production up -d
```

Before exposing a production deployment to the internet, review the operational and security checklists linked below.

---

## Documentation

- [Production Deployment & Operational Runbook](docs/production-deployment.md)
- [Production Security Checklist](docs/production-security-checklist.md)
- [Production Readiness Handoff](docs/PRODUCTION-READINESS-HANDOFF.md)
- [Mobile Testing Guide](docs/mobile-testing.md)
