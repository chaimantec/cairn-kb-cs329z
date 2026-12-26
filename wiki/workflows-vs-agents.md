# Workflows, agents and compound AI systems

**Covered so far in:** [lecture 1](01-intro-to-agentic-systems.md), 53:48–57:46. Slide numbers are lecture 1's. The course returns to this in its lecture on agent design patterns, which this knowledge base does not cover yet.

A **compound AI system** is an LLM plus other components. Workflows and agents are both compound systems. What separates them is one question: **who decides the steps?** (slide 56, ≈55:24)

- In a **workflow**, code fixes the steps. The LLM fills them in. Examples are Agentless and AlphaCode 2.
- In an **agent**, the LLM decides the steps while it runs. The example is SWE-agent.

![Slide 56 — Workflows vs. Agents: Who Decides the Steps?](../raw/images/01-intro-to-agentic-systems/slide-56.jpg)

*Lecture 1, slide 56: The black curve is human contestants; the marked points are AlphaCode and AlphaCode 2. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Fixed steps can go a long way

A workflow is not a weaker agent. AlphaCode 2 generates up to a million candidate solutions with fine-tuned models, runs them with a code-execution module, then filters and scores them. No model decides what to do next, and yet the system is estimated to do better than 87% of human contestants, against 46% for the first AlphaCode (slide 56).

The distinction comes back in lecture 3. A classic RAG pipeline always retrieves once and then answers, which is a workflow. [Agentic RAG](agentic-rag.md) lets the model decide whether to search, what to search for and when to stop.

## Three layers of agent engineering

Whatever the components, the work falls into three layers (slide 55, ≈54:35):

- **The system**: architecture, which components there are and how they connect.
- **The data**: training examples, demonstrations and context.
- **The evals**: how you know it works, including the metric.

Yang presents this as a debugging aid as well as an organizing scheme: when an agent does something wrong, ask first which layer the fault is in.
