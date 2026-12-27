# Building training environments: mined, synthesized and simulated

**Covered in:** [lecture 10](10-data-for-agents.md), 38:05–41:09, 47:20–48:08 and 1:04:29–1:15:23. Slide numbers are lecture 10's. What an environment consists of is on [trajectories and environments](trajectories-and-environments.md). How to write a single good task by hand is on [writing agent tasks](writing-agent-tasks.md), and which tasks to keep on [selecting training tasks](selecting-training-tasks.md).

Training by reinforcement learning needs many tasks, each with a place to work and a check that can be trusted. The lecture covers four ways to get them at scale: mine them, break working software, simulate the systems and users involved, or let a model play the environment.

| | Tasks | Where the task comes from | Where the check comes from |
| --- | --- | --- | --- |
| SWE-rebench | 21,336 from 3,468 repositories | real issues and pull requests | tests in the pull request |
| SWE-smith | 50,137 from 128 repositories | bugs put in on purpose | the repository's own tests |
| R2E-Gym | 8.1K | ordinary commits; a model writes the issue | generated tests |
| AgentScaler | not stated on the slides | chains of dependent tool calls | the final state of a database |

## Mining GitHub: SWE-rebench

**SWE-bench** is the starting point (slide 31, ≈38:05–39:37). A model gets a repository and an issue, and must resolve the issue. The check uses the tests that came with the real fix: some must fail before the change and pass after it. It was released as a benchmark with 2,294 tasks.

![Slide 31 — Mined from the web + world: SWE-rebench (task formulation)](../raw/images/10-data-for-agents/slide-31.jpg)

*Lecture 10, slide 31: The model gets an issue and a code base and proposes a change. The tests in the first three rows failed before and pass after. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Teams soon automated its construction. Crawl pull requests and issues, match them, take the code as it was *before* the fix, and confirm that applying the fix makes the tests pass. **SWE-rebench** (Badertdinov et al.) scaled this to 21,336 tasks (slide 32, ≈39:37). A language model reads each repository's files and proposes how to install it, and a run of the tests shows whether that worked.

![Slide 32 — Mined from the web + world: SWE-rebench (collection pipeline)](../raw/images/10-data-for-agents/slide-32.jpg)

*Lecture 10, slide 32: Filtering, environment setup and labeling (left), and the prompt that asks a model for installation steps (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**Why the tests can be trusted.** People who fix a bug often add a test, so that the bug does not return. Those tests fail without the fix and pass with it, which makes them a ready check (≈47:20–48:08).

**Quality control** raises questions at every step (≈40:23–41:09):

- Which repositories are worth using? Should you go by stars, by issues, by pull requests, and why?
- What if code from 2019 can no longer be installed in 2026?
- What if the pull request has no tests? Should you add some?
- Do the tests really match the problem statement?

**Yield is low.** By John Yang's account, only about 10% of the pull requests that the SWE-bench authors tried became tasks. For SWE-rebench it was more like 500,000 pull requests for 20,000 tasks (≈1:05:16–1:06:02).

## Breaking working code: SWE-smith

SWE-smith (Yang et al., 2025), John Yang's own work, turns the problem around (slide 48, ≈1:06:02–1:07:37). Take the current version of a well-kept repository such as NumPy, where all tests pass. Damage the code until some test fails. That is a task, and the check already exists.

![Slide 48 — Synthesized tasks and environments: SWE-smith (pipeline)](../raw/images/10-data-for-agents/slide-48.jpg)

*Lecture 10, slide 48: A repository is installed once, bugs are put in by one of four strategies, and each becomes a task with an issue and failing tests. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

There are several ways to damage code (slide 49, ≈1:07:37):

- **Procedural:** parse a function into a syntax tree and change it at random, for instance by removing a conditional.
- **LM-generated:** ask a language model to change a function or to rewrite it, so that something breaks.
- **Combine** several bugs.
- **PR mirroring:** recreate the bug that a real pull request fixed.

| Strategy (slide 49) | Candidates that break a test | Tasks | Cost per candidate |
| --- | --- | --- | --- |
| Combine | 96.9% | 10,092 | 0.00¢ |
| LM modify | 56.0% | 17,887 | 0.38¢ |
| LM rewrite | 35.0% | 4,173 | 3.93¢ |
| PR mirror | 33.8% | 2,344 | 5.53¢ |
| Procedural | 40.2% | 15,641 | 0.00¢ |
| Total | 50.1% | 50,137 | 2.32¢ |

![Slide 49 — Synthesized tasks and environments: SWE-smith (statistics)](../raw/images/10-data-for-agents/slide-49.jpg)

*Lecture 10, slide 49: Tasks per repository by category (left), and the yield and cost of each strategy (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

The slide puts the human work at about 20 hours. In the paper's experiments, PR mirroring tended to give the best tasks to train on (≈1:08:24). It is also the most expensive strategy in the table, with the lowest yield. Lecture 2 shows what training on these tasks achieved: see [the LLM training pipeline](llm-training-pipeline.md#training-for-agents-swe-smith).

### Why fifty thousand?

A student asked what the motivation was (≈1:08:24–1:09:59). SWE-Gym, by groups at Berkeley and UIUC, had repeated SWE-bench's way of collecting tasks to see what training on them would do, and also got only about 2,000. The aim of SWE-smith was a set more than ten times larger. SWE-rebench actually came out *after* SWE-smith. A year later, John Yang adds, 50,000 is "like nothing": there are millions of environments.

## Dropping the pull request: R2E-Gym

R2E-Gym (Jain et al., 2025) asks why a task needs a pull request with an issue and tests at all (slide 50, ≈1:09:59–1:11:32). The code change is what matters, so take ordinary **commits**. Generate the tests, and have a model write the issue by working back from the change. This gives 8.1K tasks.

![Slide 50 — Synthesized tasks and environments: R2E-Gym](../raw/images/10-data-for-agents/slide-50.jpg)

*Lecture 10, slide 50: Left: 2.5 times as many environments as from human pull requests. Middle and right: results on SWE-bench Verified. The 51.0% comes from choosing among several attempts. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

The general lesson is that when real data has some part that is rarely there, you should not hunt for the few complete cases. Have a model make the missing part (≈1:10:46–1:11:32).

## Tool use: AgentScaler

AgentScaler (Fang et al., 2025) does this for agents that call tools (slides 47 and 51, ≈1:11:32–1:12:18). It treats every tool call as a read or a write on a database. A simulated database behind the interface of a real API then stands in for the real service. The agent's work can be checked in two ways: against the expected sequence of actions, and against the expected final state of the database.

![Slide 51 — Synthesized tasks and environments: AgentScaler](../raw/images/10-data-for-agents/slide-51.jpg)

*Lecture 10, slide 51: A simulated user talks to the agent (left), whose tool calls read and write databases (middle). Both the actions and the final state are compared with a reference (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## Simulated users

An agent in customer service has to deal with a person, so a training environment for it needs one too (slide 53, ≈1:12:18–1:13:04). A language model can play that part.

![Slide 53 — Simulated users and environments: overview](../raw/images/10-data-for-agents/slide-53.png)

*Lecture 10, slide 53: A language model can stand in for the user (left) or for the environment (right). The agent trains against both. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**τ-bench** (Yao et al., 2025) is the best-known example. A model plays the customer of a shop or an airline, and grading compares the final database with the goal (slide 54). It is described under [evaluating tool use](evaluating-tool-use.md#τ-bench-a-tool-an-agent-and-a-user). John Yang had not seen a proper training set made from it. Anyone who wants one must vary the users as well as the tasks (≈1:13:04–1:13:51). Some are hostile, some are reluctant to share information, and some change their request halfway.

**APIGen-MT** (Prabhakar et al., 2025) builds such conversations in two phases (slides 55–56; the lecture passes over them quickly). First a model proposes a task together with the correct actions. The proposal must run, and must win a majority vote of model reviewers. Then a simulated person talks with an agent, and the conversation is kept if the agent's actions and outputs match the correct ones.

![Slide 55 — Simulated users and environments: APIGen-MT, task generation](../raw/images/10-data-for-agents/slide-55.jpg)

*Lecture 10, slide 55: Phase 1: tasks are generated, checked and voted on. Failed ones go back with feedback. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

![Slide 56 — Simulated users and environments: APIGen-MT, trajectory collection](../raw/images/10-data-for-agents/slide-56.jpg)

*Lecture 10, slide 56: Phase 2: a simulated person chats with the agent, and only conversations that match the reference are kept. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## A model as the environment: DreamGym

DreamGym (Chen et al., 2026) goes furthest (slide 57, ≈1:13:51–1:15:23). A real environment is a web page, or a container with your code in it. Here a language model plays that part. Instead of running `ls` in a container, you give `ls` to a model, and it writes what the terminal would have shown. It predicts the reward as well.

![Slide 57 — Simulated users and environments: DreamGym](../raw/images/10-data-for-agents/slide-57.jpg)

*Lecture 10, slide 57: Left: a real environment (a) against an experience model (b). Right: the model returns states and rewards, and new tasks are generated for the agent. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

As far as John Yang can tell, this has not taken off in the open yet. It fits a belief that some researchers hold: a really capable model should understand the world, and so be able to predict what follows an action, as well as choose one.

Slide 53 sums up simulation. The payoff is cheap, unlimited practice. The risk is that agents learn the simulator's mistakes.
