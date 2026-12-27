# Benchmark design: tasks, protocols, good benchmarks and trustworthy scores

**Covered in:** [lecture 12](12-evaluation-and-benchmark-design.md), 29:00–33:42, 36:00–51:35 and 1:10:13–1:20:19. Slide numbers are that lecture's. The benchmarks used as examples are described on [agent benchmarks](agent-benchmarks.md). For hands-on advice about a single task, see [writing agent tasks](writing-agent-tasks.md).

An agent benchmark has two parts: a **task formulation**, which defines what should be solved, and an **evaluation protocol**, which says how an agent should be run on it (slide 32, ≈36:00–36:48).

## The task formulation

A task has a problem statement, an environment and a verification step. The agent reads the statement, acts and observes until it submits, and its work is graded.

![Slide 33 — Agent Benchmarks: task formulation plus evaluation protocol, as a pipeline](../raw/images/12-evaluation-and-benchmark-design/slide-33.jpg)

*Lecture 12, slide 33: From left to right: the problem statement, the loop between agent and environment, the submission, and the verification that passes or fails it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**Problem statement: what are you asking for?** Statements range from fully specified to open-ended (slide 34, ≈39:06–40:43). WebShop asks for an item with given attributes and a maximum price. SWE-bench gives a bug report, which describes a problem and not the fix. In τ-bench the simulated user reveals the goal turn by turn. CodeClash only says "Improve your codebase to win the arena."

![Slide 34 — Task Formulation: the problem statement](../raw/images/12-evaluation-and-benchmark-design/slide-34.jpg)

*Lecture 12, slide 34: Four problem statements, from a precise order (left) to a bare goal (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**Environment: where does the work happen, and what is there at the start?** It can be a terminal, a website, a simulator or the real world (slides 33 and 35, ≈40:43–42:16). Each choice has a price. A real site such as amazon.com changes from day to day, so how do you make runs reproducible? A copy that you build yourself is stable, and also avoids legal problems. Consider too what the environment costs, and how easily others can run it.

**Verification: how is the result scored?** It can be pass or fail, or graded, and it can be measured against a fixed reference or against other agents. See [four ways to score](agent-benchmarks.md#four-ways-to-score). The kinds of grader (code, model, human) are compared on [evaluating agents](agent-evaluation.md#three-kinds-of-grader).

## The evaluation protocol

The protocol fixes everything that belongs to the run and not to the task. In a paper it takes up half a page, but without it nobody can compare their numbers with yours. What you leave open becomes what people vary in order to understand a model (≈48:29–49:16). Slide 37's questions, with the examples given aloud:

- **How many attempts per task?** With only one, how do you account for variance? With five, do you report the average, the best or the worst (≈49:16–50:02)? The metrics $\mathrm{pass@}k$ and $\mathrm{pass}^{\wedge}k$ answer this in [two ways](evaluating-tool-use.md#passk-and-passk).
- **When does a run stop?** After a number of turns, an amount of time or money, or when the agent says it is done? A limit in dollars treats models differently, because prices per token differ so much (≈38:20–39:06). A time limit has its own problem. If the agent has to fine-tune a model, much of its time goes into waiting for the job, and a busy cluster can cost it an hour through no fault of its own (≈50:02–50:48).
- **How is the model configured?** For example, its temperature and reasoning effort.
- **Is the harness fixed, or does everyone bring their own?** Which tools are allowed, and is there internet access? Both choices are legitimate. Terminal-Bench and SWE-bench let people submit their own harness, and the same model then gets different scores (≈46:09–47:41); see [how much the harness matters](agent-harnesses.md#how-much-the-harness-matters).
- **What is reported?** How are runs combined, and are cost, turns and tokens shown?

There is no single right answer. Each field has its own practice, which you learn by reading its papers, and web agents and coding agents differ (≈50:48–51:35).

## When the measure becomes the target

Goodhart's law, in the form shown on slide 28: "When a measure becomes a target, it ceases to be a good measure." Grade essays by length, and you get long essays.

![Slide 28 — The Dark Side of Benchmarks: Goodhart's Law](../raw/images/12-evaluation-and-benchmark-design/slide-28.jpg)

*Lecture 12, slide 28: In the chart, each color is a reward model of a different size. As the policy is optimized against it, the score it gives (dashed) keeps rising, while the true score (solid) falls behind, and for small reward models turns down. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

With language models this is called **benchmaxing** (≈29:45–30:33). John Yang's caricature is a model that gets 85% on SWE-bench Verified, and when you say "hi" it answers, "OK, let me look up that GitHub issue." All benchmarks are only proxies for what makes a model good. The trouble starts when training leans too far towards one of them (≈32:10). So be a little skeptical when a new model is released with higher numbers (≈29:45). This is [reward hacking](what-agent-data-teaches.md#reward-hacking) on a larger scale.

## Seven qualities of a good benchmark

The list on slide 52 comes from the instructors' experience and is not complete. The qualities pull against each other, and they change over time, because benchmarks are "living" software.

### Challenging

Tasks should be hard enough to show gaps. If models already score 90% when a benchmark is released, few people will bother to improve on it (≈1:12:33). Every static benchmark has a limited life. Models get better, and somewhere around 70–90% it stops being useful and a new one is needed (≈1:13:18).

![Slide 54 — Challenging](../raw/images/12-evaluation-and-benchmark-design/slide-54.jpg)

*Lecture 12, slide 54: The best score over a benchmark's life. The green band is the "useful window", after the first scores and before saturation. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

### Natural

Tasks should reflect what people want done, and not be difficult for the sake of it. Slide 55 sets "Resolve this GitHub issue in astropy" against "Reverse every third word, then sort by length". Many puzzles are hard, for people too. Ask whether solving them translates into a useful ability (≈1:13:18). John Yang calls this question harsh but worthwhile, and applies it to [CodeClash](agent-benchmarks.md#codeclash-code-bases-that-compete), which is John Yang's own benchmark (≈1:14:07).

![Slide 55 — Natural](../raw/images/12-evaluation-and-benchmark-design/slide-55.jpg)

*Lecture 12, slide 55: Natural tasks (green) and contrived ones (red). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

### Discriminative

If every model gets 0%, or every model gets 100%, you learn little. The interesting case is a gap, because then you can look for the behavior behind it, for example that one model is better at exploring a problem and reproducing bugs (≈1:14:07–1:14:55). John Yang compares this with [reinforcement learning](selecting-training-tasks.md#learnable-the-model-must-sometimes-succeed), which also needs tasks on which some attempts succeed and some fail.

### Easy to run

Aim for one command. Put the setup in one script, state the system requirements, and let people change settings on the command line and not in the code (slide 57). John Yang describes the opposite: download a dataset, convert it, start a database with a command that works on Linux but perhaps not on a Mac, then start a website on just the right port. People look at that and move on, because they cannot iterate quickly (≈1:14:55–1:15:41).

This includes the verification. If the tests take ten hours, nobody will use the benchmark. SWE-bench itself was unpopular for its first four or five months for this reason. "Benchmarking is a very human endeavor" (≈1:16:27).

### Easy to verify

Verification should run smoothly *and* measure something useful. Slide 58 takes a natural and difficult task, "Write a really good TV show", and shows that every way of checking it has a flaw:

| Method | How | Problems |
| --- | --- | --- |
| Language model as judge | score the script against a rubric | favors length and its own style; can be gamed; varies with the prompt and the judge |
| Live evaluation | release it, and measure ratings and viewers | confounded by marketing; one sample per release; months per data point |
| Heuristics | use awards or critics' scores | subjective, small juries; few winners; late results |

Aloud, John Yang only adds that the check must be reliable as well as easy to run, and leaves the rest to the next lecture (≈1:17:13).

### Interpretable

A reader should be able to see how the agent acted, find where it went wrong, and use that to improve the model or the system. In practice this means an easy-to-read paper, a website, a repository, and today preferably a viewer for trajectories (slide 59, ≈1:17:13–1:17:59).

![Slide 59 — Interpretable](../raw/images/12-evaluation-and-benchmark-design/slide-59.jpg)

*Lecture 12, slide 59: Left: a viewer with every command and its output. Right: what a reader gets from it; this agent edited the wrong function, saw a test fail, and submitted anyway. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

### Durable

The score should keep its meaning, even after models may have seen the tasks and people have looked for shortcuts. SWE-bench's tasks come from public repositories, so a model may have trained on the solutions; people complained about this a lot (≈1:17:59–1:18:46). There are several answers (slide 60, ≈1:18:46–1:20:19):

- **Private test sets.** Keep part of the test unpublished. SWE-bench Pro has a public and a private set, and the authors run the private one for you. Slide 60's example is Humanity's Last Exam.
- **New tasks.** DeepSWE is public, but its issues were written by human experts using Claude and not taken from GitHub, so they are uncontaminated at release. That lasts only for a while.
- **Refreshed tasks.** SWE-bench-Live and LiveCodeBench keep adding problems, and anything created after a model's training ended is new to it.
- **Robust graders.** Close shortcuts and strengthen tests. The slide's example is [SWE-bench Verified](selecting-training-tasks.md#broken-tasks-swe-bench-verified). See also [preventing reward hacking](writing-agent-tasks.md#reward-hacking).

## The life cycle: propose, adapt, saturate, replace

People keep proposing harder versions, which improve the problem statement, the environment or the verification. John Yang calls it the virtuous cycle of benchmarking (≈1:20:19). Slide 61 gives the lines of descent:

| Field | Sequence |
| --- | --- |
| Exams | MMLU → MMLU-Pro → GPQA → Humanity's Last Exam |
| Math | GSM8K → MATH → AIME → FrontierMath |
| Chat | MT-Bench → AlpacaEval (length-controlled) → Arena-Hard |
| Coding | SWE-bench Verified → Multilingual → Pro → DeepSWE |
| Computer use and web | WebShop → WebArena → OSWorld → BrowseComp |
| Terminal | Terminal-Bench 1.0 → 2.1 → 4.0 |
| Tool use and customer service | ToolEmu → τ-bench → τ²-bench |

A benchmark that models have mastered is still useful for regression testing: a new model should not start failing it (≈19:43).

## Four qualities of a trustworthy score

The lecture ended before this part, so this section rests on slides 63–69 alone. The task belongs to the benchmark's author. The score is yours, and it is trustworthy if you respected the protocol (slide 64).

![Slide 64 — What makes a score trustworthy: the evaluation protocol](../raw/images/12-evaluation-and-benchmark-design/slide-64.jpg)

*Lecture 12, slide 64: Someone else's benchmark and your agent meet in the evaluation protocol. Four habits make the resulting score comparable. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**Fair.** Use the benchmark's scaffold and tools, budgets, model settings, number of attempts, and rules on internet access. If you deviate, say how and why. In slide 65's chart, the score rises from 48% to 61% with a custom scaffold, and to 72% when the best of five attempts is counted.

![Slide 65 — Fair: match the benchmark's protocol](../raw/images/12-evaluation-and-benchmark-design/slide-65.jpg)

*Lecture 12, slide 65: Three setups, three very different scores. The slide names neither the model nor the benchmark. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**Reproducible.** Write down and pin everything, so that others can get the same number: the model snapshot, reasoning effort, temperature, harness version, dataset version, container image and random seeds (slide 66).

**Transparent.** Report the number of runs, error bars, cost and settings, not just the score. Slide 67 compares two rows of the DeepSWE leaderboard from July 2026, each with four runs per task:

| Model | $\mathrm{pass@}1$ | Confidence interval | Cost per task | Output tokens | Steps |
| --- | --- | --- | --- | --- | --- |
| claude-fable-5 [max] | 70% | ±4% | \$21.63 | 119k | 88 |
| gpt-5.5 [xhigh] | 67% | ±6% | \$7.23 | 46k | 82 |

At face value 70 beats 67. But the gap of 3 points lies inside the error bars, and the higher score costs three times as much per task.

**Honest.** Use the test set to measure and never to tune (slide 68):

- *Don't tune on the test set.* The slide's example is a team disqualified from the 2015 ImageNet competition for submitting to the test set too many times.
- *Don't pick your best run.* If you ran ten passes and report one as $\mathrm{pass@}1$, you report the luckiest.
- *Ship the system you report.* Don't tune one variant for the leaderboard and release another.

## Two checklists

Before you publish a **benchmark** (slide 62), ask whether there is headroom, whether the tasks reflect real work, whether it separates the systems you care about, whether a classmate could run it in an afternoon, whether tasks can be verified automatically and correctly, whether you can tell why an agent failed, and whether it resists shortcuts and contamination.

Before you publish a **score** (slide 69), ask whether you used the benchmark's harness, budget and settings or said how you deviated; whether the model, harness, dataset and image versions are recorded; whether you reported runs, error bars, cost and any excluded tasks; and whether you avoided tuning on the test set or picking your best run, and evaluated the system that you are releasing.
