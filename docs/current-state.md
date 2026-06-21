# Current State Snapshot

> Snapshot as of the documentation extraction date. Update when significant changes ship.

## Production Status

- **Live:** yes, deployed to Vercel
- **Used by:** owner (Patrik K., Project Engineer) — primary user. A small team of collaborators may access via invitation.
- **Stability:** working except for the known import filter issue (KI-001).
- **Data integrity:** ~3 real projects in DB; no destructive incidents recorded.

## Implemented Features

See `docs/features.md` for the full inventory. Headline status:

✅ **Working:**
- Email+password auth with session persistence
- Project CRUD (no edit screen yet)
- Punch item CRUD with photos
- Excel export with photos, dropdowns, autofilter, frozen header
- KPI screen with project switcher (arrows + ALL PROJECTS), drill-down, Leader filter, section bar chart with abbreviations
- Realtime live sync + presence avatars
- PWA install on Android / iPhone / Windows

⚠️ **Partially working / has known issues:**
- Excel import (filter too loose — fix specified, not yet shipped)
- Dashboard widgets (calendar / quick stats — in draft, not in app)
- Title order on some screens (mixed — KPI fixed, others to verify)

📋 **Designed, not implemented:**
- Desktop sidebar responsive layout
- Project Detail screen with tabs
- Activity Log writes (table exists, no insert path)
- Settings screen
- Tauri `.exe` distribution

## Current Architecture

Single-page React app (Vite), no router, single-file UI in `src/App.jsx`, library code in `src/lib/{supabase,db,excelExport}.js`.

Supabase: 4 tables (`projects`, `project_members`, `punch_items`, `activity_log`), all RLS-protected, one Storage bucket (`punch-photos`, public), realtime enabled on `punch_items` and `project_members`.

Vercel auto-deploys from GitHub `main`. No CI tests. No staging.

See `docs/architecture.md` for detail.

## Known Limitations

### Functional
- Photos imported from Excel are not extracted (engineer must re-capture).
- No offline write — captures require network.
- No project edit screen (must use direct DB or re-create).
- No password reset flow (owner contact required).
- Activity log table exists but app doesn't write to it.

### Scale
- Tested with ~50 items per project; no performance issues observed.
- Real-time list refresh uses full re-fetch; would lag with >500 items per project.
- ExcelJS is eagerly bundled (~250 KB gzip total bundle); fine for current use.

### UX gaps vs designed drafts
- Dashboard lacks calendar, date card, quick stats grid
- Punch List on mobile uses old title order in some places
- Export button is icon-only on some screens (should have label)
- No project-leader autocomplete

## Current Priorities (in rough order)

1. **Ship the import filter fix** (KI-001 → R-001) — every import is broken until then.
2. **Port Dashboard widgets** from `DRAFT_MOBIL_FULL.html` to React (R-002).
3. **Verify title order** on all screens (R-003).
4. **Add EXPORT label** to mobile button (R-004).
5. **Desktop responsive layout** when above are stable (R-101).

See `docs/roadmap.md` for the full list and items beyond.

## Open Improvements (deferred but tracked)

- Project Detail screen with Overview/Files/Activity tabs (R-102)
- Activity Log writes (R-103)
- Import wizard explicit "Step 4 — Import" progress UI (R-104)
- Round-trip Excel update (R-201)
- Push notifications (R-202)

## Technical Debt

| Item | Severity | Notes |
|------|----------|-------|
| `react-router-dom` in package.json, unused | LOW | Safe to remove; no urgency |
| `App.jsx` ~965 lines | LOW | Re-evaluate at ~2000 |
| Inline CSS in many components | LOW | Could move to styles.css; not urgent |
| No automated tests | MEDIUM | Acceptable at current scale; revisit if team grows |
| Realtime relies on full list re-fetch | LOW | Optimize only if profiling shows lag |
| Photos public-read | MEDIUM | Acceptable per D-007; switch to signed URLs if a customer asks |

## Production Readiness

For the current scope and scale: ✅ production-ready, with one critical bug to fix (import filter).

For broader deployment (more users, multiple environments, audit requirements): would need staging environment, automated tests, error tracking, custom domain, formal backup verification.

## Operational Snapshot

- **Deploys per week:** roughly 1–3 during active iteration; 0 during steady state
- **Active users:** 1–5
- **Storage usage:** well under free tier (<1 GB)
- **DB size:** well under free tier (<500 MB)
- **Vercel bandwidth:** well under free tier

## File Inventory (current code)

```
src/App.jsx                 965 lines    all screens
src/lib/db.js               202 lines    CRUD, photos, realtime, presence, import
src/lib/excelExport.js      173 lines    export + import + dropdown constants
src/lib/supabase.js           9 lines    createClient
src/main.jsx                  8 lines    mount
src/styles.css           ~600 lines     MDLZ purple theme
supabase/schema.sql         156 lines    tables, RLS, trigger, storage, realtime
public/icon-192.png                      generated PWA icon
public/icon-512.png                      generated PWA icon
src-tauri/tauri.conf.json    33 lines    optional Windows .exe wrapper config
index.html                   17 lines    Vite entry
package.json                              dependencies
vite.config.js                            VitePWA plugin
vercel.json                               SPA rewrites
```

## What to do first when picking this project up

If you're a fresh Claude chat:
1. Read `CLAUDE.md`
2. Read this file
3. Read `docs/known-issues.md` (KI-001 may still be open)
4. If user has a specific request, follow `docs/playbook.md` workflow
5. If user hasn't said what they want, ask: "Posledný známy stav je KI-001 open. Mám sa pustiť do toho, alebo máte iné prioritu?"
