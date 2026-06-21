# Business Rules

These rules drive application behaviour. They survive code refactors. Change them only with explicit user approval.

## 1. Punch Item Lifecycle

A punch item is a single defect or required action observed during FAT or SAT testing. Lifecycle:

```
[created]  →  [in progress]  →  [completed]
              (Open/On Track/At Risk/Behind Target)   (Completed/Not Applicable)
```

- Created by an engineer in the field or via Excel import.
- Lives inside exactly one project.
- Has an auto-incremented `punch_number` scoped to its project (the "#" displayed in UI).
- Can be edited at any time.
- Can be deleted by anyone who can edit it (RLS via `project_members`).

## 2. Statuses

Two parallel status sets coexist:

| Context | Set |
|---------|-----|
| Simplified UI dropdown | `Open`, `On Track`, `Completed` |
| Full MDLZ standard (Excel + DB tolerant) | `Not Yet Started`, `At Risk`, `Behind Target`, `On Track`, `Completed`, `Not Applicable` |

**Default on creation:** `Open` (UI) / equivalent to "Not Yet Started" in MDLZ semantics.

**Mapping on Excel import** (full → simplified):
- `Not Yet Started`, `At Risk`, `Behind Target` → `Open`
- `On Track` → `On Track`
- `Completed` → `Completed`
- `Not Applicable` → `Completed` (counts as closed for KPI purposes)

**Mapping on Excel export** (simplified → full):
- `Open` is left as-is but the dropdown offers the full set so offline editors can pick a more specific value.

## 3. Priorities

Exact strings from MDLZ Dropdowns sheet:
- `HIGH (immediate action required)`
- `MEDIUM (to be improved)`
- `LOW (to be reconsidered)`

Visual convention:
- HIGH → red badge; cell red fill in Excel; left border red on cards
- MEDIUM → amber
- LOW → grey/blue

## 4. Sections (MDLZ Standard)

Exactly 10 sections, exact strings:

1. `1. HSE`
2. `2. HED`
3. `3. ELECTRICAL`
4. `4. FMEA`
5. `5. MECHANICAL`
6. `6. QUALITY`
7. `7. OPERATIONS`
8. `8. TRAINING AND MANUALS`
9. `9. PREPARATION FOR SHIPPING`
10. `10. PROJECT SPECIFIC QUESTIONS`

Chart abbreviations (English short, used in KPI section bar chart):

| Full | Abbr |
|------|------|
| 1. HSE | HSE |
| 2. HED | HED |
| 3. ELECTRICAL | ELE |
| 4. FMEA | FMEA |
| 5. MECHANICAL | MECH |
| 6. QUALITY | QUAL |
| 7. OPERATIONS | OPS |
| 8. TRAINING AND MANUALS | TRAIN |
| 9. PREPARATION FOR SHIPPING | SHIP |
| 10. PROJECT SPECIFIC QUESTIONS | SPEC |

## 5. Responsible Company

Two values only (per MDLZ standard):
- `MDLZ`
- `Supplier`

**Rule:** Responsible Company is more important than Responsible Person. Reports and filters key off Company first.

The legacy "Third party" value is no longer used; on import, treat it as `Supplier`.

## 6. FAT / SAT / FAT+SAT

- `FAT` — Factory Acceptance Test (at supplier site)
- `SAT` — Site Acceptance Test (at MDLZ plant)
- `FAT+SAT` — combined protocol used in some projects

A project has one test_type. A punch item may have its own test_type (different from project) — typically same as project but not enforced.

## 7. Until When (Deadline Categories)

Exact strings (not free-form dates — categories from MDLZ standard):
- `Before Shipment`
- `During Installation`
- `After Installation`
- `After SAT`

A separate `completion_date` field holds the actual date when status becomes Completed.

## 8. Project Ownership

- `projects.owner_id` = creating user. Read/write via RLS.
- A trigger automatically inserts the owner into `project_members` as role `pm` on insert.
- Other members are added via `inviteMember(projectId, email)` and gain access via RLS helper `is_member(pid)`.
- Email-only invites (user not yet registered) are allowed; row exists in `project_members` with NULL `user_id`. When they later sign up with that email, manual linking is currently required.

## 9. Project Leader

- Free-text field on `projects.project_leader`
- Used as a filter dimension on KPI screen (ALL LEADERS / specific name)
- Displayed on project cards
- NOT a foreign key to users (intentionally — leader may be external)

## 10. KPI Rules

See `docs/kpi-system.md` for full detail. Headline rules:

- **Closure %** = `Completed / (Total − Not Applicable)`. If denominator is 0, show 0% or N/A.
- **ALL PROJECTS** view aggregates across all projects the current user is a member of.
- **Project Leader filter** filters projects by `projects.project_leader = <name>` then aggregates punches across those projects.
- KPI cards drill down into the corresponding subset of punches (clicking "5 Open" shows those 5).
- Section bar chart shows only sections that have at least 1 punch in the current view.

## 11. Import Rules

A row from an Excel sheet is treated as a valid Punch Item **if and only if** both conditions hold:

- **Condition A:** at least one of columns `D` (Where), `F` (Issue), `G` (Action) is non-empty
- **Condition B:** at least one of columns `I` (Priority), `K` (Status), `N` (Section) is non-empty

Otherwise the row is skipped silently. This filter rejects:

- Empty rows
- Headers and metadata rows
- "PROJECT INFORMATION", "FORMAL QUOTATION", "PO NUMBER"
- Title blocks, summary tables, legends
- Signature blocks at the bottom of the sheet

Rationale: a real punch must describe a thing (text) **and** classify it (meta). One without the other is structural noise from the MDLZ template.

Validated against `Silo_For_Fat_-_Punch_List.xlsx`: pre-fix loaded ~80 garbage rows; post-fix loads exactly **38 real punches** (rows 5–42).

## 12. Export Rules

The export is intended to be a **drop-in replacement** for the MDLZ standard punch list. Constraints:

- Column layout must match exactly: B=ID, C=FAT/SAT, D=Where, E=Picture, F=Issue, G=Action, H=Responsible Person, I=Priority, J=Until When, K=Completion Status, L=Completion Date, M=Responsible Company, N=Section ID, O=Comment if not possible.
- Header on row 4 (rows 1–3 reserved for title/notes).
- Data validation dropdowns on columns C, I, J, K, M, N (Status uses the full 6-value MDLZ set).
- AutoFilter on header row.
- Frozen pane below row 4.
- HIGH priority cells: red fill, white bold text.
- Completed status cells: light-blue fill.
- Photos embedded into column E cells with `editAs: 'oneCell'` so they move with sorts/filters.
- File name: `PunchList_<projectName-sanitized>_<YYYY-MM-DD>.xlsx`.
- `wb.creator = 'MDLZ PunchList'`.

## 13. Project Selection Rules

- **There is always an active project context** for Dashboard, Punch List, New Punch, and (when not ALL PROJECTS) KPI.
- The active project is selected by:
  1. Clicking a project card on the Projects screen, or
  2. Using the ◀ ▶ arrows on Dashboard / Punch List / KPI / New Punch headers, or
  3. Using the dropdown / project selector overlay.
- The active project persists during the session.
- The current project name must be visible on every screen where a punch can be created or viewed — to prevent the user from adding punches to the wrong project.

## 14. New Punch — Wrong Project Prevention

The New Punch form must visually emphasize the destination project at the top:
- Project name in BOLD UPPERCASE
- A "Pridávam punch do projektu" banner with the project name
- The Save button references the project by name: "💾 Uložiť do projektu SILO FOR FAT"

This redundancy is intentional. A field engineer on a phone with poor lighting must never wonder which project they're editing.

## 15. Dashboard Rules

The Dashboard is a per-project landing page. It shows:
- Current project name (BOLD UPPERCASE) + Punch List subtitle
- Project switcher arrows
- Current date / day of week / week number (planned)
- Mini calendar with deadline markers (planned)
- KPI strip (Open / On Track / Closed / Total)
- Quick stats tiles (planned)
- CTA to add a new punch

The Dashboard is read-only navigation — no editing happens here.

## 16. Validation Rules

- **No fields are required on Punch creation.** Partial drafts are valid. This is intentional: an engineer in the field may capture a photo + location and complete the rest later.
- **No fields are required on Project creation** except `name`.
- **Email format** is validated by Supabase Auth, not by the app.
- **Photos** must be `image/*`. No size cap enforced (Supabase Storage has its own).
- **Excel imports** never reject the file; they filter rows. A file with zero valid punches creates an empty project and a toast.
