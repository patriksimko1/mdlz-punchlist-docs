# Known Issues

## Open Issues (need fixing)

### KI-001: Excel import filter too loose

**Symptom:** Importing the canonical `Silo_For_Fat_-_Punch_List.xlsx` produces ~80 fake punches including rows labelled "PROJECT INFORMATION", "FORMAL QUOTATION", "PO NUMBER", "[object Object]".

**Root cause:** `parseExcelFile` in `src/lib/excelExport.js` currently only checks `if (!issue && !loc && !idVal) continue` — too permissive.

**Specified fix (not yet shipped):** Apply the D-OR-F-OR-G AND I-OR-K-OR-N rule from `docs/excel-import.md`. After fix, the same file yields exactly 38 valid punches (rows 5–42).

**Impact:** HIGH — every import is broken until this lands.

---

### KI-002: Dashboard widgets in drafts, not in app

**Symptom:** Dashboard in production shows only KPI strip and ring. Calendar widget, day/week display, quick-stat tiles exist in `DRAFT_MOBIL_FULL.html` but are not in the React code.

**Plan:** Port from draft to `DashboardScreen` in `App.jsx`. See `docs/roadmap.md`.

**Impact:** LOW — cosmetic gap, app still functions.

---

### KI-003: Punch List title still shows "Punch List" big, project name small

**Symptom:** Some screens still show the page name first and the project name as subtitle, opposite of the UX rule.

**Specified fix:** Swap so project name is BOLD UPPERCASE on top, page name small below. Done in some places (KPI, Dashboard) but check List and New Punch in current code.

**Impact:** MEDIUM — usability.

---

### KI-004: Export button on mobile is icon-only

**Symptom:** On the Punch List header, export is a `⬇️` icon with no label.

**Specified fix:** Use `⬇️ EXPORT` button style from drafts.

**Impact:** LOW.

---

## Resolved Issues (for reference)

### KI-R01: `project_icon` column not found

**Was:** Every project creation and Excel import failed with `"Could not find the 'project_icon' column of 'projects' in the schema cache"`.

**Cause:** Code referenced `project_icon` but the live DB didn't have that column (schema was applied before the column was added).

**Fix:** Remove `project_icon` entirely from code, schema, and UI. See `docs/decisions.md` D-012.

**Status:** RESOLVED. Do not reintroduce.

---

### KI-R02: Supabase key naming changed

**Was:** Supabase deprecated "anon public" naming and renamed to "Publishable key" (`sb_publishable_...`). Owner copied the wrong key (Secret) and the frontend failed silently.

**Fix:** Use Publishable key, map to `VITE_SUPABASE_ANON_KEY`. See `docs/decisions.md` D-025.

**Status:** RESOLVED.

---

### KI-R03: Supabase SQL "policy already exists" error

**Was:** Re-running `schema.sql` against a DB that already had policies failed with `policy "view own/member projects" for table "projects" already exists`.

**Cause:** Policies were not idempotent.

**Fix:** Apply only minimal diff migrations on existing DBs:
```sql
alter table projects add column if not exists project_leader text;
do $$ begin alter publication supabase_realtime add table punch_items;
exception when duplicate_object then null; end $$;
do $$ begin alter publication supabase_realtime add table project_members;
exception when duplicate_object then null; end $$;
```

For new DBs, run the full `schema.sql` once.

**Status:** RESOLVED via documentation pattern.

---

### KI-R04: Realtime / Online users not visible

**Was:** No avatars showing under "Online now" even when multiple devices were logged in.

**Cause:** Two causes:
1. Realtime publication for `punch_items` was never added (`alter publication supabase_realtime add table punch_items`).
2. Owner was alone — one device = one user shown.

**Fix:** Run the publication migration. Educate owner about presence semantics. See `docs/decisions.md` D-024.

**Status:** RESOLVED. Mind that presence is real-only — no fake avatars.

---

### KI-R05: Old `Punch List` title showed JN/MK/PH avatars

**Was:** Owner reported JN/MK/PH avatars under "3 kolegovia online" but couldn't see them in the live app.

**Cause:** Those avatars were demo data from old test prototype HTML, not from the production React app.

**Fix:** Communication — clarify that drafts use demo data; live app shows real Supabase presence.

**Status:** RESOLVED via documentation.

---

### KI-R06: Section bar chart showed numbers instead of names

**Was:** Bar chart x-axis showed `3`, `8`, `6` etc. (from `section.split('.')[0]`).

**Fix:** Use `SECTION_ABBR` map and `abbr(s)` helper. Now shows `ELE`, `TRAIN`, etc.

**Status:** RESOLVED in code. May still appear in production until next deploy.

---

### KI-R07: Vercel build errors after drag-and-drop

**Was:** Two Vercel builds in a row marked `Error` after owner uploaded changes.

**Cause:** Either incomplete uploads (some files missed) or an interim broken commit. The next successful upload superseded them.

**Fix:** Always check that all changed files are uploaded together. Validate with esbuild before pushing.

**Status:** RESOLVED.

---

## Operational Cautions (not bugs but recurring patterns)

### OC-001: Schema drift

If new fields are added to `projects` or `punch_items`, the code expects them but a Supabase that wasn't migrated will reject inserts. **Always run the relevant `alter table` immediately after deploying code that uses a new column.**

### OC-002: Photo URL lifespan

Photos in Supabase Storage stay forever unless explicitly deleted. There's no auto-cleanup when a punch is deleted. Over time this can accumulate orphaned blobs. Acceptable for now; revisit if storage cost becomes visible.

### OC-003: Service worker caching

VitePWA's `autoUpdate` means clients eventually pick up new versions, but old service workers can serve stale code for one extra session. Hard refresh (`Ctrl+Shift+R`) or reinstall the PWA if visual changes don't appear after deploy.

### OC-004: `react-router-dom` in package.json but unused

The dependency was added speculatively and never used. Safe to remove, but no urgency — it's small and removing requires a `package.json` change that risks build-tool drift.
