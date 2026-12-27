# Agent memory

**Covered in:** [lecture 7](07-agent-memory-architectures.md), 0:05–31:02, and [lecture 1](01-intro-to-agentic-systems.md), 42:55–46:48. Slide numbers are lecture 7's unless marked. This page covers what memory is and how to store it. Systems built from it are on [memory architectures](memory-architectures.md), and benchmarks on [evaluating agent memory](evaluating-agent-memory.md). For an agent that builds a model of its user by watching the screen, see [learning the user](user-models.md) from lecture 16.

## Why an agent needs one

A context window cannot hold every event of a long task. Even if it could, the model might fail to attend to the relevant ones (lecture 1, slide 45, ≈42:55); lecture 2 shows that effect in numbers under [context rot](context-engineering.md#why-not-put-everything-in). And a new session starts empty. Without memory you re-explain the procedure, repeat your preferences, and lose the thread of the project (slide 9, ≈2:22–3:55).

![Slide 13 — Statefulness: Example](../raw/images/07-agent-memory-architectures/slide-13.jpg)

*Lecture 7, slide 13: The same booking takes ten turns without memory of the earlier session (left) and two with it (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Four types, sorted by content

The names come from work on human cognition. Lecture 7 takes them from the CoALA paper, *Cognitive Architectures for Language Agents* (slides 15–16, ≈6:15–7:01).

| Type | Stores | Example |
| --- | --- | --- |
| Working | what the agent currently sees and reasons over | the context window |
| Episodic | experience: what happened | raw logs; all past conversations of a chatbot |
| Semantic | knowledge: facts about the user and the world | "Has a 2 year old daughter named Lina" |
| Procedural | skills: how to do something | a skill file; Voyager's skill library |

![Slide 16 — CoALA](../raw/images/07-agent-memory-architectures/slide-16.jpg)

*Lecture 7, slide 16: Working memory (bottom) retrieves from the three long-term stores and writes back to them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**Working memory** is typically the context window: observations, goals, user input and the model's own reasoning (slide 17, ≈7:47). The other three are stores outside it. A context manager retrieves from them into working memory.

The boundaries are fuzzy, and Ryan calls the types a way of thinking about it (≈12:22). A skill file on brand style, for instance, says both what the colors are, which is a fact, and how to apply them, which is a procedure (≈23:59).

### Episodic: score and retrieve events

Episodic memory is typically the raw log: tool calls, observations, conversations (slide 18, ≈8:33–9:19). The example in both lectures is the generative-agents simulation, where a character called Isabella has a log of timestamped events, mostly trivial: "desk is idle", "Isabella Rodriguez is taking a break". Asked what she is looking forward to, the system scores each memory by **recency + importance + relevance** and retrieves the top ones (slide 55; lecture 1, slide 47). Her plan for a Valentine's Day party scores 0.91 + 0.63 + 0.80 = 2.34 and comes first, so she talks about the party.

![Slide 47 — Episodic Memory](../raw/images/01-intro-to-agentic-systems/slide-47.jpg)

*Lecture 1, slide 47: Each memory is scored by recency, importance and relevance, and the best matches shape the answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Why keep the raw log if you also extract facts and skills from it? Because the extraction loses information. If you chose badly what to remember, you can still search the original, and sometimes an exact example shows how to do something better than a description does (≈11:36–12:22).

### Semantic: facts

Semantic memory is probably what most people think of first (slide 19, ≈9:19–10:04). ChatGPT's saved memories are an example: "Daughter, Lina, loves jellyfish", "Prefers meeting summaries to have headlines with bullets". It is not only facts about the user. Retrieving from Wikipedia could also count as a form of semantic memory.

![Slide 19 — Semantic Memory](../raw/images/07-agent-memory-architectures/slide-19.jpg)

*Lecture 7, slide 19: Facts and preferences ChatGPT has stored about a user. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Such facts can be written by summarizing the log. Generative agents summarize observations into *reflections*, and summarize reflections again (lecture 1, slide 48, ≈44:29–45:17 there). Observations that Klaus Mueller is reading about gentrification and about urban design become "Klaus Mueller spends many hours reading", which feeds "Klaus Mueller is engaging in research activities", and finally "Klaus Mueller is highly dedicated to research". The shape is close to [RAPTOR](chunking-and-indexing.md#raptor-a-tree-of-summaries), which builds a tree of summaries over documents.

![Slide 48 — Semantic Memory](../raw/images/01-intro-to-agentic-systems/slide-48.jpg)

*Lecture 1, slide 48: Read from the bottom up: observations are summarized into reflections, and reflections into a higher reflection. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

### Procedural: skills

CoALA defines procedural memory as the set of rules applied to working memory to determine the agent's behavior. Ryan's simpler version: the skills of the agent, or the knowledge of *how* to complete a task (slide 20, ≈10:04–10:49). It can be a Markdown skill file that explains how to put a company's colors into a slide deck, or a library of programs, as in Voyager. Both are on [memory architectures](memory-architectures.md#pattern-1-learning-procedures-from-experience).

## Parametric or context memory

The same three kinds of knowledge can sit in two places (slide 21, ≈17:03–18:37):

| | Parametric: in the weights | Context: in the input |
| --- | --- | --- |
| Semantic | knowledge from pre-training | retrieved facts |
| Procedural | instruction following | retrieved skills |
| Episodic | not applicable | retrieved conversations |
| How to add more | fine-tuning | the context manager retrieves it |

Ryan admits that "not applicable" could be debated (≈17:50).

**Which to use.** For facts, use context unless you have a great deal of data: a model needs thousands of documents or more to start memorizing them, and it remains lossy. For procedures the balance shifts, because fine-tuning on a task can make a model much better at it, provided you have a suitable environment, such as one for reinforcement learning (≈19:23–20:10).

**When they conflict,** the context typically overrides the weights. That is not guaranteed: something fine-tuned very deeply may win (≈18:37).

## Three questions for any design

- **What** is stored and retrieved? Facts, procedures, the course of a conversation.
- **When** is it written and read? On demand through the agent's tools, by a background worker that watches the conversation, or on an event such as the context getting too full.
- **How** is it stored? See below.

(Slide 24, ≈20:55–22:26.)

## How: three ways to store it

**A filesystem** (slide 26, ≈23:13–23:59). Every memory is a file, and the agent manages them with ordinary commands such as `ls` and `grep`. Folders give a hierarchy for free. In LangChain's example, `AGENTS.md` and `mcp.json` are procedural memory, skill and knowledge files are semantic, and saved conversations are episodic.

![Slide 26 — Memory Systems: Filesystem](../raw/images/07-agent-memory-architectures/slide-26.jpg)

*Lecture 7, slide 26: Each kind of memory as files. Note that the skill file is placed under semantic memory here. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**A database** (slide 27, ≈23:59–24:47). Use a vector database to find similar memories, SQLite to search over metadata, or [BM25](retrievers.md) to look up exact terms. Everything from the [retrieval lecture](03-retrieval-augmented-generation.md) applies.

**A knowledge graph** (slide 28, ≈24:47–26:21). In Zep, *episodes* are the raw conversations and documents. A language model extracts *entities* and the relationships between them: if you mention that your cousin likes your dog, it adds a node for each and an edge between them. *Communities* are clusters of entities with a written summary, which is what you search first. The structure is similar to [GraphRAG](chunking-and-indexing.md#graphrag-a-graph-across-documents).

![Slide 28 — Memory System: Knowledge Graph](../raw/images/07-agent-memory-architectures/slide-28.jpg)

*Lecture 7, slide 28: Left, entities and labelled relations. Right, Zep's three levels: episodes, entities, communities. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**Choosing.** Ryan's opinion is that the filesystem is typically the one to use if you can get away with it, because the simplest setup that lets the model run the show tends to work well. You probably pay in latency. When lookups must be fast, consider the others (≈27:08–27:55). A knowledge graph helps when you want the lookup itself to do more of the work, by following relationships (≈30:17).

## What to remember is a design decision

In lecture 1 a student asks, as captioned, "How does anyone know what memory is?", and Yang answers about what an agent should keep (lecture 1, ≈50:41–51:28). She says that you design it, and that it can fail. The example is a user who told an agent to confirm before deleting emails. When the context was compressed, that instruction was lost and the agent deleted them (lecture 1, ≈52:16–53:03). Lecture 2 shows the same incident as a warning about [compaction](context-engineering.md#compaction), and lecture 7 opens with it.

Lecture 7 returns to the question as an open problem: when a memory is created, nobody knows whether it will matter ([challenges](07-agent-memory-architectures.md#challenges-and-open-problems)).
