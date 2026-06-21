# Decisions Log

Each entry: what was decided, why, alternative considered, status.

---

## D-001: Single-file React app

**Decision:** All UI in one `App.jsx` (~965 lines).
**Why:** Small team, intermittent maintenance, easier top-to-bottom read than scattered files. Owner is a Project Engineer, not a React specialist.
**Alternatives considered:** Split into `pages/`, `components/`. Rejected — overkill for this scale.
**Status:** Active. Re-evaluate only if file exceeds ~2000 lines.

---

## D-002: No TypeScript

**Decision:** Plain JSX, no TS.
**Why:** Faster to write, owner unlikely to maintain TS types, runtime checks via Supabase RLS are stronger guarantees than compile-time types here.
**Alternatives considered:** TS migration. Rejected — pure overhead at this scale.
**Status:** Active.

---

## D-003: No router

**Decision:** No `react-router-dom`. Tab state in component drives screen rendering.
**Why:** Mobile-first PWA, app-like nav (not page-like). Simpler state.
**Alternatives considered:** Full client-side routing. Rejected unless a concrete deep-link need arises.
**Status:** Active. `react-router-dom` is still in `package.json` but unused — safe to remove.

---

## D-004: Supabase as full backend

**Decision:** Supabase for DB + Auth + Storage + Realtime. No custom backend.
**Why:** Single vendor, single mental model, RLS replaces auth middleware.
**Alternatives considered:** Custom Node backend, Firebase. Rejected — Supabase fits better with SQL access pattern of this app.
**Status:** Active.

---

## D-005: One Vercel project, one Supabase project, no staging

**Decision:** Production is the only environment.
**Why:** Team of <10, low risk tolerance for complexity, owner not full-time on ops.
**Alternatives considered:** Staging Supabase + Vercel preview. Rejected — owner doesn't have bandwidth to maintain two environments.
**Status:** Active. If team grows or compliance demands, add staging.

---

## D-006: Email + password auth only

**Decision:** Supabase email/password. No SSO, no magic links, no OAuth.
**Why:** External contractors don't have MDLZ SSO; password is universally usable.
**Status:** Active. Future SSO with MDLZ Azure AD is on the roadmap but not committed.

---

## D-007: Public photo bucket

**Decision:** `punch-photos` is public-read.
**Why:** Photos render in cards and exports without signed URLs. Engineering photos of equipment aren't confidential at this stage.
**Risk acknowledged:** URLs are unguessable but enumeration is possible if a URL leaks.
**Status:** Active. If a customer demands stricter access, switch to signed URLs in `db.uploadPhoto`.

---

## D-008: ExcelJS, not SheetJS

**Decision:** Use `exceljs` package.
**Why:** Only library with reliable image embedding AND data validation dropdowns in browser context.
**Alternatives considered:** `xlsx` (SheetJS). Rejected — image API is community add-on, less stable.
**Status:** Active.

---

## D-009: Column layout B–O is fixed

**Decision:** Excel column layout matches MDLZ template exactly. No new columns inside B–O.
**Why:** Round-trip compatibility with MDLZ stakeholders who use the same template.
**Status:** Active and non-negotiable.

---

## D-010: Simplified status in UI, full status in Excel

**Decision:** UI shows 3 statuses (Open / On Track / Completed). Excel export dropdown offers all 6 MDLZ standard values.
**Why:** Field engineers don't need granularity. Offline Excel editors (PMs, MDLZ HQ) do.
**Status:** Active. Mapping rules in `docs/business-rules.md` section 2.

---

## D-011: Import filter — text AND meta

**Decision:** A row is a valid punch only if (D or F or G non-empty) AND (I or K or N non-empty).
**Why:** Survives real-world MDLZ template noise (project info, signature blocks, summary tables). Single-axis filters fail in known cases.
**Validated against:** `Silo_For_Fat_-_Punch_List.xlsx` — yields exactly 38 real punches.
**Status:** Active. Filter rule is specified but **not yet implemented in production code** as of last session — see `docs/known-issues.md`.

---

## D-012: No `project_icon` column

**Decision:** Removed `project_icon` from schema, code, and UI.
**Why:** Caused production outages because column was in code but not in live DB. Owner found the icon picker unnecessary.
**Status:** Active and non-reversible. Do not bring back even if asked — confirm with user first.

---

## D-013: Project name displays BOLD UPPERCASE

**Decision:** On every screen with a project context, the project name appears in BOLD UPPERCASE at the top, with the page type (Dashboard / Punch List / etc.) as a small subtitle below.
**Why:** Field engineers must always see which project they're editing. Photos of phones in factories show small project labels get missed.
**Status:** Active.

---

## D-014: Context-aware FAB

**Decision:** The center `＋` button on bottom nav creates a project on the Projects screen (green) and a punch everywhere else (purple).
**Why:** Avoids a separate "new project" entry point. Natural to the screen context.
**Status:** Active.

---

## D-015: Project switcher on every contextual screen

**Decision:** ◀ ▶ arrows + clickable name + picker overlay are present on Dashboard, Punch List, KPI, and New Punch screens.
**Why:** Users should never have to leave their current screen to switch projects.
**Status:** Active.

---

## D-016: Section bar chart shows abbreviations not numbers

**Decision:** Below each bar, show the short English abbreviation (`ELE`, `MECH`, etc.). Above each bar, show the count.
**Why:** Numbers ("3.") are meaningless on a phone glance. Abbreviations are recognisable.
**Status:** Active. Mapping in `docs/business-rules.md` section 4.

---

## D-017: English short abbreviations, not Slovak

**Decision:** Use `ELE / MECH / QUAL / OPS / TRAIN / SHIP / SPEC`, not `ELEKTRO / MECH / KVALITA / PREVÁDZ / ŠKOLENIE / EXPEDÍCIA / ŠPEC.`
**Why:** Owner preference. Shorter, no diacritics, matches the MDLZ standard's English source.
**Decided:** explicitly via `ask_user_input_v0` in late session.
**Status:** Active.

---

## D-018: Display count number above section bars

**Decision:** Keep the number above each section bar even with abbreviations below.
**Why:** Owner asked explicitly to keep numbers visible.
**Status:** Active.

---

## D-019: Drafts before implementation for major UX changes

**Decision:** For significant UX changes, build clickable HTML drafts first (`DRAFT_MOBIL_FULL.html`, `DRAFT_DESKTOP_FULL.html`), get owner approval, then port to React.
**Why:** Prevents wasted React rewrites. HTML drafts are cheap and fast to iterate.
**Status:** Active workflow.

---

## D-020: Tauri config kept but PWA install is the primary Windows path

**Decision:** `src-tauri/` config exists for future `.exe` builds. Primary Windows install is PWA via Edge/Chrome "Install as app".
**Why:** PWA install is zero-friction. Tauri requires Rust toolchain and 30+ min setup. Most owners won't go through that for a casual install.
**Status:** Active. Tauri build will happen if/when MDLZ IT requires a true installer.

---

## D-021: No CI tests

**Decision:** No GitHub Actions, no Jest, no Playwright.
**Why:** Manual smoke test before each Vercel deploy is sufficient at this scale. CI overhead doesn't pay off.
**Status:** Active. If team grows or owner steps back, reconsider.

---

## D-022: Slovak as primary language

**Decision:** UI labels, README, error messages, this documentation — all Slovak.
**Why:** Owner and field users are Slovak-speaking. MDLZ international stakeholders consume only the Excel exports, which are English.
**Status:** Active.

---

## D-023: Drag-and-drop deploy via GitHub web UI

**Decision:** Owner updates code by drag-and-dropping changed files into the GitHub web UI. No local Git workflow required.
**Why:** Owner doesn't run a Node toolchain locally. GitHub Desktop is offered as a future option but PWA web is sufficient for current pace.
**Status:** Active. Vercel auto-rebuilds on push.

---

## D-024: Idempotent SQL migrations only

**Decision:** All schema changes via `alter table ... add column if not exists ...`. Never `DROP`. Never rename columns.
**Why:** Re-running `schema.sql` on an existing DB must be safe. RLS policies wrapped in `do $$ ... exception when duplicate_object then null; end $$;` for the same reason.
**Status:** Active. See `docs/known-issues.md` for the "policy already exists" pattern that motivated this.

---

## D-025: Owner key on Supabase is `Publishable key`

**Decision:** Map Supabase's new "Publishable key" (`sb_publishable_...`) to the env var `VITE_SUPABASE_ANON_KEY`.
**Why:** Supabase renamed `anon public` to `Publishable key` mid-project. The env var name stays for compatibility.
**Status:** Active. Never use the `Secret key` (`sb_secret_...`) — that's server-side only and must not appear in the frontend.
