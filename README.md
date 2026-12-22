# tramea-backend

Backend, database, background worker, and **Miterline** dropshipping engine packages extracted from the [tramea-clothings](https://github.com/elishaadamu/tramea-clothings) monorepo.

> **Status Notice:** Supplier fulfillment and payment gateways operate strictly in **DEMO / SANDBOX** mode. Live payments (`ENABLE_LIVE_PAYMENTS=false`) and live supplier purchases (`ENABLE_LIVE_SUPPLIER_ORDERS=false`) are disabled by default. `packages/supplier-aliexpress` is a typed placeholder awaiting official `open.aliexpress.com` credentials and `AE-Dropshipper` permission approval.

---

## Contents

```text
apps/
  worker/                # Standalone BullMQ / Redis background worker (8 queues) + Dockerfile
packages/
  database/              # Prisma 7 PostgreSQL schema, 0001_init migration, idempotent seed, PGlite local server
  shared/                # BigInt minor-unit money math, order/supplier state machines, RBAC matrix, logger, errors
  validation/            # Shared Zod schemas
  supplier-core/         # Miterline SupplierProvider interface, registry, pricing engine, AES-256-GCM vault
  supplier-mock/         # Explicit DEMO mock supplier provider (32 demo products)
  supplier-aliexpress/   # Typed AliExpress Open Platform placeholder & HMAC signer
  payments/              # Paystack / Flutterwave / Demo Sandbox adapters & webhook signature verification
  notifications/         # Branded solid-colour HTML email templates & console sandbox adapter
api-reference/
  api/                   # Snapshot of Next.js App Router API routes, webhooks & Better Auth handler
  lib/                   # Snapshot of server-side auth, cart, order, audit & job-dispatcher helpers
tests/
  unit/                  # Vitest unit & PGlite PostgreSQL schema integration tests
```

> `api-reference/` is a read-only reference snapshot of the web app's HTTP layer from `tramea-clothings` (not part of the npm workspace build here).

---

## Quick Start

> On Windows PowerShell where script execution is restricted, use `npm.cmd` / `npx.cmd`.

1. **Install dependencies**
   ```bash
   npm install
   ```
2. **Configure environment**
   Copy `.env.example` to `.env` and set strong random values for `BETTER_AUTH_SECRET`, `ENCRYPTION_KEY` (64 hex chars), and `WEBHOOK_SECRET`.
3. **Start PostgreSQL**
   - **Docker (recommended for prod parity):** `docker compose up -d postgres redis`, then `npm run db:migrate`.
   - **No Docker (built-in PGlite Postgres):** `npm run db:local` (listens on `127.0.0.1:5432` and auto-applies `0001_init/migration.sql`).
4. **Generate Prisma client & seed (idempotent)**
   ```bash
   npm run db:generate
   npm run db:seed
   ```
5. **Run BullMQ worker (requires Redis)**
   ```bash
   REDIS_URL=redis://localhost:6379 QUEUE_MODE=bullmq npm run worker:dev
   ```
6. **Typecheck & test**
   ```bash
   npm run typecheck
   npm run test
   ```

---

## Documentation

- [ARCHITECTURE.md](./ARCHITECTURE.md) — Modular architecture, security model, queues, and AliExpress integration boundaries.
- [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) — Normalized PostgreSQL schema, `DECIMAL(12,2)` monetary conventions, and state machine rules.
