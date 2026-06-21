# Testing

No automated test suite exists. All validation is manual or via bundle-time checks.

## Pre-Commit Validation

Before pushing any change, perform these checks in order:

### 1. Syntax check (esbuild)

```bash
ESB=/home/claude/.npm-global/lib/node_modules/tsx/node_modules/@esbuild/linux-x64/bin/esbuild
$ESB src/App.jsx --bundle=false --format=esm > /dev/null
$ESB src/lib/db.js --bundle=false --format=esm > /dev/null
$ESB src/lib/excelExport.js --bundle=false --format=esm > /dev/null
```

Any output on stderr indicates a syntax error.

### 2. Full bundle check

```bash
$ESB src/main.jsx --bundle --format=esm \
  --external:react --external:react-dom --external:react-dom/client \
  --external:@supabase/supabase-js --external:exceljs --external:file-saver \
  --jsx=automatic --outfile=/tmp/b.js
```

Must produce `/tmp/b.js` without errors. Bundle size ~70 KB normal range.

### 3. Brace / paren balance (quick smell test)

```bash
node -e "
const fs=require('fs');
['src/App.jsx','src/lib/db.js','src/lib/excelExport.js'].forEach(f=>{
  const c=fs.readFileSync(f,'utf8');
  const ob=(c.match(/{/g)||[]).length, cb=(c.match(/}/g)||[]).length;
  console.log(f, ob===cb?'BALANCED':'MISMATCH', ob, cb);
});
"
```

## Manual Smoke Test (after every deploy)

Open the live URL on mobile and:

1. **Login** — sign in with existing account. Confirm projects list appears.
2. **Create project** — fill the form, save. Project must appear in list.
3. **Open project** — Dashboard loads, KPI strip shows correct counts.
4. **Add punch** — open New Punch form. Confirm:
   - Project name BOLD UPPERCASE at top
   - "Pridávam punch do projektu X" banner visible
   - Photo button works
   - Save returns to list with the new punch visible
5. **Edit punch** — tap a punch card. Edit overlay opens. Change priority. Save. Card updates.
6. **Delete punch** — open a test punch, delete. Confirm removal from list.
7. **KPI screen** — open. Confirm:
   - Project switcher arrows cycle through projects + ALL PROJECTS
   - Status row bars match counts
   - Section bar chart shows abbreviations (ELE, MECH...) not numbers
   - Clicking a card opens drill-down with matching punches
8. **Export** — click Export. `.xlsx` downloads. Open it. Confirm:
   - Photos in column E
   - Dropdowns in C, I, J, K, M, N
   - AutoFilter on row 4
   - HIGH rows red, Completed rows blue
9. **Import** — Create Project → Import Excel. Use canonical `Silo_For_Fat_-_Punch_List.xlsx`. Confirm preview shows **38 valid punches**, not 80. After confirm, project has 38 punches.

## Browser Targets

- Chrome (latest, Android + Windows + Mac)
- Safari (latest, iOS)
- Edge (latest, Windows)
- Firefox (latest) — best-effort

IE11 not supported.

## Data Sanity Checks (after import or major edit)

Query in Supabase SQL Editor:

```sql
-- Punch count per project (should match UI)
select p.name, count(pi.id) as punches
from projects p
left join punch_items pi on pi.project_id = p.id
group by p.id, p.name
order by p.name;

-- Look for orphaned punches (project_id mismatch)
select * from punch_items where project_id not in (select id from projects);
-- Should return 0 rows

-- Look for invalid statuses
select distinct status from punch_items;
-- Should contain only known status values
```

## Excel Round-Trip Test

A full sanity check of the import-export-import cycle:

1. Start with a known-good project P1 with N punches
2. Export P1 → file E1
3. Create new empty project P2
4. Import E1 into P2 → should result in N punches in P2
5. Compare a few fields manually between P1 and P2

Caveat: photos do not round-trip on import (see `docs/excel-import.md`).

## Manual Test for the Filter Rule

To validate the D-OR-F-OR-G AND I-OR-K-OR-N rule against the canonical file, use this Python snippet:

```python
from openpyxl import load_workbook
wb = load_workbook('Silo_For_Fat_-_Punch_List.xlsx', data_only=True)
ws = wb['FAT+SAT Punch List']
def clean(v):
    if v is None: return ''
    s = str(v).strip()
    if s.lower() in ('na','n/a','none','nan'): return ''
    return s
count = 0
for r in range(5, ws.max_row+1):
    D=clean(ws.cell(r,4).value); F=clean(ws.cell(r,6).value); G=clean(ws.cell(r,7).value)
    I=clean(ws.cell(r,9).value); K=clean(ws.cell(r,11).value); N=clean(ws.cell(r,14).value)
    if (D or F or G) and (I or K or N): count += 1
print(count)  # expect: 38
```

If this prints 38 but the live app imports a different number, the filter rule is not correctly implemented in code.

## What we don't test

- Unit tests of components — none, would mostly test React rendering plumbing
- E2E tests — manual smoke test is sufficient at this scale
- Performance benchmarks — list lengths stay well within unoptimized capacity
- Cross-device sync — relies on Supabase Realtime, which has its own tests upstream

## When to invest in automated tests

Add Playwright tests if:
- The team grows beyond the current owner
- Regressions become a recurring complaint
- A flaky Excel round-trip costs more than half a day to debug

Until then, manual smoke testing wins on speed.
