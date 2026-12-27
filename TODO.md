# KB build — CS329Z

Open work only. Every run reads this file in full before doing anything and does
only unchecked work. Tick a box the moment its artifact is written, and commit
this file with it. When a run is committed and pushed, move its section verbatim
to [`BUILD_LOG.md`](BUILD_LOG.md): nothing ticked stays here.

## Run 3 — quality check of lectures 1–6 (planned 2026-12-26; lectures 1–6 done 2026-12-27; only the chat test in D is left)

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
- [ ] Ask the chat about 12 questions, two per lecture, one of them about something only said aloud: it finds the right
      page, cites correctly, shows an image that loads, and says so when the topic is in a lecture that is not covered

### E. Finish

- [x] Update `figure_audit:` in the slide files and `figureAudit` in `kb.json` with the new counts.
      Lectures 1–6 done
- [ ] `verify_kb.py` clean and its review section read (clean after lecture 6; rerun if the chat test changes a page)
- [ ] Commit and push; move this section to `BUILD_LOG.md` with the number of errors found per lecture

## Not started

- [ ] Fireside chat with Andrew Ng (November 9, video `aDHf1r6ZZRA`, no slides; prefix 91)
- [ ] Lecture 15, coding agents (video `kx6314HoVPI`, deck `lecture18.pdf`)
- [ ] Lecture 16, proactive agents (video `qGPH0rxoBwE`, deck `lecture19.pdf`)
