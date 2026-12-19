# Framework Quick Reference

## BLUF — Bottom Line Up Front
**What:** Lead with the conclusion/recommendation/decision in the first paragraph or summary block.
**Why:** Readers decide whether to keep reading in seconds; front-loading respects their time.
**Check:** Does the first paragraph alone convey the point?

## Pyramid Principle (Barbara Minto)
**What:** Conclusion first, then supporting arguments grouped underneath. Each level summarizes the level below.
**Order:** Answer → supporting arguments → evidence/detail.
**Check:** Can a reader skim only the first line of each section and still understand the document?

## SCQA — Situation, Complication, Question, Answer
| Beat | Purpose | Max length |
|------|---------|------------|
| Situation | Shared context the reader accepts | 2–4 sentences |
| Complication | What changed / went wrong | 2–4 sentences |
| Question | The problem this document answers | 1 sentence |
| Answer | Your recommendation / conclusion | 1–2 sentences |

## MECE — Mutually Exclusive, Collectively Exhaustive
- **Mutually exclusive:** sections do not overlap (no redundant coverage).
- **Collectively exhaustive:** sections together cover everything relevant (no gaps).
**Check:** If you merged two sections, would anything repeat? If you removed one, would anything be missing?

## ABT — And, But, Therefore (narrative)
- **And:** established facts / agreement
- **But:** the conflict or complication
- **Therefore:** the consequence / action
**Use:** for introductions, abstracts, and project updates where a story helps.

## Atomic / Evergreen notes
- One idea per note/document.
- Clear, descriptive title.
- Link densely to related notes.
- Prefer many short linked documents over one monolithic file.

## LLM verbosity-cutting phrases (ban list)
Avoid allowing the model to use these without a strong reason:
- "It is important to note that…"
- "In today's rapidly evolving landscape…"
- "delve / delving into"
- "tapestry / rich tapestry"
- "leverage" (use "use")
- "comprehensive overview"
- "It is worth mentioning…"
- hedging stacks ("likely," "potentially," "may suggest," "could indicate") — pick one or state the uncertainty plainly.

## When to apply which
- **Memos, specs, decisions:** BLUF + Pyramid + TEMPLATE.md
- **Project updates, narratives:** SCQA + ABT + BLUF
- **Research notes, knowledge base:** Atomic notes + MECE + linking
- **Any LLM draft:** run the condense loop in CHECKLIST.md
