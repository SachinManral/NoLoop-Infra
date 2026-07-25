# UI/UX Design System & Layout Specifications — NoLoop

**Platform Name:** NoLoop  
**Document Version:** 1.0.0  
**Status:** Design System Specification  
**Note:** High-fidelity Figma visual assets, component tokens, and interactive canvas links will be updated in subsequent design iterations as indicated in product planning.

---

## 1. Design Aesthetics & Visual Identity Guidelines

NoLoop follows modern, high-contrast, premium web application design standards. Interfaces avoid generic browser defaults, leveraging custom HSL color systems, subtle micro-animations, glassmorphism panel overlays, and dense data displays suited for clinical and financial operations.

### 1.1 Color Palettes per Stakeholder Domain

```
ADMIN PORTAL (Slate & Indigo Palette)
Primary background:  #0F172A (Slate 900) / #F8FAFC (Slate 50)
Accent primary:      #4F46E5 (Indigo 600) / #6366F1 (Indigo 500)
Status badges:       #0284C7 (Sky 600), #0D9488 (Teal 600), #E11D48 (Rose 600)

HOSPITAL PORTAL (Sky & Emerald Palette)
Primary background:  #F8FAFC (Slate 50)
Accent primary:      #0284C7 (Sky 600) / #0369A1 (Sky 700)
Success / Active:    #059669 (Emerald 600)
Bed status tints:    Available (Emerald 100/700), Occupied (Amber 100/700), Maint (Rose 100/700)

INSURER & TPA PORTAL (Teal & Amber Palette)
Primary background:  #0F172A (Dark Mode default) / #F8FAFC (Light Mode)
Accent primary:      #0D9488 (Teal 600) / #14B8A6 (Teal 500)
Fraud flags:         Low (Emerald 500), Medium (Amber 500), High (Rose 600)
```

### 1.2 Typography Standard
* **Primary Sans Font:** `Inter`, `Roboto`, or `Outfit` via `next/font/google`.
* **Monospace Font:** `JetBrains Mono` / `Fira Code` for Claim Numbers, Policy Plan Codes, Financial Paise values, and API JSON payloads.
* **Heading Hierarchy:**
  * Page Header: `text-2xl font-black tracking-tight text-slate-900`
  * Section Subhead: `text-lg font-bold text-slate-800`
  * Body Text: `text-sm font-medium text-slate-600`
  * Caption / Badge: `text-xs font-semibold tracking-wider uppercase`

---

## 2. Component Hierarchy & Shared UI Library

All stakeholder portals inherit layout and atomic UI primitives from the shared component library (`components/` & `noloop-admin/src/components/`):

```
Shared UI Library
├── Layout Primitives
│   ├── PortalShell (`components/PortalShell.tsx` & `Shell.tsx`)
│   ├── NavigationBar (Top nav with user avatar, tenant name, role badge)
│   └── PageHeader (Title, subtitle, primary CTA actions)
├── Data Display & Badges
│   ├── TypeBadge (`components/ui/TypeBadge.tsx` - Tenant & Role badges)
│   ├── StatusBadge (ClaimStatus & BedStatus color pill badges)
│   └── CredentialsCard (`components/ui/CredentialsCard.tsx` - Admin login card)
├── Form Inputs & Modals
│   ├── SubmitClaimForm (`components/SubmitClaimForm.tsx` - Pre-auth & claim submission)
│   ├── ErrorBanner (`components/ui/ErrorBanner.tsx`)
│   └── DialogModal (Accessible backdrop overlay for claim review & org creation)
└── Complex Domain Components
    ├── ClaimDetail (`components/ClaimDetail.tsx` - Adjudicator deep-dive view)
    ├── HospitalPortal (`components/HospitalPortal.tsx` - Bed grid & admission desk)
    └── InsurerPortal (`components/InsurerPortal.tsx` - Triage queue & TAT metrics)
```

---

## 3. Screen Layout Breakdowns

### 3.1 Admin Portal (`noloop-admin`) Layout
* **Header / Sidebar:** Clean dark navy navbar (`bg-slate-900`) with quick navigation links: **Dashboard**, **Organizations**, **Users**, **Audit Logs**.
* **Dashboard Summary Grid:** 6 metric cards (`Organizations`, `Hospitals`, `Insurers`, `Users`, `Claims`, `Log Events`).
* **Org Creation Drawer:** Slide-out modal with type selector pills (`HOSPITAL` vs `INSURER`), tenant name input, and admin setup fields.
* **Credentials Card Alert:** Highlighted green success card containing auto-generated email, initial password, and 1-click copy action.

### 3.2 Hospital Portal (`noloop-app/app/hospital`) Layout
* **Top Stats Strip:** Active Admissions Count, Pending Pre-Auths, Approved Today (₹ INR), Average TAT.
* **Bed Ward Grid:** Visual grid of hospital wards (ICU, General Ward, Deluxe) displaying individual bed pills:
  * Green pill: `Bed #101 - AVAILABLE`
  * Amber pill: `Bed #102 - OCCUPIED (Rahul Sharma - Dengue)`
* **Claim Submission Modal:** Step-by-step form:
  1. Patient & Admission selection
  2. Billed items breakdown (Room, Surgery, Pharmacy)
  3. AI Pre-Submission Query Check (Real-time warning list)
  4. Submit action trigger

### 3.3 Insurer & TPA Portal (`noloop-app/app/insurer`) Layout
* **Queue Filter Bar:** Triage claims by status (`UNDER_REVIEW`, `QUERIED`, `APPROVED`), risk level (`HIGH FRAUD RISK`), or search by Patient/Claim ID.
* **Adjudicator Review View (`ClaimDetail`):**
  * **Left Column (60%):** Medical Diagnosis Summary, AI RAG Case Rationale, Itemized Billing Audit Table.
  * **Right Column (40%):** Policy Rules Evaluation Card (Sum Insured, Copay %, Room Rent Cap), Fraud Signals Warning Card, Decision Actions Panel (Approve / Query / Reject / Override).

---

## 4. Responsive & Accessibility Guidelines

1. **Breakpoints:** Mobile-first designs scaling from `sm` (640px) to `md` (768px), `lg` (1024px), and `xl` (1280px).
2. **Keyboard Navigation:** Full focus state indicators (`focus:ring-2 focus:ring-teal-500`) across form inputs and actionable data tables.
3. **Contrast Ratio:** Minimum 4.5:1 contrast compliance for body text against dark or light background tokens.

---

## 5. UI/UX Update Roadmap (Placeholder Notice)

> [!NOTE]
> **Design Status Update Note:**  
> The current UI/UX layout specs defined above reflect the implemented scaffold and core component system across `noloop-app` and `noloop-admin`.  
>   
> High-fidelity Figma visual mockups, component design token files, micro-interaction motion specs (Framer Motion transitions), and interactive prototype links will be updated in this document during **Sprint 2 & 3 design releases**.
