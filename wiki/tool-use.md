# Tool use, function calling and MCP

**Covered in:** [lecture 4](04-tool-use.md), the course's full lecture on tool use, with an introduction in [lecture 1](01-intro-to-agentic-systems.md), 46:48–50:41 and 58:31–1:00:50, and a point about formats in [lecture 2](02-llms-for-builders.md), 1:09:15–1:10:00. Slide numbers on this page are lecture 1's unless marked.

This page is the overview. The details are on [learning to use tools](learning-to-use-tools.md), [tool interfaces and MCP](tool-interfaces-and-mcp.md), [evaluating tool use](evaluating-tool-use.md), and [actions as code](code-actions-and-planning.md).

A tool is anything outside the model that it can call: a calculator, a search engine, an API, a shell. Tools give a model facts it was never trained on, operations it performs unreliably, and access to things it cannot otherwise reach, such as a database or the current time (lecture 4, slide 18). Lecture 4 defines a tool as a *function interface* to a program that runs *externally*: the model only writes the call, as text, and something else executes it (lecture 4, slide 19).

## Toolformer: a model that writes its own calls

Toolformer trains a language model to decide *which* API to call, *when*, with *what arguments*, and how to use the result (slide 51, ≈46:48). The call sits inside the text the model is writing:

> Out of 1400 participants, 400 (or [Calculator(400 / 1400) → 0.29] 29%) passed the test.

![Slide 51 — Toolformer: LLMs can teach themselves to use tools](../raw/images/01-intro-to-agentic-systems/slide-51.jpg)

*Lecture 1, slide 51: What Toolformer learns (left) and four texts with API calls written inline (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

It uses five tools: a calculator, a question-answering system, a search engine, a translation system and a calendar. How the training data is made, and how useful calls are told from useless ones, is on [learning to use tools](learning-to-use-tools.md#toolformer-keep-the-calls-that-help).

## Gorilla: thousands of APIs

Toolformer's five tools are a very limited set. Gorilla tries to teach a model to use thousands of APIs (slide 52, ≈48:23). Its dataset has 1,645 API calls from TorchHub, TensorFlow Hub and HuggingFace, expanded by self-instruction into 16,450 instruction–API pairs and used to train a 7B model. At inference it can work zero-shot, or a retriever can first find the relevant API documentation.

![Slide 52 — Gorilla: LLMs connected with massive APIs (Patil et al., 2023)](../raw/images/01-intro-to-agentic-systems/slide-52.jpg)

*Lecture 1, slide 52: Left: how Gorilla is trained and used. Right: accuracy against hallucination; upper left is better. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

The slide's two scatter plots put hallucination against accuracy. Zero-shot, Gorilla is alone in the good corner, at about 72% accuracy and 8% hallucination. With a BM25 retriever supplying documentation, GPT-3.5, at about 37% and 6%, is close to Gorilla, at about 33% and 5%. (Values are read off the plots.) Lecture 4 explains how a hallucinated call is detected, and compares Gorilla with ToolkenGPT and ToolLLM: see [learning to use tools](learning-to-use-tools.md).

## Anatomy of a tool call

A single call has four stages (slide 58, ≈58:31):

| Stage | What happens | Example: "What does test.py contain?" |
| --- | --- | --- |
| Select | choose a tool from the schemas in context | `read_file` |
| Arguments | fill typed fields from the task | `{"path": "test.py"}` |
| Validate | check the schema, possibly with constrained decoding | `path: string` |
| Execute | run in a sandbox and return the result to the context | `def add(a, b): …` |

The first stage explains why tool descriptions cost context, and why [too many tools can hurt](context-engineering.md#avoid-bloat). The third is where [structured output](structured-output.md) comes in: lecture 2 makes the point that if the surrounding program cannot parse the call, the tool is never run (≈1:10:00). Lecture 2 also notes that formats vary widely in practice, and that having the model write code or shell commands is perhaps the most common way and maybe the most effective (≈1:09:15).

## Model Context Protocol (MCP)

MCP is a standard protocol between AI applications and the systems they use (slide 59, ≈1:00:03). On one side are chat interfaces, code editors and other AI applications; on the other are databases and file systems, development tools such as Git, and productivity tools such as Slack. With one shared protocol, a tool does not need a separate integration for every application. Its messages, a worked example and authentication are on [tool interfaces and MCP](tool-interfaces-and-mcp.md).

![Slide 59 — Model Context Protocol (MCP)](../raw/images/01-intro-to-agentic-systems/slide-59.jpg)

*Lecture 1, slide 59: One protocol in the middle replaces a custom integration for every pair. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## When tools go wrong

Lecture 1's safety examples are mostly tool-use failures: a shopping agent that searched stores in Iowa without asking where the user lived, and an assistant that emailed a private calendar entry to a manager. They are on [agent reliability and safety](reliability-and-safety.md). Lecture 4 lists failure modes for single calls, chains of calls and conversations: see [evaluating tool use](evaluating-tool-use.md#failure-modes).
