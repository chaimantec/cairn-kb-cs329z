# Memory architectures

**Covered in:** [lecture 7](07-agent-memory-architectures.md), 31:02–1:06:45. Slide numbers are lecture 7's. What the types of memory are, and how they are stored, is on [agent memory](agent-memory.md). For one memory shared by a team of agents, see [G-Memory](multi-agent-coordination.md#shared-memory-g-memory) from lecture 8.

Michael Ryan sorts published memory systems into four patterns (slide 29, ≈31:02). They are his own reading of the papers, not an official taxonomy. Real systems overlap: generative agents, for example, appear under reflection but also retrieve from an episodic log.

| Pattern | Idea | Examples |
| --- | --- | --- |
| [Learning procedures](#pattern-1-learning-procedures-from-experience) | keep what worked and reuse it | Voyager, Agent Workflow Memory, skill files |
| [Tiered hierarchy](#pattern-2-tiered-memory-hierarchy) | a small active memory, with larger stores behind it | MemGPT, MemoryOS |
| [Reflective consolidation](#pattern-3-reflective-memory-consolidation) | store conclusions as well as events | Reflexion, generative agents |
| [Maintenance](#pattern-4-memory-maintenance) | tidy, update and prepare the store | sleep-time compute, A-Mem, Mem0 |

## Pattern 1: learning procedures from experience

### Voyager: a library of programs

Voyager is an agent that plays Minecraft by writing code (slide 31, ≈31:49–33:20). A *curriculum* proposes a task, such as mining a log or fighting a zombie. The model writes a program for it and runs it in the game. If the feedback shows failure, it refines the program. If the task succeeded, the program goes into the **skill library**, and the curriculum proposes the next task.

![Slide 31 — Voyager](../raw/images/07-agent-memory-architectures/slide-31.jpg)

*Lecture 7, slide 31: Follow the green arrow: only a program that passes self-verification joins the library. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The library is a lookup table (slide 32, ≈33:20–34:05). A model writes a short description of each new program, and the embedding of that description is the *key*; the program itself is the *value*. Faced with a new task, such as crafting an iron pickaxe, the agent describes what it needs, embeds that as a *query*, and gets the five most relevant skills to build on.

![Slide 32 — Voyager Skill Library](../raw/images/07-agent-memory-architectures/slide-32.jpg)

*Lecture 7, slide 32: Top, adding a skill under the embedding of its description. Bottom, retrieving five skills for a new task. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The table counts prompt iterations until each kind of tool is made (slide 33, ≈35:36). In brackets is the number of trials out of three that succeeded.

| Method | Wooden | Stone | Iron | Diamond |
| --- | --- | --- | --- | --- |
| ReAct, Reflexion | – (0/3) | – (0/3) | – (0/3) | – (0/3) |
| AutoGPT | 92 ± 72 (3/3) | 94 ± 72 (3/3) | 135 ± 103 (3/3) | – (0/3) |
| Voyager without the library | 7 ± 2 (3/3) | 9 ± 4 (3/3) | 29 ± 11 (3/3) | – (0/3) |
| Voyager | 6 ± 2 (3/3) | 11 ± 2 (3/3) | 21 ± 7 (3/3) | 102 (1/3) |

Diamond tools are reached only with the library, and in one trial of three. The library makes little difference for the simple tools and more for the later ones. The same shows in slide 34's charts, where a golden sword takes about 12 iterations with the library and about 21 without (read off the chart, ≈36:21).

![Slide 34 — Voyager Skill Library](../raw/images/07-agent-memory-architectures/slide-34.jpg)

*Lecture 7, slide 34: Below the table, progress towards two goals. Orange is Voyager with its library, yellow without. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

### Agent Workflow Memory: routines in the prompt

Agent Workflow Memory (AWM) applies a similar idea to web agents (slides 35–37, ≈36:21–38:44). The agent does tasks and its trajectories are evaluated. From the successful ones a model extracts common **workflows**, described in words with placeholders for the parts that change. One workflow learned for shopping sites is: hover over the main category to reveal the subcategories, then click the subcategory.

![Slide 35 — Agent Workflow Memory](../raw/images/07-agent-memory-architectures/slide-35.jpg)

*Lecture 7, slide 35: Act, check whether the query was solved, and turn successes into a reusable workflow. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

There is no lookup. All workflows are added to the system prompt between sessions, which is fine for about a hundred examples but probably does not scale to an agent that runs for a very long time (≈40:17–41:03).

Workflows build on one another. Having learned to find a place by name, the agent can use those steps as the start of finding its zip code (slide 12, ≈5:27).

![Slide 12 — Learning from experience: Example](../raw/images/07-agent-memory-architectures/slide-12.jpg)

*Lecture 7, slide 12: The ringed steps on the right are the whole workflow on the left. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

On WebArena, AWM solves 33.2% of tasks in total, against 32.1% for SteP, whose workflows were written by people, and 23.2% and 20.5% for two other autonomous agents (slide 38, ≈38:44–39:32). Ryan describes it as comparable to the human workflows and in some cases better; SteP is ahead on shopping. Most of the learning happens early: accuracy starts near zero and levels off by about 40 examples.

![Slide 38 — AWM Results](../raw/images/07-agent-memory-architectures/slide-38.jpg)

*Lecture 7, slide 38: Right: a rapid learning phase over the first 40 examples, then stable performance. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

### Skill files

A skill file is procedural memory in its simplest form (slides 39–40, ≈41:03–42:35). It is a Markdown file, written by you or by the agent. The name and description of every skill go into the system prompt. When the agent decides that it needs one, it reads the whole file, which can point to further files. Nothing custom is needed beyond a file and a note that it exists, which Ryan presents as a sign of how capable the models have become. Skills also appear in lecture 6 as [progressive disclosure](context-management-patterns.md#progressive-disclosure-and-skills).

![Slide 40 — Skill Files](../raw/images/07-agent-memory-architectures/slide-40.jpg)

*Lecture 7, slide 40: Short snippets of every skill sit in the system prompt (top). The agent reads the full PDF skill only when the user asks for it (below). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

### The limitation

Followed exactly, Voyager and AWM are not robust when the environment changes, because the stored procedures become outdated and the papers describe no real way to fix them (slide 41, ≈42:35–43:21). An agent that can edit its own skill files is maybe one way out. Pattern 4 is another.

## Pattern 2: tiered memory hierarchy

### MemGPT: the model manages its own memory

The key insight is to **give the LLM tools to manage its own memory** (slides 43–44, ≈44:06–45:39). MemGPT treats the model almost as an operating system, with events that trigger memory actions (≈21:41). The context window has three parts:

- **System instructions**, which are fixed.
- **Working context**, a small block of facts that the model can write to with tools. It is not the same as [working memory](agent-memory.md#four-types-sorted-by-content), which is the entire context window (≈44:06, ≈48:47–49:36).
- A **first-in, first-out queue** of messages. When the window fills up, the oldest messages are evicted.

Outside the window are two stores. **Recall storage** receives the evicted messages and can be searched by exact text; it is somewhat like episodic memory. **Archival storage** is a vector database for long-term facts and documents.

![Slide 44 — MemGPT](../raw/images/07-agent-memory-architectures/slide-44.jpg)

*Lecture 7, slide 44: Top, the context window. Bottom, the two stores. The red labels, added in the lecture, say how each is kept or searched. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

*Writing* (slide 45, ≈45:39–46:26). When a system alert warns of memory pressure, the model calls `working_context.append("Birthday is February 7")` and `working_context.append("Boyfriend named James")`. A week later the user says they broke up, and the model *replaces* the second with "Ex-boyfriend named James". Archival storage has similar tools. Recall storage does not, because the queue manager alone fills it.

![Slide 45 — Memory Functions: Write/Replace](../raw/images/07-agent-memory-architectures/slide-45.jpg)

*Lecture 7, slide 45: Left, saving two facts under memory pressure. Right, correcting one of them later. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

*Searching* (slide 46, ≈47:13–47:58). `recall_storage.search("six flags")` finds an old message saying that the user met James there. `archival_storage.search("nobel physics")` returns 124 results in pages, and when the first page does not hold the answer, the model asks for the second.

![Slide 46 — Memory Functions: Search](../raw/images/07-agent-memory-architectures/slide-46.jpg)

*Lecture 7, slide 46: Searching past conversations (left) and an uploaded document collection, page by page (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

*Results* (slide 47, ≈49:36–50:24). On deep memory retrieval, adding MemGPT raises accuracy from 38.7% to 66.9% for GPT-3.5 Turbo, from 32.1% to 92.5% for GPT-4, and from 35.3% to 93.4% for GPT-4 Turbo. The chart beside the table makes a second point. When you put more and more retrieved documents into the context, a plain model improves and then gets worse: GPT-4 peaks at about 0.70 with 10 documents and falls to about 0.12 with 200. MemGPT is drawn as a flat line, because the model decides for itself how much to fetch.

![Slide 47 — MemGPT Results](../raw/images/07-agent-memory-architectures/slide-47.jpg)

*Lecture 7, slide 47: Right: plain models fade as more documents are added; the horizontal lines are MemGPT. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Ryan says that MemGPT is much more accurate even than retrieving a few select documents (≈50:24). In the chart that is a small lead over the best setting: about 0.72, against about 0.70 for GPT-4 and 0.68 for GPT-4 Turbo. With GPT-3.5, MemGPT's line, at about 0.40, is below the plain model's best of about 0.56. (Values are read off the chart.) The clear gain is that you no longer have to pick the number of documents.

The design has a cost. Every time the model rewrites part of its context, it invalidates the [KV cache](kv-cache-prefill-decode.md) from there on, so it is not very cache-friendly (≈48:47).

### MemoryOS: promotion by use

MemoryOS has three tiers: short-term, medium-term, and a long-term store of the user's and the agent's personas (slides 48–49, ≈50:24–51:59). Messages enter the short-term queue and later move to medium-term memory. What is accessed often enough there, above a "heat" threshold, is promoted to the long-term tier. The diagram also shows cold segments being deleted. Ryan shows it only briefly, as another way to build tiers.

![Slide 49 — MemoryOS](../raw/images/07-agent-memory-architectures/slide-49.jpg)

*Lecture 7, slide 49: Memories move from left to right: pushed in, grouped into segments, and promoted when "hot". [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The number of tiers is not the main difference from MemGPT. What matters more is *who decides*. In MemGPT it is mostly the model, through tool calls. In MemoryOS a workflow behind the scenes makes the decisions (≈53:32–54:18).

## Pattern 3: reflective memory consolidation

Store what you conclude from events, not only the events.

**Reflexion** writes down a lesson from each attempt and reads it on the next (slides 51–52, ≈54:18–55:04). On HotpotQA, adding only the old traces to the context raises the share of solved tasks from about 0.61 to about 0.66, and adding reflections on them raises it to about 0.74 (read off the chart). The method is explained on [reasoning in agents](reasoning-in-agents.md#reflexion-learn-from-a-failed-attempt-in-words).

![Slide 52 — Refresher: Importance of Reflecting](../raw/images/07-agent-memory-architectures/slide-52.jpg)

*Lecture 7, slide 52: The gap between the two upper lines is what reflecting adds to raw episodic memory (EPM). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**Generative agents** live in a simulated town, where they hold conversations, make plans and pursue goals (slides 53–56, ≈55:04–58:12). Everything an agent perceives goes into its memory stream. It retrieves from the stream, and uses what it retrieved to act, to plan and to reflect. The plans and reflections go back into the stream, so later retrieval can find them next to the raw events. How memories are scored is on [agent memory](agent-memory.md#episodic-score-and-retrieve-events).

![Slide 54 — Generative Agents](../raw/images/07-agent-memory-architectures/slide-54.jpg)

*Lecture 7, slide 54: Plan and Reflect both write back into the memory stream. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

An ablation shows what each part adds to how believable the agents are, measured as a TrueSkill rating (slide 56, ≈57:26; approximate values read off the chart): 29.7 for the full architecture, 26.8 without reflection, 25.5 without reflection and planning, and 21.1 without observation as well. A human crowdworker playing the character is at 22.8.

![Slide 56 — Generative Agents](../raw/images/07-agent-memory-architectures/slide-56.jpg)

*Lecture 7, slide 56: Each grey bar removes one more part of the memory system. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The recap table adds a caution: abstraction makes memories easier to reuse, but it can introduce conclusions that the evidence does not support (slide 66).

## Pattern 4: memory maintenance

Ryan calls this a very active research area (≈58:12).

### Sleep-time compute: think while idle

Between conversations an agent does nothing. **Sleep-time compute** uses that time to reason over what it already has (slide 58, ≈58:12–59:46). Suppose yesterday's conversation described a juggler with 800 balls, a quarter of them tennis balls, half of those indigo, and a tenth of those marked. Overnight the model works out that there are 200 tennis balls, 100 indigo ones and 10 marked ones. When you ask tomorrow, it can answer at once.

![Slide 58 — Sleep Time Compute](../raw/images/07-agent-memory-architectures/slide-58.jpg)

*Lecture 7, slide 58: Top, all the reasoning happens after the question. Bottom, it happens beforehand and the answer is short. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Applied to memory, it rewrites scattered facts into a form that is easier to use (slide 59, ≈1:00:32–1:01:17). "Chad likes blue", "likes red more than blue", "likes grey the most" and "hates green" become one ranked list, so the agent does not have to solve that small puzzle at every retrieval.

![Slide 59 — Sleep Time Compute](../raw/images/07-agent-memory-architectures/slide-59.jpg)

*Lecture 7, slide 59: The same facts before and after sleep-time compute. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The hard part is that you do not know what will be asked, so the model reasons over many things that may never matter, which is expensive (≈59:46). The results on a math benchmark show better accuracy for the same number of *test-time* tokens than sampling many answers (slide 60, ≈1:01:17–1:02:04). The tokens spent while asleep are not counted in that figure.

![Slide 60 — Sleep Time Compute](../raw/images/07-agent-memory-architectures/slide-60.jpg)

*Lecture 7, slide 60: Accuracy against tokens spent after the question. Blue is sleep-time compute, grey is sampling many answers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

### A-Mem and Mem0: something else manages the memory

In **A-Mem** the agent does not manage its own memory. A second agent does, and that is its whole job: it writes notes, links related ones, lets them evolve, and decides what to store (slides 61–62, ≈1:04:23–1:05:10). Ryan skips the details for lack of time.

![Slide 61 — A-Mem](../raw/images/07-agent-memory-architectures/slide-61.jpg)

*Lecture 7, slide 61: Left, the agent reads and writes memory itself. Right, a dedicated agent sits inside the memory. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

**Mem0** uses a background workflow (slides 63–64, ≈1:05:57). It extracts new memories from the messages, fetches similar ones already stored, and chooses one of four actions: **add**, **update**, **delete**, or do nothing (**noop**). A graph version extracts entities and relationships, detects conflicts with what the graph already says, and resolves them. Ryan says that it works with the [Zep knowledge graph](agent-memory.md#how-three-ways-to-store-it); the slide itself names only "Graph Memories".

![Slide 63 — Mem0](../raw/images/07-agent-memory-architectures/slide-63.jpg)

*Lecture 7, slide 63: Extraction (purple), then an update step (green) that chooses among ADD, UPDATE, DELETE and NOOP. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

## Questions from the room

- *Voyager's query will not match a key exactly. Is it a similarity search?* Yes, a similarity score between embeddings (≈34:50).
- *Could similar skills confuse the search?* It can happen, and Ryan had the same question when he read the paper. The system prevents two skills with exactly the same name, but you might still end up with several that do the same thing (≈34:50–35:36).
- *How does AWM compare with reinforcement learning?* The setting is similar, and AWM is much more sample-efficient: accuracy improves within maybe 10 or 15 examples, where reinforcement learning needs many more. The lecture on optimization, which this knowledge base does not cover yet, compares the two approaches (≈39:32–40:17).
- *Does the model load memory with a tool call, or is it provided?* In some systems it is a tool call. In AWM the system prompt is simply updated between sessions (≈40:17).
- *Is there a hidden entity-recognition step in MemGPT?* Not to his knowledge. The model itself decided that "six flags" was worth looking up, and the store did an exact text match (≈47:58).
- *Is sleep-time compute more accurate, or only quicker?* The aim is a quicker answer. In theory, spending the same effort after seeing the question should be at least as good. For a fixed budget at answer time, though, it can be more accurate (≈1:02:04–1:02:50).
- *Is there a limit to what an agent can do in sleep time?* He believes the paper used only reasoning, without tools, but is not certain. An agent with tools is possible, and then it is a safety question: what is it doing when you are not watching? (≈1:02:50–1:03:36)
- *What counts as one unit of memory?* It depends on the system. In sleep-time compute it is a statement like those MemGPT writes. Procedures, facts and logs all have different formats, so each system has to define it (≈1:03:36–1:04:23).
