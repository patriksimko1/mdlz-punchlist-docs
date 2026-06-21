# CLAUDE.md — MDLZ PunchList project memory

> **START HERE.** This file is the entry point for every new Claude chat. Read it fully before touching anything in this repo.

---

## 1. Project Overview

**MDLZ PunchList** is a Progressive Web App (PWA) used by Mondelēz (MDLZ) Project Engineers and Project Managers to track Factory Acceptance Test (FAT) and Site Acceptance Test (SAT) punch items during equipment commissioning.

**What it is:** a simple punch-list tool with photos, KPIs, and Excel round-tripping that conforms to the MDLZ standard punch-list template.

**What it is not:** project management software. No CAPEX, no Gantt, no schedules, no approval workflows, no supplier KPI dashboards, no e-mail notifications.

Single owner: Patrik K. (Project Engineer). Single deployment target: a small team using one Vercel URL + one Supabase project.

---

## 2. Technology Stack

| Layer | Technology |
|------|-----------|
| Frontend | React 18 + Vite + JSX (no TypeScript) |
| Styles | Plain CSS in `src/styles.css` — MDLZ purple theme |
| Backend | Supabase (PostgreSQL + Auth + Storage + Realtime) |
| Excel | ExcelJS (read + write `.xlsx`) |
| Photos | Supabase Storage bucket `punch-photos` (public) |
| Hosting | Vercel (auto-deploy from GitHub `main`) |
| Mobile | PWA installable via "Add to Home Screen" |
| Windows | PWA via Edge/Chrome "Install as app" (primary); Tauri config available for `.exe`/`.msi` (secondary) |

Do **not** add new dependencies unless absolutely required. Do **not** introduce TypeScript, Next.js, Redux, Tailwind, shadcn, or any framework migration.

---

## 3. Critical Rules — read every time

1. **Never rewrite working functionality.** Auth, Supabase CRUD, photo upload, realtime, and Excel export are all working. Touch only what's broken or what the user explicitly asks to change.
2. **Prefer minimal safe changes.** Edit the smallest unit possible. One concern per change.
3. **Analyze before coding.** Read the relevant `docs/*.md` files first. Then read the actual code (`grep`, `view`). Only then propose a plan.
4. **Explain the plan before implementation.** State files touched, SQL changes, and risks. Wait for user approval on non-trivial work.
5. **Preserve the database structure.** Never `DROP`, never rename columns. Schema changes go via `alter table ... add column if not exists ...` migrations only.
6. **Preserve Excel compatibility.** The exported `.xlsx` must remain a drop-in replacement for the original MDLZ template (columns B–O, dropdown validations, photos in column E).
7. **Run validation before finalizing.** Use esbuild bundle check (`/home/claude/.npm-global/lib/node_modules/tsx/node_modules/@esbuild/linux-x64/bin/esbuild src/main.jsx --bundle --format=esm --external:react --external:react-dom --external:react-dom/client --external:@supabase/supabase-js --external:exceljs --external:file-saver --jsx=automatic --outfile=/tmp/b.js`). Confirm clean bundle before shipping.
8. **Slovak communication.** The user (Patrik) communicates in Slovak. UI text is mostly Slovak. Replies are Slovak, technical and direct.
9. **No `project_icon`.** This column was removed and must stay removed. It caused production outages. See `docs/known-issues.md`.

---

## 4. User Preferences (stable, observed across many sessions)

- **The product is Punch List Management, NOT Project Management Software.** Reject scope creep toward PM features.
- **Responsible Company > Responsible Person.** Company (MDLZ vs Supplier) is the primary accountability axis.
- **Simple UX over feature completeness.** When in doubt, remove rather than add.
- **Evolutionary changes over refactoring.** Modify in place. Do not "rewrite for clarity."
- **Mobile-first but desktop-required.** Same codebase, responsive. Sidebar for ≥1024 px, bottom nav for mobile.
- **MDLZ Excel template is the source of truth.** Dropdown values, status names, column structure — all defined by the standard, not by us.
- **Direct, practical answers.** No long preambles. Show the change, explain why, move on.

---

## 5. Workflow for every new chat

**See `docs/start-new-chat.md` for the exact step-by-step workflow.** Short version:

1. Read this file (`CLAUDE.md`).
2. Read `docs/start-new-chat.md`.
3. Read `docs/current-state.md` for orientation.
4. Read the topic-specific doc (`docs/excel-import.md`, `docs/kpi-system.md`, etc.).
5. Read the actual code (don't trust docs over code; flag any drift).
6. Explain your understanding back to the user in 3–5 sentences.
7. Propose a plan (files, SQL, risks).
8. Wait for approval if change is non-trivial.
9. Implement minimally.
10. Validate (esbuild bundle, syntax check, manual trace).
11. Summarize what changed.

See `docs/playbook.md` for the full development playbook and `docs/start-new-chat.md` for the entry checklist.

---

## 6. Where to find what

| Question | File |
|----------|------|
| **First-time setup for a new chat** | **`docs/start-new-chat.md`** |
| What does this app do? | `docs/project.md` |
| What's the current state of the code? | `docs/current-state.md` |
| What are the business rules? | `docs/business-rules.md` |
| How does Excel import work? | `docs/excel-import.md` |
| How does Excel export work? | `docs/excel-export.md` |
| How are KPIs calculated? | `docs/kpi-system.md` |
| What's the architecture? | `docs/architecture.md` |
| What are the UX rules? | `docs/ux-rules.md` |
| What features exist? | `docs/features.md` |
| What's broken? | `docs/known-issues.md` |
| Past decisions and reasoning? | `docs/decisions.md` |
| What's planned next? | `docs/roadmap.md` |
| How to deploy? | `docs/deployment.md` |
| How to test changes? | `docs/testing.md` |
| What changed when? | `docs/change-log.md` |
| Sample prompts that worked | `docs/prompts.md` |
| Reusable analysis recipes | `.claude/skills/*.md` |

---

## 7. What is off-limits

- Modifying `auth` flow without explicit request
- Changing the Supabase schema without an explicit migration plan
- Adding new npm packages without justification
- Touching `excelExport.js` column layout (B–O is fixed by MDLZ)
- Adding scope: cost tracking, Gantt, approval, e-mail
- Refactoring "for clarity"
- Renaming files
