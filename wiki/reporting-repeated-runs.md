# Reporting repeated runs: average, pass@k and pass^k

**Covered in:** [lecture 13](13-llm-as-judge.md), 11:03–14:55 and 1:15:25–1:19:22, and [lecture 4](04-tool-use.md), 1:16:45–1:18:20. Slide numbers are lecture 13's unless marked.

Run an agent five times on the same task and it may fail, pass, fail, fail, pass. Even at temperature zero, a long task with many turns does not come out the same every time (≈11:03–11:48). What do you report?

## Three answers, and what each one hides

| Report | For the run above | It tells you | It hides (slide 10) |
| --- | --- | --- | --- |
| Average | 40% | the expected success rate per try | whether every attempt is a coin flip, or some tasks always pass and others never do |
| At least once | yes | whether the agent can solve the task at all | luck, and the cost of trying again |
| Every time | no | whether you can count on the agent | near misses and failures of the infrastructure |

The average works quite well when a task is simply passed or failed. When the reward is any number between 0 and 1, an average of 40% could mean 40% on every run, or two perfect runs and three zeros (≈11:48–12:35).

## pass@k: at least one success

$\mathrm{pass@}k$ is the "probability that at least one of k independent solution attempts will succeed" (slide 85). The slide credits HumanEval with introducing it. John Yang says that some coding work had looked at it before, and that HumanEval made it explicit (≈1:15:25). Lecture 15 shows [HumanEval's own results](coding-benchmarks.md#humaneval-run-the-code) with it.

Run a task $n$ times and count the successes, $c$. Then ask: of all the ways to pick $k$ of the $n$ runs, how many contain at least one success?

$$\mathrm{pass@}k = \mathbb{E}\left[1 - \binom{n-c}{k} \Big/ \binom{n}{k}\right]$$

The average $\mathbb{E}$ is taken over the tasks. $\binom{n}{k}$ is the number of ways to pick $k$ runs, and $\binom{n-c}{k}$ the number of ways to pick only failures. Counting every combination makes the score independent of the order in which the runs happened (≈1:16:59).

![Slide 85 — pass@k: definition and worked example](../raw/images/13-llm-as-judge/slide-85.jpg)

*Lecture 13, slide 85: Five runs, two passes. Of the ten ways to pick three runs, only one has no pass, so pass@3 is 90%. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## pass^k: success every time

$\mathrm{pass}^{\wedge}k$, introduced by τ-bench, asks how many of those combinations are *all* successes (slide 86, ≈1:17:47):

$$\mathrm{pass}^{\wedge}k = \mathbb{E}\left[\binom{c}{k} \Big/ \binom{n}{k}\right]$$

![Slide 86 — pass^k: definition and worked example](../raw/images/13-llm-as-judge/slide-86.jpg)

*Lecture 13, slide 86: Five runs, three passes. Three of the ten pairs are all passes, so pass^2 is 30%. The slide's first line prints "pass@k" where it means pass^k. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

As $k$ grows, $\mathrm{pass@}k$ rises and $\mathrm{pass}^{\wedge}k$ falls (≈14:08). Lecture 4 shows this with [GPT-4o on τ-bench](evaluating-tool-use.md#passk-and-passk).

## Why the average is not enough

![Slide 87 — Why not just report the average?](../raw/images/13-llm-as-judge/slide-87.jpg)

*Lecture 13, slide 87: Agent A passes half of its runs on every task. Agent B always passes two tasks and never the other two. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

| | Average | $\mathrm{pass@}2$ | $\mathrm{pass}^{\wedge}2$ |
| --- | --- | --- | --- |
| Agent A | 50% | 83% | 17% |
| Agent B | 50% | 50% | 50% |

Their averages are equal, but they behave very differently. With A, trying again helps a lot, but no single run can be trusted. With B, trying again does not help, but what it solves, it solves every time (slide 87, ≈1:17:47–1:18:34).

## Which one to use

No metric is right for every task (≈14:08–14:55, ≈1:18:34). It depends on how the agent is used (slide 88):

- **$\mathrm{pass@}k$ when you can try again and something picks the winner.** Examples are coding with tests, or research, where any correct find is enough. To solve a Millennium Prize problem even once is "already insanely impressive" (≈12:35). John Yang suggests it for homework 2 if your task is fundamentally difficult (≈1:16:12).
- **$\mathrm{pass}^{\wedge}k$ when every attempt reaches a user or changes the world.** Examples are customer service, purchases and emails.

Either way, report $k$ and the number of runs $n$. "Without k, the number is meaningless" (slide 88).

Reliability has further sides, such as how an agent reacts to small changes. See [reliability and safety](reliability-and-safety.md#reliability-is-a-separate-measurement-from-accuracy).
