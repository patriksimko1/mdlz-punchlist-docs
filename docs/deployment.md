# Deployment

## Overview

```
GitHub (main branch)  →  Vercel (auto-build)  →  Production URL
                                                    │
                                                    └─→ Supabase project
```

One environment. No staging. Pushes to `main` are live within ~90 seconds.

## First-Time Setup

If setting up a new instance from scratch:

### 1. Supabase

1. Create new project at supabase.com
2. Set a strong DB password (save it)
3. Region: Central EU (Frankfurt) for SK/CZ users
4. Wait ~2 min for provisioning
5. SQL Editor → New query → paste `supabase/schema.sql` → Run
6. Storage → confirm bucket `punch-photos` exists with public read
7. Authentication → Settings → optionally disable "Confirm email"
8. Project Settings → API → copy:
   - **Project URL** (`https://xxxx.supabase.co`)
   - **Publishable key** (`sb_publishable_...`)
   - ⚠️ NOT the `Secret key` — never expose

### 2. GitHub

1. Create repo (private, no auto-init)
2. Upload all files from `sitesync` project root via web UI drag-and-drop
3. Confirm `src/`, `public/`, `supabase/` folders are all uploaded
4. Commit

### 3. Vercel

1. Add New → Project → Import the GitHub repo
2. Framework auto-detected: Vite
3. Environment Variables:
   - `VITE_SUPABASE_URL` = Supabase Project URL
   - `VITE_SUPABASE_ANON_KEY` = Supabase Publishable key
4. Deploy
5. Wait ~1 min, visit the assigned URL

## Updating Production

### Owner's preferred workflow: drag-and-drop

1. Make changes locally (or get a new ZIP from Claude)
2. Open the GitHub repo in browser
3. Navigate to the file to change (e.g. `src/App.jsx`)
4. Click pencil icon ✏️ → select all → paste new content → Commit
5. **OR** drag-and-drop multiple files at once via Add file → Upload files. GitHub auto-overwrites matching paths.
6. Confirm Vercel build goes green within ~90 seconds

### Multi-file replacement pattern

When several files change together:
1. Use "Upload files" mode, not the per-file editor
2. Drag everything that changed in one go (App.jsx + db.js + excelExport.js + …)
3. One commit, one Vercel build

### Local dev workflow (rarely used)

```bash
npm install
cp .env.example .env       # fill in Supabase values
npm run dev                # http://localhost:5173
npm run build              # produces dist/
```

The owner does not maintain a local dev setup. Changes typically come via Claude-generated ZIPs.

## Schema Migrations

**Always idempotent.** Run only the diff against existing DB, never re-run the full `schema.sql`:

```sql
-- Adding a new nullable column
alter table projects add column if not exists project_leader text;

-- Enabling realtime (handle "already added" case)
do $$
begin
  alter publication supabase_realtime add table punch_items;
exception when duplicate_object then null;
end $$;
```

**Never:**
- `DROP COLUMN` without explicit user approval
- `ALTER COLUMN TYPE` on a column with data
- Rename anything
- Re-run the full `schema.sql` on an existing DB (causes "policy already exists" — see `docs/known-issues.md` KI-R03)

If a destructive change is unavoidable, write it as: backup → add new column → migrate data → drop old → in three separate sessions.

## Service Worker / PWA Updates

VitePWA is configured with `registerType: 'autoUpdate'`. Clients pick up new builds automatically on next launch.

**However:** the service worker often serves cached content for one more session before activating. To force update:
- Mobile: uninstall the PWA, reinstall
- Desktop Edge: `chrome://serviceworker-internals` → Unregister → reload

Most users don't notice — the lag is < 1 hour in practice.

## Rolling Back

There is no formal rollback. Options:
- **Vercel:** Deployments page → previous deployment → "Promote to Production"
- **GitHub:** Revert the offending commit

Database schema changes are not auto-rolled-back. If a column was added that breaks code, the code rollback must be matched by either (a) leaving the column (no harm) or (b) manually dropping it via SQL Editor.

## Monitoring

- **Vercel:** build logs, request logs
- **Supabase:** Logs → Postgres logs (for query errors); Auth logs (for login failures)

There is no APM, no error tracking (no Sentry), no uptime monitor. At this scale, the owner just notices and reports.

## Backups

- **Supabase:** auto-daily backups on the Pro plan, 7 days retention on free. Confirm tier before betting on this.
- **Storage:** no automated backup; if catastrophic loss matters, periodically download `punch-photos` bucket via Supabase CLI.
- **Code:** GitHub IS the backup.

## Cost Profile

At current scale, all three services are within free tier:
- Vercel: free hobby tier (bandwidth + builds well under cap)
- Supabase: free tier (DB < 500 MB, Storage < 1 GB, 50k MAU)
- GitHub: free for private repo with <10 collaborators

If team grows past free-tier limits, the upgrade is small (~$20–25/mo for each).

## Secrets

- `.env` is gitignored and only used for local dev
- Vercel env vars hold production keys
- Supabase Secret key (`sb_secret_...`) is never used in this app and should never be in any code or env file the frontend reads

## Domains

Currently using the default `<project>.vercel.app` URL. Custom domain setup:
1. Vercel → Settings → Domains → Add
2. Configure DNS (CNAME to `cname.vercel-dns.com`)
3. Update PWA manifest `start_url` if needed

No custom domain configured at time of writing.
