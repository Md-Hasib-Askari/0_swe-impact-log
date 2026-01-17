# SWE Impact Log

Private, long-term engineering work log focused on **business impact**, not tasks.

## Purpose
- Build strong, evidence-backed CV bullets
- Prepare for behavioral + system design interviews
- Track growth from intern → senior engineer

## Rules
- One entry per meaningful unit of work (feature, fix, refactor, design)
- Impact > implementation details
- Numbers whenever possible (estimates allowed)
- No confidential or proprietary information

## How to Use
1. Run `LogGenerator` app to create a new YAML log entry
```
cd swe-impact-log-generator
npm install
npm run dev
```
or visit the deployed version: https://swe-impact-log-generator.vercel.app/

2. Create a new file under the appropriate year/quarter
3. Fill it within 24 hours of completing work
4. Periodically distill best work into `/resume/bullets.md`

## 📁 Folder Usage (Quick Rules)

This repo tracks work from **raw execution → interview-ready output**.  
Each folder has a single purpose.

---

### `time-based-log/YYYY/QX/` — Time-Based Log (PRIMARY)
**Use this first. Always.**

- One file per meaningful unit of work
- Full details: context, decisions, impact
- Source of truth for your career history

> If it didn’t happen in time, it doesn’t exist.

---

### `projects/` — Project Narrative
**Use only for summaries.**

- Explains how multiple entries form a system
- References files in `time-based-log/YYYY/QX/`
- No daily logs, no duplication

> Projects explain patterns, not timelines.

---

### `interview/` — Interview Stories
**Output only.**

- Polished stories you can say out loud
- Behavioral + system design narratives
- Written after logging work

> If you’d say it in an interview, it belongs here.

---

### Correct Flow
```

Work → time-based-log/YYYY/QX/ → projects/ → interview/ → resume/

```

**Rule to remember:**  
**Time logs. Projects explain. Interviews sell.**

Got it. Here’s a **tiny, concrete demo** that shows **exactly how one piece of work flows through the system**.
Read this once and you’ll never be confused again.

---

# Simple Demo: One Work Item, Three Folders

### Scenario

You implemented **order validation** in the **Foodio** backend.

---

## 1️⃣ Time-based log (ALWAYS FIRST)

**File**

```
2026/Q1/2026-01-15-order-validation.md
```

**Content (shortened)**

```md
---
id: 2026-01-15-order-validation
date: 2026-01-15
project: foodio
title: Order Creation & Validation Workflow
workType: Feature
ownershipLevel: PrimaryOwner
impactArea: [Backend, Database]
complexityLevel: High
deploymentStatus: DeployedToProduction
interviewSignal: [SystemDesign, Tradeoffs]
---

## One-Line Summary
Implemented strict order validation to prevent invalid menu items.

## Business Context
Invalid orders caused failed fulfillment and manual fixes.

## Resume-Ready Bullet
> Built a transactional order validation workflow in NestJS, preventing invalid orders.
```

✅ This is the **source of truth**.

---

## 2️⃣ Project narrative (OPTIONAL, LATER)

Only because Foodio has **multiple entries**.

**File**

```
projects/foodio/order-workflow.md
```

**Content**

```md
# Foodio – Order Workflow

The order system was designed to ensure data consistency and predictable behavior
under time constraints.

## Key Decisions
- Strict pre-validation of menu items
- Transactional order creation

## Related Work
- 2026/Q1/2026-01-15-order-validation.md
- 2026/Q1/2026-01-18-order-refactor.md
```

❗ No duplication. Just explanation + links.

---

## 3️⃣ Interview story (ONLY WHEN NEEDED)

**File**

```
interview/system-design.md
```

**Content**

```md
## Designing a Reliable Order Workflow

**Situation:** Orders could be created with invalid menu items.  
**Action:** Designed a validation-first, transactional workflow.  
**Result:** Eliminated inconsistent orders and reduced manual fixes.

**Trade-off:** Chose strict rejection over partial orders for predictability.
```

This is what you **say out loud**.

---

## The Flow (Burn This In)

```
Did the work
  ↓
Logged in time-based-log/2026/Q1/   ← mandatory
  ↓
Summarized in projects/ (optional)
  ↓
Rehearsed in interview/ (when applying)
```

---

## One-line takeaway

* **time-based-log/YYYY/QX/** → what actually happened
* **projects/** → how pieces fit together
* **interview/** → how you sell it