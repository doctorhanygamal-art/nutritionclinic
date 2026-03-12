# 🌿 Nutrition Clinic Manager
### نظام إدارة عيادة التغذية الاحترافي — د. هاني جمال

> A comprehensive, single-file clinical nutrition management platform built entirely with vanilla HTML, CSS, and JavaScript.  
> No frameworks. No build step. No server required. Open in any browser and it works.

---

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Project Statistics](#project-statistics)
4. [Tech Stack](#tech-stack)
5. [Features](#features)
6. [Pages & Modules](#pages--modules)
7. [Data Architecture](#data-architecture)
8. [Key Data Structures](#key-data-structures)
9. [Authentication](#authentication)
10. [AI Integration](#ai-integration)
11. [Diet Plan System](#diet-plan-system)
12. [Data Protection & Backup](#data-protection--backup)
13. [Developer Guide](#developer-guide)
14. [Version History](#version-history)

---

## Overview

**Nutrition Clinic Manager** is a full-featured clinic management system designed for Arabic-speaking nutritionists. The entire application is delivered as a **single `.html` file** — open it locally or serve it with any static file server and it works immediately, with no installation or backend.

The system covers the complete patient journey: intake → clinical assessment → personalised diet planning → follow-up → reporting, alongside dedicated modules for sports nutrition, AI-generated meal plans, clinical protocol recommendations, Egyptian-market supplement guidance, and robust data protection with automatic snapshotting.

**Design:** Arabic RTL interface, dark green theme (`#00897B`), Cairo and Tajawal fonts, mobile-responsive with a slide-out drawer.

---

## Quick Start

```bash
# Option A — open directly (all features except AI work fully offline)
open nutrition-clinic-v12.html

# Option B — serve locally (recommended for full Claude API support)
python3 -m http.server 8080
# then open: http://localhost:8080/nutrition-clinic-v12.html
```

**Default admin login:**

| Field    | Value                    |
|----------|--------------------------|
| Email    | `hanygamal204@gmail.com` |
| Password | `Hany@1976`              |
| Role     | `admin`                  |

The admin account is **self-healing** — it is automatically created or restored on every page load, so it can never be accidentally locked out or deleted.

---

## Project Statistics

| Metric | Value |
|--------|-------|
| File | `nutrition-clinic-v12.html` |
| Total lines | 10,197 |
| File size | ~945 KB |
| JavaScript functions | 242 |
| Pages / views | 30 |
| Preset diet plans | 80+ (in `DIET_PLANS[]`) |
| Embedded recipes | 100 Egyptian recipes |
| Supplement entries | 16 (Egyptian brand names) |
| Clinical auto-protocols | 9 |
| Current version | v12 — March 2026 |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Structure | HTML5 (single file) |
| Styling | CSS3 — custom properties, Grid, Flexbox |
| Logic | Vanilla JavaScript (ES2020+) |
| Fonts | Cairo + Tajawal (Google Fonts CDN) |
| Charts | Hand-written SVG — no library |
| Persistence | `localStorage` + `sessionStorage` |
| AI | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Language direction | RTL throughout (`dir="rtl"`) |
| Theme | Dark green — `#00897B` primary |

**Runtime external requests:** Google Fonts CDN (fonts only) and Anthropic API (when AI features are used). All other functionality works completely offline.

---

## Features

### Patient Management
- Full CRUD with live search and multi-field filters (goal, status, name, phone)
- Auto-calculation: BMI, BMR via Mifflin-St Jeor, TDEE, ideal weight range
- Macro targets (protein / carbs / fats) suggested automatically from goal + disease profile
- Comprehensive labs panel: glucose, HbA1c, lipids, kidney, liver, thyroid, CBC, vitamin D, B12, zinc, and more
- Medications list with drug-food interaction warnings
- Symptom tagging with per-session severity and full history log
- Patient status tracking: active / paused / completed

### Diet Planning
- **80+ preset plans** spanning three categories:
  - *Weight management* — loss, maintenance, gain at various calorie levels
  - *Therapeutic* — diabetes, CKD (stages 3–5), NAFLD, liver cirrhosis, PCOS, thyroid, IBS/FODMAP, Crohn's, celiac, gout, hypertension, heart failure, anemia, osteoporosis
  - *Sports nutrition* — bulking, cutting, endurance, competition prep, ketogenic, intermittent fasting
- **AI Plan Generator** — Claude API builds a fully personalised 5–6 meal plan from the patient's vitals, labs, conditions, goal, food preferences, and meal count preference
- **Manual Plan Builder ("Expert Mode")** — meal-by-meal construction with real-time macro calculator
- **Plan Customisation** — deep-copy any preset plan to a specific patient; edit freely without modifying the original
- **Patient Saved Plans** — each patient maintains their own library of customised plans
- Individual food items are editable per-meal (add, remove, rename each ingredient)
- Meal alternatives (2–3 per meal) with matched macros and one-click swap
- Live totals bar recalculates macros as you edit

### Follow-up & Reports
- Monthly follow-up sessions: weight, body measurements, lab updates, notes
- Timeline view in the patient file
- Weight trend chart (SVG line graph)
- Lab trend chart (HbA1c, cholesterol, etc. over time)
- Adherence scoring with visual indicator
- Printable patient report

### Sports Nutrition
- Separate athlete profiles (distinct from general patients)
- Live macro calculation engine: sport type × training intensity × goal
- AI 7-meal sports plan generator
- Competition preparation calculator
- Peak week planner
- Body composition estimator

### Clinical Intelligence
- **9 auto-protocols** — the system surfaces the relevant clinical protocol automatically when a patient's labs or diagnoses match: diabetes, pre-diabetes, thyroid, dyslipidemia, iron-deficiency anemia, NAFLD, CKD, PCOS, hypertension
- **Supplements database** — 16+ Egyptian-market products with generic names, brand names, dose, timing, lab thresholds, and indication
- **Drug-food interaction guide** — searchable reference database
- **Smart alerts engine** — scans all patients for HbA1c drift, BMI extremes, missed follow-ups, goal inconsistencies, and medication interaction flags

### Data Protection
- Automatic snapshots: on startup, every 10 patient saves, and before every destructive operation
- Manual checkpoint creation on demand
- One-click restore from any of the last 7 snapshots
- Full JSON export (patients + follow-ups + athletes + symptoms)
- JSON import with merge / replace confirmation dialog
- 3-step deletion guard: confirmation → random 4-digit code entry → snapshot → delete
- Dashboard mini-bar always shows live patient count and timestamp of last backup

### Multi-User System
- Roles: `admin`, `nutritionist`, `viewer`
- Per-user data isolation via namespaced `localStorage` keys
- Session management via `sessionStorage`
- Admin management page: add users, change roles, reset passwords
- Admin credentials self-heal on every page load

---

## Pages & Modules

| Page ID | Name (Arabic) | Purpose |
|---------|---------------|---------|
| `pg-dashboard` | الرئيسية | KPI cards, smart alert banner, charts, recent patients |
| `pg-patients` | العملاء | Patient list — search, filter, quick stats |
| `pg-patient-add` | إضافة / تعديل عميل | Patient form (new patient or edit existing) |
| `pg-patient-detail` | ملف العميل | Full patient file — labs, plans, timeline, follow-ups, charts |
| `pg-patient-diet` | الخطة الغذائية | AI generator / manual builder / saved plans (tabbed, per patient) |
| `pg-plans` | الخطط الغذائية | Browse and filter all preset plans |
| `pg-plan-detail` | تفاصيل الخطة | Full plan view, shopping list, cost estimate, customise button |
| `pg-recipes` | الوصفات | 100 Egyptian recipes, searchable + filterable by category and tag |
| `pg-followup` | المتابعات | All follow-up sessions across all patients |
| `pg-followup-add` | متابعة جديدة | Add or edit a follow-up session |
| `pg-reports` | التقارير | Weight, lab, adherence, and demographic charts |
| `pg-athletes` | الرياضيون | Athlete list |
| `pg-athlete-add` | إضافة رياضي | Athlete form (add / edit) |
| `pg-athlete-detail` | ملف الرياضي | Athlete dashboard, macro calculator, plan history |
| `pg-sports-ai` | خطة رياضية ذكية | AI 7-meal sports nutrition plan generator |
| `pg-competition-prep` | تحضير المسابقات | Competition preparation calculator |
| `pg-peak-week` | أسبوع الذروة | Peak week nutrition planner |
| `pg-smart-generator` | المولّد الذكي | General AI diet plan generator |
| `pg-occasions` | مناسبات خاصة | Ramadan, Eid, and special-occasion plans |
| `pg-seasonal` | موسمية | Seasonal diet recommendations |
| `pg-cost-calc` | حاسبة التكلفة | Weekly grocery cost estimator |
| `pg-smart-alerts` | التنبيهات الذكية | Full smart alert dashboard, drilldown per alert type |
| `pg-lab-protocols` | البروتوكولات السريرية | Clinical protocol viewer — by patient or reference |
| `pg-supplements-db` | المكملات | Supplement search with Egyptian brand names and dosing |
| `pg-symptoms` | الأعراض | Patient symptom log with severity history |
| `pg-food-drug-guide` | تفاعلات الغذاء والدواء | Drug-food interaction reference guide |
| `pg-bc` | Body Composition | Body composition calculator and estimator |
| `pg-settings` | الإعدادات | API key, clinic info, data protection and backup |
| `pg-user-management` | إدارة المستخدمين | Add / edit / remove users (admin only) |

---

## Data Architecture

All data lives in the browser's `localStorage`, namespaced per user so multiple practitioners can share one device without data mixing.

```
localStorage
├── clinic_users          →  User[]        (all accounts — shared across users)
├── clinic_snapshots      →  Snapshot[]    (backup system — up to 7 snapshots)
├── anthropic_api_key     →  string
├── dietary-draft         →  object        (patient form autosave)
│
├── {uid}_patients        →  Patient[]
├── {uid}_followups       →  Followup[]
├── {uid}_athletes        →  Athlete[]
└── {uid}_symptoms        →  SymptomEntry[]

sessionStorage
└── clinic_session        →  User          (current login session)
```

`{uid}` is the logged-in user's `id` string. For the default admin it is `'admin_hanygamal'`. It falls back to `'default'` if no session is active.

---

## Key Data Structures

### Patient object (abridged)

```js
{
  id          : number,
  name        : string,
  phone       : string,
  age         : number,
  gender      : 'ذكر' | 'أنثى',
  weight      : number,          // kg
  height      : number,          // cm
  goal        : string,          // 'تخسيس' | 'تثبيت' | 'زيادة وزن' | ...
  activity    : string,          // multiplier '1.2' – '1.9'
  diseases    : string[],
  medications : [{ name, dose, frequency }],
  symptoms    : string[],
  planId      : number | null,   // assigned preset plan
  savedDietPlans : SavedDietPlan[],
  labs        : { glucose, hba1c, chol, ldl, hdl, trig,
                  creat, urea, gfr, uric, alt, ast, ggt,
                  tsh, t3, t4, hgb, ferr, vitd, b12, ... },
  status      : 'نشط' | 'متوقف' | 'مكتمل',
  createdAt   : ISO string,
  updatedAt   : ISO string
}
```

### SavedDietPlan object

```js
{
  title       : string,
  type        : 'ai' | 'manual' | 'preset-customized',
  sourceId    : number | undefined,   // DIET_PLANS id if copied from a preset
  targetCal   : number,
  supplements : string,
  notes       : string,
  water       : string,
  savedAt     : ISO string,
  meals       : [{
    time         : string,       // e.g. 'وجبة الإفطار (7 صباحاً)'
    icon         : string,       // emoji
    name         : string,       // meal description
    items        : string[],     // ← editable source of truth for food composition
    ingredients  : string,       // items.join(' • ') — display cache only
    cal          : number,
    protein      : number,
    carbs        : number,
    fat          : number,
    alternatives : [{ name, cal, protein, carbs, fat, ingredients }]
  }]
}
```

> `items[]` is the editable unit. `ingredients` is a derived display string — always keep both in sync when saving.

### Preset plan (DIET_PLANS entry)

```js
{
  id          : number,          // unique, never reuse
  title       : string,
  category    : string,
  subcategory : string,
  calories    : number,
  protein     : number,          // grams
  carbs       : number,
  fats        : number,
  conditions  : string[],        // disease / goal tags for auto-matching
  meals       : [{ type, name, alt, cal, p, c, f }],
  supplements : string,
  shopping    : string,
  notes       : string,
  duration    : string,
  water       : string
}
```

> `DIET_PLANS[]` is **immutable at runtime**. Customisations are always stored as deep copies in `patient.savedDietPlans`. Never write directly to `DIET_PLANS`.

---

## Authentication

```
Admin constants (hard-coded):
  ADMIN_EMAIL = 'hanygamal204@gmail.com'
  ADMIN_PASS  = 'Hany@1976'
  ADMIN_ID    = 'admin_hanygamal'

Password hashing:
  btoa(unescape(encodeURIComponent(password + '_hg_clinic_salt')))
```

**`bootstrapAdmin()` IIFE** — runs synchronously on every page load. It ensures the admin account in `clinic_users` always has the correct password hash, role, and email. If the record is missing it creates it; if it exists but has drifted it patches it. This makes the system self-healing.

**`window.__auth`** — public API used by all UI code:

```js
window.__auth.login(email, password)  → { success, user, error }
window.__auth.logout()
window.__auth.getSession()            → User | null
window.__auth.addUser(userData)
window.__auth.changePassword(id, newPass)
window.__auth.changeRole(id, newRole)
window.__auth.removeUser(id)
```

---

## AI Integration

### Setup
1. Navigate to **الإعدادات** → enter your Anthropic API key (`sk-ant-api03-...`)
2. The key is stored in `localStorage` under `anthropic_api_key`
3. When running inside **claude.ai**, the key is optional — requests are proxied automatically

### Patient diet plan generation
- **Endpoint:** `POST https://api.anthropic.com/v1/messages`
- **Model:** `claude-sonnet-4-20250514`
- **Prompt inputs:** calculated TDEE, macro targets, disease list, goal, food preferences, meal count, free-text notes
- **Expected output:** structured JSON with 5–7 meals, per-meal food items and macros, alternatives, supplements, and patient notes
- **After generation:** every meal and food item is fully editable before saving to the patient record

### Sports nutrition plan generation
- Separate prompt optimised for the athletic population
- Inputs: sport, training intensity, body weight/composition, goal
- Output: 7-meal plan with pre-workout, intra-workout, and post-workout meal targeting

### Error handling
All API calls are wrapped in `try/catch`. Missing or invalid keys surface a toast message guiding the user to Settings. JSON parsing strips markdown fences before calling `JSON.parse()`.

---

## Diet Plan System

### Customisation flow

```
DIET_PLANS[]                         ← read-only, embedded in HTML
       │
       │  customizePlanForPatient(planId, patientId)
       ▼
deep copy + format conversion
       │
       ▼
patient.savedDietPlans[]             ← per-patient, fully editable, in localStorage
```

`customizePlanForPatient()` converts the preset meal format (`{type, name, alt, cal, p, c, f}`) into the `SavedDietPlan` format (`{time, items[], protein, carbs, fat, ...}`) and deep-copies all data. The original plan is never touched.

### Inline plan editor
`openSavedPlanEditor(pi)` slides open an editor panel directly inside the saved plans tab — no modal, no navigation. The panel contains:
- Plan meta fields (title, target calories, supplements, notes)
- Full meals list — each meal shows its food items as pill tags
- Per-meal ✏️ edit button opens a field-per-ingredient editor
- Live macro totals bar recalculates as values change
- "💾 حفظ جميع التعديلات" — saves everything and closes the editor
- "✕ إغلاق" — closes without saving

---

## Data Protection & Backup

### Automatic snapshot triggers

| Trigger | When |
|---------|------|
| App startup | Once per calendar day |
| `savePatients()` calls | Every 10th call automatically |
| Before JSON import | Always |
| Before snapshot restore | Always |
| Before "delete all data" | Always |
| Manual button | On demand from Settings |

Up to **7 snapshots** are kept in `localStorage` under key `clinic_snapshots`. Oldest is auto-purged. Each snapshot contains the full dataset and a metadata header (timestamp, patient count, reason).

### Available operations (Settings → إدارة البيانات)

| Button | Action |
|--------|--------|
| 📤 تصدير نسخة كاملة | Downloads a complete JSON file (all data) |
| 📥 استيراد واستعادة | Upload a JSON file to restore; prompts for merge vs replace |
| 📸 إنشاء نقطة استرداد | Creates an immediate named snapshot |
| ↩ استعادة | Restore from a specific snapshot (auto-snapshots current state first) |
| 📤 (per snapshot) | Export a single snapshot as a standalone file |
| 🗑️ مسح جميع البيانات | 3-step guard: confirm dialog → enter random 4-digit code → auto-snapshot → delete |

The dashboard always shows a mini-bar with the current patient count and the timestamp of the most recent snapshot.

---

## Developer Guide

### Adding a new diet plan
Append to the `DIET_PLANS` array (around line 2400). The `id` must be unique and greater than the current maximum. Plans appear automatically in all selectors, the plan library page, and plan-detail.

### Adding a supplement entry
Append to `EGY_SUPPLEMENTS[]` with fields: `id`, `cat`, `name`, `generic`, `brands[]`, `dose`, `timing`, `indication`, `labs`, `threshold`, `icon`, `color`.

### Adding a new page

```js
// 1. Add HTML container
<div id="pg-yourpage" class="page fadein">...</div>

// 2. Register in PAGE_META
const PAGE_META = {
  ...
  "yourpage": ["عنوان الصفحة", "مسار التنقل"],
};

// 3. Route in nav()
else if(page === "yourpage") { initYourPage(data); }

// 4. Add sidebar + mobile drawer nav items
// 5. Write initYourPage(data) function
```

### Saving patient data correctly
Always read → modify → write. Never bypass `savePatients()` with direct `localStorage.setItem` calls for patient data, since the wrapper handles auto-snapshotting.

```js
const pts = getPatients();
const p   = pts.find(x => x.id == targetId);
if(!p) return;
p.someField = newValue;
savePatients(pts);
```

### Protecting savedDietPlans during form saves
The patient edit form explicitly re-attaches the existing `savedDietPlans` to prevent the form from wiping the patient's custom plan library:

```js
const existing = pts.find(x => x.id == editingPatientId);
if(existing?.savedDietPlans) updatedPatient.savedDietPlans = existing.savedDietPlans;
```

### Passing context through navigation
`nav()` accepts a data payload as the second argument:

```js
nav('patient-detail', patientId, navElement);

// Pass both planId and patientId to plan-detail
// so the customise button knows which patient to target
nav('plan-detail', { planId: 5, patientId: 12 }, null);
```

---

## Version History

| Version | Key Additions |
|---------|--------------|
| v1 | Core patient CRUD, 60 Egyptian diet plans, 100 recipes, BMI/BMR engine, Arabic RTL UI |
| v2 | Recipe detail, drug-food interaction guide, cost calculator |
| v3 | 27 clinical protocols, behavioral scoring, 24h recall, meal timing, printable reports |
| v4 | 15 specialised therapeutic plans (CKD, NAFLD, Crohn's, celiac, keto, IF), Sports Nutrition module |
| v5 | Smart alerts engine, occasions plans, seasonal plans, body composition tools |
| v6 | Claude API integration, Manual Plan Builder, symptom system, meal alternatives, AI plan editing |
| v6.3 | Multi-user auth system (roles, sessions, bootstrap), mobile drawer, user management page |
| v7 | 75 balanced calorie diet plans, dashboard stat fixes |
| v10–v11 | UI/UX polish, mobile optimisation, clinical protocols page, supplements DB page, symptom tracking page |
| **v12** | **Plan customisation** (deep-copy presets to patients without mutating originals), **inline plan editor** (item-level meal editing, live macro recalc, add/delete meals and food items), **full data protection system** (auto-snapshots, manual checkpoints, JSON export/import, 3-step deletion guard, dashboard backup bar) |

---

*Built by Dr. Hany Gamal — Therapeutic & Sports Nutrition Specialist*  
*Single-file · Arabic RTL · Offline-first · Zero runtime dependencies*
