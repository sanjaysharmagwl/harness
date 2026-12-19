# Concise Document Checklist

## Pre-flight (before asking the LLM to write)
- [ ] I know the single decision/question this document answers.
- [ ] I know the audience and what they need to do with it.
- [ ] I set a length target (e.g., "under 400 words," "one page").
- [ ] I pasted the BLUF/Pyramid/SCQA invocation constraint (see SKILL.md).
- [ ] I asked for one idea per section, short paragraphs, bullets/tables.

## Condense loop (after the LLM drafts)
Paste this to the model:

> Critique this draft for verbosity and cognitive load. Then rewrite it at roughly half the length without losing the bottom line, any required evidence, or required decisions. Rules: BLUF first (TL;DR block), one idea per section, short paragraphs, bullets/tables over prose, no filler phrases, no hedging stacks. Keep headings descriptive. Preserve all citations/data.

## Final review (before saving)
- [ ] TL;DR / bottom line is in the first block.
- [ ] Skimming only the first line of each section conveys the full message.
- [ ] Sections do not overlap (MECE).
- [ ] One idea per paragraph; paragraphs are 2–4 sentences.
- [ ] Filler phrases and hedging stacks removed.
- [ ] Uncertainty stated plainly in one line, not padded.
- [ ] Related content linked, not duplicated.
- [ ] Length at or under the target.

## Save
- Save using `TEMPLATE.md` structure.
- Add frontmatter: title, status, audience, decision_needed, tl;dr, date, related.
- Link to related atomic notes; do not copy content between documents.
