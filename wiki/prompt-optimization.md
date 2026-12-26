# Prompt and context optimization

**Covered in:** [lecture 9](09-optimization.md), 10:07–51:21. Slide numbers are lecture 9's. For running an optimizer in code, see [DSPy](dspy.md#optimizers-improve-the-prompt-from-data) from lecture 5. For changing the model instead of its prompt, see [weight optimization](weight-optimization.md).

Context optimization improves what goes into a model's prompt by trying versions and measuring them. The model's weights stay as they are. Michael Ryan prefers "context" to "prompt" optimization, because "prompt" suggests fiddling with exact wording, which current models need less (≈6:59). He sorts the methods into two groups:

| Group | What it changes | Methods here |
| --- | --- | --- |
| [Few-shot optimization](#few-shot-optimization) | which examples are in the prompt, and in what order | prompt ordering, bootstrapped demonstrations |
| [Reflective optimization](#reflective-optimization) | the instructions, by looking at how earlier versions did | OPRO, MIPROv2 (which also picks examples), TextGrad, GEPA |

Both groups are still useful, and GEPA is still used very often (≈49:47–50:33).

## Few-shot optimization

Few-shot prompting puts a few solved examples in the prompt. The model picks up the task from them without any change to its weights (slide 14, ≈10:07–10:52).

![Slide 14 — Fewshot Prompting](../raw/images/09-optimization/slide-14.jpg)

*Lecture 9, slide 14: The task description, three examples, and a prompt for the model to complete. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

### The order of examples matters

Lu et al. (2022) found that models are very sensitive to the *order* of the examples, and asked how to find a good one (slide 15, ≈11:37–13:11). Their method tries many orders of the same training examples. Each order is run on a small **probing set**, and the predictions are scored by entropy. The correct labels of the probing set are not used. Ryan presents the paper as motivation and is not sure the method is strictly necessary anymore (≈11:37).

![Slide 15 — Fantastically Ordered Prompts and Where to Find Them](../raw/images/09-optimization/slide-15.jpg)

*Lecture 9, slide 15: The same four training examples in different orders (coloured tiles), each run through the model on a probing set. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**Global entropy** looks at the labels predicted over the whole probing set (slide 16, ≈13:56–14:42):

$$\text{GlobalE}_m = \sum_{v \in V} -p_m^v \log p_m^v$$

Here $m$ is one ordering, $V$ is the set of labels, and $p_m^v$ is the share of predictions with label $v$ under that ordering. (The slide does not define the symbols; this reading follows Ryan's explanation.) Predictions of 0, 1, 0, 1 have high global entropy. An ordering that makes the model always answer 0 has low global entropy, and is probably a bad one.

![Slide 16 — Fantastically Ordered Prompts and Where to Find Them](../raw/images/09-optimization/slide-16.png)

*Lecture 9, slide 16: Left, varied predictions. Right, a model that has collapsed to one answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**Local entropy** looks at how undecided the model is on each single input, and averages over the probing set $D$ (slide 17, ≈14:42–15:31):

$$\text{LocalE}_m = \frac{\sum_i \sum_{v \in V} -p_{i,m}^v \log p_{i,m}^v}{\vert D \vert}$$

Now $p_{i,m}^v$ is the probability the model gives to label $v$ on input $i$. Being sure about one obvious example is fine, but over the whole set somewhat high local entropy suggests that the model is weighing the options (≈15:31).

![Slide 17 — Fantastically Ordered Prompts and Where to Find Them](../raw/images/09-optimization/slide-17.png)

*Lecture 9, slide 17: Even log probabilities for 0 and 1 (left) mean high local entropy; one tall bar (right) means low. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

In the results, choosing the order by global entropy usually beats an average order (slide 18, ≈15:31–17:04). The gains are large for the 2.7B version of GPT-3, for example from 35.3 to 43.2 on SST-5 and from 68.0 to 76.1 on MR. For the 175B version most are small, and on two datasets (SST-5 and MPQA) the average order does better than global entropy. The "oracle", the best order measured with the true labels, is often still well ahead. The lesson Ryan draws is the general one: try many things in the prompt and measure what happens (≈16:17).

### Bootstrapped demonstrations

Examples work better when they show the reasoning, but labeled data rarely comes with any (slide 19, ≈17:04). The solution is to let the model write the reasoning and to keep only what leads to a right answer. This is **rejection sampling**.

![Slide 19 — Bootstrap Reasoning](../raw/images/09-optimization/slide-19.jpg)

*Lecture 9, slide 19: The same example without reasoning (left, wrong answer) and with it (right, correct answer). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**STaR** (Zelikman et al., 2022) uses it to make training data (slide 20, ≈17:51–18:37). The model writes a rationale and an answer. If the answer is right, the triple of question, rationale and answer is kept. If it is wrong, the model is shown the correct answer as a hint and writes a rationale for that. The model is then fine-tuned on what was kept.

![Slide 20 — Bootstrap Reasoning: STaR](../raw/images/09-optimization/slide-20.jpg)

*Lecture 9, slide 20: Correct answers go straight to the training set; wrong ones pass through a hint first. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**DSPy** (Khattab et al., 2023) shows that the fine-tuning is not needed (slide 21, ≈18:37–19:26). Run inputs through the program, keep the runs that score well on the metric, and use them as few-shot examples.

![Slide 21 — Bootstrap Reasoning: DSPy](../raw/images/09-optimization/slide-21.jpg)

*Lecture 9, slide 21: Runs that score well on the metric are kept, and the others are discarded. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

Then search for a good combination. In **bootstrap random search** you might have 30 kept examples and want six in the prompt: draw six at random, score the whole program on a development set, draw another six, and keep the best (≈19:26–21:01).

![Slide 22 — Bootstrap Reasoning: DSPy](../raw/images/09-optimization/slide-22.jpg)

*Lecture 9, slide 22: Top left, collecting successful runs. Bottom left, trying random combinations of them. Right, results on GSM8K. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

On the GSM8K math problems (slide 22, ≈20:14), scores on the development set were:

| Program | Examples in the prompt | GPT-3.5 | Llama2-13b-chat |
| --- | --- | --- | --- |
| Direct answer | labeled examples | 33.1 | 4.3 |
| Direct answer | bootstrapped twice | 64.7 | 37.3 |
| Chain of thought | none | 50.0 | 26.7 |
| Chain of thought | labeled examples | 63.0 | 27.3 |
| Chain of thought | reasoning written by people | 78.6 | 34.3 |
| Chain of thought | bootstrapped | **80.3** | **43.3** |

So the model's own filtered reasoning did slightly better than human reasoning for GPT-3.5, and clearly better for Llama 2. On the test set the GPT-3.5 lead is only half a point (72.9 against 72.4). Slide 22 says that the random search uses the training set, while slide 21 and Ryan say the development set.

## Reflective optimization

These methods run the program, reflect on what went well and what could be better, and change the instructions (≈21:49).

### OPRO: show the model past prompts and their scores

OPRO (Yang et al., 2024, from Google DeepMind) keeps a list of the instructions tried so far with their scores, puts it into a **meta-prompt**, and asks a model for a new instruction that scores higher (slide 24, ≈21:49–24:09). The new one is scored and joins the list.

![Slide 24 — Large Language Models as Optimizers](../raw/images/09-optimization/slide-24.jpg)

*Lecture 9, slide 24: The loop (left) and an example meta-prompt (right), with past instructions and scores in blue. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

This is where the famous "Take a deep breath" comes from. All of the prompts below were scored with the pre-trained PaLM 2-L on GSM8K (slide 25, ≈24:09):

| Written by | Instruction | Accuracy |
| --- | --- | --- |
| PaLM 2-L-IT | Take a deep breath and work on this problem step-by-step. | 80.2 |
| PaLM 2-L | Break this down. | 79.9 |
| GPT-3.5-turbo | A little bit of arithmetic and a logical approach will help us quickly arrive at the solution to this problem. | 78.5 |
| GPT-4 | Let's combine our numerical command and clear thinking to quickly and accurately decipher the answer. | 74.5 |
| People (Kojima et al.) | Let's think step by step. | 71.8 |
| – | (empty) | 34.0 |

Nobody would have known in advance which of these was best. In the class poll, votes were split about evenly between three of them (≈1:37–2:23).

### MIPROv2: propose from evidence, then search

MIPROv2 (Opsahl-Ong et al., 2024), one of the papers Ryan led, optimizes instructions *and* examples, in programs that may have several model calls (slide 26, ≈27:14–28:46). It has three steps, which the lecture shows on a one-call program that classifies iris flowers from four measurements.

![Slide 26 — MIPROv2](../raw/images/09-optimization/slide-26.jpg)

*Lecture 9, slide 26: The three steps: bootstrap demonstrations, propose instructions, search the combinations. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**1. Bootstrap demonstrations** (slides 27–34, ≈28:46–30:17). As above: run training examples, score them, and keep the successful runs with their reasoning.

![Slide 33 — Bootstrap Fewshot Generation](../raw/images/09-optimization/slide-33.jpg)

*Lecture 9, slide 33: A run that scores well on the metric is kept as a demonstration. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**2. Propose instructions** (slides 35–47, ≈30:17–32:36). A model writes candidate instructions after seeing several kinds of evidence:

- a summary of the program, written by a model that has read its code;
- a summary of the data, written from training examples. The development set is not shown, because "that would be cheating" (≈31:05);
- successful runs from step 1;
- a prompting tip, one at a time, such as being creative, setting a high-stakes scenario, giving a persona, or staying concise. Ryan thinks that this part has not aged as well (≈31:51).

![Slide 45 — Grounded Instruction Proposal with MIPROv2](../raw/images/09-optimization/slide-45.jpg)

*Lecture 9, slide 45: Everything known about the task goes into one model, which writes the candidate instructions. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

One candidate asks for the species "to save a critically endangered species from extinction". High stakes worked really well at the time but may not be needed today (≈32:36).

**3. Search the combinations** (slides 48–62, ≈32:36–34:56). The search holds a belief about how good each instruction and each demonstration set is, starting equal for all. It repeats these steps:

1. Pick an instruction and a demonstration set according to the beliefs, and put them into the program.
2. Run the program on a small batch of training examples and score it.
3. Raise or lower the beliefs in that instruction and that set.
4. Every few rounds, run a full evaluation, so that a good result is not just noise from one batch.

![Slide 57 — Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../raw/images/09-optimization/slide-57.png)

*Lecture 9, slide 57: After a good batch, the sliders of the two pieces that were used move towards green. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

![Slide 62 — Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../raw/images/09-optimization/slide-62.png)

*Lecture 9, slide 62: Several rounds later, the sliders separate the promising pieces from the poor ones. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

This is Bayesian search in place of the random search above. The implementation is a tree-structured Parzen estimator, available in the Optuna library (≈33:22). At the end you get the one best combination. For the iris program it is the endangered-species instruction with one worked example (slide 63, ≈34:56).

### TextGrad: feedback passed backwards

TextGrad (Yuksekgonul et al., 2024) treats a program of model and tool calls as a chain, and passes criticism back along it (slide 64, ≈38:06–38:55). A model comments on the final output: "this response can be improved by…". That comment goes to the step before, which gets its own comment, and so on back to the prompt.

![Slide 64 — Feedback Gradients (TextGrad)](../raw/images/09-optimization/slide-64.jpg)

*Lecture 9, slide 64: Blue arrows carry written feedback from the loss back to the prompt. On the right, the prompt before and after. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

In the slide's example, accuracy goes from 77.8% to 91.9%. The names come from PyTorch, and the slide even writes $\partial \text{Loss} / \partial \text{Prompt}$, but no derivative is computed. Everything is text (≈39:40).

### GEPA: evolve prompts on the Pareto frontier

GEPA (genetic Pareto prompt evolution; Agrawal et al., 2026) is the optimizer used in [lecture 5's demonstration](dspy.md#optimizers-improve-the-prompt-from-data) (slide 65, ≈39:40–44:19). It keeps a pool of candidate prompts that starts with your own prompt, $P_0$, and repeats four steps until the budget runs out.

![Slide 65 — Genetic Pareto Prompt Evolution (GEPA)](../raw/images/09-optimization/slide-65.jpg)

*Lecture 9, slide 65: Left, the pool and the table of tasks solved. Right, in yellow, the two ways to make a new candidate. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

1. **Filter.** Score every candidate on every task of a development set, and keep the best candidates *per task*, not the best on average. In the figure $P_3$ alone solves task 1, $P_1$ and $P_2$ solve task 2, and $P_2$ alone solves task 3. $P_2$ solves all that $P_1$ does and more, so it *dominates* $P_1$. What remains, $P_2$ and $P_3$, is the **Pareto frontier** (≈41:12–41:59).
2. **Make a new candidate**, in one of two ways (≈41:59–43:32):
   - **Reflective prompt mutation.** Take one candidate, run it on a small batch of training examples, collect written feedback from the metric, and have a model reflect and propose a better prompt.
   - **System-aware merge.** Take two candidates for a program with several modules, and combine them module by module. If a module has evolved in one candidate and not in the other, take the evolved version.
3. **Test** the new candidate on a small batch.
4. **Keep or discard.** If it did better, evaluate it on all tasks and add it to the pool. If not, drop it.

**Example.** PAPILLON answers private questions with a strong outside model (slide 66, ≈46:37–48:11). A local model rewrites the user's query without private details, the outside model answers it, and the local model combines that answer with the original query.

![Slide 66 — GEPA Example: PAPILLON](../raw/images/09-optimization/slide-66.jpg)

*Lecture 9, slide 66: The local model works inside the dashed box; only a cleaned query reaches the outside model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

GEPA optimizes the two local prompts. Starting from two sentences, the rewriting prompt grew step by step, and its score rose from 82.26 to 97.6 (slide 67, ≈48:11–48:58). It first gained guidance on recognizing personal information, then a structured output with a ban on names and codes, then a rationale for each change, and finally a strict protocol.

![Slide 67 — GEPA Example](../raw/images/09-optimization/slide-67.jpg)

*Lecture 9, slide 67: Each circle is a candidate prompt with its score. The red path leads to the best one, in cyan. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

**Results with GPT-4.1 Mini** (slide 68, ≈48:58–49:47). The aggregate is over six benchmarks, among them HotpotQA, IFBench and AIME-2025.

| Method | Aggregate score | Gain over baseline |
| --- | --- | --- |
| Baseline | 53.03 | – |
| Trace (OptoPrime) | 56.30 | +3.27 |
| MIPROv2, instructions only | 57.14 | +4.11 |
| MIPROv2 | 58.67 | +5.64 |
| TextGrad | 59.14 | +6.11 |
| GEPA | 65.22 | +12.19 |
| GEPA with merge | 66.36 | +13.33 |

Prompts can also carry over between models: those optimized with Qwen3-8B still gained 9 points on GPT-4.1 Mini (slide 68). How GEPA compares with reinforcement learning is under [prompts or weights](09-optimization.md#prompts-or-weights).

## Why does this work?

Ryan gives a different answer for each period (≈25:40–27:14). When models were weaker, small changes of wording helped, and the common intuition was that a prompt written by a model is closer to its training data. He does not know of a really solid study of this. Today the value is in **last-mile specification**. You forgot to say which date format you need, the program fails on it, and reflection adds the missing requirement to the prompt.

## Questions from the room

- *How did OPRO deal with scores that vary between runs?* Its scores all come from PaLM 2, which Google could run directly. In general the standard is to run several trials and account for the variance (≈24:55–25:40).
- *Do people check that the reasoning in the traces is right?* In practice no: they did not, and most work uses only the final score, which can be gamed. You could put it into the metric, for example with a model that judges whether the reasoning is faithful (≈35:44–36:31).
- *Does MIPRO still work on newer models?* Yes, people still report results with it, but there are better methods now that models are more capable (≈36:31).
- *Do you get a distribution over prompts, or one prompt?* One, the best-scoring. Returning the distribution would be an interesting idea (≈37:18).
- *Is this a multi-armed bandit problem?* Yes, and the paper describes it that way (≈37:18).
- *Why does GEPA put new prompts back into the pool when there are others to try?* So that later rounds can build on them. Everything in the pool has already been evaluated (≈44:19–45:05).
- *Are prompts off the frontier thrown away?* He believes so; in any case only the filtered pool is sampled (≈45:52).
- *Can GEPA get stuck near the prompt it starts from?* It is a fair concern. One could start from several generated prompts, as MIPRO does. Ryan does not know whether the authors tried that (≈45:52–46:37).
- *Genetic algorithms keep large populations. How many candidates does GEPA keep?* The frontier limits it, so the number depends on how many tasks are in your evaluation set. More diversity would be an interesting extension (≈50:33).
