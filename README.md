# NoLoop Infra — Monorepo DevOps, Docker Compose & Platform Docs

**NoLoop** is a multi-tenant platform for cashless health-insurance claim adjudication in India — bringing **Patient, Hospital, Insurer/TPA, and Platform Admin** onto one shared claim record governed by deterministic rules and cooperating AI agents.

---

## 🏗️ Monorepo Structure

```
Noloop-AI/                          ← Root (this repo)
│
├── noloop-app/           :3000     Landing hub & sign-up (Built)
├── noloop-admin/         :3001     Platform ops & administration (Built scaffold)
├── noloop-hospital/      :3002     Hospital billing desk (Scaffold → MVP)
├── noloop-insurer/       :3003     Insurer + TPA review portal (Scaffold → MVP)
├── noloop-patient/       :3004     Patient claim tracker web view (Scaffold)
├── noloop-whatsapp/      :5000     WhatsApp bot — status + policy Q&A (Scaffold)
│
├── noloop-ui/                      @noloop/ui shared component library
│
├── backend-py/           :4000     FastAPI core backend
├── ai-engine/            :8000     FastAPI AI adjudication & RAG engine
│
├── noloop-docs/                    Architecture, PRD, TRD, roadmap
├── hellobot_ss.webflow.io/         HelloBot design-system reference (static export, not deployed)
├── docker-compose.yml              One-command local stack
└── .env.example                    All env vars with defaults
```

> **Shared component library** — every site consumes `@noloop/ui` via
> `"file:../noloop-ui"` + Next `transpilePackages`. One `Logo`, `PortalShell`,
> badge set, and API client for all portals; no npm publish step needed.

---

## 🌐 Products

| Product | Dir | Port | Who | Status |
|---------|-----|------|-----|--------|
| Landing site | `noloop-app/` | 3000 | Public | ✅ Built |
| Admin site | `noloop-admin/` | 3001 | Platform ops | ✅ Built (Platform management & shell navigation) |
| Hospital site | `noloop-hospital/` | 3002 | Billing desk | ✅ Built (Bed management, Claims, Staff onboarding, Header & Footer) |
| Insurer site | `noloop-insurer/` | 3003 | Reviewing doctors + TPA | 🔨 Scaffold → MVP |
| Patient dashboard | `noloop-patient/` | 3004 | Policyholders | 📋 Scaffold |
| WhatsApp bot | `noloop-whatsapp/` | 5000 | Policyholders | 🔨 Scaffold |
| Shared UI library | `noloop-ui/` | — | All sites | ✅ Built (`PortalShell` header, modals, shared UI primitives) |
| Backend API | `backend-py/` | 4000 | Internal | ✅ Present |
| AI Engine | `ai-engine/` | 8000 | Internal | ✅ Present |

> **TPA is a role inside the insurer site** for now, not a separate product.
> It graduates to its own site only if workflow genuinely demands separation.

---

## 🏛️ Architecture

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ CLIENT APPLICATIONS  (Next.js 15 · TypeScript · Tailwind CSS v4)             │
│  ├── Landing      :3000  noloop-app/                                         │
│  ├── Admin        :3001  noloop-admin/      ← PLATFORM_ADMIN role            │
│  ├── Hospital     :3002  noloop-hospital/   ← HOSPITAL_ADMIN / STAFF         │
│  ├── Insurer/TPA  :3003  noloop-insurer/    ← INSURER_* / TPA_* roles        │
│  └── Patient      :3004  noloop-patient/    ← public claim tracker           │
│      └── all sites share @noloop/ui (noloop-ui/) components + API client     │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │ HTTPS / REST / WebSocket
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ CORE BACKEND  (FastAPI :4000 — backend-py/)                                  │
│  ├── Multi-Tenant JWT isolation                                              │
│  ├── Rules Engine  (deterministic coverage checks · 64-bit Paise)           │
│  ├── Workflow Orchestrator  (state machine guards)                           │
│  └── Notification & Webhook Engine  (WhatsApp status fanout)                │
└──────────────┬─────────────────────┬─────────────────────┬───────────────────┘
               │                     │                     │
┌──────────────▼──────────────┐ ┌───▼──────────────────┐ ┌▼──────────────────────┐
│ AI ENGINE (:8000 ai-engine/)│ │ DATA LAYER           │ │ WHATSAPP BOT (:5000)  │
│  ├── OCR & Query-proofing   │ │  ├── PostgreSQL      │ │ noloop-whatsapp/      │
│  ├── Fraud Severity Engine  │ │  ├── Audit Log       │ │  ├── Meta webhook in  │
│  └── RAG (OpenFDA, Tavily)  │ │  └── Redis           │ │  └── status + Q&A out │
└─────────────────────────────┘ └──────────────────────┘ └───────────────────────┘
```

---

## 🚀 One-Command Local Stack

```bash
# 1. Copy & fill in secrets
cp .env.example .env

# 2. Boot everything
docker compose up --build

# OR for local dev (each site in a separate terminal)
cd noloop-app      && npm run dev   # :3000
cd noloop-admin    && npm run dev   # :3001
cd noloop-hospital && npm run dev   # :3002
cd noloop-insurer  && npm run dev   # :3003
cd noloop-patient  && npm run dev   # :3004
cd backend-py      && uvicorn main:app --reload --port 4000
cd ai-engine       && uvicorn main:app --reload --port 8000
cd noloop-whatsapp && uvicorn app.main:app --reload --port 5000
```

> `noloop-ui/` needs no dev server — sites consume its raw TSX directly via
> `transpilePackages`. Edits to shared components hot-reload in every site.

---

## 🔑 Auth Flow

All portals use the **same shared JWT** issued by `backend-py`:

1. User lands on `noloop-app` (port 3000) → logs in → receives JWT with `role` claim
2. JWT stored in `localStorage` → user is redirected to their subdomain
3. Each subdomain's `PortalShell` reads the JWT and verifies the role on every page load
4. Wrong role → redirect to own `/login` (not back to the landing hub)

**Role → Portal mapping:**

| Role | Allowed Portal |
|------|---------------|
| `PLATFORM_ADMIN` / `SYSTEM_ADMIN` | Admin `:3001` |
| `HOSPITAL_ADMIN` / `HOSPITAL_STAFF` | Hospital `:3002` |
| `INSURER_ADMIN` / `INSURER_ADJUDICATOR` | Insurer `:3003` |
| `TPA_ADMIN` / `TPA_REVIEWER` | Insurer `:3003` (TPA role view) |
| `PATIENT` | Patient tracker `:3004` |

---

## 📚 Platform Documentation (`noloop-docs/`)

| File | Contents |
|------|----------|
| [`PRD.md`](noloop-docs/PRD.md) | Product Requirement Document & Market Problem |
| [`TRD.md`](noloop-docs/TRD.md) | Technical Requirement Document & Architecture |
| [`ARCHITECTURE.md`](noloop-docs/ARCHITECTURE.md) | Layered Architecture & Component Spec |
| [`BACKEND_SCHEMA.md`](noloop-docs/BACKEND_SCHEMA.md) | DB ERD & 64-bit Paise Spec |
| [`APP_FLOW.md`](noloop-docs/APP_FLOW.md) | End-to-end user flows |
| [`ROADMAP.md`](noloop-docs/ROADMAP.md) | 8-Week Agile Sprints |
| [`UI_UX.md`](noloop-docs/UI_UX.md) | Design System Reference |

> `hellobot_ss.webflow.io/` at the repo root is the raw Webflow export kept as a
> **design reference only** — it is not deployed and not part of the product lineup.

---

## 🛠️ Recent Workspace Updates & Improvements

- **Hospital Portal (`noloop-hospital`)**:
  - **Modal Staff Onboarding**: Interactive staff provisioning modal dialog with validation for Name, Email, and Access Level.
  - **User Directory & Initials Avatars**: Added circular initials avatars (`CH`, `VS`), role tags, and live local state updating when adding staff.
  - **Search Bar Layout**: Compact responsive search controls (`w-72` and `w-80`) across Team and Claims tables.
  - **Full-Width Portal Footer**: Clean, full-width footer integrated into `PortalShell` without unnecessary status indicators.
- **Shared Component Library (`@noloop/ui`)**:
  - **Unified Header Navigation**: Updated `PortalShell` header height to `h-16` with glassmorphism backdrop, matching the layout of `noloop-admin` with user profile trigger buttons and popover menus (`Hospital Profile`, `Settings`, `Security & Privacy`, `Sign Out`).
  - **Custom Footer Integration**: Added optional `footer?: React.ReactNode` prop to `PortalShell` for rendering portal-specific full-width footers outside the main container.
- **Monorepo Build Configuration**:
  - Configured `outputFileTracingRoot` in `noloop-hospital/next.config.mjs` to ensure clean Next.js 15 bundle tracing across the monorepo root.
