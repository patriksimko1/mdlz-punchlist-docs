# Features Inventory

Status legend: ✅ implemented & working · ⚠️ implemented but has known issues · 🚧 partially implemented · 📋 planned

## Authentication

- ✅ Email + password sign in (Supabase Auth)
- ✅ Sign up
- ✅ Session persistence (`persistSession: true` in `supabase.js`)
- ✅ Sign out
- ⚠️ "Confirm email" should be disabled in Supabase dashboard or invitations fail (see `docs/known-issues.md`)
- 📋 Password reset flow (not implemented; users contact owner)
- 📋 SSO / Microsoft auth

## Projects

- ✅ List projects (with punch counts)
- ✅ Create project (name, test_type, test_date, location, supplier, po_number, project_leader)
- ✅ Invite collaborators by email (`project_members` table)
- ✅ Search projects by name
- ✅ Open project (sets active context for Dashboard, List, KPI)
- ⚠️ No project edit screen (only via direct DB)
- 📋 Archive / close project
- 📋 Project detail page with Overview / Files / Activity tabs
- ❌ **No `project_icon`** — removed, do not add back

## Punch Items

- ✅ Create punch (all MDLZ fields including `comment_na`)
- ✅ Edit punch
- ✅ Delete punch
- ✅ Photo capture (camera) or upload (gallery) → Supabase Storage
- ✅ Auto-incremented `punch_number` per project
- ✅ Status simplified to Open / On Track / Completed in UI; full MDLZ set in Excel
- ✅ Info button with explanation for "Comment if not possible to provide"
- ✅ No fields are required (partial saves allowed)

## Punch List Screen

- ✅ Search by issue text
- ✅ Filter chips: All / HIGH / Open / Closed (and richer set in drafts)
- ✅ Card-based mobile UI
- ✅ Project switcher with ◀ ▶ arrows + dropdown
- ✅ Export to Excel button (with label, not just icon)
- 📋 Desktop table view with all 14 MDLZ columns

## Dashboard

- ✅ Current project header with switcher arrows
- ✅ KPI strip (Open / On Track / Closed / Total)
- ✅ Closure ring progress
- ✅ Online users avatars (Realtime presence)
- ✅ CTA to create new punch
- 📋 Calendar widget with deadlines (in draft, not in app)
- 📋 Date / day / week display (in draft, not in app)
- 📋 Quick stats grid (in draft, not in app)

## KPI Screen

- ✅ Project switcher with ◀ ▶ arrows + dropdown
- ✅ ALL PROJECTS virtual selection (aggregates across user's projects)
- ✅ Project Leader filter (ALL LEADERS / specific person)
- ✅ Tappable KPI cards → drill into specific punches
- ✅ Status rows with bar fills → drill
- ✅ Section bar chart with English short abbreviations (ELE, MECH, QUAL, OPS, TRAIN, SHIP, SPEC)
- ✅ Section bars show count above bar, abbreviation below
- ✅ Section bars only render non-empty sections
- ✅ Export from KPI screen

## Excel Export

- ✅ Layout matches MDLZ template (columns B–O, header row 4)
- ✅ Photos embedded in column E (PICTURE?)
- ✅ HIGH priority = red fill, Completed = blue fill
- ✅ Data validation dropdowns on: C (FAT/SAT), I (Priority), J (Until When), K (Status), M (Company), N (Section)
- ✅ AutoFilter on header row
- ✅ Frozen header row (`ySplit: 4`)
- ✅ Status dropdown uses full MDLZ 6-status set (`STATUS_OPTS_FULL`)
- ✅ Borders, column widths, wrapped text
- ✅ Filename pattern: `PunchList_<projectName>_<YYYY-MM-DD>.xlsx`

## Excel Import

- ⚠️ Reads MDLZ template format (rows from header row+1)
- ⚠️ **Current bug:** filter too loose — imports headers, project info, signature blocks as fake punches
- 🚧 **Fix specified, not yet shipped:** a row counts as a punch only if (D or F or G) **and** (I or K or N) are non-empty — see `docs/excel-import.md`
- ✅ Date normalization (Slovak `d.m.yyyy` → ISO `yyyy-mm-dd`)
- ✅ Status normalization (full 6-status set → simplified 3)
- ✅ Unknown columns silently ignored
- ✅ Missing columns don't crash
- ❌ Photos from imported Excel are NOT extracted (user must re-capture)

## Realtime

- ✅ Live punch updates via Supabase Realtime (`subscribePunches`)
- ✅ Presence: online users avatars (`joinPresence`)
- ⚠️ Requires `alter publication supabase_realtime add table punch_items;` in DB
- 📋 Optimistic updates (currently re-fetches on event)

## Notifications

- ✅ Notification center sheet (opens from bell icon)
- ✅ Lists punches with deadlines that are not completed
- 📋 Push notifications
- 📋 In-app toasts for team activity

## PWA / Installation

- ✅ Installable on Android (Chrome) / iPhone (Safari) / Windows (Edge/Chrome)
- ✅ Manifest with MDLZ PunchList name
- ✅ Icons 192 & 512 px
- ✅ Offline shell caching via VitePWA workbox
- ⚠️ Offline editing not supported — writes need network
- 📋 Tauri `.exe` builder configured in `src-tauri/` but not in CI

## Activity Log

- 🚧 Table `activity_log` exists in schema
- ❌ No write path from app yet
- 📋 Activity feed UI (in draft, not in app)

## Settings / Account

- 📋 Settings screen (in mobile draft, not in production app)
- ✅ Sign out button (currently inline on Projects screen)
