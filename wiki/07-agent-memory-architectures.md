# Lecture 7 — Agent Memory Architectures

**Lecturer:** Michael Ryan · Wed Oct 14, 2026 ·
[video](https://www.youtube.com/watch?v=qh5tP6PBZ6U) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf) ·
[slide text](../raw/slides/07-agent-memory-architectures.md) ·
[transcript](../raw/transcripts/07-agent-memory-architectures.md)

An agent that runs for a long time, or that you come back to tomorrow, needs a way to keep what it learned. This lecture reviews the types of agent memory, sorts published memory systems into four patterns, looks at four benchmarks that measure memory, and ends with what is still unsolved.

Slide N here is page N of the PDF.

## Why memory

The lecture opens with two agents whose memory failed them. "Luna", an agent running a store for Andon Labs, had written an employee handbook with strict rules on lateness. When an employee wrote to say they were running late, it answered "no problem at all", and apparently this happened many times with no warning ever given: the rule was in memory but was not used (slide 3, ≈0:05–0:51). The second is the email agent from earlier lectures, which lost the instruction not to act when its context was [compacted](context-engineering.md#compaction) and started deleting mail (slide 4, ≈0:51).

![Slide 3 — Employee handbook lateness rules and an AI manager's chat with an employee](../raw/images/07-agent-memory-architectures/slide-3.jpg)

*Lecture 7, slide 3: The handbook the agent wrote (top) and how it then treated a late employee (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Without memory an agent loses three things (slide 9, ≈2:22–3:55): **procedure**, so you teach it the same task again; **knowledge**, such as the rule "always ask me before deleting my emails"; and **progress**, as goals and instructions fade in a long session. With it, an agent offers **personalization**, **learning from experience**, and **statefulness**, so that you can say "pick up where we left off" (slide 10, ≈3:55–4:41).

![Slide 11 — Personalization: Example](../raw/images/07-agent-memory-architectures/slide-11.jpg)

*Lecture 7, slide 11: A user who loved Italian food becomes allergic to gluten. The good answer uses the updated preference, not the old one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Types of memory

Following the CoALA paper, which models an agent on human cognition, there are four (slides 15–22, ≈6:15–11:36). **Working memory** is, in effect, the context window. The other three are stores that you retrieve from: **episodic** memory holds what happened, **semantic** memory holds facts, and **procedural** memory holds how to do things. A second distinction is *where* something is remembered: in the model's weights (**parametric**) or in its input (**context**) (slide 21, ≈17:03–18:37). See [agent memory](agent-memory.md).

![Slide 16 — CoALA](../raw/images/07-agent-memory-architectures/slide-16.jpg)

*Lecture 7, slide 16: The CoALA architecture. The red outlines mark the four memories; everything passes through working memory at the bottom. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Four architecture patterns

Any memory system answers three questions: **what** is stored, **when** it is written and read, and **how** it is stored (slide 24, ≈20:55–22:26). The common answers to "how" are a filesystem, a database and a [knowledge graph](agent-memory.md#how-three-ways-to-store-it).

The four patterns are Ryan's own grouping, made by reading papers. He asks the class to take it "with a slight grain of salt" (≈31:02). Slide 66 compares them:

| Pattern | Stores | Writes | Reads | Main tradeoff |
| --- | --- | --- | --- | --- |
| Learning procedures from experience | reusable code, workflows or procedures | after useful trajectories, or offline | when a related task needs one | saves effort, but procedures go stale |
| Tiered memory hierarchy | compact active information plus external detail | as information arrives and the context fills | active part always, external part on demand | a smaller context needs reliable memory management |
| Reflective memory consolidation | lessons and higher-level inferences | after feedback or accumulated observations | during relevant reasoning and planning | abstraction helps reuse, but may add unsupported conclusions |
| Memory maintenance | revised facts, links, indexes, prepared representations | on new evidence, on insertion, or in the background | through the maintained store | needs compute and can lose information |

The systems used as examples are Voyager, Agent Workflow Memory and skill files; MemGPT and MemoryOS; Reflexion and generative agents; and sleep-time compute, A-Mem and Mem0. Each is explained on [memory architectures](memory-architectures.md).

![Slide 44 — MemGPT](../raw/images/07-agent-memory-architectures/slide-44.jpg)

*Lecture 7, slide 44: MemGPT, the tiered design covered in most depth. The model itself moves information between the context window and two outside stores. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Evaluating memory

A good memory benchmark is **realistic**, **long-context**, **challenging** and **verifiable** (slide 68, ≈1:06:45–1:07:30). The lecture follows four benchmarks, each answering a weakness of the one before: LoCoMo (chats between simulated users), PersonaMem (a user talking to an assistant, with changing preferences), LongMemEval-V2 (records of web agents at work) and MemoryArena (tasks that build on earlier tasks). Ryan finds MemoryArena of particularly high quality (≈1:07:30). In its results the dedicated memory agents were the weakest group on average. See [evaluating agent memory](evaluating-agent-memory.md).

## Challenges and open problems

**Choosing what to remember and what to forget** (slide 97, ≈1:14:22–1:15:10). You do not know what will matter when a memory is created. Keeping everything raises the cost of retrieval, context and maintenance, and forgetting can remove something you needed. In the slide's example a user picks a 10:30 meeting and adds, "I don't recognize meetings before 10 as legally binding unless there are pastries." Is that a preference to store, or a joke?

![Slide 97 — Choosing what to remember and what to forget](../raw/images/07-agent-memory-architectures/slide-97.jpg)

*Lecture 7, slide 97: The third message is the hard one. It could be a preference, a joke, or both. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**Trust, privacy and user control** (slides 98–99, ≈1:15:10–1:16:42). Someone can poison an agent's memory so that a harmless-looking phrase retrieves dangerous behavior, and an agent can reveal things you wanted kept private. Both are on [reliability and safety](reliability-and-safety.md#memory-as-a-way-in), and lecture 16 has more on [privacy](proactive-agents.md#privacy).

**Using memory correctly** (slide 100, ≈1:16:42–1:18:13). Models are sometimes over-eager to use whatever is in their context. Asked what role young voters play in elections, a model that had retrieved a memory about "healthy swaps" answered: "Just like you're focusing on small healthy swaps in your life, every young vote can feel like a small win that contributes to a bigger change." Better retrieval, or training models to ignore unimportant context, could help, but the slide says neither is fully solved. Some users also like personalization more than others.

![Slide 100 — Using Memory Correctly](../raw/images/07-agent-memory-architectures/slide-100.jpg)

*Lecture 7, slide 100: Over-personalization. The highlighted sentence forces an unrelated memory into the answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Questions from the room

- *What is the difference between memory and context?* Working memory is essentially the context. The other memories are things you retrieve from and add to it (≈7:47).
- *Episodic memory is raw, and the others are abstractions of it. Why keep it?* Turning a conversation into short statements loses information, and you may have chosen badly what to keep; with the raw logs you can still search them. An exact example is also sometimes the best way to show how to do something. Ryan adds that the boundaries are fuzzy (≈11:36–12:22).
- *Is memory still needed, with million-token contexts and RAG?* He would not separate the two, since RAG is often the system underneath a memory. Long tasks now run to tens or hundreds of millions of tokens, and models are not good at finding a needle in a very long context. It is not certain that memory will always be essential, but he does not see it going away in the next five years (≈13:08–13:56).
- *Have people made new kinds of memory for specific agents?* Yes, though he has no system to name offhand. There are tools for building knowledge graphs specific to a domain (≈14:41).
- *How does this relate to short-term and long-term memory?* Ryan calls it a somewhat separate distinction, closer to the memory hierarchies later in the lecture. A student adds that working memory is functionally short-term memory, since the names come from the study of the brain (≈15:29–16:15; the captions are unclear here).
- *What if parametric and context memory conflict?* It is not guaranteed. Typically the context wins, but something fine-tuned very deeply into the model may not give way (≈18:37).
- *When should I use parametric memory?* For facts, usually stay with context: a model needs thousands of documents or more to memorize them, and still hallucinates. For procedures it can be a good idea to train, if you have the right environment, such as one for reinforcement learning (≈19:23–20:10).
- *Are knowledge graphs mostly for semantic memory?* Typically yes. You could try to write procedures as a graph too (≈26:21–27:08).
- *Which storage works best?* It depends on the application. In his opinion, use the filesystem if you can get away with it. The cost is probably latency, because the agent has to run commands and reason about each result (≈27:08–27:55).
- *Do people index the full text of conversations, or embed them?* It is a design decision. MemGPT embeds documents but keeps conversations as text that can be searched exactly (≈27:55–28:44).
- *How does querying a knowledge graph differ?* You can follow the relationships, as [GraphRAG](chunking-and-indexing.md#graphrag-a-graph-across-documents) does, so some of the intelligence moves from the model into the lookup (≈29:30–30:17).
- *How is memory performance reported?* There is no standard metric that he knows of. Papers report accuracy on a few standard benchmarks and sometimes latency. He would like to see a comparison across all of these (≈51:59–52:46).
- *Is it necessary to split memory out of the harness?* Memory is part of the harness, since the tools to read and write it are built in. Whether a long context is enough depends on the length of the task (≈1:13:36–1:14:22).

Questions about particular systems are on [memory architectures](memory-architectures.md#questions-from-the-room).
