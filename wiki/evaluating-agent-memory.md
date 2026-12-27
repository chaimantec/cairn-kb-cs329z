# Evaluating agent memory

**Covered in:** [lecture 7](07-agent-memory-architectures.md), 1:06:45–1:13:36. Slide numbers are lecture 7's. Ryan went through this section quickly and skipped LongMemEval-V2, so that part rests on the slides alone. For evaluation in general, see [evaluating agents](agent-evaluation.md).

## What a good benchmark needs

Slide 68 (≈1:06:45–1:07:30) asks for four things:

- **Realistic**: both the stored memories (the haystack) and the questions reflect real use.
- **Long-context**: if the history is short, you are not measuring memory at all.
- **Challenging**: an easy benchmark cannot tell systems apart.
- **Verifiable**: you know when the system succeeded.

The lecture marks each benchmark against these. A yellow square on the slides is given as "partly" here, and an icon split between green and yellow as "yes / partly".

| Benchmark | Memory comes from | Realistic | Long | Challenging | Verifiable |
| --- | --- | --- | --- | --- | --- |
| LoCoMo | chats between simulated users | partly | partly | yes | yes |
| PersonaMem | simulated user–assistant chats | yes / partly | yes | partly | yes |
| LongMemEval-V2 | trajectories of web agents | yes / partly | yes | yes | yes |
| MemoryArena | the agent's own earlier subtasks | yes | yes | yes | yes |

(Slides 74, 80, 86 and 92.) Slide 94 gives their sizes: LoCoMo about 16k tokens of history, PersonaMem 26k–951k, MemoryArena 40k or more, and LongMemEval-V2 25M–115M.

## LoCoMo: chats between simulated people

Agents built on the [generative agents](memory-architectures.md#pattern-3-reflective-memory-consolidation) design play two people with a personality and a timeline of life events, and chat over many sessions. People then edit the conversations so that they stay consistent (slide 72, ≈1:07:30–1:08:16). The questions test recall of one fact, combining several, reasoning about time, common sense, and adversarial cases where the right answer is "not answerable" (slide 71).

![Slide 71 — LoCoMo](../raw/images/07-agent-memory-architectures/slide-71.jpg)

*Lecture 7, slide 71: Left, a conversation spread over seven months. Right, the kinds of question asked about it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

One finding matters beyond the benchmark: **even when models get the right memories, they cannot always use them** (slide 73, ≈1:08:16–1:09:01). With GPT-3.5 Turbo and stored *observations* as the retrieval unit:

| Observations retrieved | Recall of the right memory | Answer score (F1) |
| --- | --- | --- |
| 5 | 56.2 | **43.3** |
| 10 | 61.3 | 42.8 |
| 25 | 67.5 | 42.1 |
| 50 | **71.2** | 40.6 |

Retrieving more finds the right memory more often, yet the answers get slightly worse. Ryan's explanation is that there is too much context. This is [context rot](context-engineering.md#why-not-put-everything-in) again. With no retrieval at all the score is 22.4.

*Weakness:* conversations between two users are not what an assistant has to remember.

## PersonaMem: preferences that change

Each simulated user has a persona and talks to a chatbot over many sessions, in which preferences change for stated reasons (slides 76–77, ≈1:09:47). A user who loved Italian food becomes allergic to gluten and turns to Mediterranean food. The model picks one of four replies. The wrong ones use the old preference, stay generic, or get the topic wrong (slide 78, ≈1:09:47–1:10:33).

![Slide 78 — PersonaMem](../raw/images/07-agent-memory-architectures/slide-78.jpg)

*Lecture 7, slide 78: A test item. Reply (c) uses the stored fact correctly; (a) reverses it, (b) ignores it, (d) changes the subject. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

On average, adding retrieval raises accuracy by 25.9 points for GPT-4o and 17.4 for GPT-4o-mini. Adding [Mem0](memory-architectures.md#a-mem-and-mem0-something-else-manages-the-memory) raises it by 19.1 and 7.7 (slide 79, ≈1:11:18).

![Slide 79 — PersonaMem](../raw/images/07-agent-memory-architectures/slide-79.jpg)

*Lecture 7, slide 79: Green is GPT-4o and pink is GPT-4o-mini, each alone, with Mem0 and with RAG. The averages are at the right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

The slide and Ryan add that Mem0 helps with preferences that evolve. The chart supports this only in part. On "Tracking Full Preference Evolution", Mem0 adds 17 points for GPT-4o-mini but *loses* 7 for GPT-4o. On "Acknowledge Latest User Preference" it adds 24 and 25 points, about the same as retrieval, which adds 24 and 22.

*Weakness:* choosing from a list is not how an agent will use its memory.

## LongMemEval-V2: what web agents saw

This one was skipped in class. The memory is a pile of trajectories from web agents, and the questions ask about details of the sites they used: which button a form has, which field appears after a change of state, how a filter behaves (slide 82). Some questions have a false premise, and the right answer is "no such field". Each question is hidden among 100 to 500 trajectories that do not answer it (slide 84).

![Slide 82 — LongMemEval-v2](../raw/images/07-agent-memory-architectures/slide-82.jpg)

*Lecture 7, slide 82: Trajectories from four office tasks (top) and questions that only someone who had done them could answer (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

A filesystem-based memory beats a retrieval-based one here, reaching about 0.75 accuracy against about 0.585 on the smaller set (slide 85; read off the chart). The slide warns that the comparison is not even: the filesystem system runs on a better model, GPT-5.4-mini, and the retrieval system on Qwen3.5 9B. The filesystem is also far slower, at about 60–140 seconds against under 30.

![Slide 85 — LongMemEval-v2 Results](../raw/images/07-agent-memory-architectures/slide-85.jpg)

*Lecture 7, slide 85: Up and to the left is better. Pink is retrieval-based memory, orange is filesystem-based. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Slide 86 lists multiple-choice questions as its weakness, and Ryan's transition repeats it. Slide 83 shows a different mix: 15.3% are multiple choice, 50.1% short answers and 34.6% free-form.

## MemoryArena: tasks that build on each other

Here the agent acts, gets feedback from the environment, updates its memory, and goes on to a next subtask that depends on the earlier ones (slide 88, ≈1:12:03). There are four environments: web shopping, group travel, web search, and formal reasoning in math and physics.

![Slide 89 — MemoryArena](../raw/images/07-agent-memory-architectures/slide-89.jpg)

*Lecture 7, slide 89: Each column is a chain of subtasks. The red box marks the travel-planning example. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

In the travel example, Tracy plans a five-day trip. Then Chelsea joins, wants luxury hotels, and may spend 150 dollars more than Tracy's first night costs. Then Emily joins, and so on (slide 90, ≈1:12:03–1:12:50). At the end it can be checked whether the plan meets everyone's constraints.

Slide 91 compares three kinds of memory (≈1:12:50–1:13:36). The average success rate over all tasks is:

| Approach | Range over its systems |
| --- | --- |
| Long context, everything in the window (four models) | 0.09–0.19 |
| Memory agents (Letta, Mem0, Mirix, Mem0-g, Reasoning Bank) | 0.12–0.14 |
| Retrieval (BM25, embeddings, MemoRAG, GraphRAG) | 0.17–0.20 |

Ryan's reading is that the memory agents scored worst, and that there is a lot of room to improve. The exception is web search, where they average 0.15, above long context at 0.04. On group travel *every* system has a success rate of 0.00. He adds that failure cannot be put down to memory alone, because in a real, complex task there are other ways to fail.

## Reporting results

No standard metric for memory systems combines accuracy, latency and cost. Papers mostly report accuracy on benchmarks like these (≈51:59–52:46).
