# Agent memory

**Covered so far in:** [lecture 1](01-intro-to-agentic-systems.md), 42:55–46:48. Slide numbers are lecture 1's. The course's full lecture on memory architectures is lecture 7, which this knowledge base does not cover yet. Lecture 6 treats memory as one way to [keep the context small](context-management-patterns.md#memory-offloading).

## Why an agent needs one

There are two reasons (slide 45, ≈42:55). A context window cannot hold every event of a long task. Even if it could, the model might fail to attend to the relevant ones; lecture 2 shows that effect in numbers under [context rot](context-engineering.md#why-not-put-everything-in).

![Slide 45 — The Need for Memory](../raw/images/01-intro-to-agentic-systems/slide-45.jpg)

*Lecture 1, slide 45: The generative-agents loop: perceive, store, retrieve, act, with planning and reflection writing back. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

The pattern used by the generative-agents work has a **memory stream** that records everything the agent perceives. At each step a **retrieve** step selects some of it, and the agent acts on the retrieved memories. *Planning* and *reflecting* write new entries back into the stream (slide 45).

## Three kinds, sorted by content

The lecture classifies memory by what it stores, borrowing from human long-term memory (slide 46):

| Type | Stores | Example |
| --- | --- | --- |
| Episodic | experience: what happened | generative agents' event log |
| Semantic | knowledge: what follows from it | generative agents' reflections |
| Procedural | skills: how to do something | Voyager's skill library |

### Episodic: score and retrieve events

The simulated character Isabella has a log of timestamped events, mostly trivial: "desk is idle", "Isabella Rodriguez is taking a break". Asked what she is looking forward to, the system scores each memory by **recency + importance + relevance** and retrieves the top ones (slide 47). Her plan for a Valentine's Day party scores 0.91 + 0.63 + 0.80 = 2.34 and comes first, so she talks about the party.

![Slide 47 — Episodic Memory](../raw/images/01-intro-to-agentic-systems/slide-47.jpg)

*Lecture 1, slide 47: Each memory is scored by recency, importance and relevance, and the best matches shape the answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*


### Semantic: summarize upward

Raw logs keep everything, but remembering the meaningful events may be more useful (≈44:29–45:17). The system summarizes observations into *reflections*, and summarizes reflections again (slide 48). Observations that Klaus Mueller is reading about gentrification and about urban design become "Klaus Mueller spends many hours reading", which feeds "Klaus Mueller is engaging in research activities", and finally "Klaus Mueller is highly dedicated to research". The shape is close to [RAPTOR](chunking-and-indexing.md#raptor-a-tree-of-summaries), which builds a tree of summaries over documents.

![Slide 48 — Semantic Memory](../raw/images/01-intro-to-agentic-systems/slide-48.jpg)

*Lecture 1, slide 48: Read from the bottom up: observations are summarized into reflections, and reflections into a higher reflection. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

### Procedural: keep what worked as code

Voyager plays Minecraft by writing programs (slide 49, ≈46:02). A curriculum proposes a task, the model writes code for it, and the environment returns feedback and errors. When self-verification passes, the program is added to a **skill library**. Later tasks retrieve and call earlier skills, so `combatZombie` calls `craftStoneSword` and `craftShield`.

![Slide 49 — Procedural Memory Wang et al., 2023](../raw/images/01-intro-to-agentic-systems/slide-49.jpg)

*Lecture 1, slide 49: Voyager: programs that pass self-verification join the skill library and are reused. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## What to remember is a design decision

A student asks, as captioned, "How does anyone know what memory is?", and Yang answers about what an agent should keep (≈50:41–51:28). She says that you design it, and that it can fail. The example is a user who told an agent to confirm before deleting emails. When the context was compressed, that instruction was lost and the agent deleted them (≈52:16–53:03). Lecture 2 shows the same incident as a warning about [compaction](context-engineering.md#compaction).
