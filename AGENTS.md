# How this knowledge base is organized

This repo is the knowledge base for **CS329Z — Engineering AI Agents**. It is read
by Cairn's in-extension AI chat, which starts at `INDEX.md`, fetches files over
raw.githubusercontent.com and follows relative markdown links.

The chat never reads this file. It is for whoever builds the KB, and Claude Code
loads it into every step of every build agent, so keep it to the rules every
lecture's build follows. The per-lecture record (licence notices, audit findings,
printed slips, which slides were rendered and why) goes in
[`BUILD_LOG.md`](BUILD_LOG.md); anything the chat needs goes in `INDEX.md`.

## Layout

| Path                | Contents                                                      |
| ------------------- | ------------------------------------------------------------- |
| `INDEX.md`          | Entry point. Course summary + annotated table of contents.    |
| `wiki/`             | Durable pages: one per lecture, plus cross-lecture topics.    |
| `raw/slides/`       | Full text of every slide, numbered by the **printed** number (see below).     |
| `raw/transcripts/`  | Lecture transcripts with `[MM:SS]` marks, lightly edited; `original/` holds the captions as published.           |
| `raw/pdfs/`         | Local copies of the decks. Gitignored: link the course site's URL instead.       |
| `raw/images/`       | Rendered figure slides, linked from the pages using them. |
| `sources.md`        | Crawl inventory: source URL → local file, fetch date.         |
| `TODO.md`           | Open work only. Finished runs move to `BUILD_LOG.md`.       |
| `BUILD_LOG.md`      | Finished runs, one section each. Not needed to answer questions. |

## Conventions

- **INDEX.md is the front door.** The chat reads it first on every conversation.
  Every wiki page must appear there with a one-line description of what it holds.
  An unindexed page is effectively invisible.
- **Relative links only** (`[gradient descent](gradient-descent.md)`,
  `[slides](../raw/pdfs/lecture03.pdf)`). Absolute GitHub URLs break when the
  repo is renamed or forked.
- **Cite everything.** Claims trace back to a transcript timestamp or a slide.
- **Never invent course content.** If the transcript is unclear at some point,
  say so on the page. Do not fill the gap from outside knowledge — the chat
  presents these pages as authoritative material from this course.
- **Prose over fragments.** The chat quotes these pages to learners; bullet
  fragments quote badly.
- **Math in LaTeX**: `$...$` inline, `$$...$$` displayed. Renders both in
  Cairn's chat and on github.com. Never inside a code fence — that shows the
  source instead of the formula. Define each symbol on first use, and follow the
  course's own notation rather than a tidier one, since the learner is comparing
  the page against the lecturer's board.
- **Transcripts get a light copy-edit, never a rewrite.** This course's captions are
  already punctuated, so the edit restores misheard terms (checked against the slide
  file) and labels questions from the room. Nothing is moved, cut or summarized, every
  `[MM:SS]` mark stays, and editorial notes are marked `*[Ed: …]*`. The untouched
  captions stay in `raw/transcripts/original/`. Afterwards compare the two: same marks
  in the same order, every number present or its change explained, word count per
  paragraph close to 1. Notation spoken aloud is reconstructed in `wiki/` only.
- **Two numbering systems.** The site's deck files count guest sessions and the video
  titles do not, so the two differ from the first guest lecture on. Files here use the
  catalog's lecture number. Take a deck from the schedule row, not from its filename.
  A session without a lecture number (guests, the fireside chat) takes the prefix 90, 91, … in date order, so that it never
  collides with a numbered lecture. A session without a deck gets no slide file or image row; label its speakers in the transcript. The prefix is only a file name: in prose call the session by its name.
- **Slide numbers are the printed ones** where a deck prints them, else the PDF page.
  Run `slide_number_map.py` before reading a deck and state the mapping in the slide
  file's front matter.
- **Check that each section describes its own page.** Compare the words in every PDF page's text layer
  with its section and with the two neighbours. A run of build steps can slip by one page and still
  have the right number of headings, in order, which `--verify` passes.
- **Check figures independently.** A second reader compares the figure- and table-heavy
  slides with high-resolution crops. Errors concentrate in charts, arrows and node
  labels. Values read off a chart are written as approximate.
- **Do not rank lectures against each other.**

### Images

Every slide with a figure is rendered (1400px, whole slide), except repeats of a drawing
built up over several pages, tables and formulas the slide file already gives exactly,
section dividers and photographs of course staff. Render with `extract_slide_images.py`
by printed number and place with `embed_slide_images.py`; an image follows the passage
that cites its slide, never between a sentence and the formula it introduces. Captions
name the lecture and the slide, since topic pages mix lectures. Links are relative.
Lecture pages carry a selection, topic pages carry more, and the slide files carry all.
`grep -o 'raw/images/[^)]*' wiki/NN-*.md` lists a page's images.

| Lecture | Files | Where they came from |
| --- | --- | --- |
| 1 | `raw/images/01-intro-to-agentic-systems/` | 35 of 71 pages of `lecture01.pdf` |
| 2 | `raw/images/02-llms-for-builders/` | 63 of 176 pages of `lecture02.pdf` |
| 3 | `raw/images/03-retrieval-augmented-generation/` | 26 of 63 pages of `lecture03.pdf` |
| 4 | `raw/images/04-tool-use/` | 30 of 68 pages of `lecture04.pdf` |
| 5 | `raw/images/05-frameworks-and-orchestration/` | 27 of 132 pages of `lecture05.pdf` |
| 6 | `raw/images/06-agent-design-patterns/` | 43 of 86 pages of `lecture06.pdf` |
| 7 | `raw/images/07-agent-memory-architectures/` | 53 of 103 pages of `lecture07.pdf` |
| 8 | `raw/images/08-multi-agent-systems/` | 43 of 92 pages of `lecture08.pdf` |
| 9 | `raw/images/09-optimization/` | 48 of 125 pages of `lecture09.pdf` |
| 10 | `raw/images/10-data-for-agents/` | 45 of 75 pages of `lecture11.pdf` |
| 11 | `raw/images/11-data-selection-and-quality/` | 44 of 70 pages of `lecture12.pdf` |
| 12 | `raw/images/12-evaluation-and-benchmark-design/` | 35 of 71 pages of `lecture13.pdf` |
| 13 | `raw/images/13-llm-as-judge/` | 38 of 88 pages of `lecture15.pdf` |
| 14 | `raw/images/14-agent-safety/` | 42 of 64 pages of `lecture17.pdf` |
| 15 | `raw/images/15-coding-agents/` | 43 of 84 pages of `lecture18.pdf` |
| 16 | `raw/images/16-proactive-agents/` | 32 of 59 pages of `lecture19.pdf` |
| 90, guest: Terminal-Bench | `raw/images/90-guest-terminal-bench/` | 18 of 64 pages of `lecture10.pdf` |

## Rebuilding

Built and updated by the `cairn-kb` skill. To add newly released lectures,
append entries to `TODO.md` and re-run the skill — it only does unchecked work.
When a run is committed and pushed, move its `TODO.md` section verbatim to
`BUILD_LOG.md`, so `TODO.md` keeps only open work. Add here only a lesson
that applies to every lecture, stated in general form.
