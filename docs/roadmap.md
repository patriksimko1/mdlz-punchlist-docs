# Roadmap

Items are loosely ordered by priority. None are committed dates — this is a living list.

## Now (active backlog)

### R-001: Ship the import filter fix
The D-OR-F-OR-G AND I-OR-K-OR-N rule is specified but not yet in production code. See `docs/excel-import.md`.

### R-002: Port Dashboard widgets from draft to React
- Date / day / week card
- Mini calendar with deadline markers
- Quick stats grid (Zajtra termín / Aktívne projekty / Closure / Online)
- All exist in `DRAFT_MOBIL_FULL.html`. Port the data binding to live Supabase queries.

### R-003: Swap title order on every contextual screen
Project name BOLD UPPERCASE on top, page type small subtitle below. Already done on KPI and Dashboard headers — verify and apply to remaining screens.

### R-004: Add EXPORT label to mobile Punch List export button
Currently icon-only. Change to `⬇️ EXPORT` per `docs/ux-rules.md`.

---

## Next (planned, not started)

### R-101: Desktop responsive layout
Implement a left sidebar layout at ≥1024 px breakpoint per the `DRAFT_DESKTOP_FULL.html` design:
- Fixed left sidebar (MDLZ purple gradient) with nav items
- Top bar with global search + project switcher + live indicator
- Multi-column dashboard
- Wide table view for Punch List with all 14 MDLZ columns
- Modal overlays instead of bottom sheets at desktop width

Same React codebase, responsive via media queries. Mobile remains bottom-nav.

### R-102: Project Detail screen
A dedicated screen per project with tabs:
- Overview (KPIs scoped to project)
- Punch Items (table view)
- Files (exports, photos)
- Activity (changes feed)

Use existing data only — don't add new fields.

### R-103: Activity Log writes
The `activity_log` table exists but the app doesn't write to it. Add:
- On punch create / update / delete → insert one row
- Activity Log overlay in Settings reads these rows
- Display in chronological feed

### R-104: Import wizard "step 4 — Import"
Currently wizard goes Upload → Map → Preview → Import. The Import step is implicit (button click); add an explicit progress / result step that shows "X imported, Y skipped" before returning to Dashboard.

### R-105: Project Leader as a true filter
Currently the leader filter on KPI is a simple text match. Make it slightly more robust:
- Trim and normalize whitespace
- Suggest existing leaders as autocomplete in the project form

---

## Later (ideas, not committed)

### R-201: Round-trip Excel update import
Re-import a previously exported Excel and update existing punches by `(project_id, punch_number)` match. Risk: merge conflicts, who wins. See `docs/decisions.md` D-009 and `docs/excel-export.md` Stable ID section.

### R-202: Push notifications for deadlines
Send a push when a punch deadline is tomorrow. Requires service worker push setup + Supabase function to schedule. Non-trivial.

### R-203: Custom KPI per project
Allow PMs to define a custom KPI threshold (e.g. "alert if At Risk > 5"). Most PMs probably don't want this — verify demand before building.

### R-204: Tauri `.exe` distribution
Build the existing `src-tauri` config and produce a signed Windows installer. Defer until MDLZ IT demands a non-browser install path.

### R-205: SSO via Microsoft / Azure AD
Lets MDLZ employees sign in with company credentials. External contractors stay on email+password. Coordinate with MDLZ IT.

### R-206: Settings screen in production app
A real Settings tab with profile, password change, theme, language, notifications. Currently designed in mobile draft but not in code.

### R-207: Offline write support
Cache writes in IndexedDB and sync when network returns. Hard to do correctly — adds bug risk. Defer until field users report repeated connectivity issues.

### R-208: Multi-photo per punch
Currently one photo per punch. Some defects need multiple angles. Add a `photo_urls TEXT[]` column? Or a separate `punch_photos` table? Decide if/when asked.

### R-209: PDF report export
A formatted PDF report (different from the Excel) for sharing with non-MDLZ stakeholders. Generated client-side via `pdf-lib` or `jspdf`.

---

## Won't Do (reject if requested)

These have been considered and rejected for being out of scope:

- ❌ CAPEX or cost tracking
- ❌ Gantt or schedules
- ❌ Approval workflows ("punch must be approved by 2 people before completed")
- ❌ Supplier scorecards / supplier KPIs
- ❌ Multi-tenant SaaS architecture
- ❌ Email digest sending
- ❌ Document management (uploading specs, drawings unrelated to punches)
- ❌ Risk register
- ❌ Project icon picker (D-012 — caused outage)
- ❌ Dark mode (no demand, would double the CSS surface area)

Reject these promptly and politely with reference to `docs/project.md` "What This App Is Not".

---

## Tracking

There is no formal ticketing system. This file IS the backlog. Move items between sections as priorities shift. Add a date and a one-line "Done because…" when removing.
