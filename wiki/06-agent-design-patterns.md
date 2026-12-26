# Lecture 6 — Agent Design Patterns and Scaffolds

**Lecturer:** Michael Ryan · Mon Oct 12, 2026 ·
[video](https://www.youtube.com/watch?v=JC_pLC5EX_w) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) ·
[slide text](../raw/slides/06-agent-design-patterns.md) ·
[transcript](../raw/transcripts/06-agent-design-patterns.md)

Software engineering has long had design patterns, named solutions to problems that keep coming back. This lecture collects the ones for agent systems: five patterns for workflows, a line of patterns for how an agent reasons and acts, and five for managing its context. It ends by reading a real harness, Pi, in those terms. The caution at the start is a quotation from Martin Fowler: "Patterns are half-baked—meaning you always have to finish them yourself and adapt them to your own environment" (slide 4, ≈0:51).

Slide N here is page N of the PDF.

## Workflows and agents, again

In a workflow the control flow is in the code. In an agent it is in the model (slides 9–12, ≈3:09–6:17). That makes workflows more predictable and agents more adaptable. Classifying a support ticket, looking up the policy and drafting a reply is a workflow. Actually *resolving* the ticket, by investigating with tools, needs an agent. Real systems often combine the two. See [workflows and agents](workflows-vs-agents.md).

![Slide 10 — Where does the control flow lie?](../raw/images/06-agent-design-patterns/slide-10.jpg)

*Lecture 6, slide 10: A sketch, not data: predictability falls as agency grows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 11 — Workflows vs Agents (Example)](../raw/images/06-agent-design-patterns/slide-11.jpg)

*Lecture 6, slide 11: Left, a workflow with one branch. Right, an agent: a loop between the model and its tools. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Five workflow patterns

The taxonomy comes from Anthropic's post "Building effective agents" (slides 14–20, ≈6:17–14:45):

- **Prompt chaining** splits a task into steps, each a separate call.
- **Routing** classifies the input and sends it to a suitable model or prompt.
- **Parallelization** runs calls side by side, either on different parts of the work or on the same input for a vote.
- **Orchestrator-workers** has a model decide at run time which subtasks exist, and hands them out.
- **Evaluator-optimizer** has one model produce, another criticize, and repeats.

Real systems are compositions (slide 21). The lecture takes apart **STORM**, which writes Wikipedia-style articles and contains four of the five, and **Archon**, which *searches* for a good composition automatically (slides 22–29, ≈14:45–32:42). Diagrams and details are on [workflow patterns](workflow-patterns.md).

![Slide 24 — Example: STORM (workflow patterns marked)](../raw/images/06-agent-design-patterns/slide-24.jpg)

*Lecture 6, slide 24: STORM's outline stage with its patterns marked. The label for the evaluator loop says "approximately". [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## How an agent reasons and acts

What remains to design in an agent, besides its tools, is *how* the model reasons and interacts with the environment (slide 32, ≈33:28). Each paper here contributes one insight (slide 54, ≈54:25):

| Pattern | Insight | In today's agents |
| --- | --- | --- |
| ReAct | reason before acting | still the base of most agents |
| Reflexion | self-reflection helps | largely built into the reasoning of the models |
| CodeAct | code is a good form for actions | models write programs that call tools |
| ReWOO, LLMCompiler | plan first, then execute | parallel tool calls and generated code; planning still matters |

**ReAct** is "chain of thought for agents": a thought before each action (slides 33–36, ≈33:28–37:22). **Reflexion** turns an evaluation of past attempts into memory for the next one (slides 37–40, ≈37:22–40:30). The lecture then shows its limits. Asked to review their own answers with no outside information, models got *worse* (slide 41, ≈40:30–42:02). Giving the reviewer tools, as **CRITIC** does, is what helps (slide 42, ≈44:21). These are on [reasoning in agents](reasoning-in-agents.md).

![Slide 34 — ReAct: Reason + Act](../raw/images/06-agent-design-patterns/slide-34.jpg)

*Lecture 6, slide 34: The same question answered four ways. Only ReAct, at the right, reaches the correct answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 42 — CRITIC (2024)](../raw/images/06-agent-design-patterns/slide-42.jpg)

*Lecture 6, slide 42: Right: checking with tools (dark orange) improves the answers; checking without them (light orange) barely does. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

**CodeAct** has the agent write a program instead of one JSON call at a time (slides 43–46, ≈45:10–48:14). **ReWOO** and **LLMCompiler** plan all the calls first and then run them like a workflow (slides 47–52, ≈49:01–53:38). Ryan's view is that writing code has largely superseded separate plan graphs, while planning itself remains important. These are on [actions as code, and planning](code-actions-and-planning.md).

![Slide 45 — Code Actions](../raw/images/06-agent-design-patterns/slide-45.jpg)

*Lecture 6, slide 45: One program replaces a long series of single tool calls. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Managing the context

Something has to assemble the model's input before each call. Two principles guide it (slide 59, ≈57:33–58:19). **Focus the context**: keep only what the current task needs. **Preserve continuity**: do not lose requirements, goals, constraints and progress, and keep the KV cache valid where you can.

![Slide 56 — Agents: Context](../raw/images/06-agent-design-patterns/slide-56.jpg)

*Lecture 6, slide 56: A context manager sits around every call to the model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

There are five patterns (slide 61, ≈59:07–1:10:42):

- A **persistent event log** records everything that happened, and the input is rebuilt from it each time.
- **Memory offloading** stores facts outside the window.
- **Compaction** summarizes old turns.
- **Observation masking** cuts old tool outputs, which take up most of the tokens.
- **Context isolation** gives a sub-agent its own window, or discloses instructions only when needed.

They can all be used together (slide 71). See [context management patterns](context-management-patterns.md).

![Slide 67 — Observation Masking](../raw/images/06-agent-design-patterns/slide-67.jpg)

*Lecture 6, slide 67: Three ways to treat the same history: keep it all, mask old observations, or summarize old turns. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Case study: Pi

Pi is a deliberately minimal harness: four tools by default, a ReAct loop, history kept as a tree, compaction, skill files, and no safety checks at all (slides 76–83, ≈1:11:29–1:15:17). It is described on [agent harnesses](agent-harnesses.md#pi-in-detail). Asked why something so simple is so good, Ryan answers that the underlying models have become good enough to make elaborate machinery unnecessary, though he thinks the lack of safeguards is a real weakness (≈1:15:17).

## Questions from the room

- *Is there anything you do not need to customize every time?* The area is young, but the ReAct pattern has persisted, and MCP is becoming a common way to provide tools (≈2:22–3:09).
- *How do you compare multi-agent systems fairly?* Decide what you care about first. If cost matters, look at the trade-off curve of cost against accuracy (≈20:14–21:00).
- *Are LLMs good at ranking?* For a few items, yes. For 1,000 items, no (≈28:01–28:47).
- *Reflection is now inside the model, where I cannot see it. What does that mean for my project?* You can choose a model without reasoning and add reflection yourself, but in general he recommends relying on reasoning models. Build the benchmark first, then try variants and remove components to see what helps (≈42:48–44:21).
- *When the agent writes code, how do you avoid exposing too many tools?* Progressive disclosure: reveal tools only when they are needed (≈48:14–49:01).
- *How does LLMCompiler replan?* In a simple loop: if an external check says the task failed, it makes a new plan and tries again (≈53:38).
- *How are skills different from tools?* A tool acts on the environment. A skill adds instructions to the context, and the agent still has to call tools to carry them out (≈1:09:10–1:09:56).
- *Can I save money with a weaker model and a better harness?* Yes. The best models need only a simple harness, while weaker ones need a better one, so it is a trade-off to test (≈1:15:17–1:16:03).

Questions about STORM and Archon are on [workflow patterns](workflow-patterns.md#questions-from-the-room).
