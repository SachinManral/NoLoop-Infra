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

All stakeholder portals inherit layout and atomic UI primitives from the shared component library (`noloop-ui/src/` exported as `@noloop/ui`):

```
Shared UI Library (@noloop/ui)
├── Layout Primitives
│   ├── PortalShell (`noloop-ui/src/components/PortalShell.tsx`)
│   │   ├── Navigation Bar (h-16 header with logo, badge, user initials avatar, and popover menu)
│   │   └── Footer Integration (Supports custom full-width portal footers via footer prop)
│   └── SectionTitle (`noloop-ui/src/components/SectionTitle.tsx`)
├── Data Display & Badges
│   ├── StatCard & MetricCardSkeleton (KPI metrics display)
│   ├── StatusBadge (ClaimStatus & BedStatus color pill badges)
│   └── EmptyState (Structured empty state container)
├── Form Inputs & Modals
│   ├── Modal (`noloop-ui/src/components/Modal.tsx` - Dialog overlay)
│   └── Compact Search Inputs (Fixed-width responsive search bars: w-72 & w-80)
└── Complex Domain Components
    ├── HospitalPortal (`noloop-hospital/components/HospitalPortal.tsx`)
    ├── SubmitClaimForm (`noloop-hospital/components/SubmitClaimForm.tsx`)
    ├── ClaimDetail (`noloop-hospital/components/ClaimDetail.tsx`)
    └── TeamTab (`noloop-hospital/components/HospitalPortal.tsx` - Staff onboarding & user directory)
```

---

## 3. Screen Layout Breakdowns

### 3.1 Admin Portal (`noloop-admin`) Layout
* **Header / Navigation:** Clean navbar (`h-16`) with brand logo, system status badge, and user profile avatar dropdown containing **My Profile**, **Settings**, **Security & Privacy**, and **Sign Out**.
* **Dashboard Summary Grid:** Metric cards displaying active platform counts (Organizations, Hospitals, Insurers, System Users, Claims, Audit Logs).
* **Sidebar Navigation:** Collapsible navigation panel supporting full and icon-only views.

### 3.2 Hospital Portal (`noloop-hospital`) Layout
* **Header Bar:** Standardized `PortalShell` navbar (`h-16`) with hospital desk badge and user profile menu.
* **Top Overview Cards:** Active admissions count, pre-authorization metrics, approval percentage, bed occupancy rate.
* **Bed Capacity Management:** Interactive ward grid (General, Semi-Private, Private, ICU) displaying individual bed statuses.
* **Claim Submission & Detail:** Form interface for pre-authorization and claims, plus detailed review modal (`ClaimDetail`).
* **Team Directory & Staff Onboarding:** Toolbar with compact search filter (`w-72`), staff list with circular initials avatars, role access tags, and an interactive **+ Onboard Staff Member** modal dialog.
* **Full-Width Footer:** Integrated footer spanning 100% viewport width with provider links and copyright metadata.

### 3.3 Insurer & TPA Portal (`noloop-insurer`) Layout
* **Queue Filter Bar:** Triage claims by status (`UNDER_REVIEW`, `QUERIED`, `APPROVED`), risk level, or search input.
* **Adjudicator Review View (`ClaimDetail`):**
  * **Left Column:** Medical Diagnosis Summary, AI Case Summary, Itemized Billing Table.
  * **Right Column:** Policy Rules Evaluation Card, Fraud Signals Card, and Decision Actions (Approve / Query / Reject).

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
