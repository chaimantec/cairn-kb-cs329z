# Agent architecture: the components of an agent

**Covered so far in:** [lecture 1](01-intro-to-agentic-systems.md) (the anatomy) and [lecture 2](02-llms-for-builders.md) (the LLM core). Slide numbers on this page are lecture 1's unless it says otherwise. How real systems put these parts together is on [agent harnesses](agent-harnesses.md).

An LLM agent is a language model run in a loop with an environment. The model reads what has happened so far, decides on an action, the action changes something outside the model, and the result comes back as new text. Everything else in the design supports that loop.

## Reading the parts off a trace

Lecture 1 derives the components from one example instead of listing them (slide 29, ≈21:52). In a ReAct trace from a simulated household, the agent has to find a pepper shaker and put it in a drawer. It writes `Think[...]` lines, `Act:` lines, and receives `Obs:` lines. Each kind of line belongs to a component:

- The **LLM core** is the model that produces the text.
- **Planning and reasoning** is what happens in `Think[...]`, where the agent works out what to do next.
- **Memory** is the trace so far, which the model reads at each step.
- **Tools** are what the `Act:` lines call.
- The **environment** is whatever answers with `Obs:`.

![Slide 29 — Anatomy of an Agent](../raw/images/01-intro-to-agentic-systems/slide-29.jpg)

*Lecture 1, slide 29: Each kind of line in the ReAct trace (left) maps to one component (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## The component diagram

Slide 30 arranges these as a block diagram (≈23:25). Planning and memory feed the LLM core. The core uses tools such as retrieval, a calculator, code or search. Tools produce agent actions: a tool call, an interaction, or a response to the user. An action *acts* on the environment, which may be a desktop, a browser, a mobile app, a game or a database, and the core *observes* the result.

![Slide 30 — Agents: Key Components](../raw/images/01-intro-to-agentic-systems/slide-30.png)

*Lecture 1, slide 30: The component diagram the whole lecture is organized around. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Two cautions come with the diagram. Yang asks students not to over-read the arrows, since the diagram is only one way to draw an agent and is meant to illustrate the process (≈25:46). The decomposition is also not the only one. Slide 31 shows two others:

- **Lilian Weng's** version puts the agent in the middle of memory (short-term and long-term), planning (reflection, self-criticism, chain of thought, subgoal decomposition), tools and action.
- **Cognitive Language Agents** (Sumers and Yao) puts a memory next to the language model, with *retrieval* moving information from memory to the model, *learning* moving it back, and *reasoning* as the model acting on itself.

![Slide 31 — Similar Definitions of Agents](../raw/images/01-intro-to-agentic-systems/slide-31.jpg)

*Lecture 1, slide 31: Two other ways of dividing an agent into parts: Weng (left) and Cognitive Language Agents (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

After walking through every box, the lecture shows the same diagram again as the "skeleton of an agent" (slide 53). Yang's point is that every agent is a version of it, and that agents differ in how each box is implemented (≈50:41).

![Slide 53 — Putting It All Together: Skeleton of an Agent](../raw/images/01-intro-to-agentic-systems/slide-53.png)

*Lecture 1, slide 53: The full skeleton: the same diagram with every component now explained. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Where each component is explained

- LLM core: how the model generates text, what limits its context and what inference costs are in [lecture 2](02-llms-for-builders.md), which circles this box on its own copy of the diagram (lecture 2, slide 150).
- Planning and reasoning: [reasoning in agents](reasoning-in-agents.md).
- Memory: [agent memory](agent-memory.md) and [memory architectures](memory-architectures.md).
- Tools: [tool use](tool-use.md), with retrieval as its own subject in [lecture 3](03-retrieval-augmented-generation.md).
- What enters the model at each step: [context engineering](context-engineering.md).
- What an agent needs in order to start on its own (a trigger, an interrupt gate and feedback): [proactive agents](proactive-agents.md#the-parts-of-a-proactive-agent), from lecture 16.

Whether something deserves to be called an agent at all, as opposed to a fixed pipeline containing an LLM, is the subject of [workflows and agents](workflows-vs-agents.md).
