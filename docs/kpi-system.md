# KPI System

## Purpose

The KPI screen lets Project Managers see status at a glance — per project, across projects, or filtered by Project Leader. It must always be drillable: any number must be clickable to reveal the underlying punch items.

## Location in Code

- `src/App.jsx` — `KpiScreen({ project, onEdit, onPickProject })` (~lines 732–914)
- Helper: `DrillRow` component (~915)
- Data: `db.listPunches(projectId)` or `db.listAllPunches()` from `src/lib/db.js`

## Two Views

### Single-project view

Active when a specific project is selected.

KPIs computed from punches where `project_id = selProject.id`:
- Total
- Open (legacy simplified status — includes Not Yet Started, At Risk, Behind Target after import normalization)
- On Track
- Completed
- Closure %

### ALL PROJECTS view

Active when the virtual `'all'` selection is chosen.

Data source: `db.listAllPunches()` returns punches for all projects the current user is a member of.

KPIs computed from the union of those punches with optional filter by Project Leader.

## Project Leader Filter

`db.listLeaders()` returns distinct non-null `project_leader` values across the user's projects.

When a leader is selected from the filter dropdown, KPIs reduce to:
```
punches whose project's project_leader === selectedLeader
```

This is a runtime filter on the already-fetched data — no separate DB query.

## Closure % Definition

```
Closure % = Completed / (Total − Not Applicable)
```

Edge cases:
- If `Total − Not Applicable = 0` → display `0%` or `N/A`
- Round to whole percent in displays

The denominator excludes `Not Applicable` because those items are explicitly not in scope and shouldn't drag down the closure number.

In the current simplified-3-status app, `Not Applicable` is mapped to `Completed`, so effectively `Closure % = Completed / Total`. When the full 6-status set is eventually used in-app, switch to the proper formula.

## KPI Cards (top strip)

Mobile shows 4 cards: Closure / Open / Overdue / Total

Each card is tappable and opens a drill-down sheet showing the matching punches.

The Desktop draft shows 7 cards: Total / Not Yet Started / At Risk / Behind Target / On Track / Completed / Closure %.

## Status Rows (mid section)

Color-dotted list rows for each status with:
- Status name (left)
- Coloured bar fill showing share of total (middle)
- Count number (right)
- `›` chevron (rightmost)

Click → opens drill-down sheet filtered by that status.

Colors must match the badge palette from `docs/ux-rules.md`.

## Section Bar Chart

A horizontal bar chart showing punch count per section.

Rules:
- Show only sections that have ≥1 punch in the current view (no empty bars)
- Above each bar: count (e.g. `15`)
- Below each bar: short English abbreviation (`ELE`, `MECH`, `QUAL`, `OPS`, `TRAIN`, `SHIP`, `SPEC`)
- Bar color: purple by default, switches to red when count > 4
- Each bar is clickable → opens drill-down sheet filtered by that section

The abbreviation map (`SECTION_ABBR`) lives in `src/App.jsx` near the top:

```js
const SECTION_ABBR = {
  '1. HSE': 'HSE', '2. HED': 'HED', '3. ELECTRICAL': 'ELE',
  '4. FMEA': 'FMEA', '5. MECHANICAL': 'MECH', '6. QUALITY': 'QUAL',
  '7. OPERATIONS': 'OPS', '8. TRAINING AND MANUALS': 'TRAIN',
  '9. PREPARATION FOR SHIPPING': 'SHIP', '10. PROJECT SPECIFIC QUESTIONS': 'SPEC'
}
```

## Drill-Down Mechanism

Clicking a KPI card / status row / section bar calls `setDrill('<key>')` which opens an overlay sheet listing the matching punches.

Drill keys:
- `'all'` — all punches in current view
- `'open'`, `'track'`, `'done'`, `'high'` — filter by status / priority
- `'sec:1. HSE'`, `'sec:3. ELECTRICAL'`, etc. — filter by section

Each row in the drill sheet is itself clickable and opens the punch editor.

## Project Switcher on KPI Screen

The KPI screen has a project switcher with:
- ◀ ▶ arrow buttons that cycle through `[ALL, project1, project2, ...]`
- A clickable center area opening a project picker overlay
- The current selection in the center (`ALL PROJECTS` or project name)

The cycle list is `['all', ...projects.map(p => p.id)]`. Index wrapping is via modulo.

## Performance

- All KPIs are computed in-memory from `useState` arrays. No SQL aggregations.
- Re-computed on every render — fine because lists are small (<200 items).
- If profiling ever shows lag, memoize via `useMemo`. Do not add server-side aggregation.

## What KPIs we do NOT have

Reject these requests unless the user explicitly insists:

- ❌ Trend lines (would require time-series data not currently captured)
- ❌ Cost / budget tracking
- ❌ Supplier KPI dashboards
- ❌ Burn-down charts
- ❌ Predictive completion dates
- ❌ Multi-project comparisons in one chart (use ALL PROJECTS aggregate instead)
- ❌ Custom KPI definitions per project
