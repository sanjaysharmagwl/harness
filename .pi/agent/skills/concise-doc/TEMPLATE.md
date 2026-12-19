# Concise Document Template

Copy this frontmatter and structure into every LLM-generated document. Remove sections that do not apply.

```markdown
---
title: <one-line descriptive title>
status: draft | review | final
audience: <who reads this>
decision_needed: <yes/no + due date>
tl;dr: <one-sentence bottom line>
date: <YYYY-MM-DD>
related: <links to linked atomic notes/documents>
---

# <Title>

## TL;DR / Bottom Line
<1–2 sentences: the conclusion, recommendation, or decision. Everything below supports this.>

## Context (Situation)
<Shared context the reader already accepts. 2–4 sentences max.>

## What Changed (Complication)
<What makes this document necessary now. 2–4 sentences max.>

## The Question
<The single problem this document answers. One sentence.>

## Recommendation / Answer
<Your bottom line, restated with action. Bulleted if multiple points.>

## Supporting Evidence
<Grouped under the recommendation. One idea per bullet. Prefer data, examples, or citations over adjectives.>
- <point 1>
- <point 2>

## Options Considered (optional)
<MECE: each option distinct, together exhaustive.>
| Option | Pros | Cons | Fit |
|--------|------|------|-----|
| A | ... | ... | ... |

## Risks / Open Questions
<Short list. Include uncertainty plainly; do not hedge at length.>

## Next Steps
<Numbered actions with owners and dates.>

## Related
<Links to atomic notes/other documents. Do not duplicate content here.>
```

### Writing rules for this template
1. **TL;DR first.** If a reader reads only this block, they get the full message.
2. **One idea per paragraph.** Paragraphs: 2–4 sentences.
3. **Bullets and tables over prose.** Use tables for comparisons; bullets for lists.
4. **No filler.** Cut "It is worth noting," "In the current landscape," "delve," "tapestry," "leverage."
5. **Link, don't duplicate.** If a point is covered elsewhere, link to it instead of repeating it.
6. **State uncertainty.** If something is unknown, say so in one line rather than padding.
