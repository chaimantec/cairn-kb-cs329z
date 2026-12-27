# Agent harnesses

**Covered in:** [lecture 5](05-frameworks-and-orchestration.md), 54:19–1:01:19, and [lecture 6](06-agent-design-patterns.md), 1:11:29–1:15:17, on Pi. [Lecture 2](02-llms-for-builders.md) shows the same Terminal-Bench comparison, and [lecture 15](15-coding-agents.md) tells how harnesses for coding developed: see [SWE-agent](swe-agent.md) and [scaffolds for coding agents](coding-agent-scaffolds.md). Slide numbers are lecture 5's unless marked.

A harness is what is built around a language model to make an agent work: planning, memory, tools and the way actions are executed. Only the outside environment is not part of it (slide 80, ≈55:51). The components themselves are on [agent architecture](agent-architecture.md). How OpenClaw runs around the clock is on [always-on agents](always-on-agents.md), from lecture 16. A model trained in one harness may not work in another: see [overfitting to the harness](what-agent-data-teaches.md#overfitting-to-the-harness).

![Slide 80 — What is an Agent Harness?](../raw/images/05-frameworks-and-orchestration/slide-80.jpg)

*Lecture 5, slide 80: The red outline is the harness with its model; only the environment is outside it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

Harnesses differ in which tools the model gets, how memory and context are managed, how tools are executed, and how results return to the context. A good one balances success on the task, cost, latency and user control, and the right balance depends on the use. User interaction matters quite a bit for Claude Code, and much less for a harness meant only to solve tasks (slide 81, ≈55:51–56:38).

## Four open harnesses

| | Mini SWE-Agent (slide 82) | OpenHands (slide 83) | Pi (slide 84) | OpenClaw (slide 85) |
| --- | --- | --- | --- | --- |
| Tools | bash only | not stated | read, write, edit, bash | not stated |
| History | linear: every step is appended | events on disk; messages are rebuilt from them at each step | a tree: you can return to a message and branch | not stated |
| Execution | each command in a fresh `subprocess.run` | a persistent terminal (tmux) | with the permissions you launched it with | one long-lived process that owns all chat channels |
| Notable | minimal; no shell state to manage | stops itself after 4 repeats of the same action and result | system prompt under 1,000 tokens; no plan mode, no sub-agents | wakes every 30 minutes; identity and memory in Markdown files; sorts memories every night at 3 AM |

Mini SWE-Agent's fresh terminal for each command means that `cd` or an environment variable does not carry over. In exchange there is no shell state to keep consistent, which simplifies running evaluations in containers (≈57:25). OpenHands makes the opposite choice (≈58:13). Lecture 15 explains why Mini SWE-Agent could be so small: [the return to simplicity](coding-agent-scaffolds.md#the-return-to-simplicity).

## Pi in detail

Lecture 6 uses Pi, a minimalist harness, as its case study (lecture 6, slides 76–83, ≈1:11:29–1:15:17). Ryan likes it because it is very extensible, and many open-source agents build on it (≈1:36 there). Its motto is "Adapt Pi to your workflows, not the other way around": what it leaves out, users add as extensions. It has no sub-agents, permission checks, plan mode, to-do list or background shell.

- **Tools.** Eight are built in, and only `read`, `bash`, `edit` and `write` are on by default. The slide calls the others "subsets of bash" (lecture 6, slide 79).
- **Loop.** ReAct style: reason, then act with a JSON tool call. Since a bash call can hold a whole script, it can also work a little like [CodeAct](code-actions-and-planning.md) (≈1:13:00 there).
- **Context.** History is a tree, so you can return to an earlier point and branch. The model's input is rebuilt from an event log. [Skills](context-management-patterns.md#progressive-disclosure-and-skills) are disclosed progressively. Old turns are [compacted](context-management-patterns.md#compaction) into a summary.
- **Safety.** None. It runs with the permissions of its process and never asks, so "consider it always on auto-mode with no protections" (lecture 6, slide 82).

![Slide 80 — Pi Agent Loop](../raw/images/06-agent-design-patterns/slide-80.png)

*Lecture 6, slide 80: A session as a tree: two branches leave the main line and can be continued separately. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 81 — Pi Context Management](../raw/images/06-agent-design-patterns/slide-81.jpg)

*Lecture 6, slide 81: What the model sees: the system prompt, a summary of the compacted part, then recent messages. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## How much the harness matters

On [Terminal-Bench](terminal-bench-and-harbor.md) 2, the same model gives different results in different harnesses (slide 86, ≈59:00):

| Model | Pi | Codex | Claude Code |
| --- | --- | --- | --- |
| Claude Fable 5 | 71.1% | 72.2% | **75.6%** |
| Claude Opus 4.8 | **72.2%** | **72.2%** | 68.9% |
| Claude Sonnet 4.6 | **65.6%** | 63.3% | 62.2% |
| Claude Haiku 4.5 | **47.8%** | 31.1% | 41.1% |

![Slide 86 — The Harness can make a big difference](../raw/images/05-frameworks-and-orchestration/slide-86.jpg)

*Lecture 5, slide 86: Cost per rollout on the left and success rate on the right, for each model in three harnesses. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

No harness wins everywhere, and the differences in success rate are largest for Haiku 4.5. Costs differ too: \$0.98 to \$1.55 per run for Fable 5. What these numbers say about tool count is on [context engineering](context-engineering.md#avoid-bloat).

## A harness that writes itself

In **Meta-Harness**, an agent writes the code of a harness, the harness is evaluated on tasks, and the code, traces and scores are stored in a file system that the agent reads before its next proposal (slide 87, ≈59:45).

![Slide 87 — Meta-Harness](../raw/images/05-frameworks-and-orchestration/slide-87.jpg)

*Lecture 5, slide 87: Propose a harness, evaluate it, store everything, repeat. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

On TerminalBench-2 with Claude Haiku 4.5 the result passes 37.6% of tasks, against 35.5% for the best human-written harness in the chart and 27.5% for Claude Code (slide 88). Ryan calls the comparison "a little unfair": Meta-Harness was optimized on tasks from this benchmark, and Claude Code is supposed to be good at everything (≈1:00:31). The 27.5% is also not comparable with the 41.1% in the table above, which comes from a different study.

Lecture 9 returns to it with another system that edits its own harness, the Darwin Gödel Machine: see [agents as optimizers](agents-as-optimizers.md).

## There is no one way

This is the section's conclusion (slide 89). Homework 1 asks students to build a harness and make these choices themselves, although some tools are required (≈1:00:31).
