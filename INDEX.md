# CS329Z — Engineering AI Agents (Stanford, Autumn 2026)

CS329Z teaches how to build systems around language models, from simple pipelines to autonomous agents: which components an agent has, how to choose and connect them, and how to evaluate the result. It is taught by **Diyi Yang, Michael Ryan and John Yang**. It assumes a background in natural language processing (CS224N or similar).

> **Coverage: lectures 1–3 of 18.** Lectures 1 and 3 are by Diyi Yang and lecture 2 is by Michael Ryan. Later lectures cover tool use, frameworks, design patterns, memory, multi-agent systems, optimization, data, evaluation, safety and coding agents, and are **not** in this knowledge base. If a question belongs to one of them, say so and point to its slides and video in the [schedule](wiki/course-logistics.md#schedule).

## Lecture pages

- [Lecture 1 — What are agentic systems?](wiki/01-intro-to-agentic-systems.md) — A history of agents from 1973 to ReAct, ChatGPT and AutoGPT; what an agent is made of (LLM core, reasoning, memory, tools, environment); workflows against agents; compound AI systems and MCP; the main challenges, with examples of agents failing; the course's view on using AI to learn; questions from the room.
- [Lecture 2 — LLMs for builders](wiki/02-llms-for-builders.md) — What a builder should know about language models: sampling and temperature, the transformer, linear attention, the training pipeline, prefill and decode, reasoning models, structured output, and context engineering; questions from the room.
- [Lecture 3 — Retrieval-augmented generation](wiki/03-retrieval-augmented-generation.md) — Why retrieve; the RAG model and its variants; chunking and indexing; BM25, dense, hybrid and late-interaction retrieval; agentic RAG; how RAG fails; questions from the room.

## Topic pages: agents

- [Agent architecture](wiki/agent-architecture.md) — The component diagram, how to read an agent's parts off a ReAct trace, and other ways to divide an agent.
- [Reasoning in agents](wiki/reasoning-in-agents.md) — Chain of thought, ReAct, self-consistency, Reflexion, multi-agent debate and orchestrators, with examples and results.
- [Agent memory](wiki/agent-memory.md) — Episodic, semantic and procedural memory: scoring by recency, importance and relevance; reflection trees; Voyager's skill library; what to remember.
- [Tool use](wiki/tool-use.md) — Toolformer, Gorilla, the anatomy of a tool call, the Model Context Protocol, and how tools fail.
- [Workflows and agents](wiki/workflows-vs-agents.md) — Who decides the steps, AlphaCode as a fixed pipeline, and the three layers of agent engineering.
- [Reliability and safety](wiki/reliability-and-safety.md) — Reliability apart from accuracy, safety apart from completion, pop-up attacks, privacy leaks, sycophancy, reward tampering, and the July 2026 message-board incident.

## Topic pages: language models

- [Attention and the transformer](wiki/attention-and-transformers.md) — Single-head attention in eight steps, the causal mask, positional embeddings, multi-head attention, the full block, and cost.
- [Linear attention and context length](wiki/linear-attention.md) — Dropping the softmax, the fixed-size state, why recall suffers, hybrid models such as Kimi K3, and what limits context length.
- [The LLM training pipeline](wiki/llm-training-pipeline.md) — Cross-entropy loss, web-data filtering, data mixing, midtraining, instruction tuning, RLHF, RL with verifiable rewards, and SWE-smith.
- [KV cache, prefill and decode](wiki/kv-cache-prefill-decode.md) — What is cached, compute-bound against memory-bound, time to first token, and speculative decoding.
- [Test-time scaling and reasoning models](wiki/test-time-scaling.md) — Chain of thought, reasoning effort and how it is trained, repeated sampling with a verifier, and voting.
- [Structured output](wiki/structured-output.md) — Constrained decoding with state machines (SGLang), DSPy signatures, classifiers and "System One" models.
- [Context engineering](wiki/context-engineering.md) — Context rot, avoiding bloat, retrieving, appending to keep the cache, compaction and what it can lose, and recursive language models.

## Topic pages: retrieval

- [Chunking and indexing](wiki/chunking-and-indexing.md) — Chunk size and overlap, contextual retrieval, late chunking, RAPTOR and GraphRAG.
- [Retrievers](wiki/retrievers.md) — BM25 with its formula, DPR and its training loss, reciprocal rank fusion, cross-encoders, ColBERT, a comparison table, and vector search (IVF, PQ, HNSW).
- [Retrieval metrics](wiki/retrieval-metrics.md) — Hit@k, Failed@k, Recall@k, MRR@k and nDCG@k: formulas and what each rewards.
- [Agentic RAG](wiki/agentic-rag.md) — Self-RAG, CRAG and Search-R1, compared by where the retrieval decisions are made.

## The course

- [Logistics, project and schedule](wiki/course-logistics.md) — Grading, homework, AI policy, project advice, the full schedule with links to all slides and videos, and the readings for lectures 1–3.

## Source material

- [`raw/transcripts/`](raw/transcripts/) — One transcript per lecture with `[MM:SS]` marks: [1](raw/transcripts/01-intro-to-agentic-systems.md), [2](raw/transcripts/02-llms-for-builders.md), [3](raw/transcripts/03-retrieval-augmented-generation.md). Read these. The unedited captions in `raw/transcripts/original/` are only for checking exact wording.
- [`raw/slides/`](raw/slides/) — Every slide of the three decks, with figures described in words: [1](raw/slides/01-intro-to-agentic-systems.md), [2](raw/slides/02-llms-for-builders.md), [3](raw/slides/03-retrieval-augmented-generation.md). Each starts with a table of contents by slide range.
- [`sources.md`](sources.md) — The documents linked by the course site, with their URLs.
- [`SEE_ALSO.md`](SEE_ALSO.md) — Related courses' knowledge bases, for more depth on language models or self-improving agents.
- [`LICENSE.md`](LICENSE.md) — Who owns what.

**Slide numbers.** For lectures 1 and 2, slide N is page N of the PDF. Lecture 3's PDF has no slide 21, so from slide 22 on the PDF page is one lower than the slide number.

**Images.** Lectures 1, 2 and 3 have images of their figure slides, inside the wiki and slide pages. Not every slide has one. **Use an image path you have read in a page, copied whole (some end in `.jpg`, some in `.png`), and never construct one from the pattern.** Read the path to get a URL to show. Show one image, not a gallery; take numbers and formulas from the text; and keep the slide citation.
