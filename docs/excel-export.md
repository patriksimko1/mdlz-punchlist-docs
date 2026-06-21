# Excel Export

## Goal

Generate an `.xlsx` file that is a drop-in replacement for the MDLZ standard punch list template, suitable for offline editing in Excel and for sending to MDLZ stakeholders.

## File Location in Code

- `src/lib/excelExport.js` — function `exportPunchListToExcel(project, items)`
- Constants `PRIORITY_OPTS`, `STATUS_OPTS_FULL`, `COMPANY_OPTS`, `SECTION_OPTS`, `TESTTYPE_OPTS`, `UNTILWHEN_OPTS` are exported and used both by the UI dropdowns and the Excel data validations.

## What gets generated

A single-sheet workbook named `FAT+SAT Punch List` with:

1. Title in `B1` merged across `B1:F1`: `FAT+SAT PUNCH LIST for Project: <name>`
2. Header row on row 4 with bold text and grey fill
3. Data rows from row 5 onward
4. Borders on all cells
5. Wrapped text in all data cells
6. Photos embedded in column E for any item with a `photo_url`
7. Data validation dropdowns on columns C, I, J, K, M, N
8. AutoFilter on `B4:O4`
9. Frozen pane below row 4 (`ySplit: 4`)

File name: `PunchList_<projectName-sanitized>_<YYYY-MM-DD>.xlsx`

Workbook metadata: `wb.creator = 'MDLZ PunchList'`

## Column Layout (B → O, FIXED)

| Col | DB field | Header | Width |
|-----|----------|--------|-------|
| B | punch_number | ID | 6 |
| C | test_type | FAT, SAT? | 9 |
| D | location | WHERE IN THE EQUIPMENT /LINE? | 24 |
| E | photo_url | PICTURE? | 22 |
| F | issue | WHAT IS THE ISSUE? | 32 |
| G | action | WHAT ACTION IS NEEDED? | 32 |
| H | responsible | RESPONSIBLE PERSON? | 18 |
| I | priority | PRIORITY? | 22 |
| J | until_when | UNTIL WHEN? | 16 |
| K | status | COMPLETION STATUS? | 16 |
| L | completion_date | COMPLETION DATE? | 16 |
| M | company | RESPONSIBLE COMPANY? | 18 |
| N | section | SECTION ID? | 22 |
| O | comment_na | Comment if not possible to provide | 30 |

The layout matches the MDLZ template **column for column**. Do not change column positions. Do not insert new columns. New fields go in new columns to the right of O, never inside B–O.

## Photo Embedding

```js
if (item.photo_url) {
  const buf = await urlToBuffer(item.photo_url)
  const ext = item.photo_url.toLowerCase().includes('.png') ? 'png' : 'jpeg'
  const imgId = wb.addImage({ buffer: buf, extension: ext })
  ws.addImage(imgId, {
    tl: { col: colIndex('E') - 1 + 0.1, row: r - 1 + 0.1 },
    ext: { width: 130, height: 105 },
    editAs: 'oneCell'
  })
}
```

- `editAs: 'oneCell'` ensures the photo moves with the row when filtered or sorted.
- Failed fetches (network, deleted blob) fall back to the literal string `'NA'` in the cell — never crash the export.
- Row height bumped to 95 px for rows with photos, 30 px otherwise.

## Data Validation Dropdowns

| Column | Source list |
|--------|-------------|
| C | `TESTTYPE_OPTS` (FAT / SAT / FAT+SAT) |
| I | `PRIORITY_OPTS` (HIGH / MEDIUM / LOW with full text) |
| J | `UNTILWHEN_OPTS` (Before Shipment / During Installation / After Installation / After SAT) |
| K | `STATUS_OPTS_FULL` (the 6-value MDLZ standard set) |
| M | `COMPANY_OPTS` (MDLZ / Supplier) |
| N | `SECTION_OPTS` (1. HSE … 10. PROJECT SPECIFIC QUESTIONS) |

Dropdowns are applied to every data row plus 50 empty rows below (so users can add new rows in Excel and still get the dropdowns).

ExcelJS data validation syntax used:
```js
cell.dataValidation = {
  type: 'list',
  allowBlank: true,
  formulae: [`"${list.join(',')}"`]   // inline list, comma-separated
}
```

**Caveat:** inline lists are size-limited (~255 chars). Long combined strings can break this — the longest list (`STATUS_OPTS_FULL` joined) is well under the limit. Do not add many more values.

## Cell Highlighting

- HIGH priority cell (column I): red fill `FFFF0000`, white bold text.
- Completed status cell (column K): light blue fill `FF00B0F0`.

Other status / priority combinations remain unfilled. These two highlights match the original MDLZ template's visual conventions.

## Status Export Strategy

The app UI uses simplified statuses (`Open` / `On Track` / `Completed`). The Excel export's dropdown offers the **full** MDLZ set so an offline editor can pick a more specific value like "At Risk" or "Behind Target". When re-imported, those richer values map back to the simplified set per the rules in `docs/excel-import.md`.

This means: a punch saved as `Open` in the app exports with value `Open` in the cell — but the cell's dropdown menu offers all 6 standard values to the offline editor. An editor can pick `At Risk` and it will round-trip back through import correctly.

## What NOT to do

- ❌ Don't add new columns inside B–O
- ❌ Don't change the header row number (must be row 4)
- ❌ Don't replace ExcelJS with a different library — `exceljs` is the only one with reliable image embedding + data validation
- ❌ Don't switch to `.xlsm` (macros). Plain `.xlsx`.
- ❌ Don't compress photos client-side — the original quality matters for engineering documentation
- ❌ Don't include hidden sheets, named ranges, or `defined names` — keep the file simple

## Filename Sanitization

```js
const fname = `PunchList_${(project.name || 'export').replace(/[^a-z0-9]/gi, '_')}_${new Date().toISOString().slice(0,10)}.xlsx`
```

Strips all non-alphanumeric characters from the project name (including spaces, Slovak diacritics) and replaces them with `_`. Date is ISO format. This produces filenames safe for every OS and email client.

## Known Limitations

- No backwards round-trip of photos: exported file has photos, but importing the same file does not extract them back. See `docs/excel-import.md`.
- Photo aspect ratio is fixed at 130×105 px. Wide panoramic photos get cropped visually but the underlying image is preserved.
- File size grows ~50 KB per photo. A 100-item project with all photos can exceed 5 MB — fine for email but may need a service for very large projects.

## Stable ID for Round-Trip

The `punch_number` in column B is the stable identifier for a future round-trip update flow (see roadmap). The DB `id` (UUID) is NOT exported — it would clutter the spreadsheet and is not part of the MDLZ template.

When/if "import updates existing punches" is implemented, the match key is `(project_id, punch_number)`. See `docs/roadmap.md` item ZMENA-9.
