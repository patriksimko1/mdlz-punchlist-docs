# Prompts That Work

Sample prompts the owner has used successfully. Patterns to mimic.

## Pattern 1: Specify the change concretely

✅ **Good:**
> "Spravme, aby graf sekcií ukazoval skratky (ELE, MECH, QUAL) namiesto čísel, a nad stĺpcom nech zostane počet."

Why it worked: specifies *what* to change, *where* (graf sekcií), and *how* (skratky, počet zostane).

❌ **Avoid:**
> "Sprav graf lepší"

Too vague — leads to guessing.

---

## Pattern 2: Reference real files for ground truth

✅ **Good:**
> "Pozri sa, čo mám aj v exceli — som ti tam dával obrázky z roletiek — a aktualizuj dropdowny v aplikácii podľa toho."

Why it worked: anchored the change to a real artifact instead of describing the values in prose.

---

## Pattern 3: State the rule, not the implementation

✅ **Good:**
> "Punch je len taký, ktorý má vyplnené aspoň jedno z D, F, G a zároveň aspoň jedno z I, K, N. Inakšie sú to iné dáta a nemajú byť exportované do aplikácie."

Why it worked: gave the business rule directly. The how-to is then mechanical.

This single prompt drove the entire fix in `docs/excel-import.md`.

---

## Pattern 4: Ask for analysis before implementation

✅ **Good:**
> "Najskôr mi sprav drafty (mobil + desktop), aby som si mohol vyskúšať, ako to bude vyzerať. Potom sa rozhodneme čo podnikneme ďalej."

Why it worked: explicitly separates "explore" from "commit". Drafts are cheap, implementation is expensive.

---

## Pattern 5: One concrete UX issue per request

✅ **Good:**
> "Tu chcem prehodiť poradie: nech je názov projektu BOLD KAPITÁLKY a pod tým malý nápis 'Punch List' — namiesto toho ako je to teraz."

Why it worked: one screen, one change, with the visual outcome described in concrete terms.

---

## Pattern 6: Provide screenshots of the actual state

The owner consistently provides screenshots of what's broken. This works extremely well because:
- The exact UI state is unambiguous
- Comparison to expected state is immediate
- Errors text from the screenshot can be searched in code

When asking for help, attach a screenshot when possible.

---

## Pattern 7: Be explicit about what NOT to change

✅ **Good:**
> "Ale bez toho, aby to malo nejaký nový dopad na export excel punch listu."

Why it worked: explicitly fences off the parts that must keep working. Prevents collateral damage.

---

## Pattern 8: Sequenced multi-step deliverables

✅ **Good:**
> "Sprav analýzu pôvodného kódu čo je s ním. Potom mi sprav sem testovaciu HTML. Následne sa rozhodneme čo podnikneme ďalej."

Why it worked: explicit phases, with a decision gate before commitment. Avoids "do everything at once."

---

## Pattern 9: Reference your prior preferences

✅ **Good:**
> "Tak isto chcem aby si ten Nápis Punch List vymenil za názov projektu a dal nazov projektu BOLD KAPITALKY a pod tým by si dal názov Punch List — v podstate prehodiť poradie."

Why it worked: links the request to an existing pattern ("ako v KPI"). Maintains consistency without re-deciding.

---

## Prompts that drove documentation / decision (verbatim, summarized)

These shaped persistent rules:

- "Responsible Company is more important than Responsible Person." → became business rule
- "Project icon asi nemusíme používať. To zmaž." → led to D-012
- "Chcem aby si tam dal aj nápis EXPORT PUNCH LIST aby to bolo jasné o čo sa jedná." → UX rule for labeled buttons
- "ELE, MECH, QUAL (anglicky, krátke)" + "Áno, číslo nech zostane" → D-017, D-018
- "Modifikovať existujúcu aplikáciu" (chosen over starting over) → architecture rule
- "Nepridávaj zbytočné knižnice, ak to nie je nutné." → constraint on dependencies

---

## Failure modes to avoid in prompts

These patterns have led to wasted work in past sessions:

### "Make it more professional"
Vague. Doesn't yield deterministic output. Replace with a reference: "more like this screenshot" or "match the MDLZ template's table layout".

### "Add X" without saying where
Without screen / file context, Claude has to guess. Always say "on the Dashboard" or "in the New Punch form".

### "Fix everything"
Leads to over-reaching changes that break unrelated things. Break into atomic issues.

### "Start over"
Almost never the right call once a working system exists. Modify in place per `CLAUDE.md` rule #1.

---

## When to invoke a skill

If the request matches one of these patterns, the skill file in `.claude/skills/` has a recipe:

| Request shape | Skill |
|---------------|-------|
| "Why doesn't X work?" | `analyze-bug.md` |
| "Add feature Y" | `implement-feature.md` |
| "Review this code" | `review-code.md` |
| "Excel import is broken" | `review-excel-import.md` |
| "Excel export is wrong" | `review-excel-export.md` |
| "KPI shows wrong number" | `review-kpi.md` |
| "Prepare release" | `create-release.md` |
| "Audit Supabase setup" | `supabase-review.md` |
| "Audit the whole project" | `project-audit.md` |
