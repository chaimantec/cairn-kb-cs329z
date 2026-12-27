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
| 1, 2, 3 | [Run 1](#run-1--lectures-13-started-2026-12-26), rechecked in [run 3](#run-3--quality-check-of-lectures-16-started-2026-12-26) |
| 4, 5, 6 | [Run 2](#run-2--lectures-46-started-2026-12-26), rechecked in [run 3](#run-3--quality-check-of-lectures-16-started-2026-12-26) |
| 7 | [Run 4](#run-4--lecture-7-agent-memory-architectures-started-2026-12-27) |
| 8 | [Run 5](#run-5--lecture-8-multi-agent-systems-started-2026-12-27) |
| 9 | [Run 6](#run-6--lecture-9-optimization-started-2026-12-27) |
| 10 | [Run 8](#run-8--lecture-10-what-data-do-agents-need-started-2026-12-27) |
| 11 | [Run 9](#run-9--lecture-11-data-selection-and-quality-started-2026-12-27) |
| 12 | [Run 10](#run-10--lecture-12-evaluation-and-benchmark-design-started-2026-12-27) |
| 13 | [Run 11](#run-11--lecture-13-language-models-as-judges-started-2026-12-27) |
| 14 | [Run 12](#run-12--lecture-14-agent-safety-started-2026-12-27) |
| 15 | [Run 13](#run-13--lecture-15-coding-agents-started-2026-12-27) |
| 16 | [Run 14](#run-14--lecture-16-proactive-agents-started-2026-12-27) |
| Guest: Terminal-Bench (90) | [Run 7](#run-7--guest-lecture-terminal-bench-started-2026-12-27) |
| Fireside chat with Andrew Ng (91) | [Run 15](#run-15--fireside-chat-with-andrew-ng-started-2026-12-27) |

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

## Run 3 — quality check of lectures 1–6 (started 2026-12-26)

Planned 2026-12-26, finished 2026-12-27, after runs 4–15 had added the other recordings. The chat test in D was dropped.

**Errors of meaning found and fixed on the wiki pages**, counting each item listed under A once and leaving out restored hedges:
lecture 1: 6; lecture 2: 8; lecture 3: 8; lecture 4: 7; lecture 5: 8; lecture 6: 8.

**Question to answer:** does each wiki page say what the lecturer said and what the slides show? Links, images,
formulas, slide numbering and `kb.json` counts already pass `verify_kb.py`, so do not spend the run on those.

**Why these checks.** Both builds were compacted twice, at about 355–375k tokens, so some pages may rest partly on a
summary instead of the source.

- Run 1 (lectures 1–3): the first compaction came just after the three lecture pages were written, before any topic
  page. Parts of lectures 2 and 3 were reread before their topic pages; the log shows no full reread of lecture 1.
- Run 2 (lectures 4–6): the first came after the decks were read, before any page was written. All three transcripts
  and deck 5 were reread afterwards. The second came after every page was written.
- Checked so far: 152 slides audited against the PDFs; quotations and anchors by script. Lecture 6's main figures were
  compared with its slide file. **No one has compared the paraphrases of speech with the transcripts.**

**How.** One lecture at a time, in the order below. Read the transcript and slide file in full first, then its pages.
For every claim with a slide or ≈time, open that place and look for: a wrong or missing hedge ("I think", "I believe"),
the wrong speaker, a cause or comparison the lecturer did not make, a number without "about" when it was read off a
chart, outside knowledge, and a citation that points to the wrong place. Fix the page, note what was wrong in one line
under the box, then tick it and commit. If a page has three or more errors of meaning, recheck all of that lecture's pages.

### A. Pages against their sources

Topic pages that mix lectures are listed under each one: check only that lecture's part.

- [x] Lecture 1, first because its topic pages were written without a full reread: `01-intro-to-agentic-systems`,
      `agent-architecture`, `agent-memory`, `reasoning-in-agents`, `workflows-vs-agents`, `reliability-and-safety`, `tool-use`
      Wrong: accuracy-against-cost charts given a cause Yang did not give (also in `test-time-scaling`); ReAct "removes"
      hallucination; "estimated" on AlphaCode 2 instead of AlphaCode; 87% called "overall"; Gorilla's training data and
      motive; reasons invented for the arrows and for semantic memory; lost hedges. HAL "no trend" is now flagged: the table mostly has one
- [x] Lecture 4, whose numbers had the least checking in run 2: `04-tool-use`, `learning-to-use-tools`,
      `tool-interfaces-and-mcp`, `evaluating-tool-use`, `tool-use`, `context-engineering`, `reliability-and-safety`
      (no error in the lecture 4 parts of `tool-use` and `reliability-and-safety`; every number was right)
      Wrong: the first position called the best for every model in lost in the middle; "for years" the model was trained
      to fit the tools; toolkens said to hold up as tools grow, true only of the supervised ones; slide 49's MCP example
      called a weather lookup; REST called documentation; the τ-bench user said to accept a cancellation; a remark about
      GPT-4 examples cited for Claude 2.1; lost hedges on OpenAI and function calling, text as a format, and today's agents.
      Yang's "much better" on multilingual questions is now qualified: GPT-J without tools scores the same
- [x] Lecture 2: `02-llms-for-builders`, `attention-and-transformers`, `linear-attention`, `llm-training-pipeline`,
      `kv-cache-prefill-decode`, `test-time-scaling`, `structured-output`, `context-engineering`, `tool-use`
      Wrong: stages said to differ "mostly" in data, which holds only up to midtraining; a reason invented for care with
      verifiers; "thousands" of SWE-smith tasks; advice on when linear attention is the right choice; sampling given as
      the reason a model is generative; "every" strong model falls on OOLONG; Nemotron-CC-Math called a builder; "most"
      models decoder-only; lost hedges on changing the temperature, code as tool calls, few tools and RLMs
- [x] Lecture 3: `03-retrieval-augmented-generation`, `chunking-and-indexing`, `retrievers`, `retrieval-metrics`,
      `agentic-rag`, `reliability-and-safety`, `course-logistics` (project advice; no error in the last two)
      Wrong: a student's question about specific queries reported as a different one; cross-encoders called "the most
      accurate"; "neither answers the question" where slide 26 asks none; fixed-size chunks called the default; RAG said
      to use the question as its query; a use for Recall@k from outside; the prompt-injection line in Yang's name but
      not Yang's words; slide 49's chart given a dataset it does not name; lost hedges on homework 1, frontier models and small LLMs.
      Yang's "much better than BM25" at 1,000 pairs is now flagged: the chart shows a small lead that is gone by 100 passages
- [x] Lecture 5: `05-frameworks-and-orchestration`, `dspy`, `langgraph`, `agent-harnesses`,
      `durable-execution-and-observability`, `workflows-vs-agents`, `structured-output` (no error in the last one's lecture 5 part)
      The Temporal demo was not skipped, as this plan first said: Ryan ran it and showed its web interface with the
      retries (≈1:03:41–1:06:04), and skipped only the code. The pages now say so
      Wrong: his answer on the main difference between DSPy and LangGraph reported as advice on how to choose; one
      trained model called "best of all" and said to "replace" workflows and agents; GEPA's reflection model called
      stronger; the RLM said to have searched the inbox, which Ryan only guesses; harnesses "built only to solve
      benchmark tasks"; a long run said to be certain to meet a crash; Langfuse said to chart scores over time; the
      system box called the first pillar under a figure where it is second; lost hedges on observability against
      reliability, LangGraph's robustness, docstring detail and subscriptions
- [x] Lecture 6: `06-agent-design-patterns`, `workflow-patterns`, `code-actions-and-planning`,
      `context-management-patterns`, `reasoning-in-agents`, `workflows-vs-agents`, `agent-harnesses` (Pi)
      (no error in the lecture 6 part of `workflows-vs-agents`; every number was right)
      Wrong: a skill's description said to be always in the context, where Ryan says only the names or where to find the
      files; masking "every five or ten turns" given as a rule; the two context principles said to pull against each
      other; Pi chosen "because it is minimal", where he says extensible; "an agent with only a bash tool" for a remark
      about Pi; "Mixture of Agents" from outside; self-correction said of "models" where one was tested; three
      timestamps off by a paragraph; lost hedges on resolving a ticket, ReAct today, CRITIC, STORM's maximum, agentic
      compaction, sub-agent workflows and why Pi is good.
      Two remarks of Ryan's are now flagged: Archon passing o1 "for math" (the chart averages three benchmarks), and
      prompted ReAct getting worse with scale (the chart shows the smallest gap at 540B).
      The chart and table readings changed in the six rechecks were then compared with their slides, and lecture 6's slides 29, 35, 49, 58
      and 68 were measured from pixels. One changed sentence was wrong and is fixed: it had prompted ReAct behind at every
      size, but at 540B it beats Act. One was incomplete: TriviaQA in lecture 3 (slide 20 prints two scores)
- [x] "Questions from the room", all six lecture pages plus `dspy`, `langgraph` and `workflow-patterns` (48 entries): the
      question is what was asked, the answer is the lecturer's, and uncertain answers still sound uncertain.
      Lecture 2 done: one hedge restored, the longer-documents half of an answer added.
      Lecture 3 done: four questions or answers reworded to what was said, three missing ones added.
      Lecture 4 done: four reworded, one missing one added.
      Lecture 5 done (`dspy` and `langgraph` included): six reworded, two missing ones added.
      Lecture 6 done (`workflow-patterns` included): six reworded, seven missing ones added
- [x] Formulas in `attention-and-transformers`, `linear-attention`, `llm-training-pipeline`, `retrievers`,
      `retrieval-metrics`, `learning-to-use-tools` and `evaluating-tool-use`: same symbols and same meaning as the slide.
      Lectures 2, 3 and 4 done (all seven pages): no error

### B. Slides against the PDFs

The 99 rendered slides that no independent reader had checked when this run was planned. Use Sonnet readers with high-resolution crops, one per
deck, returning differences as text. Charts and diagrams first.

- [x] Lecture 1 (15), no error of meaning: 30, 33, 38, 41, 42, 43, 47, 48, 51, 53, 57, 59, 66, 67, 68; also 62 (approximate values)
- [x] Lecture 2 (37), one error, slide 64 ($K^T$ fills a column, not a row): 11, 27, 54, 60, 64, 67, 71, 96, 100,
      102, 106, 107, 109, 111, 113, 114, 116, 117, 121, 122, 133–136, 139, 144, 145, 147, 150, 152, 153, 157, 161, 163, 167, 169, 172; also 105 and 140.
      Read at 1800 px, with close-ups of eight only
- [x] Lecture 3 (13), three small errors, none used on a wiki page: 14 (only two documents reach the generator), 33 (tree edges missing), 36
      (which edges a drawing has); also 12, 25, 28, 31, 38, 39, 44, 45, 51, 53. Read at 1800 px, with close-ups of six.
      Slide 62, checked in run 1, had HotpotQA under the wrong group heading
- [x] Lecture 4 (9), no wrong word or number, four figure descriptions made exact: 8 (which markers the arrows reach), 19, 21, 63
      (categories and collections are separate branches); also 23, 24, 40, 49, 52. Read at 200 dpi, with close-ups of all nine
- [x] Lecture 5 (11), no difference found: 12, 17, 34, 47, 54, 55, 64, 74, 117, 119, 120; also 41, 61, 68, 71 and 125.
      Read at 200 dpi, with close-ups of all sixteen
- [x] Lecture 6 (14), no wrong word, number or arrow, one figure description made exact: 58 (where the red cells start and
      what the dashed outline covers); also 3, 9, 18, 22, 32, 44, 45, 56, 63, 64, 69, 70, 81, and 36, 41, 65, 75, 79.
      Read at 200 dpi, with close-ups of nine

### C. Transcripts

- [x] Read every change between `raw/transcripts/` and `original/` for all six: each restored term is right in its
      sentence, and "Student" and lecturer labels are on the right words.
      Lecture 1 done: 4 more mishearings restored, 2 unjustified edits undone.
      Lecture 2 done: 3 more restored, 2 undone ("theta target" is slide 111's $\theta_{target}$).
      Lecture 3 done: 2 more restored, 3 undone.
      Lecture 4 done: 1 more restored, none undone.
      Lecture 5 done: 3 more restored, none undone.
      Lecture 6 done: 1 more restored, none undone
- [x] The 21 lines with an `[Ed: …]` note: still justified, and carried over to any wiki page that uses the passage.
      Lectures 1–6 done (one note added in lecture 3, two in lecture 4, two in lecture 5)

### D. Whole knowledge base

- [x] Script: every ≈time on every wiki page exists in the transcript it cites (done for lectures 1–6)
- [x] The same fact told on two pages agrees, above all ReAct and Reflexion results, Toolformer and Gorilla, context
      rot, compaction, and workflows against agents.
      Lecture 1 done: Toolformer and Gorilla agree with lecture 4's pages, the email story with lecture 2's.
      Lecture 2 done: Terminal-Bench table agrees with lecture 5's, self-consistency with lecture 1's.
      Lecture 3 done: compounding error and prompt injection agree across its pages and `reliability-and-safety`.
      Lecture 4 done: lost in the middle agrees with `context-engineering`, pass^k and citation figures with `reliability-and-safety`,
      Gorilla with `tool-use`.
      Lecture 5 done: Terminal-Bench table agrees with `context-engineering`, workflows against agents with lecture 6's page.
      Lecture 6 done: ReAct's scores agree with lecture 1's table, compaction with `context-engineering`, Pi with lecture 5's table
- [x] Captions: no truncated or doubled text (`reasoning-in-agents` has "Du et al.,."), and each says what to look at.
      Lectures 1–6 done
- [x] No page still calls a covered lecture uncovered, and no page ranks lectures
- Not done, by the user's decision on 2026-12-27: asking the chat 12 questions, two per lecture, to see that it finds the right page,
  cites correctly, shows an image that loads, and says so when a topic is not covered

### E. Finish

- [x] Update `figure_audit:` in the slide files and `figureAudit` in `kb.json` with the new counts.
      Lectures 1–6 done
- [x] `verify_kb.py` clean and its review section read, last on 2026-12-27 with all 18 recordings in
- [x] Commit and push; move this section to `BUILD_LOG.md` with the number of errors found per lecture

## Run 4 — lecture 7, agent memory architectures (started 2026-12-27)

Settings as in runs 1 and 2: same repo and author, PDFs linked not committed, figure slides rendered.

- [x] raw/slides/07-agent-memory-architectures.md — 103 pages transcribed from page images by three Sonnet readers in parallel.
      No printed numbers, slide = page. No licence stated
- [x] Figure audit by three independent Sonnet readers, 64 slides, close-ups of charts and dense tables. No wrong value, series or
      table cell. Five figure descriptions made exact: 13 (arrowhead), 28 (two arrows, not a fan), 31 (sequence, not a cycle),
      34 (one hidden point), 62 (which note the arrow leaves)
- [x] raw/transcripts/07-agent-memory-architectures.md — 77 changes, most of them speaker labels; checked against `original/`: 102
      marks identical; the only number added is in an editor's note; paragraph word ratios 0.992–1.174. Restored: GEPA
      ("JEPA"), Reflexion, TrueSkill, MemoryArena, PrivacyLens, "Pacific sounds". Three editor's notes: "CES system definition"
      (22:26), "clip similarity" (34:50), the student's remark on short- and long-term memory (16:15)
- [x] raw/images/07-agent-memory-architectures/ — 53 slides rendered, 7 MB. Left out: titles, dividers, text, tables transcribed exactly
      (33, 73, 91, 94), text excerpts (36, 37), and figures that a later slide repeats (18, 20, 43, 48)
- [x] wiki/07-agent-memory-architectures.md
- [x] Topic pages: `memory-architectures` and `evaluating-agent-memory` are new; `agent-memory` was rewritten to cover lectures 1 and 7;
      memory poisoning went into `reliability-and-safety`; four other pages got links
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims flagged on the pages because the slide does not bear them out: MemGPT's "a lot higher accuracy" than a few retrieved
      documents (0.72 against 0.70 in the chart, and lower for GPT-3.5); Mem0 helping with preference evolution (minus 7 points
      for GPT-4o); LongMemEval-V2 being multiple choice (15.3%); Mem0 working with Zep (the slide names only "Graph Memories").
      Other printed slips are listed at the top of the slide file
- [x] verify_kb.py clean, review section read; anchors, quotations and timestamps checked by script; three renders looked at
- [x] Commit and push; section moved to BUILD_LOG.md

## Run 5 — lecture 8, multi-agent systems (started 2026-12-27)

Settings as in runs 1, 2 and 4: same repo and author, PDFs linked not committed, figure slides rendered.
Video `TlX_ft_PQIM`, deck `lecture08.pdf` (92 pages).

- [x] raw/slides/08-multi-agent-systems.md — 92 pages transcribed from page images by three Sonnet readers in parallel. No printed
      numbers, slide = page. No licence stated
- [x] Figure audit by three independent Sonnet readers, 59 slides, close-ups of charts, diagrams and dense tables. No wrong number,
      series, arrow or table cell. Four figure descriptions made exact: 3 (which sentence is highlighted), 34 (the group chat has no
      bars), 78 (extent of a cluster), 81 (a few hidden dots, and that not every Mythos 5 run starts by force)
- [x] raw/transcripts/08-multi-agent-systems.md — 50 changes, most of them speaker labels; checked against `original/`: 102 marks
      identical; the only numbers added are in editor's notes; paragraph word ratios 0.991–1.183, the highest a paragraph that gained
      a note and four labels. Restored: single-agent ("single d"), PlanCraft, MAS-Centralized ("mass centralized"), web surfer, Diyi,
      OpenClaw, worktree. Three editor's notes: GPT 5.6 Sol against slide 9's 6.1 (4:00), a garbled question on cost (14:01), and
      insights 4 and 5 (1:02:10)
- [x] raw/images/08-multi-agent-systems/ — 43 slides rendered, 5.5 MB. Left out: titles, dividers, text with a decorative cartoon
      (10–12, 29, 49, 68, 79, 82), tables, code and chat logs transcribed exactly (15, 28, 35, 39, 61, 76, 85), an article header
      (84), and figures repeated later (8 on 9, 58 on 59)
- [x] wiki/08-multi-agent-systems.md
- [x] Topic pages: four new (multi-agent orchestration, communication, coordination, failures); seven older pages got links, and
      `reliability-and-safety` a paragraph on agents that lock each other out
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims flagged on the pages because the slide does not bear them out: the cost order "Single Agent, Orchestrated, Swarms"
      (slide 24's charts are looser); the decentralized team singled out on the finance task (the centralized one gains most);
      Mythos 5 starting by force "almost always" (slide 81 shows many runs that did not); G-Memory compared only with
      single-agent designs (its table has three multi-agent ones). Other printed slips are listed at the top of the slide file
- [x] The case study, slides 83–89, was not presented: its section says that it rests on the slides alone
- [x] verify_kb.py clean, review section read; anchors, quotations and timestamps checked by script; three renders looked at
- [x] Commit and push; section moved to BUILD_LOG.md

## Run 6 — lecture 9, optimization (started 2026-12-27)

Settings as in runs 1, 2, 4 and 5: same repo and author, PDFs linked not committed, figure slides rendered.
Video `e_m99aR7_3Q`, deck `lecture09.pdf` (125 pages).

- [x] raw/slides/09-optimization.md — 125 pages transcribed from page images by three Sonnet readers in parallel. No printed
      numbers, slide = page. No licence stated. One reader numbered the PPO and GRPO build steps one too low (its 86–89 were
      pages 87–90) and filled the gap with an invented repeat. The heading count passed; a comparison of each page's text layer
      with its section now finds this, and the rule is in AGENTS.md
- [x] Figure audit by three independent Sonnet readers, 80 slides, close-ups of charts, diagrams and dense tables: no difference.
      Slides 93, 109 and 119 were also compared by the main session, with the same result
- [x] raw/transcripts/09-optimization.md — 59 changes, most of them speaker labels; checked against `original/`: 104 marks
      identical; the only numbers added are in editor's notes; paragraph word ratios 0.986–1.082. Restored: Diyi, weight
      distillation ("wait"), petal, reasoning traces ("traits"), system-aware merge ("system where emerge"), Pareto dominant
      ("Dominic"), Lakshya, PAPILLON, DeepSeek-R1-Zero, history-aware patch generation, "metrics improved" ("approved"). Three
      editor's notes: "ISOM8600" (27:14), "3D model" (54:28), and "open source agent paper" (58:18)
- [x] raw/images/09-optimization/ — 48 slides rendered, 5.7 MB. Left out: titles, dividers, text with a decorative picture (9–11,
      69, 116, 121, 122), the pillars as text (8), tables (3, 18, 25, 39, 40, 68, 79, 99, 103, 104, 118), terminal sessions and prompts
      (34, 43, 63, 75, 82, 114), build steps shown complete elsewhere (28–31, 37, 38, 41, 42, 46, 47, 49–52, 54, 56, 58–61, 85,
      86, 89, 90), and figures shown elsewhere (72 and 73 in lecture 2, 120 on 77)
- [x] wiki/09-optimization.md
- [x] Topic pages: four new (prompt optimization, weight optimization, PPO and GRPO, agents as optimizers); six older pages got links,
      and `dspy` no longer says that GEPA is uncovered
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims qualified on the pages because the slide does not fully bear them out: entropy approaching the oracle order (slide 18,
      often well short, and beaten by the average order on two datasets for the 175B model); GRPO better than PPO (slide 95, a small
      gap at λ = 1.0); prompts, weights, prompts as the best order (slide 118, 3 of 9 columns). Slide 21 searches on the devset and
      slide 22 on the trainset. Other printed slips are listed at the top of the slide file
- [x] verify_kb.py clean, review section read; anchors, quotations and timestamps checked by script
- [x] Commit and push; section moved to BUILD_LOG.md

## Run 7 — guest lecture, Terminal-Bench (started 2026-12-27)

Settings as in runs 1, 2 and 4–6: same repo and author, PDFs linked not committed, figure slides rendered.
Video `7GW-9ug2nvw`, deck `lecture10.pdf` (64 pages). The session has no lecture number in the catalog, and the video called
"Lecture 10" is the next one, so its files take the prefix 90; the rule is in AGENTS.md.

- [x] raw/slides/90-guest-terminal-bench.md — 64 pages, transcribed by the main session: text slides from the text layer and contact
      sheets, the figure slides from page images. No printed numbers, slide = page. No licence stated
- [x] Figure audit by one independent Sonnet reader, 31 slides, close-ups of 32, 46, 50 and 62. One difference, the spelling
      of a company name on slide 33. The grid on slide 32 was counted by script (56 of 62 squares filled for Terminal-Bench)
- [x] raw/transcripts/90-guest-terminal-bench.md — 73 passages changed, many of them speaker labels; checked against `original/`: 94
      marks identical; the number "55" became Opus 5.5, and the other numbers added are in editor's notes; paragraph word ratios inside the band except
      24:18 (1.14) and 56:56 (1.17), which gained notes. Restored: Marten, Laude, Claude Code ("Cloud Code"), Terminal-Bench-Science
      ("terminal then shines"), OpenThoughts-Agent ("open source agent"), CAD ("cat"), agent container ("engine"), task.toml ("task
      automile"), backtracking, evals ("valves", "avowals"), number ("member"). Seven editor's notes: two on a Hoare quotation credited to
      Fortran's creator (11:48, 13:21), "inference code" (22:45), the change of speaker (25:05), the garbled bench name and "human cells"
      (56:56, 57:45), "humans and" (59:18). The captions do not separate the two speakers; six answers in the discussion are labeled `Speaker`
- [x] raw/images/90-guest-terminal-bench/ — 18 slides rendered, 1.4 MB. Left out: titles, single sentences, quotations and posts (14, 21,
      52), code and tables transcribed exactly (24, 39, 40, 42, 50, 54, 63), a repeat (58 on 55), and 33–35 and 37 (names, profile
      pictures, chat channels, a group photograph)
- [x] wiki/90-guest-terminal-bench.md
- [x] Topic pages: three new (agent evaluation, writing agent tasks, Terminal-Bench and Harbor); `reliability-and-safety` got a paragraph
      on reward hacking; six other pages got links
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims flagged on the pages because the slide does not bear them out: "7M+ benchmark runs" (the chart counts reported
      downloads); "64 model cards" (the visible grid has 62 columns, 56 with Terminal-Bench). Other printed slips are at the top of the slide file
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script
- [x] Commit and push; section written to BUILD_LOG.md

## Run 8 — lecture 10, what data do agents need (started 2026-12-27)

Settings as in runs 1, 2 and 4–7: same repo and author, PDFs linked not committed, figure slides rendered.
Video `HbgZFwWj4vY`, deck `lecture11.pdf` (75 pages; the site counts the guest session). Lecturer John Yang, always written in full in
the wiki because earlier pages call Diyi Yang "Yang".

- [x] raw/slides/10-data-for-agents.md — 75 pages transcribed from page images by three Sonnet readers in parallel. No printed
      numbers, slide = page. No licence stated. Each section compared with its own page and its neighbours by script
- [x] Figure audit by three independent Sonnet readers, 58 slides, close-ups of dense charts, tables and diagrams: no wrong number, series,
      arrow or table cell. Three small wording differences corrected (35, 44, 63). Slides 45, 64 and 73 also compared by the main session
- [x] raw/transcripts/10-data-for-agents.md — 66 changes, about half of them speaker labels; checked against `original/`: 109 marks identical;
      "one-on-one" became ML 101, and the other numbers added are in editor's notes; paragraph word ratios inside the band except 13:23
      (1.16), which gained a label and a note. Restored: Diyi, GDPval, Common Crawl ("crumb and crawl"), WebShop, Chris Manning ("banning"),
      WallStreetBets, reward hacking ("what we're hacking"), "in two lectures", buggy commit ("comet"), VLM, 32B ("32-bit"), FAIR, Claude
      Opus 4.6 ("Cloud"), mini-swe-agent ("mini suite agent"). ProgramBench and Muse Code were confirmed in lecture 18's deck. Three
      editor's notes: "cartridges and models" (13:23), "TAU-bench tree" (1:13:04), "open agent paper" (1:23:02)
- [x] raw/images/10-data-for-agents/ — 45 slides rendered, 5.4 MB. Left out: title, roadmap, plan and list slides (1–3, 11, 20, 59, 75), dividers
      (4, 12, 19, 21, 29, 38, 46, 52, 58), and tables, code and article text transcribed exactly (9, 27, 28, 34, 41, 42, 47, 60, 63, 67, 69,
      71, 72, 74)
- [x] wiki/10-data-for-agents.md
- [x] Topic pages: four new (trajectories and environments, collecting agent trajectories, building training environments, what agent data
      teaches by accident); eight older pages got links, and `reliability-and-safety` a paragraph on reward hacking learned in training
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims flagged on the pages because slide and speech differ: AgentTrek's filtering (speech, unsure, says little; slides 33 and 42 show a
      judge); its website coverage (praised, but third in slide 34's table); "up to 53%" outside SWE-bench (slide 66's chart has 56 and 55);
      five out-of-domain gains for SWE-RL (slide 72 shows a tie on library use); the rise and fall of SFT with more data (not on slide 72);
      slide 68's source line. Slides 64, 66, 68 and 74 were not discussed, and the pages say so. Other printed slips are at the top of the slide file
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script
- [x] Commit and push; section written to BUILD_LOG.md

## Run 9 — lecture 11, data selection and quality (started 2026-12-27)

Settings as in runs 1, 2 and 4–8: same repo and author, PDFs linked not committed, figure slides rendered.
Video `y2cwbmOy12U`, deck `lecture12.pdf` (70 pages; the site counts the guest session). Lecturer John Yang, always written in full in
the wiki because earlier pages call Diyi Yang "Yang".

- [x] raw/slides/11-data-selection-and-quality.md — 70 pages transcribed from page images by three Sonnet readers in parallel. No printed
      numbers, slide = page. No licence stated. Each section compared with its own page and its neighbours by script
- [x] Figure audit by three independent Sonnet readers, 57 slides, close-ups of 26: no wrong number, series, arrow or table cell. The
      descriptions of two curves were corrected (37: when the model falls back below the verifier; 40: when the clean score starts to fall)
- [x] raw/transcripts/11-data-selection-and-quality.md — 29 changes, 8 of them speaker labels; checked against `original/`: 97 marks
      identical, same numbers, all paragraph word ratios inside the band. Restored: LIMA (captioned "LIMI" at 13:09, where the dialogue paper
      is meant), "bias by" ("buy a spy"), Git history ("get history"), Fleiss' kappa, MiMo, HumanEval ("human eval"), Terminal-Bench 1, reward
      hacking ("work hacking"), cheats ("sheets"), CLIP, agentic ("aging"), confirmation ("conformation"). At 41:05 a sentence break was moved:
      "coding benchmarks today. WebArena is". No editor's notes
- [x] raw/images/11-data-selection-and-quality/ — 44 slides rendered, 3.8 MB. Left out: title, announcements, recap and plan (1–4), dividers
      (5, 13, 35, 51), and tables, code and boxes of text transcribed exactly (7, 10, 12, 15, 16, 18, 21, 32, 38, 39, 41, 47, 57, 58, 60, 62, 64, 69)
- [x] wiki/11-data-selection-and-quality.md
- [x] Topic pages: three new (selecting training tasks, selecting trajectories, more data or better data); nine older pages got links
- [x] course-logistics.md (also HW2's due dates from slide 2), sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Claims flagged on the pages because slide and speech differ, or the slide does not bear them out: DAPO (speech: rewriting prompts; slide
      27: dynamic sampling); "performance goes down" once cheating is removed (true of the raw pass rate only, slide 41); "Shortcuts pay off"
      (five of seven go with a lower pass rate, slide 39); LIMI as a case for specialized models (not on the slides); WebRL's 4.8% start
      (slide 33's curve starts at about 20%); 4 or 5 repositories (slides 66, 67). AgentRefine and slide 68 were not discussed, Orchard only
      summarized, and the pages say so. Other printed slips are at the top of the slide file
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script
- [x] Commit and push; section written to BUILD_LOG.md

## Run 10 — lecture 12, evaluation and benchmark design (started 2026-12-27)

Settings as in runs 1, 2 and 4–9: same repo and author, PDFs linked not committed, figure slides rendered.
Video `_iVIugwpiUI`, deck `lecture13.pdf` (71 pages; the site counts the guest session). Lecturer John Yang, always written in full in
the wiki because earlier pages call Diyi Yang "Yang".

- [x] raw/slides/12-evaluation-and-benchmark-design.md — 71 pages transcribed from page images by three Sonnet readers in parallel. No
      printed numbers, slide = page. No licence stated. Each section compared with its own page and its neighbours by script
- [x] Figure audit by three independent Sonnet readers, 48 slides, close-ups of 26: no difference. Slides 15, 28, 36, 47 and 52 also
      compared by the main session
- [x] raw/transcripts/12-evaluation-and-benchmark-design.md — 33 changes, 7 of them adding speaker labels; checked against `original/`: 105 marks
      identical, same numbers, all paragraph word ratios within 2% of 1. Restored: ReAct ("React"), GEPA ("JEPA"), AIME ("AMIE"), LMArena,
      AIR-Bench ("error bench"), safety evals ("valves"), hill-climb ("he'll climb"), coding ("coating"), SWE-agent and Cognition ("this
      reagent paper and cognition"), "a parenthesis saying OpenHands" ("a privacy"; slide 36 prints it), Kilian Lieret, mini-SWE-agent
      ("minisuite agent"), PostTrainBench, "git pushing", "AI researchers" ("I researchers"), BattleSnake, "accessible way" ("rate"). No
      editor's notes
- [x] raw/images/12-evaluation-and-benchmark-design/ — 35 slides rendered, 4.6 MB. Left out: titles, dividers and text slides (1–4, 11–13,
      18, 21, 24, 25, 27, 29, 30, 32, 37, 38, 51, 61–63, 68–71), a repeat of slide 52 (53), and formulas, cards, code and tables transcribed
      exactly (5–8, 22, 57, 58, 60, 66, 67)
- [x] wiki/12-evaluation-and-benchmark-design.md
- [x] Topic pages: three new (benchmark design, agent benchmarks, benchmarks for language models); seven older pages got links, and
      `terminal-bench-and-harbor` the newer leaderboard on slide 36
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Flagged on the pages: slides 63–71 were not presented, so "What makes a score trustworthy" rests on the slides; Vending-Bench and
      AIRS-bench were only mentioned; WebShop's score (speech: 1 if the purchase fits; slide 36: partial credit). Printed slips are at the
      top of the slide file
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script. The GitHub math check now runs as
      parallel shards of `check_math.mjs --github <files>`, which is much faster than letting verify_kb.py do all files in one pass
- [x] Commit and push; section written to BUILD_LOG.md

## Run 11 — lecture 13, language models as judges (started 2026-12-27)

Settings as in runs 1, 2 and 4–10: same repo and author, PDFs linked not committed, figure slides rendered.
Video `J61-q-mk9y0`, deck `lecture15.pdf` (88 pages; the site counts the guest session and the fireside chat). Lecturer John Yang,
always written in full in the wiki because earlier pages call Diyi Yang "Yang". The fireside chat with Andrew Ng (November 9) comes before
this lecture by date but has no lecture number, and is not done yet.

- [x] raw/slides/13-llm-as-judge.md — 88 pages transcribed from page images by four Sonnet readers in parallel. No printed numbers, slide =
      page. No licence stated. Each section compared with its own page and its neighbours by script
- [x] Figure audit by four independent Sonnet readers, 61 slides, close-ups of nearly all of them: no difference. Slides 63, 64 and 73 also
      compared by the main session. Slide 62 (two long prompts) was looked at but not checked word for word, so it is not counted
- [x] raw/transcripts/13-llm-as-judge.md — 20 changes, two of them adding speaker labels; checked against `original/`: 103 marks identical, same numbers,
      paragraph word ratios within 3% of 1 except 33:29 and 45:53, which gained an editor's note each. Restored: LMArena ("Llamrine", "LLM Arena"),
      "grade a model" ("create"), HumanEval, Terminal-Bench, BrowseComp, GPT-6.1 Sol ("sole"), "the variance in how", OpenAI, "an evaluation
      paradigm" ("in"), Punnett, AutoMetrics. Notes: "no semantic similarity" (33:29, the surface is meant) and "TRPO" (45:53, not in earlier
      lectures)
- [x] raw/images/13-llm-as-judge/ — 38 slides rendered, 5.3 MB. Left out: titles, dividers and text slides (1–3, 6, 9–12, 16, 18, 19, 22, 24–26, 36, 37,
      53–55, 67–70, 82–84, 88), the diagram repeated on slide 5 (4), and tables, code, prompts, formulas and quoted passages transcribed
      exactly (13, 14, 20, 31, 34, 35, 39, 42, 45, 47, 48, 58, 59, 62, 65, 66, 72, 76–78, 81)
- [x] wiki/13-llm-as-judge.md
- [x] Topic pages: six new (choosing a grader, language models as judges, judging agents, validating a judge, learning from human preferences,
      reporting repeated runs); eight older pages got links
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Flagged on the pages because slide and speech differ, or the slide does not bear them out: WebVoyager (speech: grading a copy of a website;
      slides: judging an agent's screenshots); slide 48 (speech: agreement by category; the table is win rates); models judging trajectories
      (speech: not good out of the box; slide 63: 74–93%); the length penalty in training (not on the slides); BrowseComp (code on slide 6, a
      model on 21 and 23); leniency on unnatural text (not in slide 35's table); who introduced pass@k; AutoMetrics losing one of ten
      comparisons. Slides 72–74 carry the method and findings of Agent-as-a-Judge; the pages use their figures. Other printed slips are at the
      top of the slide file. The site's description lists harness design and an 8-step roadmap, which neither deck nor recording has
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script. Lesson: give each parallel shard of
      `check_math.mjs --github` a list of files only. With `.` added, every shard checks the whole repository and GitHub's rate limit cuts in
- [x] Commit and push; section written to BUILD_LOG.md

## Run 12 — lecture 14, agent safety (started 2026-12-27)

Settings as in runs 1, 2 and 4–11: same repo and author, PDFs linked not committed, figure slides rendered.
Video `svGRZtwuUs4`, deck `lecture17.pdf` (64 pages; the site counts guest sessions and the fireside chat). Lecturer Diyi Yang, "Yang" on
the pages.

- [x] raw/slides/14-agent-safety.md — 64 pages transcribed from page images by three Sonnet readers in parallel. Half of the pages print a
      number, always the page number. No licence stated. Each section compared with its own page and its neighbours by script. The injected
      commands on slide 4 are described, not quoted, because the chat that reads the file is itself an agent; the image shows them
- [x] Figure audit by three independent Sonnet readers, 51 slides, close-ups of the charts, diagrams and dense tables. Four slides corrected: 26 (three
      models paired with the wrong multi-turn point; also slide 16, the same plot; the main session followed the arrows and agreed with the
      auditor), 9 (three times), 23 (bold marks inside a code block). Slides 19–22, 25, 29, 34, 47, 48, 54, 57 and 62 also looked at by the main
      session
- [x] raw/transcripts/14-agent-safety.md — 68 changes, 16 of them only adding speaker labels; checked against `original/`: 99 marks identical, same
      numbers, paragraph word ratios within 4% of 1 except 3:15, which gained an editor's note. Restored, among others: "turn" ("term"), aptitude
      ("amplitude"), CodeClash ("code clash/class"), admission ("automation", "animation"), guarding and guard model ("gardening", "garden model"),
      raw log ("wrong log"), communication length ("lens"), Llama Guard ("landmark guard"), METR ("meta"), CaMeL ("system kernel"), ToolEmu,
      chain of thought ("train"), "brittle" ("brutal"), "violate" ("validate"), boat race ("board"). Notes: a garbled sentence (3:15), and green
      for grey (36:01)
- [x] raw/images/14-agent-safety/ — 42 slides rendered, 5.5 MB. Left out: title, dividers and text slides (1, 2, 13–15, 30, 38, 49, 50, 63), headlines and
      quoted text transcribed exactly (3, 6, 18, 22, 42, 44), a table (46), a book cover and stock pictures (12, 39, 64), slide 16 (its pictures
      return on 17, 21 and 26), and slide 54 (a text box covers the diagram)
- [x] wiki/14-agent-safety.md
- [x] Topic pages: five new (threat modeling, how agents fail on their own, prompt injection, misuse/misalignment/collusion, defending agents);
      five older pages got links, and `reliability-and-safety` now says that it collects what the other lectures say
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Flagged on the pages because slide and speech differ, or the slide does not bear them out: shorter memory as a cure for collusion (the last
      three episodes barely help one model); CaMeL keeping "most task utility" (not in travel); probing "always better" (two of nine points
      say otherwise); the privacy headline (the chart shows weaker models losing accuracy as context grows); an empty pop-up (those on the
      slide carry an instruction); "simple jailbreaks make agents comply" (not Llama 3.1 405B). Other printed slips are at the top of the slide
      file. The site's description lists permission models, liability and human-in-the-loop patterns, which neither deck nor recording treats
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script. GitHub math check in six parallel shards; it
      found dollar signs (prices, variable names) on slides 35 and 55 pairing up as formulas, now in code spans
- [x] Commit and push; section written to BUILD_LOG.md

## Run 13 — lecture 15, coding agents (started 2026-12-27)

Settings as in runs 1, 2 and 4–12: same repo and author, PDFs linked not committed, figure slides rendered.
Video `kx6314HoVPI`, deck `lecture18.pdf` (84 pages; the site counts guest sessions and the fireside chat). Lecturer John Yang, always
written in full in the wiki.

- [x] raw/slides/15-coding-agents.md — 84 pages transcribed from page images by four Sonnet readers in parallel. No printed numbers, slide =
      page. No licence stated. Each section compared with its own page and its neighbours by script
- [x] Figure audit by four independent Sonnet readers, 64 slides, close-ups of nearly all the charts, diagrams and tables. One corrected (17, which
      part of a paper is shown); wording made more exact on 63 and 78. Slides 41, 64, 69 and 76 also looked at by the main session, which found
      that slide 69's "% Δ" is printed relative to the new score
- [x] raw/transcripts/15-coding-agents.md — 54 changes, 6 of them adding speaker labels; checked against `original/`: 106 marks identical, same
      numbers (three 2s added by "seq2seq"), paragraph word ratios within 3% of 1. Restored, among others: Terminal-Bench ("Termnal"), seq2seq ("seek
      to seek"), try-except ("tricep"), pass@k ("parsec"), agent ("ancient", three times), merge sort ("merch store", twice), SWE-bench ("sweet benches"), DeepSWE
      ("DeepSuite"), Qwen CLI ("Quan"), Victoria Lin, Kilian, PostTrainBench, "ablation" ("evolution", in a student's question). No editor's notes.
      Left as captioned: "paint the models" (46:51) and "the Dionysian swing" (1:10:14)
- [x] raw/images/15-coding-agents/ — 43 slides rendered, 4.9 MB. Left out: titles, dividers and text slides (1–3, 12, 26–28, 31, 34, 37, 42, 50–52, 65,
      73–75, 83, 84), paper title pages (17, 19–21, 30, 36), tables, code, a formula and terminal output transcribed exactly (5, 10, 11, 14, 23, 32, 33, 40, 43,
      61, 62), a collage of advertisements (4), and drawings that return elsewhere (7 and 57 on 56, 8 on 46)
- [x] wiki/15-coding-agents.md
- [x] Topic pages: four new (SWE-agent and the agent-computer interface, scaffolds for coding agents, benchmarks for coding, a history of machines
      that code); seven older pages got links
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Flagged on the pages because slide and speech differ, or the slide does not bear them out: when SWE-bench Verified went out of use (2025 or
      2026 aloud; reported until mid 2026 on slide 76); HumanEval's 100 samples (200 on slide 33); "all tasks" on slide 40 (two cells do not
      change); Agentless and code graphs (not in slide 68's figure); slide 69's percentages. Other printed slips are at the top of the slide
      file. The site's description and the video title promise the architecture of Claude Code, which the lecture only mentions
- [x] verify_kb.py clean, review section read; links, quotations and timestamps checked by script. GitHub math check in six parallel shards; it
      found nine formulas in the slide file (`$` straight after `@`, `[MASK]_w`, an operator with a subscript), and does not accept a formula
      directly after `[` in a link
- [x] Commit and push; section written to BUILD_LOG.md

## Run 14 — lecture 16, proactive agents (started 2026-12-27)

Settings as in runs 1, 2 and 4–13: same repo and author, PDFs linked not committed, figure slides rendered.
Video `qGPH0rxoBwE`, deck `lecture19.pdf` (59 pages; the site counts guest sessions and the fireside chat). Lecturer Diyi Yang, "Yang" on
the pages. This is the last numbered lecture.

- [x] raw/slides/16-proactive-agents.md — 59 pages transcribed from page images by four Sonnet readers in parallel. Half of the pages print a
      number, always the page number. No licence stated. Each section compared with its own page and its neighbours by script (slides 23, 28
      and 31 have no text layer). Slide 32's event list is a formula on the slide and a table in the file, because its file names do not
      survive GitHub's math
- [x] Figure audit by four independent Sonnet readers, 48 slides, close-ups of nearly all the charts, diagrams and tables; each started as soon as its
      part was transcribed. Three slides corrected: 4 (number of icons, seen by the main session and missed by the auditor), 11 (an unreadable
      calendar entry given as read), 12 (small $p^{\ast}$); wording made more exact on 24, 28, 46 and 53. Slides 4, 8, 12, 28, 36, 37, 48, 50
      and 55 also looked at by the main session
- [x] raw/transcripts/16-proactive-agents.md — 49 changes, 6 of them only adding speaker labels; checked against `original/`: 80 marks identical, same
      numbers, paragraph word ratios within 3% of 1 except 36:45, which gained an editor's note. Restored, among others: GOMS, GUM ("GM"), RAG, Diyi,
      propositions ("prepositions", three times), calibration ("collaboration"), proactivity ("productivity"), outbox ("odd box", "outer box"),
      wake ("weaken", "recap"), perception ("perceptron"), "side by side" ("set by set"), "run writes back" ("red spec"), scope ("score"), consent
      ("constant"), agentic ("genetic"), "letting it" ("lighting to"). Note: "scoring trick", probably "trace" (36:45). Left as captioned: "more
      than color" (7:58), "[? CTR ?]" (36:45), "[? banker ?]" (26:40), "Triggers and standing" (30:30)
- [x] raw/images/16-proactive-agents/ — 32 slides rendered, 3.6 MB. Left out: title, dividers and text slides (1–3, 5, 6, 14, 15, 21, 29, 30, 39, 40, 44,
      51, 57, 59), tables transcribed exactly (13, 22, 32, 43, 45, 54), screenshots of a recipe page and a video (23, 31), a quoted message (53),
      and product icons and an illustration (4, 58)
- [x] wiki/16-proactive-agents.md
- [x] Topic pages: four new (proactive agents, always-on agents, learning the user, when to interrupt); six older pages got links
- [x] course-logistics.md, sources.md, INDEX.md, AGENTS.md image table, LICENSE.md, kb.json
- [x] Flagged on the pages because slide and speech differ, or the slide does not bear them out: the "green baseline" (grey on slide 8); a
      calibration curve that "stays" under-confident (not at 0.9); LongNAP's 39.4% (about 37% from the rounded bars); several hundred or more than
      1,000 people recorded; two times to first token on slide 55. The person in slide 53's screenshot is not named on the wiki page
- [x] verify_kb.py clean, review section read; links, anchors, quotations and timestamps checked by script. GitHub math check over all files in six
      parallel shards beside verify_kb.py: 8 seconds in all
- [x] Commit and push; section written to BUILD_LOG.md

## Run 15 — fireside chat with Andrew Ng (started 2026-12-27)

Settings as in the earlier runs: same repo and author. Video `aDHf1r6ZZRA`, November 9, no lecture number, prefix 91. The course site links no
slides for it, so there is no slide file, figure audit or image. This is the last recording in the catalog. The SWE-bench guest lecture
(video `heiGKFgvJvk`) is linked from the course site but is not in the catalog's playlist, so it stays out.

- [x] raw/transcripts/91-fireside-chat-andrew-ng.md — 73 speaker labels and 21 words or phrases restored; checked against `original/`: 92 marks
      identical, same numbers, paragraph word ratios within 2% of 1. Labels follow the sense and the caption breaks; `Host` marks three turns
      that could be Yang or the moderator. Restored: fiddling ("filling"), LLM ("OM"), tool ("two"), hone ("hold"), "in supervised"
      ("unsupervised"), "many open math" ("MyOpenMath"), AI ("I", twice), "don't know if any" ("don't have any"), get ("jet"), "grounds for
      optimism" ("drowns the optimism"), Diyi ("Dee"), "support it" ("supporter"), agentic ("generic"), "to help people" ("the whole people"),
      LearnVector, Pangram, and four small ones. Six editor's notes: the inaudible word at 3:09 (from the video's description), the UPenn sentence (23:22), the
      harness advice (42:48), the model compared with Mythos (50:39), "persistence" (52:59), "neural algorithms" (56:52). Left as captioned:
      "input your code to spec" (5:26), "something else is working over the weekend" (7:47)
- [x] wiki/91-fireside-chat-andrew-ng.md
- [x] Topic pages: four new (developing an agent, verifiable and judgment tasks, learning with AI, writing and reviewing code with AI); six older pages
      got links
- [x] course-logistics.md, sources.md, INDEX.md, LICENSE.md, kb.json. LICENSE.md still counted 633 images from before lecture 16; now 665
- [x] Names and details left off the wiki pages: the name of the student who introduced themself in the last question
- [x] verify_kb.py clean, review section read; links, anchors, quotations and timestamps checked by script. GitHub math check over all files in six
      parallel shards beside verify_kb.py
- [x] Commit and push; section written to BUILD_LOG.md
