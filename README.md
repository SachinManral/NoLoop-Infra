# NoLoop Infra — Centralized DevOps, Docker Compose & Platform Documentation

**NoLoop Infra** is the centralized DevOps, architecture, and deployment repository for the NoLoop enterprise health-insurance claim adjudication platform.

---

## 🌟 Overview & Architecture

NoLoop is a multi-tenant platform built for the Indian healthcare ecosystem, bringing together **Patient, Hospital, Insurer/TPA, and Platform Admin** onto one shared claim record governed by deterministic rules and cooperating AI agents.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│ CLIENT APPLICATIONS (Next.js 15, TypeScript, Tailwind CSS)                       │
│  ├── Admin Site      (Port 3001) -> NoLoop-AdminPanel                            │
│  ├── Hospital Desk   (Port 3002) -> NoLoop-Hospital                              │
│  ├── Insurer Portal  (Port 3003) -> NoLoop-Insurer                               │
│  └── Patient Tracker (Port 3004) -> NoLoop-Patient                               │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │ HTTPS / REST API / WSS
┌────────────────────────────────────────▼─────────────────────────────────────────┐
│ CORE BACKEND API GATEWAY (FastAPI - Port 4000) -> NoLoop-Backend                 │
│  ├── Multi-Tenant Isolation (JWT + Tenant Claims)                                │
│  ├── Rules Engine (Deterministic coverage / limit checks in 64-bit Paise)        │
│  ├── Workflow Orchestrator (State machine guards)                                │
│  └── Notification & Webhook Engine (WhatsApp status fanout)                      │
└───────────────────┬──────────────────────────────────────────┬───────────────────┘
                    │                                          │
┌───────────────────▼──────────────────────┐ ┌─────────────────▼───────────────────┐
│ AI ENGINE (FastAPI - Port 8000)          │ │ DATA LAYER (PostgreSQL & Redis)     │
│  ├── Query-Proofing & Document OCR       │ │  ├── Shared Claim Database (Postgres)│
│  ├── Fraud Severity Risk Engine          │ │  ├── Audit Log Store (Postgres)     │
│  └── RAG Engine (OpenFDA, Tavily, Groq)  │ │  └── Redis Session/Status Cache     │
└──────────────────────────────────────────┘ └─────────────────────────────────────┘
```

---

## 📦 Multi-Repository System Architecture

1. [NoLoop-Hospital](https://github.com/SachinManral/NoLoop-Hospital) — Hospital Billing Desk (Port `3002`)
2. [NoLoop-Insurer](https://github.com/SachinManral/NoLoop-Insurer) — Insurer & TPA Portal (Port `3003`)
3. [NoLoop-Patient](https://github.com/SachinManral/NoLoop-Patient) — Patient Live Tracker (Port `3004`)
4. [NoLoop-AdminPanel](https://github.com/SachinManral/NoLoop-AdminPanel) — Platform Super Admin Site (Port `3001`)
5. [NoLoop-Backend](https://github.com/SachinManral/NoLoop-Backend) — Python FastAPI Core Gateway (Port `4000`)
6. [NoLoop-AIEngine](https://github.com/SachinManral/NoLoop-AIEngine) — Python AI Intelligence & RAG Engine (Port `8000`)
7. [NoLoop-App](https://github.com/SachinManral/NoLoop-App) — Central Landing Hub & Application Launcher (Port `3000`)
8. [NoLoop-Infra](https://github.com/SachinManral/NoLoop-Infra) — **Centralized DevOps & Docker Hub**

---

## 🚀 One-Command Deployment (Docker Compose)

```bash
# Clone the infrastructure repository
git clone https://github.com/SachinManral/NoLoop-Infra.git
cd NoLoop-Infra

# Build and start all services, databases, and caching layers
docker-compose up --build
```

---

## 📚 Platform Documentation (`noloop-docs/`)

- [`PRD.md`](noloop-docs/PRD.md) — Product Requirement Document & Market Problem Statement.
- [`TRD.md`](noloop-docs/TRD.md) — Technical Requirement Document & Architecture Spec.
- [`ARCHITECTURE.md`](noloop-docs/ARCHITECTURE.md) — Layered Architecture & Component Specifications.
- [`BACKEND_SCHEMA.md`](noloop-docs/BACKEND_SCHEMA.md) — Database Entity Relationship Diagram & 64-bit Paise Spec.
- [`ROADMAP.md`](noloop-docs/ROADMAP.md) — 8-Week Agile Implementation Plan (Sprints 1–4).
