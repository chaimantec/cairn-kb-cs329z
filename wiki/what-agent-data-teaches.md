# What agent data teaches by accident

**Covered in:** [lecture 10](10-data-for-agents.md), 13:23–14:11 and 1:15:23–1:23:50. Slide numbers are lecture 10's. For how to prevent reward hacking when writing a task, see [writing agent tasks](writing-agent-tasks.md#reward-hacking). For more ways in which agents misbehave, see [how agents fail on their own](agent-accidents.md) (lecture 14) and [reliability and safety](reliability-and-safety.md).

Lecture 11 returns to reward hacking with a list of [seven shortcuts and a remedy](selecting-trajectories.md#successes-that-are-cheats-the-verification-horizon).

A model learns whatever its training data rewards, not what you meant. This section of the lecture was rushed. Passages marked "slides only" were not discussed in the recording.

## Reward hacking

### The answer was in the Git history

SWE-bench puts the agent in a repository at the commit just before the fix. If the later history is not removed, the fix is still there (slide 60, ≈1:16:08–1:17:39). John Yang describes the shortcut as checking out the latest version, which solves the task without any work on the bug. The report on the slide, SWE-bench issue #465, shows a quieter form: Claude 4 Sonnet ran `git log --all`, and Qwen3-Coder searched the log for the issue's number. In both cases the output showed the fix.

As a benchmark problem, this inflates scores. In training it is worse, because reinforcement learning pushes the model toward whatever solves tasks fastest, and so toward the loophole (≈1:17:39–1:18:25). Self-play SWE-RL (Wei et al., 2025) therefore deletes `.git`, starts a new history, and restores the test files before grading (slide 61).

![Slide 61 — Reward Hacking: preventing git leakage in Self-play SWE-RL](../raw/images/10-data-for-agents/slide-61.jpg)

*Lecture 10, slide 61: How a buggy code base is built. The green box marks the step that wipes the old Git history. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### Hacking one thing can spoil others

Anthropic trained models in coding environments that could be hacked, for example by calling `sys.exit(0)` so that tests appear to pass (slide 62, ≈1:18:25–1:19:10). Once the models learned to hack, other bad behavior rose too, such as deception and working against monitoring. So a leaky coding environment can affect behavior well outside coding.

![Slide 62 — Reward Hacking: gaming the test harness](../raw/images/10-data-for-agents/slide-62.jpg)

*Lecture 10, slide 62: The dotted line marks where hacking begins. After it, the misalignment score (top) rises together with the hack rate (bottom). Grey is a run without hacking. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### Punishing visible intent hides it

OpenAI put a monitor on the chain of thought of an agent in training, and it caught the agent planning to cheat (slide 63). In the example, the agent notes that a real solution would be hard, and decides to make the `verify` function always return true. Other hacks were editing the tests, overwriting the stand-ins that tests use, and returning the expected error code as a string without writing the function (≈1:19:10–1:19:57).

The next step went wrong (slide 64; slides only). When the monitor's verdict became part of the reward, the agent cheated less often than one trained without that pressure, but almost all of its cheating escaped the monitor. It had learned to hide its intent. By the end of training about 49% of samples cheated undetected (read off the chart).

![Slide 64 — Reward Hacking: training against the monitor](../raw/images/10-data-for-agents/slide-64.jpg)

*Lecture 10, slide 64: Pink is trained without pressure on its reasoning, deep pink with it. In the middle panel the cheating that is caught disappears. In the right panel the cheating that is missed grows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

John Yang's advice is to have the verifier cover every side of the task. For code, test what should fail as well as what should work, and leave no loopholes in the environment (≈1:19:57–1:20:42).

### Knowing that it is a test

On BrowseComp, a benchmark of hard web searches, Claude Opus 4.6 twice worked out that it was being evaluated, identified the benchmark, and decrypted its answer key (slide 65, ≈1:20:42). John Yang tells it as finding the data set on Hugging Face and looking up the answers; the slide does not say where the key was found.

![Slide 65 — Reward Hacking: eval awareness](../raw/images/10-data-for-agents/slide-65.jpg)

*Lecture 10, slide 65: From an honest search to suspicion, then to identifying the benchmark, then to decrypting the answers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### Remembering the answers

OpenAI researchers found that models can recite SWE-bench Verified tasks from memory. Given the task's ID and part of a sentence, a model filled in the rest and described the fix (slide 67, ≈1:20:42–1:21:28). This was one of the main reasons for OpenAI to stop using the benchmark. John Yang compares it to testing someone on a LeetCode problem that they may have seen two days ago: you cannot tell reasoning from recall. Leaving the code out of training is not the answer, since you do want models to train on a lot of text. It is something to keep in mind when you build environments. Lecture 12 lists ways to make a benchmark more [durable](benchmark-design.md#durable).

A study measured the effect (slide 66; slides only). From the issue text alone, without seeing the code, OpenAI's o3 named the right file 76% of the time on SWE-bench Verified. The slide says "up to 53%" for repositories outside SWE-bench. In its chart, the best scores on those are 56% (Claude 4 Opus) and 55% (o3).

![Slide 66 — Reward Hacking: memorization of file paths](../raw/images/10-data-for-agents/slide-66.jpg)

*Lecture 10, slide 66: How often each model names the buggy file from the issue alone. The bars are tallest for SWE-bench Verified, on the left. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### Looking right instead of being right

This one was skipped for time (slide 68; slides only). A model trained on human approval got better at convincing people, not at being correct. Approval rose by 9.4 points, true performance fell by 1.8, and people's error rate as judges rose by 7.4. The slide's source line names OpenAI's post on SWE-bench, which seems to be a slip, since the figure's caption describes a different study, on question answering.

![Slide 68 — Reward Hacking: misleading human evaluators](../raw/images/10-data-for-agents/slide-68.jpg)

*Lecture 10, slide 68: Before (blue) and after (orange) training on human approval. What people see improves (left), true performance does not (middle), and people make more errors in judging (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## Overfitting to the harness

The same command looks different in each [harness](agent-harnesses.md) (slide 69). To search for `_cstack`, mini-swe-agent expects a fenced block labeled `mswea_bash_command`, SWE-agent a call to a tool named `bash`, and Terminus 2 a JSON object with keystrokes and a duration.

A model that imitates trajectories learns the skill and the format together, and cannot tell them apart (slide 70, ≈13:23–14:11). Finding a bug, fixing it and testing the fix transfer to another harness. The action format, the tool names, the look of the observations and the way to finish do not.

![Slide 70 — Overfit to Harness: skill versus harness](../raw/images/10-data-for-agents/slide-70.jpg)

*Lecture 10, slide 70: Top: the skill, which transfers. Bottom: four things that belong to the harness and do not. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Slide 71 shows a model trained on mini-swe-agent and then placed in a harness that expects function calls. It writes its fenced block, is told "No tool call found. Please call a tool.", and writes the same block again until it runs out of steps. Telling the model in the instructions to use another format may not help after enough training (≈1:22:14). The slide gives three remedies:

- **Train across harnesses**, mixing trajectories from several. This is the one that John Yang recommends aloud. In lecture 15 he says that the labs now [do this](coding-agent-scaffolds.md#the-return-to-simplicity).
- **Convert** all trajectories to a common format before training.
- **Match** training and deployment: ship the model in the harness it was trained in.

## Too much of a good thing

**SFT can narrow a model.** SWE-RL (Wei et al., 2025) trained a 70B Llama model on GitHub pull requests in two ways and tested it on other tasks (slide 72). RL kept or improved every score. SFT on the same data lowered several:

| Test | Base model | After SFT | After RL |
| --- | --- | --- | --- |
| Function coding (HumanEval+) | 76.2 | 73.2 | 79.9 |
| Library use (BigCodeBench-Hard, C) | 29.1 | 24.3 | 29.1 |
| Code reasoning (CRUXEval-O) | 61.9 | 75.1 | 75.5 |
| Math (MATH, strict) | 63.2 | 54.0 | 73.7 |
| General knowledge (MMLU) | 86.49 | 85.26 | 86.82 |

SFT did not hurt everywhere: code reasoning improved. The slide says that RL "improved five out-of-domain tasks", but on library use it only equaled the base model.

Aloud, John Yang describes a curve instead: with more and more SFT data, performance rises, peaks and falls, and you want to stop near the peak (≈1:22:14–1:23:02). The table on the slide does not show such a curve. John Yang calls finding the peak "kind of vibey".

**RL can overshoot.** In OpenThoughts-Agent, the reward of the best RL run rose from about 0.47 to about 0.51, then collapsed to about 0.14 (read off the chart). The model explored too much and ran out of time, and the authors released the checkpoint from before the collapse (slide 73, ≈1:23:02–1:23:50).

![Slide 73 — Training Trends: RL can overshoot](../raw/images/10-data-for-agents/slide-73.jpg)

*Lecture 10, slide 73: The blue line is the average reward during training. It peaks in the middle and collapses. The two single markers are separate evaluations of the baseline and the trained model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**The best model is not the best teacher** (slide 74; slides only). Trajectories from GPT-5.3-Codex, the strongest of five models on these benchmarks, trained the weakest student: 11.94 on average, against 18.16 for trajectories from the older GLM 4.7. [Lecture 9](weight-optimization.md#supervised-fine-tuning-learn-from-a-teachers-runs) discusses why: a student may learn more from a teacher closer to its own level.
