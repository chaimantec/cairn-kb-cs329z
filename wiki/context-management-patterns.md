# Context management patterns

**Covered in:** [lecture 6](06-agent-design-patterns.md), 55:12–1:11:29. Slide numbers are lecture 6's. The case for managing context at all, from lectures 2 and 4, is on [context engineering](context-engineering.md).

An agent's history grows with every step, and in a very long context a model can miss a fact placed in the middle (slide 58 shows this for Claude 2.1). Models keep improving, but even the best still do better with a well-chosen context (≈56:46). Something has to decide what the model sees at each call. Two principles guide it (slide 59, ≈57:33–58:19):

- **Focus the context.** Keep only what the task at hand needs. The whole history does not have to be there.
- **Preserve continuity.** Do not lose requirements, goals, constraints or progress. In practice this also means preserving the [KV cache](kv-cache-prefill-decode.md), which is invalidated when earlier parts of the context change.

![Slide 57 — Context Engineering](../raw/images/06-agent-design-patterns/slide-57.jpg)

*Lecture 6, slide 57: Left, one prompt. Right, an agent's context is chosen again at every turn from a larger pool. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

The patterns below are compatible, and real systems combine many of them (slide 71, ≈1:09:10).

## Persistent event log

Every message, action and observation is appended to a log, and the model's input is rebuilt from the log for each call (slides 62–63, ≈59:07–1:01:28). OpenHands works this way: it filters the events that can become messages, groups the actions that came from the same model response, and converts them.

![Slide 62 — Persistent Event Log: OpenHands](../raw/images/06-agent-design-patterns/slide-62.jpg)

*Lecture 6, slide 62: The middle column is the log. User messages, agent actions and observations all go into it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 63 — Persistent Event Log: OpenHands](../raw/images/06-agent-design-patterns/slide-63.png)

*Lecture 6, slide 63: From log to model input, repeated for every call. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

The log is never cut. Compaction or masking changes only how it is *rendered* for the model, so there is always a full record. Because everything passes through the log, other programs can watch it and react.

## Memory offloading

Store facts outside the window so that they can be dropped from it, and give the agent tools to search for them later (slide 64, ≈1:01:28–1:03:01). In the MemGPT example the system warns of memory pressure, and the agent saves "Birthday is February 7" and "Boyfriend named James". Later it searches its stored conversations for "six flags" and finds that James was mentioned there. Lecture 7 explains how MemGPT is built, with the other [memory architectures](memory-architectures.md#memgpt-the-model-manages-its-own-memory), and what [kinds of memory](agent-memory.md) an agent has.

![Slide 64 — Memory Offloading: MemGPT](../raw/images/06-agent-design-patterns/slide-64.jpg)

*Lecture 6, slide 64: Left, saving facts when the context fills up. Right, searching old conversations. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Compaction

When the context gets too long, a model summarizes the earlier turns and the summary replaces them (slide 65, ≈1:03:01–1:04:32). The simplest version sets the limit below what the model can handle and asks it to summarize. It might be better to make compaction itself agentic, using tools to find what should be kept, but the user has to wait while it runs. For what can go wrong, see the [deleted emails example](context-engineering.md#compaction).

## Observation masking

Look at what fills the context. In the paper the lecture uses, which argues that compaction is more complex than necessary, tool outputs are 83.9% of the tokens, reasoning 9.6% and actions 6.5% (slide 66, ≈1:04:32–1:05:17). So keep all the reasoning and actions, and cut only the *old observations* down to a few lines or nothing: the agent has already acted on them (slide 67).

![Slide 66 — Observation Masking](../raw/images/06-agent-design-patterns/slide-66.jpg)

*Lecture 6, slide 66: Where a raw agent's tokens go. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 67 — Observation Masking](../raw/images/06-agent-design-patterns/slide-67.jpg)

*Lecture 6, slide 67: (a) the raw history, (b) old observations masked, (c) old turns summarized. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

Compared with an unmanaged agent, both masking and summarizing cut the cost per task by roughly half (slide 68, ≈1:06:05–1:06:50). For two of the three models the solve rate stays level or rises slightly. For Gemini 2.5 Flash with thinking it falls, from about 40% to about 36% with masking and 31% with summaries. (Values are read off the charts.) Ryan reads masking and summarizing as typically very similar, with masking sometimes a bit better and also simpler: it is a rule in code, with no extra model call to wait for.

![Slide 68 — Observation Masking (solve rate against cost)](../raw/images/06-agent-design-patterns/slide-68.jpg)

*Lecture 6, slide 68: Left and up is better. Black is the raw agent, purple is masking, pink is summarizing. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

Two cautions. Each time you mask, you change the earlier context and lose the cache from there on, so you might do it only every five or ten turns. And a long enough run still reaches the limit, so you may need compaction as well (≈1:06:05).

## Context isolation

Give a task that would flood the context, such as searching through many documents, to a **sub-agent** with its own window. It reports back a short summary, and the main agent never sees the rest (slide 69, ≈1:06:50–1:07:36). Sub-agents can also run in parallel. Lecture 8 covers systems of several agents: [multi-agent orchestration](multi-agent-orchestration.md).

![Slide 69 — Context Isolation](../raw/images/06-agent-design-patterns/slide-69.jpg)

*Lecture 6, slide 69: Each agent has its own context window; the plan sits above them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Progressive disclosure and skills

Do not load every instruction at the start. A **skill file** describes how to do one kind of task, such as processing PDFs. Until it is needed, the context holds only the names of the skills, or where to find the files; then the agent loads the contents (slide 70, ≈1:08:23–1:09:10 and ≈1:10:42). Skill files can point to further files in turn.

![Slide 70 — Context Isolation: Progressive Disclosure](../raw/images/06-agent-design-patterns/slide-70.jpg)

*Lecture 6, slide 70: A skill file: a short header with a name and description, then instructions that point to further files. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

*Skills and tools are different things.* A tool acts on the environment. A skill puts instructions into the context, and the agent then calls tools to follow them (≈1:09:10–1:09:56). The list of available skills is part of the system prompt, so it survives compaction (≈1:10:42).

## A second way to divide it

A LangChain post groups the same ideas into four (slides 73–74, ≈1:10:42–1:11:29):

- **Write** context: save it outside the window, in memories, scratchpads or state.
- **Select** context: retrieve what is relevant.
- **Compress** context: summarize or trim.
- **Isolate** context: split it across agents, sandboxes or parts of the state.

Ryan matches them to the patterns above: compressing is compaction and observation masking, isolating is sub-agents and progressive disclosure, and writing and selecting have to do with memory and retrieval (≈1:11:29).

![Slide 74 — Context Management Taxonomy](../raw/images/06-agent-design-patterns/slide-74.jpg)

*Lecture 6, slide 74: The red marks are the parts left for the lectures on memory and on multi-agent systems. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*
