# Terminal-Bench and Harbor

**Covered in:** the [Terminal-Bench guest lecture](90-guest-terminal-bench.md), 17:14–25:05, 28:09, 46:04–46:50 and 54:33–56:10. Slide numbers are that lecture's. Lectures [2](context-engineering.md#avoid-bloat) and [5](agent-harnesses.md#how-much-the-harness-matters) use results from Terminal-Bench 2 to compare harnesses, and [lecture 15](coding-benchmarks.md#what-comes-after-swe-bench) describes how its tasks changed from version 1 to 4.

**Terminal-Bench** is a benchmark of tasks that an agent carries out on a computer through the terminal. **Harbor** is a framework for writing and running such benchmarks, made by the same people. In short, Terminal-Bench is about one benchmark that they make, and Harbor should enable millions that others make (slide 39, ≈24:18).

## Why the terminal

Marten's one insight is that "bash is the one tool to rule them all" (slide 31, ≈17:14–18:00). A language model takes text in and gives text out, and so does a terminal. From the terminal you can call any program and run any code. Starting a cloud server takes many clicks on a web page, and a single command in the terminal, which is the kind of thing models are good at writing.

## Where it came from

In late 2024 Shaw and others at the Laude Institute spent about three months on the K Prize, a \$1 million competition built on a continuously updated version of SWE-bench. After staring at SWE-bench tasks for so long, they began to ask why a task had to be a GitHub repository, an issue and unit tests. Why not anything you might want to do on a computer (≈20:21–21:57)? They then met Ludwig Schmidt and Mike Merrill at Stanford. Schmidt and Andy Konwinski, a co-founder of the institute, both believed that the terminal could take the place of every other tool (≈21:57). The first commit is dated January 17, 2025, shortly before Claude Code was released in February (slide 37, ≈22:45). (The captions give only first names; the surnames are from the list of contributors on slide 33.)

## What a task looks like

A task has an instruction, an environment and tests (slide 38, ≈22:45–23:33). In this one the agent gets a drawing of a metal part and has to produce a 3D model of it. The instruction is one sentence, the environment two lines of a Dockerfile, and the tests check the result's volume, surface area, topology and other properties.

![Slide 38 — (An example task: a CAD part)](../raw/images/90-guest-terminal-bench/slide-38.jpg)

*Guest lecture (Terminal-Bench), slide 38: A complete task: instruction, environment and tests on the left, the drawing the agent is given on the right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

Shaw calls this a fairly simple task. Others cover programming, networking, security, biology, chemistry, music and graphic design (≈23:33). How to write a good one is on [writing agent tasks](writing-agent-tasks.md).

## How widely it is used

The large "64 model cards" on slide 32 stands over a grid of benchmarks against model releases. A darker square means the release gave the benchmark more prominence: black for a headline figure, grey for the main table of the model card, light grey for the system card (≈18:49). Terminal-Bench has the top row. In the part of the grid that the slide shows, 56 of 62 releases report it.

![Slide 32 — 64 model cards](../raw/images/90-guest-terminal-bench/slide-32.jpg)

*Guest lecture (Terminal-Bench), slide 32: Each column is a model release, newest on the left, and each row a benchmark. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

It is run far more often than models are released. Developers also use it on every checkpoint while a model trains, and on agent harnesses (≈20:21). Marten puts the total at over 7 million runs (≈19:36). The chart behind that number is labeled "Reported all-time downloads" and ends at 7,798,899, so it counts downloads and not runs as such (slide 36).

![Slide 36 — 7M+ benchmark runs](../raw/images/90-guest-terminal-bench/slide-36.jpg)

*Guest lecture (Terminal-Bench), slide 36: Reported all-time downloads, from almost none in late 2025 to 7.8 million in September 2026. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

## Results

The deck shows the leaderboard of Terminal-Bench 4.0 (slide 62). It is a snapshot from autumn 2026; the live one is at [tbench.ai](https://www.tbench.ai/).

| Rank | Model | Agent | Resolution rate | Tokens | Cost |
| --- | --- | --- | --- | --- | --- |
| 1 | GPT-6 Astra (max) | Codex | 58.2% ± 2.8% | 1.5B | \$3.3k |
| 2 | Fable 5.1 (max) | Claude Code | 57.9% ± 3.8% | 2.7B | \$6.2k |
| 3 | Opus 5 (xhigh) | Claude Code | 53.9% ± 3.2% | 6.9B | \$6.1k |
| 4 | Fable 5 (max) | Claude Code | 44.5% ± 3.8% | 3.8B | \$7.3k |
| 5 | GLM-5.3 (max) | Claude Code | 41.8% ± 3.2% | 8.7B | \$2.7k |
| 6 | Grok 4.7 (xhigh) | Grok Build | 37.6% ± 3.5% | 5.5B | \$3.7k |
| 7 | GPT-5.6 Sol (max) | Codex | 37.3% ± 3.8% | 4.4B | \$2.5k |
| 8 | Opus 4.8 (max) | Claude Code | 23.6% ± 3.6% | 6.4B | \$6.5k |
| 9 | GPT-5.6 Terra (max) | Codex | 21.5% ± 3.3% | 5.7B | \$1.7k |

Each row is a model together with an agent harness. The top two differ by less than their margins of error. Compare scores only within one version of the benchmark: Opus 4.8 in Claude Code scores 23.6% here and 68.9% on Terminal-Bench 2 in [lecture 5's table](agent-harnesses.md#how-much-the-harness-matters).

Lecture 12, nine days later, shows a newer snapshot (that lecture's slide 36): Opus 5.5 (max) in Claude Code leads with 64.8% ± 3.1%, then Sonnet 5.5 (max) in Claude Code with 61.8% ± 2.9%, then GPT-6 Astra (max) and GPT-6.1 Sol (max) in Codex, both with 58.2%. Lecture 12 also compares Terminal-Bench with [other agent benchmarks](agent-benchmarks.md#terminal-bench-beyond-github).

![Slide 62 — Results](../raw/images/90-guest-terminal-bench/slide-62.jpg)

*Guest lecture (Terminal-Bench), slide 62: From a row of the leaderboard (left) you can open every single trial (right). This one ran for 1 hour 21 minutes, took 112 steps and got a reward of 0. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

**Every row can be opened.** The site gives, for each trial, the whole trajectory, statistics on time and cost, and the logs of both harnesses (slide 62, ≈55:21–56:10). Marten would like the whole industry to do this instead of printing a table of single numbers (≈54:33). An agent's behavior has many dimensions, and an evaluation reduces it to one for convenience, so you want the full data behind it when you have other questions (≈1:12:43).

## Harbor

Harbor is "a framework for running any agent with any model on any task in any sandbox in parallel" (slide 57). It packages what the team learned from Terminal-Bench, so that others need not rebuild the infrastructure (≈24:18).

![Slide 57 — Rollout infra: test / train / prod](../raw/images/90-guest-terminal-bench/slide-57.jpg)

*Guest lecture (Terminal-Bench), slide 57: What goes into the rollout engine can be swapped (top); what comes out serves several purposes (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

Tasks, models, agents, sandboxes and skills are independent of each other, so you can change one and keep the rest (≈46:04–46:50). The same engine then serves evaluation, optimization, analysis of trajectories, and checks on new tasks. It isolates every trial, can grade in a [separate container](writing-agent-tasks.md#reward-hacking), and [versions tasks](writing-agent-tasks.md#fixing-tasks-after-release) so that old results are reused where possible. The course's second homework is built on some of it (≈0:05).

## Compared with SWE-bench

Any SWE-bench task could be written as a Terminal-Bench task, but not the other way round. In content, SWE-bench is about software engineering in large, real repositories, while Terminal-Bench is more diverse and takes less directly from real-world data (≈1:00:05–1:00:52).
