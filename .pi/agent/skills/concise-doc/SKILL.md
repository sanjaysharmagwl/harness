---
name: concise-doc
description: Write, edit, and review concise, low-cognitive-load documents with language models. Use whenever drafting or refining any document (notes, memos, specs, reports, research notes). Applies BLUF, Pyramid Principle, SCQA, MECE, atomic/evergreen notes, and an LLM condense-and-critique loop to cut verbosity.
---

# Concise Document Skill

Use this skill whenever you ask a language model to produce a document, or when you want to review/condense a document an LLM already wrote. Its goal is to reduce verbosity and cognitive overload by forcing structure, front-loading the answer, and splitting content into atomic, linkable units.

## When to invoke

- `/skill:concise-doc` before drafting a new document with an LLM
- `/skill:concise-doc condense <file>` to shrink an existing verbose document
- `/skill:concise-doc review <file>` to critique a draft for cognitive load and verbosity
- Automatically, when the task matches "write a document / memo / spec / report / notes"

## Core frameworks (apply all)

### 1. BLUF — Bottom Line Up Front
State the answer, recommendation, or decision in the first paragraph (or the title/summary block). Everything that follows exists only to support or qualify that bottom line. Do not build suspense.

### 2. Pyramid Principle (Barbara Minto)
Lead with the conclusion, then present supporting arguments grouped beneath it. Each level summarizes the level below. If a reader only reads the first line of each section, they should still get the full message.

### 3. SCQA — Situation, Complication, Question, Answer
Open narratives with exactly four beats:
- **Situation:** shared context the reader already accepts
- **Complication:** what changed or went wrong
- **Question:** the problem this document answers
- **Answer:** your recommendation / conclusion

### 4. MECE — Mutually Exclusive, Collectively Exhaustive
Organize sections so they do not overlap (mutually exclusive) and together cover everything relevant (collectively exhaustive). No redundant sections, no gaps.

### 5. Atomic / Evergreen notes (Zettelkasten-style)
One idea per document/section. Give each atomic unit a clear title and link related units explicitly. Prefer many short, linked documents over one long monolithic file.

## LLM invocation template

When asking a model to write a document, paste this system-style constraint first:

> Write a concise, low-cognitive-load document. Follow BLUF: put the bottom line in the first paragraph/title block. Use the Pyramid Principle (conclusion first, supporting arguments after). Structure with SCQA where narrative is needed. Keep sections MECE (no overlap, full coverage). One idea per section; prefer short paragraphs (2–4 sentences), bullets, and tables over walls of text. Include a one-line "TL;DR" summary at the top. Use descriptive headings. Avoid filler phrases ("It is important to note," "In today's landscape," "delve," "tapestry"). If you are unsure, state uncertainty plainly rather than hedging at length. Target length: [N] words or fewer.

## Document template

See `TEMPLATE.md` for a copy-pasteable frontmatter + structure template.

## Condense & review checklist

See `CHECKLIST.md` for a pre-flight checklist and a model-powered condense loop.

## Recommended invocation flow

1. `/skill:concise-doc` — load the skill
2. Paste your source material and the LLM invocation template above
3. Ask the model to draft, then run the condense loop: `Critique this draft for verbosity and cognitive load, then rewrite it at half the length without losing the bottom line or any required evidence.`
4. Save to `TEMPLATE.md` structure; link related documents instead of duplicating content.

## Files in this skill

- `TEMPLATE.md` — document template (frontmatter + structure)
- `FRAMEWORKS.md` — quick reference for BLUF, Pyramid, SCQA, MECE, ABT
- `CHECKLIST.md` — pre-flight + condense-check checklist
