# Architecture

## Repository Layout

```
sitesync-punchlist/                  (root, legacy name retained)
├── CLAUDE.md                        (project memory entry point — see docs/)
├── README.md                        (end-user setup guide, Slovak)
├── WINDOWS_A_MOBIL.md               (Windows + mobile install guide)
├── index.html
├── package.json                     (vite, react, supabase, exceljs, file-saver)
├── vite.config.js                   (VitePWA plugin config)
├── vercel.json                      (SPA rewrites)
├── .env.example                     (VITE_SUPABASE_URL / VITE_SUPABASE_ANON_KEY)
├── public/
│   ├── icon-192.png                 (PWA icon, purple+clipboard generated)
│   └── icon-512.png
├── src/
│   ├── main.jsx                     (entry — mounts <App/>)
│   ├── App.jsx                      (~965 lines, all screens in one file)
│   ├── styles.css                   (~20 KB, MDLZ purple theme)
│   └── lib/
│       ├── supabase.js              (createClient + persistSession)
│       ├── db.js                    (CRUD, photo upload, realtime, presence)
│       └── excelExport.js           (export + import + dropdown constants)
├── supabase/
│   └── schema.sql                   (idempotent — safe to re-run)
└── src-tauri/                       (optional Windows .exe wrapper)
    ├── tauri.conf.json
    └── icons/
```

## Frontend Architecture

Single-file React app intentionally — keeps the project graspable for a non-specialist owner. The whole UI is in `src/App.jsx`.

### Component Hierarchy

```
App
├── AuthScreen                       (sign-in/up; shown when no session)
└── MainApp                          (post-login shell)
    ├── ProjectsScreen
    │   └── NewProjectForm           (overlay sheet)
    ├── DashboardScreen
    │   └── Ring                     (closure % SVG)
    ├── ListScreen
    │   └── PunchCard ×N
    ├── PunchForm                    (used as page or overlay)
    ├── KpiScreen
    │   ├── DrillRow ×N
    │   └── (section bar chart inline)
    ├── NotificationCenter           (overlay sheet)
    └── BottomNav                    (fixed bottom)
```

### State Management

- React `useState` and `useEffect` only — no Redux, no Zustand, no context providers.
- Top-level `MainApp` holds: `tab`, `project`, `editPunch`, `showNotif`.
- Child screens hold their own data (`punches`, `online`, `filter`).
- No URL routing — tab state drives which screen renders. There is no React Router, no `react-router-dom` dependency. Browser back button is not used for in-app navigation (consequence: PWA feels app-like, not page-like).

### Why no router?

- Mobile-first PWA — back button gestures handled by topbar `‹` buttons.
- Simpler state model — no sync between URL and component state.
- One-file architecture stays one-file.

If a future need arises (e.g. deep linking a specific punch), reconsider — but do not introduce a router preemptively.

## Backend Architecture (Supabase)

### Tables

```
auth.users                           (managed by Supabase Auth)
public.projects                      (id, name, test_type, test_date, location,
                                      supplier, pm_company, pm_supplier, po_number,
                                      equipment, status, project_leader, owner_id,
                                      created_at)
public.project_members               (project_id, user_id, email, role, created_at)
public.punch_items                   (~14 punch fields including comment_na,
                                      project_id, punch_number, photo_url,
                                      created_by, created_at, updated_at)
public.activity_log                  (project_id, punch_id, user_id, user_email,
                                      action, detail, created_at)
```

### Row-Level Security

All four tables have RLS enabled. Access is gated by membership in `project_members`, checked via the security-definer function `is_member(pid uuid)`.

Policies:
- `projects` — view if owner OR member; insert if owner = self; update/delete by member
- `project_members` — view if member of same project OR self; insert allowed (open invite); delete by member
- `punch_items` — full CRUD if member
- `activity_log` — view/insert if member

### Triggers

- `trg_owner_member` on `projects` after insert → automatically adds the creator to `project_members` with role `pm`.

### Storage

One public bucket: `punch-photos`
- Public read (so photos render without signed URLs)
- Authenticated insert/delete

### Realtime

`alter publication supabase_realtime add table punch_items;` — must be present for live sync to work.

Presence: an in-memory Supabase channel `presence:<projectId>` tracks online users without a DB table.

## Data Flow

### Create a punch
```
PunchForm.save()
  → maybe uploadPhoto(file, projectId)        [Storage]
  → createPunch(projectId, payload)            [DB insert]
    → trigger updates punch_number            [DB]
  → Realtime fires postgres_changes event
  → subscribePunches() on other clients refreshes list
```

### Import an Excel
```
ImportWizard.onFile(file)
  → parseExcelFile(file)                       [ExcelJS in browser]
    → filter rows by D+I rule                  [business rule 11]
  → preview shown
  → user confirms
  → importPunches(projectId, rows)             [DB bulk insert]
    → status normalization (full→simple)
    → date normalization (Slovak→ISO)
```

### Export to Excel
```
exportPunchListToExcel(project, items)
  → for each item with photo_url:
      fetch(photo_url) → addImage() → place at row r col E
  → write headers, data, borders
  → addDV() on C, I, J, K, M, N
  → autoFilter on row 4
  → freeze pane at row 4
  → saveAs blob → browser download
```

## External Dependencies

| Package | Purpose | Why we have it |
|---------|---------|---------------|
| `react`, `react-dom` | UI | Core |
| `@supabase/supabase-js` | DB, Auth, Storage, Realtime | Single backend dependency |
| `exceljs` | Excel read & write | Needed for embedding photos and writing data-validation dropdowns |
| `file-saver` | Trigger browser download of generated blobs | Tiny, no real alternative |
| `vite`, `@vitejs/plugin-react` | Dev/build tooling | Standard |
| `vite-plugin-pwa` | Generate manifest & service worker | Makes the PWA installable |

`react-router-dom` is in `package.json` but unused — safe to remove if cleaning up.

## Build Pipeline

1. Push to GitHub `main`
2. Vercel webhook fires
3. Vercel runs `npm install && npm run build`
4. `dist/` is published to the project URL
5. Service worker auto-updates clients

No CI tests. No staging environment. Production is the only environment.

## Environment

Vercel env vars:
- `VITE_SUPABASE_URL` — Project URL from Supabase API settings
- `VITE_SUPABASE_ANON_KEY` — the publishable key (new naming: `sb_publishable_...`)

The `anon` / `publishable` key is safe to expose in the frontend because all access is mediated by RLS.

## Deployment Topology

```
GitHub (sitesync-punchlist)
   │
   └─→ Vercel (auto-build on push to main)
            │
            └─→ <project>.vercel.app
                     │
                     └─→ Supabase project
                              ├── Postgres (RLS-protected)
                              ├── Auth (email+password)
                              ├── Storage bucket: punch-photos
                              └── Realtime publication
```

One GitHub repo, one Vercel project, one Supabase project. No subdomains, no environments, no secrets management beyond Vercel env vars.

## Performance Characteristics

- Initial bundle ~250 KB gzipped (mostly ExcelJS).
- ExcelJS lazy-loadable but currently eager-loaded — fine at our scale.
- No virtualization on punch list — fine up to ~200 items per project.
- Realtime updates re-fetch the whole list on event — fine at our scale, refactor only if profiling shows lag.

## Why this architecture

- **Single Supabase** — auth, DB, storage, realtime in one product = one bill, one mental model.
- **Single file React** — small team, intermittent maintenance, easier to read top-to-bottom than to navigate 30 files.
- **No backend code** — Supabase + RLS replaces what would otherwise be Express/Nest/etc. Reduces surface area to maintain.
- **Vercel** — zero-config for Vite, free tier sufficient, automatic HTTPS, integrates with GitHub.
- **PWA over native** — one codebase serves Android, iPhone, Windows desktop. Tauri available for true `.exe` when needed.
