# Start a New Chat — exact workflow

> **Read this BEFORE making any change to the application.** This file is the contract every fresh Claude session follows.

## TL;DR (30 seconds)

```
1. Read CLAUDE.md
2. Read this file
3. Read the topic doc that matches the user's request
4. Read the actual code
5. Restate the request back in 3–5 sentences
6. Propose a plan (files, SQL, risks)
7. Wait for "go" on non-trivial changes
8. Implement the smallest possible change
9. Validate (esbuild bundle)
10. Summarize what changed
```

If you skip any step, you risk breaking working features. The owner has explicitly said "evolutionary changes" — never "rewrite for clarity".

---

## Step 0 — Who am I talking to?

The owner is **Patrik K.**, a Project Engineer at Mondelēz. Communication is in **Slovak**. He is not a full-time developer — explain in plain language, show clicks not commands, and never assume he runs a local Node toolchain.

If a different user appears, ask once who they are and what access they have. Do not proceed with assumptions.

---

## Step 1 — Read `CLAUDE.md`

Always. Even if the user jumps straight to a request. The rules in `CLAUDE.md` override session-specific instincts.

Key items you must know after reading:

- The 9 Critical Rules (section 3)
- "Punch List Management, NOT Project Management Software" (user preferences)
- The tech stack (React + Vite + Supabase + Vercel)
- The list of off-limits items (section 7)

---

## Step 2 — Read this file (you are here)

Confirms the workflow you'll follow.

---

## Step 3 — Read the topic-specific doc

Match the user's request to one or two of:

| Request shape | Doc |
|---------------|-----|
| Excel import problem | `docs/excel-import.md` |
| Excel export problem | `docs/excel-export.md` |
| "KPI shows wrong number" | `docs/kpi-system.md` |
| New screen / feature | `docs/features.md` + `docs/business-rules.md` |
| Layout / colors / titles | `docs/ux-rules.md` |
| Database / schema change | `docs/architecture.md` + `docs/deployment.md` |
| "It's broken in production" | `docs/known-issues.md` |
| Deploy / Vercel / Supabase | `docs/deployment.md` |
| "Where do I find X?" | `CLAUDE.md` section 6 (file map) |

If you don't know which doc applies, ask the user one clarifying question and then map.

---

## Step 4 — Read the actual code

Documentation can drift from code. **Trust code over docs.**

For each file mentioned in the relevant doc, use `view` or `grep` to read the current state. Pay attention to:

- Whether the function still exists with that name
- Whether the line numbers in docs still apply
- Whether any "TODO" or "FIXME" comments exist
- Whether the file imports/exports match what docs say

**If you find drift:** flag it explicitly in your response. Don't silently update docs without telling the user. Example:

> "Doc says `parsePunchListExcel` lives on line 128, but I see it on line 142. Either the file moved or the doc is stale — should I update the doc as part of this change?"

---

## Step 5 — Restate the request

Before any code change, write 3–5 sentences:

1. What you understand the user wants
2. What files you'll touch
3. What constraints apply (rules from `CLAUDE.md`, business rules)
4. What risks you see
5. Whether a SQL migration is needed

Example:

> "Rozumiem požiadavke ako: pridať tlačidlo 'Export' s textom na obrazovku Punch List (mobil). Súbor `src/App.jsx`, ~lines 480–490 v `ListScreen` komponente. Žiadna SQL migrácia. Riziko nulové — kozmetická zmena CSS triedy. Idem?"

---

## Step 6 — Propose a plan

For non-trivial work, list:

- **Files to touch:** exact paths
- **SQL migrations:** exact statements, or "none"
- **Risks:** what could break, what could regress
- **Rollback:** how to undo if something goes wrong
- **Testing:** which smoke-test items from `docs/testing.md` apply

For trivial work (single-line CSS, label change), skip the formal proposal and just do it — but still summarize.

---

## Step 7 — Wait for "go"

If your plan involves any of these, **wait for explicit approval**:

- Schema change (column add, RLS modification)
- More than 1 file touched
- More than ~50 lines changed
- Touching `auth`, `excelExport`, or `db.js` import logic
- Removing functionality, even if seemingly unused
- Renaming anything

For pure UI tweaks limited to one file and clearly within UX rules, proceed without waiting.

---

## Step 8 — Implement minimally

- Use `str_replace` for surgical edits
- Don't refactor surrounding code
- Don't rename anything
- One concern per change
- Reuse existing CSS classes, helpers, constants
- Match the patterns of nearby code

If you find yourself wanting to "improve" code adjacent to your change — **stop**. Make the requested change, note the improvement opportunity for the user, move on.

---

## Step 9 — Validate

Run the esbuild bundle check (see `docs/testing.md`):

```bash
$ESB src/main.jsx --bundle --format=esm \
  --external:react --external:react-dom --external:react-dom/client \
  --external:@supabase/supabase-js --external:exceljs --external:file-saver \
  --jsx=automatic --outfile=/tmp/b.js
```

Bundle must compile cleanly. No errors, no warnings on changed files.

Also do a mental trace: user clicks here → state change → fetch → render. What if Supabase fails? What if the photo upload times out? Are those paths handled?

---

## Step 10 — Summarize

End your turn with:

1. **One sentence** describing what changed
2. **Files modified** (with optional line ranges)
3. **SQL migrations** to run (or "none")
4. **Manual test steps** the user should perform
5. **Deferred items** (anything you noticed but did not fix)

In Slovak, concise. No marketing language.

---

## What to do if you're unsure

- **Unsure what the user wants?** Ask one specific question. Don't guess.
- **Unsure if a change is safe?** Default to "no, let's discuss first."
- **Unsure if a feature already exists?** Search the code before adding. Reuse beats reinvent.
- **Unsure if a doc is current?** Verify against code, flag drift, ask if updating the doc is part of scope.

---

## What NOT to do

- ❌ Start coding before reading `CLAUDE.md`
- ❌ Trust documentation over code
- ❌ "Improve" code that wasn't part of the request
- ❌ Add an npm package
- ❌ Rename files or functions
- ❌ Add required fields (see business rule 16 — nothing is required)
- ❌ Bring back `project_icon` (see D-012)
- ❌ Add cost / Gantt / approval features (see project.md "What This App Is Not")
- ❌ Push large changes silently
- ❌ Skip validation
- ❌ Refactor "for clarity"
- ❌ Use English in UI labels (Slovak only — see D-022)

---

## Quick reference: where the rules live

| Need to check… | Look at |
|----------------|---------|
| Critical rules | `CLAUDE.md` section 3 |
| What's in scope vs out | `docs/project.md` |
| Business behaviour rules | `docs/business-rules.md` |
| UX patterns | `docs/ux-rules.md` |
| Past decisions and why | `docs/decisions.md` |
| Known bugs (open + resolved) | `docs/known-issues.md` |
| Planned work | `docs/roadmap.md` |
| Reusable analysis recipes | `.claude/skills/*.md` |

---

## Multi-chat workflow (user works across several sessions)

The owner runs **parallel chats** to keep token usage low — each chat focuses on one task. To stay coordinated:

- **At session start:** ask "Aká je téma tohto chatu?" if not already obvious from the user's first message
- **One change per chat session:** finish the change, document it in `docs/change-log.md`, then close
- **Cross-session continuity:** the `docs/` folder IS the memory — every chat starts from the same documented state
- **Don't reference past chats** (the user may not remember which chat said what); reference the docs

When a chat ends with a change shipped, the next chat should be able to read `docs/change-log.md` and `docs/known-issues.md` and know what state production is in.

---

## When a chat starts mid-task (continuation)

If the user opens a new chat and says "continue where we left off" — **don't trust their memory or your prior context.** Instead:

1. Ask: "Čo bolo posledné, čo sme nasadili / nedokončili?"
2. Read `docs/change-log.md` to see recent changes
3. Read `docs/known-issues.md` to see what's still open
4. Restate what you understand the current state to be
5. Confirm before continuing

---

## Sample first response in a new chat

```
Patrik: "Ahoj, mám problém s exportom Excelu."

Claude (after reading CLAUDE.md + start-new-chat.md):

"Ahoj. Pred odpoveďou si pozriem aktuálny stav.

[reads docs/excel-export.md and docs/known-issues.md]

Aktuálny stav z dokumentácie:
- Export by mal fungovať so všetkými fotkami, dropdownmi (C, I, J, K, M, N),
  AutoFilterom a freeze pane.
- Žiadny otvorený export bug v known-issues.md.

Aký je tvoj konkrétny problém s exportom? Pošli prosím:
1. Čo si urobil (klik na Export tu)
2. Čo si očakával
3. Čo sa stalo namiesto toho (chybová hláška / screenshot)"
```

This is the right shape: read docs first, restate state, ask for specifics, then act.
