# UX Rules

These rules are based on observed user preferences across many iterations. They are mandatory unless the user explicitly overrides them in writing.

## Core Principles

1. **Project name visually dominates.** On any screen where punches are created or viewed, the project name appears in BOLD UPPERCASE at the top. The screen type (Dashboard / Punch List / Nový Punch) is a small subtitle underneath.
2. **The active project must always be visible.** Never let a user wonder which project they're working in.
3. **Project selector must be globally available.** Users should never need to navigate back to the Projects list just to switch projects. The ◀ ▶ arrows + dropdown live on every contextual screen.
4. **Prevent wrong-project edits.** New Punch form shows the destination project three times (header, banner, save button) to make accidental cross-project entries nearly impossible.
5. **One codebase for mobile + desktop.** Layouts diverge at 1024 px breakpoint. Sidebar above, bottom nav below. No separate apps.
6. **Minimal popups.** Sheets and overlays only for selection, drill-down, detail view, notifications. Never modal dialogs for confirmations of simple actions.
7. **No enterprise complexity.** No tabs-within-tabs, no nested settings, no preference walls.

## Naming and Title Rules

- App name (UI, manifest, browser title): **MDLZ PunchList**
- Avoid the obsolete names "SiteSync" and "SiteSync MDLZ PunchList" in any UI or docs
- Page title pattern on contextual screens:
  ```
  PROJECT NAME IN BOLD CAPS
  [page name, small grey]
  ```
- Example: `SILO FOR FAT _ EXCEL` (big) / `Punch List · 38` (small)

## Project Switcher Pattern

Used on Dashboard, Punch List, New Punch, KPI:

```
[◀]  [Aktívny projekt: NAZOV PROJEKTU ⌄]  [▶]
```

- ◀ ▶ buttons cycle through the user's projects
- Center area is clickable → opens project picker overlay
- On KPI screen the cycle includes a virtual "🌐 ALL PROJECTS" entry

## Context-Aware Floating Action Button (FAB)

The center bottom-nav `＋` button behaves differently per screen:

| Screen | FAB action | Color |
|--------|-----------|-------|
| Projects | Create new project | Green |
| Anywhere else | Create new punch in active project | Purple |

The label under the FAB changes accordingly: "Nový Projekt" (green) or "Nový Punch" (purple).

## Export Button Labelling

Export buttons in the top bar use icon + text label, never just an icon:

```
[⬇️ Export]   not   [⬇️]
```

Rationale: in the field, an unlabeled icon is ambiguous. Label removes hesitation.

## Form Conventions

- All form fields use a small uppercase label above the input (font-size ~10–11 px, letter-spacing).
- All inputs share a single style class (`.fi`, `.fs`, `.fta`) — no per-field custom styling.
- Two-column grid for related pairs (`.grid2`): FAT/SAT + Priority, Section + Company, Until When + Status.
- No "*" required markers — nothing is required (see business rule 16).
- "Comment if not possible" field has an info button `(i)` that toggles an explanation box. The example explanation includes a real quote from a previous user file.

## Color Palette (MDLZ Theme)

| Token | Value | Use |
|-------|-------|-----|
| `--purple` | `#5B2C83` | Primary brand, headers, buttons |
| `--purple2` | `#7B4AC8` | Gradients (sidebar, CTAs) |
| `--purple3` | `#F1E8FF` | Backgrounds, hover states |
| `--text` | `#1F2937` | Body text |
| `--text2` | `#6B7280` | Secondary text |
| `--bg` | `#F6F7FB` | Page background |
| `--green` | `#16A34A` | Completed, success |
| `--amber` | `#F59E0B` | At Risk, warnings |
| `--red` | `#EF4444` | HIGH, danger, Behind Target |
| `--blue` | `#3B82F6` | On Track, info |
| `--gray` | `#94A3B8` | Not Yet Started, Not Applicable |

Gradients are reserved for: sidebar, primary CTA buttons, "Nový Punch" banner, project context banner. Do not gradient everything.

## Typography

- Mobile: `Plus Jakarta Sans`
- Desktop draft: `Inter` (acceptable substitute)
- Weights used: 400, 600, 700, 800. Never use 500 or 900.
- Page titles 17–22 px depending on context.
- Body text 13–14 px.
- Small uppercase labels 10–11 px with letter-spacing 0.3–0.5 px.

## Iconography

- Emoji for navigation and category icons — works cross-platform without an icon library.
- Filled emoji (🏠 📋 📊 🏗️ ＋) over outline. Consistency over completeness.
- No icon libraries (lucide, heroicons) — emoji avoids a dependency.

## Mobile Bottom Nav Order

Fixed order, do not change:
```
Dashboard · Punch list · ＋ · KPI · Projekty
```

## Desktop Sidebar Order

```
Dashboard
Punch List
New Punch
KPI
Projects
Import / Export
Settings
```

## Status Badge Colors

| Status | Background | Text |
|--------|-----------|------|
| Not Yet Started | `#F3F4F6` | `#6B7280` |
| At Risk | `#FEE2E2` | `#DC2626` |
| Behind Target | `#FECACA` | `#991B1B` |
| On Track | `#DBEAFE` | `#1D4ED8` |
| Completed | `#DCFCE7` | `#16A34A` |
| Not Applicable | `#F3F4F6` | `#9CA3AF` |

## Priority Badge Colors

| Priority | Background | Text |
|----------|-----------|------|
| HIGH | `#FEE2E2` | `#DC2626` |
| MEDIUM | `#FEF3C7` | `#D97706` |
| LOW | `#F3F4F6` | `#6B7280` |

## Section Bar Chart

- Show only sections that have ≥1 punch in the current view (do not render empty bars).
- Above each bar: count number.
- Below each bar: short English abbreviation (`ELE`, `MECH`, etc.) — see business rule 4.
- Bar color: purple by default; switches to red when count > 4 (visual heat).

## Tone of Voice in UI

- Slovak first.
- Direct: "Uložiť", "Zmazať", "Pridať" — no "Are you sure?" preambles.
- Practical: "do projektu SILO FOR FAT" rather than "for the currently selected project".
- Avoid marketing language ("Discover", "Unlock") and emoji-stuffed copy. One emoji per heading max.

## Forbidden Patterns

- ❌ Project icon picker — removed, do not bring back
- ❌ Modal confirm dialogs for routine actions
- ❌ Multi-step wizards for anything except Excel import (which legitimately has 4 steps)
- ❌ Tabs nested in tabs
- ❌ Sidebars on mobile
- ❌ Dark mode without explicit user request
- ❌ Animation longer than 300 ms
