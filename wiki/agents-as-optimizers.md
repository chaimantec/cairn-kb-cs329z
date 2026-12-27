# Agents as optimizers

**Covered in:** [lecture 9](09-optimization.md), 1:15:24–1:18:27. Slide numbers are lecture 9's. Meta-Harness also appears in lecture 5: see [agent harnesses](agent-harnesses.md). Lecture 15 has a coding agent that [writes its own tools](coding-agent-scaffolds.md#the-return-to-simplicity) while it works, and places all of this in [the story of recursive self-improvement](coding-agent-scaffolds.md#from-harnesses-to-recursive-self-improvement).

[Prompt](prompt-optimization.md) and [weight](weight-optimization.md) optimization are fixed algorithms. The third option in lecture 9 is to give the job to an agent: let it read what has been tried, change the code, run the experiment and look at the score. Michael Ryan went through this part quickly.

## Darwin Gödel Machine: an agent that edits its own harness

In the Darwin Gödel Machine (Zhang et al., 2026) a coding agent modifies the [harness](agent-harnesses.md) it runs in (slide 107, ≈1:15:24–1:16:09). An **archive** holds every version so far, as commits in a repository. Each round has three steps:

1. **Select** a parent from the archive. Versions with a higher score are picked more often, and versions that already have many children less often, which favours exploration.
2. **Self-modify.** The parent works on its own code and produces a child.
3. **Evaluate** the child on a coding benchmark, and add it to the archive.

![Slide 107 — Darwin Gödel Machine](../raw/images/09-optimization/slide-107.jpg)

*Lecture 9, slide 107: The parent edits its own repository, and the child is tested on a benchmark and joins the archive. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Over about 80 rounds the best agent's score on SWE-bench rose from about 0.20 to about 0.50 (read off the chart, slide 108, ≈1:16:09). The changes on the way to the best version are ordinary engineering: retry when a patch is empty, view files by line, edit by replacing strings, summarize the context when it reaches its limit, and produce several patches and rank them.

![Slide 108 — Darwin Gödel Machine](../raw/images/09-optimization/slide-108.jpg)

*Lecture 9, slide 108: Left, the family tree of agents, coloured by score. Right, the score over time, with the change made at each step. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Two parts were both needed (slide 109, ≈1:16:09–1:16:56). In one test a separate meta-agent did the editing in place of **self-improvement**, and the best score stopped at about 0.39. In the other, the search always built on the latest version, without **open-ended exploration**, and the score stayed at about 0.23.

![Slide 109 — Darwin Gödel Machine](../raw/images/09-optimization/slide-109.jpg)

*Lecture 9, slide 109: Blue is the full method, green lacks self-improvement, and amber lacks exploration. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Meta-Harness: an agent that writes harnesses

Meta-Harness is a similar idea (slides 110–111, ≈1:16:56). An agent proposes harness code, the harness is evaluated, and the code, reasoning traces and scores are all saved to a file system, which the agent can read in full before its next proposal.

![Slide 110 — Meta-Harness](../raw/images/09-optimization/slide-110.jpg)

*Lecture 9, slide 110: Propose a harness, evaluate it, store every log, and repeat. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

In the slide's search it overtakes the other methods within about five evaluations, and ends at about 57% against about 45.5% for the next best (read off the chart). On TerminalBench-2 it passes 37.6% of tasks, against 35.5% for the best harness written by people. In lecture 5 Ryan called that comparison [a little unfair](agent-harnesses.md), since Meta-Harness was optimized for this benchmark.

![Slide 111 — Meta-Harness](../raw/images/09-optimization/slide-111.jpg)

*Lecture 9, slide 111: Left, the best score as harnesses are tried. Right, pass rates against harnesses written by people. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Auto-research: optimize anything in a repository

Many people have had this idea, Ryan says, but Andrej Karpathy popularized it (slides 113–115, ≈1:17:42). An agent works in a repository in a loop: read the context, propose a change, commit it, run the experiment. If the metric improved, keep the change; if not, revert it. Either way, write the result to a log.

![Slide 113 — Auto-Research](../raw/images/09-optimization/slide-113.jpg)

*Lecture 9, slide 113: The loop. Every result is logged, whether the change was kept or reverted. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Karpathy's prompt (slide 114) tells the agent to loop forever, to give up on an idea that keeps crashing after a few attempts, and to send output to a file so that it does not flood the [context](context-engineering.md). His setting was a small language-model training run, scored by "validation BPB", where lower is better. Over 83 experiments it fell from about 0.998 to about 0.977 (slide 115, read off the chart).

![Slide 115 — Auto-Research](../raw/images/09-optimization/slide-115.jpg)

*Lecture 9, slide 115: Each green point is a change that was kept, with its label. Grey points were discarded. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

The biggest single gain came early, from halving the batch size. The last change the agent kept was a different random seed (≈1:18:27).

## What to take from it

Agents are fairly capable optimizers. Put them where they can form ideas, run experiments and log the results, and they are "pretty good at optimizing anything that runs on software" (slide 116). **The metric and the evaluations then become the most critical part to control** (≈1:18:27).
