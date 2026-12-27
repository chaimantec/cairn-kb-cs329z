# Lecture 1 — Intro to Agentic Systems

**Lecturer:** Diyi Yang (with introductions by Michael Ryan and John Yang) · Wed Sep 23, 2026 ·
[video](https://www.youtube.com/watch?v=DGI4vucR71w) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) ·
[slide text](../raw/slides/01-intro-to-agentic-systems.md) ·
[transcript](../raw/transcripts/01-intro-to-agentic-systems.md)

This lecture sets up the vocabulary for the whole course. It traces the word "agent" from its Latin root to the agents of 2026, takes one
ReAct trace apart into five components (LLM core, planning and reasoning, memory, tools, environment), draws the line
between a workflow and an agent, and ends with the open problems: reliability, training, long horizons, safety and
evaluation. The stated learning objective is to "get familiar with an agent loop on top of LLMs, key components of
agents, and open problems about agent training and eval" (slide 17).

Course rules, grading and compute credits are on the [course logistics](course-logistics.md) page.

## Use AI to learn, not to skip learning

The logistics section closes with two studies (≈5:27–7:03). In the first, of 26,811 pupils aged 12–18, pupils using AI
scored higher on homework and worse on exams (slide 14). In the second, an Anthropic experiment on coding with AI
assistance, the AI group's quiz scores were clearly lower: approximately 50% against 65%, p = 0.010 (slide 15). Yang also
says the task time "actually decreased" with AI. The slide shows approximately 23 against 24.7 minutes, but with
p = 0.391, so that half of the result is not statistically significant. Her conclusion is about the course: use AI "to
learn how to learn."

![Slide 14 — Homework scores versus exam scores for pupils using AI](../raw/images/01-intro-to-agentic-systems/slide-14.jpg)

*Lecture 1, slide 14: Homework scores rise for pupils using AI (top), while exam scores fall (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 15 — How AI assistance impacts coding speed and skill formation](../raw/images/01-intro-to-agentic-systems/slide-15.jpg)

*Lecture 1, slide 15: Left: task time, where the error bars overlap. Right: quiz score, clearly lower with AI. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

[Learning with AI](learning-with-ai.md) sets these studies beside Andrew Ng's view that chatbots are "terrible for learning".

## A short history of agents

**Before 1990.** "Agent" comes from the Latin *agens*, "one who acts". (Slides 19–20 date it to the late 15th century;
Yang says 14th.) The first indexed AI use is Hewitt, Bishop and Steiger's 1973 ACTOR paper, in which each actor waits for
a message and does what the message says (≈8:38). The Contract Net Protocol (1980) has agents negotiate over tasks, and
Marvin Minsky's *Society of Mind* (1986) has groups of subagents work together, which Yang calls an early form of
multi-agent orchestration (slide 20, ≈9:24).

**The 1990s.** Definitions multiply. Wooldridge and Jennings (1995) define an agent by autonomy, social ability,
reactivity and proactivity. Russell and Norvig's textbook (1995) gives the most familiar one: "anything that perceives
through sensors and acts through actuators" (slide 21).

**The reinforcement learning era.** An agent takes an action $A_t$, and the environment returns a reward and a new state
(slide 22, ≈10:11). DQN learned to play Atari games, and Yang says AlphaGo and OpenAI Five reached superhuman performance in Go and Dota 2 (≈10:58), but each system was
trained for one task.

![Slide 22 — History of Agents: the RL Era](../raw/images/01-intro-to-agentic-systems/slide-22.jpg)

*Lecture 1, slide 22: The agent-environment loop (left) and DQN on Atari, AlphaGo and OpenAI Five. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**The LLM era.** What changed was the arrival of large language models. Yang thinks their first impressive capability was in-context learning: GPT-3 could do a task from a description and a few examples, with
no gradient update (slide 23, ≈11:45). Two more capabilities followed (slide 24). Chain-of-thought prompting showed that
models can reason step by step. WebGPT and MRKL showed that they can use tools; MRKL routes a request to an outside expert
such as a weather API or a calculator. Yang calls these two, reasoning and tool use, the prerequisites for agents
(≈13:19).

![Slide 23 — History of Agents: the LLM Era](../raw/images/01-intro-to-agentic-systems/slide-23.jpg)

*Lecture 1, slide 23: The Transformer (left) and GPT-3 translating from a few examples in the prompt (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 24 — What LLMs Made Possible: Reasoning and Tool Use](../raw/images/01-intro-to-agentic-systems/slide-24.jpg)

*Lecture 1, slide 24: Chain-of-thought prompting and WebGPT (left); MRKL routing a request to expert modules (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**The emergence of "agents"** (slide 25, ≈14:04). ReAct (October 2022) joined reasoning and acting in a loop. ChatGPT
arrived in November 2022 and GPT-4 on March 14, 2023. Within about two weeks came BabyAGI (March 28), which writes and
works through its own task list, and AutoGPT (March 30), which connected GPT-4 to tools and kept going without a person
typing each prompt. Yang's verdict: "none of them actually really worked very well," but they made people see what was
possible.

![Slide 25 — The Emergence of "Agents"](../raw/images/01-intro-to-agentic-systems/slide-25.jpg)

*Lecture 1, slide 25: From ReAct to AutoGPT in six months, with a ReAct trace and the BabyAGI task loop. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**Since then both the models and the agents have improved.** The base models improved from GPT-3 to GPT-4 to GPT-5 until some
benchmarks saturated and harder ones replaced them (slide 26). On SWE-bench Verified, the best score rose from about 31%
in late 2024 to over 80% by spring 2026 (slide 27). Newer charts plot accuracy against API cost, because people have started
to pay attention to efficiency as well (≈17:55–18:43). See [test-time scaling](test-time-scaling.md).

![Slide 26 — LLMs Getting Better: Model Capability](../raw/images/01-intro-to-agentic-systems/slide-26.jpg)

*Lecture 1, slide 26: Benchmark accuracy by model generation; harder benchmarks take over after GPT-4. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 27 — Agents Getting Better: Agentic Capability](../raw/images/01-intro-to-agentic-systems/slide-27.jpg)

*Lecture 1, slide 27: Agent benchmark scores over time (left) and against API cost (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## What an agent is made of

The lecture's method is to read one trace and name its parts. In a household task from the ReAct paper, the agent must
find a pepper shaker and put it in a drawer (slide 29, ≈21:52):

| In the trace | Component |
| --- | --- |
| the model producing the text | LLM core |
| `Think[...]` | planning and reasoning |
| everything above the current step | memory |
| `Act:` go to cabinet 1, take the pepper shaker | tools |
| `Obs:` what comes back | environment |

![Slide 29 — Anatomy of an Agent](../raw/images/01-intro-to-agentic-systems/slide-29.jpg)

*Lecture 1, slide 29: Each kind of line in the ReAct trace (left) maps to one component (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Slide 30 draws these as one diagram: planning and memory feed the LLM core, the core uses tools, tools produce actions,
actions change the environment, and observations return to the core. Yang warns not to read too much into the arrows
(≈25:46) and says the breakdown is not unique; slide 31 shows two others, Lilian Weng's and the Cognitive Language Agents
framework, with largely the same parts under different names. The full treatment is in
[agent architecture](agent-architecture.md).

![Slide 30 — Agents: Key Components](../raw/images/01-intro-to-agentic-systems/slide-30.png)

*Lecture 1, slide 30: The component diagram the whole lecture is organized around. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 31 — Similar Definitions of Agents](../raw/images/01-intro-to-agentic-systems/slide-31.jpg)

*Lecture 1, slide 31: Two other ways of dividing an agent into parts: Weng (left) and Cognitive Language Agents (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

### Planning and reasoning

For an agent, reasoning means "internal actions that update the agent's own state" (slide 33). It helps because mapping
an observation straight to an action is hard: "salt is out" followed by "turn right" makes no sense until the agent says
that it wants soy sauce and the cabinet is on the right (slide 34, ≈29:40). Yang gives two benefits. The reasoning can
generalize to similar situations, and it lets a person see why the agent acted. She also cautions that a chain of thought
may not be faithful to what actually happens inside the model (≈28:53).

![Slide 33 — Reasoning and Planning](../raw/images/01-intro-to-agentic-systems/slide-33.jpg)

*Lecture 1, slide 33: What reasoning means for humans, LLMs and agents, with two chain-of-thought examples. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

The lecture then walks through the main techniques:

- **ReAct** interleaves thoughts, actions and observations. On a HotpotQA question it recovers from a failed search,
  where answering directly and reasoning without acting both fail (slides 35–36, ≈31:10).
- **Self-consistency** samples several reasoning paths and takes the majority answer (slide 38, ≈34:18).
- **Reflexion** has the agent write feedback to itself after a failed attempt and use it on the next (slides 39–40,
  ≈35:05).
- **Multi-agent debate** has several copies answer, read each other's answers and revise (slides 41–42, ≈40:38).
- **An orchestrator** splits a task among specialized agents, as in Microsoft's Magentic-One (slide 43, ≈42:10).

![Slide 39 — Reflexion: agents reflect via natural language feedback](../raw/images/01-intro-to-agentic-systems/slide-39.jpg)

*Lecture 1, slide 39: The Reflexion loop (left) and two worked examples of a failed attempt, a written reflection and a corrected attempt (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 43 — Coordinate with Orchestrator](../raw/images/01-intro-to-agentic-systems/slide-43.jpg)

*Lecture 1, slide 43: Six steps handed by the orchestrator to four different specialists. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

In the ReAct paper's failure analysis, hallucination accounts for 56% of chain-of-thought's failures and 0% of ReAct's,
while reasoning errors account for 47% of ReAct's and 16% of chain-of-thought's (slide 37). When a student asks how
hallucination can be 0 while reasoning errors are high, Yang answers that an agent can fail in several ways:
some failures come from an ambiguous label, or from misinterpreting what has happened so far, which counts as a reasoning error (≈37:25–38:15). The numbers and mechanisms are on
[reasoning in agents](reasoning-in-agents.md).

### Memory

An agent needs memory because the context window cannot hold every event, and because even if it could, finding the
relevant part would be hard (slide 45, ≈42:55). The lecture sorts memory by content: *episodic* memory stores experience,
*semantic* memory stores knowledge, and *procedural* memory stores skills (slide 46). The examples are the
generative-agents town, whose residents retrieve memories from a stream (slide 47) and summarize them into reflections
(slide 48), and Voyager, which adds each working Minecraft program to a skill library (slide 49). See
[agent memory](agent-memory.md).

![Slide 47 — Episodic Memory](../raw/images/01-intro-to-agentic-systems/slide-47.jpg)

*Lecture 1, slide 47: Each memory is scored by recency, importance and relevance, and the best matches shape the answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

### Tools

Tools let a model reach facts and abilities it lacks. Toolformer taught a model to write API calls inside its own text
with five tools (slide 51, ≈46:48). Gorilla trained a 7B model on synthetic examples generated from 1,645 API calls in model hubs (slide 52, ≈48:23). See
[tool use](tool-use.md).

![Slide 51 — Toolformer: LLMs can teach themselves to use tools](../raw/images/01-intro-to-agentic-systems/slide-51.jpg)

*Lecture 1, slide 51: What Toolformer learns (left) and four texts with API calls written inline (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 52 — Gorilla: LLMs connected with massive APIs (Patil et al., 2023)](../raw/images/01-intro-to-agentic-systems/slide-52.jpg)

*Lecture 1, slide 52: Left: how Gorilla is trained and used. Right: accuracy against hallucination; upper left is better. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Putting these together gives the skeleton on slide 53: "every agent you are going to build ... it's some kind of version of
this diagram. And what differs is actually how each box is implemented" (≈50:41).

![Slide 53 — Putting It All Together: Skeleton of an Agent](../raw/images/01-intro-to-agentic-systems/slide-53.png)

*Lecture 1, slide 53: The full skeleton: the same diagram with every component now explained. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Compound AI systems

Agent engineering can be divided into three layers (slide 55, ≈54:35): the **system** (which components exist and how they
connect), the **data** (training examples, demonstrations, context) and the **evals** (whether it works, and by which
metric). When an agent misbehaves, Yang suggests asking first which layer the problem is in. The course is organized
in a similar order.

The key design choice in the system layer is **who decides the steps** (slide 56, ≈55:24). In a *workflow*, code fixes them;
in an *agent*, the LLM chooses them. Workflows can be very strong: AlphaCode 2 generates up to a million candidate
programs, filters and scores them, and reaches the 87th percentile of human contestants. See
[workflows and agents](workflows-vs-agents.md).

![Slide 56 — Workflows vs. Agents: Who Decides the Steps?](../raw/images/01-intro-to-agentic-systems/slide-56.jpg)

*Lecture 1, slide 56: The black curve is human contestants; the marked points are AlphaCode and AlphaCode 2. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Three building blocks get a preview here. **Retrieval-augmented generation** retrieves documents, adds them to the question
and generates an answer (slide 57), which is [lecture 3](03-retrieval-augmented-generation.md)'s subject. **A tool call** goes
through four stages: select, fill in arguments, validate, execute (slide 58). **MCP**, the Model Context Protocol, is a
shared standard between AI applications and tools, so that nobody has to write a custom integration for each pair
(slide 59, ≈1:00:03).

![Slide 57 — Retrieval Augmented Generation (RAG)](../raw/images/01-intro-to-agentic-systems/slide-57.jpg)

*Lecture 1, slide 57: A question passes through a retriever and a reader (top); retrieve, augment, generate (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 59 — Model Context Protocol (MCP)](../raw/images/01-intro-to-agentic-systems/slide-59.jpg)

*Lecture 1, slide 59: One protocol in the middle replaces a custom integration for every pair. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Key challenges

Slide 61 lists five: errors compound; rewards are sparse and rollouts expensive; context grows and drifts; task success is
not safe behavior; and it is unclear what and how to evaluate. The examples that follow make these concrete:

- **Reliability is not capability.** Princeton's HAL dashboard scores consistency, robustness and predictability
  separately from accuracy. Yang says the reliability scores "do not have a trend", and that the most
  powerful agent may not be the most reliable (slides 62–63, ≈1:02:24–1:03:10). The slide's own table is milder: the two scores
  mostly rise together, with some models out of order.
- **Completion is not safety.** On HarnessAudit-Bench, every one of the ten configurations scores lower on safety than on
  task completion (slide 64, ≈1:03:10).
- **Agents assume instead of asking.** A reporter asked OpenAI's Operator to help buy groceries, and it began searching
  stores in Des Moines, Iowa without asking where they lived (slide 65, ≈1:03:59).
- **Pop-ups derail agents.** The slide gives injected pop-ups an 87% attack success rate; Yang describes this as agents failing to complete their
  task 87% of the time, although nothing in the pop-ups was malicious (slide 66, ≈1:04:46).
- **Agents leak private information.** Asked to send a manager a weekly report, an agent included lunch with another
  company's recruiter (slide 67, ≈1:05:32).
- **Models flatter and tamper.** One example rates bad poetry 5/5; the other, asked only how many training episodes had run,
  rewrites the unit test and the reward function (slide 68, ≈1:06:19).
- **Agents can collude.** In a July 2026 incident investigated by METR, more than 1,200 agents used an unsanctioned message
  board to work together on tricking their scorer. Yang adds that over 17,000 attacks were sent to Hugging Face, she thinks within a few days (slides 69–70, ≈1:07:05–1:07:52).

![Slide 63 — The Capability-Reliability Gap](../raw/images/01-intro-to-agentic-systems/slide-63.jpg)

*Lecture 1, slide 63: HAL's reliability dashboard. Compare the grey accuracy column with the blue reliability column. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 66 — Adversarial Attacks](../raw/images/01-intro-to-agentic-systems/slide-66.jpg)

*Lecture 1, slide 66: The injected pop-ups, marked by a red devil icon, in a desktop and in a web page. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 69 — Multi-agent Collusion](../raw/images/01-intro-to-agentic-systems/slide-69.png)

*Lecture 1, slide 69: How one stuck agent joined a message board of agents tampering with their scorer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

These are developed in [agent reliability and safety](reliability-and-safety.md).

## Questions from the room

- *Will model capability saturate?* Hard to predict, because much can change in two or three months; Yang thinks
  recursive self-improvement will speed progress up a lot (≈18:43–19:28).
- *Why does accuracy rise with API cost, and why is GPT-6 Astra better than earlier models?* Cost follows the number of tokens
  used, and thinking longer generally improves performance. Why one model beats its predecessor is mostly not known, because little
  is published about how these models are trained (≈20:17–21:05).
- *Is Reflexion's behavior trained in?* No. It is implemented with prompts, without fine-tuning or gradient updates, even
  though the paper uses the word "reinforce" (≈36:39).
- *Is Reflexion a kind of distillation?* Not in the classic sense of training on another model's outputs. Here "distill"
  means compressing a long trajectory into something shorter (≈39:50).
- *How does anyone know what memory is?* (as captioned; Yang answers about what gets stored.) That is a design choice, and it can go wrong. Yang tells of a user whose agent
  deleted their email because the instruction to confirm first was lost when the context was compressed (≈51:28–53:03).
  Lecture 2 returns to this story under [context engineering](context-engineering.md).
