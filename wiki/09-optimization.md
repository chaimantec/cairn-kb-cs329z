# Lecture 9 — Optimization

**Lecturer:** Michael Ryan · Wed Oct 21, 2026 ·
[video](https://www.youtube.com/watch?v=e_m99aR7_3Q) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf) ·
[slide text](../raw/slides/09-optimization.md) ·
[transcript](../raw/transcripts/09-optimization.md)

Optimization lets you state what you want through data and evaluations, and lets an algorithm adjust the system until it scores well. This lecture covers when that is worth doing, how to optimize the prompt, how to optimize the model's weights, how agents can do the optimizing, and how to choose. Optimization is the part of DSPy that Ryan worked on most (≈0:05).

Slide N here is page N of the PDF.

## A poll to start

Which prompt makes PaLM 2-L-IT best at math (slide 3, ≈1:37–2:23)?

- A: "Let's think step by step." (71.8%)
- B: "Take a deep breath and work on this problem step-by-step." (**80.2%**)
- C: "Let's combine our numerical command and clear thinking to quickly and accurately decipher the answer." (74.5%)

The class split about evenly. Nothing about B says in advance that it should win. You have to set up an evaluation and measure, and that is the idea of optimization (≈2:23–3:09).

## When to optimize

You need all [three pillars](05-frameworks-and-orchestration.md) of an AI system: data, a system, and an evaluation with a metric (slide 8, ≈3:55–4:42). Given those, optimization makes sense in three cases (slide 10, ≈6:59–8:34):

- You have data and evaluations for your own domain.
- Examples or feedback express requirements that are hard to write into a prompt. In lecture 5's [email example](dspy.md#optimizers-improve-the-prompt-from-data), the prompt just said to extract the event, while the real intent included a date format the calendar could parse and a rule for several events. Sometimes "proper evals convey intent better" than a written prompt.
- The system has many parts that are hard to tune by hand.

**Is prompt optimization still needed?** Models get better with scale, and fiddling with wording matters less (slide 9, ≈4:42–6:59). What stays is **last-mile adaptation**: model makers aim at every general task, and your system has one specific purpose. You can cover that last stretch by specifying every detail yourself, or by building an evaluation that captures it and optimizing against it.

How to build such an evaluation is the subject of [evaluating agents](agent-evaluation.md) and [writing agent tasks](writing-agent-tasks.md).

The benefits are reliability, adaptation to a domain, lower cost and latency (a small model can match a larger one on your task), learning from experience, and adaptability (slide 11, ≈8:34–10:07). When a new model comes out, you run the optimization again.

## Optimizing the context

**[Prompt and context optimization](prompt-optimization.md)** has the methods in detail (slides 12–69, ≈10:07–51:21).

- **Few-shot optimization** finds good examples for the prompt. The strong pattern is *bootstrapping*: run the program, keep the runs that score well with their reasoning, and search for the best combination of them.
- **Reflective optimization** rewrites the instructions. OPRO shows a model its past prompts and scores. MIPROv2 proposes instructions from evidence about the program and data, then searches. TextGrad passes written feedback backwards. GEPA evolves a pool of prompts, keeping those that are best on at least one task.

![Slide 65 — Genetic Pareto Prompt Evolution (GEPA)](../raw/images/09-optimization/slide-65.jpg)

*Lecture 9, slide 65: GEPA's loop: filter the pool to the Pareto frontier, propose a new prompt by reflecting or merging, test it, and keep it if it helps. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Optimizing the weights

**[Weight optimization](weight-optimization.md)** compares three methods (slides 70–104, ≈51:21–1:15:24), and **[PPO and GRPO](ppo-and-grpo.md)** explains the reinforcement learning algorithms.

- **Supervised fine-tuning:** train a student on a teacher's successful runs.
- **Reinforcement learning:** let the student try, and reward success. PPO estimates the worth of every token with an extra model. GRPO compares a group of outputs with each other, which is much cheaper.
- **On-policy distillation:** let the student try, and have a teacher score every token.

![Slide 98 — SFT vs RL vs On Policy Distillation](../raw/images/09-optimization/slide-98.jpg)

*Lecture 9, slide 98: The same problem under the three methods. Darker red marks tokens with a low probability. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Optimizing with agents

**[Agents as optimizers](agents-as-optimizers.md)** covers the Darwin Gödel Machine, which edits its own harness, Meta-Harness, and auto-research, where an agent runs experiments in a repository and keeps what improves the metric (slides 105–116, ≈1:15:24–1:18:27). Agents turn out to be capable optimizers, which makes the metric the most critical thing to control.

![Slide 113 — Auto-Research](../raw/images/09-optimization/slide-113.jpg)

*Lecture 9, slide 113: The auto-research loop. Every result is logged, whether the change was kept or reverted. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Prompts or weights?

Three results guide the choice (slides 118–120, ≈1:18:27–1:19:12). Time was short, so Ryan gave each a sentence or two.

**They can be combined.** BetterTogether (Soylu et al., 2024) finds that it is sometimes best to optimize the prompts, then the weights, then the prompts again (slide 118). "Sometimes" matters: that order wins in 3 of the table's 9 combinations of model and task. In 3 others, weights first and then prompts is best, and in 2 prompt optimization alone.

**Prompts need fewer runs.** With Qwen3 8B, GEPA climbs much faster than GRPO (slide 119). On HotpotQA it passes 57 within about 400 runs, while GRPO is still near 52 after 24,000 (read off the chart).

![Slide 119 — GEPA](../raw/images/09-optimization/slide-119.jpg)

*Lecture 9, slide 119: Score against number of runs. GEPA is blue and GRPO orange. In the right panel, the stars for test scores belong to the right-hand axis. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**Weights can use more data.** OpenThoughts-Agent keeps improving up to 100,000 examples (slide 120, the same charts as [slide 77](weight-optimization.md#supervised-fine-tuning-learn-from-a-teachers-runs)).

| Optimize the context when… (slide 121, ≈1:19:12) | Optimize the weights when… (slide 122, ≈1:19:58) |
| --- | --- |
| the model is only available through an API, as some of the strongest are | context optimization fails, as it can for small models that follow instructions poorly |
| you need to rerun it often and quickly, perhaps daily | you have a capable teacher and want a cheaper model |
| every run is expensive, so you need sample efficiency | the context is getting too long, since context optimization keeps adding to it |

## Questions from the room

Questions about prompt optimizers are on [prompt and context optimization](prompt-optimization.md#questions-from-the-room), and those about fine-tuning, reinforcement learning and distillation on [weight optimization](weight-optimization.md#questions-from-the-room).

## An aside

Some slides came from a talk that Ryan had made in Keynote. Following Diyi Yang's suggestion, he gave the conversion to Codex, which worked out Keynote's file structure by itself and wrote code to convert them. He describes it as a moment when he "got to feel the AGI a little bit" (≈0:05–0:51).
