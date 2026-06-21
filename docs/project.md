# Project Overview — MDLZ PunchList

## Purpose

A field tool for MDLZ Project Engineers to capture, track, and report **punch items** during equipment FAT (Factory Acceptance Test) and SAT (Site Acceptance Test). Replaces the manual flow of editing a shared Excel file on a laptop in the factory.

The application centers on a single artifact: the **MDLZ standard FAT+SAT Punch List Excel template** (`Silo_For_Fat_-_Punch_List.xlsx`). The app must:

1. Read existing punch lists from that template (Excel import → DB).
2. Let engineers add new punch items with photos in the field (DB + Storage).
3. Show KPIs to PMs (DB → aggregated views).
4. Export back to the same Excel format for MDLZ stakeholders (DB → Excel with dropdowns + photos).

## Primary Users

- **Project Engineer (PE):** owner of punches, in the field, on a mobile phone. Captures photos, writes issue/action.
- **Project Manager (PM):** reviews KPIs on desktop, switches between projects, exports reports.

Both roles use the same accounts and same data. There is no admin role beyond Supabase project owner.

## Primary Use Cases

1. Create a new project (FAT or SAT) for a piece of equipment.
2. Add a punch item: photo, location on equipment, issue, action needed, who is responsible, deadline.
3. Browse the punch list, filter by status/priority/section.
4. See KPI dashboard for a project or across all projects.
5. Export the project to an MDLZ-formatted Excel with photos embedded.
6. Import an existing Excel punch list to bootstrap a new project.

## What This App Is Not

Reject any of these if they come up as requirements:

- ❌ CAPEX tracking
- ❌ Cost tracking
- ❌ Gantt charts or schedules
- ❌ Approval workflows
- ❌ Supplier KPI dashboards
- ❌ E-mail notifications
- ❌ Document management
- ❌ Risk register
- ❌ Multi-tenant SaaS

If a feature feels like project management, it does not belong here.

## Key Constraint: MDLZ Excel Template

The Excel template is non-negotiable. Column layout, dropdown values, header row position (row 4), and the use of column E for embedded photos are all dictated by the MDLZ standard. The app conforms to the template, not the other way around. See `docs/excel-import.md` and `docs/excel-export.md`.

## Naming

- Application: **MDLZ PunchList**
- Repo: `sitesync-punchlist` (legacy name, kept to avoid breaking the Vercel hookup)
- Production URL pattern: `https://<vercel-project>.vercel.app`
- Past names to recognize in old chats: "SiteSync", "SiteSync MDLZ PunchList" — these are obsolete. Use only **MDLZ PunchList**.

## Team Size and Scale

- ~1–10 users per Supabase project
- ~1–20 projects per user
- ~20–100 punch items per project
- ~80% mobile usage in the field, ~20% desktop for PM review

The app should perform well at this scale without optimization. If a feature needs caching, denormalization, or background jobs to work — it is too complex for this product.
