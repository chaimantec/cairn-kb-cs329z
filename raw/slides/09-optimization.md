---
title: Lecture 9 — Optimization (slide deck)
lecture: 9
slides: 125
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture09.pdf
note: The deck prints no slide numbers. Slide N here is page N of the PDF.
figure_audit: 80 figure- and table-heavy slides (3, 8, 14-22, 24-26, 31-33, 38-41, 43, 45, 49, 50, 53, 55-57, 59-68, 72-79, 81-95, 97-103, 107-111, 113-115, 118-120) were checked by independent readers at 1800 px, with close-ups of the charts, diagrams and dense tables. They found no difference. Before that, slides 86-90 had been numbered one too low, which a comparison with the PDF's text corrected. Values read off charts are approximate.
images: 48 slides have a rendered image, embedded under their heading. The other 77 are titles, dividers, text (some with a decorative picture), tables, terminal sessions and prompts already transcribed exactly, build steps of a drawing shown complete on another slide, and figures shown elsewhere (72 and 73 are lecture 2's slides 100 and 113; 120 repeats 77).
---

# Lecture 9 — Optimization: slide-by-slide

Text and figures of every slide in [`lecture09.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf), transcribed from the deck. The deck prints no slide numbers, so slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Titles in parentheses were added here for slides that print none.

**Slides that build on others.** Slides 27–62 are one animated example of MIPROv2 on the iris task, built up step by step. Slides 85–87 mark up the PPO half of slide 83, and slides 89–93 the GRPO half. Slide 120 shows the charts of slide 77 again.

**Printed slips.** Slide 15 says "we throw ignore the ground truth labels". Slides 15 and 18 credit arXiv 2005.14165, the few-shot paper of slide 14, for figures of Lu et al. Slide 21 searches for examples on the devset, slide 22 on the trainset. On slide 18, entropy "approaches the oracle", but for the 2.7B model the oracle is often far ahead (SST-2: 80.2 against 89.8). Slides 39 and 40 print "Pedal" for petal; slides 41–43 print "verginica", and slide 43's answer "virginia". The first call on slide 41 passes the sepal values first, though the function takes the petal values first. On slide 79 the gain of Llama-2-13B is printed as +13.1, while 34.4 − 21.2 is 13.2. On slide 115 the title counts 15 kept improvements, and the 15 labeled points include the baseline. On slide 118, line 4 of the algorithm starts from Π, not from the Π′ of line 2. Slide 123's progress bar belongs to lecture 8.

**Companion pages:** [wiki page](../../wiki/09-optimization.md) · [transcript](../transcripts/09-optimization.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–6 | Announcements, poll, objectives, overview |
| 7–11 | Conditions for optimization: three pillars, when to optimize, benefits |
| 12–18 | Few-shot optimization: the order of examples |
| 19–22 | Bootstrapped reasoning: STaR, DSPy |
| 23–25 | Reflective optimization: OPRO |
| 26–63 | MIPROv2: overview, then a worked example |
| 64 | TextGrad |
| 65–69 | GEPA: method, PAPILLON example, results; summary |
| 70–79 | Supervised fine-tuning: OpenThoughts-Agent, FireAct |
| 80–82 | Reinforcement learning for agents |
| 83–87 | PPO |
| 88–93 | GRPO: advantage and objective |
| 94–95 | DeepSeek-R1; GRPO against PPO |
| 96–104 | On-policy distillation: idea, loss, example, Qwen3 results; summary |
| 105–111 | Self-improvement: Darwin Gödel Machine, Meta-Harness |
| 112–116 | Auto-research; summary |
| 117–122 | Which strategy to use: BetterTogether, GEPA against GRPO, reasons for each |
| 123–125 | Summary |

---

## Slide 1 — Optimization

CS329Z: Engineering AI Agents

**Optimization**

Diyi Yang, Michael Ryan, John Yang

Title slide with the Stanford logo (red block S with a green tree) at top right.

## Slide 2 — Announcements

- Guest Lecture next Monday!
- Homework 2 releases next Monday.
- Homework 1 due next Friday, Midway report is the following week.

## Slide 3 — Quick Poll: Which Prompt is best for PaLM 2-L-IT

Three options, each a letter, a boxed prompt and a percentage to the right of the box:

| Option | Prompt | Percentage |
|---|---|---|
| A | [Math Problem] Let’s think step by step. | 71.8% |
| B | [Math Problem] Take a deep breath and work on this problem step-by-step. | **80.2%** |
| C | [Math Problem] Let’s combine our numerical command and clear thinking to quickly and accurately decipher the answer. | 74.5% |

80.2% is in bold.

## Slide 4 — (Optimization enables us to specify intent through data and evals)

**Optimization** enables us to specify intent through **data and evals** and improve our system.

Today we will break down **common optimization algorithms** and **when to use them**.

("Optimization", "data and evals", "common optimization algorithms" and "when to use them" are in red.)

## Slide 5 — Learning Objectives

- **Identify** when to use optimization for AI systems.
- **Describe** various common context/weight optimization algorithms.
- **Differentiate** times to use each optimization strategy.

## Slide 6 — Lecture Overview

- Conditions for Optimization (5 minutes)
- Context Optimization (25 minutes)
- Weight Optimization (25 minutes)
- Optimization with Agents (10 minutes)
- Which Strategy to Use (10 minutes)

## Slide 7 — Conditions for Optimization

Section divider. A progress bar along the bottom has five segments: **Conditions** (highlighted red), Context/Prompt, Weights, Agents, Which to Use? (black).

## Slide 8 — Three Pillars of AI Systems

Three rounded boxes side by side.

**Data** (blue box):

- Training Data
- Rollouts
- Demonstrations
- Human Feedback
- …

**System or Model** (green box):

- Language Model
- Compound AI System / Workflow
- Agentic System
- …

**Evaluation + Metric** (red box):

- Pass Rate
- Exact Match
- LLM Judge
- Cost/Latency
- …

Below the boxes: To optimize an AI System you need all three!

## Slide 9 — Is (Context) Optimization Necessary?

- Do we really need to fiddle with prompts anymore?
- Aren’t models going to just get better with scale?

- Optimization is useful for **LAST MILE** adaptation.
  - Once we know your exact setting we can adapt to it.
  - Models offer a great general solution, we can optimize for the specifics.

Illustration on the right, titled **LAST-MILE DELIVERY PROBLEM**, in orange and cream. On the left half, an aeroplane above a warehouse, a thick arrow pointing right and the text "First 99 % of journey". On the right half, houses, apartment blocks and map pins joined by winding dashed paths with a delivery van, and the text "Final 1 mile" beside a clock icon and a rising bar-chart icon. A logo at bottom right reads "AI Realist — Honest, data-driven dialogue about AI".

**Image Credit:** https://msukhareva.substack.com/p/the-last-mile-problem

## Slide 10 — When to Optimize

- You have data and evals that suit your particular domain.
- Examples and feedback can communicate requirements that are difficult to express completely in a prompt/system
  - Sometimes proper evals convey intent better and you can tune the system to your evals.
- The system has many complex components that are difficult to tune manually.

Icon on the right: a line-chart symbol, a red line on a grid inside a black square frame, rising, dipping once, then rising to the top right. No axis labels or values.

## Slide 11 — Benefits of Optimization

- **Greater reliability**: Reduce recurring errors and improve consistency across tasks.
- **Domain adaptation**: Improve performance on specialized tasks, workflows, and requirements.
- **Lower cost and latency**: Maintain quality with smaller models, shorter prompts, or fewer tool calls.
- **Learning from experience**: Turn successful trajectories and failure feedback into lasting improvements.
- **Adaptability**: Adjust behavior as models, tools, and task requirements change.

Illustration on the right: a cartoon grey-blue robot with a gear on its chest, sweating and gritting its teeth while lifting a barbell whose weight plates are marked "50".

## Slide 12 — Context Optimization

Section divider. The progress bar along the bottom (Conditions, Context/Prompt, Weights, Agents, Which to Use?) now highlights **Context/Prompt** in red.

## Slide 13 — Fewshot Optimization

Section divider with only the title "Fewshot Optimization".

## Slide 14 — Fewshot Prompting

![Slide 14 — Fewshot Prompting](../images/09-optimization/slide-14.jpg)

In addition to the task description, the model sees a few examples of the task. No gradient updates are performed.

A light-blue panel with five numbered lines, with grey arrows and italic annotations on the right:

```
1  Translate English to French:
2  sea otter => loutre de mer
3  peppermint => menthe poivrée
4  plush girafe => girafe peluche
5  cheese => ..............................
```

- "task description" points to line 1.
- "examples" points, with a branching arrow, to lines 2, 3 and 4.
- "prompt" points to line 5.

**Image Credit:** https://arxiv.org/pdf/2005.14165

## Slide 15 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]

![Slide 15 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]](../images/09-optimization/slide-15.jpg)

Figure: a pipeline running left to right.

At the left, two pink boxes. The upper one (solid border):

> **_Train 4 (sentence, label)_**
> (has a way of seeping into your consciousness, 1)

The lower one (dashed border):

> **_Train 4 (Prompt)_**
> Review: has a way of seeping into your consciousness
> Sentiment: positive

A dashed connector links the lower box to the "Train 4" tile (dashed border) at the start of the third ordering.

In the middle, rows of coloured tiles, each row one ordering of the four training examples (Train 1 yellow, Train 2 green, Train 3 blue, Train 4 pink):

- Row 1: Train 1, Train 2, Train 3, Train 4
- Row 2: Train 3, Train 4, Train 2, Train 1
- (vertical ellipsis)
- Last row: Train 4, Train 1, Train 2, Train 3

A block arrow leads from the orderings to a tall grey box labelled **PLM**. A block arrow leads from PLM to a stack of dashed grey boxes:

> **_Generation 1_**
> (Review: ) the ending is universally panned
> Sentiment: negative
> Review: features multiple endings
> Sentiment: positive

(vertical ellipsis)

> **_Generation N_**
> (Review: ) nice movie
> Sentiment: positive

A block arrow leads from the generations to a green box:

> **Probing Set (sentence, label)**
> (the ending is universally panned, 0)
> (features multiple endings, 1)
> …
> (nice movie, 1)

Text below the figure:

Try a bunch of prompt orderings on the trainset and measure how this changes labels on the probing set. Interestingly we throw ignore the ground truth labels on the probing set.

$$\text{GlobalE}_m = \sum_{v \in V} -p_m^v \log p_m^v \qquad \text{LocalE}_m = \frac{\sum_i \sum_{v \in V} -p_{i,m}^v \log p_{i,m}^v}{\vert D \vert}$$

**Image Credit:** https://arxiv.org/pdf/2005.14165

## Slide 16 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]

![Slide 16 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]](../images/09-optimization/slide-16.png)

Two columns of four green boxes, each with an arrow pointing to a label:

| Sentence | High Global Entropy | Low Global Entropy |
|---|---|---|
| the ending is universally panned | 0 | 0 |
| features multiple endings | 1 | 0 |
| quite hard to sit through | 0 | 0 |
| nice movie | 1 | 0 |

Below the left column:

$$\text{GlobalE}_m = \sum_{v \in V} -p_m^v \log p_m^v$$

## Slide 17 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]

![Slide 17 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]](../images/09-optimization/slide-17.png)

Two columns, **High Local Entropy** (left) and **Low Local Entropy** (right). In each, a green box "the ending is universally panned" has a down arrow to a small bar chart of two black bars on grey, labelled 0 and 1 on the x-axis, with "logprobs" underneath. No y-axis values.

- High Local Entropy: the bars for 0 and 1 are of equal height.
- Low Local Entropy: the bar for 0 is tall and the bar for 1 is very short.

Average over probe set

$$\text{LocalE}_m = \frac{\sum_i \sum_{v \in V} -p_{i,m}^v \log p_{i,m}^v}{\vert D \vert}$$

## Slide 18 — Fantastically Ordered Prompts and Where to Find Them [Lu et al., 2022]

A results table (subscripts as printed; bold as printed):

| | SST-2 | SST-5 | DBPedia | MR | CR | MPQA | Subj | TREC | AGNews | RTE | CB |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Majority | 50.9 | 23.1 | 9.4 | 50.0 | 50.0 | 50.0 | 50.0 | 18.8 | 25.0 | 52.7 | 51.8 |
| Finetuning (Full) | 95.0 | 58.7 | 99.3 | 90.8 | 89.4 | 87.8 | 97.0 | 97.4 | 94.7 | 80.9 | 90.5 |
| GPT-3 2.7B | $78.0_{10.7}$ | $35.3_{6.9}$ | $81.1_{1.8}$ | $68.0_{12.9}$ | $76.8_{11.7}$ | $66.5_{10.3}$ | $49.1_{2.9}$ | $55.3_{4.4}$ | $72.9_{4.8}$ | $48.6_{1.9}$ | $50.4_{0.7}$ |
| LocalE | $\mathbf{81.0}_{6.0}$ | $42.3_{4.7}$ | $80.3_{1.7}$ | $75.6_{4.1}$ | $79.0_{5.5}$ | $72.5_{5.8}$ | $54.2_{4.2}$ | $54.0_{2.6}$ | $72.3_{4.6}$ | $50.4_{1.9}$ | $50.5_{0.8}$ |
| GlobalE | $80.2_{4.2}$ | $\mathbf{43.2}_{4.3}$ | $\mathbf{81.2}_{0.9}$ | $\mathbf{76.1}_{3.8}$ | $\mathbf{80.3}_{3.4}$ | $\mathbf{73.0}_{4.3}$ | $\mathbf{54.3}_{4.0}$ | $\mathbf{56.7}_{2.0}$ | $\mathbf{78.1}_{1.9}$ | $\mathbf{51.3}_{1.8}$ | $\mathbf{51.2}_{0.8}$ |
| Oracle | $89.8_{0.7}$ | $48.0_{1.1}$ | $85.4_{1.6}$ | $87.4_{0.9}$ | $90.1_{0.7}$ | $80.9_{1.4}$ | $60.3_{10.3}$ | $62.8_{4.2}$ | $81.3_{2.9}$ | $53.4_{3.1}$ | $52.5_{1.4}$ |
| GPT-3 175B | $\mathbf{93.9}_{0.6}$ | $54.4_{2.5}$ | $95.4_{0.9}$ | $\mathbf{94.6}_{0.7}$ | $91.0_{1.0}$ | $83.2_{1.5}$ | $71.2_{7.3}$ | $72.1_{2.7}$ | $85.1_{1.7}$ | $70.8_{2.8}$ | $75.1_{5.1}$ |
| LocalE | $93.8_{0.5}$ | $\mathbf{56.0}_{1.7}$ | $95.5_{0.9}$ | $94.5_{0.7}$ | $91.3_{0.5}$ | $\mathbf{83.3}_{1.7}$ | $75.0_{4.6}$ | $71.8_{3.2}$ | $\mathbf{85.9}_{0.7}$ | $\mathbf{71.9}_{1.4}$ | $74.6_{4.2}$ |
| GlobalE | $\mathbf{93.9}_{0.6}$ | $53.2_{2.1}$ | $\mathbf{95.7}_{0.7}$ | $\mathbf{94.6}_{0.2}$ | $\mathbf{91.7}_{0.4}$ | $82.0_{0.8}$ | $\mathbf{76.3}_{3.5}$ | $\mathbf{73.6}_{2.5}$ | $85.7_{1.0}$ | $71.8_{1.9}$ | $\mathbf{79.9}_{3.3}$ |
| Oracle | $94.7_{0.2}$ | 58.2 | $96.7_{0.2}$ | $95.5_{0.2}$ | $92.6_{0.4}$ | $85.5_{0.8}$ | $81.1_{4.9}$ | $77.0_{1.2}$ | $87.7_{0.6}$ | $74.7_{0.4}$ | $83.0_{0.9}$ |

Using the probing set and measuring entropy approaches the oracle ordering accuracy (trying every ordering to find the best on the devset)

**Image Credit:** https://arxiv.org/pdf/2005.14165

## Slide 19 — Bootstrap Reasoning

![Slide 19 — Bootstrap Reasoning](../images/09-optimization/slide-19.jpg)

We know Chain of Thought Reasoning is important… but labeled examples for few shot often do not come with reasoning.

Figure: two columns, **Standard Prompting** and **Chain-of-Thought Prompting**, each with a "Model Input" box (blue tab) above a "Model Output" box (green tab).

Standard Prompting, Model Input:

> Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls. Each can has 3 tennis balls. How many tennis balls does he have now?
>
> A: The answer is 11.
>
> Q: The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more, how many apples do they have?

Model Output (with a red cross):

> A: The answer is 27.

Chain-of-Thought Prompting, Model Input (the reasoning sentences are highlighted in blue):

> Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls. Each can has 3 tennis balls. How many tennis balls does he have now?
>
> A: Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 tennis balls. 5 + 6 = 11. The answer is 11.
>
> Q: The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more, how many apples do they have?

Model Output (the reasoning is highlighted in green; green tick):

> A: The cafeteria had 23 apples originally. They used 20 to make lunch. So they had 23 - 20 = 3. They bought 6 more apples, so they have 3 + 6 = 9. The answer is 9.

**Image Credit:** https://arxiv.org/pdf/2201.11903

## Slide 20 — Bootstrap Reasoning: STaR [Zelikman et al., 2022]

![Slide 20 — Bootstrap Reasoning: STaR [Zelikman et al., 2022]](../images/09-optimization/slide-20.jpg)

We can rejection sample our way to mining reasoning traces

Figure: a loop diagram on a grey rounded background.

- A box "Question" has an arrow into the box "Language Model".
- From "Language Model", an arrow labelled "Rationale Generation" goes right to a green box "Rationale, Answer".
- From that box, an upward path marked "Correct Answer" with a green tick runs back over the top into the box "Question, Rationale, Answer".
- From the same box, a downward path marked "Wrong Answer" with a red cross goes into a yellow box "Hint".
- From "Hint", a curved arrow labelled "Rationalize" passes under "Language Model" and ends at a second green box "Rationale, Answer" at the bottom.
- From that second box, a path with a green tick runs left and up into "Question, Rationale, Answer".
- A dashed arrow labelled "Finetune" goes from "Question, Rationale, Answer" to "Language Model".

To the right of the diagram, an example in monospace (question and choices in blue, rationale in dark red):

```
Q: What can be used
to carry a small dog?
Answer Choices:
(a) swimming pool
(b) basket
(c) dog show
(d) backyard
(e) own home
A: The answer must be
something that can be
used to carry a small
dog. Baskets are
designed to hold things.
Therefore, the answer
is basket (b).
```

**Image Credit:** https://arxiv.org/pdf/2203.14465

## Slide 21 — Bootstrap Reasoning: DSPy [Khattab et al., 2023]

![Slide 21 — Bootstrap Reasoning: DSPy [Khattab et al., 2023]](../images/09-optimization/slide-21.jpg)

We don’t even need to fine-tune; just rejection sample successful reasoning.

Figure: two parallel rows, each running left to right with black arrows: **Input** (a document icon), **Model** (a chip icon labelled "LLM"), **Reasoning** and **Output** (a larger text block above a smaller one), **Metric** (four vertical red-and-green gauge bars with grey markers), then a thumb icon.

- Top row: the Reasoning/Output pair is circled in green and marked **Keep**; a green thumbs-up follows the metric.
- Bottom row: the Reasoning/Output pair is circled in red and marked **Discard**; a red thumbs-down follows the metric.

The gauge bars are drawn at the same levels in both rows.

Text on the right: **Then try out combinations on the devset to find best performing fewshot examples.**

## Slide 22 — Bootstrap Reasoning: DSPy [Khattab et al., 2023]

![Slide 22 — Bootstrap Reasoning: DSPy [Khattab et al., 2023]](../images/09-optimization/slide-22.jpg)

Figure on the left, titled "Bootstrap Random Search", with two dashed panels.

1. "① Bootstrap Demonstrations — For each module m in $\Phi$:" A stack of documents labelled $\mathcal{D}$ feeds, inside a stack of orange cards, Input → Program $\Phi$ → Outputs (starred cards) → Metric $\mu$ (red-and-green bars) with a green thumbs-up. Below: "… $N \times K$".
2. "② Search Combinations". "Random Search" (a die with question marks and a magnifying glass) braces three rows, each a set of starred demonstration cards "x $m$" feeding a program window, then an arrow to metric bars and a score: **32%** (orange), **16%** (red), **54%** (green). Below: "… $I$".

Table on the right:

| Program | Compilation | Training | GPT-3.5 Dev | GPT-3.5 Test | Llama2-13b-chat Dev | Llama2-13b-chat Test |
|---|---|---|---|---|---|---|
| `vanilla` | `none` | n/a | 24.0 | 25.2 | 7.0 | 9.4 |
| `vanilla` | `fewshot` | `trainset` | 33.1 | – | 4.3 | – |
| `vanilla` | `bootstrap` | `trainset` | 44.0 | – | 28.0 | – |
| `vanilla` | `bootstrap×2` | `trainset` | 64.7 | 61.7 | 37.3 | 36.5 |
| `CoT` | `none` | n/a | 50.0 | – | 26.7 | – |
| `CoT` | `fewshot` | `trainset` | 63.0 | – | 27.3 | – |
| `CoT` | `fewshot` | `+human_CoT` | 78.6 | 72.4 | 34.3 | 33.7 |
| `CoT` | `bootstrap` | `trainset` | 80.3 | 72.9 | 43.3 | – |

Table 1: Results with in-context learning on GSM8K math word problems.

**Bootstrapping Reasoning/Outputs and then randomly searching on the trainset can be better than providing human reasoning or gold labels.**

**Image Credit:** https://aclanthology.org/2024.emnlp-main.525.pdf
**Table Credit:** https://arxiv.org/pdf/2310.03714

## Slide 23 — Reflective Optimization

Section divider with only the title "Reflective Optimization".

## Slide 24 — Large Language Models as Optimizers [Yang et al., 2024]

![Slide 24 — Large Language Models as Optimizers [Yang et al., 2024]](../images/09-optimization/slide-24.jpg)

Figure, left: a loop diagram.

- Box "LLM as optimizer" → ellipse "generated solutions".
- "generated solutions" → box "objective function evaluator" (upwards) → ellipse "scores".
- "scores" → box "meta-prompt" (downwards); "generated solutions" also → "meta-prompt".
- "meta-prompt" → "LLM as optimizer".
- "generated solutions" → "return top solutions when finish" (leftwards).

The meta-prompt box contains "solution-score pairs" (blue) and "task description" (red). Lines expand it into a panel on the right showing an example meta-prompt (task description in orange, solution-score pairs in blue, exemplars in purple):

> I have some texts along with their corresponding scores. The texts are arranged in ascending order based on their scores, where higher scores indicate better quality.
>
> text:
> Let’s figure it out!
> score:
> 61
>
> text:
> Let’s solve the problem.
> score:
> 63
>
> (. . . more instructions and scores . . . )
>
> The following exemplars show how to apply your text: you replace \<INS> in each input with your text, then read the input and give an output. We say your output is wrong if your output is different from the given output, and we say your output is correct if they are the same.
>
> input:
> Q: Alannah, Beatrix, and Queen are preparing for the new school year and have been given books by their parents. Alannah has 20 more books than Beatrix. Queen has 1/5 times more books than Alannah. If Beatrix has 30 books, how many books do the three have together?
> A: \<INS>
> output:
> 140
>
> (. . . more exemplars . . . )
>
> Write your new text that is different from the old ones and has a score as high as possible. Write the text in square brackets.

**Allow the LLM to see past instructions and how performant they were, then ask the LLM to write a new instruction.**

**Image Credit:** https://arxiv.org/pdf/2309.03409

## Slide 25 — Large Language Models as Optimizers [Yang et al., 2024]

Table 1: Top instructions with the highest GSM8K zero-shot test accuracies from prompt optimization with different optimizer LLMs. All results use the pre-trained `PaLM 2-L` as the scorer.

| Source | Instruction | Acc |
|---|---|---|
| *Baselines* | | |
| (Kojima et al., 2022) | Let’s think step by step. | 71.8 |
| (Zhou et al., 2022b) | Let’s work this out in a step by step way to be sure we have the right answer. | 58.8 |
| | (empty string) | 34.0 |
| *Ours* | | |
| `PaLM 2-L-IT` | Take a deep breath and work on this problem step-by-step. | **80.2** |
| `PaLM 2-L` | Break this down. | 79.9 |
| `gpt-3.5-turbo` | A little bit of arithmetic and a logical approach will help us quickly arrive at the solution to this problem. | 78.5 |
| `gpt-4` | Let’s combine our numerical command and clear thinking to quickly and accurately decipher the answer. | 74.5 |

Identifies interesting strategies like “Take a deep breath…”

**Image Credit:** https://arxiv.org/pdf/2309.03409

## Slide 26 — MIPROv2 [Opsahl-Ong et al., 2024]

![Slide 26 — MIPROv2 [Opsahl-Ong et al., 2024]](../images/09-optimization/slide-26.jpg)

Figure: three dashed panels on a light-blue background, left to right.

- "① Bootstrap Demonstrations — For each module m in $\Phi$:" documents $\mathcal{D}$ → (Input → Program $\Phi$ → Outputs → Metric $\mu$, green thumbs-up), with "… $N \times K$".
- "② Propose Instruction Candidates — For each module m in $\Phi$:" the program window → llama icon → code "Summary"; documents $\mathcal{D}$ → llama icon → document "Summary"; also "Demos" (starred cards) and "Tips" (light bulb). These four are bracketed into a third llama icon → blue instruction cards, "… $N$ Instructions".
- "③ Search Combinations" — "Bayes Search" (a bell-shaped distribution with a magnifying glass) braces three rows, each pairing a blue instruction card with starred demonstration cards "x $m$" → program window → metric bars with scores **32%** (orange), **16%** (red), **54%** (green), and "… $I$".

1. Bootstrap Demonstrations (Reasoning/Output if the program is CoT)
2. Propose Instructions based on Reflection
3. Search the Combinations of Instructions and Demonstrations

**Let’s walk through an example!**

**Image Credit:** https://aclanthology.org/2024.emnlp-main.525.pdf

## Slide 27 — > Bootstrap Fewshot Generation

We run training examples several times to collect successful traces of your program to use as few shot demonstrations.

## Slide 28 — > Bootstrap Fewshot Generation

LM Program

A dark code window:

```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):

        return (                                )
```

Inside the parentheses of `return ( )` is an inset drawing: four inputs `ptl_len`, `ptl_wid`, `sep_len`, `sep_wid`, each with a block arrow into a chip icon labelled "LLM", and a block arrow out to `species`.

## Slide 29 — > Bootstrap Fewshot Generation

Same as slide 28 (the "LM Program" code window `classify_iris`), with a stack of documents labelled **Training Input** added to its left.

## Slide 30 — > Bootstrap Fewshot Generation

Adds to slide 29 a **Metric** on the right of the program: four vertical red-and-green gauge bars with grey markers. Still shown: Training Input, LM Program.

## Slide 31 — > Bootstrap Fewshot Generation

Adds two blue block arrows: from Training Input into the LM Program, and from the LM Program to the Metric.

## Slide 32 — > Bootstrap Fewshot Generation

![Slide 32 — > Bootstrap Fewshot Generation](../images/09-optimization/slide-32.jpg)

The arrows are now red, and two more red arrows are added: one from the training documents to the `def` line and one inside the program pointing at the `return` line. A red thumbs-down is added beside the Metric. Below the program, an orange box reading "Species Prediction Rationale and Output" is crossed out with a large red X.

If the output scores poorly on the metric we discard the trace

## Slide 33 — > Bootstrap Fewshot Generation

![Slide 33 — > Bootstrap Fewshot Generation](../images/09-optimization/slide-33.jpg)

The same drawing with red arrows (Training Input → `classify_iris` LM Program → Metric), now with a green thumbs-up beside the Metric. The orange box "Species Prediction Rationale and Output" below the program has a green tick instead of the red X.

If the output scores highly on the metric we keep the trace

## Slide 34 — > Bootstrap Fewshot Generation

An orange box containing one kept trace:

```
petal_length: "1.4",
petal_width: "0.2",
sepal_length: "4.6",
sepal_width: "3.2",
rationale: “Let’s think step by step in order to predict
the iris species. We know that the petal length is 1.4 cm,
which is relatively short compared to the other species.
The petal width is 0.2 cm, which is also relatively narrow.
The sepal length is 4.6 cm, which is relatively long, and
the sepal width is 3.2 cm, which is relatively wide. Based
on these characteristics, we can conclude that the iris
species is likely to be setosa.",
answer: "setosa"
```

Below the box: ...

## Slide 35 — > Grounded Instruction Proposal with MIPROv2

We collect several details about your task to inform the prompt proposal LM.

## Slide 36 — > Grounded Instruction Proposal with MIPROv2

1\. Program-Aware Grounding

Only the headings are on the page.

## Slide 37 — > Grounded Instruction Proposal with MIPROv2

1\. Program-Aware Grounding

Adds the dark code window of the program:

```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):

        return (                                )
```

Inside `return ( )` is the inset drawing: inputs `ptl_len`, `ptl_wid`, `sep_len`, `sep_wid` → "LLM" chip → `species`.

## Slide 38 — > Grounded Instruction Proposal with MIPROv2

1\. Program-Aware Grounding

The same code window `classify_iris`, with a red rule added under the subheading and this generated description added below the code:

```
The task the program is designed to solve is classifying iris flowers into
one of three species (setosa, versicolour, or virginica) based on the given
dimensions of their petals and sepals. The program uses a language model to
predict the species by reasoning through the provided dimensions.
```

## Slide 39 — > Grounded Instruction Proposal with MIPROv2

2\. Data-Aware Grounding

| Sepal Length | Sepal Width (cm) | Pedal Length (cm) | Pedal Width (cm) | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 6.3 | 2.3 | 4.4 | 1.3 | Iris-versicolor |
| 5.4 | 3.7 | 1.5 | 0.2 | Iris-setosa |
| 6.9 | 3.1 | 5.1 | 2.3 | Iris-virginica |

…

## Slide 40 — > Grounded Instruction Proposal with MIPROv2

2\. Data-Aware Grounding

The table is cut to its first two rows:

| Sepal Length | Sepal Width (cm) | Pedal Length (cm) | Pedal Width (cm) | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 6.3 | 2.3 | 4.4 | 1.3 | Iris-versicolor |

…

Below it, the generated data summary:

```
The dataset appears to have three classes: setosa, versicolor, and
virginica. Each of the classes has a distinct distribution on the
petal_length and petal_width variables. However, the sepal_length and
sepal_width variables appear to have less clear cut trends. Additionally,
the species variable does not provide much additional information since it
is a duplicate of the answer variable. ---

Is this correct? Can I improve this? Please let me know if so.
```

## Slide 41 — > Grounded Instruction Proposal with MIPROv2

3\. Successful Bootstrapped Program Traces

The code window `classify_iris` with its inset LLM drawing (as on slide 37), and below it two calls, each with its output and a thumb:

```python
classify_iris(5.1, 3.5, 1.4, 0.2)    “versicolor”
classify_iris(5.1, 1.8, 5.9, 3.0)    “verginica”
```

The first has a red thumbs-down, the second a green thumbs-up.

## Slide 42 — > Grounded Instruction Proposal with MIPROv2

3\. Successful Bootstrapped Program Traces

The code window and the rejected call are removed; only the successful call remains, at the bottom, with its green thumbs-up:

```python
classify_iris(5.1, 1.8, 5.9, 3.0)    “verginica”
```

## Slide 43 — > Grounded Instruction Proposal with MIPROv2

3\. Successful Bootstrapped Program Traces

The successful call moves to the top (green thumbs-up):

```python
classify_iris(5.1, 1.8, 5.9, 3.0)    “verginica”
```

Below it, the full trace:

```
petal_length: 5.1
petal_width: 1.8
sepal_length: 5.9
sepal_width: 3.0
rationale: Let’s think step by step to produce the answer. We know that the
petal length of 5.1 is relatively long compared to the setosa species,
which typically has a petal length of around 4.8. The petal width of 1.8 is
also slightly wider than the setosa species, which typically has a petal
width of around 1.5. The sepal length and width are both relatively long
compared to the setosa species. Therefore, based on these characteristics,
we can conclude that the iris is likely to be either a versicolor or
virginica. However, the sepal length of 5.9 and the sepal width of 3.0 are
slightly more characteristic of the virginica species. Therefore, we can
answer: virginia
```

## Slide 44 — > Grounded Instruction Proposal with MIPROv2

4\. Prompting Tips

We only show one of these at a time.

- “Don’t be afraid to be creative”
- “The instruction should include a high stakes scenario in which the LM must solve the task!”
- “Provide the LM with a persona that is relevant to the task (ie. \\"You are a ...\\")”
- “Keep the instruction clear and concise.”

(The four quotes are scattered across the page, without bullets.)

## Slide 45 — > Grounded Instruction Proposal with MIPROv2

![Slide 45 — > Grounded Instruction Proposal with MIPROv2](../images/09-optimization/slide-45.jpg)

Diagram: four inputs on the left, each with a black arrow into an "LLM" chip icon, and one arrow from the chip to **Instructions** on the right. The inputs are:

- `</>` Program Summary (green code symbol)
- Data Summary (stack-of-documents icon)
- Successful Traces (green thumbs-up)
- Tips (yellow light bulb)

## Slide 46 — > Grounded Instruction Proposal with MIPROv2

Instructions

(Build step: the slide shows only the title and the single word "Instructions", right of centre.)

## Slide 47 — > Grounded Instruction Proposal with MIPROv2

Instructions

The word "Instructions" has moved to the top centre, above three wide blue rounded boxes with dark grey borders, each holding one candidate instruction in white monospace text, followed by "...".

```
Using the provided petal length, petal width, sepal length, and sepal
width measurements in cm, predict the iris species accurately to save a
critically endangered species from extinction.
```

```
Given the petal length, petal width, sepal length, and sepal width in
centimeters, predict the species of the iris flower (setosa, versicolour,
or virginica). Provide a step-by-step reasoning for your prediction based
on the given measurements.
```

```
Given the critical situation in which a rare species of iris is on the
brink of extinction, predict the iris species based on the dimensions of
the petals and sepals in order to save it from extinction.
```

...

## Slide 48 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Given our set of instructions and demonstrations from the first two steps we iteratively sample combinations to update our belief that a given instruction or demonstration is good using a bayesian surrogate model.

## Slide 49 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

Figure: two columns of boxes with sliders between them. Left column, blue rounded boxes with dark grey borders: **Instruction 1**, **Instruction 2**, **Instruction 3**, "...", **Instruction N**. Right column, orange boxes with darker orange borders: **Demo Set 1**, **Demo Set 2**, **Demo Set 3**, "...", **Demo Set N**. Under the heading "Beliefs", each box has beside it a horizontal slider, green on the left and red on the right, with a grey handle; all the handles are at the middle.

Sample parameters for our program based on beliefs

## Slide 50 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

The same drawing as slide 49, with a selection added: the borders of **Instruction 1** and **Demo Set 2** are now red.

Sample parameters for our program based on beliefs

## Slide 51 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Build step: everything from slide 50 is removed except the two selected boxes, **Instruction 1** (blue, red border) and **Demo Set 2** (orange, red border), each in its previous position.

## Slide 52 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Figure: the two selected boxes, **Instruction 1** and **Demo Set 2** (both with red borders), now both at the top. Below them is a dark code-editor window with red, yellow and green window dots:

```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return (                    )
```

Inside the parentheses of the `return` statement is a white rounded box: four inputs, **ptl_len**, **ptl_wid**, **sep_len**, **sep_wid**, each with a block arrow pointing right into a rounded square holding a chip icon labelled **LLM**; a block arrow leads from it to **species**.

Slot parameters into the program

## Slide 53 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

![Slide 53 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../images/09-optimization/slide-53.jpg)

The same drawing as slide 52, with one change: the white LLM box in the code now has an orange border with a blue border outside it (the colours of the demo-set and instruction boxes).

```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return (                    )
```

Slot parameters into the program

## Slide 54 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Figure: on the left, a stack of three overlapping pages with horizontal lines standing for text; a blue block arrow points right from the stack to a single page.

Sample minibatch from training data
\*Every few iterations we also do a full evaluation

## Slide 55 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

![Slide 55 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../images/09-optimization/slide-55.jpg)

Figure, left to right: **Training Input** (a page of horizontal lines); red arrows into the **LM Program** (the code window holding the LLM box with its orange and blue borders); a red arrow from the program to **Metric**, drawn as four vertical bars, green below and red above a grey handle, at differing heights, with a green thumbs-up icon to their right. Three red arrows are on the input side: one points at the `def` line, one at the left part of the window between the input page and the program, and one at `return`.

```python
def classify_iris(ptl_len, ptl_wid, sep_len, sep_wid):
    return                    )
```

(The opening parenthesis after `return` does not show on this slide; only the closing one is visible.)

Run the minibatch on the updated program

## Slide 56 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

The belief drawing of slide 50 again (**Instruction 1** and **Demo Set 2** bordered red, all slider handles at the middle), with a green thumbs-up added at the right edge.

Update beliefs based on mini batch results

## Slide 57 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

![Slide 57 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../images/09-optimization/slide-57.png)

Beliefs

The same drawing without the thumbs-up, after the update: the slider handles of **Instruction 1** and **Demo Set 2** have moved to the right (more green). All other handles are still at the middle.

Update beliefs based on mini batch results

## Slide 58 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

Compared with slide 57, the red selection borders are gone. The sliders keep their new positions.

Repeat num_batches times, doing a full evaluation every few iterations

## Slide 59 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

Another iteration: **Instruction 2** and **Demo Set N** are bordered red, a red thumbs-down appears at the right, and the handles of those two boxes have moved to the left (more red). Instruction 1 and Demo Set 2 keep their raised positions.

Repeat num_batches times, doing a full evaluation every few iterations

## Slide 60 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

Another iteration: **Instruction 1** and **Demo Set 3** are bordered red, with a red thumbs-down. The handle of Instruction 1 has moved back left, to about the middle, and the handle of Demo Set 3 has moved left. Instruction 2, Demo Set 2 and Demo Set N keep their positions from slide 59.

Repeat num_batches times, doing a full evaluation every few iterations

## Slide 61 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Beliefs

Another iteration: **Instruction 3** and **Demo Set 2** are bordered red, with a green thumbs-up. Both of their handles have moved to the right.

Repeat num_batches times, doing a full evaluation every few iterations

## Slide 62 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

![Slide 62 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2](../images/09-optimization/slide-62.png)

Beliefs

Another iteration: **Instruction 1** and **Demo Set 1** are bordered red, with a green thumbs-up. Both of their handles have moved to the right. At this point the handles of Instruction 1, Demo Set 1, Instruction 3 and Demo Set 2 are right of the middle, those of Instruction 2, Demo Set 3 and Demo Set N are left of it, and that of Instruction N is at the middle.

Repeat num_batches times, doing a full evaluation every few iterations

## Slide 63 — > Optimizing the Combination of Instructions and Demonstrations in MIPROv2

Example Optimized Module

Figure: a grey rounded box holding the starting instruction, a blue arrow pointing down from it, and a second grey box holding the optimized module (instruction plus one demonstration).

Top box:

```
“Given the petal and sepal dimensions in cm, predict the iris species.”
```

Bottom box:

```
Given the critical situation in which a rare species of iris is on the brink
of extinction, predict the iris species based on the dimensions of the
petals and sepals in order to save it from extinction.
—
petal_length: "1.5",petal_width: "0.1",sepal_length: "5.2",sepal_width:
"4.1",
rationale: "predict the iris species. We know that the petal length is 1.5
cm, which is relatively short compared to the other species. The petal width
is 0.1 cm, which is also relatively narrow. The sepal length is 5.2 cm,
which is relatively long, and the sepal width is 4.1 cm, which is also
relatively wide. Based on these characteristics, we can conclude that the
iris species is likely to be setosa.",
answer: “setosa"
—
```

## Slide 64 — Feedback Gradients (TextGrad) [Yuksekgonul et al., 2024]

![Slide 64 — Feedback Gradients (TextGrad) [Yuksekgonul et al., 2024]](../images/09-optimization/slide-64.jpg)

Figure, in two parts.

Left, a computation graph. Under **Inputs**, three circles with speech-bubble icons: **Prompt**, **Query**, **Tool Prompt**. Three boxes: **LLM**, **Search Engine**, **Tool Caller**. Grey arrows go from Prompt to LLM, from Query to all three boxes, and from Tool Prompt to Tool Caller. Each box points to its own document circle labelled **Output** (together captioned **Intermediate Outputs**). The three outputs point into a second **LLM**, which produces **Final Output**. Final Output and a document circle labelled **Evaluation Instruction** point into a third **LLM**, which produces **Loss**. Two curved blue backward arrows carry the feedback:

- from Final Output back to the first Output, labelled $\frac{\partial \text{Loss}}{\partial \text{Response}} =$ *"this response can be improved by..."*
- from the first Output back to Prompt, labelled $\frac{\partial \text{Loss}}{\partial \text{Prompt}} =$ *"this prompt can be improved by..."*

Right, two text boxes joined by a curved blue arrow running from the first down to the second.

> You will answer a reasoning question. Think step by step. The last line of your response should be of the following format: 'Answer: \$VALUE' where VALUE is a numerical value.

**Prompt at initialization (Accuracy = 77.8%)**

> You will answer a reasoning question. List each item and its quantity in a clear and consistent format, such as '- Item: Quantity'. Sum the values directly from the list and provide a concise summation. Ensure the final answer is clearly indicated in the format: 'Answer: \$VALUE' where VALUE is a numerical value. Verify the relevance of each item to the context of the query and handle potential errors or ambiguities in the input. Double-check the final count to ensure accuracy."

**Prompt after optimization (Accuracy = 91.9%)**

Have an LLM reflect on what can be improved about an output and propagate that feedback back through the prompts in the system.

**Image Credit:** https://arxiv.org/pdf/2406.07496

## Slide 65 — Genetic Pareto Prompt Evolution (GEPA) [Agrawal et al., 2026]

![Slide 65 — Genetic Pareto Prompt Evolution (GEPA) [Agrawal et al., 2026]](../images/09-optimization/slide-65.jpg)

Figure: a flowchart of an optimization loop.

- **Initialize** (top left) leads by a solid arrow to the oval **While Budget > 0**, which leads down to **Candidate Pool P**. A dashed arrow also runs from Initialize to the pool.
- **Candidate Pool P** is a tree: $P_0$ has children $P_1$ and $P_2$; $P_1$ has children $P_3$ and $P_4$.
- Below it is the **Scores Matrix**, with columns in the order $P_3$, $P_1$, $P_4$, $P_0$, $P_2$ and rows Task 1, Task 2, Task 3, "...":

| | $P_3$ | $P_1$ | $P_4$ | $P_0$ | $P_2$ |
|---|---|---|---|---|---|
| Task 1 | green tick | red cross | red cross | red cross | red cross |
| Task 2 | red cross | green tick | red cross | red cross | green tick |
| Task 3 | red cross | red cross | red cross | red cross | green tick |

- Each task row points to **Best candidate *per* task**: $P_3$ for Task 1; $P_1$ and $P_2$ for Task 2; $P_2$ for Task 3. $P_3$ and $P_2$ are shaded green, $P_1$ is not.
- That leads to **Filtered Pool (Pareto Frontier)**, the same tree with $P_2$ and $P_3$ shaded green. A yellow band below reads **Pareto-based Candidate Filtering**.
- From the filtered pool, **Choose Strategy to create new candidate** leads up into the yellow panel **Propose New Candidate**, which has two alternatives:
  - **Reflective Prompt Mutation** ("Reflective" in orange): **Sample 1 candidate for mutation** gives $P_2$; $P_2$ and **Minibatch M** (sampled, along a dotted line, from a database cylinder $D_{\text{train}}$) feed **Rollouts: Execute $P_2$ on M**, then **Obtain text feedbacks using $\mu_f$**, then **Reflect and Propose New Prompt**.
  - **System Aware Merge** ("Merge" in orange): **Sample 2 candidates to merge** gives $P_3$ and $P_2$, then the box "***Strategically*** select prompt for each module, either from $P_2$ or $P_3$. If a module has evolved in $P_2$ but not in $P_3$, select from $P_2$ and vice-versa."
- The panel outputs **$P_{\text{new}}$**, which goes to **Perform Minibatch Eval** and then the diamond **Performance improved?** **No** leads to **Discard $P_{\text{new}}$** (red box); **Yes** leads to **Eval on all tasks + Add $P_{\text{new}}$ to Pool** (green box). Both return to **While Budget > 0**, and a dashed arrow runs from the green box to the Candidate Pool.
- A faint green circular arrow sits in the middle of the diagram.

**Image Credit:** https://arxiv.org/pdf/2507.19457

## Slide 66 — GEPA Example: PAPILLON [Siyan et al., 2025]

![Slide 66 — GEPA Example: PAPILLON [Siyan et al., 2025]](../images/09-optimization/slide-66.jpg)

Figure on the left: the **PAPILLON** (butterfly icon) **Pipeline** diagram. **User Query** points up to **Prompt Creator** (marked 1), which points to **New Privacy-Preserving Query**, which points up to **API-Based LLM** (marked 2). The API-Based LLM points down to **LLM Response**, which points down to **Information Aggregator** (marked 3). A second line from User Query also leads into the Information Aggregator. The Aggregator points down to **Final Output**. A dashed orange rectangle encloses the middle part of the pipeline; the API-Based LLM, User Query and Final Output lie outside it.

On the right:

Baseline Prompts from GEPA Paper (not the baseline prompts from the PAPILLON paper)

(1)

> Given a private user query, create a privacy-preserving request for a powerful external LLM.
>
> The LLM may assist without learning private information about the user.

(3)

> Respond to a user query.
>
> For inspiration, we found a potentially related request to a powerful external LLM and its response.

**Image Credit:** https://arxiv.org/pdf/2410.17127

## Slide 67 — GEPA Example

![Slide 67 — GEPA Example](../images/09-optimization/slide-67.jpg)

Figure: a tree of prompt candidates, each circle holding a candidate number and a score in parentheses. White circles with a bold outline and red arrows mark one path, 0 → 2 → 4 → 5 → 11; the last node, 11, is cyan; the other nodes are grey, with thin black arrows.

Edges:

- 0 (82.26) → 3 (87.76), 2 (90.99), 1 (85.74)
- 2 (90.99) → 4 (94.44)
- 3 (87.76) → 6 (91.7)
- 6 (91.7) → 7 (91.85), 8 (90.02)
- 4 (94.44) → 5 (94.67), 9 (93.83)
- 5 (94.67) → 11 (97.6)
- 9 (93.83) → 10 (93.67), 15 (94.33)

Text boxes joined by dotted lines to the nodes on the red path:

- Node 0: **Base Instruction.** Given a private user query, create a privacy-preserving request for a powerful external LLM. The LLM may assist without learning private information about the user.
- Node 2: **Expanded Privacy Strategies & Task Understanding** Adds detailed guidance on identifying and generalizing PII. Stresses analyzing query intent and introduces reasoning explanations for reformulation.
- Node 4: **Structured Output & Domain Best-Practices** Formalizes split into Reasoning and Request. Explicitly bans names/codes, describes abstraction & example use, requires detailed privacy justification and balance with task quality.
- Node 5: **Detailed, Transparent Transformation Rationale** Enforces transparent privacy reasoning and careful abstraction. Details location/name/general info removal, professional scenarios, and fictional character handling—always paired with an explanatory rationale.
- Node 11: **Rigorous, Exhaustive Protocol** Strict, stepwise PII & proprietary info abstraction; bans partial redaction. Full best-practices: always justify approach, maximize utility while ensuring auditable privacy—zero leakage tolerated.

**Image Credit:** https://arxiv.org/pdf/2507.19457

## Slide 68 — GEPA Results

| GPT-4.1 Mini | HotpotQA | IFBench | Hover | PUPA | AIME-2025 | LiveBench-Math | Aggregate | Improvement |
|---|---|---|---|---|---|---|---|---|
| Baseline | 38.00 | 47.79 | 46.33 | 78.57 | 49.33 | 58.20 | 53.03 | — |
| Trace (OptoPrime) | 60.33 | 51.19 | 46.00 | 74.18 | 45.33 | 60.74 | 56.30 | +3.27 |
| MIPROv2-No-Demos | 38.00 | 52.04 | 51.33 | 91.85 | 48.67 | 60.97 | 57.14 | +4.11 |
| MIPROv2 | 58.00 | 49.15 | 48.33 | 83.37 | 51.33 | 61.84 | 58.67 | +5.64 |
| TextGrad | 62.33 | 48.64 | 47.67 | 85.68 | 46.67 | 63.84 | 59.14 | +6.11 |
| GEPA | **69.00** | 52.72 | 51.67 | 94.47 | **59.33** | **64.13** | 65.22 | +12.19 |
| **GEPA+Merge** | 65.67 | **55.95** | **56.67** | **96.46** | **59.33** | **64.13** | **66.36** | **+13.33** |
| Optimized with Qwen3-8B, evaluated on GPT-4.1-Mini | | | | | | | | |
| GEPA-Qwen-Opt | 65.67 | 49.83 | 54.67 | 90.05 | 52.67 | 59.31 | 62.03 | +9.00 |

Reflective prompt evolution with GEPA outperforms baselines across tasks.

**Image Credit:** https://arxiv.org/pdf/2507.19457

## Slide 69 — Context Optimization Summary

- **Fewshot Optimization:**
  - **Takeaway:** Bootstrapping reasoning/output and searching for useful few shot examples is a strong pattern for prompt optimization.
- **Reflective Optimization:**
  - **Takeaway:** Running the task and reflecting on what to change, then including that into the prompt is a strong pattern. Evolving the prompt based on improvements to the Pareto frontier also helps.

Image on the right: a cartoon still of two yellow hands holding a sheet of paper on which only the word "The" is written, with a very ornate initial "T".

## Slide 70 — Weight Optimization

Section divider. A progress bar along the bottom has five segments: Conditions, Context/Prompt, **Weights** (highlighted red), Agents, Which to Use?

## Slide 71 — Supervised Finetuning

Section divider with the title only.

## Slide 72 — Recall: Cross Entropy Loss

("Recall:" is in red.)

$$L = -\sum_{i=1}^{V} y_i \log\left(p_i\right)$$

Annotations on the formula:

- Red box around $\sum_{i=1}^{V}$: "For every token in the vocabulary"
- Blue box around $y_i$, with an arrow pointing to it: "1 when this is the token in the data" and "0 when this is not the token in the data"
- Green box around $\log(p_i)$: "log probability of that token"

## Slide 73 — Recall: Instruction Finetuning

("Recall:" is in red.)

Figure: a central box **Language model**, with stacks of example inputs on the left joined to it by lines and the matching outputs on the right.

| Part | Input (left) | Output (right) |
|---|---|---|
| Instruction finetuning (blue) | "Please answer the following question. What is the boiling point of Nitrogen?" | "-320.4F" |
| Chain-of-thought finetuning (pink) | "Answer the following question by reasoning step-by-step. The cafeteria had 23 apples. If they used 20 for lunch and bought 6 more, how many apples do they have?" | "The cafeteria had 23 apples originally. They used 20 to make lunch. So they had 23 - 20 = 3. They bought 6 more apples, so they have 3 + 6 = 9." |
| Inference (green), below a dashed line | "Q: Can Geoffrey Hinton have a conversation with George Washington? Give the rationale before answering." | "Geoffrey Hinton is a British-Canadian computer scientist born in 1947. George Washington died in 1799. Thus, they could not have had a conversation together. So the answer is “no”." |

Above the dashed line: *Multi-task instruction finetuning (1.8K tasks)*. Below it: *Inference: generalization to unseen tasks*.

**Image Credit:** https://arxiv.org/pdf/2210.11416

## Slide 74 — SFT For Agents

![Slide 74 — SFT For Agents](../images/09-optimization/slide-74.jpg)

- Rollout teacher on agentic tasks.
- Post-train student models on teacher completed tasks.
- Focus on diversity of tasks and environments.
- Student learns task execution.

Figure on the right: a vertical flow of three boxes joined by red arrows: **Teacher**, arrow labelled "Roll out", **Successful trajectories**, arrow labelled "Fine-tune", **Student**.

## Slide 75 — (OpenThoughts-Agent example trajectory)

Screenshot of a trajectory headed **OpenThoughts-Agent**, with "task_1087" at its top right.

**USER**

> Locate all files (case-insensitive) whose names end with .example.com under the current directory but ignore anything inside the beta subdirectory; capture both stdout and stderr of the command into a provided capture file for inclusion in the generated task.

**AGENT**: I need to capture both stdout and stderr to /output/command_capture.txt.

```
find . -type f -iname '*.example.com' ! -path './beta/*' > /output/command_capture.txt 2>&1
wc -c /output/command_capture.txt
```

**TERMINAL**

```
48 /output/command_capture.txt
```

**AGENT**: I should verify the contents of the capture file to confirm it contains the expected file listings.

```
cat /output/command_capture.txt
```

**TERMINAL**

```
./alpha/one.example.com
./alpha/two.example.com
```

**AGENT**: Both stdout and stderr were captured to /output/command_capture.txt, which contains 48 bytes of content. The capture file exists and contains the expected output.

```
"task_complete": true
```

Text to the right of the screenshot:

Have a teacher model perform the task and then train on the outputs.

Also possible to verify the output of the model somehow and train using rejection sampling.

## Slide 76 — OpenThoughts-Agent [Raoof et al., 2026]

![Slide 76 — OpenThoughts-Agent [Raoof et al., 2026]](../images/09-optimization/slide-76.jpg)

Figure: a pipeline of six icons in a row, joined left to right by small triangular arrowheads: **Source Tasks** (database stack), **Mix Tasks** (two overlapping circles), **Filter Tasks** (funnel), **Generate Rollouts** (terminal window), **Filter Rollouts** (funnel), **Final Recipe** (trophy). Above "Generate Rollouts", **Select Teacher** (mortarboard) points down into it.

Caption in the figure: "Figure 2: **Six-stage SFT data pipeline for OpenThoughts-Agent.** Each stage is ablated independently in Sections 3.1–3.6."

**Stay tuned for the Agent Data lectures!**

**Image Credit:** https://arxiv.org/pdf/2606.24855

## Slide 77 — OpenThoughts-Agent [Raoof et al., 2026]

![Slide 77 — OpenThoughts-Agent [Raoof et al., 2026]](../images/09-optimization/slide-77.jpg)

Figure: three line charts side by side, titled **SWE-Bench Verified (100)**, **Terminal-Bench 2.0** and **All Average**. Each x-axis is **Dataset Size**, on a log-spaced scale with ticks 316, 1K, 3.16K, 10K, 31.6K, 100K. The y-axis is **Accuracy (%)** (labelled on the left panel only), with ranges 0 to 60, 0 to 30 and 0 to 50. The last point of each model series is a square marker.

Legend: **OT-Agent Qwen3-32B** (red, bold), OT-Agent Qwen3-8B (orange), Nemotron-Terminal-Corpus Qwen3-32B (blue), Nemotron-Terminal-Corpus Qwen3-8B (cyan), SERA Qwen3-32B (swe-agent) (purple, solid), SERA Qwen3-32B (terminus-2) (purple, dashed), SERA Qwen3-32B (best harness) (purple, dotted), Base Qwen3-8B (grey dashed horizontal line), Base Qwen3-32B (black dashed horizontal line).

All values are read off the chart and approximate. The SERA series have extra points between 10K and 100K: at about 25K and at about 45K (their last point).

SWE-Bench Verified (100):

- Red, OT-Agent Qwen3-32B: about 16, 19, 30, 35, 48, 56 (316 to 100K).
- Orange, OT-Agent Qwen3-8B: about 3, 5, 15, 24, 26, 39.
- Blue, Nemotron 32B: about 2, 3, 11, 20, 31, 40.
- Cyan, Nemotron 8B: about 2, 7, 5, 9, 25, 34.
- Purple solid, SERA (swe-agent): about 22, 36, 46, 44 (316 to 10K), 49 (about 25K), 53 (31.6K), 52 (about 45K).
- Purple dashed, SERA (terminus-2): about 4, 5, 9, 18 (316 to 10K), 24 (about 25K), 19 (31.6K), 23 (about 45K).
- Base Qwen3-32B about 4; Base Qwen3-8B about 0.5.

Terminal-Bench 2.0:

- Red, OT-Agent Qwen3-32B: about 13, 11, 17, 17, 21, 26.
- Orange, OT-Agent Qwen3-8B: about 3.7, 3.7, 6.5, 8, 8, 11.
- Blue, Nemotron 32B: about 3.5, 9, 12.5, 16, 22.5, 26.
- Cyan, Nemotron 8B: about 3, 6, 5, 5, 11, 9.
- Purple solid, SERA (swe-agent): about 4, 5, 7.5, 6 (316 to 10K), 6.4 (about 25K), 6.4 (31.6K), 7 (about 45K).
- Purple dashed, SERA (terminus-2): about 6, 8, 8.6, 8 (316 to 10K), 9.7 (about 25K), 9.7 (31.6K), 9.4 (about 45K).
- Base Qwen3-32B about 4; Base Qwen3-8B about 2.

All Average:

- Red, OT-Agent Qwen3-32B: about 25, 26, 31, 32, 39, 45.
- Orange, OT-Agent Qwen3-8B: about 13, 15, 21, 25, 25, 28.
- Blue, Nemotron 32B: about 15, 21, 29, 33, 37, 41.
- Cyan, Nemotron 8B: about 15, 22, 19, 22, 28, 31.
- Purple dotted, SERA (best harness): about 20, 23, 25, 27 (316 to 10K), 29 (about 25K), 30 (31.6K), 30 (about 45K).
- Base Qwen3-32B about 16.5; Base Qwen3-8B about 7.

Caption in the figure: "Figure 1: **The OpenThoughts-Agent-SFT dataset leads to SotA performance on Terminal-Bench 2.0 and an 100-subset of SWE-Bench Verified at large dataset scales.** The all-benchmark average is over the seven benchmarks reported in Table 1. Additional notes on SERA below.¹"

**Finetuning on rollouts from a strong teacher helps!**

**Image Credit:** https://arxiv.org/pdf/2606.24855

## Slide 78 — FireAct [Chen et al., 2023]

![Slide 78 — FireAct [Chen et al., 2023]](../images/09-optimization/slide-78.jpg)

Figure in two panels.

**(a) Fine-tuning** (top): **Multi-task Questions** (HotpotQA, StrategyQA, MMLU) **X** **Multi-method Prompts** (CoT, ReAct, Reflexion) feed an **LM** (e.g., GPT-4), which has a two-way arrow to **Tools**. An arrow "generate" leads to **Correct trajectories** (CoT trajs, ReAct trajs, Reflexion trajs); a dashed red box below reads "Incorrect **(removed)**". An arrow "reformat" leads to **ReAct-format trajectories**, which point down to a smaller **LM** (e.g., Llama2); an arrow "fine-tune" leads to **FLM** (finetuned LM), drawn as a star.

**(b) Inference** (bottom): **Test Question** (3+4+5=?) goes to the **FLM**, which has a two-way arrow to **Tools**. Dashed arrows lead into a grey box **Implicit method selection** listing CoT (highlighted), ReAct, Reflexion. An arrow "generate" leads to the output, captioned *CoT in ReAct format for simple questions*:

> **Question**: 3+4+5=?
> **Thought**: 3+4+5=7+5=12. Answer is 12.
> **Action:** Finish[12]
> **Observation:** reward = 1

**Finetune LLama2 on GPT-4 rollouts with various agent reasoning design patterns**
**At inference time allow the model to select how to reason.**

**Image Credit:** https://arxiv.org/pdf/2310.05915

## Slide 79 — FireAct [Chen et al., 2023]

Table 1: Prompting results.

| | Prompt | EM |
|---|---|---|
| GPT-4 | IO | 37.2 |
| GPT-4 | CoT | **45.0** |
| GPT-4 | `ReAct` | 42.0 |
| GPT-3.5 | IO | 22.4 |
| GPT-3.5 | CoT | 28.0 |
| GPT-3.5 | `ReAct` | **31.4** |

Table 2: Prompting vs. fine-tuning, with absolute/relative increases.

| | `ReAct` | `FireAct` | abs./rel. diff |
|---|---|---|---|
| Llama-2-7B | 14.8 | 26.2 | +11.4 / **77%** |
| Llama-2-13B | 21.2 | 34.4 | **+13.1** / 62% |
| CodeLlama-7B | 17.4 | 27.8 | +10.4 / 60% |
| CodeLlama-13B | 20.8 | 29.0 | +8.2 / 39% |
| CodeLlama-34B | 22.2 | 27.8 | +5.6 / 25% |
| GPT-3.5 | **31.4** | **39.2** | +7.8 / 25% |

**Finetuning LLama2-13B on GPT-4 rollouts makes it a better agent than prompted GPT-3.5**

**Image Credit:** https://arxiv.org/pdf/2310.05915

## Slide 80 — Reinforcement Learning

Section divider with the title only.

## Slide 81 — RL For Agents

![Slide 81 — RL For Agents](../images/09-optimization/slide-81.jpg)

- Rollout **student** on agentic tasks.
- Reward the student for successfully completing the task.
- Focus on varying environments and task complexity.
- Verifiability is key.

Figure on the right: a loop of three boxes. **Agent** points down ("Roll out") to **Trajectories**, which points down ("Evaluate") to **Rewards**; a red arrow labelled "Update weights" runs from Rewards back up to Agent.

## Slide 82 — (OpenThoughts-Agent RL environment example)

Screenshot headed **OpenThoughts-Agent** "RL environment", with "task_1087" at its top right.

**TASK**

> Locate all files (case-insensitive) whose names end with .example.com under the current directory but ignore anything inside the beta subdirectory; capture both stdout and stderr of the command into a provided capture file for inclusion in the generated task.

**AGENT**

```
find . -type f -iname '*.example.com' ! -path './beta/*' > /output/command_capture.txt 2>&1
wc -c /output/command_capture.txt
```

**TERMINAL**

```
48 /output/command_capture.txt
```

**AGENT**: I should verify the contents of the capture file to confirm it contains the expected file listings.

```
cat /output/command_capture.txt
```

**TERMINAL**

```
./alpha/one.example.com
./alpha/two.example.com
```

**AGENT**

```
"task_complete": true
```

**VERIFIER** (green box)

```
cmp -s "$EXPECTED" "$OUTPUT"
```

Exact match to reference output. **Terminal reward 1**

Text to the right of the screenshot:

External reward verifies if the task was completed successfully.

Run several times within a group and several groups to a batch.

## Slide 83 — (PPO and GRPO)

![Slide 83 — (PPO and GRPO)](../images/09-optimization/slide-83.jpg)

Figure with two diagrams separated by a dashed line, and a key on the right: cream boxes are **Trained Models**, blue boxes are **Frozen Models**.

**PPO** (top): $q$ → **Policy Model** (trained) → $o$. From $o$, arrows go to **Reference Model** (frozen), **Reward Model** (frozen) and **Value Model** (trained). The Reference Model output, labelled $KL$, and the Reward Model output join at $\oplus$, which gives $r$. The Value Model gives $v$. $r$ and $v$ go into **GAE**, which gives $A$. A long arrow runs from $A$ back to the Policy Model, and another from GAE back to the Value Model.

**GRPO** (bottom): $q$ → **Policy Model** (trained) → a group of outputs $o_1, o_2, \ldots, o_G$, which go to the **Reference Model** and the **Reward Model** (both frozen). The Reward Model gives $r_1, r_2, \ldots, r_G$, which go to **Group Computation**, which gives $A_1, A_2, \ldots, A_G$. An arrow runs from the $A$ group back to the Policy Model, and another, labelled $KL$, from the Reference Model to the Policy Model. There is no value model.

Caption in the figure: "Figure 4 | Demonstration of PPO and our GRPO. GRPO foregoes the value model, instead estimating the baseline from group scores, significantly reducing training resources."

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 84 — (PPO, annotated)

![Slide 84 — (PPO, annotated)](../images/09-optimization/slide-84.jpg)

The PPO half of the diagram on slide 83 (with the Trained/Frozen key), marked up with red boxes and red labels:

- Box around Policy Model and $o$: "Generate an Output"
- Box around Reward Model, with an arrow to it: "One reward for entire output"
- Box around Reference Model and $KL$: "KL per Token"
- Box around $r$: "Per token reward"
- Box around Value Model: "Value per Token"
- Box around $v$: "Per token value"
- Box around GAE, with an arrow to it: "Generalized Advantage Estimate: How useful is this token compared to other possible tokens?"

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 85 — (PPO: four models in memory)

The same PPO diagram, with the earlier labels removed and red boxes around only the four models: **Policy Model**, **Reference Model**, **Reward Model** and **Value Model**.

1. **Four Models** to keep in memory!

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 86 — (PPO: two models to train)

The same PPO diagram as slide 85. The red boxes are now around only the two trained models, **Policy Model** and **Value Model**. A second point has been added.

1. **Four Models** to keep in memory!
2. **Two Models** to train every step!

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 87 — (PPO diagram: several per-token steps)

![Slide 87 — (PPO diagram: several per-token steps)](../images/09-optimization/slide-87.jpg)

The same PPO diagram in full: a box $q$ points to **Policy Model** (yellow), which points to a box $o$. From $o$, curved arrows fan out to **Reference Model** (blue), **Reward Model** (blue) and **Value Model** (yellow). The Reference Model output, labelled $KL$, and the Reward Model output both point into a $\oplus$ sign, which points to a box $r$. The Value Model points to a box $v$. Arrows from $r$ and $v$ point into a box **GAE**, which points to a box $A$. A long curved arrow goes from $A$ back to the Policy Model, and another goes from GAE back to the Value Model. Legend on the right: yellow **Trained Models**, blue **Frozen Models**.

Compared with the previous page, the red hand-drawn boxes have moved. There are now three: one around the Reference Model, $KL$, $\oplus$ and $r$; one around the Value Model and $v$; and one around GAE and $A$. A third numbered point has been added.

1. **Four Models** to keep in memory!

2. **Two Models** to train every step!

3. Several (expensive) **per token steps**!

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 88 — (GRPO diagram, annotated)

![Slide 88 — (GRPO diagram, annotated)](../images/09-optimization/slide-88.jpg)

Figure: the GRPO pipeline. A box $q$ points to **Policy Model** (yellow), which points to a grey column of boxes $o_1$, $o_2$, $\ldots$, $o_G$. An arrow from that column goes to **Reward Model** (blue), with a branch curving up to **Reference Model** (blue). A line labelled $KL$ goes from the top of the Reference Model back to the Policy Model. The Reward Model points to a grey column $r_1$, $r_2$, $\ldots$, $r_G$, which points to a box **Group Computation**, which points to a grey column $A_1$, $A_2$, $\ldots$, $A_G$. A long curved arrow goes from the top of the $A$ column back to the Policy Model. Legend on the right: yellow **Trained Models**, blue **Frozen Models**.

Red hand-drawn outlines and red labels:

- Around the Policy Model and the $o$ column: "Generate a Group of Outputs"
- Around $KL$ and the Reference Model: "Token Level KL"
- Around the Reward Model and the $r$ column: "Per Output Rewards"
- Around Group Computation and the $A$ column: "Group Advantage"

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 89 — (GRPO diagram: three models in memory)

The GRPO diagram of slide 88 without the red labels. Red outlines are now around the Policy Model, the Reference Model and the Reward Model.

1. **Three Models** to keep in memory! Also “Reward Model” doesn’t have to be a model.

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 90 — (GRPO diagram: one model to train)

The same GRPO diagram. The only red outline is now around the Policy Model. A second point has been added.

1. **Three Models** to keep in memory! Also “Reward Model” doesn’t have to be a model.

2. **One Model** to train every step!

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 91 — (GRPO diagram: only KL is per token)

![Slide 91 — (GRPO diagram: only KL is per token)](../images/09-optimization/slide-91.jpg)

The same GRPO diagram. The red outline is now around $KL$ and the Reference Model, with the red label "Token Level KL" above it. A third point has been added.

1. **Three Models** to keep in memory! Also “Reward Model” doesn’t have to be a model.

2. **One Model** to train every step!

3. **Only KL** is per token, everything else is sequence level!

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 92 — (GRPO: Advantage Calculation)

![Slide 92 — (GRPO: Advantage Calculation)](../images/09-optimization/slide-92.jpg)

The same GRPO diagram, now with one red outline enclosing the $r$ column, **Group Computation** and the $A$ column.

**Advantage Calculation**

$$\hat{A}_{i,t} = \frac{R_i - \mathrm{mean}(\lbrace R_1, \ldots, R_G \rbrace)}{\mathrm{std}(\lbrace R_1, \ldots, R_G \rbrace)}$$

**Compute the z-score for each output reward!** (in red)

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 93 — (GRPO objective, annotated)

![Slide 93 — (GRPO objective, annotated)](../images/09-optimization/slide-93.jpg)

The same GRPO diagram without red outlines. Below it, the objective with coloured outlines around its parts and a label in the matching colour for each:

$$\mathcal{J}_{GRPO}(\theta) = \mathbb{E}[q \sim P(Q), \lbrace o_i \rbrace_{i=1}^{G} \sim \pi_{\theta_{old}}(O \vert q)]$$

$$\frac{1}{G} \sum_{i=1}^{G} \frac{1}{\vert o_i \vert} \sum_{t=1}^{\vert o_i \vert} \left\lbrace \min \left[ \frac{\pi_\theta(o_{i,t} \vert q, o_{i,\lt t})}{\pi_{\theta_{old}}(o_{i,t} \vert q, o_{i,\lt t})} \hat{A}_{i,t}, \mathrm{clip}\left( \frac{\pi_\theta(o_{i,t} \vert q, o_{i,\lt t})}{\pi_{\theta_{old}}(o_{i,t} \vert q, o_{i,\lt t})}, 1-\varepsilon, 1+\varepsilon \right) \hat{A}_{i,t} \right] - \beta \mathbb{D}_ {KL}\left[ \pi_\theta \Vert \pi_{ref} \right] \right\rbrace$$

- Red, around the expectation $\mathbb{E}[\ldots]$: "Expectation over a prompt pulled from our dataset, and a group of sampled outputs for that prompt."
- Blue, around $\frac{1}{G}\sum_{i=1}^{G}$: "Avg over group"
- Green, around $\frac{1}{\vert o_i \vert}\sum_{t=1}^{\vert o_i \vert}$: "Avg over tokens in response"
- Purple, around both policy ratios: "How important is this token based on our new policy compared to our old"
- Grey, around $\min$, $\mathrm{clip}$ and $1-\varepsilon, 1+\varepsilon$: "Don’t over update on any one token."
- Orange, around both $\hat{A}_{i,t}$: "Advantage"
- Teal, around $\beta \mathbb{D}_ {KL}[\pi_\theta \Vert \pi_{ref}]$: "Don’t deviate too far from reference"

**Image Credit:** https://arxiv.org/pdf/2402.03300

## Slide 94 — Real World Example

![Slide 94 — Real World Example](../images/09-optimization/slide-94.jpg)

Figure: a flowchart of the DeepSeek R1 training pipeline in three columns, with a colour legend: purple **Models**, grey **Prompts+Responses**, dark blue **Training Algorithms**, pale blue **Prompts**, medium blue **Rewards**, dark grey **Post-Processing**.

Left column, top to bottom:

1. **DeepSeek V3 Base** (model) points down to a block with an **RL** tag, **Reasoning Prompts** and the reward **Accuracy & Format**.
2. That block points to **DeepSeek R1 Zero** (model).
3. An arrow labelled **Sampling** points down to a block of **Reasoning Prompts** with two post-processing tags: **Filter** over **Accuracy & Format** (reward), and **Refine** over **DeepSeek V3+Human** (purple).
4. An arrow leaves the right side of this block and goes up to the **Cold Start Long CoT** data in the middle column.

Middle column:

1. **DeepSeek V3 Base** points to an **SFT** block on **Cold Start Long CoT** (prompts+responses).
2. This points to **DeepSeek R1 Dev-1**.
3. Which points to an **RL** block with **Reasoning Prompts** and **Rule-based Reward & Lang. Consistency**.
4. Which points to **DeepSeek R1 Dev-2**.

Right column:

1. **DeepSeek V3 Base** points to an **SFT** block with two parts, **Non-Reasoning** and **Reasoning** (both prompts+responses). A separate model box **DeepSeek V3** sends an arrow into **Non-Reasoning**, and **DeepSeek R1 Dev-2** sends an arrow into **Reasoning**; the pair of arrows is labelled **Sampling**.
2. The SFT block points to **DeepSeek R1 Dev-3**.
3. Which points to an **RL** block with **Diverse Prompts** and **Rule-based Reward & Preference Reward**.
4. Which points to **DeepSeek R1**.

**Image Credit:** https://arxiv.org/pdf/2501.12948

## Slide 95 — GRPO vs PPO for DeepSeekR1

![Slide 95 — GRPO vs PPO for DeepSeekR1](../images/09-optimization/slide-95.jpg)

Figure: a line chart. The x-axis is **Steps** (ticks 500, 1000, 1500, 2000, 2500), with points every 200 steps from 200 to 2400. The y-axis is **Accuracy**, from 0.42 to 0.56 in steps of 0.02. Three series; values are read off the chart and approximate.

- **PPO (λ=0.95)**, dark navy line with circles: the lowest throughout, rising from about 0.423 (200) to about 0.449 (400), 0.463 (600), 0.478 (1000), 0.491 (1400), 0.489 (1600), 0.502 (2000), 0.498 (2200) and 0.501 (2400).
- **PPO (λ=1.0)**, lighter blue line with squares: from about 0.442 (200) to about 0.465 (400), 0.491 (600), 0.500 (800), 0.512 (1000), 0.516 (1200), 0.528 (1400), 0.536 (1600–1800), 0.535 (2000), 0.546 (2200) and 0.536 (2400).
- **GRPO**, green line with diamonds: the highest, from about 0.442 (200) to about 0.497 (400), 0.512 (600), 0.516 (800), 0.530 (1000–1200), 0.531 (1400), 0.543 (1600), 0.541 (1800), 0.539 (2000), 0.548 (2200) and 0.555 (2400).

Caption: "Figure 4 | Performance of PPO and GRPO on the MATH task."

**Image Credit:** https://arxiv.org/pdf/2501.12948

## Slide 96 — On-Policy Distillation

Section divider with the title only.

## Slide 97 — (Chess coaching analogy)

![Slide 97 — (Chess coaching analogy)](../images/09-optimization/slide-97.jpg)

Screenshot of a chess analysis interface. On the left is a board (files a to h, ranks 1 to 8) with a green arrow from b2 to e2, where a white queen has just arrived; both squares are shaded teal and e2 carries a "!!" badge. On the right is a panel with tabs **Report**, **Analysis**, **Retry** (badge 3), **Details**, **Openings**; checkboxes "Self Analysis" and "Show Lines"; "depth=20"; a verdict "**Qe2 is brilliant**" with the line "26...Nf7 27.Bxf7+ Kxf7 28.Kg2 f4 29.exf4 gx···" and the evaluation "0.00"; the full move list of the game, with 26. Qe2 highlighted; "*Game may have continued...*" followed by "(52. Qxf2 Kg8 53. d8=Q+ Kh7 54. Qf7+ Kh6 55. Qh4#)"; and playback buttons.

It’s handy to get chess coaching on a game you actually played rather than a game you just observed.

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 98 — SFT vs RL vs On Policy Distillation

![Slide 98 — SFT vs RL vs On Policy Distillation](../images/09-optimization/slide-98.jpg)

Figure: a *prompt* box, "What is $5 + (2 \times 3)$?", above three rows of tokens, one token per small box. In the first and third rows a redder box goes with a lower percentage printed under the token.

**SFT**, *teacher trajectory*, bracketed underneath as "student's conditional per-token probability":

| Token | 2 | × | 3 | equals | 6 | , | add | 5 | to | get | 11 | . |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Probability | 20% | 80% | 95% | 40% | 99% | 99% | 30% | 70% | 40% | 50% | 95% | 95% |

**RL**, *student trajectory*: the tokens "5 + 2 is 7 , and 7 × 3 is 21 ." in white boxes, all inside one solid red block labelled **reward: 0**. There are no per-token percentages.

**On Policy Distillation**, *student trajectory*, bracketed underneath as "teacher’s conditional per-token probability":

| Token | 5 | + | 2 | is | 7 | , | and | 7 | × | 3 | is | 21 | . |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Probability | 40% | 80% | 5% | 15% | 99% | 99% | 40% | 80% | 90% | 99% | 70% | 99% | 99% |

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 99 — SFT vs RL vs On Policy Distillation

| Method | Sampling | Reward signal |
|---|---|---|
| Supervised finetuning | off-policy | dense |
| Reinforcement learning | on-policy | sparse |
| On-policy distillation | on-policy | dense |

The methods are marked with small squares: dark blue (Supervised finetuning), light blue (Reinforcement learning), green (On-policy distillation). Pale green shading marks "dense" for supervised finetuning, "on-policy" for reinforcement learning, and both "on-policy" and "dense" for on-policy distillation.

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 100 — On Policy Distillation Loss

![Slide 100 — On Policy Distillation Loss](../images/09-optimization/slide-100.jpg)

$$\mathrm{KL}\Big(\pi_\theta \Vert \pi_{\mathrm{teacher}}\Big) = \mathbb{E}_ {x \sim \pi_\theta}\Big[\log \pi_\theta(x_{t+1} \vert x_{1..t}) - \log \pi_{\mathrm{teacher}}(x_{t+1} \vert x_{1..t})\Big]$$

- Red outline around $\mathbb{E}_ {x \sim \pi_\theta}$: "Expectation over response sampled from policy"
- Blue outline around the difference of logs: "Student logprobs minus teacher logprobs for each token"

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 101 — On Policy Distillation Example

![Slide 101 — On Policy Distillation Example](../images/09-optimization/slide-101.jpg)

Screenshot of a question and part of a model response, with individual tokens shaded in red of varying intensity (many are unshaded or very faint). No legend for the shading is shown.

> Choose the most realistic answer. Beth places four whole ice cubes in a frying pan at the start of the first minute, then five at the start of the second minute and some more at the start of the third minute, but none in the fourth minute. If the average number of ice cubes per minute placed in the pan while it was frying a crispy egg was five, how many whole ice cubes can be found in the pan at the end of the third minute?
>
> A. 30    B. 0    C. 20    D. 10    E. 11    F. 5
>
> *(Start of assistant response truncated)*
>
> \#\#\# Step 3: Total ice cubes in the pan \*\***at the end of the third minute**\*\*
>
> This means all ice cubes placed \*\***by the end of minute 3**\*\* — that is, minute 1, 2, and 3.
>
> So:
>
> 4 (min 1) + 5 (min 2) + 11 (min 3) = \*\***20**\*\*
>
> Note: The ice cubes are not removed during the process — the pan is "frying a crispy egg", but we are only counting how many were added. It seems the ice cubes stay in the pan after being added.
>
> Based on the context, we assume that ice cubes are not melted or removed during the frying process — otherwise, we would have to account for melting, which is not mentioned.
>
> Therefore, the total number of ice cubes \*\***in the pan at the end of the third minute**\*\* is:
>
> 4 + 5 + 11 = \*\***20**\*\*
>
> \#\#\# Final Answer:
>
> \*\*C. 20\*\*
>
> \*\*Correct answer: C. 20\*\*<\|im_end\|>

Among the most strongly shaded tokens are "the" in the Step 3 heading, "all ice" and "by the", "Note:", "removed", "how", "added.", "seems", "cubes", "melted or", and "answer" in the last line.

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 102 — Real Model Example

![Slide 102 — Real Model Example](../images/09-optimization/slide-102.jpg)

Figure: a flowchart in two bands separated by a dashed line.

Upper band, **Flagship Models** (pale orange): **Base Models** → **Stage 1** Long-CoT Cold Start → **Stage 2** Reasoning RL → (down and left) **Stage 3** Thinking Mode Fusion → **Stage 4** General RL → a red-outlined box **Qwen3-235B-A22B, Qwen3-32B**.

Lower band, **Lightweight Models** (pale blue): **Base Models** → **Strong-to-Weak Distillation** → a red-outlined box **Qwen3-30B-A3B, 14B/8B/4B/1.7B/0.6B**. An arrow also runs from the flagship output box down into Strong-to-Weak Distillation.

Caption: "Figure 1: Post-training pipeline of the Qwen3 series models."

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 103 — On Policy Distillation Results

| Method | AIME’24 | GPQA-Diamond | GPU Hours |
|---|---|---|---|
| Off-policy distillation | 55.0% | 55.6% | Unreported |
| + Reinforcement learning | 67.6% | 61.3% | 17,920 |
| + On-policy distillation | 74.4% | 63.3% | 1,800 |

The rows are marked with dark blue, light blue and green squares respectively.

**Figure 8:** From Qwen3 Technical Report, Table 21. ("Qwen3 Technical Report" is underlined as a link.)

On-policy distillation was more efficient and produced better models than RL.

**Image Credit:** https://thinkingmachines.ai/blog/on-policy-distillation/

## Slide 104 — Weight Optimization Summary

| Method | Trajectory source | Learning signal | Training objective |
|---|---|---|---|
| Supervised fine-tuning | Collected demonstrations | Reference tokens and actions | Maximize the likelihood of demonstrated behavior |
| Reinforcement learning | Student-generated trajectories | Task rewards | Maximize expected reward |
| On-policy distillation | Student-generated trajectories | Teacher token probabilities at student-generated prefixes | Minimize divergence from the teacher on student-generated trajectories |

## Slide 105 — Optimization with Agents

Section divider. A progress bar along the bottom has five segments: Conditions, Context/Prompt, Weights, **Agents** (highlighted red), Which to Use? (the others black).

## Slide 106 — Self Improvement

Section divider with the title only.

## Slide 107 — Darwin Gödel Machine [Zhang et al., 2026]

![Slide 107 — Darwin Gödel Machine [Zhang et al., 2026]](../images/09-optimization/slide-107.jpg)

Figure: a loop. On the left a grey panel **Archive** holds a tree of coding agents: grey circles, a red circle **parent** (labelled "Coding agent") and a yellow circle **child** (labelled "New coding agent") joined to the parent by a dashed line. A thick black arrow labelled **select** goes from the parent to a green box **Self-modify** (wrench icon), continues round to a blue box **Evaluate on benchmark** (magnifying-glass icon), and returns, labelled **add**, to the child.

Two grey call-outs on the right expand the boxes:

- From Self-modify: "Coding agent’s own repo + Self-improve instruction" → **Coding agent** (circle) → "Code Diff: Feature to improve itself". A dashed arrow runs from this diff down to the New coding agent in the second call-out.
- From Evaluate on benchmark: "Task repo (e.g., GitHub repo) + Task instruction (e.g., GitHub issue)" → **New coding agent** (dashed circle) → "Code Diff: Solve task".

Select parents to self-modify proportionally to performance and inversely proportional to the number of children.

**Image Credit:** https://arxiv.org/pdf/2505.22954

## Slide 108 — Darwin Gödel Machine [Zhang et al., 2026]

![Slide 108 — Darwin Gödel Machine [Zhang et al., 2026]](../images/09-optimization/slide-108.jpg)

Two figures side by side.

**DGM Archive Tree** (left): numbered nodes 0 to 80 in a tree rooted at node 0. Each node's fill shows its **SWE-bench Score** on a colour bar from 0 (dark navy) through green to 0.5 (yellow). The ring colour legend is: red "10 tasks (no basic functionality)"; amber "60 tasks"; green "200 tasks (score ≥ 0.4 and top two of archive then)"; a star marks the "Final best agent". A thick black path runs 0 → 4 → 20 → 24 → 47 → 56 → 64, where node 64 is the star. The nodes with green rings, besides the star, are 24, 32, 38, 44, 47, 48 and 50.

**DGM Progress** (right): line chart with x-axis **Iterations** (0 to 80, ticks every 10) and y-axis **SWE-bench Score** (ticks 0.20 to 0.50 in steps of 0.05). Three series; values approximate.

- **Average of Archive** (cyan): starts at about 0.20, about 0.217 at iteration 2, about 0.20 from roughly 8 to 20, then rises gradually to about 0.23 (40), 0.25 (60) and 0.27 at the end (about 82).
- **Best Agent** (blue), a step line: 0.20, then 0.25 (iterations 2–21), 0.28 (22–23), 0.41 (24–46), 0.43 (47–63) and 0.50 (64 to about 82).
- **Lineage to Final Best Agent** (dark navy, large dots): (0, 0.20), (4, 0.17), (20, 0.22), (24, 0.41), (47, 0.43), (56, 0.40), (64, 0.50).

Grey call-outs name the change at each lineage point:

- Iteration 4: "Non-empty patch validation and retry"
- Iteration 20: "More granular file viewing via lines"
- Iteration 24: "More granular file editing via string replacement"
- Iteration 47: "Auto-summarize on context limit"
- Iteration 56: "Multiple patch generations and ranking"
- Iteration 64: "History-aware patch generations and ranking"

**Image Credit:** https://arxiv.org/pdf/2505.22954

## Slide 109 — Darwin Gödel Machine [Zhang et al., 2026]

![Slide 109 — Darwin Gödel Machine [Zhang et al., 2026]](../images/09-optimization/slide-109.jpg)

Two step charts, each with x-axis **Iterations** from 0 to 80. Values are approximate.

Left, y-axis **SWE-bench Score of Best Agent** (0.20 to 0.50):

- **Checked Open-sourced SoTA** (red dashed horizontal line): about 0.51.
- **DGM w/o Open-ended exploration** (amber): 0.20 until iteration 36, 0.22 at 37, then 0.23 from 38 to 80.
- **DGM w/o Self-improve** (green): 0.20, then 0.28 from iteration 2 to about 23, then 0.39 from 24 to 80.
- **DGM** (blue): 0.20, then 0.25 (2–21), 0.28 (22–23), 0.41 (24–46), 0.43 (47–63) and 0.50 (64–80).

Right, y-axis **Polyglot Score of Best Agent** (ticks 0.15 to 0.35). The legend on this panel names only the baseline; the three lines use the same colours as on the left.

- **Representative Agent Baseline (Aider)** (purple dashed horizontal line): about 0.164.
- Amber: 0.14 until iteration 50, then 0.18 from 51 to 80.
- Green: 0.14, 0.16 (3), 0.18 (4–7), 0.24 (8–19), 0.26 (20–75), 0.28 (76–80).
- Blue: 0.14 until iteration 13, 0.16 (14), 0.28 (15), 0.34 (16–34), 0.36 (35–63), 0.38 (64–80).

Both the self-improvement (parent modifies itself rather than meta-agent) AND the exploration (returning to prior parents instead of always building on latest) were critical.

**Image Credit:** https://arxiv.org/pdf/2505.22954

## Slide 110 — Meta-Harness

![Slide 110 — Meta-Harness](../images/09-optimization/slide-110.jpg)

Figure: a three-step loop.

- On the left, **Filesystem w/ All Experience**: a root folder "/" with subfolders "1", "2", "…" and one more.
- Step ① **Propose Harness Code**: an arrow from the filesystem to a square frame labelled **Harness**. Above the arrow an orange pixel-art creature has a thought bubble "Maximize" with a score-gauge icon.
- Step ② **Evaluate**: **Harness+LLM** (the frame now containing a neural network with a snowflake) is applied to **Tasks** (a database icon), with an arrow down into a folder holding **Proposed Code**, **Reasoning Traces** and **Eval Score**.
- Step ③ **Store *all* Logs to Filesystem**: an arrow from that folder back to the newest subfolder on the left.

Allow a meta agent to see ALL prior experience and decide what to edit next.

**Image Credit:** https://arxiv.org/pdf/2603.28052

## Slide 111 — Meta-Harness

![Slide 111 — Meta-Harness](../images/09-optimization/slide-111.jpg)

Two charts side by side.

**Harness Optimizer Search Progress**: line chart with x-axis **Harness Evaluations** (ticks 0 to 40) and y-axis **Best Performance (%)** (ticks 30 to 55). All three curves start at about 33. Values approximate.

- **Meta-Harness** (thick coral line): about 39 at evaluations 1–3, 42.5 at 4, 49.5 at 5–6, 51.5 at 7, 55 from 8 to 25, then about 56.7 from 26 to about 39.
- **TTT-Discover** (teal): about 41.5 from 1 to 19, then about 45.5 from 20 to 40.
- **OpenEvolve** (dark blue): about 40 from 2 to 17, 40.5 from 18 to 21, 42 from 22 to 38, then about 43.3 at 39–40.

Dashed horizontal reference lines: **ACE** at about 41, **Few-shot** at about 36, **Zero-shot** at about 33.

**TerminalBench-2 Harness Performance**: bar chart, y-axis **Pass Rate (%)** (ticks 20 to 40, axis starting at 20). Legend: **Human-written** (dark blue), **Model-optimized (ours)** (coral).

| Harness | Pass Rate (%) | Type |
|---|---|---|
| Meta-Harness (ours) | 37.6 | Model-optimized |
| Goose | 35.5 | Human-written |
| Terminus-KIRA | 33.7 | Human-written |
| Mini-SWE-Agent | 29.8 | Human-written |
| Terminus-2 | 28.3 | Human-written |
| Claude Code | 27.5 | Human-written |

Over time the meta-agent can use the context to build better and better harnesses for agents to solve domain-targeted problems.

**Image Credit:** https://arxiv.org/pdf/2603.28052

## Slide 112 — Auto Research (Optimize Anything)

Section divider with the title only.

## Slide 113 — Auto-Research

![Slide 113 — Auto-Research](../images/09-optimization/slide-113.jpg)

Figure: a hand-drawn flowchart. **read context** → **propose change** → **commit and train** → **metrics improved?**. From there, "yes" leads to a green box **accept (keep change)** and "no" to a red box **revert (git reset)**. Both point to **log to results.tsv**, from which a long arrow labelled **repeat** returns to **read context**. The forward arrows are red; the repeat arrow is black.

Give agent access to repository. Let it brainstorm, write a change. Run experiments to see if the change was positive. If metrics improve, build upon it, otherwise reset. Log the findings.

**Image Credit:** https://www.cerebras.ai/blog/how-to-stop-your-autoresearch-loop-from-cheating

## Slide 114 — Auto-Research Prompt

Screenshot of a boxed document excerpt, followed below the box by "…".

> **The experiment loop**
>
> The experiment runs on a dedicated branch (e.g. `autoresearch/mar5` or `autoresearch/mar5-gpu0`).
>
> LOOP FOREVER:
>
> 1. Look at the git state: the current branch/commit we're on
> 2. Tune `train.py` with an experimental idea by directly hacking the code.
> 3. git commit
> 4. Run the experiment: `uv run train.py > run.log 2>&1` (redirect everything — do NOT use tee or let output flood your context)
> 5. Read out the results: `grep "^val_bpb:\|^peak_vram_mb:" run.log`
> 6. If the grep output is empty, the run crashed. Run `tail -n 50 run.log` to read the Python stack trace and attempt a fix. If you can't get things to work after more than a few attempts, give up.
> 7. Record the results in the tsv (NOTE: do not commit the results.tsv file, leave it untracked by git)
> 8. If val_bpb improved (lower), you "advance" the branch, keeping the git commit
> 9. If val_bpb is equal or worse, you git reset back to where you started
>
> The idea is that you are a completely autonomous researcher trying things out. If they work, keep. If they don't, discard. And you're advancing the branch so that you can iterate. If you feel like you're getting stuck in some way, you can rewind but you should probably do this very very sparingly (if ever).

**Image Credit:** https://github.com/karpathy/autoresearch

## Slide 115 — Auto-Research

![Slide 115 — Auto-Research](../images/09-optimization/slide-115.jpg)

Chart titled **Autoresearch Progress: 83 Experiments, 15 Kept Improvements**. x-axis **Experiment #** (ticks 0, 20, 40, 60, 80); y-axis **Validation BPB (lower is better)** (ticks 0.975 to 1.000 in steps of 0.005). Legend: **Discarded** (small grey dots), **Kept** (green dots), **Running best** (green step line). The grey dots are scattered mostly above the running best line. The kept points, each with its label, are below (values approximate):

| Experiment # (about) | Validation BPB (about) | Label |
|---|---|---|
| 0 | 0.9979 | baseline |
| 2 | 0.9907 | halve total batch 524K→262K (more steps) |
| 6 | 0.9896 | warmdown 0.5→0.7 (more cooldown helps) |
| 8 | 0.9874 | add 5% warmup |
| 14 | 0.9845 | depth 9 aspect_ratio 57 (same dim 512 + ex... |
| 23 | 0.9839 | x0_lambda init 0.1→0.05 |
| 28 | 0.9833 | unembedding LR 0.004→0.008 |
| 32 | 0.9821 | SSSSL window pattern (more sliding window) |
| 38 | 0.9799 | short window 1/4 context instead of 1/2 |
| 39 | 0.9796 | short window 1/8 context (256 tokens) |
| 43 | 0.9789 | embedding LR 0.6→0.8 |
| 64 | 0.9783 | RoPE base frequency 10000→50000 |
| 65 | 0.9780 | RoPE base frequency 50000→100000 |
| 67 | 0.9777 | RoPE base frequency 100000→200000 |
| 74 | 0.9773 | random seed 42→137 |

**Image Credit:** https://github.com/karpathy/autoresearch

## Slide 116 — Optimization with Agents Summary

- Agents are relatively capable optimizers.
- Set them up in an environment where they can log results, ideate, and execute, and they are pretty good at optimizing anything that runs on software.
- The metric/evals becomes the most critical part to control.

Illustration on the right: an orange pixel-art creature with four legs, two side stubs and eyes drawn as ">" and "<", with a white sticker-like border.

## Slide 117 — Which Strategy to Use

Section divider. The five-segment progress bar has **Which to Use?** highlighted red; Conditions, Context/Prompt, Weights and Agents are black.

## Slide 118 — BetterTogether [Soylu et al., 2024]

On the left, an algorithm box:

**Algorithm 1** BetterTogether: Optimizing LM programs by alternating prompt and weight optimization steps, instantiated in Algorithm 2

**Input: Program** $\Phi_{\langle\Theta,\Pi\rangle} = \Phi_\Theta \odot \Phi_\Pi$, with module weights $\Theta = [\theta_1, \ldots, \theta_{\vert\Phi\vert}]$ and module prompts $\Pi = [\pi_1, \ldots, \pi_{\vert\Phi\vert}]$

**Training Set** $X$ and **Metric** $\mu$

1. **function** BetterTogether($\Phi_{\langle\Theta,\Pi\rangle}$, $X$, $\mu$)
2. &emsp; $\Pi' \leftarrow$ OptimizePrompts($\Phi_{\langle\Theta,\Pi\rangle}$, $X$, $\mu$)
3. &emsp; $\Theta' \leftarrow$ FinetuneWeights($\Phi_{\langle\Theta,\Pi'\rangle}$, $X$, $\mu$)
4. &emsp; $\Pi'' \leftarrow$ OptimizePrompts($\Phi_{\langle\Theta',\Pi\rangle}$, $X$, $\mu$)
5. &emsp; **return** $\Phi_{\langle\Theta',\Pi''\rangle}$
6. **end function**

On the right, a results table. Bold is as printed.

| Strategy | mistral-7b-instruct-v0.2 HotPotQA | mistral-7b-instruct-v0.2 GSM8K | mistral-7b-instruct-v0.2 Iris | llama-2-7b-chat HotPotQA | llama-2-7b-chat GSM8K | llama-2-7b-chat Iris | llama-3-8b-instruct HotPotQA | llama-3-8b-instruct GSM8K | llama-3-8b-instruct Iris |
|---|---|---|---|---|---|---|---|---|---|
| *Baseline Strategies* | | | | | | | | | |
| Vanilla Zero-shot | 17.2 | 40.3 | 26.0 | 13.2 | 24.0 | 0.0 | 31.6 | 72.7 | 48.0 |
| Prompt Optimization ($\Pi$) | 33.8 | 46.4 | 57.3 | 33.3 | 26.0 | 56.7 | **46.9** | 77.9 | 79.3 |
| Weight Optimization ($\Theta$) | 22.9 | 40.7 | 29.3 | 12.2 | 24.0 | – | 34.8 | 75.1 | 37.3 |
| $\Pi \to \Pi$ | 33.8 | 47.7 | 59.3 | 32.6 | 24.7 | 64.0 | 46.5 | 77.6 | **82.0** |
| $\Theta \to \Theta$ | 24.0 | 42.8 | 38.0 | 13.0 | 24.1 | – | 34.4 | 44.1 | 39.3 |
| *BetterTogether Strategies* | | | | | | | | | |
| $\Pi \to \Theta$ | 36.3 | 47.3 | 30.7 | 32.7 | **27.3** | 26.7 | 42.8 | 77.6 | 44.0 |
| $\Theta \to \Pi$ | 33.0 | **48.3** | **66.7** | 34.2 | 26.6 | – | 43.6 | **78.9** | 78.7 |
| $\Pi \to \Theta \to \Pi$ | **37.6** | 46.8 | 52.7 | **34.8** | 26.3 | **65.3** | 46.7 | 77.0 | 79.3 |

**Sometimes it is best to optimize the prompts, then the weights, then the prompts again.**

**Image Credit:** https://aclanthology.org/2024.emnlp-main.597.pdf

## Slide 119 — GEPA [Agrawal et al., 2026]

![Slide 119 — GEPA [Agrawal et al., 2026]](../images/09-optimization/slide-119.jpg)

Two charts, captioned "(a) HotpotQA, Qwen3 8B" and "(b) IFBench, Qwen3 8B". In both the x-axis is **Number of Rollouts** (0 to 25000) and the legend **Optimization Method** lists **Baseline** (grey), **MIPROv2** (green), **GRPO** (orange) and **GEPA** (blue), with circles for **Validation Performance** and stars for **Test-set Performance**. Values are approximate.

(a) HotpotQA, y-axis **Score** (42.5 to 62.5):

- **Baseline** (grey): only a test-set star, about 42.3 at 0 rollouts.
- **MIPROv2** (green): validation from about 46.5 to 56.3 (about 500 rollouts), then 57.7 from about 1000 to 6600; test star about 55.3 near 1000.
- **GRPO** (orange): validation from about 46.7, rising in steps to 48.3, 49.3, 50.0 and then 52.3 from about 10500 to 24000; test star about 43.3 at 24000.
- **GEPA** (blue): validation from about 46.3 to 57.3 (about 400), 59 (about 1700) and 60 (about 6500–6800); test star about 62.3 near 6400.

(b) IFBench, with two y-axes: **Score** on the left (ticks 60 to 80) and **Testset Score** on the right (ticks 36.0 to 38.5). The lines below are read on the left axis; the stars are given here on the right axis.

- **Baseline** (grey): only a test-set star, about 36.9 at 0 rollouts.
- **MIPROv2** (green): validation from about 57 to 74.3 (about 500), 75 (about 2400–2900) and 82.7 (about 3300); test star about 36.2 near 3300.
- **GRPO** (orange): validation from about 57, rising slowly in steps through about 60 (3000–9000) to about 63.5 (22000–24000); test star about 35.9 at 24000.
- **GEPA** (blue): validation from about 56.5 to 67.3 (about 350), then 79.4 from about 700 to 3600; test star about 38.6 near 700.

**Prompt optimization is much more sample-efficient than RL.**

**Image Credit:** https://arxiv.org/pdf/2507.19457

## Slide 120 — OpenThoughts-Agent [Raoof et al., 2026]

Three line charts, each with x-axis **Dataset Size** (316, 1K, 3.16K, 10K, 31.6K, 100K) and y-axis **Accuracy (%)**: **SWE-Bench Verified (100)** (0 to 60), **Terminal-Bench 2.0** (0 to 30) and **All Average** (0 to 50). The last point of each curve is a square.

Shared legend: **OT-Agent Qwen3-32B** (bold red), **OT-Agent Qwen3-8B** (orange), **Nemotron-Terminal-Corpus Qwen3-32B** (blue), **Nemotron-Terminal-Corpus Qwen3-8B** (cyan), **SERA Qwen3-32B (swe-agent)** (solid purple), **SERA Qwen3-32B (terminus-2)** (dashed purple), **SERA Qwen3-32B (best harness)** (dotted purple), **Base Qwen3-8B** (grey dashed horizontal line), **Base Qwen3-32B** (black dashed horizontal line). The SERA curves end at about 50K. All values are approximate.

SWE-Bench Verified (100):

- OT-Agent Qwen3-32B: 16, 19, 30, 35, 48, 56 (316 to 100K).
- OT-Agent Qwen3-8B: 3, 5, 15, 24, 26, 39.
- Nemotron Qwen3-32B: 2, 3, 11, 20, 31, 40.
- Nemotron Qwen3-8B: 2, 7, 5, 9, 25, 34.
- SERA (swe-agent): 22, 36, 46, 44, then 49 (about 25K), 53 (31.6K), 52 (about 50K).
- SERA (terminus-2): 4, 5, 9, 18, then 24 (about 25K), 19 (31.6K), 23 (about 50K).
- Base lines: Qwen3-32B about 3.7, Qwen3-8B about 0.7.

Terminal-Bench 2.0:

- OT-Agent Qwen3-32B: 13, 11, 17, 17, 21, 26.
- OT-Agent Qwen3-8B: 3.7, 3.7, 6.4, 7.9, 7.9, 11.
- Nemotron Qwen3-32B: 3.5, 9, 12.4, 15.7, 22.5, 26.
- Nemotron Qwen3-8B: 3, 6, 5.2, 5.2, 11, 9.
- SERA (swe-agent): 4, 5.2, 7.5, 6, then 6.4 (about 25K), 6.4 (31.6K), 7 (about 50K).
- SERA (terminus-2): 6, 8, 8.6, 8.2, then 9.7 (about 25K), 9.7 (31.6K), 9.4 (about 50K).
- Base lines: Qwen3-32B about 4.1, Qwen3-8B about 2.2.

All Average:

- OT-Agent Qwen3-32B: 25, 26.5, 31.5, 32, 39.5, 45.
- OT-Agent Qwen3-8B: 13, 15, 21, 24.5, 25, 27.5.
- Nemotron Qwen3-32B: 15, 21, 29, 32.5, 37, 41.
- Nemotron Qwen3-8B: 15, 21.5, 19, 22, 28, 31.
- SERA (best harness): 20, 23, 25.5, 27, then 29 (about 25K), 30 (31.6K), 30 (about 50K).
- Base lines: Qwen3-32B about 16.5, Qwen3-8B about 7.

**Weight optimization is more data hungry, but can effectively grow with thousands and thousands of examples.**

**Image Credit:** https://arxiv.org/pdf/2606.24855

## Slide 121 — Reasons to use context optimization

- **Optimization for API Access models.** Some strong models do not provide fine-tuning access.
- **Need to rerun optimization frequently and quickly.** Context optimization runs faster and on simpler infrastructure than weight.
- **Environment interactions are expensive.** Context optimization is more sample efficient.

Picture on the right: a cartoon still of two yellow hands holding a sheet of paper on which only the word "The" is written, with an ornate decorated capital T.

## Slide 122 — Reasons to use weight optimization

- **Context Optimization fails.** Especially for small models sometimes instruction following skills are minimal.
- **You have a capable teacher and want a cheaper model**. Distilling directly into a student model is often effective.
- **The context is getting too long**. Context optimization adds more complexity to the prompt. Sometimes it is useful to use weight optimization to avoid context-bloat from prompt optimization.

Picture on the right: a cartoon still of a yellow sponge character in brown trousers, mouth wide open, straining to hold up a bar with a pink toy rabbit and a blue toy bear hanging on its ends, standing on a blue mat. A banner behind reads "I ♥ PAIN".

## Slide 123 — Summary

Section divider. A five-segment progress bar along the bottom reads **SAS vs MAS**, **Orchestration**, **Communication**, **Coordination**, **Failure Modes**, all black with none highlighted.

## Slide 124 — Summary

A list, each item with a red checked box:

- Conditions for Optimization
- Context Optimization
- Weight Optimization
- Optimization with Agents
- Which Strategy to Use

## Slide 125 — (Guest Lecture next Monday)

A black banner reading "TERMINAL–BENCH" in white monospace capitals.

Guest Lecture next **Monday**!

("Monday" is in bold dark red.)
