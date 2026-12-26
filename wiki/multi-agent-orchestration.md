# Multi-agent orchestration: one agent or several, and how to arrange them

**Covered in:** [lecture 8](08-multi-agent-systems.md), 4:00–31:04. Slide numbers are lecture 8's. How agents exchange information is on [multi-agent communication](multi-agent-communication.md), and how they divide work on [multi-agent coordination](multi-agent-coordination.md).

A **multi-agent system** (MAS) is a collection of agents oriented to solve a shared task. A **single-agent system** (SAS) is what most of the course has been about. Michael Ryan's own test for telling them apart: a single agent has one main thread and one context window, even if it calls tools or models in parallel. If the control flow is in several places at once, it is a multi-agent system. He says the line is somewhat blurred (≈7:04–7:51).

## Benefits and drawbacks

| Benefits (slide 11, ≈5:31–7:04) | Drawbacks (slide 12, ≈8:37–10:10) |
| --- | --- |
| **Parallel execution:** separable subtasks run at once, as when many proof strategies are tried on one mathematical problem | **Coordination overhead:** delegating, messaging and integrating consume time and tokens |
| **Specialization:** instructions, tools, memory or even the model can fit one job | **Information loss:** a handoff can leave out what the next agent needs |
| **Focused context:** each agent sees only what matters to it | **Conflicting actions:** agents duplicate work, break commitments or overwrite each other |
| **Broader exploration:** different sources, hypotheses and approaches | **Error propagation:** a mistaken report is taken at face value by the next agent |
| | **Engineering complexity:** more roles, prompts and interfaces to maintain and debug |

An example of focused context is code review. Ryan cites a Cursor blog post which found that review is better when a separate agent does it than when the model that wrote the code is asked, in the same conversation, to review its own work (≈6:17).

## When to use which

| | One agent | Several agents |
| --- | --- | --- |
| Task | steps depend heavily on one another | subtasks progress with limited synchronization |
| State | work is tightly coupled, such as one function in one file | information divides into focused contexts |
| Output | quality, cost and latency goals are already met | agents own separate contributions and integrate them |
| Parallelism | independent tool calls | whole workflows at once |
| Overhead | few handoffs | messaging, synchronization and integration |

This combines slides 14 and 15 (≈11:42–16:21). The slide adds one more reason to try several agents: when parallel work, specialization or separate review addresses a bottleneck *you have measured*. The recommendation is to start with a strong single-agent baseline, set up your evaluations, and then add agents for a purpose and measure whether they earn their coordination cost (≈12:29).

## Evidence: sometimes one agent wins

A Google paper, *Towards a Science of Scaling Agent Systems* (Kim et al., 2026), runs the same tasks with a single agent and with four multi-agent arrangements (slide 13, ≈10:10–10:56). For GPT-5, a decentralized team beats the single agent, by a printed +12.3%. For Gemini 2.5 Pro and Sonnet 4.5, the most capable models tested in their families, the single agent is best, and the closest multi-agent arrangement is 4.6% and 7.2% below it. Those percentages are changes relative to the single agent's score, not percentage points.

![Slide 13 — Sometimes Single Agent Systems Outperform](../raw/images/08-multi-agent-systems/slide-13.jpg)

*Lecture 8, slide 13: Performance against model capability. Circles on the dashed line are the single agent; compare them with the other markers at the right end of each panel. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

The left ends of the panels tell a different story for the weakest GPT and Gemini models shown (GPT-5 nano and Gemini 2.0 Flash), where every multi-agent arrangement scores above the single agent; for Claude the single agent leads throughout (read off slide 13's chart; not discussed in class). Ryan notes that these are slightly older and in part smaller models. His conclusion is that multi-agent systems can help but do not always, so tune the choice to your task (≈10:56–11:42).

## The four patterns

### Independent

The same task goes to several agents, which cannot talk to each other, and a final step combines their outputs or selects among them (slide 18, ≈17:10–18:43). A popular version around 2023 gave each agent a role in its system prompt, such as doctor or lawyer. A more practical one has a product manager and an engineer review the same document. The agents work in parallel, but none can adjust its approach to what another has found.

![Slide 18 — Independent](../raw/images/08-multi-agent-systems/slide-18.png)

*Lecture 8, slide 18: No arrows run between the agents: they meet only at the aggregator. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

### Centralized: an orchestrator

One agent divides the task, assigns the parts to specialized workers, reads what they return and decides what happens next (slide 19, ≈18:43–19:29). This is very close to the [orchestrator-workers workflow](workflow-patterns.md#orchestrator-workers). Ryan suggests the difference may be how much is delegated: a single agent usually hands out simple, specific tasks, while here a worker may get a high-level goal such as "optimize the compiler to run faster" and work out the rest itself. He allows that the distinction may be pedantic. Central oversight simplifies coordination, but everything passes through the orchestrator, which can become a bottleneck.

![Slide 19 — Centralized (Orchestrator](../raw/images/08-multi-agent-systems/slide-19.png)

*Lecture 8, slide 19: Every message goes through the orchestrator. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

### Decentralized: a swarm

No agent is in charge. Workers claim work from some **shared state**, which is not itself an agent: a to-do list, a repository full of bugs, a set of failing tests. They can talk to one another over a message board or similar channel, all to all, and can spawn sub-agents (slide 20, ≈19:29–21:04). It suits large, independent exploration and very big projects, and becomes complicated and hard to track quickly.

![Slide 20 — Decentralized (Swarm](../raw/images/08-multi-agent-systems/slide-20.png)

*Lecture 8, slide 20: The box at the top is a shared record, not an agent. Every worker can reach every other. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

### Hybrid

An orchestrator manages the task and integrates the results, and workers also exchange information directly when their tasks require it (slide 21, ≈21:04). Real systems may well look like this. It needs clear rules about who is responsible for what and what must be shared.

![Slide 21 — Hybrid](../raw/images/08-multi-agent-systems/slide-21.png)

*Lecture 8, slide 21: The red crossed-out arrows: not every pair of workers has to be allowed to talk. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## The patterns compared

Slide 22 reproduces the Google paper's comparison (≈21:04–23:25):

| | Single agent | Independent | Decentralized | Centralized | Hybrid |
| --- | --- | --- | --- | --- | --- |
| LLM calls | $O(k)$ | $O(nk) + O(1)$ | $O(dnk) + O(1)$ | $O(rnk) + O(r)$ | $O(rnk) + O(r) + O(p)$ |
| Sequential depth | $k$ | $k$ | $d$ | $r$ | $r$ |
| Communication overhead | $0$ | $1$ | $d \cdot n$ | $r \cdot n$ | $r \cdot n + p \cdot m$ |
| Parallelization factor | $1$ | $n$ | $n$ | $n$ | $n$ |
| Coordination | sequential | parallel, then synthesis | sequential debate | hierarchical | hierarchical, with peers |
| Consensus | – | synthesis | debate | orchestrator | orchestrator |

**The symbols are not defined on the slide.** Asked about them, Ryan thought that $k$ may be the number of steps to solve a task, was unsure about $d$, and said he did not remember (≈22:39). The parallelization row suggests that $n$ is the number of agents. For exact definitions, use the paper: <https://arxiv.org/pdf/2512.08296>.

In this evaluation the decentralized agents must produce a single answer for the benchmark, so at the end they take a majority vote (≈21:52).

![Slide 22 — Comparison](../raw/images/08-multi-agent-systems/slide-22.jpg)

*Lecture 8, slide 22: The top row draws each arrangement. Dashed arrows are messages between peers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

### The best pattern depends on the task

Slide 23 (≈23:25) compares the arrangements on four benchmarks. The figures are the change in mean score relative to the single agent:

| Benchmark | Independent | Decentralized | Centralized | Hybrid |
| --- | --- | --- | --- | --- |
| BrowseComp-Plus | −35% | +9% | +0% | +6% |
| Finance Agent | +57% | +75% | +81% | +73% |
| PlanCraft | −70% | −41% | −50% | −39% |
| Workbench | −11% | +6% | −1% | −1% |

On the finance task, which asks questions about financial reports, every team beats the single agent; Ryan suggests that looking across documents and combining the results benefits from several agents. He singles out the decentralized team there, but the slide's largest gain is the centralized one's. On PlanCraft, which he describes as testing planning and execution, every team falls well below the single agent, which could keep a more coherent context.

![Slide 23 — The architecture to use depends on your task](../raw/images/08-multi-agent-systems/slide-23.jpg)

*Lecture 8, slide 23: Four benchmarks, five arrangements each. The white diamond is the mean, and the percentage above it is the change from the single agent. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

### Cost

Slide 24 sums up the typical order of cost as single agent, then orchestrated, then swarms, and Ryan counts the hybrid among the swarms (≈24:12). The hybrid is by far the most expensive in all three panels. The rest of the order is looser than the summary: in the charts the centralized and decentralized systems cost about the same for GPT and Claude, and for Gemini and Claude the independent system is cheaper than the single agent. More money does not reliably buy performance. For Claude, the hybrid costs about four times as much as the single agent and scores about the same.

![Slide 24 — Multi-Agent architectures vary in cost](../raw/images/08-multi-agent-systems/slide-24.jpg)

*Lecture 8, slide 24: Cost runs to the right and performance upward. The dark blue star at the far right is the hybrid. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Choosing the team automatically: DyLAN

Teams do not have to be fixed. DyLAN (Liu et al., 2023) picks useful members from a pool of agents with different roles (slides 25–28, ≈24:57–28:46).

**Choosing the team.** The agents answer a query over several rounds, each seeing the previous round's answers and rating how useful each one was. When they reach a consensus, credit flows backwards from the agents that gave the agreed answer to those they rated as useful. Each agent's credit over the rounds adds up to its **importance score**, and the top scorers form the team. In the slide's example the scores are 1.15, 0.65, 0.35 and 0.20, and the best two are kept.

![Slide 26 — Dynamic Multi Agent Architecture](../raw/images/08-multi-agent-systems/slide-26.jpg)

*Lecture 8, slide 26: Step 1 rates the answers of the round before, step 2 passes the credit back, and step 3 keeps the two highest scores. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

**Solving new tasks.** The chosen team works on new queries from the same domain. A language model ranks the answers between rounds and drops the weaker agents, and the run stops early once two thirds of the agents agree.

![Slide 27 — Dynamic Multi Agent Architecture](../raw/images/08-multi-agent-systems/slide-27.jpg)

*Lecture 8, slide 27: The faded blue agent was dropped halfway, and the other three go on. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

On decision-making tasks DyLAN reaches a 42.0% success rate with 24.85 API calls. Reflexion and BOLAA both reach 40.0%, with 25.40 and 32.40 calls. Plain ReAct is much cheaper, at 8.40 calls, but reaches only 30.0% (slide 28).

Ryan presents this as an illustration of the idea rather than a recommendation. He is not sure that it will last as orchestrators become more capable, and would not say that production swarms work this way (≈24:57, ≈28:01).
