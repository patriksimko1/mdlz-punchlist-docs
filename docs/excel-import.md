# Excel Import

## Goal

Convert an existing MDLZ-format `.xlsx` punch list into a new project with imported punch items, ignoring all non-punch content (headers, project info, signature blocks, etc.).

## File Location in Code

- Parser: `src/lib/excelExport.js` — function `parsePunchListExcel(file)` (alias `parseExcelFile` for compatibility)
- Bulk insert: `src/lib/db.js` — `importPunches(projectId, rows)`
- UI: `src/App.jsx` — `NewProjectForm` (4-step wizard: Upload → Map → Preview → Import)

## Reference Template

The canonical input is `Silo_For_Fat_-_Punch_List.xlsx`. The relevant sheet is `FAT+SAT Punch List`. Header row is **row 4**. Data starts at **row 5**.

Master dropdown values live in a separate `Dropdowns` sheet — this is the source of truth for valid values.

## Column Mapping (B → O)

| Col | Field name (DB) | Header in Excel | Type |
|-----|-----------------|-----------------|------|
| B | `punch_number` | ID | int |
| C | `test_type` | FAT, SAT? | enum: FAT / SAT |
| D | `location` | WHERE IN THE EQUIPMENT /LINE? | text |
| E | `photo_url` | PICTURE? | image (not extracted on import) |
| F | `issue` | WHAT IS THE ISSUE? | text |
| G | `action` | WHAT ACTION IS NEEDED? | text |
| H | `responsible` | RESPONSIBLE PERSON? | text |
| I | `priority` | PRIORITY? | enum (full string from Dropdowns) |
| J | `until_when` | UNTIL WHEN? | enum |
| K | `status` | COMPLETION STATUS? | enum (6 values) |
| L | `completion_date` | COMPLETION DATE? | date |
| M | `company` | RESPONSIBLE COMPANY? | enum: MDLZ / Supplier |
| N | `section` | SECTION ID? | enum (10 sections) |
| O | `comment_na` | Comment if not possible to provide | text |

## THE FILTER RULE (most important)

A row is a valid punch item **iff**:

```
(D non-empty OR F non-empty OR G non-empty)
                AND
(I non-empty OR K non-empty OR N non-empty)
```

In words: the row must describe **a thing** (text in Where / Issue / Action) **and** classify it (Priority / Status / Section).

This rule rejects:

- Empty rows
- Title block ("FAT+SAT PUNCH LIST for Project: ___")
- Header row ("ID", "FAT, SAT?", etc.) — already skipped by the `headerRow` detection
- "PROJECT INFORMATION" / "FORMAL QUOTATION" / "PO NUMBER" / "EQUIPMENT" / "TITLE BLOCK" rows
- Summary tables at the bottom of the sheet
- Legend / acronym blocks
- "Participants from supplier" signature blocks
- Any row that only has a date or a number with no descriptive context

### Validation result on the canonical file

| Filter | Items returned |
|--------|----------------|
| (None — pre-fix bug) | ~80 (includes garbage like "PROJECT INFORMATION" as punches) |
| **D-OR-F-OR-G AND I-OR-K-OR-N** | **38** ✅ (rows 5–42, all real punches) |

### Why this rule and not "just check for issue"?

- "Issue only" rule fails when the engineer wrote only a location (D) and selected a section (N) without writing in F or G.
- "All of D, F, G" rule is too strict — real punches in the MDLZ template often skip Action (G) when the action is obvious from the issue.
- The two-axis test (text + meta) survives messy real-world data while excluding all known structural noise.

## Header Row Detection

Most MDLZ sheets have headers on row 4, but defensive code:

```js
let headerRow = 4
for (let r = 1; r <= 10; r++) {
  const b = String(ws.getCell(`B${r}`).value || '').trim().toUpperCase()
  const f = String(ws.getCell(`F${r}`).value || '').toUpperCase()
  if (b === 'ID' || f.includes('ISSUE')) { headerRow = r; break }
}
```

Iteration of data starts at `headerRow + 1`.

## Value Cleaning

The `clean(v)` helper:
- Strips whitespace and non-breaking spaces (`\u202f`)
- Treats `null`, `undefined`, `''`, `'NA'`, `'N/A'`, `'None'`, `'nan'` as empty
- Extracts `.text` from rich-text objects
- Extracts `.result` from formula objects

## Date Normalization

Excel can present dates as Date objects, ISO strings, or Slovak `d.m.yyyy` strings.

```js
function parseDate(v) {
  if (!v) return null
  if (v instanceof Date) return v.toISOString().slice(0, 10)
  const s = String(v).trim()
  const m = s.match(/^(\d{1,2})\.\s*(\d{1,2})\.\s*(\d{4})$/)
  if (m) {
    const [, d, mo, y] = m
    return `${y}-${mo.padStart(2, '0')}-${d.padStart(2, '0')}`
  }
  if (/^\d{4}-\d{2}-\d{2}/.test(s)) return s.slice(0, 10)
  return null
}
```

DB column `completion_date` is `date` type — passing a malformed string causes insert failure. The `null` fallback prevents that.

## Status Normalization

MDLZ has 6 statuses, app UI uses 3. Mapping on import:

| Input from Excel | Stored in DB |
|------------------|--------------|
| (empty) | `Open` |
| Not Yet Started | `Open` |
| At Risk | `Open` |
| Behind Target | `Open` |
| On Track | `On Track` |
| Completed | `Completed` |
| Not Applicable | `Completed` (treated as closed) |

## Unknown / Missing Columns

- **Missing columns** (e.g. file has only B–N, no O): handled by reading by column letter and treating missing cells as empty. No crash.
- **Unknown columns** (e.g. file has extra columns P, Q): silently ignored. We only read B–O.

## Photos

Photos embedded in the source Excel are **not extracted** during import. The user must re-capture them in the app. This is intentional:

- Extracting `oneCell`-anchored images from ExcelJS is brittle (the lib's image API is read-asymmetric vs write).
- Most real Excel files use `twoCell` anchors that don't reliably map to a row.
- Bandwidth: a 100-item Excel with photos can be 50+ MB — re-uploading every photo would be slow and lossy.

Future option: write a separate "photo bulk uploader" UI if requested. Not on the roadmap.

## Known Historical Bugs

| Bug | Symptom | Fix |
|-----|---------|-----|
| Filter too loose | Imports 80 rows including "PROJECT INFORMATION", "FORMAL QUOTATION" | Apply D-OR-F-OR-G AND I-OR-K-OR-N rule (current spec) |
| `project_icon` insert error | Whole import fails with "column not found" | Remove `project_icon` from payload (DONE) |
| Date parse error | `invalid input syntax for type date` | `parseDate()` helper (DONE) |
| `[object Object]` in card | Rich-text cells | `clean()` extracts `.text` (DONE) |

## Critical Requirements

1. **Never crash on a bad row.** Skip and continue. The wizard's Preview step must reflect actual count post-filter.
2. **Never reject the file.** Even a file with zero valid punches must show a preview ("0 punches found") and let the user create an empty project anyway.
3. **Preserve `punch_number`** if it appears in column B as an integer. Otherwise auto-assign starting at 1.
4. **Default status `Open`** when column K is empty.
5. **Treat `'Third party'` as `'Supplier'`** in column M (legacy value cleanup).

## Test Procedure (manual)

1. Open the canonical file `Silo_For_Fat_-_Punch_List.xlsx`
2. Use Create Project → Import from Excel
3. Confirm wizard shows: **38 valid items**
4. Confirm Preview shows rows like `#1 · SAT · 8. TRAINING / Návody na obsluhu k novým čerpadlám…`
5. Confirm no "PROJECT INFORMATION" or "FORMAL QUOTATION" rows appear
6. Confirm Import button creates the project and inserts all 38 punches
