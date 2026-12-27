# Trajectories and environments: the two kinds of agent data

**Covered in:** [lecture 10](10-data-for-agents.md), 7:10–10:15 and 14:11–23:27. Slide numbers are lecture 10's. How such data is made is on [collecting trajectories](collecting-agent-trajectories.md) and [building environments](building-training-environments.md), and which of it to keep on [selecting tasks](selecting-training-tasks.md) and [selecting trajectories](selecting-trajectories.md).

## Where agent data fits in training

A model is trained in stages, and each stage uses its own kind of data (slide 8, ≈7:10–8:44):

| Stage | Data |
| --- | --- |
| Pretraining | internet text and books |
| Supervised fine-tuning (SFT) and RLHF | conversations, which serve as demonstrations |
| Reinforcement learning (RL) | environments, which are places to practice |

"Agent data" usually means the last two. The slide takes this from a post by Andrej Karpathy, who adds that environments let a model act and see what happens, so it can hope to do better than imitating experts. The stages themselves are described on [the LLM training pipeline](llm-training-pipeline.md).

![Slide 8 — Motivation: the training phases of an LM](../raw/images/10-data-for-agents/slide-8.jpg)

*Lecture 10, slide 8: The three stages and their data, with Karpathy's post. The dark card is the stage that runs on environments. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**Why web text is not enough.** A forum answer can tell you to wrap a string in `strptime()`. In an environment, the model can search for the function, run the tests, see them fail, edit the file and see them pass (slide 9, ≈8:44–10:15).

## Trajectories

A trajectory is a recording of an agent solving a task (slide 13, ≈14:57–16:29). John Yang suggests thinking of a chat transcript stored as JSON. The difference is that the model's turns are actions, such as `ls`, and the replies are observations, such as the files in the folder. Following [ReAct](reasoning-in-agents.md), today's trajectories usually include thoughts as well. The sequence goes on until the agent submits. In products such as Codex or Claude Code, further requests from the user can come in between (≈17:15).

![Slide 13 — Types of Agent Data: trajectories and environments](../raw/images/10-data-for-agents/slide-13.png)

*Lecture 10, slide 13: A trajectory (left) is a sequence of thoughts, actions and observations. An environment (right) has a task, a sandbox and a verifier. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**What the model learns from it.** Not every token is a target. The system prompt, the task and the tool outputs are only context. The agent's own thoughts and actions are what the model learns to predict (slide 14, ≈17:15–18:00). In the slide's "loss mask", filled squares are learned and empty ones are not. So the model sees everything up to a certain point, and is trained to produce the next action. (Aloud, John Yang first says that the agent's commands are masked out, then corrects this to giving the model everything that leads up to the next action.)

![Slide 14 — Types of Agent Data: anatomy of a trajectory](../raw/images/10-data-for-agents/slide-14.jpg)

*Lecture 10, slide 14: One bug fix as a trajectory. Only the turns marked AGENT, with a filled square on the right, are learned. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

The format of the actions comes from the system around the model: tool calls, ReAct text or code. That causes a problem later, described under [overfitting to the harness](what-agent-data-teaches.md#overfitting-to-the-harness).

## Environments

An environment is a setting in which the model can take actions and get observations back. "Environment", "sandbox", "RL task" and "post-training task" are used interchangeably in the lecture. It has three parts (slide 15, ≈18:00–18:46):

1. **A problem statement**, such as a request to buy a certain item on amazon.com, or a bug report.
2. **The environment itself**: a terminal, a browser, a simulator or the real world.
3. **Verification.** Did the agent buy the right shoes? Did it really fix the bug?

![Slide 15 — Types of Agent Data: anatomy of a post-training task / environment](../raw/images/10-data-for-agents/slide-15.jpg)

*Lecture 10, slide 15: The agent reads the problem, works in the sandbox in a loop of actions and observations, and submits. Verification decides between pass and fail. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

This is the same structure as a benchmark task, which the [Terminal-Bench guest lecture](writing-agent-tasks.md) shows how to write.

**The two are connected.** Let a model work in an environment, which is called a **rollout**, record what it does, and you have a trajectory (≈16:29–17:15). One environment can therefore feed both kinds of training (slide 17, ≈21:10–21:55). Keep the good rollouts and imitate them, and that is SFT. Score every rollout and weight it by its reward, and that is RL. SFT copies what the data does. RL is closer to a playground: how the model gets there is up to it, and only the result is graded.

![Slide 17 — Types of Agent Data: training on trajectories versus environments](../raw/images/10-data-for-agents/slide-17.png)

*Lecture 10, slide 17: Many rollouts from one environment go two ways: curated for imitation (top), or scored for reinforcement learning (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

[Weight optimization](weight-optimization.md) goes further into both methods, and [PPO and GRPO](ppo-and-grpo.md) into how rewards become updates.

## Where the reward comes from

For trajectories, the target is the recorded action. For environments, something has to judge the result. Slide 16 orders the options from "reliable, but narrow" to "general, but fuzzy" (≈19:34–21:10):

| Check | How it works | Example in the lecture |
| --- | --- | --- |
| Code tests | run unit tests, which give the same answer every time | give a merge sort unsorted lists, and check that the results are sorted |
| Rubrics | a model or a person goes through a checklist | GDPval, whose economically valuable tasks may have no single right answer |
| LM as a judge | a model compares two or more solutions and ranks them | used where the result cannot be captured by a fixed rule |
| Human preference | people choose the better of two answers | Arena; AlpacaEval |

(AlpacaEval is named aloud with Arena, as an example of choosing between two answers; see [chat benchmarks](language-model-benchmarks.md#chat-benchmarks).) Lecture 13 covers judges in detail: see [choosing a grader](grader-types.md) and [language models as judges](llm-as-a-judge.md).

![Slide 16 — Types of Agent Data: where the reward comes from](../raw/images/10-data-for-agents/slide-16.png)

*Lecture 10, slide 16: Four sources of reward. Moving right, they fit more kinds of task and become less certain. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## How much data at each stage

Labs rarely say. DeepSeek is the lecture's one data point (slide 18, ≈21:55–22:42):

- **Pretraining:** 14.8 trillion tokens (V3).
- **SFT:** 1.5 million examples (V3).
- **RL:** 85,000 task prompts (V3.2). John Yang recalls that these rest on only about 1,500 environments, since one repository can hold many tasks.

For V3, the slide gives 2,664 thousand GPU hours of pretraining, 119 thousand for the middle stage and 5 thousand for post-training. One year later, for V3.2, the post-training budget exceeded 10% of pretraining. Post-training is still the lighter part in compute, but it has a large effect on how the final model behaves (≈22:42).

![Slide 18 — How much data at each stage?](../raw/images/10-data-for-agents/slide-18.png)

*Lecture 10, slide 18: Data (left) and GPU hours (right) by stage. The bars are not drawn to scale, so read the numbers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*
