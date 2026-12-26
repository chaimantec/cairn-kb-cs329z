# KB build — CS329Z

Open work only. Every run reads this file in full before doing anything and does
only unchecked work. Tick a box the moment its artifact is written, and commit
this file with it. When a run is committed and pushed, move its section verbatim
to [`BUILD_LOG.md`](BUILD_LOG.md): nothing ticked stays here.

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
- [ ] Commit and push; move this section to BUILD_LOG.md
