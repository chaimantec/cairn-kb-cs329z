# Multi-agent coordination: task ledgers, shared memory, worktrees and emergent patterns

**Covered in:** [lecture 8](08-multi-agent-systems.md), 55:50–1:09:09, with a case study from its last slides that was not presented in class. Slide numbers are lecture 8's.

Coordination is how agents manage work that depends on each other's: who owns which task, what must happen first, and how conflicts are resolved. Michael Ryan calls it probably the most important part of multi-agent systems (≈55:50). It has two sides (slide 52, ≈56:37):

- **Infrastructure** is what we build to make coordination possible: a task ledger, shared memory, isolated workspaces.
- **Patterns** are the ways agents divide the work, some of which they arrive at by themselves.

## Task ledger

A task ledger is an explicit, updated account of the work, almost a to-do list. It records the goal, the plan and open questions; who is doing what, and what is blocked; and so what should run next. It also helps recovery: if an agent claimed a task and is not finishing it, another can pick it up (slide 54, ≈56:37–57:22).

**Magentic-One**, from Microsoft, gives the ledger to an orchestrator (slide 55, ≈57:22–58:11). Its *task ledger* holds the known facts, the facts to look up or derive, educated guesses and the plan. A second, *progress ledger* asks at every step whether the task is complete, whether progress is being made, and which agent should act next. The workers are a coder, a terminal, a web surfer and a file surfer. When progress stalls more than twice, the orchestrator goes back and rewrites the plan. [Lecture 1](reasoning-in-agents.md#an-orchestrator-over-specialists) shows the same system at work on an example.

![Slide 55 — Magentic-One [Fourney et al., 2024]](../raw/images/08-multi-agent-systems/slide-55.jpg)

*Lecture 8, slide 55: Follow the "No" branches: no progress leads to the stall counter, and more than two stalls leads back to the plan. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

**Symphony**, from OpenAI, uses an existing issue tracker as the ledger: "Turning our issue tracker into an agent orchestrator" (slide 56, ≈58:11–58:58). It watches the board, and when an issue is added, it sends it to a coding agent in a separate workspace. The task moves to *in progress*, so other agents can see that it is taken.

![Slide 56 — Symphony](../raw/images/08-multi-agent-systems/slide-56.jpg)

*Lecture 8, slide 56: The board is an ordinary one. Moving a card to "In Progress" is how work is claimed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

A student asked whether models are trained to use such a ledger. Mostly this is still prompting in the harness: check the ledger, claim a task. A single agent's own to-do list probably does get trained in, since there are many examples of people using planning features (≈58:58–59:44).

## Shared memory: G-Memory

G-Memory (Zhang et al., 2025) builds one memory for a whole team of agents, out of three linked [knowledge graphs](agent-memory.md#how-three-ways-to-store-it) (slides 58–59, ≈59:44–1:01:22). Ryan matches each to a kind of memory from [lecture 7](memory-architectures.md):

| Graph | Holds | Corresponds to |
| --- | --- | --- |
| Insight graph | general lessons from experience | reflections |
| Query graph | past tasks and how they relate | an index of past tasks |
| Interaction graph | exact logs between agents | episodic memory |

![Slide 59 — G-Memory [Zhang et al., 2025]](../raw/images/08-multi-agent-systems/slide-59.jpg)

*Lecture 8, slide 59: Each graph opens into the next: a lesson into the tasks it came from, and a task into the conversation that solved it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

**Reading** (slide 60, ≈1:01:22–1:02:10). A new question is matched to similar past ones by embedding search. From those, the system goes *up* to the lessons drawn from them and *down* to the conversations that solved them, and gives both to the agents.

**Writing** (≈1:02:10–1:03:46). After the task, a reflection step distills a new insight, which is linked to the insights that were used. The new question joins the query graph, linked to the ones it was matched with, and the agents' conversation is stored under it.

![Slide 60 — G-Memory pipeline: retrieve and store](../raw/images/08-multi-agent-systems/slide-60.jpg)

*Lecture 8, slide 60: Left of center: retrieval, upward to insights and downward to interactions. Right: the new nodes, in red, added after the task. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

On five benchmarks, with GPT-4o-mini as the model and AutoGen as the system, the average score rises from 48.27 without memory to 57.18. The next best, Voyager's memory, gives 53.52, and G-Memory is best on each of the five (slide 61). The slide's headline is that memory customized for several agents beats designs made for one. The table also includes three memories from multi-agent systems, MetaGPT, ChatDev and MacNet, and G-Memory beats those too.

G-Memory is a very engineered approach. Shared memory often just means that agents write files and other agents read them (≈1:03:46).

## Worktree isolation

If agents edit the same working directory, they overwrite each other. Git offers a simple remedy: each agent gets its own checkout and branch, works there undisturbed, and the finished branches are merged, with conflicts resolved and the combined result tested (slide 63, ≈1:03:46–1:05:20). This is a very common way to build coordination. The tradeoff is that conflicts are postponed rather than removed: two agents may change the same file, and someone then has to reconcile the changes.

![Slide 63 — Worktree Isolation](../raw/images/08-multi-agent-systems/slide-63.jpg)

*Lecture 8, slide 63: Top: one repository with three worktrees. Bottom: the branch that each worktree has checked out. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Patterns that emerge

In the CooperBench study, pairs of coding agents that could chat were seen to coordinate in three ways (slides 64–67, ≈1:05:20–1:06:51). The [benchmark itself](multi-agent-failures.md#cooperbench-the-curse-of-coordination) is described with its results.

**Role division:** the agents agree who does which part. "I'll add the section header + octal_str […]; you add binary_str between them to keep alphabetical order."

![Slide 65 — Role Division [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-65.jpg)

*Lecture 8, slide 65: Agent 1 proposes the split in its blue message, and Agent 2 confirms the order. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

**Resource division:** they split something shared, here a file. One will modify lines 68–84; the other promises not to touch those and to start at a new line 85.

![Slide 66 — Resource Division [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-66.jpg)

*Lecture 8, slide 66: The two agents divide one file by line numbers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

**Negotiation:** their plans overlap, so they converge on a single one. One agent offers two clean options, and the other answers: "Let's do option (1)".

![Slide 67 — Negotiation [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-67.png)

*Lecture 8, slide 67: Agent 2 notices the overlap first, Agent 1 offers two options, and Agent 2 chooses. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Case study: a C compiler built by parallel agents

**This part was not presented**, for lack of time (≈1:17:41). It rests on slides 83–89 alone, which summarize Anthropic's February 2026 post [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler). Opus 4.6 agents were set to build a C compiler with, "mostly", nobody watching. Ryan suggests reading it and asking how each design decision of the lecture was made:

- **Orchestration** (slides 85–86): decentralized. Each agent runs in an endless loop that starts a new Claude session with the same prompt file. The agents have different, complementary goals: fixing compiler failures, removing repeated code, documentation, faster compilation, faster compiled programs, and code quality.
- **Task ledger** (slide 87): a folder in the Git repository, `current_tasks/`. An agent claims a task there, implements and tests it, pulls, merges and pushes, and releases the claim. If the claim conflicts with another agent's, it chooses a different task.
- **Communication and shared memory** (slides 87–88): README and progress files, which every new session reads first.
- **Isolation** (slide 88): each agent works in its own container on its own clone of the repository.

![Slide 86 — Multiple Complementary Specialist Agents](../raw/images/08-multi-agent-systems/slide-86.jpg)

*Lecture 8, slide 86: Six kinds of agent around one codebase. No agent directs the others. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

![Slide 87 — Coordination: Task folder synchronized on Git](../raw/images/08-multi-agent-systems/slide-87.jpg)

*Lecture 8, slide 87: The claim, work and release cycle. A new session starts by reading the progress files. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

![Slide 88 — Coordination: Worktree Isolation](../raw/images/08-multi-agent-systems/slide-88.jpg)

*Lecture 8, slide 88: Three containers, each with its own clone, share one repository. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

The lessons listed on slide 89 are: strong tests guide autonomous work; expose separable failures so that work can run in parallel; make coordination explicit; keep notes across sessions, including failed approaches; make feedback short and quick to run; and give agents complementary goals. The screenshots there show the compiler starting a build of the Linux 6.9 kernel, and the game Doom running.

![Slide 89 — Lessons Learned](../raw/images/08-multi-agent-systems/slide-89.jpg)

*Lecture 8, slide 89: The lessons, and on the right the compiler at work on Linux and Doom. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*
