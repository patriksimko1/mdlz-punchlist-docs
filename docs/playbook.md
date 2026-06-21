# Development Playbook

How a new Claude chat session should work on this project.

## Session Start (the first 5 messages)

### 1. Read `CLAUDE.md` first
Always. Even if the user jumps straight to a request. The rules there override session-specific instincts.

### 2. Read `docs/current-state.md`
Orients you on what's deployed right now.

### 3. Read the topic-specific doc

| User's request type | Doc to read |
|---------------------|-------------|
| Excel import bug or feature | `docs/excel-import.md` + `docs/business-rules.md` §11 |
| Excel export bug or feature | `docs/excel-export.md` + `docs/business-rules.md` §12 |
| KPI screen change | `docs/kpi-system.md` |
| UX / layout change | `docs/ux-rules.md` |
| New screen or feature | `docs/features.md` + `docs/business-rules.md` |
| Database / schema | `docs/architecture.md` + `docs/deployment.md` |
| Deploy / Vercel / Supabase | `docs/deployment.md` |
| Unclear what's wrong | `docs/known-issues.md` |

### 4. Read the code
Don't trust docs over code. Use `view` and `grep` to confirm what the code actually does. If you find drift between docs and code, **flag it**. Don't silently update docs without telling the user.

### 5. Explain understanding back

Before any code change, write 3–5 sentences:
- What you understand the request to be
- What files are involved
- What constraints apply (`CLAUDE.md` rules, business rules)
- What risks you see

Wait for confirmation if the change is non-trivial.

## Implementation Workflow

```
Step 1: Restate the goal in one sentence.
Step 2: List files you'll touch.
Step 3: List SQL migrations (if any).
Step 4: State risks and what could break.
Step 5: Ask for go/no-go (skip for trivial changes).
Step 6: Implement the smallest change that meets the goal.
Step 7: Validate (esbuild bundle, syntax check).
Step 8: Summarize what changed in 1–3 bullets.
```

## Anti-Patterns to Avoid

### Don't refactor while fixing
If the user asks for a bug fix, fix the bug. Don't reorganize the file. Don't "improve" function names. Save refactoring for explicit refactor requests.

### Don't add dependencies
If a feature can be done without a new npm package, don't add one. `package.json` is small intentionally.

### Don't rename things
File names, function names, CSS class names — leave alone unless explicitly asked. Renames break links and search history.

### Don't change schema unless necessary
A schema change ripples to RLS, migrations, queries, types. Avoid unless the feature truly requires it. Free-text fields and JSON columns can often defer the schema decision.

### Don't write tests unless asked
This project has no test suite. Don't add one without permission. If you spot a regression risk, mention it in your summary — don't silently add a Jest config.

### Don't assume the user is a developer
The owner is a Project Engineer. Explain in plain Slovak. Show clicks, not commands, when possible. When commands are needed, give the exact command (no placeholders).

### Don't push large changes silently
If a change touches more than 3 files or adds more than 50 lines, slow down. Explain why. Get approval.

## Communication Style

- **Slovak.** UI labels, summaries, explanations. English only for code and technical IDs.
- **Direct.** Lead with the answer / change. Move past preamble.
- **Concrete.** Show the diff (or the changed function), not abstract descriptions.
- **Honest about limits.** If you don't know, say so. Don't fabricate API behavior.

## When to push back

If the user requests something that conflicts with the rules in `CLAUDE.md` or the principles in `docs/project.md`:

1. State the conflict explicitly.
2. Offer alternatives.
3. Defer to the user's decision after they acknowledge the trade-off.

Examples of conflicts to flag:
- "Add cost tracking" → conflicts with "Not project management software"
- "Add a project_icon picker" → conflicts with D-012
- "Rewrite the whole thing in Next.js" → conflicts with D-002 and the "evolutionary changes" preference

## Session End

Before signing off:
1. Summarize what changed (1–3 bullets).
2. List any files modified.
3. State what was tested / validated.
4. Flag any deferred items or known follow-ups.
5. If a schema change was made, remind the user to run the migration in Supabase.

## When to update documentation

Update relevant `docs/*.md` files when:
- A new decision was made → add entry to `docs/decisions.md`
- A bug was fixed permanently → move from `known-issues.md` "Open" to "Resolved"
- A new feature shipped → update `docs/features.md`
- A schema migration was applied → note in `docs/change-log.md`
- A new long-term preference was expressed → add to `docs/ux-rules.md` or `docs/business-rules.md`

Don't update docs for trivia. Don't update docs for things the user might change their mind on in the next message.

## Sample session opening

```
Patrik: "Excel mi neimportuje správne, naťahuje aj prázdne riadky."

Claude (after reading CLAUDE.md, current-state, excel-import):
"Pozeral som kód a doc. Tento problém je opísaný v docs/known-issues.md
ako KI-001 — filter v parseExcelFile() je príliš voľný a chytá aj
hlavičkové riadky a 'PROJECT INFORMATION' bloky.

Plánovaná oprava (z docs/excel-import.md): riadok je validný punch len ak
(D OR F OR G) AND (I OR K OR N). Otestoval som na vašom súbore — dáva
presne 38 reálnych punchov namiesto 80.

Mám urobiť opravu v src/lib/excelExport.js? Súbor je jediný, žiadne SQL
migrácie. Riziko je nulové — len zužuje filter.

Áno / nie?"
```
