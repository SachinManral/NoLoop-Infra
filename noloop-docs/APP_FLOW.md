# App Flow & System Workflows — NoLoop

**Platform Name:** NoLoop  
**Document Version:** 1.0.0  
**Status:** Approved Specification  

---

## 1. System End-to-End Flow Diagram

The diagram below illustrates the end-to-end claim lifecycle through the NoLoop platform, highlighting the interactions between Hospital, Insurer/TPA, Patient (WhatsApp), AI Agents, and Platform Core.

```
┌───────────┐      ┌─────────────┐      ┌────────────┐      ┌────────────┐      ┌───────────┐
│  PATIENT  │      │  HOSPITAL   │      │ AI ENGINE  │      │  INSURER   │      │ PLATFORM  │
│ (WhatsApp)│      │   DESK      │      │  & RULES   │      │ adjudicator│      │  SYSTEM   │
└─────┬─────┘      └──────┬──────┘      └─────┬──────┘      └─────┬──────┘      └─────┬─────┘
      │                   │                   │                   │                   │
      │ 1. Hospital Visit │                   │                   │                   │
      ├──────────────────►│                   │                   │                   │
      │                   │ 2. Create Admit   │                   │                   │
      │                   ├───────────────────┼───────────────────┼──────────────────►│
      │                   │    & Bed Assign   │                   │                   │
      │                   │                   │                   │                   │
      │                   │ 3. Pre-Submit Docs│                   │                   │
      │                   ├──────────────────►│                   │                   │
      │                   │ 4. Query Proof OK │                   │                   │
      │                   │◄──────────────────┤                   │                   │
      │                   │                   │                   │                   │
      │                   │ 5. Submit Claim   │                   │                   │
      │                   ├───────────────────┼───────────────────┼──────────────────►│
      │                   │                   │                   │                   │
      │ 6. WhatsApp Alert │                   │                   │                   │
      │◄──────────────────┴───────────────────┴───────────────────┴──────────────────┤
      │   "Claim Submitted - Ref #CLM-1002"                                           │
      │                   │                   │                   │                   │
      │                   │                   │ 7. Run Adjudicate │                   │
      │                   │                   │    & Fraud Score  │                   │
      │                   │                   ├──────────────────►│                   │
      │                   │                   │                   │                   │
      │                   │                   │                   │ 8. Review Queue   │
      │                   │                   │                   ├──────────────────►│
      │                   │                   │                   │    Inspect Case   │
      │                   │                   │                   │                   │
      │                   │                   │                   │ 9. Approve Claim  │
      │                   │                   │                   ├──────────────────►│
      │                   │                   │                   │    (or Override)  │
      │                   │                   │                   │                   │
      │                   │                   │                   │                   │ 10. Trigger UPI
      │                   │ 11. Payment Recv  │                   │                   ├───┐
      │                   │◄──────────────────┴───────────────────┴───────────────────┤   │ Settlement
      │                   │   ₹45,000 Credited                                        │◄──┘
      │                   │                   │                   │                   │
      │ 12. Discharge Msg │                   │                   │                   │
      │◄──────────────────┴───────────────────┴───────────────────┴──────────────────┤
      │   "Claim Settled! Pay Co-Pay ₹2,500 at Desk"                                  │
```

---

## 2. Hospital Staff User Journey

### Step 1: Login & Dashboard Overview
* User navigates to `noloop-app/hospital` (or `hospital.noloop.in`).
* Authenticates with email and password (`HOSPITAL_STAFF` or `HOSPITAL_ADMIN` role).
* Lands on the **Hospital Dashboard** showing active beds, recent admissions, and real-time claim status counters.

### Step 2: Patient Admission & Bed Allocation
* Staff clicks **New Admission**.
* Selects an available bed from the ward grid (`BedStatus: AVAILABLE`).
* Enters patient details (Name, Age, Gender, Diagnosis, Procedure, Policy Member ID).
* System creates an `Admission` entity and updates `BedStatus` to `OCCUPIED`.

### Step 3: Pre-Submission AI Query-Proofing
* Staff clicks **Create Cashless Claim**.
* Uploads initial documents: Pre-authorization form, Diagnostic reports, Cost estimates.
* The **Query-Proofing Agent** runs automatically:
  * Verifies missing mandatory fields (ICD code, doctor signature).
  * Validates treatment policy inclusion against policy rules.
  * If warnings/errors exist, highlights missing details on screen before submission.

### Step 4: Submission & Real-time Tracking
* Staff clicks **Submit Claim to Insurer**.
* The claim transitions to `SUBMITTED`.
* Shared claim record updates in real time; hospital timeline displays current phase (`SUBMITTED` ➔ `PROCESSING`).

### Step 5: Query Resolution (If Queried by Insurer)
* If the Insurer requests additional information (`ClaimStatus: QUERIED`), hospital receives an instant alert.
* Staff opens claim detail, views the adjudicator's specific request note (e.g., *"Upload MRI Report"*).
* Staff attaches requested files and clicks **Resubmit Claim**. Claim state reverts to `SUBMITTED`.

---

## 3. Insurer Reviewer & TPA User Journey

### Step 1: Login & Triage Queue Inspection
* Adjudicator logs into `noloop-app/insurer` (or `insurer.noloop.in`).
* Role: `INSURER_ADJUDICATOR` or `INSURER_ADMIN`.
* The **Adjudication Queue** lists all pending claims (`ClaimStatus: UNDER_REVIEW` or `PROCESSING`).
* Claims are color-coded by **Fraud Severity** (`LOW`, `MEDIUM`, `HIGH`) and tagged if auto-adjudication confidence is high.

### Step 2: Deep-Dive Case Review (`ClaimDetail`)
Adjudicator opens a claim record. The view renders four critical panels:
1. **Patient & Medical Summary:** Plain-English summary generated by the **Case Review Agent**, highlighting admission cause, length of stay, and procedure codes.
2. **Policy Coverage Analysis:** Automated rules engine checks:
   * Sum Insured remaining: ₹5,00,000.
   * Room rent cap: ₹5,000/day (Billed: ₹6,500/day ➔ Excess ₹1,500/day flagged).
   * Co-pay requirement: 10%.
   * Pre-existing waiting period: Satisfied (3 years completed).
3. **Explainable Fraud Flags:** Risk indicators generated by the **Fraud Detection Agent** (e.g., *"Pharmacy billing 40% above regional average benchmark"*).
4. **Line-Item Audit Table:** Itemized breakdown of room, pharmacy, surgical fees, and diagnostic charges.

### Step 3: Decision & Manual Override
The adjudicator evaluates the claim and selects one of three actions:
* **Approve Claim:** Enter approved amount (e.g., ₹45,000 of ₹50,000 billed).
* **Raise Query:** Enter specific request note back to hospital desk.
* **Deny Claim:** Select exclusion reason (e.g., *"Cosmetic treatment excluded under Clause 4.2"*).

> **Manual Override:** If the adjudicator overrides the AI recommended verdict, the system requires a mandatory `overrideNote`. The event is logged as `ClaimEventType: OVERRIDDEN`.

### Step 4: Settlement Execution
* Upon approval, the workflow engine transitions claim to `APPROVED` and immediately calls the UPI settlement service.
* Direct host-to-host UPI transaction transfers funds to the hospital bank account.
* Claim status updates to `SETTLED`.

---

## 4. Patient User Journey (WhatsApp & Web Dashboard)

```
        WhatsApp Message Stream                    Patient Web Dashboard
┌──────────────────────────────────────┐       ┌─────────────────────────────────────┐
│ 🟢 NoLoop Assistant                 │       │ 🏥 Claim #CLM-1002                  │
│                                      │       │ Status: APPROVED                     │
│ Welcome Rahul! Your cashless claim   │       │                                     │
│ #CLM-1002 has been submitted by      │       │ Total Billed:    ₹50,000             │
│ Apollo Hospital.                     │       │ Insurance Paid:  ₹45,000             │
│                                      │       │ Your Co-Pay:     ₹5,000              │
│ Status: Under Review                 │       │                                     │
├──────────────────────────────────────┤       │ Timeline:                           │
│ 🟢 Status Update                     │       │ [✓] Submitted (10:15 AM)            │
│ Great news! Claim #CLM-1002 has      │       │ [✓] AI Validated (10:16 AM)         │
│ been APPROVED by Star Health.        │       │ [✓] Approved (10:22 AM)             │
│                                      │       │ [✓] Settled via UPI (10:23 AM)      │
│ Approved: ₹45,000                    │       └─────────────────────────────────────┘
│ Your Co-Pay: ₹5,000 at discharge.    │
├──────────────────────────────────────┤
│ 👤 User: Is room rent capped?        │
│                                      │
│ 🟢 NoLoop Assistant                 │
│ Under Plan Optima, room rent is      │
│ capped at ₹5,000/day (Clause 3.1).   │
└──────────────────────────────────────┘
```

1. **Automatic Onboarding:** When a claim is registered with the patient's phone number, NoLoop sends a WhatsApp welcome message with the unique tracking reference.
2. **Instant State Updates:** At every transition (`SUBMITTED` ➔ `UNDER_REVIEW` ➔ `APPROVED` ➔ `SETTLED`), a clear message arrives on WhatsApp.
3. **Conversational Clause Q&A:** The patient can text questions to the WhatsApp bot anytime. The **Communication Agent** uses RAG over policy documents to answer accurately with cited clauses.
4. **Web Dashboard Link:** Patients receive a magic link to view their visual claim timeline on `noloop-app/patient`.

---

## 5. Platform Admin User Journey

```
Admin Portal Flow (noloop-admin - Port 3001)
├── 1. Dashboard Overview (/page.tsx)
│    └── View global stats: Total Orgs, Hospitals, Insurers, Users, Claims, Logs
├── 2. Organization Management (/orgs & /orgs/[id])
│    ├── Click "Add Organization"
│    ├── Select Type (HOSPITAL or INSURER)
│    ├── Enter Org Name & Admin Name
│    └── Submit -> Generates Org & Platform Credentials Card
├── 3. User Administration (/users)
│    ├── Search / Filter users by tenant, role, or status
│    └── Toggle status (ACTIVE <-> REVOKED)
└── 4. System Audit Logs (/logs)
     └── Real-time inspection of immutable ActivityLog stream with JSON metadata
```
