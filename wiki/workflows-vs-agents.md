# Workflows, agents and compound AI systems

**Covered in:** [lecture 1](01-intro-to-agentic-systems.md), 53:48–57:46, [lecture 5](05-frameworks-and-orchestration.md), 3:59–6:18 and 1:07:39–1:09:10, and [lecture 6](06-agent-design-patterns.md), 3:09–6:17. Slide numbers are lecture 1's unless marked.

A **compound AI system** is an LLM plus other components. Workflows and agents are both compound systems. What separates them is one question: **who decides the steps?** (slide 56, ≈55:24)

- In a **workflow**, code fixes the steps. The LLM fills them in. Examples are Agentless and AlphaCode 2.
- In an **agent**, the LLM decides the steps while it runs. The example is SWE-agent.

Lecture 15 compares [eight coding systems](coding-agent-scaffolds.md) of both kinds, and says why agents won there.

![Slide 56 — Workflows vs. Agents: Who Decides the Steps?](../raw/images/01-intro-to-agentic-systems/slide-56.jpg)

*Lecture 1, slide 56: The black curve is human contestants; the marked points are AlphaCode and AlphaCode 2. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Fixed steps can go a long way

A workflow is not a weaker agent. AlphaCode 2 generates up to a million candidate solutions with fine-tuned models, runs them with a code-execution module, then filters and scores them. No model decides what to do next, and yet the system does better than 87% of human contestants, against an estimated 46% for the first AlphaCode (slide 56, ≈56:58–57:46).

The distinction comes back in lecture 3. A classic RAG pipeline always retrieves once and then answers, which is a workflow. [Agentic RAG](agentic-rag.md) lets the model decide whether to search, what to search for and when to stop.

## A spectrum, and how to choose

Lectures 5 and 6 draw the same distinction as a spectrum of where the control flow lies: a single model call, then a workflow, then an agent (lecture 6, slide 9). Moving toward agents buys flexibility and costs predictability. Agents are also harder to evaluate and optimize (lecture 6, ≈4:45).

![Slide 10 — Where does the control flow lie?](../raw/images/06-agent-design-patterns/slide-10.jpg)

*Lecture 6, slide 10: A sketch, not data: predictability falls as agency grows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

| | Workflow | Agent |
| --- | --- | --- |
| Control flow | code | the LLM |
| Adaptation | fixed branches, routes and loops | chooses the next step from what it observes |
| Best fit | clear, repeatable structure | exploration and flexible decisions |
| Example | classify a support ticket, retrieve the policy, draft a reply | resolve the ticket by investigating with tools |

(Lecture 6, slide 12.) The advice in lecture 5 is to keep it simple. A narrow task, such as putting the events in your email on your calendar, suits a workflow. An open-ended one, such as managing your calendar, may need an agent. With a lot of data for a task, a single trained model may even be the better fit (lecture 5, slide 124, ≈1:07:39–1:09:10). Real systems often combine them.

The common ways to build a workflow are on [workflow patterns](workflow-patterns.md), and the code is on [DSPy](dspy.md) and [LangGraph](langgraph.md).

## Three layers of agent engineering

Whatever the components, the work falls into three layers (slide 55, ≈54:35):

- **The system**: architecture, which components there are and how they connect.
- **The data**: training examples, demonstrations and context.
- **The evals**: how you know it works, including the metric.

Yang presents this as a debugging aid as well as an organizing scheme: when an agent does something wrong, ask first which layer the fault is in. Lecture 5 calls them the three pillars, and adds that you can build an agent with only the first but need all three to *engineer* one (lecture 5, slides 10–12, ≈2:26–3:13).
