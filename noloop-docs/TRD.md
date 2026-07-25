# Technical Requirement Document (TRD) — NoLoop

**Platform Name:** NoLoop  
**Document Version:** 1.0.0  
**Status:** Technical Specification  
**Architecture Reference:** [ARCHITECTURE.md](file:///D:/Study%20Material/VS%20Studio/Project/noloop/noloop-docs/ARCHITECTURE.md)

---

## 1. System Architecture Overview

NoLoop implements a multi-tenant, event-driven micro-services architecture centered on a **Single Shared Claim Record** and an immutable **State Machine Orchestrator**. 

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│ CLIENT APPLICATIONS (Next.js 14 App Router, TypeScript, Tailwind CSS)            │
│  ├── Admin Site      (Port 3001) -> noloop-admin                                 │
│  ├── App Portal      (Port 3000) -> noloop-app (Hospital, Insurer, Patient views)│
│  └── Patient Bot     (Port 3005) -> WhatsApp Business API / Webhooks             │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │ HTTPS / REST API / WSS
┌────────────────────────────────────────▼─────────────────────────────────────────┐
│ CORE BACKEND API GATEWAY (FastAPI / NestJS - Port 4000 & 8001)                   │
│  ├── Authentication & Multi-Tenant Isolation (JWT + Tenant Claims)               │
│  ├── Policy & Rules Engine (Deterministic coverage/copay/limit checks)          │
│  ├── Workflow Orchestrator (State machine guard enforcement)                     │
│  └── Notification Service (WhatsApp fanout + Webhooks)                           │
└───────────────────┬──────────────────────────────────────────┬───────────────────┘
                    │                                          │
┌───────────────────▼──────────────────────┐ ┌─────────────────▼───────────────────┐
│ AI ENGINE (FastAPI - Port 8000)          │ │ DATA LAYER (PostgreSQL & Redis)     │
│  ├── Query-Proofing & Document OCR       │ │  ├── Shared Claim Database (Postgres)│
│  ├── Case Adjudication Pipeline          │ │  ├── Audit Log Store (Postgres)     │
│  ├── Fraud Severity Risk Engine          │ │  ├── Document Blob Store (S3/Local) │
│  └── RAG Engine (Groq LLM + Vector KBs)  │ │  └── Redis Session/Status Cache     │
└──────────────────────────────────────────┘ └─────────────────────────────────────┘
```

---

## 2. Technology Stack Specification

| Component | Layer | Selection | Rationale & Capabilities |
| :--- | :--- | :--- | :--- |
| **Frontends** | User Interface | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Lucide React | High-performance SSR/SSG, shared UI component system across all tenant portals, type safety. |
| **Primary Backend** | Core API Services | Python 3.11+ (FastAPI / Uvicorn) & Node.js (NestJS / Bun) | FastAPI provides async native performance for AI workloads; NestJS offers typed Prisma integration. |
| **Database & ORM** | Data Storage | PostgreSQL 16 (Source of Truth), Prisma ORM & SQLAlchemy 2.0 | Transactional ACID safety for monetary claims, double schema mapping (TypeScript + Python ORM). |
| **Cache & Queue** | Caching & Async Jobs| Redis 7.x, Celery / BullMQ | Rapid session verification, hot claim status lookups, background queue processing for AI pipelines. |
| **AI LLM Framework** | AI Intelligence | Groq Cloud API (Llama-3.1-70B / 8B models), PyMuPDF, OCR | Ultra-fast inference latency (<500ms TTFT), structured JSON output parsing. |
| **RAG Knowledge Base** | Vector Search | FAISS / ChromaDB / PgVector | Retrieval-Augmented Generation across Policy Docs, Clinical Billing Benchmarks, IRDAI Guidelines. |
| **Patient Messaging** | Notification Rail | WhatsApp Business API (Meta API / Twilio) | Native mobile updates without forcing app installation on policyholders. |
| **Settlement Rail** | Payment Gateway | Host-to-Host UPI API (Sandbox/Production) | Instant direct payment settlement from insurer bank to hospital account upon approval. |

---

## 3. Multi-Tenancy, Authentication & RBAC

### 3.1 Multi-Tenant Isolation Model
Every database entity (`User`, `Policy`, `Patient`, `Ward`, `Bed`, `Admission`, `Claim`, `ActivityLog`) is linked to a `Tenant` entity via `hospitalTenantId` or `insurerTenantId`. Access control filters are injected automatically into database queries based on the authenticated context.

### 3.2 Authentication & JWT Payload
Authentication uses stateless JSON Web Tokens (JWT) signed with HMAC-SHA256 (`JWT_SECRET`). 

**JWT Token Payload Structure:**
```json
{
  "sub": "usr_cld1234567890",
  "email": "doctor@apollo.com",
  "role": "INSURER_ADJUDICATOR",
  "tenantId": "tnt_apollo_insurer_01",
  "tenantType": "INSURER",
  "iat": 1774450000,
  "exp": 1774536400
}
```

### 3.3 Role-Based Access Control (RBAC) Matrix

| Role | Tenant Type | Access Scope & Permissions |
| :--- | :--- | :--- |
| `PLATFORM_ADMIN` | N/A (Global) | System-wide admin. Create/manage tenants, provision users, view all audit logs, generate credentials. |
| `HOSPITAL_ADMIN` | `HOSPITAL` | Manage hospital wards, beds, hospital staff users, view all hospital claims and metrics. |
| `HOSPITAL_STAFF` | `HOSPITAL` | Create admissions, run AI query-proofing, submit cashless claims, respond to claim queries. |
| `INSURER_ADMIN` | `INSURER` | Manage insurance policies, adjudicator staff users, view insurer TAT dashboards. |
| `INSURER_ADJUDICATOR`| `INSURER` | View review queue, view AI case summaries, approve/deny/query claims, issue overrides. |
| `PATIENT` | N/A | Read-only claim timeline access via WhatsApp bot or minimal patient web view. |

---

## 4. State Machine Workflow Orchestration

Claim lifecycles follow a strict state machine pattern enforced by the `WorkflowOrchestrator`. Direct state bypasses are rejected at API boundary level.

```
                  ┌───────────────┐
                  │   SUBMITTED   │
                  └───────┬───────┘
                          │ (Query-Proofing & Document Extraction)
                          ▼
                  ┌───────────────┐
         ┌────────┤   VALIDATED   ├────────┐
         │        └───────────────┘        │ (Validation Error)
         │                                 ▼
         │                        ┌─────────────────┐
         │                        │ QUERIED / RETURN│
         │                        └────────┬────────┘
         │                                 │ (Resubmit with docs)
         │ (Rules Check Passed)            │
         ▼                                 │
  ┌───────────────┐                        │
  │ POLICY_CHECK  │◄───────────────────────┘
  └───────┬───────┘
          │ (Rules engine: coverage / limits / exclusions / co-pay)
          ▼
  ┌───────────────┐
  │  FRAUD_CHECK  │ (Fraud Detection Agent: risk score & severity rating)
  └───────┬───────┘
          │
          ▼
  ┌───────────────┐
  │ UNDER_REVIEW  │ (Adjudication Assistant summary -> Adjudicator decision)
  └───────┬───────┘
          ├─────────────────────────────────┐
          ▼                                 ▼
  ┌───────────────┐                 ┌───────────────┐
  │   APPROVED    │                 │    DENIED     │
  └───────┬───────┘                 └───────────────┘
          │ (UPI Settlement Triggered)
          ▼
  ┌───────────────┐
  │    SETTLED    │
  └───────────────┘
```

### Valid State Transitions Table

| Current State | Target Allowed State | Triggering Event / Action | Auth Role Required |
| :--- | :--- | :--- | :--- |
| `SUBMITTED` | `VALIDATED`, `QUERIED` | Pre-submission OCR & Document Validation | System / AI Engine |
| `VALIDATED` | `POLICY_CHECK` | Deterministic Rules Engine Execution | System Engine |
| `POLICY_CHECK` | `FRAUD_CHECK` | Fraud Detection Risk Evaluation | System / AI Engine |
| `FRAUD_CHECK` | `UNDER_REVIEW` | Review Queue Assignment | Workflow Engine |
| `QUERIED` | `SUBMITTED` | Hospital Uploads Missing Info / Resubmits | `HOSPITAL_STAFF` |
| `UNDER_REVIEW` | `APPROVED` | Adjudicator Approves Claim | `INSURER_ADJUDICATOR` |
| `UNDER_REVIEW` | `DENIED` | Adjudicator Rejects Claim | `INSURER_ADJUDICATOR` |
| `UNDER_REVIEW` | `QUERIED` | Adjudicator Raises Query to Hospital | `INSURER_ADJUDICATOR` |
| `APPROVED` | `SETTLED` | UPI Payment Settlement Execution | System / Payment Rail |

---

## 5. Core AI Engine Pipelines

The AI subsystem (`noloop-app/ai` & `backend-py`) runs a structured processing pipeline:

```
Unstructured Uploads (PDFs, Images, Prescriptions)
       │
       ▼
1. Document OCR & Named Entity Recognition (Extract line items, diagnosis, costs)
       │
       ▼
2. Deterministic Rules Engine (Evaluate sum insured, room rent caps, copay %, waiting periods)
       │
       ▼
3. Query-Proofing & Validation (Check missing mandatory files, ICD-10 mismatch)
       │
       ▼
4. Fraud Severity Engine (Score billing anomalies, duplicate charges, inflated items)
       │
       ▼
5. RAG Case Adjudication (Retrieve policy clauses, construct plain-English summary)
       │
       ▼
Structured Output (Verdict Recommendation, Confidence Score, Cited Clauses, Latency)
```

---

## 6. Security, Compliance & Data Governance

1. **Data Encryption:** TLS 1.3 in transit across all HTTP endpoints; AES-256 encryption for documents stored at rest.
2. **Audit Logging:** Every state transition, login event, claim submission, override, and password change creates an immutable `ActivityLog` and `ClaimEvent` record.
3. **Sensitive Healthcare Data Protection:** Compliance with Indian ABDM (Ayushman Bharat Digital Mission) / NHCX guidelines and HIPAA privacy principles. Patient phone numbers and identifiers are masked in public logs.
4. **Environment Isolation:** Separate production `.env` configuration for DB connections, JWT secrets, Groq API keys, and WhatsApp credentials.
