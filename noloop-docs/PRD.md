# Product Requirement Document (PRD) — NoLoop

**Platform Name:** NoLoop  
**Tagline:** One shared record. One fast decision. No loop.  
**Document Version:** 1.0.0  
**Status:** Approved for Implementation  
**Target Delivery Timeline:** 8 Weeks (4 Sprints)

---

## 1. Executive Summary & Mission

**NoLoop** is an enterprise multi-agent AI platform for health-insurance claim processing in India. It creates a single, real-time shared platform connecting the four core stakeholders in the healthcare ecosystem: **Patient, Hospital, Third Party Administrator (TPA), and Health Insurer**. 

By establishing a unified, multi-tenant source of truth governed by deterministic rules and cooperating AI agents, NoLoop eliminates "The Loop" — the iterative, delay-ridden back-and-forth communication of claims and queries between hospitals and insurers that causes cashless claim approvals to drag on for days instead of minutes.

---

## 2. Problem Statement & Market Scale

### 2.1 The Problem — "The Loop"
When an insured patient is admitted to a hospital, requesting a cashless claim initiates a fragmented paper/digital chain:
```
Patient Admitted ──► Hospital ──► TPA ──► Insurer ──► Query Back ──► Hospital ──► Insurer ──► Settle/Refund
```

Three core structural issues plague this workflow:
1. **Redundant & Missing Documentation:** Documents are requested repeatedly due to initial validation failures or missing information at submission time.
2. **Data Asymmetry & Information Silos:** Hospitals, TPAs, and Insurers maintain separate databases, leading to mismatched status views, uncoordinated reviews, and lost documentation.
3. **Out-of-Pocket Patient Burden:** Delays in cashless pre-authorization or final discharge settlement force patients to pay out-of-pocket cash to be discharged, suffering long refund turnaround times (weeks/months). This also clogs hospital bed inventory.

### 2.2 Market Context & Industry Impact (India Market)
* **High Claim Denial Rate:** 11%–12.5% of health claims are denied, frequently without transparent explanations provided to policyholders.
* **Dominance of Cashless Claims:** Over 58% of health insurance claims are cashless, representing the primary mode of medical billing.
* **Turnaround Time (TAT) Variance:** A clean cashless claim requires 2–3 hours, while problematic query cycles take days.
* **Manual Bottleneck:** Human claim adjudicators handle 50–80 claims per day manually through legacy PDF portals and manual data entry.
* **Fraud & Financial Leakage:** ~15% of total claims involve fraudulent or inflated billing, costing insurers ₹8,000–₹10,000 Crore annually.
* **Regulatory Oversight:** Regulatory bodies (IRDAI) have increased compliance penalties (e.g., ₹1 Cr fine levied on insurers for processing delays and transparency failures), demanding strict TAT compliance.

---

## 3. Product Vision & Multi-Tenant Architecture

NoLoop delivers a multi-tenant platform where every stakeholder interacts through a tailored interface backed by one shared claim lifecycle state machine.

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                STAKEHOLDER CLIENTS                              │
├───────────────────┬───────────────────┬───────────────────┬─────────────────────┤
│   Hospital Desk   │   Insurer / TPA   │   Platform Admin  │ Patient WhatsApp    │
│   (noloop-app)    │   (noloop-app)    │  (noloop-admin)   │ Bot & Web Dashboard │
└─────────┬─────────┴─────────┬─────────┴─────────┬─────────┴──────────┬──────────┘
          │                   │                   │                    │
┌─────────▼───────────────────▼───────────────────▼────────────────────▼──────────┐
│                             CORE SERVICES & API GATEWAY                         │
│             Auth/RBAC · Multi-Tenancy · Policy Engine · Claim Service           │
└────────────────────────────────────────┬────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼────────────────────────────────────────┐
│                               WORKFLOW ORCHESTRATOR                             │
│                      Single Shared Claim Lifecycle State Machine                │
└────────────────────────────────────────┬────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼────────────────────────────────────────┘
│                           SHARED CLAIM RECORD (PostgreSQL)                      │
│            Single Source of Truth: Documents, Rules, Decisions & Audit Event Log│
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Target Audience & User Personas

| Persona | Role | Key Needs & Pain Points | Primary Interface |
| :--- | :--- | :--- | :--- |
| **Hospital Billing Officer** | Hospital Staff | Fast pre-auth submission, pre-submission query checking, instant bed turnover, clear co-pay breakdown. | Hospital Web Portal |
| **Reviewing Doctor / Medical Officer** | Insurer / TPA Adjudicator | Concise medical summaries, automated policy coverage verification, explainable fraud flags, swift approval workflow. | Insurer Web Portal |
| **TPA Claims Manager** | TPA Staff | Streamlined triage queue, claim history tracking, multi-hospital oversight. | Insurer/TPA Web Portal |
| **Patient / Policyholder** | Consumer | Real-time status updates via WhatsApp, zero app installation, plain-English coverage answers, transparent out-of-pocket co-pay calculation. | WhatsApp Bot & Patient Web View |
| **Platform Super Admin** | Operations Lead | Multi-tenant organization setup, credential generation, system health metrics, global audit logs. | Admin Web Portal |

---

## 5. Core Product Capabilities & Feature Breakdown

### 5.1 Hospital Portal Capabilities
* **Pre-Authorization & Claim Submission:** Digital claim creation with patient details, admission records, diagnosis codes, procedure details, and uploaded bill line items.
* **Pre-Submission AI Query-Proofing:** Instant client-side document validation prior to submission to prevent queries before claims leave the hospital desk.
* **Bed & Admission Management:** Visual ward/bed layout tracking bed occupancy (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`) and linking admissions to claims.
* **Real-time Status Tracking:** Live progress bar showing status (`SUBMITTED`, `PROCESSING`, `UNDER_REVIEW`, `APPROVED`, `QUERIED`, `SETTLED`).
* **Query Response Desk:** Directly upload supplementary documents or clarify line items when queried by an insurer.

### 5.2 Insurer & TPA Portal Capabilities
* **Unified Triage Queue:** Triage incoming claims filtered by status, risk severity, and high-confidence auto-adjudication status.
* **AI-Assisted Adjudication View (`ClaimDetail`):**
  * **Executive Case Summary:** Plain-English summary of patient medical history, admission cause, and proposed procedure.
  * **Deterministic Policy Engine Output:** Coverage matching, room rent cap validation, co-pay calculation, waiting period check.
  * **Explainable Fraud Risk Score:** Highlighted risk signals (`LOW`, `MEDIUM`, `HIGH`) with specific flags (e.g., duplicate billing, unbundled charges).
* **Human-in-the-Loop Decisioning:** One-click Approve / Deny / Query actions with optional manual rate/amount overrides and mandatory rationale logging.
* **Turnaround Time (TAT) Analytics:** Live dashboard metrics tracking average processing time per claim, decision distribution, and reviewer throughput.

### 5.3 Patient WhatsApp Bot & Web View Capabilities
* **Zero-Install WhatsApp Onboarding:** Automatic WhatsApp notification trigger upon claim submission at hospital desk.
* **Milestone Progress Alerts:** Proactive push notifications for state transitions (Submitted ➔ Under Review ➔ Approved ➔ Settled).
* **Interactive Policy Q&A Agent:** Two-way conversational bot powered by Retrieval-Augmented Generation (RAG) providing policy clause answers (e.g., *"Is my knee implant covered under Policy X?"*).
* **Transparent Co-Pay Notice:** Instant breakdown of total bill, approved insurance portion, and exact patient out-of-pocket co-pay required before hospital discharge.

### 5.4 Platform Admin Portal Capabilities
* **Multi-Tenant Organization Management:** CRUD operations for Hospital and Insurer tenants.
* **Automated Credential Provisioning:** One-click admin creation generating secure auto-generated passwords and immediate copy-to-clipboard cards.
* **User Management & Role Assignment:** Revoke/activate users and manage RBAC roles (`HOSPITAL_ADMIN`, `HOSPITAL_STAFF`, `INSURER_ADMIN`, `INSURER_ADJUDICATOR`, `PLATFORM_ADMIN`).
* **Global Security & Audit Logs:** Immutable log stream of all tenant actions, auth events, and system mutations with JSON metadata.

---

## 6. The Four AI Agents

NoLoop's intelligence is organized into four specialized AI agents operating under a strict **Human-in-the-Loop** model:

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                               THE FOUR AI AGENTS                                │
├──────────────────────────┬──────────────────────────┬───────────────────────────┤
│ 1. Query-Proofing Agent  │ Pre-Submission (Hospital)│ Validates uploaded docs   │
│                          │                          │ against policy rules.     │
├──────────────────────────┼──────────────────────────┼───────────────────────────┤
│ 2. Case Review Agent     │ Triage / Review (Insurer)│ Summarizes medical case   │
│                          │                          │ & verifies coverage.      │
├──────────────────────────┼──────────────────────────┼───────────────────────────┤
│ 3. Fraud Detection Agent │ Risk Scoring (Insurer)   │ Calculates explainable    │
│                          │                          │ fraud severity scores.    │
├──────────────────────────┼──────────────────────────┼───────────────────────────┤
│ 4. Communication Agent   │ Patient Care (WhatsApp)  │ Delivers status & RAG     │
│                          │                          │ clause Q&A responses.     │
└──────────────────────────┴──────────────────────────┴───────────────────────────┘
```

---

## 7. Success Metrics & Key Performance Indicators (KPIs)

| Metric Category | Target KPI | Measurement Method |
| :--- | :--- | :--- |
| **Processing Speed** | Claim TAT reduced from days to **<15 minutes** | End-to-end event timestamp delta |
| **Reviewer Efficiency** | **3x increase** in reviewer claim throughput | Claims decided per adjudicator per day |
| **First-Pass Quality** | **>80% reduction** in initial query bounce-back rate | Hospital resubmission count post AI proofing |
| **Fraud Mitigation** | **100% explainable flagging** of anomalous billing | Ratio of caught fraud vs audit baseline |
| **Patient Satisfaction** | **>90% CSAT score** on WhatsApp status clarity | Automated post-settlement WhatsApp survey |
