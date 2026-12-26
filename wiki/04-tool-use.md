# Lecture 4 — Tool Use

**Lecturer:** Diyi Yang · Mon Oct 5, 2026 ·
[video](https://www.youtube.com/watch?v=s0S38lz6O7M) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) ·
[slide text](../raw/slides/04-tool-use.md) ·
[transcript](../raw/transcripts/04-tool-use.md)

This lecture asks why language models need tools, how a model can *learn* to call them, how tools can instead be *described* so that any model can use them, and how tool use is evaluated (slide 3). The turn comes in the middle, and Yang calls it a mindset shift: the first methods change the model to fit the tools, while what works better in practice is to change how the tools are described (≈1:04:05). The lecture opens by going back to lecture 3's list of what goes wrong with RAG (slide 4, ≈1:39–3:15). One example there is conflicting evidence: search for whether milk is good for you, and you find articles on its benefits and on its drawbacks.

Slide numbers here are the ones printed on the slides. The PDF has no slides 14, 66 or 67, so the PDF page is one lower than the slide number for slides 15–65 and three lower for slides 68–71.

## Finishing RAG: more context is not better context

**Lost in the middle** (slides 5–6, ≈3:15–6:21). Give a model 10, 20 or 30 documents of which one holds the answer, and move that one around. Many of the models give a U-shaped curve: they use the document well when it comes first or last, and worse when it sits in between. For GPT-3.5-Turbo first is the best place by a wide margin. That model scores about 56% with no documents at all and about 88.5% when handed only the right one. With the answer in the middle of 20 or 30 documents it falls to about the no-document level or below, although the answer is in its context.

![Slide 6 — LM’s can’t pay attention to the entire context Liu+ 2023](../raw/images/04-tool-use/slide-6.jpg)

*Lecture 4, slide 6: Accuracy against the position of the answer document, for 10, 20 and 30 documents. The curves sag in the middle. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

**Retrieving more does not fix it** (slide 7, ≈6:21). From 5 to 50 documents, the chance that the answer is somewhere in the retrieved set climbs to about 90%. Most of the models' accuracy flattens at roughly 50–60% after 10 to 20 documents. The gap between the lines is evidence the model has and cannot use, so choose and rerank instead of adding more.

![Slide 7 — In practice: LMs cannot use many documents](../raw/images/04-tool-use/slide-7.jpg)

*Lecture 4, slide 7: The dashed yellow line is retrieval recall; the others are the accuracy of models reading those documents. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

**Needle in a haystack** (slides 11–12, ≈11:02–14:10). One fact is planted at varying depths in documents of varying length. Claude 2.1, with a 200K window, is nearly perfect up to about 19K tokens and then fails increasingly often, mostly when the fact is in the upper or middle part of the document. GPT-4 at 128K does much better, but starts to miss facts from about 73K tokens, mainly those placed 10–50% of the way down (slide 12). Facts at the very top and near the bottom survive. A window of 200K tokens is not the same as being able to use 200K tokens reliably. These are old models: Yang calls Claude 2.1 "a very earlier model" (≈11:47).

![Slide 11 — Pressure Testing Claude-2.1 200K via "Needle In A HayStack"](../raw/images/04-tool-use/slide-11.jpg)

*Lecture 4, slide 11: Green is a retrieved fact, red a missed one. Context length grows to the right; depth in the document goes down. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Asked why it happens, Yang suggests two reasons: long-range dependencies are harder for attention, and models show a position bias resembling a person's tendency to remember yesterday better than last week (≈14:56). See also [context rot](context-engineering.md#why-not-put-everything-in).

**Citations can be hallucinated too** (slides 8–10, ≈7:07–11:02). Citations are one reason people like RAG, but the model writes the citations as well. In a study of four generative search engines, users rated the answers about 4.5 out of 5 for fluency and usefulness, while average citation precision was 74.5% and recall 51.5%. Roughly one citation in four was wrong. (Yang says these tables come from the lost-in-the-middle paper, ≈8:42; slide 9 credits them only to "Liu et al., 2023".) The same failure has reached court filings and published papers, with at least 100 hallucinated citations found in one year's NeurIPS proceedings (≈10:16), and ICLR, where Yang served as a program chair, desk-rejected submissions with confirmed hallucinated references.

## Why tools

Around the time of GPT-4, a model that could solve hard mathematics could not tell you who the president was, and got 3-digit multiplication right only 59% of the time (slides 16–17, ≈17:16). The later reasoning model o1-mini (Yang says "o1") gets further but still fails: on slide 16's grid, accuracy is near 100% for small numbers and reaches zero as both numbers grow past about ten digits. Puzzles and dynamic programming show the same shape. The model is good while the problem is small, and accuracy drops as the number of steps grows (≈20:21).

![Slide 16 — LLMs Cannot Solving That?](../raw/images/04-tool-use/slide-16.jpg)

*Lecture 4, slide 16: Multiplication accuracy of o1-mini by number of digits, green for 100% and red for 0%. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

That is an argument for delegating. Slide 18 sorts what to delegate into three groups (≈20:21–22:40):

| What the LLM lacks | Examples | What an agent can use |
| --- | --- | --- |
| It cannot **compute** it | large arithmetic, multi-step logic, exact and verifiable operations | calculator, code interpreter, symbolic solver |
| It never **saw** it in training | rare facts, events after the cutoff, private data | web search, live APIs, RAG over internal documents |
| It cannot **reach** it | databases and APIs, the physical world, live state such as time or prices | function calling, MCP, browsers, robots, sensors |

Yang adds that whether a system can use tools was a big factor in earlier debates over what counts as an agent (≈22:40–23:27).

## What a tool is

A tool, for an LLM, is "a **function interface** to a computer program that runs **externally** to the LM", where the model generates the call and its arguments (slide 19, ≈23:27). Both highlighted words matter. *External* means the model only writes down the request and another program does the work. *Function interface* means that what the model sees is text: a name, a signature and parameters. Since LLMs are trained on text, Yang suggests that putting tool use in a textual format may work better (≈24:58).

![Slide 19 — What Are Tools?](../raw/images/04-tool-use/slide-19.jpg)

*Lecture 4, slide 19: A tool can extend the model, as get_time does, or make easier something it could attempt itself, as the calculator does. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

The range is wide (slide 20, ≈25:45–26:35): retrieving knowledge, computing, acting on the world through calendars and email, handling images and music, and calling *other models*, such as a translation system. Retrieval is itself one kind of tool use (≈16:28).

![Slide 21 — Basic Tool Use Examples](../raw/images/04-tool-use/slide-21.jpg)

*Lecture 4, slide 21: The call is ordinary text that the model writes; the result is put back in its place. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## Teaching the model to call tools

Deciding whether to use a tool, and which one, is to Yang a classic machine-learning question (≈31:13). The lecture works through four answers. Details are on [learning to use tools](learning-to-use-tools.md).

- **Toolformer** (slides 23–32, ≈31:13–45:12) builds its own training data. It inserts candidate API calls into ordinary text, runs them, and keeps a call only if seeing its result makes the *following* words easier to predict.
- **ToolkenGPT** (slides 33–36, ≈45:12–48:23) gives each tool its own token and learns only that token's embedding.
- **ToolLLM** (slides 38–39, ≈50:44–53:07) scales to more than 16,000 real APIs, with ChatGPT writing both the user requests and the solutions that LLaMA is then trained on.
- **Gorilla** (slides 40–45, ≈56:14–1:01:44) trains on 1,645 API calls from machine-learning model hubs, is trained to cope with bad retrieval, and gives a way to *measure* hallucinated calls.

![Slide 25 — Toolformer: Method](../raw/images/04-tool-use/slide-25.jpg)

*Lecture 4, slide 25: How Toolformer makes its data: sample calls, execute them, keep the ones that help predict the text that follows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Slide 46 compares them:

| | Toolformer | ToolkenGPT | ToolLLM | Gorilla |
| --- | --- | --- | --- | --- |
| A tool call is | text | one new token | a ReAct-style trace | text, API call code |
| What is trained | the model (GPT-J 6B) | embeddings | the model (LLaMA 7B) | the model (LLaMA 7B) |
| Labels come from | self-supervision | ground-truth or synthetic calls | ChatGPT traces | GPT-4 self-instruct |
| Learns *when* to call by | loss filter | embedding | fine-tuning | fine-tuning |
| Learns *what* to pass by | fine-tuning | in-context | fine-tuning | fine-tuning |
| Scale | 5 tools | 234 tools | 16k APIs | 1.6k APIs |

## Describing tools so that any model can call them

New APIs appear every day. If the knowledge of tools is in the weights or in the embeddings, every new tool means more training (≈1:02:30). The alternative is to leave the model alone and put a description of the tool in front of it at runtime (slide 48).

The lecture tells this as three generations (slide 49, ≈1:04:05–1:06:27). A **REST API** is human-facing: its documentation is written for people, and a model has to read it and write each request by hand. **Function calling** describes each tool as a JSON schema the model can read, a concept Yang thinks OpenAI introduced around the summer of 2023 (≈1:08:00). The **Model Context Protocol** (MCP) is one protocol that any application can use to discover and call any server's tools, so the server is written once.

![Slide 49 — Standard Interfaces: Three Generations](../raw/images/04-tool-use/slide-49.png)

*Lecture 4, slide 49: Three generations: written for people, for the model, and for the whole ecosystem. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

![Slide 53 — MCP Architecture: MCP Host, MCP Client, MCP Server](../raw/images/04-tool-use/slide-53.jpg)

*Lecture 4, slide 53: The host opens one client per connection. Four clients here means four open connections, not four users. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

You do not write MCP's JSON by hand (≈1:12:48). The lecture's worked example turns a course's learning management system into an MCP server with a few lines of FastMCP, then asks who should be allowed to call `post_grade` (slides 56–57). Schemas, messages, code and authentication are on [tool interfaces and MCP](tool-interfaces-and-mcp.md).

## Evaluating tool use

The end of the lecture is quick, offered "just as an information for you to know where to look at" (≈1:15:12). Three benchmarks cover widening situations: **BFCL** for function calls, **ToolBench** for chains of real APIs, and **τ-bench** for an agent that talks to a customer while following a policy. The point Yang stresses is the metric. Retrieval is often scored by whether one of $k$ tries succeeds. A customer will not try eight times, so τ-bench introduces $\text{pass}^k$, the chance that *all* $k$ tries succeed (slide 65, ≈1:17:32). See [evaluating tool use](evaluating-tool-use.md).

![Slide 64 — τ-bench: Tool-Agent-User Interaction (Yao et al., 2024)](../raw/images/04-tool-use/slide-64.jpg)

*Lecture 4, slide 64: The agent has a policy, the simulated user has private instructions, and the tools read and write a database. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Slide 70 lists failure modes of tool use for single calls, chains and conversations. It was not discussed in the recording; it is on [evaluating tool use](evaluating-tool-use.md#failure-modes).

## Questions from the room

- *Why are facts in the middle lost?* See above: long-range dependency and position bias (≈14:56).
- *Is RAG the only way to use external knowledge?* It is still the recommended start. Run ablations to check that position bias or injected content is not affecting you (≈16:28).
- *Interfaces between systems used to be type-checked, and now everything is strings. Whose job is it to get the call right, and what about versions of the semantics?* The short answer is that "models suffer from that". A model that can hallucinate a citation can hallucinate a call, and an external type check will then fail (≈28:06–29:38). The answer does not take up versioning separately.
- *Can a model write its own tools?* Yes, and there is research on it. A tool made on the fly brings the same hallucination risks, and the model may only be repeating someone else's tool that it memorized (≈29:38–30:24).
- *Toolformer really executes the calls. How robust is that, if the server may just return cached answers?* The method uses whatever comes back. Yang's own examples are a server that is down and a badly formatted call: you get nothing, or an error, and that is part of the cost. This is why the learning-based approach "may not be the best" (≈40:32–42:06).
- *Is this how modern agents work, switching to a tool in the middle of the output, or does the agent decide between turns?* Toolformer switches in the middle. In today's agentic systems it is "more like" the agent decides that it needs a tool, tries one, and moves to another if it fails, giving trees of tool use (≈43:39–44:25).
- *Why is using several tools in sequence so much harder?* Mainly, Yang thinks, because the space of possible sequences is huge. Also, much of the training data shows only a single call, and long sequences are not well represented (≈49:10–49:57).
- *New tools appear every day. How does anyone know which are worth training on?* Yang defers this, and comes back to it with standard interfaces: retraining for each new tool is costly, so describe the tools instead (≈49:57, ≈1:02:30).
- *Frontier models now hide their reasoning. Can I still distil tool use into a small model?* Yes. Ask the large model to perform a task with a given set of tools and to describe *how*, and train on those steps. This does not touch its internal reasoning (≈53:07–55:26).
