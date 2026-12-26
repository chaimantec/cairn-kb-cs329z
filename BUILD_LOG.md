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
| 4, 5, 6 | [Run 2](#run-2--lectures-46-started-2026-12-26) |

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

## Run 2 — lectures 4–6 (started 2026-12-26)

Settings as in run 1: same repo and author, PDFs linked not committed, figure slides rendered.

- [x] raw/slides/04, 05, 06 — transcribed from page images by Sonnet readers; `--verify` matches 68, 132 and 86 headings.
      Lecture 4 prints 1–71 without 14, 66 and 67: slide = page for 1–13, page + 1 for 15–65, page + 3 for 68–71.
      Lectures 5 and 6 print no numbers; slide = page. No deck states a licence
- [x] Figure audit of each deck by independent Sonnet readers with high-resolution crops, 85 slides (26, 26, 33). No wrong
      value, series or arrow. Three wording fixes: lecture 4 slide 68 (which scores are bold), lecture 6 slide 24 (a
      missing label, and where the References sit) and slide 49 (what the red arrows join)
- [x] raw/transcripts/04, 05, 06 — edited and checked against `original/`: 48, 80 and 60 changes; marks identical (102,
      100, 99); numbers identical except for two editor's notes in lecture 4; paragraph word ratios 0.977–1.108,
      0.994–1.075 and 0.984–1.071. Lecture 4 at 31:13 keeps "Matlab" as captioned, with a note that it is probably Meta
- [x] raw/images/04, 05, 06 — 30, 27 and 43 slides rendered, 11 MB. Left out: titles, dividers, recaps, build steps
      (lecture 5 slide 57 repeats 56), text, code, and tables and formulas transcribed exactly
- [x] wiki/04, 05, 06 lecture pages
- [x] Topic pages: 10 new (learning to use tools, tool interfaces and MCP, evaluating tool use, DSPy, LangGraph, agent
      harnesses, durable execution and observability, workflow patterns, actions as code and planning, context management
      patterns). `tool-use.md` became the overview of the tool pages; ReAct fine-tuning, the limits of self-correction and
      CRITIC went into `reasoning-in-agents.md`; six other topic pages were updated
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Slips on the slides. Flagged on a page: lecture 6 slide 52 prints a ParallelQA latency for LLaMA-2 that contradicts its
      speedup; its slide 46 caption says code takes fewer turns, which fails for text-davinci-003. Lecture 4: slide 23
      prints 1,400 where 14,000 was said; slide 24's March 10, 2019 was a Sunday, not a Thursday; slide 62 says both 16k
      and "6000+". Lecture 5: slide 50 credits RLM to the ReAct URL. Lecture 6: slide 42 repeats slide 41's URL and has an
      unlabelled grey line; slide 59 credits an image it does not show; slides 44 and 45 spell "CodeAct1" two ways
- [x] verify_kb.py clean, review section read; anchors, quotations and timestamps checked by script; two renders looked at
- [x] Commit and push; section moved to BUILD_LOG.md
