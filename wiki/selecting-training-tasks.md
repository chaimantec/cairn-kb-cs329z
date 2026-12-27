# Selecting training tasks: valid, learnable, and fresh

**Covered in:** [lecture 11](11-data-selection-and-quality.md), 14:43–48:53. Slide numbers are lecture 11's. How tasks are made is on [building training environments](building-training-environments.md), and how to write a good one by hand on [writing agent tasks](writing-agent-tasks.md).

A pool of tasks for reinforcement learning (RL) needs two kinds of filter. First, is the task **valid**: does the verifier accept right answers and reject wrong ones? Second, is it **learnable**: does this model solve it sometimes, but not always? The second answer changes as the model improves, so the choice has to be repeated.

## Broken tasks: SWE-bench Verified

SWE-bench tasks come from real GitHub issues, with the repository's own tests as the verifier. OpenAI looked closely at how good these tasks were (slides 15–18, ≈14:43–21:44).

**An example.** In the task `sklearn-14520`, a parameter named `copy` is ignored. The test demands one exact deprecation message. That wording was decided in the discussion of the pull request, which the agent never sees (slide 15, ≈15:28–17:03). A model can do everything right and still fail because its message is worded differently, or misses a period.

**The survey.** 93 Python developers checked 1,699 randomly chosen tasks. Three people labeled each one, on a scale from 0 (fine) to 3 (unusable), and the most severe label counted (slide 16). The two main questions were whether the problem statement says what is required, and whether the tests reject valid solutions.

![Slide 17 — SWE-bench Verified: annotation results](../raw/images/11-data-selection-and-quality/slide-17.jpg)

*Lecture 11, slide 17: Severity of the problems found. Yellow and orange (2 and 3) are the tasks that were flagged. The tests (middle) had more serious problems than the problem statements (left). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

38.3% were flagged for an underspecified problem statement and 61.1% for unfair tests. Altogether 68.3% were filtered out (slide 17). The result, SWE-bench Verified, is a set of 500 tasks. GPT-4o's score went from 16% on the original benchmark to 33.2% on the new one (slide 18). In evaluation, broken tasks hide what a model can do. In training, they give wrong rewards.

**How to read quality labels.** Such judgments are partly subjective. Because the most severe label wins, labels of 2, 0 and 0 count as a 2 (≈19:24–20:10). John Yang finds that reasonable for an evaluation, which should be strict. If you are collecting many tasks for training, you might choose differently. For a subjective filter, such as code style, John Yang's advice is that it does not have to be universally correct, but you must be able to apply it reliably (≈20:10–20:59).

## Checking without people

### APIGen: three checks for tool calls

People are expensive, so researchers tried to let programs and models do the checking (slide 19, ≈21:44–24:02). APIGen (Liu et al., 2024) takes a library of APIs and a set of example questions, and has a model write new questions together with the function calls that answer them. Each pair then passes three checks:

1. **Format.** Are the calls well-formed?
2. **Execution.** Do they run? John Yang describes this as replaying the actions and getting the same observations again. That removes randomness, so that the model does not learn from results it will never see again.
3. **Meaning.** A language model judges whether the results match what the question asked for. John Yang calls this the more "amorphous" step, where ideas about quality and variety come in.

![Slide 19 — APIGen: automated data verification](../raw/images/11-data-selection-and-quality/slide-19.jpg)

*Lecture 11, slide 19: Bottom left: the three checks run from right to left, format, execution, meaning. What passes is used as new examples (dashed arrow). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

### CodeMidas: checks for coding tasks

CodeMidas (Ye et al., 2026), from Xiaomi's MiMo team, builds coding environments from source code alone, without issues, pull requests or existing tests (slide 20, ≈24:48–30:13). It removes a piece of code, makes a task of writing it, and builds tests from what the original code outputs. Of 22,575 tasks at the start, 5,545 are left at the end.

![Slide 20 — CodeMidas: coding RL environments from source code alone](../raw/images/11-data-selection-and-quality/slide-20.jpg)

*Lecture 11, slide 20: The funnel in the middle shows how many tasks survive each step. The panels on the left and right show what each step checks. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

- **Tests ask only for what the task states** (slide 21). If the task says "raise `ValueError` on bad input" and does not give the message, the test must not check the message. That is the `sklearn-14520` problem again. According to John Yang, pipelines often search the tests for hard-coded messages, and then either add the message to the problem statement or drop the task (≈25:35).
- **Six runs in fresh containers** (slide 22, ≈26:21–27:53). The untouched starting code must fail twice, which shows that the task is not already solved. The reference solution must pass four times, which catches flaky tests. Tests may be flaky because of race conditions or because they run in parallel. Four runs are a practical number, not a guarantee.
- **Three filters after agents have tried the task** (slide 23, ≈27:53–28:40). Drop it if agents told to look for leaks find the solution. Drop it if a reviewer finds that the verifier judged wrongly. Drop it if every attempt passes, or every attempt fails.

**Does it pay off?** On all three evaluations, 3,000 filtered tasks beat 8,000 unfiltered ones, and 5,000 do better still (slide 24, ≈28:40–30:13):

| Training tasks | SWE-bench Pro | DeepSWE | CodeMidas's own test |
| --- | --- | --- | --- |
| 1,000 filtered | 52.86 | 17.57 | 41.30 |
| 3,000 filtered | 54.02 | 19.05 | 43.22 |
| 5,000 filtered | 54.40 | 21.70 | 44.73 |
| 8,000 unfiltered | 53.81 | 17.11 | 40.24 |

The size of the gain varies: 0.59 points on SWE-bench Pro, but about 4.5 on the other two. And quality does not replace quantity completely. On SWE-bench Pro, 1,000 filtered tasks do worse than 8,000 unfiltered ones. A student asked whether such gains justify the work; the answer is [on the lecture page](11-data-selection-and-quality.md#questions-from-the-room).

## Learnable: the model must sometimes succeed

In RL as it is used here, the model tries each task several times, and the attempts are compared with each other. An attempt's advantage, which decides how strongly it is encouraged or discouraged, is (slide 25):

$$\text{advantage} = \frac{\text{reward} - \text{group mean}}{\text{group std}}$$

The group is the set of attempts at one task, and "std" is the standard deviation of their rewards. If all attempts get the same reward, each one equals the mean. The advantage is zero, and nothing is learned. With eight attempts, you want tasks that the model solves at least once and at most seven times (≈31:01–31:47). This comes from [GRPO](ppo-and-grpo.md#grpo-compare-outputs-with-each-other).

![Slide 25 — DAPO: identical rewards give no gradient](../raw/images/11-data-selection-and-quality/slide-25.png)

*Lecture 11, slide 25: Top: some attempts succeed and some fail, so there is something to compare. Bottom: all succeed, and the gradient is zero. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

### DAPO: refill the batch

As the model improves, more and more tasks are solved every time. In the DAPO paper (Yu et al., 2025), by the end of training over half of the samples were ones the model always got right, read off the chart on slide 26. They cost compute and teach nothing.

![Slide 26 — DAPO: more prompts become all-correct as the model improves](../raw/images/11-data-selection-and-quality/slide-26.jpg)

*Lecture 11, slide 26: The share of samples that the model solves in all of its attempts. It rises from zero to more than half during training. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

DAPO's remedy on slide 27 is **dynamic sampling**: keep drawing prompts, throw away those that are all right or all wrong, and stop when the batch is full of mixed ones. It reaches the same accuracy on the AIME benchmark after about 2,300 steps instead of about 6,100 (read off the chart). Each step costs more, because more samples are drawn.

![Slide 27 — DAPO: dynamic sampling](../raw/images/11-data-selection-and-quality/slide-27.jpg)

*Lecture 11, slide 27: Purple uses dynamic sampling and light blue does not. The vertical dashed lines mark where each reaches its best accuracy. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Aloud, John Yang describes DAPO differently, as keeping the environments fixed and rewriting the prompts to make them harder (≈34:52). The slides do not show that. The idea itself is useful: if a problem statement gives away part of the solution, a version that reveals less makes the same task harder, as long as it can still be solved (≈34:52–35:39).

### LEGO-RL: screen for difficulty

LEGO-RL (Du et al., 2026) applies the idea to software tasks (slides 28–30, ≈36:28–38:45). Rules and builds cut 36,884 candidates to 21,681 valid tasks. In the validity check, about 2.5% of the inspected tasks had verifiers that applied the reference patch wrongly. Then the model tries each task four times. Only tasks solved one, two or three times are kept, and 2,699 are left.

![Slide 29 — LEGO-RL: keep tasks solved 1–3 times out of 4](../raw/images/11-data-selection-and-quality/slide-29.png)

*Lecture 11, slide 29: Keep the middle. Tasks that are never solved or always solved are dropped. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

So most valid tasks were useless for this model at that moment: in the unscreened pool, 72.7% were never solved and 13.4% always.

![Slide 30 — LEGO-RL: training without the difficulty screen](../raw/images/11-data-selection-and-quality/slide-30.jpg)

*Lecture 11, slide 30: Four training sets of equal size. Grey is chosen at random; the blues are screened, darker meaning easier. Grey ends where it began, both on held-out tasks (left) and in training (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Training on the random pool did not improve the model. Tasks solved one to three times out of four, or two to three, brought the solve rate on held-out tasks from about 0.63 to about 0.69. Tasks solved only once or twice helped less, reaching about 0.66 (all read off the chart). In the right panel only the slopes can be compared, because each set has its own level.

Is it better, then, to train on the harder or the easier part of the learnable tasks? John Yang does not draw a conclusion. Papers disagree, and "the verdict is still out" (≈37:59).

## Fresh: choose again as the model improves

A pool that fits the model today will not fit it later. In LEGO-RL, the share of tasks solved eight times out of eight rose by 11.1 points between the first and third pass over the data with one harness, and by 8.8 with another (slide 31, ≈38:45). Under the OpenHands SDK, tasks without any variation, always or never solved, went from 44.7% to 51.4% of the pool.

![Slide 31 — LEGO-RL: the task pool goes stale](../raw/images/11-data-selection-and-quality/slide-31.jpg)

*Lecture 11, slide 31: Light bars are the first pass, dark bars the third. The dark bar at 8 is much taller: more tasks have become too easy. Left and right are two harnesses. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

John Yang's worked example (≈34:05–34:52): try all 10,000 tasks. Suppose 8,000 are never solved and 500 are always solved. Train on the remaining 1,500 for a while. Then run the improved model on the 8,000 again, and move those it can now sometimes solve into training. If the tasks cover a range of difficulty, the pool acts as a curriculum. The same can be done with whole benchmarks, from HumanEval to SWE-bench to Terminal-Bench (≈35:39–36:28).

### WebRL: a curriculum that writes itself

WebRL (Qi et al., ICLR 2025) does this for web agents (slides 32–34, ≈38:45–41:51). It names three problems: too few training tasks, sparse feedback, and a policy whose behavior drifts during training. Its answers include a **self-evolving curriculum**, which generates new tasks from the attempts that failed, and a model that judges the outcome of each run and so provides the reward.

![Slide 33 — WebRL: self-evolving curriculum and outcome-supervised reward model](../raw/images/11-data-selection-and-quality/slide-33.jpg)

*Lecture 11, slide 33: Left: failed runs (red) lead to new tasks, and successful ones (green) go into a replay buffer. Right: WebRL's success rate (red) over eight phases, against other methods. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Llama-3.1-8B went from 4.8% to 42.4% on WebArena-Lite, and a 70B model reached 47.3% (slide 34). The chart on slide 33 begins at about 20%, the level of the line marked "SFT", so not all of the gain need come from the curriculum. The slides do not say what the 4.8% model had been trained on.

When a model writes its own training tasks, they can drift toward the test. A student raised this, and [the discussion](11-data-selection-and-quality.md#questions-from-the-room) is on the lecture page.
