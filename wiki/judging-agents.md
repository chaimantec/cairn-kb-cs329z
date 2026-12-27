# Judging agents: trajectories, screenshots, and judges that act

**Covered in:** [lecture 13](13-llm-as-judge.md), 1:00:37–1:10:46. Slide numbers are lecture 13's.

[Judges of text](llm-as-a-judge.md) read an answer and score it. An agent leaves more behind: a trajectory of actions, and an environment it has changed. This page covers three papers on judging that. John Yang calls it the most cutting-edge of the three phases of judging (≈59:50). The slides ask three questions (slide 55):

1. Can a model tell whether an agent's trajectory succeeded?
2. Can the judge act like an agent and inspect the environment itself?
3. How reliable are such judges compared with experts?

**Why it is needed.** Suppose a model builds a copy of Minecraft. You cannot paste the whole program into a judge's context and ask for a grade. But a judge that is itself an agent could click the buttons, move between screens, and check that it works and looks right (≈1:00:37–1:01:24).

## WebVoyager: judge the screenshots

WebVoyager (He et al., ACL 2024) is an agent that carries out tasks on live websites such as Amazon, Booking and GitHub. A live site has no answer key and no database that you can inspect. So the authors save screenshots as the agent navigates, and give the screenshots and the final answer to GPT-4V, a model that can read images. People grade the same tasks, to check the judge (slides 56–57).

![Slide 57 — WebVoyager: method, screenshots of a trajectory](../raw/images/13-llm-as-judge/slide-57.jpg)

*Lecture 13, slide 57: Left: six steps of one task on Apple's site. The numbered boxes are the elements that the agent can click. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

The judge agrees with people 85.3% of the time, with a kappa (agreement corrected for chance) of 0.70 (slide 59). That is with the full trajectory. In the rows labeled k = 1, 2 and 3, agreement is 75.3%, 79.7% and 81.3%. The slide does not define k, but John Yang describes these experiments as giving the judge only part of the information. The lesson is to think about **which artifacts of a run the judge needs to see** (≈1:06:04–1:06:51).

Two cautions from the slides:

- **Good overall, less good in places.** GPT-4V's scores follow human labels closely on average, but on single websites they can differ by more than 10 points (slide 58). On Coursera the two figures are 73.8% and 57.9%. (The slide does not label its rows; the starred ones appear to be the automatic scores.)
- **The judge matters.** For the same runs of the GPT-4V agent, GPT-4V reports 57.1% success, Claude 3 Opus 55.1% and GPT-4o 63.0% (slide 59).

*A difference between speech and slides.* John Yang first explains WebVoyager as a way to grade a model that *recreates* a website such as Airbnb: an agent explores the real site, and its path is replayed on the copy (≈1:02:59–1:04:31). The slides do not describe that. They show an agent doing users' tasks on real sites, and a judge reading its screenshots, which also fits the description of the method given a little later (≈1:05:16).

## Autonomous evaluation: use the verdict to improve the agent

Agents for the web and for phones are usually graded by checks that people wrote by hand, as in [OSWorld](agent-benchmarks.md#osworld-the-whole-computer). Pan et al. (COLM 2024) ask whether a model can judge the trajectory instead, and whether that verdict can make the agent better (slide 60, ≈1:06:51–1:07:37).

![Slide 60 — Autonomous Evaluation of Digital Agents: motivation](../raw/images/13-llm-as-judge/slide-60.jpg)

*Lecture 13, slide 60: Left half: two ways to build the judge. Right half: two ways to use its verdict. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

**Two ways to build the judge** (≈1:08:23). In *caption-then-reason*, a vision model describes each screenshot in words, and a language model decides from the descriptions. In the *end-to-end* version, a strong vision model looks at the trajectory and decides directly.

**Two ways to use the verdict** (slide 60). After a failure, the agent can reflect and try again, as in [Reflexion](reasoning-in-agents.md). Or you keep only the good steps and fine-tune on them, which is called filtered behavior cloning.

| Agreement with the reference (slide 63) | GPT-4V | Captions + GPT-4 | Captions + Mixtral | Qwen-VL-chat |
| --- | --- | --- | --- | --- |
| WebArena | 80.6% | 82.1% | 74.4% | 68.0% |
| Android | 90.6% | 89.8% | 92.9% | 70.2% |

The slide's headline, "74.4 to 92.9%", leaves out the last column.

As a signal for trying again, the GPT-4V judge raises an agent's success on WebArena from 15.6% to 20.2% after three more rounds, a relative gain of 29%. With the benchmark's own checks in place of the judge, it reaches 25.9%. The slide also reports a gain of about 75% for an agent on iOS, without a figure.

![Slide 63 — Autonomous Evaluation of Digital Agents: findings](../raw/images/13-llm-as-judge/slide-63.jpg)

*Lecture 13, slide 63: Bottom right: success over repeated tries. The dashed blue line uses the benchmark's own checks; the space below it is the cost of an imperfect judge. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

**Where such a judge goes wrong** (slide 61). An agent finds a 16-minute drive to a Walmart. The captioning model leaves out the driving time and reports the time by public transport, 1 hour 43 minutes, as the drive. The judge then rejects a correct answer. With GPT-4V looking directly, the error goes away. The second example is about posting "lgtm" on a merge request. The agent stopped early with an error, but the judge's text notices that the comment was posted and calls the task a success. (The figure still marks it "FAILURE", which looks like a slip.)

![Slide 61 — Autonomous Evaluation of Digital Agents: method and two example judgments](../raw/images/13-llm-as-judge/slide-61.jpg)

*Lecture 13, slide 61: Each example shows the task, the agent's actions, and the judge's reasoning and verdict. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

John Yang takes a more careful lesson from this work than the headline does. Out of the box, models "are actually not particularly good" at telling from a trajectory whether the agent succeeded, and some studies of coding agents show the same (≈1:09:10).

## Agent-as-a-Judge: let the judge look around

Agents often produce a folder of files, not an answer. Agent-as-a-Judge (Zhuge et al., ICML 2025) gives the judge tools to explore that workspace: find files, read them, search, and check the trajectory (slides 64–65).

![Slide 64 — Agent-as-a-Judge: motivation](../raw/images/13-llm-as-judge/slide-64.jpg)

*Lecture 13, slide 64: Left: a model compares two texts. Middle: a judge agent opens both workspaces and finds that only one contains the image that was asked for. Right: a person would do the same, but slowly. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

The test is DevAI: 55 tasks in AI development with 365 requirements in total. Requirements depend on each other, so the image must have the right resolution only after the script works (slide 65). Each requirement is a small question that can be answered, which makes this a rubric for every task.

| Agreement with experts (slide 66) | MetaGPT | GPT-Pilot | OpenHands |
| --- | --- | --- | --- |
| Language model as judge | 84.15% | 65.30% | 60.38% |
| Agent as judge | 88.52% | 83.88% | 90.44% |

The columns are the three agents being judged. The slide sums this up as about 90% against about 70%, at roughly 97% less time and cost than a panel of three experts. The advantage is large for the last two systems and small for MetaGPT. This paper was covered quickly (≈1:09:59).

## How far to trust them

The slides' answer is "good enough to train with", but off by more than 10 points on some slices (slide 68). Before you rely on a judge for your own agent, [compare it with a small set of human labels](validating-llm-judges.md). To catch agents that cheat, see [monitoring trajectories](selecting-trajectories.md).
