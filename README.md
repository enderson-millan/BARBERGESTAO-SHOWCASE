# 💈 Barbergestão — Multi-Tenant SaaS for Barbershops

> **📌 Technical case study** — architecture and engineering notes for Barbergestão, a multi-tenant SaaS for barbershops.
> **Status:** final development phase — MVP delivered (billing, notifications, staff role and E2E suite shipped); source code is private. This repository documents the architecture, decisions and testing strategy.

---

## Overview

Barbergestão lets each barbershop run its own branded workspace on a subdomain (`{slug}.barbergestao.com.br`), with **query-level data isolation per tenant**, a multi-barber calendar, a public 3-step booking flow, lead capture, subscription plans with a 14-day trial, and real-time appointment updates over Socket.IO.

| App | Responsibility | Port |
|---|---|---|
| `app/backend` | REST API — Express 5 + Drizzle ORM + Socket.IO | 8080 |
| `app/frontend` | Dashboard + public storefront — Next.js 16 (App Router) | 3000 |

---

## Core capabilities

| Area | What it does |
|---|---|
| **Multi-tenancy** | Tenant resolution by subdomain or path slug; mandatory `tenant_id` filter on every query |
| **Barbers** | CRUD with individual commission rate, avatar and active/inactive status; plan-limit enforcement |
| **Services menu** | CRUD with BRL price and duration in minutes |
| **Appointments** | Create, filter (barber, status, date), update status, delete; multi-barber calendar (grid on desktop, tabs on mobile) |
| **Real-time** | `appointment:created` / `appointment:updated` emitted to the private room `tenant:<id>` — never broadcast globally |
| **Public storefront** | 3-step mobile-first booking wizard: service → barber → time → confirmation |
| **Lead capture** | Public form per tenant with source tracking and funnel (`NEW → CONTACTED → CONVERTED → LOST`) |
| **Brand settings** | Primary color (hex), logo, WhatsApp numbers, barbershop name |
| **Plans & trial** | Basic (2 barbers) R$ 79,90/mo · Professional (5) R$ 119,90/mo · Premium (15) R$ 179/mo · 14-day PRO trial |
| **Auth & roles** | Better Auth (email/password + Google OAuth), `SUPER_ADMIN`, `TENANT_ADMIN`, read-only `STAFF` |
| **Dashboard** | KPI cards, daily revenue chart (Recharts), upcoming appointments |
| **Ops** | MercadoPago Preapproval billing, Cloudflare R2 uploads, Brevo e-mail, WhatsApp via Evolution API, Swagger/OpenAPI |

---

## Architecture

### Backend — modular hexagonal (ports & adapters)

```
src/app/modules/<module>/
├── domain/
│   ├── entities/        # pure domain entities (no DB coupling)
│   ├── repositories/    # interfaces (ports)
│   └── services/        # business rules
├── dtos/                # Zod-validated DTOs
├── factories/           # make<Module>Module() — dependency injection
└── infrastructure/
    └── repositories/    # Drizzle adapters
```

Business modules: `tenants` · `barbers` · `services` · `appointments` · `leads`.

### Tenant resolution

```
{slug}.barbergestao.com.br  (production)
localhost:3000/{slug}/...   (development)
        ↓
  middleware.ts (Next.js)
        ↓
  GET /api/tenants/:slug
        ↓
  cookie barbergestao-tenant-theme → { id, slug, name, brandColor, whatsappNumber }
        ↓
  apiClient injects X-Tenant-Id on every request
```

### Real-time gateway

`socket.io` is attached to the HTTP server and shared with Express (`app.set("socketGateway", gateway)`). Each tenant has a private room `tenant:<tenantId>`; connections without a `tenantId` query param are rejected immediately. **No event is ever emitted with `io.emit()`.**

### Frontend — feature-based App Router

```
_services/ → _hooks/ (TanStack Query) → component
tenant theme: cookie → TenantThemeProvider → CSS var --color-brand
socket client: singleton with tenantId (_lib/socket-client.ts)
```

---

## Tech stack

### Backend (`app/backend`)

| Layer | Technology |
|---|---|
| Runtime | Node.js 22 |
| Language | TypeScript 5.8 |
| Framework | Express 5.1 |
| ORM / DB | Drizzle ORM + drizzle-kit · PostgreSQL 17 |
| Validation | Zod v4 |
| Auth | Better Auth 1.4 (drizzleAdapter) + Google OAuth |
| Real-time | Socket.IO 4.8 |
| API docs | swagger-ui-express (OpenAPI) |
| Security | helmet · CORS · express-rate-limit |
| Messaging | Brevo (e-mail) · Evolution API (WhatsApp) |
| Billing | MercadoPago Preapproval (subscriptions) |
| Storage | Cloudflare R2 |
| Testing | Vitest · Supertest · fast-check (property-based) · Playwright (E2E) · testcontainers |
| Package manager | pnpm 10 |

### Frontend (`app/frontend`)

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) · React 19.1 |
| Language | TypeScript 5.8 |
| UI | shadcn/ui (Radix UI) · Tailwind CSS v4 |
| Forms | React Hook Form + Zod v4 |
| Data | TanStack Query v5 · TanStack Table v8 |
| Charts | Recharts |
| Auth | Better Auth client |
| Real-time | socket.io-client |
| Tests | Vitest + Testing Library |

---

## Multi-tenancy & isolation

Isolation is enforced at query level in Drizzle — every multi-tenant table requires `tenant_id` in `WHERE` (SELECT/UPDATE/DELETE) or on `INSERT`:

```ts
// ✅ correct — ownership filter in the same query
await db
  .select()
  .from(appointments)
  .where(and(eq(appointments.id, id), eq(appointments.tenantId, tenantId)));

// ❌ never — trusting the payload or omitting the filter
await db.select().from(appointments).where(eq(appointments.id, id));
```

Multi-tenant tables: `barbers` · `services` · `clients` · `appointments` · `memberships` · `leads`.

Additional rules:
- The `tenant_id` sent in a request payload is **never trusted** — handlers always use the tenant resolved by the middleware (`req.tenant.id`).
- UPDATE/DELETE check ownership and return `404` when the record belongs to another tenant.

---

## Testing strategy

- **Unit** — domain services and pure logic, no database.
- **Integration** — real endpoints through Supertest against an isolated PostgreSQL 17 test database.
- **Property-based (fast-check)** — invariants that must hold for any input:
  - `findAll(tenantA.id)` never returns Tenant B rows.
  - `createLead` always uses the tenant from context and ignores a forged `tenant_id`.
  - `createAppointment` always inserts with the context tenant.
  - `getEffectivePlanConfig` always returns PRO while in trial.
  - Subdomain resolution (`hostname.split('.')[0]`) is stable for valid hostnames.
- **Cross-tenant suite** — for every module: Tenant B cannot read, modify or delete Tenant A data (array empty / 404).
- **E2E (Playwright)** — booking flow and admin flows.
- **CI** — GitHub Actions with testcontainers-scoped databases.

---

## Plans, roles and billing

| Role | Access |
|---|---|
| `SUPER_ADMIN` | Manages all tenants (CRUD), cross-tenant access |
| `TENANT_ADMIN` | Full CRUD of own barbers, services, appointments and leads; brand settings |
| `STAFF` | Read-only access (provisioned by the tenant admin) |

Trial lifecycle: `TRIAL → ACTIVE` or `TRIAL_EXPIRED`; expired tenants are deactivated and their users blocked. Plan limits are enforced in the API (`403 PLAN_LIMIT_EXCEEDED`).

---

## Delivered beyond the original MVP

MercadoPago billing (Preapproval: cancel at period end, plan change, dunning, re-subscribe) · `STAFF` read-only role + provisioning · revenue/commission/occupancy reports · Cloudflare R2 uploads · Brevo transactional e-mail · WhatsApp notifications (scheduler + Evolution API) · client management · weekly/monthly calendar · flexible hours with exceptions · testcontainers CI · Playwright E2E.

**Pending / post-MVP:** custom domains per tenant (CNAME), memberships module, advanced analytics.

---

## Links

- Portfolio: https://www.endersonmillan.com/
- LinkedIn: https://www.linkedin.com/in/enderson-millan
- E-mail: millanendersondev@gmail.com

> Live demo is not public yet — Barbergestão is in final development. Reach out for a walkthrough.
