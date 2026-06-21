# Change Log

Chronological log of significant changes during the project's life. Dates are approximate where source history is incomplete.

## June 2026

### App rename SiteSync → MDLZ PunchList
- UI titles, PWA manifest, app icon label, browser title, `wb.creator` metadata all changed
- Old "SiteSync" name appears only in legacy repo name (`sitesync-punchlist`) and historical commits — do not "fix" the repo name

### Removed `project_icon`
- Reason: caused production outages because the column was in code but not in live DB
- Removed from: `App.jsx` (PROJECT_ICONS const, icon picker grid, NewProjectForm state, project card render, KPI switcher), `db.js` (select clauses), `schema.sql`
- Owner explicitly confirmed: icon was unnecessary
- See `docs/decisions.md` D-012

### Added `project_leader`
- New text field on projects
- Safe migration: `alter table projects add column if not exists project_leader text;`
- Displayed on project cards
- Filterable on KPI screen

### KPI improvements
- Added ◀ ▶ arrows around project switcher
- Added ALL PROJECTS virtual selection
- Added Project Leader filter (ALL LEADERS / per-leader)
- Made KPI cards tappable → drill into matching punches
- Status rows clickable for drill-down
- Section bars clickable for drill-down

### Section bar chart
- Switched from showing section numbers (`3.`, `8.`) to English short abbreviations (ELE, MECH, QUAL, OPS, TRAIN, SHIP, SPEC)
- Now shows count above bar, abbreviation below
- Only renders sections with ≥1 punch (no empty bars)

### Excel export improvements
- Added data validation dropdowns on columns C, I, J, K, M, N
- Added AutoFilter on header row
- Added frozen pane below row 4
- Status dropdown switched to full MDLZ 6-value set
- Added UNTIL WHEN dropdown
- Embedded photos verified working with `editAs: 'oneCell'`

### Excel import filter specified (not yet shipped)
- Rule: (D OR F OR G non-empty) AND (I OR K OR N non-empty)
- Validated against canonical file: yields 38 real punches vs old 80 garbage rows
- See `docs/excel-import.md`

### Realtime publication migration documented
- Need: `alter publication supabase_realtime add table punch_items;` (and project_members)
- Idempotent pattern with `do $$ begin … exception when duplicate_object then null; end $$;`

### Supabase key naming change handled
- New "Publishable key" (`sb_publishable_...`) mapped to existing `VITE_SUPABASE_ANON_KEY` env var
- Documented in deployment.md

### Mobile draft created
- `DRAFT_MOBIL_FULL.html` — full clickable mobile prototype
- Includes Login, Projects, New Project, Dashboard, Punch List, New Punch, KPI, Import, Settings + overlays for Detail, Notifications, Drill, Project Selectors, Activity Log, Import Preview
- Used as design source for porting to React

### Desktop draft outlined
- `DRAFT_DESKTOP.html` — left-sidebar dashboard layout, 7 KPI cards, donut chart, recent table, projects overview
- Inspired by owner's ChatGPT visualization
- Full desktop prototype not yet built but specified

### Windows install path documented
- Primary: PWA install via Edge/Chrome "Install as app"
- Secondary: Tauri `src-tauri/` config for native `.exe`/`.msi` (requires Rust toolchain, deferred)
- Guide written: `WINDOWS_A_MOBIL.md`

---

## Earlier (May–June 2026)

### Initial deploy
- Repo created
- Supabase project provisioned
- Vercel hooked up to GitHub `main`
- First successful end-to-end: login → create project → add punch with photo → export Excel

### Real-time + presence added
- `subscribePunches(projectId, onChange)` for live updates
- `joinPresence(projectId, user, onSync)` for online avatars

### MDLZ standard alignment
- Dropdown values pulled from the `Dropdowns` sheet of `Silo_For_Fat_-_Punch_List.xlsx`
- Corrected: Priority full-text values, Section 10-item list, Company MDLZ/Supplier, Until When categories

### "Comment if not possible" field added with info button
- Field on form maps to column O in Excel
- Info button (i) toggles explanation box with real example from owner's file
- See `docs/business-rules.md` UX rule for info pattern

---

## Maintenance pattern going forward

Add an entry here for any change that:
- Modifies schema
- Changes user-facing behaviour
- Resolves a known issue
- Adds or removes a feature

One-line entries are fine. Don't write essays — keep it scannable.
