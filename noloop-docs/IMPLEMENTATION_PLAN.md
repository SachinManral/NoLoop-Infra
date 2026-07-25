# Implementation Plan & Delivery Roadmap — NoLoop

**Platform Name:** NoLoop  
**Target Delivery Window:** 8 Weeks (4 Sprints x 2 Weeks)  
**Document Version:** 1.0.0  
**Status:** Agile Plan Approved  
**Roadmap Reference:** [ROADMAP.md](file:///D:/Study%20Material/VS%20Studio/Project/noloop/noloop-docs/ROADMAP.md)

---

## 1. North Star Goal & Delivery Strategy

**North Star (End of Week 8):** A claim completes the full end-to-end journey live:
```
Hospital Submits ──► AI Proofs & Summarizes ──► Rules + Fraud Check ──► Insurer Approves ──► UPI Settles ──► Patient Tracked on WhatsApp
```
All unit, integration, and E2E test suites pass green in CI, and all tenant portals are fully containerized and deployed to cloud infrastructure.

### 1.1 Team Resource Lanes
To maximize parallel delivery without cross-team blocking, ownership is split into four dedicated lanes:
* **Lane 1 (FE A):** Hospital Site + Admin Site (`noloop-admin` & `noloop-app/hospital`).
* **Lane 2 (FE B):** Insurer/TPA Site + Patient Dashboard (`noloop-app/insurer` & `noloop-app/patient`).
* **Lane 3 (BE):** Core FastAPI/NestJS Services, Database ORMs, Workflow Orchestrator, Rules Engine, UPI Settlement, Event Bus.
* **Lane 4 (AI):** AI Pipelines, Query-Proofing Agent, Case Adjudication Agent, Fraud Detection Agent, RAG Vector Engine, WhatsApp Bot.

---

## 2. Sprint-by-Sprint Execution Plan

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          THE 8-WEEK SPRINT TIMELINE                             │
├───────────┬─────────────┬───────────────────────────────────────────────────────┤
│ Sprint 1  │ Weeks 1 - 2 │ Core Architecture, Shared Schema, Rules Engine & CI   │
├───────────┼─────────────┼───────────────────────────────────────────────────────┤
│ Sprint 2  │ Weeks 3 - 4 │ Workflow Orchestration, AI Query-Proofing & Review Queue│
├───────────┼─────────────┼───────────────────────────────────────────────────────┤
│ Sprint 3  │ Weeks 5 - 6 │ AI Adjudication, Fraud Scoring, RAG & UPI Settlement   │
├───────────┼─────────────┼───────────────────────────────────────────────────────┤
│ Sprint 4  │ Weeks 7 - 8 │ Hardening, TPA Role, E2E Pyramid, Security & Cloud CI │
└───────────┴─────────────┴───────────────────────────────────────────────────────┘
```

---

### Sprint 1 (Weeks 1–2): Core Architecture, Shared Schema, Rules Engine & CI

#### Sprint Objectives
* Establish monorepo structure and split stakeholder sites sharing a single UI component library.
* Finalize multi-tenant database migrations (PostgreSQL / Prisma / SQLAlchemy ORM).
* Build the deterministic policy rules engine (coverage, room rent caps, copay %, waiting periods).
* Establish CI/CD testing pipelines on GitHub Actions.

#### Work Story Breakdown

| Story Title | Owner | Deliverable | Test Strategy |
| :--- | :--- | :--- | :--- |
| **S1-01:** Site Architecture Split | FE A / FE B | Split `noloop-admin` (Port 3001) and `noloop-app` portals using shared UI design tokens. | Smoke render tests for all route shells |
| **S1-02:** Multi-Tenant JWT Auth | FE / BE | Stateless JWT issue/verify endpoints across all tenant roles with RBAC guards. | Auth unit tests & header injection tests |
| **S1-03:** Expanded Database Schema | BE | Apply Prisma & SQLAlchemy schema for Tenants, Users, Policies, Admissions, Claims, Events. | Migration verification & seed validation |
| **S1-04:** Demo Data Seeding | BE | Seed realistic demo hospital, insurer, policy rules, patients, and historical claims. | Seed script integrity check |
| **S1-05:** Deterministic Rules Engine| BE | Pure function evaluation of room rent caps, copay %, sum insured limits, and exclusions. | Unit tests for every policy rule edge case |
| **S1-06:** WhatsApp API Sandbox | AI | Configure Meta / Twilio WhatsApp API sandbox and verify hello world dispatch. | Webhook receipt & payload unit tests |
| **S1-07:** CI/CD Pipeline Setup | BE / AI | GitHub Actions workflow executing `jest` (FE/Node) and `pytest` (Python) on push. | Pipeline execution green check |

---

### Sprint 2 (Weeks 3–4): Workflow Orchestration, AI Query-Proofing & Review Queue

#### Sprint Objectives
* Implement the workflow state machine orchestrator for valid claim state transitions.
* Deploy the **Query-Proofing Agent** to catch documentation errors before submission.
* Build the insurer review queue with manual decision overrides.
* Wire automated WhatsApp notifications on claim state transitions.

#### Work Story Breakdown

| Story Title | Owner | Deliverable | Test Strategy |
| :--- | :--- | :--- | :--- |
| **S2-01:** Hospital Claim Submit Form| FE A / BE | Form UI capturing patient, diagnosis, procedure, and itemized bill lines. | Integration: submit persists to Postgres |
| **S2-02:** Workflow Orchestrator | BE | Claim lifecycle state machine enforcing valid transitions and state locks. | Unit tests: reject invalid transitions |
| **S2-03:** Query-Proofing AI Agent | AI | Document validation engine flagging missing fields & policy mismatches. | Agent unit tests with mock PDF fixtures |
| **S2-04:** OCR & Structured Extraction| AI | OCR pipeline extracting line items and diagnosis from uploaded bills. | Extraction accuracy benchmarks |
| **S2-05:** Insurer Review Queue UI | FE B / BE | Queue interface showing pending claims, risk status, and quick filtering. | Integration: queue queries load correctly |
| **S2-06:** Adjudicator Override Desk | FE B / BE | Decision modal with approve/deny/query actions and mandatory override rationale note. | Integration: override event logged to DB |
| **S2-07:** WhatsApp Status Hooks | AI / BE | Async event listener triggering WhatsApp text alerts on state changes. | Notification hook delivery tests |

---

### Sprint 3 (Weeks 5–6): Full Intelligence, RAG & UPI Settlement

#### Sprint Objectives
* Deploy the **Adjudication Assistant** for automated plain-English case summaries.
* Deploy the **Fraud Detection Agent** with explainable severity scoring.
* Implement RAG over 3 Knowledge Bases (Policy Docs, Clinical Benchmarks, IRDAI Rules).
* Integrate two-way WhatsApp policy Q&A bot.
* Integrate host-to-host UPI settlement payments upon claim approval.

#### Work Story Breakdown

| Story Title | Owner | Deliverable | Test Strategy |
| :--- | :--- | :--- | :--- |
| **S3-01:** Adjudication Assistant | AI | LLM pipeline producing case summaries and cited clause references. | Summary quality unit tests |
| **S3-02:** Auto-Adjudication Routing | AI / BE | Route high-confidence claims to auto-approval; send remaining to human. | Threshold & routing accuracy tests |
| **S3-03:** Fraud Detection Agent | AI | Rule & statistical anomaly engine outputting `LOW`/`MEDIUM`/`HIGH` flags. | Fraud rule suite with synthetic dataset |
| **S3-04:** RAG Engine Setup | AI | Embed policy PDFs & clinical benchmark database using vector embeddings. | RAG eval harness (`ai/scripts/eval.py`) |
| **S3-05:** Two-Way WhatsApp Q&A | AI | Interactive WhatsApp bot answering policy clause questions with citations. | Q&A evaluation tests |
| **S3-06:** Host-to-Host UPI Settlement| BE | Auto-trigger UPI payout from insurer bank account to hospital upon approval. | Sandbox UPI API integration test |
| **S3-07:** Patient Web Dashboard | FE B | Visual magic-link web timeline showing live claim progress & co-pay. | Web rendering & read-only safety test |

---

### Sprint 4 (Weeks 7–8): Hardening, TPA Role, E2E Pyramid, Security & Cloud Deployment

#### Sprint Objectives
* Add dedicated TPA role permissions and workspace filters.
* Implement Redis session caching and event bus webhooks for external hospital/insurer system sync.
* Conduct full test pyramid execution (Unit, Integration, Playwright E2E).
* Complete security, consent management, and load testing audits.
* Containerize all services with Docker and deploy to production cloud infrastructure.

#### Work Story Breakdown

| Story Title | Owner | Deliverable | Test Strategy |
| :--- | :--- | :--- | :--- |
| **S4-01:** TPA Role Triage Workspace | FE B / BE | Dedicated TPA view for multi-hospital claim management. | Role permission boundary tests |
| **S4-02:** Redis Cache & Event Bus | BE | Caching layer for hot claim status & webhook push for external HIS/EMR systems. | Cache hit/miss & event delivery tests |
| **S4-03:** Executive TAT Analytics | FE / BE | Dashboard metrics tracking average claim TAT, decision ratio, and reviewer throughput. | Analytics SQL aggregation endpoint tests |
| **S4-04:** E2E Playwright Suite | All | Complete automated browser test walking happy path: Submit ➔ Review ➔ Settle. | E2E suite green in GitHub Actions |
| **S4-05:** Security & Consent Audit | BE / AI | Security review: tenant isolation, secrets encryption, consent logging. | OWASP & privacy compliance audit |
| **S4-06:** Dockerization & Deployment | All | `Dockerfile` & `docker-compose.yml` for all services; automated cloud deployment. | Container build & health check tests |

---

## 3. Comprehensive Testing Pyramid Strategy

```
                          ▲
                         / \
                        /   \
                       / E2E \       <-- Playwright Automated User Journeys (Sprints 3-4)
                      /-------\
                     /         \
                    / Integrat. \    <-- API <-> DB <-> AI Engine Tests (Sprints 2-4)
                   /-------------\
                  /               \
                 /   Unit & AI     \ <-- Jest, Pytest & AI Eval (ai/scripts/eval.py)
                /   Accuracy Eval   \   (Continuous on every PR)
               /─────────────────────\
```

1. **Unit Tests (Jest & Pytest):** Covers pure rules engine logic, state transitions, authentication token signing, and utility formatters. Executed on every local commit and CI push.
2. **AI Engine Evaluation (`ai/scripts/eval.py`):** Runs standardized synthetic claim benchmark sets through the extraction, coverage, and adjudication pipeline to measure precision, recall, and hallucination rates.
3. **Integration Tests:** Verifies API gateway route guards, database transaction rollbacks, Redis cache sync, and async background queue job execution.
4. **End-to-End (E2E) Browser Tests (Playwright):** Simulates real user interactions: Hospital staff submits claim ➔ Insurer adjudicator receives queue item and approves claim ➔ Status updates on Patient Dashboard and WhatsApp notification fires.

---

## 4. Definition of Done (DoD)

A feature story is considered **Done** and ready for production merge only when it meets all of the following criteria:
1. **Functional Completeness:** Feature behaves exactly as specified in the PRD & TRD without unhandled edge-case exceptions.
2. **Automated Test Coverage:** Includes unit tests for core logic and an integration/E2E test if crossing service boundaries.
3. **Green CI Pipeline:** Code compiles cleanly, passes linter checks, and passes all automated tests in GitHub Actions.
4. **Peer Code Review:** Approved by at least one peer reviewer with no unaddressed security or architectural concerns.
5. **No Regressions:** Does not break existing claim state machine transitions or multi-tenant database isolation.
