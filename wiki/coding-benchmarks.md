# Benchmarks for coding: from similar text to working software

**Covered in:** [lecture 15](15-coding-agents.md), 20:18–42:56 and 1:13:20–1:21:10. Slide numbers are that lecture's. The benchmarks of other lectures are on [agent benchmarks](agent-benchmarks.md).

Around 2020, generated code was judged by how much it looked like a reference solution. By 2024 a model worked in a terminal, and hidden tests decided whether its code was right (slide 50). This page follows that change as the lecture does, through three observations, and then looks at what is measured now. The question that moves the field each time is "the models can do this now, but what about this" (≈38:13).

| Observation | What was unrealistic | Answer |
| --- | --- | --- |
| Similar code is not correct code | the grading | HumanEval: run the code against tests |
| Coding is interactive | the setting | InterCode: a terminal and many turns |
| Real tasks are much harder | the problems | SWE-bench: issues in real code bases |

(Slides 28, 34 and 42; ≈37:24.)

## HumanEval: run the code

Code that is nearly identical to a correct solution can still be broken. Slide 29 shows it with the factorial function. Candidate A is recursive and looks quite different from the reference, so it gets a BLEU score of 23, and it is correct. Candidate B differs by a small slip in the loop's bounds. It scores 86, and it is wrong (≈21:51–23:27).

![Slide 29 — Observation 1: same behaviour, very different code (BLEU against tests)](../raw/images/15-coding-agents/slide-29.jpg)

*Lecture 15, slide 29: The low-scoring candidate passes the test, and the high-scoring one returns 24 where 120 is expected. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

Later papers checked whether similarity could at least serve as a stand-in for running the code when training a model. "Generally, the conclusion is not really" (≈22:39).

**HumanEval** (Chen et al., 2021), from OpenAI, made the switch to execution. It came with Codex, which at that time was a model and not a coding harness (≈25:00–25:45). It has 164 original problems, each a Python function to write from its description, checked by unit tests (slide 31). They are like easy to medium interview questions (slide 32).

The paper also made $\mathrm{pass@}k$ ([explained here](reporting-repeated-runs.md)) the standard metric for code: the chance that at least one of $k$ attempts is right. Neural models, unlike symbolic methods, give a different answer each time, and a single try varies too much (≈26:32–27:17). For the largest Codex model, with 12 billion parameters, $\mathrm{pass@}1$ was 28.81% and $\mathrm{pass@}100$ was 72.31% (slide 33). Going from about 30% on easy problems to today's results took five years, which John Yang finds "mind blowing" (≈27:17).

**Like a person, or just correct?** Tests leave this question open (≈23:27–25:00). A year before the lecture people complained that Claude filled code with `try`-`except` statements. The hypothesis is that training had rewarded it for not raising errors, so it hid them instead of fixing the cause. How much to value readable, human-like code, and how much a solved task, is a pendulum that keeps swinging, and both sides have a case. It is also an example of a [reward that misses its aim](what-agent-data-teaches.md).

## InterCode: let the model iterate

HumanEval, APPS and MBPP all go from problem to code in one step (slide 35, ≈28:49). People do not work like that. They write, run, see an error and revise (slide 34).

**InterCode** (John Yang et al.) took existing benchmarks of this kind, among them NL2Bash and a set of SQL questions, and put a terminal around them. The model acts in a [ReAct](reasoning-in-agents.md) loop: it issues a command, reads the output, and goes on for up to $n$ turns, in a Docker container (slides 36–39, ≈28:49–30:23). Much of the work was plumbing, since connecting a model to a terminal was not as simple then as now. But it contains the building blocks used ever since.

![Slide 39 — Observation 2: the ReAct loop and the InterCode environment](../raw/images/15-coding-agents/slide-39.jpg)

*Lecture 15, slide 39: Left: the loop of thought, action and observation. Right: a benchmark defined by a Dockerfile, a dataset and a reward function. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

Success rates on Bash tasks, with one attempt and with up to ten turns (slide 40, all file systems together):

| Model | Single turn | Up to 10 turns |
| --- | --- | --- |
| gpt-4 | 34.0 | 48.5 |
| gpt-3.5-turbo | 34.5 | 46.5 |
| text-davinci-003 | 24.6 | 38.7 |
| chat-bison-001 | 17.7 | 19.2 |

Every model improved overall. The slide says that they do better "on all tasks", but for two models the score on one of the four file systems did not change.

John Yang points out two limits himself. The multi-turn setting also told the model that its answer was wrong, which leaks information and is "unfair" (≈34:17–35:05). And the gains were modest, which showed that the models, trained for chat, were not ready for this. It helped motivate the labs to train for such settings too (≈35:05–35:50).

![Slide 41 — Observation 2: success rate against number of interaction turns](../raw/images/15-coding-agents/slide-41.jpg)

*Lecture 15, slide 41: Right, on SQL: gpt-4 (blue) climbs from under 10% to over 70% with more turns, gpt-3.5 (green) reaches about 47%, and the other models stay nearly flat. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

He calls the chart on slide 41 a very early [test-time compute](test-time-scaling.md) chart. Weaker models flatten out, and GPT-4 keeps improving. If a model solves a task only sometimes, perhaps its weights can be moved towards the runs that succeed, and in his view such curves were an early inspiration for the interest in [reinforcement learning methods such as GRPO](ppo-and-grpo.md) (≈36:36–37:24).

## SWE-bench: real repositories

"You don't actually use LeetCode day to day" (≈37:24–38:13). A real code base has many interfaces, dependencies, documentation and users. The work is to understand it, find where a bug is, follow its style, and choose between solutions with different consequences (slide 44).

**SWE-bench** (Jimenez et al., 2023) turns the everyday record of open-source work into tasks. Someone reports an issue, and later a pull request that fixes it is merged. Give the model the issue and the code as it was before, and check its patch with the tests (slides 45–47).

![Slide 46 — (3) Real coding tasks are way harder: turning issue-PR pairs into a task (SWE-bench)](../raw/images/15-coding-agents/slide-46.jpg)

*Lecture 15, slide 46: Issue and code base go in, the model writes a patch, and the tests that failed before must now pass. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

Two properties made it work:

- **It scales.** Writing 1,000 tasks by hand takes a very long time. Issues with their fixes already exist in large numbers. A natural source of tasks is "really advantageous", and John Yang thinks that this point gets a bit lost today (≈39:00–40:36). Its 2,294 tasks come from 12 Python repositories, 850 of them from django (slide 48).
- **It adds a new sub-problem: finding the place.** The average code base has 3,010 files, and the average fix changes 1.7 of them (slide 48). Early agents spent about 90% of a run looking around, often without finding what they needed (≈41:23).

![Slide 49 — (3) Real coding tasks are way harder: models struggle on SWE-bench](../raw/images/15-coding-agents/slide-49.jpg)

*Lecture 15, slide 49: Claude 3 Opus, the best model shown, resolved 3.79% of the issues. Claude 2 did worse as the input got longer (middle). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

[SWE-agent](swe-agent.md) describes how agents raised these numbers, and [agent benchmarks](agent-benchmarks.md#swe-bench-github-issues) has more on the benchmark itself.

## Reward the result, or the way there?

A student asked how you would reward a conversation of many turns, for example with a customer (≈30:23–33:29). An **outcome reward** looks only at the result. A **process reward** also grades how the model got there. In coding, outcome rewards are more popular, because process rewards bring strange behavior under training pressure: reward lines of documentation, and the model writes "a paragraph" to collect the reward. They could still help if you want code that people can read.

For customer service, John Yang points to [τ-bench](evaluating-tool-use.md), which also rewards the outcome. If the customer wants to cancel an order, check that the database says it is canceled. He has not seen popular benchmarks that add rules such as "within 10 turns" or "be nice", and thinks that people dislike benchmarks that prescribe too much.

## What comes after SWE-bench

Is there still room for a coding benchmark, with models "superhuman in many ways"? He says yes, though good problems are harder to find (≈1:13:20–1:14:07). Benchmarks and models now drive each other (slide 75): a benchmark shows what models cannot do, similar tasks are made [at scale](building-training-environments.md), models train on them, and the next benchmark is needed.

![Slide 76 — Evaluation Pt. 2: timeline of benchmarks across Claude model releases](../raw/images/15-coding-agents/slide-76.jpg)

*Lecture 15, slide 76: Which benchmarks were reported with each Claude release. HumanEval gives way to SWE-bench Verified in late 2024, and newer ones follow in quick succession. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

If you want to work close to the frontier, building a benchmark is in his view "a really, really good place to start" (≈1:14:07–1:14:52).

**More of SWE-bench** (slide 77, ≈1:14:52). SWE-bench Verified (August 2024) is a subset checked by people. Others add programming languages (Multilingual, Multi-SWE-bench, SWE-PolyBench), images (Multimodal), science, longer tasks (Pro), or recent issues that no model has seen in training (SWE-bench Live).

**Terminal-Bench: from code to artifacts** (slide 78, ≈1:14:52–1:18:00). Its tasks are written by hand, today more often designed together with AI. John Yang praises its versions, which treat a benchmark as something living that needs repairs. He recommends comparing 1, 2.1 and 4.0. In the first, about 60% of the problems were software engineering. By version 4 there is "basically no more" software for its own sake. The tasks ask whether a model can create or handle large artifacts, such as a training run or a game built from a long description. So do not think only of broken code to repair. Any digital thing that can be made through code could be a task: a film with Blender, a painting, a Mac app. "The code is simply just the action space" (≈1:17:15). On slide 78 the best scores are 87.4% on version 2.1 and 64.8% on 4.0. Its design is on [Terminal-Bench and Harbor](terminal-bench-and-harbor.md).

**AI research** (slide 79, ≈1:18:00–1:18:49). MLE-bench uses machine learning competitions from Kaggle. PaperBench asks an agent to replicate a paper, graded with a rubric by a language model. PostTrainBench gives it a base model and 10 hours on one GPU to improve the model, with a judge that looks for cheating.

![Slide 79 — Evaluation Pt. 2: MLE-bench, PaperBench and PostTrainBench](../raw/images/15-coding-agents/slide-79.jpg)

*Lecture 15, slide 79: Three benchmarks in which the agent does machine learning: competitions (top left), training a model (bottom left), and replicating a paper (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**A code base from scratch** (slide 80, ≈1:18:49–1:19:37). This is the direction John Yang likes most. Commit0 gives a library with empty functions, NL2Repo a description, and ProgramBench only a finished program and its documentation. In ProgramBench the agent has to write a program that behaves the same. The first motivation was to measure "vibe coding". On NL2Repo the best score shown is 40.2.

![Slide 80 — Evaluation Pt. 2: Commit0, NL2Repo and ProgramBench](../raw/images/15-coding-agents/slide-80.jpg)

*Lecture 15, slide 80: Fill in empty functions (left), rebuild a program from its behavior (top right), and results for writing a repository from a description (bottom right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**Security** (slide 81, ≈1:19:37–1:20:24). Cybench uses capture-the-flag exercises. CyberGym has 1,507 real vulnerabilities from 188 projects, which the agent must reproduce. Security could also be a contest, with one model attacking a website and another defending it. Such [competitive benchmarks](agent-benchmarks.md#codeclash-code-bases-that-compete) are much slower to saturate.

**Finding the problem yourself** (slide 82, ≈1:20:24–1:21:10). In SWE-sweep the agent gets a repository and no hint about what is wrong, and has to find and fix as many bugs as it can. Today people still tell a model each thing to do. John Yang's open question is whether a benchmark can fairly test an agent that also decides what to work on.

![Slide 82 — Evaluation Pt. 2: SWE-sweep and SWEeper-bench](../raw/images/15-coding-agents/slide-82.jpg)

*Lecture 15, slide 82: SWE-sweep (top) gives only the code base. SWEeper-bench (bottom) covers the whole cycle, from discovering a problem to fixing it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*
