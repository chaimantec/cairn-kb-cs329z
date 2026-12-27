# Weight optimization: fine-tuning, reinforcement learning and distillation

**Covered in:** [lecture 9](09-optimization.md), 51:21–1:15:24. Slide numbers are lecture 9's. How PPO and GRPO compute their updates is on [PPO and GRPO](ppo-and-grpo.md). For the whole training pipeline of a language model, see [lecture 2's page](llm-training-pipeline.md). For the alternative that leaves the weights alone, see [prompt optimization](prompt-optimization.md). Where the training data comes from is on [collecting trajectories](collecting-agent-trajectories.md) and [building environments](building-training-environments.md), and what can go wrong with it on [what agent data teaches by accident](what-agent-data-teaches.md).

Weight optimization changes the model itself. The lecture covers three ways to do it for agents. They differ in who produces the attempts the model learns from, and in how much it is told about each attempt (slides 99 and 104, ≈1:11:32–1:14:37):

| Method | Who acts | Feedback | Objective |
| --- | --- | --- | --- |
| [Supervised fine-tuning (SFT)](#supervised-fine-tuning-learn-from-a-teachers-runs) | teacher (*off-policy*) | on every token (*dense*) | make the teacher's behavior likely |
| [Reinforcement learning (RL)](#reinforcement-learning-learn-from-rewards) | student (*on-policy*) | one reward for the whole output (*sparse*) | maximize the expected reward |
| [On-policy distillation](#on-policy-distillation-play-and-be-coached) | student (*on-policy*) | on every token, from the teacher (*dense*) | stay close to the teacher on the student's own attempts |

## Supervised fine-tuning: learn from a teacher's runs

SFT uses the [cross-entropy loss](llm-training-pipeline.md#the-loss) from lecture 2: raise the probability of each token in a target output (slides 72–73, ≈51:21–52:54). For agents, the target is everything a teacher model did to complete a task (slide 74, ≈52:08–53:41). Run the teacher on many tasks in varied environments, keep the successful runs, and fine-tune the student on them. Lecture 11 asks whether success is the right rule: see [selecting trajectories](selecting-trajectories.md).

![Slide 74 — SFT For Agents](../raw/images/09-optimization/slide-74.jpg)

*Lecture 9, slide 74: The teacher acts, successful runs are kept, and the student is trained on them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

One recorded run shows what such data looks like (slide 75, ≈52:54–53:41). The task is to list certain files and capture the command's output. The teacher runs `find`, sees that the output file has 48 bytes, checks its contents with `cat`, and declares the task complete.

**OpenThoughts-Agent** (Raoof et al., 2026) builds its training set in six stages: collect tasks, mix them, filter them, generate runs with a chosen teacher, filter the runs, and arrive at a final recipe (slide 76, ≈54:28–55:14). Two of its findings stand out:

- The authors do not always check that the teacher was right. They rely on very capable teachers (≈53:41).
- The best model is not always the best teacher. If the teacher is far more capable than the student, the student may not be able to learn from it, so choose one closer to the student's level (≈54:28–55:14). Lecture 10 has the [scores for five teachers](what-agent-data-teaches.md#too-much-of-a-good-thing).

![Slide 76 — OpenThoughts-Agent](../raw/images/09-optimization/slide-76.jpg)

*Lecture 9, slide 76: Six stages from source tasks to the final recipe, with the choice of teacher as a separate decision. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Accuracy keeps growing with more data (slide 77, ≈55:14–56:01). For Qwen3-32B, the average over seven benchmarks rises from about 25% with 316 examples to about 45% with 100,000 (read off the chart).

![Slide 77 — OpenThoughts-Agent](../raw/images/09-optimization/slide-77.jpg)

*Lecture 9, slide 77: Accuracy against dataset size. The red line is the 32B student, orange the 8B one, and the dashed lines are the untrained base models. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**FireAct** (Chen et al., 2023) is an earlier example (slide 78, ≈56:01–57:31). GPT-4 answers questions with three methods: chain of thought, [ReAct](reasoning-in-agents.md) and Reflexion. Wrong runs are removed, the rest are rewritten in ReAct format, and Llama 2 is fine-tuned on them. The trained model then chooses a way of reasoning by itself.

![Slide 78 — FireAct](../raw/images/09-optimization/slide-78.jpg)

*Lecture 9, slide 78: Training (top) mixes three reasoning methods. At inference (bottom) the model picks one implicitly. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Fine-tuned this way, Llama-2-13B scores 34.4, up from 21.2 with a ReAct prompt, and passes GPT-3.5 with a ReAct prompt (31.4). Fine-tuning GPT-3.5 itself gives 39.2 (slide 79, ≈56:46).

## Reinforcement learning: learn from rewards

In RL the *student* tries the tasks, and successful attempts are rewarded (slide 81, ≈57:31–59:06). Vary the environments and the difficulty of the tasks. Above all, success must be **verifiable**. Unit tests or an exact match with an expected file are best, and a model acting as judge can serve where no such check exists.

![Slide 81 — RL For Agents](../raw/images/09-optimization/slide-81.jpg)

*Lecture 9, slide 81: The agent acts, its runs are scored, and the rewards update its weights. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

In the RL version of the file-listing task, a verifier compares the output file with a reference and gives a reward of 1 for an exact match (slide 82, ≈58:18–59:06). Each task is run several times. How a reward turns into an update is explained on [PPO and GRPO](ppo-and-grpo.md).

**SFT first, then RL.** DeepSeek-R1 shows both (slide 94, ≈1:06:53). RL applied directly to the base model gave DeepSeek-R1-Zero, so a model can learn to reason from RL alone. In practice SFT usually comes first. Reasoning sampled from R1-Zero, once filtered and refined, became the "cold start" SFT data for the next model, and rounds of SFT and RL followed until DeepSeek-R1.

![Slide 94 — Real World Example](../raw/images/09-optimization/slide-94.jpg)

*Lecture 9, slide 94: Three columns, each starting from the same base model. The first gives R1-Zero; its outputs feed the second, whose outputs feed the third. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## On-policy distillation: play and be coached

The idea comes from a Thinking Machines blog post, and is explained with chess (slide 97, ≈1:09:13–1:10:47). You can watch the best players in the world, but their games reach positions you will never see. You learn more by playing your own game and having a coach comment on each move. SFT is like watching. On-policy distillation is like being coached.

![Slide 97 — Chess coaching analogy](../raw/images/09-optimization/slide-97.jpg)

*Lecture 9, slide 97: A chess program comments on a move you made yourself. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

The slides compare the three methods on "What is 5 + (2 × 3)?" (slide 98, ≈1:10:47–1:11:32).

- **SFT:** the teacher writes a correct solution, and the student is trained towards each of its tokens. This student was not even in the ballpark of such a solution.
- **RL:** the student writes "5 + 2 is 7, and 7 × 3 is 21" and gets a reward of 0. It learns that it was wrong, but not where.
- **On-policy distillation:** the student writes the same wrong answer, and the teacher scores every token by how likely it would have been to write it. The "2" after "5 +" gets only 5%, so the student learns exactly where it went wrong: it ignored the parentheses.

![Slide 98 — SFT vs RL vs On Policy Distillation](../raw/images/09-optimization/slide-98.jpg)

*Lecture 9, slide 98: Darker red marks tokens with a low probability. Only the bottom row shows the student where its own answer went wrong. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

The loss is the reverse KL divergence (slide 100, ≈1:12:18):

$$\mathrm{KL}\left(\pi_\theta \Vert \pi_{\mathrm{teacher}}\right) = \mathbb{E}_ {x \sim \pi_\theta}\left[\log \pi_\theta(x_{t+1} \vert x_{1..t}) - \log \pi_{\mathrm{teacher}}(x_{t+1} \vert x_{1..t})\right]$$

Here $\pi_\theta$ is the student, $\pi_{\mathrm{teacher}}$ is the teacher, and $x$ is a response written by the *student*. For each token, compare how likely the student found it with how likely the teacher found it. This needs the teacher's log probabilities, so the teacher must be a model you can look inside, not one behind an ordinary API (≈1:11:32).

![Slide 100 — On Policy Distillation Loss](../raw/images/09-optimization/slide-100.jpg)

*Lecture 9, slide 100: Red, the expectation over the student's own responses. Blue, the gap between student and teacher on each token. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

In a real example the question asks how many whole ice cubes are left in a hot frying pan after three minutes (slide 101, ≈1:12:18–1:13:49). The answer is meant to be 0, because they melt. The student does the arithmetic and says 20. The teacher marks down tokens where the student claims that the ice cubes are not melted or removed.

![Slide 101 — On Policy Distillation Example](../raw/images/09-optimization/slide-101.jpg)

*Lecture 9, slide 101: The redder tokens are where the teacher disagrees with the student's answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**Results.** The Qwen3 series was trained this way (slide 102, ≈1:13:49). The two large models went through SFT and RL. The smaller ones were then distilled from them, starting from their own base models.

![Slide 102 — Real Model Example](../raw/images/09-optimization/slide-102.jpg)

*Lecture 9, slide 102: Flagship models (top) go through four stages. The lightweight models (bottom) learn from them by distillation. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

The Qwen3 report compares the methods (slide 103, ≈1:13:49–1:14:37). The slide marks the last two rows with "+", so they appear to be added to the first:

| Method | AIME'24 | GPQA-Diamond | GPU hours |
| --- | --- | --- | --- |
| Off-policy distillation (SFT) | 55.0% | 55.6% | not reported |
| + reinforcement learning | 67.6% | 61.3% | 17,920 |
| + on-policy distillation | **74.4%** | **63.3%** | **1,800** |

On-policy distillation scored higher than RL for about a tenth of the compute.

## Questions from the room

- *Is SFT on a teacher's runs what people call distillation?* Yes, it is "hard" distillation, one of many kinds. It needs only the teacher's outputs. With access to the teacher's weights you can do more, as in on-policy distillation (≈57:31).
- *What should SFT focus on, and what RL?* SFT is typically there to get a base model to the point where it can start to solve the tasks. RL then works with diverse and complicated environments. A frontier model needs RL, because no better teacher exists to copy. RL also lets a model learn from actions it would really take, and Ryan says that this is typically easier for a smaller model. He calls his answer "maybe not fully satisfying" (≈1:07:39–1:09:13).
- *If RL does worse than SFT, would you still use it?* Probably not, if SFT is an option. It depends on the setting (≈1:09:13).
- *With enough GPU hours, would SFT and on-policy distillation reach the same model?* He does not know the theory; intuitively he thinks so, in the limit (≈1:14:37–1:15:24).
