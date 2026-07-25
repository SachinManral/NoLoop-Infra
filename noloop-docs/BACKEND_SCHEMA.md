# Backend Database Schema & Data Models — NoLoop

**Platform Name:** NoLoop  
**Document Version:** 1.0.0  
**Status:** Database Specification & Reference  
**ORM Implementation:** Mapped 1:1 across Prisma Schema (`backend/prisma`) and SQLAlchemy 2.0 (`backend-py/app/models`).

---

## 1. Architectural Overview & Design Rules

1. **Relational Engine:** PostgreSQL 16 system of record for ACID safety and auditability.
2. **Financial Precision:** All monetary amounts (`sumInsuredPaise`, `roomRentCapPerDayPaise`, `billedPaise`, `approvedAmountPaise`) are stored as **64-bit Integers representing Paise** (1 INR = 100 Paise). This eliminates floating-point rounding errors across insurance financial calculations.
3. **Primary Keys:** Standardized compact collision-resistant CUIDs (`Text`).
4. **Multi-Tenancy Foreign Keys:** Every operational record references a `Tenant` id (`hospitalTenantId` or `insurerTenantId`).

---

## 2. Global Database Enums Reference

```prisma
enum TenantType {
  INSURER
  HOSPITAL
}

enum Role {
  PLATFORM_ADMIN
  HOSPITAL_ADMIN
  INSURER_ADMIN
  HOSPITAL_STAFF
  INSURER_ADJUDICATOR
  PATIENT
}

enum UserStatus {
  ACTIVE
  REVOKED
}

enum ClaimType {
  CASHLESS
  REIMBURSEMENT
}

enum Verdict {
  APPROVE
  DENY
  QUERY
}

enum ClaimStatus {
  SUBMITTED
  PROCESSING
  APPROVED
  DENIED
  QUERIED
  UNDER_REVIEW
  SETTLED
}

enum FraudSeverity {
  LOW
  MEDIUM
  HIGH
}

enum BedStatus {
  AVAILABLE
  OCCUPIED
  MAINTENANCE
}

enum AdmissionStatus {
  ADMITTED
  DISCHARGED
}

enum ClaimEventType {
  SUBMITTED
  AI_STARTED
  AI_DECISION
  FRAUD_FLAGGED
  QUERY_RAISED
  OVERRIDDEN
  SETTLED
  NOTE
}
```

---

## 3. Database Entity Relationship Diagram (ERD)

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│    Tenant    │1     *  │     User     │         │ ActivityLog  │
│──────────────┼─────────┤──────────────│         ├──────────────┤
│ id (PK)      │         │ id (PK)      │         │ id (PK)      │
│ type         │         │ email (UQ)   │         │ tenantId (FK)│
│ name         │         │ role         │         │ actorId (FK) │
└──────┬───────┘         │ tenantId (FK)│         │ action       │
       │                 └──────────────┘         └──────────────┘
       │
       ├─────────────────────────┬─────────────────────────┐
       │1                       *│1                       *│1                       *
┌──────▼───────┐          ┌──────▼───────┐          ┌──────▼───────┐
│    Policy    │          │   Patient    │          │     Ward     │
├──────────────┤          ├──────────────┤          ├──────────────┤
│ id (PK)      │          │ id (PK)      │          │ id (PK)      │
│ insurerId(FK)│          │ insurerId(FK)│          │ hospitalId(FK│
│ sumInsuredPai│          │ policyId (FK)│          └──────┬───────┘
└──────┬───────┘          └──────┬───────┘                 │1
       │                         │                         │*
       │                         │                  ┌──────▼───────┐
       │                         │                  │     Bed      │
       │                         │                  ├──────────────┤
       │                         │                  │ id (PK)      │
       │                         │                  │ wardId (FK)  │
       │                         │                  └──────┬───────┘
       │                         │                         │1
       │1                        │1                        │*
┌──────┴───────┐          ┌──────┴───────┐          ┌──────▼───────┐
│              │          │              │          │  Admission   │
│              │          │              │          ├──────────────┤
│              │          │              │          │ id (PK)      │
│              │          │              │          │ bedId (FK)   │
│              │          │              │          │ patientId(FK)│
└──────┬───────┘          └──────┬───────┘          └──────┬───────┘
       │*                        │*                        │1
┌──────▼─────────────────────────▼─────────────────────────▼───────┐
│                              Claim                               │
├──────────────────────────────────────────────────────────────────┤
│ id (PK) | claimNumber (UQ) | status | type                       │
│ hospitalTenantId (FK) | insurerTenantId (FK)                      │
│ policyId (FK) | patientId (FK) | admissionId (FK)                 │
│ billedPaise | approvedAmountPaise | verdict                      │
└──────┬─────────────────────────┬─────────────────────────┬───────┘
       │1                        │1                        │1
       │*                        │*                        │*
┌──────▼───────┐          ┌──────▼───────┐          ┌──────▼───────┐
│   Decision   │          │  FraudFlag   │          │  ClaimEvent  │
├──────────────┤          ├──────────────┤          ├──────────────┤
│ id (PK)      │          │ id (PK)      │          │ id (PK)      │
│ claimId (FK) │          │ claimId (FK) │          │ claimId (FK) │
│ verdict      │          │ signal       │          │ type         │
│ confidence   │          │ severity     │          │ actorId (FK) │
└──────────────┘          └──────────────┘          └──────────────┘
```

---

## 4. Entity Table Specifications

### 4.1 Core Organization & Identity Tables

#### `Tenant`
Stores multi-tenant system organizations (Hospitals and Health Insurers).
* `id` (Text, Primary Key, CUID)
* `type` (TenantType Enum: `HOSPITAL` | `INSURER`)
* `name` (Text, Organization display name)
* `createdAt` (Timestamp UTC)

#### `User`
Platform users across all roles and tenants.
* `id` (Text, Primary Key, CUID)
* `email` (Text, Unique Index)
* `name` (Text, Nullable)
* `passwordHash` (Text, bcrypt hash)
* `role` (Role Enum)
* `status` (UserStatus Enum: `ACTIVE` | `REVOKED`)
* `tenantId` (Text, Foreign Key -> `Tenant.id`, Nullable for `PLATFORM_ADMIN`)
* `createdAt` (Timestamp UTC)

#### `ActivityLog`
Global immutable audit trail for security compliance.
* `id` (Text, Primary Key, CUID)
* `tenantId` (Text, Foreign Key -> `Tenant.id`, Nullable)
* `actorId` (Text, Foreign Key -> `User.id`, Nullable)
* `action` (Text, e.g., `"ORG_CREATED"`, `"USER_REVOKED"`, `"CLAIM_OVERRIDDEN"`)
* `detail` (Text, Nullable)
* `metadata` (JSONB, Nullable context object)
* `createdAt` (Timestamp UTC)

---

### 4.2 Insurance & Patient Domain Tables

#### `Policy`
Insurance policy contracts and coverage rules.
* `id` (Text, Primary Key, CUID)
* `insurerTenantId` (Text, Foreign Key -> `Tenant.id`)
* `name` (Text, e.g., `"Health Optima Super Secure"`)
* `planCode` (Text, e.g., `"SECURE-500K"`)
* `sumInsuredPaise` (Integer 64-bit, Total annual coverage limit in paise)
* `roomRentCapPerDayPaise` (Integer 64-bit, Nullable daily room rent cap)
* `copayPct` (Integer, Default `0`, Percentage copay required from patient)
* `waitingPeriodDays` (Integer, Default `0`, Initial policy waiting period)
* `coveredProcedures` (Array of Text, Included medical procedures)
* `exclusions` (Array of Text, Explicit excluded conditions)
* `createdAt` (Timestamp UTC)

#### `Patient`
Insured policyholders.
* `id` (Text, Primary Key, CUID)
* `insurerTenantId` (Text, Foreign Key -> `Tenant.id`)
* `policyId` (Text, Foreign Key -> `Policy.id`, Nullable)
* `memberId` (Text, Unique Index, Health insurance card number)
* `name` (Text)
* `age` (Integer)
* `gender` (Text)
* `phone` (Text, Nullable)
* `createdAt` (Timestamp UTC)

---

### 4.3 Hospital Infrastructure Tables

#### `Ward`
Hospital ward sections.
* `id` (Text, Primary Key, CUID)
* `hospitalTenantId` (Text, Foreign Key -> `Tenant.id`)
* `name` (Text, e.g., `"ICU Section A"`, `"General Female Ward"`)
* `createdAt` (Timestamp UTC)

#### `Bed`
Hospital bed inventory status.
* `id` (Text, Primary Key, CUID)
* `hospitalTenantId` (Text, Foreign Key -> `Tenant.id`)
* `wardId` (Text, Foreign Key -> `Ward.id`)
* `label` (Text, e.g., `"Bed #104"`)
* `status` (BedStatus Enum: `AVAILABLE` | `OCCUPIED` | `MAINTENANCE`)
* `createdAt` (Timestamp UTC)

#### `Admission`
Patient hospital stay record.
* `id` (Text, Primary Key, CUID)
* `hospitalTenantId` (Text, Foreign Key -> `Tenant.id`)
* `bedId` (Text, Foreign Key -> `Bed.id`, Nullable)
* `patientId` (Text, Foreign Key -> `Patient.id`, Nullable)
* `patientName` (Text)
* `patientAge` (Integer)
* `patientGender` (Text)
* `diagnosis` (Text, ICD-10 medical diagnosis)
* `procedure` (Text, Surgical/medical procedure code)
* `status` (AdmissionStatus Enum: `ADMITTED` | `DISCHARGED`)
* `admittedAt` (Timestamp UTC)
* `dischargedAt` (Timestamp UTC, Nullable)
* `createdAt` (Timestamp UTC)

---

### 4.4 Shared Claim & AI Decision Tables

#### `Claim`
The **Single Shared Claim Record** - primary entity linking hospital, insurer, patient, and AI decisions.
* `id` (Text, Primary Key, CUID)
* `claimNumber` (Text, Unique Index, e.g., `"CLM-2026-0892"`)
* `type` (ClaimType Enum, Default `CASHLESS`)
* `hospitalTenantId` (Text, Foreign Key -> `Tenant.id`)
* `insurerTenantId` (Text, Foreign Key -> `Tenant.id`)
* `policyId` (Text, Foreign Key -> `Policy.id`, Nullable)
* `patientId` (Text, Foreign Key -> `Patient.id`, Nullable)
* `admissionId` (Text, Foreign Key -> `Admission.id`, Unique Index, Nullable)
* `patientName` (Text)
* `patientAge` (Integer)
* `patientGender` (Text)
* `diagnosis` (Text)
* `procedure` (Text)
* `admittedAt` (Timestamp UTC)
* `dischargedAt` (Timestamp UTC)
* `lengthOfStayDays` (Integer)
* `sumInsuredPaise` (Integer 64-bit)
* `billedPaise` (Integer 64-bit, Total claim bill amount in paise)
* `lineItems` (JSONB, Structured itemized breakdown array)
* `status` (ClaimStatus Enum: `SUBMITTED` | `PROCESSING` | `APPROVED` | `DENIED` | `QUERIED` | `UNDER_REVIEW` | `SETTLED`)
* `verdict` (Verdict Enum, Nullable: `APPROVE` | `DENY` | `QUERY`)
* `approvedAmountPaise` (Integer 64-bit, Nullable approved insurance payout)
* `confidence` (Float, Nullable AI model confidence score 0.0 - 1.0)
* `rationale` (Text, Nullable AI adjudication summary)
* `citedClauseRefs` (Array of Text, Cited policy clause references)
* `aiModel` (Text, Nullable LLM model name used)
* `aiLatencyMs` (Integer, Nullable execution latency in milliseconds)
* `tatSeconds` (Integer, Nullable total turnaround time in seconds)
* `submittedById` (Text, Foreign Key -> `User.id`, Nullable)
* `overriddenById` (Text, Foreign Key -> `User.id`, Nullable)
* `overrideNote` (Text, Nullable mandatory override explanation)
* `overriddenAt` (Timestamp UTC, Nullable)
* `submittedAt` (Timestamp UTC)
* `decidedAt` (Timestamp UTC, Nullable)
* `settledAt` (Timestamp UTC, Nullable)

#### `Decision`
Individual AI adjudication execution run logs.
* `id` (Text, Primary Key, CUID)
* `claimId` (Text, Foreign Key -> `Claim.id`, Cascade Delete)
* `verdict` (Verdict Enum)
* `approvedAmountPaise` (Integer 64-bit, Nullable)
* `confidence` (Float)
* `rationale` (Text)
* `citedClauseRefs` (Array of Text)
* `model` (Text)
* `latencyMs` (Integer)
* `createdAt` (Timestamp UTC)

#### `FraudFlag`
Explainable risk signals flagged by the Fraud Detection Agent.
* `id` (Text, Primary Key, CUID)
* `claimId` (Text, Foreign Key -> `Claim.id`, Cascade Delete)
* `signal` (Text, e.g., `"DUPLICATE_BILLING"`, `"INFLATED_PHARMACY_RATE"`)
* `severity` (FraudSeverity Enum: `LOW` | `MEDIUM` | `HIGH`)
* `detail` (Text, Detailed explainable finding)
* `createdAt` (Timestamp UTC)

#### `ClaimEvent`
Immutable chronological event log attached to each claim.
* `id` (Text, Primary Key, CUID)
* `claimId` (Text, Foreign Key -> `Claim.id`, Cascade Delete)
* `type` (ClaimEventType Enum)
* `message` (Text, Human-readable log string)
* `actorId` (Text, Foreign Key -> `User.id`, Nullable)
* `metadata` (JSONB, Nullable context data)
* `createdAt` (Timestamp UTC)
