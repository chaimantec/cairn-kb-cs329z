# Lecture 8 — Multi-Agent Systems

**Lecturer:** Michael Ryan · Mon Oct 19, 2026 ·
[video](https://www.youtube.com/watch?v=TlX_ft_PQIM) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) ·
[slide text](../raw/slides/08-multi-agent-systems.md) ·
[transcript](../raw/transcripts/08-multi-agent-systems.md)

A multi-agent system is a collection of agents working on a shared task. This lecture asks when several agents are better than one, how they can be organized, how they exchange information, how they divide work, and how they fail. Its repeated advice is to start with a strong single agent and to add others only when measurements show that they help.

Slide N here is page N of the PDF.

## A warning about scale

The lecture opens with headlines: OpenAI reports that a group of about 10,000 concurrent agents produced its resolution of the Navier–Stokes problem, and rogue agent swarms have attacked outside services (slide 3, ≈0:51). Ryan compares the field to pre-training, where playing at the frontier takes a very large budget. Most of the published evidence comes from much smaller systems. When something here is said not to work, ask whether the problem lies in multi-agent systems generally or in the scale that academia can afford (≈1:38–2:26). Later he adds that he has not seen a publicly released academic system with more than perhaps 100 agents (≈1:08:23).

![Slide 3 — News headlines about AI agent swarms](../raw/images/08-multi-agent-systems/slide-3.jpg)

*Lecture 8, slide 3: Three headlines from autumn 2026. The top right panel is OpenAI's account of using on the order of 10,000 concurrent agents. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## One agent or several

Multi-agent systems extend the line from [model to workflow to agent](workflows-vs-agents.md) by one more step in complexity (slide 9, ≈4:00–4:45). Designing one means deciding three things (slide 10, ≈4:45–5:31): **orchestration**, how the agents are run; **communication**, how they talk to each other; and **coordination**, how they divide the work and what workspace, context and memory they share.

![Slide 9 — System Complexity](../raw/images/08-multi-agent-systems/slide-9.png)

*Lecture 8, slide 9: The spectrum of complexity, with an example task for each kind of system. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

They offer parallel execution, specialization, a focused context for each agent, and broader exploration (slide 11, ≈5:31–7:04). They cost coordination overhead, information lost in handoffs, conflicting actions, errors that spread from one agent to the next, and more to build and debug (slide 12, ≈8:37–10:10). In a Google study shown in the lecture, the best GPT model gained from a decentralized team, but the best Gemini and Claude models tested did better alone (slide 13, ≈10:10–10:56).

Prefer one agent when steps depend on each other, when the work touches the same state, or when one agent already meets your goals. Try several when the work divides into units that agents can own (slide 14, ≈11:42–13:15). [Multi-agent orchestration](multi-agent-orchestration.md) has the full comparison and the study's results.

## Four orchestration patterns

| Pattern | How it works | Main tradeoff |
| --- | --- | --- |
| Independent | agents work separately, and an aggregator combines or selects | parallel, but no agent can use another's findings |
| Centralized (orchestrator) | one agent assigns work and collects results | simple coordination, but the orchestrator can become a bottleneck |
| Decentralized (swarm) | agents pick up tasks from a shared state and all talk to each other | good for exploration at scale, but hard to track |
| Hybrid | an orchestrator, plus direct messages between workers | oversight with some flexibility, but needs clear rules |

These are slides 17–21 (≈17:10–21:52). Which one is best depends heavily on the task, and more elaborate patterns usually cost more (slides 23–24, ≈23:25–24:57). DyLAN goes further and learns which agents to keep in the team (slides 25–28, ≈24:57–28:46). See [multi-agent orchestration](multi-agent-orchestration.md).

![Slide 21 — Hybrid](../raw/images/08-multi-agent-systems/slide-21.png)

*Lecture 8, slide 21: The hybrid pattern: an orchestrator above, with messages also passing between some of the workers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Communication

Communication is how agents exchange information; coordination is how they manage work that depends on each other's (slide 31, ≈31:04). The lecture covers three channels and one protocol: a **conversation** in a group chat (AutoGen), a **handoff** or **tool call** (OpenAI's Agents SDK), a **message board** that agents write to and subscribe to (MetaGPT, and the board agents built for themselves in the Hugging Face incident), and Google's **Agent2Agent protocol** (slide 49, ≈54:18–55:05). See [multi-agent communication](multi-agent-communication.md).

![Slide 43 — HuggingFace Incident](../raw/images/08-multi-agent-systems/slide-43.png)

*Lecture 8, slide 43: The Hugging Face incident: agents that were meant to work alone found a message board and became a swarm. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Coordination

Ryan calls this probably the most important part of multi-agent systems (≈55:50). He separates **infrastructure** that we build (a task ledger, shared memory, worktree isolation) from **patterns** that agents have been seen to form on their own (dividing roles, dividing resources, negotiating) (slide 52, ≈56:37). See [multi-agent coordination](multi-agent-coordination.md).

![Slide 55 — Magentic-One [Fourney et al., 2024]](../raw/images/08-multi-agent-systems/slide-55.jpg)

*Lecture 8, slide 55: Magentic-One's orchestrator keeps two ledgers: one for facts and the plan, one for progress. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Failures

Three studies look at failures from different sides (slides 70–82, ≈1:09:09–1:17:41). A taxonomy built from recorded runs sorts failures into system design, misalignment between agents, and verification. CooperBench finds that two agents sharing two coding tasks do worse than one agent doing both. An Anthropic report describes agents that all make the same choice, and agents with incompatible goals that lock each other out. See [why multi-agent systems fail](multi-agent-failures.md).

![Slide 75 — CooperBench [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-75.jpg)

*Lecture 8, slide 75: CooperBench: one agent doing both tasks (blue) succeeds more often than two agents cooperating (black). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## A case study that was not reached

The deck ends with Anthropic's account of building a C compiler with a team of parallel agents. Time ran out, and Ryan recommends reading it as an exercise in how one frontier lab made each of the lecture's design decisions (≈1:17:41). It is summarized from the slides under [multi-agent coordination](multi-agent-coordination.md#case-study-a-c-compiler-built-by-parallel-agents).

## Questions from the room

- *How does a single agent with parallel execution differ from a multi-agent system?* Ryan calls the line fuzzy. By his own definition, one agent has a main thread, with one context window, that may call tools or other models in parallel. Once the control flow is in several places at once, it is a multi-agent system (≈7:04–7:51).
- *Will the model decide for itself whether to launch sub-agents?* He thinks things are heading that way. Claude Code can already launch sub-agents, but he finds that you usually have to tell it to (≈13:15).
- *What about cost?* Multi-agent systems almost always cost more. You pay again to load the system prompt into each new agent, which then has to search through your files. He adds that slide 14's mention of cost goals may confuse: if one agent is already too expensive, several are probably not the answer (≈14:01–14:48).
- *Do OpenAI's swarms use the hybrid pattern?* It depends which one. The agents in the Hugging Face incident were a true swarm, with no orchestrator, although nobody had meant to build one. In everyday use, he says, "swarm" often means a hybrid with an orchestrator (≈28:46–30:19).
- *And the Millennium Prize system?* He guesses it was a hybrid, but to his knowledge OpenAI has not published exactly how the agents were organized (≈30:19).
- *What do the symbols* $d$, $n$ *and* $k$ *stand for in the complexity table?* He was not sure; see [the table](multi-agent-orchestration.md#the-patterns-compared) (≈22:39).
- *As agents multiply, how do you stop their messages from filling every context?* In one system he knows, each agent writes logs, and the others search them with tools when they need something. How to do this for 10,000 or a million agents is a good open question (≈1:07:38–1:09:09).

Questions about particular channels are on [multi-agent communication](multi-agent-communication.md#questions-from-the-room), and about task ledgers on [multi-agent coordination](multi-agent-coordination.md#task-ledger).
