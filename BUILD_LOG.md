# Build log — CS329Z knowledge base

The record of how this knowledge base was built and checked, one section per
finished run, in order: each deck's licence notices and lecture pointers, each
transcript's edit and checks, what each figure audit found, each deck's printed
slips, and which slides were rendered as images and why the others were not.
A run's section is its `TODO.md` checklist, moved here verbatim once the run
was committed and pushed. It holds no unchecked box: open work lives only in
`TODO.md`.

It is a build record, **not needed to answer questions**: every fact a learner
needs is on the wiki page, slide file or transcript it concerns. The rules
every build follows, and each lesson in general form, are in
[`AGENTS.md`](AGENTS.md).

## Index

| Lecture | Runs |
| --- | --- |
| 1, 2, 3 | [Run 1](#run-1--lectures-13-started-2026-12-26) |

## Runs

_Each finished run's section is appended below._

## Run 1 — lectures 1–3 (started 2026-12-26)

Agreed with the user: public repo `chaimantec/cairn-kb-cs329z`, commit as
`chaimantec <nantapon@chaimantec.com>`, PDFs linked not committed, figure slides rendered,
the sibling repos' `LICENSE` (MITNC-1.0) added.

- [x] Crawl <https://cs329z.stanford.edu/> (5 pages; 19 documents recorded as links)
- [x] raw/slides/01, 02, 03 — transcribed from page images by Sonnet readers; `--verify` matches 71, 176 and 63 headings.
      Lecture 1: slide = page; 23 pages print no number. Lecture 2 prints no numbers; slide = page. Lecture 3 prints
      1–64 without 21, so slide = page + 1 from 22 on
- [x] Figure audit of each deck by independent Sonnet readers with high-resolution crops, 67 slides, 7 corrected.
      Lecture 1, 22 slides: 14 (tail of the exam-score curve) and 49 (origin of an arrow). Lecture 2, 29 slides: 2, 90,
      110 and 154. Lecture 3, 16 slides: 34 (which leaves two RAPTOR nodes summarize)
- [x] raw/transcripts/01, 02, 03 — edited inline rather than by a subagent, checked against `original/`: 57, 34 and 54
      changes; marks identical (89, 101, 98); every number difference deliberate; paragraph word ratios 0.966–1.011
- [x] raw/images/01, 02, 03 — 35, 63 and 26 slides rendered, 14 MB. Left out: titles, agendas, dividers, build steps,
      text, code, tables and formulas transcribed exactly, staff photographs. No deck states a licence. Lecture pages
      carry a selection, topic pages more, slide files all
- [x] wiki/01, 02, 03 lecture pages
- [x] Topic pages: 18, one of them course logistics
- [x] sources.md, INDEX.md, AGENTS.md, SEE_ALSO.md, LICENSE, LICENSE.md, kb.json
- [x] Slips flagged on the pages: lecture 1 dates "agent" to the 14th century aloud and the 15th on slides 19–20; its
      slide 45 dates Generative Agents 2025, slide 46 says 2023; lecture 2 swaps two letters at 31:12; lecture 3's
      slide 60 trace uses a birth date absent from the truncated passages
- [x] verify_kb.py clean, review section read; anchors and quotations checked by script
- [x] Commit, push, PATCH kbUrl; confirmed by reading the catalog entry back
