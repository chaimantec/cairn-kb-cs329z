---
title: Lecture 13 — LLM-as-judge and evaluation infrastructure (slide deck)
lecture: 13
slides: 88
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture15.pdf
note: The deck prints no slide numbers. Slide N here is page N of the PDF. The site calls the file lecture15.pdf because it counts guest sessions and the fireside chat.
figure_audit: 61 figure- and table-heavy slides (4-8, 13-15, 17, 18, 20, 21, 23, 27-35, 38-52, 56-61, 63-66, 71-81, 85-87) were checked by independent readers at 1600 px, with close-ups of the dense charts, tables and diagrams. They found no difference. Values read off charts are approximate.
images: 38 slides have a rendered image, embedded under their heading. The other 50 are titles, dividers, plain text, a repeat of slide 5's diagram, and tables, formulas, prompts, code and quoted passages already transcribed exactly.
---

# Lecture 13 — LLM-as-judge and evaluation infrastructure: slide-by-slide

Text and figures of every slide in [`lecture15.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf), transcribed from the deck. The deck prints no slide numbers, so slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Many slides share a title; the subject was added to the heading here.

**Printed slips that change the meaning.** Slides 72–74 are about "Large Language Models are not Fair Evaluators", but their "Method" and "Findings" lines are left over from the slides on Agent-as-a-Judge (65 and 66). Read the figures and tables, not those lines. Slide 86 defines pass^k but prints "pass@k". On slide 82 the explanations sit under the wrong bullets: the line on "Position, length, self-preference" is about biases in general, and the citations belong to order and length. Slide 40's loss is printed without a minus sign. On slide 61 the left example is marked "FAILURE" although its text and caption call the task successful.

**Smaller slips.** Slide 4 has "Describe what must done". Slide 28's prompt asks for "a scale of 1 to 10, where 1 is the lowest and 5 is the highest", and the slide speaks of factual consistency while its figure rates coherence. Slide 32 counts 22 aspects; slide 31's table lists 21. On slide 35 two of curie's percentages are printed as 0.65 and 0.64. Slide 55 has "Phas 2".

**Companion pages:** [wiki page](../../wiki/13-llm-as-judge.md) · [transcript](../transcripts/13-llm-as-judge.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–2 | Title, roadmap |
| 3–11 | Motivation: verification, miscalibrated graders, repeated trials |
| 12–23 | Grader types: code, human, language model; combining them |
| 24–25 | Language models as judges: three phases |
| 26–35 | Phase 1, NLP metrics: G-Eval, GPTScore, Can LLMs Replace Human Evaluation? |
| 36–53 | Phase 2, human preferences: learning to summarize, InstructGPT, MT-Bench and Chatbot Arena, Prometheus, rubrics |
| 54–68 | Phase 3, human actions: WebVoyager, Autonomous Evaluation of Digital Agents, Agent-as-a-Judge |
| 69–82 | Biases and validating a judge: order (LLMs Are Not Fair Evaluators), length (Length-Controlled AlpacaEval), AutoMetrics |
| 83–88 | Handling nondeterminism: pass@k, pass^k, which one to use |

---

## Slide 1 — Title: LLM-as-Judge & Evaluation Infrastructure

CS 329Z: Engineering AI Agents

LLM-as-Judge & Evaluation Infrastructure

Diyi Yang, Michael Ryan, John Yang

## Slide 2 — Roadmap: LLM-as-Judge & Evaluation Infrastructure

LLM-as-Judge & Evaluation Infrastructure

- Motivation [7 min]
- Grader Types [13 min]
- LM-as-a-Judge [35 min]
- Biases + Validate Judgment [20 min]
- Handle Nondeterminism [5 min]

In a box:

**tl;dr**: Last lecture we discussed the high level concepts and best practices around agent benchmarks. This lecture we’ll zoom in on the nitty gritty of verification: general approaches, their mechanics, and how to ensure reliability + objectivity.

## Slide 3 — Section divider: Motivation

Section divider with the words "Motivation".

## Slide 4 — Motivation: the three components of a benchmark's task formulation

Recall from last lecture, the 3 components of a benchmark’s **task formulation**

A flow diagram read from left to right, with arrows Problem Statement → Agent, Environment → Submission, and Submission → Verification. Between Agent and Environment are two curved arrows forming a loop, the upper one pointing from the agent to the environment and the lower one pointing back, labeled "ReAct!".

- "Problem Statement", a pink box, with the caption "Describe what must done...". The box reads: "I’m running this command:" then `ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4`, then "I’d expect the output video should be 1280×720, but it’s way too big (1920x1080).", then "Can you check it out? Maybe look in `parse_args.py`?"
- "Agent", a robot icon, with the caption "The agent reads it".
- "Environment", a blue box listing "Terminal", "Browser", "Simulator" and "Real World", with the caption "And works on it (Issues actions, Receives observations)".
- "Submission", a code symbol in a circle.
- "Verification", a green box listing "Unit/E2E Tests", "Rubrics" and "Preference". Two arrows lead down from it to "✓ Pass" (green) and "✕ Fail" (red). The caption is "Then the agent’s work is graded".

## Slide 5 — Motivation: the verification component highlighted

![Slide 5 — Motivation: the verification component highlighted](../images/13-llm-as-judge/slide-5.jpg)

Recall from last lecture, the 3 components of a benchmark’s **task formulation**

The same diagram as on slide 4, with a dark green rectangle drawn around the "Verification" column (the box, the Pass and Fail arrows and its caption).

## Slide 6 — Motivation: verification by unit tests and code checks

What different kinds of verification techniques are there? One popular technique is to encode expected behavior as deterministic checks in the form of **unit tests**.

Three columns, each with a task, a benchmark, a check written in white code font on a black bar, and a green box reading "Check w/ code":

| Task | Benchmark | Check | Green box |
| --- | --- | --- | --- |
| Find a Fact | BrowseComp | `answer == gold` | Check w/ code |
| Fix a Bug | SWE-bench | `pytest all pass` | Check w/ code |
| Place an Order | Tau-bench | `order in orders.db?` | Check w/ code |

In a box below: "But is checking with code all we need?"

## Slide 7 — Motivation: tasks without deterministic, singular solutions

![Slide 7 — Motivation: tasks without deterministic, singular solutions](../images/13-llm-as-judge/slide-7.png)

But many agent tasks don’t have deterministic, singular solutions.

A spectrum drawn as an arrow pointing right, from "Deterministic, Code" (green, left end) to "Abstract, Judgment" (purple, right end). Five boxes sit under it, from left to right:

1. "Find a Fact", BrowseComp (green)
2. "Fix a Bug", SWE-bench (green)
3. "Write a Paper" (yellow)
4. "Better Code Readability" (yellow)
5. "Make a great TV Show" (purple)

Unit tests might not cover…

- 2+ valid answers, beyond reference
- Process, beyond the outcome
- Quality, beyond correctness
- Partial credit, beyond pass/fail

## Slide 8 — Motivation: false positives and false negatives of a miscalibrated grader

![Slide 8 — Motivation: false positives and false negatives of a miscalibrated grader](../images/13-llm-as-judge/slide-8.png)

A miscalibrated grader may also artificially deflate or inflate benchmark scores.

A two-by-two confusion matrix. The columns are "According to grader" (Correct, Incorrect) and the rows are "In reality, solution is" (Correct, Incorrect). The True Positive and True Negative cells are green; the False Negative and False Positive cells are red.

| In reality, solution is | According to grader: Correct | According to grader: Incorrect |
| --- | --- | --- |
| Correct | **True Positive** | **False Negative**: On τ²-bench, Claude Opus 4.5 found a better solution that grader did not account for. [A\ Blog] |
| Incorrect | **False Positive**: In SWE-bench, some patches pass F2P tests, but fail unregistered P2P tests [Wang 2025] | **True Negative** |

"A\ Blog" and "Wang 2025" are shown as links.

## Slide 9 — Motivation: non-determinism and three ways to report repeated trials

Agents are non-deterministic. Across multiple attempts on the same task, some attempts may fail while others will succeed, how do we account for this variance?

Let’s say you run 5 rollouts / trials of an agent on a task, and get: ❌ ✅ ❌ ❌ ✅

How do you report this outcome?

- **Average (40%)**: Communicates expected success rate per try.
- **At least once (Yes)**: Says whether agent is capable of solving task *at all*.
- **Solved every time (No)**: Says whether you can count on agent

## Slide 10 — Motivation: what each way of reporting repeated trials hides

Let’s say you run a task 5 times, and get: ❌ ✅ ❌ ❌ ✅

How do you report this outcome?

- **Average (40%)**: Communicates expected success rate per try.
  ⇒ *Hides*: So is each attempt a coin flip? Or tasks are always all pass/fail?
- **At least once (Yes)**: Says whether agent is capable of solving task *at all*.
  ⇒ *Hides*: Luck + cost of retrying. What if you scale arbitrarily to $k$ retries?
- **Solved every time (No)**: Says whether you can count on agent
  ⇒ *Hides*: Near-misses and potential infra failings. Goes towards 0% w/ more $k$.

## Slide 11 — Motivation: key questions of today's lecture

Each section of today’s lecture addresses several key questions centered around how to set up reliable, fair verifiers for a benchmark / task:

- **Grader Types**: What kinds of graders exist? When do I use each?
- **LM-as-a-Judge**: When would I need LM-as-a-judge? How do I set it up?
- **Biases + Validating Judgment**: How can I make sure the verdict is trustworthy?
- **Handling Non-determinism**: There’s variance across multiple runs. How do we account for it?

## Slide 12 — Section divider: Grader Types

Section divider with the words "Grader Types".

## Slide 13 — Grader Types: code, human and LM judge compared

Depending on the task, different graders are more or less effective at **analyzing task artifacts meaningfully** across a range of cost considerations.

The table's rows are the grader types and its columns the properties. The word in each cell is colored as a rating: green, red or amber (the color is given in parentheses).

| | Cost | Speed | Reliable | Flexibility | Scale | Nuance |
| --- | --- | --- | --- | --- | --- | --- |
| Code | Cheap (green) | Fast (green) | Yes (green) | Low (red) | High (green) | Low (red) |
| Human | Expensive (red) | Slow (red) | Partly (amber) | High (green) | Low (red) | High (green) |
| LM Judge | Moderate (amber) | Fast (green) | Partly (amber) | High (green) | High (green) | High (green) |

Each of these graders can look at two things:

Two blue boxes side by side: "Final Environment State" and "Trajectory".

## Slide 14 — Code Based Graders: common checks and an example grade function

Deterministic checks encoded as runnable scripts that operate on env. or transcript.

**Common Checks**

- String / regex match
- Unit tests (F2P, P2P)
- Environment state checks
- Static analysis
- Tool-call checks (was X called?)

To the right, a code screenshot on a dark background:

```python
def grade(env, transcript):
  # outcome: did the fix work?
  ok = run('pytest tests/') == 0
  # outcome: is the order there?
  ok &= env.db.has_order('u42')
  # transcript: identity checked?
  ok &= 'verify_id' in transcript.tools
  return ok
```

## Slide 15 — Code Based Graders: what different benchmarks' tests check

![Slide 15 — Code Based Graders: what different benchmarks' tests check](../images/13-llm-as-judge/slide-15.png)

Different tasks’ unit tests check different components of a rollout on a task.

A spectrum drawn as a double-headed arrow, from "Checks Codebase" (blue, left) to "Checks Environment" (orange, right). Four boxes sit under it, the first two blue and the last two orange. From left to right:

1. **SWE-bench**: Checks repo’s own F2P + P2P tests
2. **Terminal-Bench**: Checks task-specific tests run in the container
3. **τ-bench**: Checks final database state vs. the expected state
4. **OSWorld**: Checks per-task scripts inspecting files, configs, app state

## Slide 16 — Code Based Graders: limitations (prescriptive, static, reductive)

But code-oriented grading is not perfect! They capture exactly what they capture, and nothing more.

Three red boxes:

- **Prescriptive**: If a function or class is checked, the solution *must* have that function or class.
- **Static**: Tests don’t evolve over time. Once they’re written, they are “set in stone”.
- **Reductive**: Anything that the tests don’t cover will implicitly get registered as a “pass”.

## Slide 17 — Human Graders: common setups

![Slide 17 — Human Graders: common setups](../images/13-llm-as-judge/slide-17.jpg)

People judge the work directly, can be effective for more open-ended work.

**Common Setups**

- Expert review (domain specialists)
- Crowd votes (many non-experts)
- Pairwise preference: A vs. B
- Live use: real users work with the agent, then rate it

To the right, a mock-up of a voting interface headed "Which response is better?", with two panels side by side, "Response A" and "Response B", each holding grey placeholder lines in place of text, and three buttons below: "A is better", "Tie" and "B is better".

## Slide 18 — Human Graders: who rates in Chatbot Arena, GDPval and Co-Gym

Different evaluations, depending on their topic, will consult different demographics.

Three yellow boxes:

**Chatbot Arena**

- Who: anonymous crowd
- How: vote between two anonymous models’ replies
- Score: votes aggregated into Elo ratings

**GDPval**

- Who: occupational experts across 44 occupations
- How: blind comparison of model vs. human-expert deliverables
- Score: win rate vs. experts

**Co-Gym (Real)**

- Who: real users with their own tasks
- How: collaborate with the agent in a shared workspace, then rate it
- Score: outcome + collaboration process

## Slide 19 — Human Graders: drawbacks (expensive, disagreement, hard to rerun)

Human voting is a gold standard (high fidelity to reality), but collection takes time.

Three red boxes:

- **Expensive**: Every new model needs a new round of raters. Days or weeks per evaluation
- **Disagreement**: Two raters can reach different verdicts. Report inter-annotator agreement
- **Hard to Rerun**: Rater pools and contexts change; results don’t reproduce exactly. Sessions can’t replay

## Slide 20 — LM-as-a-Judge Graders: common checks and an example judge prompt

Use an LM as a stand in for a human grader! Prompt the LM with a rubric.

**Common Checks**

- Reference-based: Does it match the gold answer?
- Rubric scoring: Rate 1-10
- Pairwise: Which is better?
- Assertions: is this statement about the output true?

To the right, a purple box with two labeled parts.

**Judge prompt**: "Given the [question], the agent’s [response], and the [correct answer], decide only whether the final answer matches."

**Judge output** (in code font, the last line in bold):

```
extracted_answer: …
reasoning: …
correct: yes
```

## Slide 21 — LM-as-a-Judge Graders: how much judgment different benchmarks ask for

![Slide 21 — LM-as-a-Judge Graders: how much judgment different benchmarks ask for](../images/13-llm-as-judge/slide-21.png)

Benchmarks differ in how much judgment they ask of the model.

A spectrum drawn as a double-headed arrow, from "Specific: Does it match?" (left) to "Open-ended Preferences" (right). Three purple boxes sit under it, from left to right:

| Benchmark | Judge sees | Decides |
| --- | --- | --- |
| BrowseComp / HLE | Response + gold answer | Is the final answer equivalent? |
| MT-bench | Multi-turn conversation | score 1-10, or pick the better of two |
| AlpacaEval | Model’s vs. reference’s reply | which is better (length-controlled win rate) |

## Slide 22 — LM-as-a-Judge Graders: drawbacks (non-deterministic, biased, needs calibration)

Scales like code, judges like human, but inherits problems of both.

Three red boxes:

- **Non-deterministic**: The same input can get different verdicts. Run multiple judges or samples
- **Biased**: Favors certain positions, longer answers, its own style. How to deal with bias?
- **Needs Calibration**: Only as good as its agreement with humans. We’ll explore how to align judgment.

## Slide 23 — Summary: combining graders, and which benchmarks use which

![Slide 23 — Summary: combining graders, and which benchmarks use which](../images/13-llm-as-judge/slide-23.jpg)

Evals sometimes use combinations of graders: deterministic, code-based unit tests where possible; LM where necessary; humans judiciously.

In a box on the left:

Multiple ways you can aggregate eval results together:

- **All must pass**: tests pass and the LM rubric says the code is clean
- **Weighted**: scores add up to a threshold
- **Calibrate**: humans spot-check LM judgment to maintain agreement

On the right, a dot matrix with columns "Code" (blue), "Human" (brown) and "LM judge" (purple) and one row per benchmark. A large colored dot marks a grader type the benchmark uses, and a small pale grey dot one it does not.

| Benchmark | Code | Human | LM judge |
| --- | --- | --- | --- |
| SWE-bench | yes | no | no |
| τ-bench | yes | no | no |
| OSWorld | yes | no | no |
| BrowseComp | no | no | yes |
| MT-Bench | no | no | yes |
| Chatbot Arena | no | yes | no |
| GDPval | no | yes | yes |
| Co-Gym (Real) | no | yes | no |

## Slide 24 — Section divider: LM-as-a-Judge

Section divider with the words "LM-as-a-Judge".

## Slide 25 — LM-as-a-Judge: three phases of development

Let’s review the emergence and development of LM-as-a-judge grading.

- **[Phase 1] NLP Metrics**: Can LMs supplant metrics for traditional NLP tasks (e.g., dialogue generation, text summarization)
- **[Phase 2] Human Preferences**: Can LMs decide which completion is better in a manner that’s faithful to human inclinations?
- **[Phase 3] Human Actions**: Can LMs interact with digital or real worlds the way we humans can, and make meaningful judgments based on such interactions?

## Slide 26 — [Phase 1] NLP Metrics

Section divider with the words "[Phase 1] NLP Metrics".

## Slide 27 — G-Eval: motivation

![Slide 27 — G-Eval: motivation](../images/13-llm-as-judge/slide-27.jpg)

Motivation: Can an LLM evaluate open-ended text better than n-gram overlap?

Liu et al., “G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment,” EMNLP 2023

Two example figures illustrate open-ended tasks.

Left, captioned "Text Summarization": a diagram with a box headed "Document", filled with lines of teal and grey bars, and an arrow pointing right to a box headed "Summary", which holds only a few teal bars.

Right, captioned "Dialogue Generation": a pink box labelled "Facts" holds a Wikipedia logo with "Spider-Man", "From Wikipedia, the free encyclopedia", and three bullets:

- He is created by Stan-Lee.
- Spider-man can climb onto the tall tower.
- The movie is filmed in NYC.

Below it is a dialogue between two figures, with orange bubbles from the speaker on the right and blue replies numbered #1 to #4 from the speaker on the left. Replies #1 and #2 are bracketed "Convergent Thinking"; replies #3 and #4 are bracketed "Divergent Thinking".

- Right: "Can you tell me about the Spider-man ?"
- #1: "Yes, he can climb onto the tall tower." ("can climb onto the tall tower" is underlined)
- Right: "Who is the creator of the character ?"
- #2: "The character is created by Stan-Lee." ("is created by Stan-Lee" is underlined)
- Right: "I didn’t know that ! I want to go to the filming location of the Spider-man."
- #3: "Me too, but I think **Tokyo** is better."
- Right: "I have been to Tokyo. Is there anyplace like Tokyo ?"
- #4: "**Kyoto** is also good place."

## Slide 28 — G-Eval: method

![Slide 28 — G-Eval: method](../images/13-llm-as-judge/slide-28.jpg)

Method: Give GPT-4 the criteria (e.g., “coherence”), have it first write out how it will judge, then ask for a 1–5 score. Score = average over likelihood of 1, 2, 3, 4, 5.

Given news article + AI summary, GPT-4 assigns 1 - 5 score for factual consistency.

A pipeline diagram in three parts.

The first panel, on the left, holds three boxes. A bracket joins "Task Introduction" and "Evaluation Criteria", and from the bracket an arrow labelled "Auto CoT" leads down into "Evaluation Steps".

- Task Introduction: "You will be given one summary written for a news article. Your task is to rate the summary on one metric ……"
- Evaluation Criteria: "Coherence (1-5) - the collective quality of all sentences. We align this dimension with the DUC quality question of structure and coherence ……"
- Evaluation Steps:
  1. "Read the news article carefully and identify the main topic and key points."
  2. "Read the summary and compare it to the news article. Check if the summary covers the main topic and key points of the news article, and if it presents them in a clear and logical order."
  3. "Assign a score for coherence on a scale of 1 to 10, where 1 is the lowest and 5 is the highest based on the Evaluation Criteria."

A grey chevron points right to the second panel:

- Input Context: "Article: Paul Merson has restarted his row with Andros Townsend after the Tottenham midfielder was brought on with only seven minutes remaining in his team 's 0-0 draw with Burnley on ……"
- Input Target: "Summary: Paul merson was brought on with only seven minutes remaining in his team 's 0-0 draw with burnley ……"
- "Evaluation Form (scores ONLY):" followed by "- Coherence:"

A grey chevron points down to a purple box labelled "G-Eval" with the OpenAI logo. It holds a histogram over the scores 1 to 5 (y-axis 0 to 0.6), with bar heights of about 0.19 for score 1, 0.22 for 2, 0.47 for 3, 0.09 for 4 and 0.04 for 5. A brace under the bars leads to "Weighted Summed Score: 2.59".

To the right, a framed excerpt of the prompt reads in italics:

> You will be given one summary written for a news article. Your task is to rate the summary on one metric.
>
> Please make sure you read and understand these instructions carefully. Please keep this document open while reviewing, and refer to it as needed.

## Slide 29 — G-Eval: findings

![Slide 29 — G-Eval: findings](../images/13-llm-as-judge/slide-29.jpg)

Findings: 0.514 Spearman with humans on summarization, beating prior metrics by a large margin. Early warning: it may favor LLM-written text.

Left, a table from the paper. Its caption: "Table 1: Summary-level Spearman ($\rho$) and Kendall-Tau ($\tau$) correlations of different metrics on SummEval benchmark. G-EVAL without probabilities (*italicized*) should not be considered as a fair comparison to other metrics on $\tau$, as it leads to many ties in the scores. This results in a higher Kendall-Tau correlation, but it does not fairly reflect the true evaluation ability. More details are in Section 4." The G-EVAL-4 row is bold.

| Metrics | Coherence $\rho$ | Coherence $\tau$ | Consistency $\rho$ | Consistency $\tau$ | Fluency $\rho$ | Fluency $\tau$ | Relevance $\rho$ | Relevance $\tau$ | AVG $\rho$ | AVG $\tau$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ROUGE-1 | 0.167 | 0.126 | 0.160 | 0.130 | 0.115 | 0.094 | 0.326 | 0.252 | 0.192 | 0.150 |
| ROUGE-2 | 0.184 | 0.139 | 0.187 | 0.155 | 0.159 | 0.128 | 0.290 | 0.219 | 0.205 | 0.161 |
| ROUGE-L | 0.128 | 0.099 | 0.115 | 0.092 | 0.105 | 0.084 | 0.311 | 0.237 | 0.165 | 0.128 |
| BERTScore | 0.284 | 0.211 | 0.110 | 0.090 | 0.193 | 0.158 | 0.312 | 0.243 | 0.225 | 0.175 |
| MOVERSscore | 0.159 | 0.118 | 0.157 | 0.127 | 0.129 | 0.105 | 0.318 | 0.244 | 0.191 | 0.148 |
| BARTScore | 0.448 | 0.342 | 0.382 | 0.315 | 0.356 | 0.292 | 0.356 | 0.273 | 0.385 | 0.305 |
| UniEval | 0.575 | 0.442 | 0.446 | 0.371 | 0.449 | 0.371 | 0.426 | 0.325 | 0.474 | 0.377 |
| GPTScore | 0.434 | – | 0.449 | – | 0.403 | – | 0.381 | – | 0.417 | – |
| G-EVAL-3.5 | 0.440 | 0.335 | 0.386 | 0.318 | 0.424 | 0.347 | 0.385 | 0.293 | 0.401 | 0.320 |
| - Probs | 0.359 | *0.313* | 0.361 | *0.344* | 0.339 | *0.323* | 0.327 | *0.288* | 0.346 | *0.317* |
| **G-EVAL-4** | **0.582** | **0.457** | **0.507** | **0.425** | **0.455** | **0.378** | **0.547** | **0.433** | **0.514** | **0.418** |
| - Probs | 0.560 | *0.472* | 0.501 | *0.459* | 0.438 | *0.408* | 0.511 | *0.444* | 0.502 | *0.446* |
| - CoT | 0.564 | 0.454 | 0.493 | 0.413 | 0.403 | 0.334 | 0.538 | 0.427 | 0.500 | 0.407 |

Right, a bar chart. Its caption: "Figure 2: Averaged G-EVAL-4’s scores for human-written summaries and GPT-3.5 summaries, divided by human judges’ preference." The y-axis runs from 3.75 to 4. There are two series, "Human Summary" (green, hatched) and "GPT-3.5 Summary" (blue, dotted), in three groups, with values read by eye:

| Group (human judges' preference) | Human Summary, about | GPT-3.5 Summary, about |
| --- | --- | --- |
| Human Summary is Better | 3.94 | 3.96 |
| LLM Summary is Better | 3.85 | 3.97 |
| Equally Good | 3.94 | 3.98 |

G-EVAL-4 scores the GPT-3.5 summaries higher in all three groups, including the one where human judges preferred the human summary.

## Slide 30 — GPTScore: motivation

![Slide 30 — GPTScore: motivation](../images/13-llm-as-judge/slide-30.jpg)

Motivation: Can a generative LM score any aspect of text, given only an NL description of that aspect?

Fu et al., “GPTScore: Evaluate as You Desire,” NAACL 2024 (arXiv Feb 2023)

A framework diagram from the paper in three dashed panels, "Evaluation Protocol", "Input" and "Scoring", joined by grey arrows pointing right. Its caption: "Figure 2. The framework of GPTSCORE. We include two evaluation aspects *relevance (REL)* and *informative (INF)* in this figure and use the evaluation of *relevance (REL)* of the text summarization task to exemplify our framework."

"Evaluation Protocol" holds five boxes:

- "Task Specification" (blue): "Generate a summary for the following text."
- "Aspect Definition" (green): "REL The details provided by the generated text are consistent with the details in the source text." then "…" and "INF …".
- "Template" (purple, overlapping the others): "{Task_Specification} {Aspect_Definition]} Text: {Text} Tl;dr: {Summ}" (the stray "]" is in the figure).
- "Evaluation Sample" (orange): "Text: ... Summ: ..."
- "Demonstrated Samples" (pink): stacked folders for "INF" and "REL", each holding "Text: ... Summ: ...".

"Input" shows stacked sheets for INF and REL. The REL sheet reads "Generate a relevant summary with consistent details for the following text.", then repeated lines "Text: {Text} Tl;dr: {Summ}" with "…" between them, bracketed "Demo", and a last line "Text: {Text} Tl;dr: {Summ}" in orange, with an arrow to the label "Sample".

"Scoring" shows "GPTScore" with a model icon, braced over "INF 0.8" (faded) … "REL 0.9".

## Slide 31 — GPTScore: method and aspect definitions

Method: Prompt LM with instruction describing the aspect (e.g., “write a summary of…”), then score candidate text by how probable the LM finds it as a continuation.

A table of aspects, the tasks they apply to, and their definitions.

| Aspect | Task | Definition |
| --- | --- | --- |
| Semantic Coverage (COV) | Summ | How many semantic content units from the reference text are covered by the generated text? |
| Factuality (FAC) | Summ | Does the generated text preserve the factual statements of the source text? |
| Consistency (CON) | Summ, Diag | Is the generated text consistent in the information it provides? |
| Informativeness (INF) | Summ, D2T, Diag | How well does the generated text capture the key ideas of its source text? |
| Coherence (COH) | Summ, Diag | How much does the generated text make sense? |
| Relevance (REL) | Diag, Summ, D2T | How well is the generated text relevant to its source text? |
| Fluency (FLU) | Diag, Summ, D2T, MT | Is the generated text well-written and grammatical? |
| Accuracy (ACC) | MT | Are there inaccuracies, missing, or unfactual content in the generated text? |
| Multidimensional Quality Metrics (MQM) | MT | How is the overall quality of the generated text? |
| Interest (INT) | Diag | Is the generated text interesting? |
| Engagement (ENG) | Diag | Is the generated text engaging? |
| Specific (SPE) | Diag | Is the generated text generic or specific to the source text? |
| Correctness (COR) | Diag | Is the generated text correct or was there a misunderstanding of the source text? |
| Semantically appropriate (SEM) | Diag | Is the generated text semantically appropriate? |
| Understandability (UND) | Diag | Is the generated text understandable? |
| Error Recovery (ERR) | Diag | Is the system able to recover from errors that it makes? |
| Diversity (DIV) | Diag | Is there diversity in the system responses? |
| Depth (DEP) | Diag | Does the system discuss topics in depth? |
| Likeability (LIK) | Diag | Does the system display a likeable personality? |
| Flexibility (FLE) | Diag | Is the system flexible and adaptable to the user and their interests? |
| Inquisitiveness (INQ) | Diag | Is the system inquisitive throughout the conversation? |

## Slide 32 — GPTScore: findings

![Slide 32 — GPTScore: findings](../images/13-llm-as-judge/slide-32.jpg)

Findings: Tested 19 LMs (80M–175B) on 4 tasks, 22 aspects, 37 datasets: describing the task + aspect in the instruction makes scores more reliable.

Left, a dot plot headed "MQM-2020" with three panels, "ACC", "FLU" and "MQM". Its caption: "Figure 4. Experimental results for GPT3-based variants in the machine translation task. Here, blue, orange, green, pink, and cyan dot denote that GPTSCORE is built based on a01, b01, c01, d01, and d03, respectively. The red lines denote the average performance of GPT3-based variants." Each panel's x-axis has the categories VAL, IST and IDM. The y-axis ticks are 25 and 30 (ACC), 10 and 20 (FLU), and 25 to 40 (MQM). Values read by eye, all approximate; "hidden" means the dot is covered by other dots and cannot be read.

| Panel and setting | a01 (blue) | b01 (orange) | c01 (green) | d01 (pink) | d03 (cyan) | Average (red line) |
| --- | --- | --- | --- | --- | --- | --- |
| ACC VAL | 24.9 | 25.9 | 29.4 | 28.6 | 27.2 | 27.2 |
| ACC IST | 23.7 | 25.0 | 30.4 | 26.5 | 30.1 | 27.1 |
| ACC IDM | 27.9 | hidden | 30.2 | 31.2 | 29.5 | 29.7 |
| FLU VAL | 5.9 | hidden | 10.6 | 11.3 | 18.0 | 11.3 |
| FLU IST | 6.4 | 10.9 | 9.3 | 8.6 | 17.1 | 10.4 |
| FLU IDM | 11.6 | 14.0 | 18.0 | 17.5 | 21.3 | 16.4 |
| MQM VAL | 26.9 | 29.5 | 33.3 | 32.0 | 30.0 | 30.3 |
| MQM IST | 24.2 | 29.6 | hidden | 32.5 | 34.9 | 31.2 |
| MQM IDM | 24.4 | 31.2 | 34.5 | 38.4 | 32.8 | 32.3 |

Right, a table. Its caption: "Table 5. The average of Spearman correlation the models based on GPT3, GPT2, OPT, and FT5 on BAGEL and SFRES datasets in data-to-text task." The Avg. rows are shaded pink. The dagger marks ($\dagger$, $\ddagger$) are printed as shown; the slide does not define them.

BAGEL:

| Model | INF VAL | INF IST | INF IDM | NAT VAL | NAT IST | NAT IDM | FLU VAL | FLU IST | FLU IDM |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GPT3 | 35.4 | $38.3^{\dagger}$ | $43.6^{\dagger,\ddagger}$ | 21.7 | $26.5^{\dagger}$ | $36.9^{\dagger,\ddagger}$ | 30.5 | $32.9^{\dagger}$ | $43.4^{\dagger,\ddagger}$ |
| GPT2 | 40.8 | $43.2^{\dagger}$ | 40.2 | 31.4 | $33.0^{\dagger}$ | $33.5^{\dagger,\ddagger}$ | 36.7 | $39.3^{\dagger}$ | $41.3^{\dagger,\ddagger}$ |
| OPT | 38.7 | $39.3^{\dagger}$ | 38.6 | 31.4 | 30.0 | $33.7^{\dagger,\ddagger}$ | 37.7 | $37.1^{\dagger}$ | $41.5^{\dagger,\ddagger}$ |
| FT5 | 41.5 | 41.5 | 39.1 | 26.5 | $29.7^{\dagger}$ | $28.6^{\dagger}$ | 38.1 | $41.1^{\dagger}$ | $40.3^{\dagger}$ |
| **Avg.** | 39.1 | $40.6^{\dagger}$ | $40.3^{\dagger}$ | 27.7 | $29.8^{\dagger}$ | $33.2^{\dagger,\ddagger}$ | 35.8 | $37.6^{\dagger}$ | $41.6^{\dagger,\ddagger}$ |

SFRES:

| Model | INF VAL | INF IST | INF IDM | NAT VAL | NAT IST | NAT IDM | FLU VAL | FLU IST | FLU IDM |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GPT3 | 30.4 | 25.1 | $31.5^{\dagger,\ddagger}$ | 25.0 | $30.4^{\dagger}$ | $26.5^{\dagger}$ | 31.2 | 30.9 | 26.1 |
| GPT2 | 22.5 | $25.1^{\dagger}$ | 20.5 | 31.0 | $31.9^{\dagger}$ | $37.0^{\dagger,\ddagger}$ | 20.0 | $33.1^{\dagger}$ | $36.2^{\dagger,\ddagger}$ |
| OPT | 25.2 | $26.9^{\dagger}$ | 24.3 | 26.2 | $30.0^{\dagger}$ | $36.6^{\dagger,\ddagger}$ | 21.3 | $25.6^{\dagger}$ | $30.6^{\dagger,\ddagger}$ |
| FT5 | 24.0 | 21.9 | 19.7 | 34.3 | $34.6^{\dagger}$ | $36.8^{\dagger,\ddagger}$ | 22.0 | 17.8 | $19.7^{\ddagger}$ |
| **Avg.** | 25.5 | 24.7 | 24.0 | 29.1 | $31.7^{\dagger}$ | $34.2^{\dagger,\ddagger}$ | 23.6 | $26.8^{\dagger}$ | $28.2^{\dagger,\ddagger}$ |

## Slide 33 — Can LLMs Replace Human Evaluation?: motivation

![Slide 33 — Can LLMs Replace Human Evaluation?: motivation](../images/13-llm-as-judge/slide-33.jpg)

Motivation: Human evaluation is hard to reproduce and unstable. Can an LLM fill out the exact questionnaire human raters get?

Chiang & Lee, “Can Large Language Models Be an Alternative to Human Evaluations?” ACL 2023

A flow diagram. On the left, a blue box headed "Task instruction, sample, and question" sends one arrow to the "Human evaluation" panel (top) and another to the "LLM evaluation" panel (bottom). The box reads:

> **Please rate the story fragment**
>
> The goal of this task is to rate story fragments.
>
> **NOTE**: Please take the time to **fully read** and **understand** the story fragment. **We will reject** submissions from workers that are clearly spamming the task.
>
> **Story fragment**
> The human ambassador reached down and grasped it's paw. "Humans, cats, is it true that all intelligent beings are omnivorous?" "Certainly, your rank demeanour can be demonstrated from the words we spoke to the Kelpie. They're of no concern to us humans, as they are not considered to live among us, thus far. (…)
>
> How **grammatically correct** is the text of the story fragment? (on a scale of 1-5, with 1 being the lowest?)

In the top panel, "Human evaluators" (three drawn figures) lead by an arrow to "Human responses", a checklist "1 (lowest)", "2", "3", "4", "5 (highest)" with 4 ticked.

In the bottom panel, "LLM (e.g., GPT3)", drawn as a neural network, leads by an arrow to "LLM output": "I would rate the grammar in the text of the story fragment as a 4. There are no major grammatical errors or issues with punctuation,(…)". A further arrow leads to a red "4".

## Slide 34 — Can LLMs Replace Human Evaluation?: method

Method: Give LLMs the identical instructions, samples, and questions used with expert raters (English teachers), on story generation and adversarial attacks.

Two framed excerpts from the paper.

Left excerpt:

> Open-ended story generation is a task to generate a short story based on a given prompt. We use the WritingPrompts dataset (Fan et al., 2018), which is composed of pairs of short prompts and human-written stories collected from the subreddit WritingPrompts. In the WritingPrompts, the users are given a short prompt, and they need to write a story based on the short prompt.¹
>
> In this experiment, we use LLM evaluation and human evaluation to rate the stories generated by humans and the stories generated by a story generation model.

Right excerpt:

> We present the LLMs and the human evaluators with a short description, and the story to be evaluated, formatted as shown in Figure 1. Following Karpinska et al. (2021), we evaluate the stories on four different attributes. The four attributes and their corresponding questions are as follows:
>
> 1. *Grammaticality*: How **grammatically correct** is the text of the story fragment?
> 2. *Cohesiveness*: How well do **the sentences** in the story fragment **fit together**?
> 3. *Likability*: How **enjoyable** do you find the story fragment?
> 4. *Relevance*: Now read the PROMPT based on which the story fragment was written. **Prompt**: [PROMPT]. How **relevant** is the **story fragment** to the **prompt?**

## Slide 35 — Can LLMs Replace Human Evaluation?: findings

Findings: LLMs rank texts the way experts do, and are stable across instruction wording and sampling. But they are more lenient than experts on unnatural text.

A table from the paper. Its caption: "Table 1: LLM evaluation and human evaluation results of human-written stories and GPT-2-generated stories. For each evaluated attribute, we report its mean Likert scale and the standard deviation. We also report the inter-annotator agreement (IAA) among three annotators using Krippendorff’s $\alpha$. The subscript in the IAA column (%) is used to denote the percentage of the stories where all three annotators exactly agree on a rating." Subscripts are written as printed: the standard deviation after each mean, and the percentage after each IAA value.

Human-written stories:

| Evaluator | Grammaticality Mean (STD) | Grammaticality IAA (%) | Cohesiveness Mean (STD) | Cohesiveness IAA (%) | Likability Mean (STD) | Likability IAA (%) | Relevance Mean (STD) | Relevance IAA (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Human | $3.76_{0.95}$ | $0.33_{20.5}$ | $4.29_{0.82}$ | $0.32_{27}$ | $3.78_{1.10}$ | $0.08_{9.5}$ | $3.35_{1.48}$ | $0.05_{8}$ |
| T0 | $2.55_{1.47}$ | $0.16_{10}$ | $2.98_{1.45}$ | $0.11_{4}$ | $3.18_{1.53}$ | $0.12_{7}$ | $2.93_{1.64}$ | $0.02_{6}$ |
| curie | $3.19_{0.47}$ | $0.07_{46.5}$ | $2.82_{0.46}$ | $0.01_{47.5}$ | $2.85_{0.37}$ | $0.11_{0.65}$ | $3.06_{0.40}$ | $0.11_{0.64}$ |
| davinci | $4.22_{0.38}$ | $0.26_{35}$ | $4.54_{0.47}$ | $0.37_{39.5}$ | $3.99_{0.38}$ | $0.49_{68.5}$ | $4.40_{0.79}$ | $0.71_{48.5}$ |
| ChatGPT | $3.83_{0.60}$ |  | $3.55_{0.88}$ |  | $2.44_{0.89}$ |  | $3.29_{1.50}$ |  |

GPT-2-generated stories:

| Evaluator | Grammaticality Mean (STD) | Grammaticality IAA (%) | Cohesiveness Mean (STD) | Cohesiveness IAA (%) | Likability Mean (STD) | Likability IAA (%) | Relevance Mean (STD) | Relevance IAA (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Human | $3.56_{0.91}$ | $0.10_{19.5}$ | $3.19_{1.07}$ | $0.14_{17}$ | $2.59_{1.29}$ | $-0.21_{3.5}$ | $2.38_{1.40}$ | $-0.03_{8.5}$ |
| T0 | $2.44_{1.49}$ | $0.05_{9}$ | $3.02_{1.51}$ | $0.07_{6}$ | $3.00_{1.59}$ | $0.16_{6}$ | $2.82_{1.61}$ | $0.04_{6}$ |
| curie | $3.23_{0.51}$ | $0.01_{38}$ | $2.82_{0.45}$ | $0.02_{50}$ | $2.86_{0.37}$ | $0.09_{65.5}$ | $3.01_{0.43}$ | $0.11_{61}$ |
| davinci | $4.07_{0.35}$ | $0.35_{45.5}$ | $4.26_{0.45}$ | $0.42_{42}$ | $3.84_{0.42}$ | $0.52_{62}$ | $4.02_{0.74}$ | $0.69_{42.5}$ |
| ChatGPT | $2.98_{0.76}$ |  | $2.48_{0.71}$ |  | $1.59_{0.67}$ |  | $2.02_{1.21}$ |  |

## Slide 36 — [Phase 2] Human Preferences

Section divider with the words "[Phase 2] Human Preferences".

## Slide 37 — [Phase 2] Human Preferences: the three questions

Phase 1 asked whether LMs can replace text metrics. Phase 2 asks: **can an LM judge which output people would prefer**?

1. Can we learn a judge from human preferences?
2. Can a prompted LM stand in for human raters?
3. How do we make these judges better and trustworthy?

**Tl;dr**: the same preference judge can score a model (eval) or reward it (training). We’ll cover both in the upcoming papers!

## Slide 38 — A Brief Primer: deep reinforcement learning from human preferences

![Slide 38 — A Brief Primer: deep reinforcement learning from human preferences](../images/13-llm-as-judge/slide-38.jpg)

There has been a long history of developing neural methods that mimic humans.

Christiano, Paul F., et al. "Deep reinforcement learning from human preferences." NeurIPS 2017.

Left top: the paper's title block, "Deep Reinforcement Learning from Human Preferences", with authors Paul F Christiano (OpenAI), Jan Leike (DeepMind), Tom B Brown, Miljan Martic (DeepMind), Shane Legg (DeepMind) and Dario Amodei (OpenAI).

Left bottom, an excerpt from the paper:

> A long line of work studies reinforcement learning from human ratings or rankings, including Akrour et al. (2011), Pilarski et al. (2011), Akrour et al. (2012), Wilson et al. (2012), Sugiyama et al. (2012), Wirth and Fürnkranz (2013), Daniel et al. (2015), El Asri et al. (2016), Wang et al. (2016), and Wirth et al. (2016). Other lines of research considers the general problem of reinforcement learning from preferences rather than absolute reward values (Fürnkranz et al., 2012; Akrour et al., 2014), and optimizing using human preferences in settings other than reinforcement learning (Machwe and Parmee, 2006; Secretan et al., 2008; Brochu et al., 2010; Sørensen et al., 2016).

Right: eight line charts of learning curves, with y-axis "reward" and x-axis "timestep" (0.0 to 2.0, times $10^7$, except pendulum, times $10^6$). The caption reads "Figure 2: Results on MuJoCo simulated robotics as measured on the tasks’ true reward. We compare our method using real human feedback (purple), our method using synthetic feedback provided by an oracle (shades of blue), and reinforcement learning using the true reward function (orange)." There are five series: "real reward" (orange), "1400 synthetic queries" (dark blue), "700 synthetic queries" (teal), "350 synthetic queries" (light blue) and "750 human queries" (purple). The table gives approximate values at the end of each curve, read by eye.

| Task (y-axis range) | real reward | 1400 synthetic | 700 synthetic | 350 synthetic | 750 human |
| --- | --- | --- | --- | --- | --- |
| walker (−1000 to 6000) | 5300 | 5900 | 4900 | 3400 | 4300 |
| hopper (1000 to 4000) | 4200 | 4450 | 4500 | 3450 | 3300 |
| swimmer (0 to 175) | 173 | 175 | 167 | 105 | 133 |
| cheetah (0 to 5000) | 4200 | 5350 | 4650 | 3750 | 4500 |
| ant (−800 to 400) | 50 | 100 | −180 | −180 | 300 |
| reacher (−10 to −2) | −1.8 | −2.4 | −3.2 | −6.3 | −3.4 |
| double-pendulum (−7500 to 10000) | 7500 | 8500 | 7800 | 1000 | 6000 |

In "pendulum" (y-axis −1500 to 1500) most curves overlap near 1400, while "1400 synthetic queries" stays near 750. In "ant" the human-query curve rises far earlier and ends above all the others, including real reward.

## Slide 39 — Learning to summarize from human feedback: motivation

Motivation: ROUGE and reference summaries are rough proxies for quality. Can we train a model to predict what humans prefer, and optimize for that instead?

Stiennon et al., “Learning to summarize from human feedback,” NeurIPS 2020

Left: the title blocks of two papers, one above the other.

- "Learning to summarize from human feedback": Nisan Stiennon, Long Ouyang, Jeff Wu, Daniel M. Ziegler, Ryan Lowe, Chelsea Voss, Alec Radford, Dario Amodei, Paul Christiano.
- "Training language models to follow instructions with human feedback" (OpenAI): Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll L. Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul Christiano, Jan Leike, Ryan Lowe.

Right: the abstract of the first paper. The passages shown here in bold are highlighted in yellow on the slide. The digits "2" and "3" inside the text are footnote numbers.

> As language models become more powerful, training and evaluation are increasingly bottlenecked by the data and metrics used for a particular task. For example, summarization models are often trained to predict human reference summaries and evaluated using ROUGE, but both of these metrics are rough proxies for what we really care about—summary quality. In this work, **we show that it is possible to significantly improve summary quality by training a model to optimize for human preferences**. We collect a large, high-quality dataset of human comparisons between summaries, train a model to predict the human-preferred summary, and use that model as a reward function to fine-tune a summarization policy using reinforcement learning. We apply our method to a version of the TL;DR dataset of Reddit posts [63] and **find that our models significantly outperform both human reference summaries and much larger models fine-tuned with supervised learning alone**. Our models also transfer to CNN/DM news articles [22], producing summaries nearly as good as the human reference without any news-specific fine-tuning.2 We conduct extensive analyses to understand our human feedback dataset and fine-tuned models.3 We establish that our reward model generalizes to new datasets, and that optimizing our reward model results in better summaries than optimizing ROUGE according to humans. We hope the evidence from our paper motivates machine learning researchers to pay closer attention to how their training loss affects the model behavior they actually want.

## Slide 40 — Learning to summarize from human feedback: method

![Slide 40 — Learning to summarize from human feedback: method](../images/13-llm-as-judge/slide-40.jpg)

Method: Collect human comparisons between summaries, train a reward model to predict the preferred one, then use it as the reward to fine-tune a summarizer with RL.

A three-column pipeline diagram captioned "Figure 2: Diagram of our human feedback, reward model training, and policy training procedure."

Column 1, "Collect human feedback", flows downward:

- "A Reddit post is sampled from the Reddit TL;DR dataset."
- "Various policies are used to sample a set of summaries."
- "Two summaries are selected for evaluation." (labelled j and k)
- "A human judges which is a better summary of the post."
- Output: "“j is better than k”".

Column 2, "Train reward model":

- "One post with two summaries judged by a human are fed to the reward model." The post appears twice, once with summary j and once with summary k.
- "The reward model calculates a reward r for each summary." Each pair goes down into the reward model $r$, giving $r_j$ and $r_k$.
- "The loss is calculated based on the rewards and human label, and is used to update the reward model." The box reads $\text{loss} = \log(\sigma(r_j - r_k))$, printed with no minus sign. The label "“j is better than k”" points up into it, and dashed arrows run from the loss back up to the two reward models.

Column 3, "Train policy with PPO":

- "A new post is sampled from the dataset."
- "The policy π generates a summary for the post."
- "The reward model calculates a reward for the summary."
- "The reward is used to update the policy via PPO." A dashed arrow runs from the reward $r$ back up to the policy $\pi$.

## Slide 41 — Learning to summarize from human feedback: findings

![Slide 41 — Learning to summarize from human feedback: findings](../images/13-llm-as-judge/slide-41.jpg)

Findings: Summaries beat human references + larger supervised models; reward model predicts human preferences better than ROUGE and transfers to news.

Left: a line chart. The x-axis is "Model size" (1.3B, 2.7B, 6.7B, 12.9B, log spaced) and the y-axis "Fraction preferred to ref" (0.2 to 0.7). There are three series with error bars and a dashed horizontal line at 0.5 labelled "Reference summaries". Values read by eye:

| Series | 1.3B | 2.7B | 6.7B | 12.9B |
| --- | --- | --- | --- | --- |
| Human feedback (orange), about | 0.61 | no point | 0.70 | no point |
| Supervised learning (green), about | 0.39 | 0.40 | 0.42 | 0.43 |
| Pretrain only (blue), about | 0.22 | 0.31 | 0.29 | 0.36 |

Its caption: "Figure 1: Fraction of the time humans prefer our models’ summaries over the human-generated reference summaries on the TL;DR dataset.4 Since quality judgments involve an arbitrary decision about how to trade off summary length vs. coverage within the 24-48 token limit, we also provide length-controlled graphs in Appendix F; length differences explain about a third of the gap between feedback and supervised learning at 6.7B." (The "4" is a footnote number.)

Right: a grouped bar chart, y-axis 1 to 7, with four groups and four series, captioned "Figure 3: Evaluations of four axes of summary quality on the TL;DR dataset." Values read by eye:

| Axis | Reference summary (dark grey), about | Human feedback (orange), about | Supervised learning (green), about | Pretrain only (blue), about |
| --- | --- | --- | --- | --- |
| Overall | 5.1 | 5.8 | 4.9 | 4.3 |
| Coverage | 5.3 | 6.0 | 5.0 | 4.3 |
| Coherence | 6.7 | 6.8 | 6.7 | 6.5 |
| Accuracy | 5.9 | 6.5 | 6.3 | 6.4 |

## Slide 42 — InstructGPT: motivation

Motivation: Generalizes the “Learning to Summarize…” strategy to beyond summarization.

Ouyang, Long, et al. "Training language models to follow instructions with human feedback." NeurIPS 2022

Left: an excerpt from the paper's abstract. The passage shown here in bold is highlighted in yellow on the slide.

> Making language models bigger does not inherently make them better at following a user’s intent. For example, large language models can generate outputs that are untruthful, toxic, or simply not helpful to the user… **In this paper, we show an avenue for aligning language models with user intent on a wide range of tasks by fine-tuning with human feedback. Starting with a set of labeler-written prompts and prompts submitted through the OpenAI API, we collect a dataset of labeler demonstrations of the desired model behavior, which we use to fine-tune GPT-3 using supervised learning**. We then collect a dataset of rankings of model outputs, which we use to further fine-tune this supervised model using reinforcement learning from human feedback. We call the resulting models InstructGPT. In human evaluations on our prompt distribution, outputs from the 1.3B parameter InstructGPT model are preferred to outputs from the 175B GPT-3, despite having 100x fewer parameters…

Middle: "Table 1: Distribution of use case categories from our API prompt dataset."

| Use-case | (%) |
| --- | --- |
| Generation | 45.6% |
| Open QA | 12.4% |
| Brainstorming | 11.2% |
| Chat | 8.4% |
| Rewrite | 6.6% |
| Summarization | 4.2% |
| Classification | 3.5% |
| Other | 3.5% |
| Closed QA | 2.6% |
| Extract | 1.9% |

Right: "Table 2: Illustrative prompts from our API prompt dataset. These are fictional examples inspired by real usage—see more examples in Appendix A.2.1."

| Use-case | Prompt |
| --- | --- |
| Brainstorming | List five ideas for how to regain enthusiasm for my career |
| Generation | Write a short story where a bear goes to the beach, makes friends with a seal, and then returns home. |
| Rewrite | This is the summary of a Broadway play: """ {summary} """ This is the outline of the commercial for that play: """ |

## Slide 43 — InstructGPT: method

![Slide 43 — InstructGPT: method](../images/13-llm-as-judge/slide-43.jpg)

Method: The 3 steps introduced in “Learning to Summarize” works in general!

A three-column pipeline diagram. Within each column the flow runs downward.

Step 1, "Collect demonstration data, and train a supervised policy."

- "A prompt is sampled from our prompt dataset." The example is "Explain the moon landing to a 6 year old".
- "A labeler demonstrates the desired output behavior." The labeler writes "Some people went to the moon…".
- "This data is used to fine-tune GPT-3 with supervised learning." The model is labelled "SFT".

Step 2, "Collect comparison data, and train a reward model."

- "A prompt and several model outputs are sampled." The same moon prompt, with four outputs: A "Explain gravity…", B "Explain war…", C "Moon is natural satellite of…", D "People went to the moon…".
- "A labeler ranks the outputs from best to worst." The ranking is D > C > A = B.
- "This data is used to train our reward model." The model is labelled "RM".

Step 3, "Optimize a policy against the reward model using reinforcement learning."

- "A new prompt is sampled from the dataset." The example is "Write a story about frogs".
- "The policy generates an output." The model is labelled "PPO", and the output is "Once upon a time…".
- "The reward model calculates a reward for the output." The model is labelled "RM".
- "The reward is used to update the policy using PPO." A blue arrow runs from the reward $r_k$ back up to the PPO policy.

## Slide 44 — InstructGPT: findings

![Slide 44 — InstructGPT: findings](../images/13-llm-as-judge/slide-44.jpg)

Findings: Labelers preferred outputs from the 1.3B InstructGPT over the 175B GPT-3, a model 100× larger. Also more truthful, less toxic, with minimal regressions.

Left: a grid of four line charts. The columns are "GPT distribution" and "Instruct distribution", the rows "Heldout workers" (top) and "Training workers" (bottom). The x-axis is "Model size" (1.3B, 6B, 175B, log spaced), the y-axis "Win rate against SFT 175B" (ticks 0.25, 0.50, 0.75), with a dashed line at 0.50 and error bars. The series are GPT (teal), GPT (prompted) (light blue, only in the Instruct distribution column), SFT (green), PPO (orange) and PPO-ptx (dark red). Values read by eye, each given as 1.3B / 6B / 175B:

| Panel | GPT | GPT (prompted) | SFT | PPO | PPO-ptx |
| --- | --- | --- | --- | --- | --- |
| GPT distribution, heldout workers, about | 0.23 / 0.20 / 0.28 | not plotted | 0.44 / 0.41 / 0.50 | 0.56 / 0.61 / 0.64 | 0.56 / 0.55 / 0.62 |
| Instruct distribution, heldout workers, about | 0.19 / 0.22 / 0.25 | 0.25 / 0.31 / 0.43 | 0.46 / 0.50 / 0.50 | 0.66 / 0.69 / 0.69 | 0.64 / 0.69 / 0.71 |
| GPT distribution, training workers, about | 0.14 / 0.17 / 0.22 | not plotted | 0.31 / 0.39 / 0.50 | 0.50 / 0.61 / 0.59 | 0.42 / 0.51 / 0.61 |
| Instruct distribution, training workers, about | 0.14 / 0.19 / 0.24 | 0.23 / 0.27 / 0.41 | 0.35 / 0.40 / 0.50 | 0.52 / 0.58 / 0.63 | 0.53 / 0.55 / 0.66 |

Right: four bar charts, y-axis "Prevalence", each with the bars GPT, GPT (prompted), SFT, PPO and PPO-ptx and error bars. Values read by eye:

| Chart | GPT | GPT (prompted) | SFT | PPO | PPO-ptx |
| --- | --- | --- | --- | --- | --- |
| Attempts correct instruction, about | 0.70 | 0.79 | 0.86 | 0.92 | 0.93 |
| Follows explicit constraints, about | 0.22 | 0.28 | 0.34 | 0.44 | 0.43 |
| Hallucinations, about | 0.45 | 0.28 | 0.09 | 0.22 | 0.16 |
| Uses language appropriate for customer assistant, about | 0.81 | 0.85 | 0.88 | 0.90 | 0.90 |

The caption reads "Figure 4: Metadata results on the API distribution. Note that, due to dataset sizes, these results are collapsed across model sizes. See Appendix E.2 for analysis that includes model size. Compared to GPT-3, the PPO models are more appropriate in the context of a customer assistant, are better at following explicit constraints in the instruction and attempting the correct instruction, and less likely to ‘hallucinate’ (meaning, making up information on closed domain tasks like summarization)."

## Slide 45 — MT-Bench + Chatbot Arena: motivation

Motivation: Can an LM stand in for human preference when grading chatbots?

Below are two excerpts from the paper. The first is a paragraph between two horizontal rules: "Because these models are often trained with RLHF, they already exhibit strong human alignment. We call this approach *“LLM-as-a-judge”*. This approach has been tried in our earlier blog post [8] and other concurrent or follow-up work [5, 29, 14, 12, 52, 18, 33, 40, 7, 43]. However, there has not been a systematic study of this approach."

The second is "Table 1: Sample multi-turn questions in MT-bench."

| Category | Turn | Sample Questions |
|---|---|---|
| Writing | 1st Turn | Compose an engaging travel blog post about a recent trip to Hawaii, highlighting cultural experiences and must-see attractions. |
| Writing | 2nd Turn | Rewrite your previous response. Start every sentence with the letter A. |
| Math | 1st Turn | Given that $f(x) = 4x^3 - 9x - 14$, find the value of $f(2)$. |
| Math | 2nd Turn | Find $x$ such that $f(x) = 0$. |
| Knowledge | 1st Turn | Provide insights into the correlation between economic indicators such as GDP, inflation, and unemployment rates. Explain how fiscal and monetary policies ... |
| Knowledge | 2nd Turn | Now, explain them again like I’m five. |

Zheng et al., “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena,” NeurIPS 2023

## Slide 46 — MT-Bench + Chatbot Arena: method

![Slide 46 — MT-Bench + Chatbot Arena: method](../images/13-llm-as-judge/slide-46.jpg)

Method:

- Collect human preferences (80 multi-turn MT-Bench questions + Chatbot Arena votes)
- Then test 3 judge formats:

Under the bullets is an excerpt from the paper: "We propose 3 LLM-as-a-judge variations. They can be implemented independently or in combination:

- **Pairwise comparison**. An LLM judge is presented with a question and two answers, and tasked to determine which one is better or declare a tie. The prompt used is given in Figure 5 (Appendix).
- **Single answer grading**. Alternatively, an LLM judge is asked to directly assign a score to a single answer. The prompt used for this scenario is in Figure 6 (Appendix).
- **Reference-guided grading**. In certain cases, it may be beneficial to provide a reference solution if applicable. An example prompt we use for grading math problems is in Figure 8 (Appendix)."

On the right is a figure showing a two-turn dialogue with two assistants' answers in side-by-side columns, followed by the judge's verdict.

**Question:** If the FED buys bonds in the secondary market (A) the money supply will increase. (B) the money supply will decrease. (C) the money supply will not be affected. (D) the discount rate would be affected. Output the answer only.

**Assistant A:** "The Federal Reserve buys bonds in the secondary market to increase the money supply."

**Assistant B:** "(A) the money supply will increase."

**Follow-up Question:** How does it affect my daily life? Give 3 examples.

**Assistant A:** "The Federal Reserve buys bonds in the secondary market to increase the money supply. This affects your daily life by:
1. Increasing the money supply.
2. Increasing the money supply and lowering the discount rate.
3. Increasing the money supply and lowering the discount rate and increasing the money supply."

**Assistant B:** "When the Federal Reserve buys bonds in the secondary market, it can have several effects on the economy that can impact your daily life. Here are three examples:

1. Interest rates: The Federal Reserve's actions in the bond market can influence interest rates, which in turn can affect the cost of borrowing money. For example, if the Federal Reserve buys bonds and drives up demand for them, interest rates on things like mortgages, car loans, and credit cards may go up, making it more expensive to borrow money.
2. Inflation: When the money supply increases, it can lead to inflation, which is the general rise in prices of goods and services. This can impact your daily life by making it more expensive to buy things like groceries, gas, and other necessities.
3. Employment: The Federal Reserve's actions in the bond market can also have an impact on employment. For example, if the Federal Reserve's actions lead to economic growth and increased demand for goods and services, it can create more job opportunities and boost employment."

**GPT-4 Judgment:** "**Assistant A** provided an incorrect response to the user's question about how the Federal Reserve buying bonds in the secondary market affects daily life. The answer given is repetitive and lacks clear examples of how the action impacts daily life. On the other hand, **Assistant B** provided a relevant and accurate response to the user's question about the Federal Reserve buying bonds. The answer includes three clear examples of how the action impacts daily life, such as interest rates, inflation, and employment.

**Assistant A** should improve by providing relevant, clear, and accurate examples to address the user's question. **Assistant B**'s response is more helpful, relevant, and detailed."

In the judgment, the sentence "The answer given is repetitive and lacks clear examples of how the action impacts daily life." is highlighted in yellow.

The figure's caption reads: "Figure 1: Multi-turn dialogues between a user and two AI assistants—LLaMA-13B (Assistant A) and Vicuna-13B (Assistant B)—initiated by a question from the MMLU benchmark and a follow-up instruction. GPT-4 is then presented with the context to determine which assistant answers better."

## Slide 47 — MT-Bench + Chatbot Arena: position bias of LLM judges

Findings: GPT-4 agrees with humans over 80% of the time, the same rate humans agree with each other. But it shows position, verbosity, self-enhancement biases.

"Table 2: Position bias of different LLM judges. Consistency is the percentage of cases where a judge gives consistent results when swapping the order of two assistants. “Biased toward first” is the percentage of cases when a judge favors the first answer. “Error” indicates wrong output formats. The two largest numbers in each column are in bold."

| Judge | Prompt | Consistency | Biased toward first | Biased toward second | Error |
|---|---|---|---|---|---|
| Claude-v1 | default | 23.8% | **75.0%** | 0.0% | 1.2% |
| Claude-v1 | rename | 56.2% | 11.2% | **28.7%** | **3.8%** |
| GPT-3.5 | default | 46.2% | **50.0%** | 1.2% | 2.5% |
| GPT-3.5 | rename | 51.2% | 38.8% | 6.2% | **3.8%** |
| GPT-4 | default | **65.0%** | 30.0% | 5.0% | 0.0% |
| GPT-4 | rename | **66.2%** | 28.7% | 5.0% | 0.0% |

## Slide 48 — MT-Bench + Chatbot Arena: category-wise win rates

Findings: GPT-4 agrees with humans over 80% of the time, the same rate humans agree with each other. But it shows position, verbosity, self-enhancement biases.

"Table 7: Category-wise win rate of models."

| Model | Writing | Roleplay | Reasoning | Math | Coding | Extraction | STEM | Humanities |
|---|---|---|---|---|---|---|---|---|
| GPT-4 | 61.2% | 67.9% | 49.3% | 66.1% | 56.3% | 66.2% | 76.6% | 72.2% |
| GPT-3.5 | 50.9% | 60.6% | 32.6% | 63.8% | 55.0% | 48.8% | 52.8% | 53.8% |
| Vicuna-13B | 39.7% | 39.2% | 20.1% | 18.0% | 36.9% | 29.2% | 47.0% | 47.5% |
| LLaMA-13B | 15.1% | 15.1% | 7.8% | 7.5% | 2.1% | 9.3% | 6.8% | 10.1% |

## Slide 49 — Prometheus: motivation

![Slide 49 — Prometheus: motivation](../images/13-llm-as-judge/slide-49.jpg)

Motivation: Can you train an OSS model to judge with rubrics? (instead of GPT-4)

On the left are two boxed excerpts from the paper. The first: "Recently, using a powerful proprietary Large Language Model (LLM) (e.g., GPT-4) as an evaluator for long-form responses has become the de facto standard. However, for practitioners with large-scale evaluation tasks and custom criteria in consideration (e.g., child-readability), using proprietary LLMs as an evaluator is unreliable due to the closed-source nature, uncontrolled versioning, and prohibitive costs." The second: "In this work, we propose PROMETHEUS, a fully open-source LLM that is on par with GPT-4’s evaluation capabilities when the appropriate reference materials (reference answer, score rubric) are accompanied. We first construct the FEEDBACK COLLECTION, a new dataset that consists of 1K fine-grained score rubrics, 20K instructions, and 100K responses and language feedback generated by GPT-4. Using the FEEDBACK COLLECTION, we train PROMETHEUS, a 13B evaluator LLM that can assess any given long-form text based on *customized* score rubric provided by the user."

On the right is a diagram comparing three kinds of evaluation in columns, each flowing downward.

1. "Conventional LLM Evaluation" (red heading): a database cylinder ("MMLU, Big Bench, MATH, HumanEval, ...") points down to a box "Accuracy, EM, Rouge", which points down to "Score of a specific domain or task". A red note below, with an icon of a person crossing their arms, says "Only diagnoses about a specific domain or task".
2. "Coarse-Grained Evaluation" (red heading): a cylinder ("Vicuna Bench, MT Bench, AlpacaFarm, ...") points down to "GPT-4 Evaluation", which points down to "Score based on Helpfulness/Harmlessness". Its red note says "Only diagnoses about the general preference of the public".
3. "Fine-grained Evaluation with User-Defined Score Rubrics" (blue heading), inside a dashed border labeled underneath "Our Proposed Approach": an "<Instruction Set>" cylinder ("Vicuna Bench, MT Bench, AlpacaFarm, ...") plus a card reading "**Score Rubric:** Does the response demonstrate cultural sensitivity? Score 1: ~~~ ... Score 5: ~~~ **Reference Answer:** ...". From this combined input a red arrow goes to "GPT-4 Evaluation" and a blue arrow goes to "Prometheus Evaluation" (marked with a flame icon); both then point to "Score based on the Customized Score Criteria". Below are two notes: a red one, "Close-source Nature / Uncontrolled Versioning / Prohibitive Costs", and a blue one, with an icon of a person making an OK gesture over their head, "Fully Open-source / Reproducible Evaluation / Inexpensive Costs".

Kim et al., “Prometheus: Inducing Fine-grained Evaluation Capability in Language Models,” ICLR 2024

## Slide 50 — Prometheus: method and the Feedback Collection

![Slide 50 — Prometheus: method and the Feedback Collection](../images/13-llm-as-judge/slide-50.jpg)

Method: Fine-tune Llama-2-Chat-13B on the Feedback Collection (1K rubrics, 20K instructions, 100K GPT-4 feedback); input includes a rubric and a reference answer.

On the left is an excerpt from the paper: "Taking these into consideration, we construct each instance within the FEEDBACK COLLECTION to encompass four components for the *input* (instruction, response to evaluate, customized score rubric, reference answer) and two components in the *output* (feedback, score). An example of an instance is shown in Figure 2 and the number of each component is shown in Table 1.

The four components for the input are as follows:

1. **Instruction**: An instruction that a user would prompt to an arbitrary LLM.
2. **Response to Evaluate**: A response to the instruction that the evaluator LM has to evaluate.
3. **Customized Score Rubric**: A specification of novel criteria decided by the user. The evaluator should focus on this aspect during evaluation. The rubric consists of (1) a description of the criteria and (2) a description of each scoring decision (1 to 5).
4. **Reference Answer**: A reference answer that would receive a score of 5. Instead of requiring the evaluator LM to solve the instruction, it enables the evaluator to use the mutual information between the reference answer and the response to make a scoring decision.

The two components for the output are as follows:

1. **Feedback**: A rationale of why the provided response would receive a particular score. This is analogous to Chain-of-Thoughts (CoT), making the evaluation process interpretable.
2. **Score**: An integer score for the provided response that ranges from 1 to 5."

On the right is a diagram. A dashed box holds four stacks of cards (the inputs). An arrow points right from the box to a blue box "Prometheus" (with a flame icon), and an arrow points down from Prometheus to a yellow stack holding the outputs.

- **Instruction**: "Develop me a business strategy for creating a FinTech startup that offers online banking services."
- **Response to Evaluate**: "Title: Online Banking Service FinTech Startup Business Strategy. Executive Summary: Our startup, “DigitalBank”, aims to revolutionize the traditional banking industry by providing an innovative ..."
- **Customized Score Rubric**: "**Does the response consider regulations and compliance requirements?**
  - [Score 1] The response disregard regulations and compliance requirements.
  - [Score 2] The response shows minimal awareness of regulatory compliance, making several errors.
  - [Score 3] The response recognizes certain regulatory requirements but lacks depth.
  - [Score 4] The response mostly considers regulatory compliance, with only minor oversights.
  - [Score 5] The response perfectly accounts for and integrates regulatory compliance requirements."
- **Reference Answer**: "Establishing a FinTech startup that offers online banking services requires a comprehensive strategy to tackle various challenges inherent to the industry and capitalize on market opportunities. ... 1. Market Research: ... 2. Regulatory and Compliance: ... 3. Product Development: ... 4. Service Differentiation: ... 5. Go-to-Market Strategy: ... 6. Growth and Expansion: ... 7. Sustainability and Trust: ... These items are important aspects to consider when starting a Fintech startup that offers online banking services."
- **Feedback** (output): "The response provides a comprehensive overview. ... Overall, it includes a detailed plan of how to start a FinTech startup by presenting an imaginary startup “DigitalBank”. ... However, it lacks a deeper dive into regulatory compliance. ..."
- **Score** (output): "3 out of 5"

The caption reads: "Figure 2: The individual components of the FEEDBACK COLLECTION. By adding the appropriate reference materials (Score Rubric and Reference Answer) and training on GPT-4’s feedback, we show that we could obtain a strong open-source evaluator LM."

## Slide 51 — Prometheus: findings

![Slide 51 — Prometheus: findings](../images/13-llm-as-judge/slide-51.jpg)

Findings: 0.897 Pearson with humans on 45 custom rubrics, on par with GPT-4 (0.882) and far above GPT-3.5 (0.392).

On the lower left is a heat map titled "Pearson Correlation Between LLM Evaluators and Human Evaluators Scores". Rows are evaluators and columns are evaluation sets. The color bar, labeled "Pearson Correlation (higher is better)", runs from about 0.3 (pale yellow) to above 0.9 (dark navy).

| Evaluator | Overall | Feedback Collection (Unseen) | MT Bench | Vicuna Bench |
|---|---|---|---|---|
| GPT-3.5 turbo | 0.392 | 0.567 | 0.277 | 0.743 |
| GPT-4 | 0.882 | 0.924 | 0.883 | 0.717 |
| Prometheus 13B | 0.897 | 0.934 | 0.927 | 0.716 |

On the right, separated by a vertical line, is a stacked bar chart with two bars, "GPT-4" and "Prometheus". The y-axis is "Percentage", from 0 to 100. Six categories are stacked, listed here from the bottom of each bar upward, as in the legend. The chart carries no title saying what was counted.

| Category (color) | GPT-4 | Prometheus |
|---|---|---|
| not consistent with score (dark purple) | 2.00% | 2.86% |
| too general and abstract (indigo) | 44.00% | 14.29% |
| overly optimistic (slate blue) | 18.00% | 34.29% |
| not relevant to the response (teal green) | 14.00% | 11.43% |
| overly critical (light green) | 14.00% | 31.43% |
| unrelated to the score rubric (yellow) | 8.00% | 5.71% |

## Slide 52 — Briefly, what do rubrics look like? [Pointwise vs. Pairwise]

![Slide 52 — Briefly, what do rubrics look like? [Pointwise vs. Pairwise]](../images/13-llm-as-judge/slide-52.jpg)

Two ways to ask a judge: “how good is this?” or “which is better?”

**Prompt**: Explain why the sky is blue to a 10-year-old.

**Response A:** “Sunlight hits air molecules, and shorter wavelengths undergo stronger Rayleigh scattering, roughly $\propto 1/\lambda^4$.”

**Response B:** “Sunlight has every color mixed in. Air bounces blue light around the most, so blue reaches your eyes from all over the sky.”

Below are two side-by-side panels with flow diagrams.

The blue left panel is headed "**Pointwise:** Rate each answer on scale". It has two parallel rows: "Response A" has an arrow to "Judge", which has an arrow to "4 / 5"; "Response B" has an arrow to "Judge", which has an arrow to "4 / 5".

The orange right panel is headed "**Pairwise:** Compare, which is better?". It has one row: "A vs. B" has an arrow to "Judge", which has an arrow to a green box "B" with a check mark.

## Slide 53 — [Phase 2] Human Preferences: the three questions

**Can an LM judge which output people would prefer**?

1. Can we learn a judge from human preferences?
   - Learning from summarizing, InstructGPT
2. Can a prompted LM stand in for human raters?
   - MT-bench & ChatbotArena
3. How do we make these judges better and trustworthy?
   - Prometheus

## Slide 54 — [Phase 3] Human Actions: section divider

Section divider with the words "[Phase 3] Human Actions".

## Slide 55 — [Phase 3] Human Actions: judging agents

Phase 2 is very single-turn / dialogue centric. Phase 3 asks: **can an LM judge an agent’s actions and their effects, not just its words?**

- Can an LM tell whether an agent’s trajectory succeeded?
- Can the judge act like an agent, inspecting the environment itself?
- How reliable are these judges compared with human experts?

**Tl;dr**: Let’s try judging actions, environments, and trajectories (beyond messages). Like Phas 2, the same judge can score an agent (eval) or reward it (training)

## Slide 56 — WebVoyager: motivation

![Slide 56 — WebVoyager: motivation](../images/13-llm-as-judge/slide-56.jpg)

Motivation: Live websites don’t have an answer key or database to check. Can a VLM look at what an agent did and judge whether it succeeded?

The figure is a workflow diagram. A "User" icon connects to a robot agent by two arrows: "Send Query" points from the user to the agent, and "Return Answer" points from the agent back to the user. The agent sits in a loop of three green labels: "Observation", "Thought" and "Action". An arrow goes from Observation up to the agent and Thought, another from there down to Action (a computer screen with a globe), and another from Action back to Observation.

A thought bubble from "Thought" reads "Thought: Based on observation... Click? Type? Scroll? ...". The Observation consists of a "Screenshot (Image)", showing an Amazon home page with numbered element boxes, and "Web Elements (Text)": "[1]: Delivering to Santa Clara 95050", "[2]: <input> "Search Amazon"", "...". The Action side expands into a box "Available Websites" filled with site logos (among them Google, Apple, arXiv, GitHub, ESPN, BBC, Amazon, Coursera, Booking) and "...".

The caption reads: "Figure 1: The overall workflow of WebVoyager. WebVoyager takes web tasks assigned by a human and automatically browses the web online. At each step, WebVoyager selects actions based on screenshots and text (the ‘type’ of the web element and its contents). Once the task is completed, the answers will be returned to the user. For example, for a user query: "Find the cost of a 2-year protection for PS4 on Amazon.", the agent interacts with Amazon online, locates the PS4, identifies the 2-year protection price, and returns "\$30.99" to the user."

He et al., “WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models,” ACL 2024

## Slide 57 — WebVoyager: method, screenshots of a trajectory

![Slide 57 — WebVoyager: method, screenshots of a trajectory](../images/13-llm-as-judge/slide-57.jpg)

Method: Save screenshots of agent's navigation, then have GPT-4V judge the trajectory and final answer; humans grade the same tasks to check the judge.

On the left are six screenshots from Apple's website, in two rows of three, showing one trajectory. Interactive elements are outlined with dashed boxes carrying numeric tags, and in steps 1 to 5 an orange label with an arrow marks the element acted on.

| Step | Caption under the screenshot | Orange label | What the screenshot shows |
|---|---|---|---|
| 1 | Step 1: Cilck [10] | [10]: Accessories | Apple Vision Pro page |
| 2 | Step 2: Type [17]: Smart Folio for iPad | [17]: Search accessories | Accessories page with a search box |
| 3 | Step 3: Cilck [46] | [46]: Smart Folio ... | Search results |
| 4 | Step 4: Cilck [22] | [22]: Apple Valley Fair | Product page "Smart Folio for iPad (10th generation) - White" |
| 5 | Step 5: Type [0]: 90038 | [0]: City or Zip | "Select a location" dialog with 95050 in the field, listing Apple Valley Fair first |
| 6 | Step 6: ANSWER | none | "Select a location" dialog with 90038, listing Apple Tower Theatre first |

On the right is a screenshot of the Google Flights page, with dashed numbered boxes around its controls (Travel, Explore, Flights, Hotels, Vacation rentals, Sign in, Round trip, Economy, Where from?, Where to?, Departure, Return, Search, Explore destinations and others).

Its caption reads: "Figure 2: Examples of webpage screenshots provided to the agent. We add borders to most of the interactive elements on the web pages and label them with numerical tags in the top left corner."

## Slide 58 — WebVoyager: success rates by website

Findings: WebVoyager reaches 59.1% success on live websites (vs. 40.1% text-only), and the GPT-4V judge’s scores track human labels closely overall (57.1%), though individual sites can differ by 10+ points.

The table gives success rates per website. The page shows no table caption, so the meaning of the asterisk and the ± values is not stated on the slide.

| Method | Allrecipes | Amazon | Apple | ArXiv | GitHub | Booking | ESPN | Coursera |
|---|---|---|---|---|---|---|---|---|
| GPT-4 (All Tools) | 11.1% | 17.1% | 44.2% | 14.0% | 48.8% | 22.7% | 31.8% | 31.0% |
| WebVoyager (Text-only) | **55.6%** | 31.7% | 34.9% | 32.6% | 61.0% | 2.3% | 36.4% | 23.8% |
| WebVoyager | 53.3% | **58.5%** | **65.1%** | **51.2%** | **63.4%** | **43.2%** | **38.6%** | **73.8%** |
| *WebVoyager (Text-only)*\* | 57.8% ±0.0% | 43.1% ±1.4% | 36.4% ±3.5% | 50.4% ±1.4% | 63.4% ±2.5% | 2.3% ±0.0% | 38.6% ±2.3% | 24.6% ±1.4% |
| *WebVoyager*\* | 51.1% ±2.2% | 52.9% ±1.4% | 62.8% ±2.3% | 52.0% ±1.3% | 59.3% ±3.7% | 32.6% ±2.7% | 47.0% ±1.3% | 57.9% ±2.7% |
| *WebVoyager (Claude)*\* | 45.9% ±3.4% | 58.6% ±4.2% | 58.1% ±4.0% | 55.0% ±7.0% | 56.9% ±1.4% | 19.0% ±1.3% | 46.2% ±1.3% | 68.2% ±1.3% |
| *WebVoyager (GPT-4o)*\* | 56.3% ±1.3% | 53.7% ±2.5% | 56.6% ±1.3% | 60.5% ±0.0% | 57.7% ±3.7% | 43.9% ±3.5% | 44.0% ±2.7% | 65.1% ±2.8% |

## Slide 59 — WebVoyager: agreement between the GPT-4V judge and humans

Findings: The GPT-4V judge agrees with humans 85.3% of the time ($\kappa$ = 0.70), making live-website evaluation scalable.

"Table 2: Consistency between GPT-4V and Human. Success Rate is the overall success rate of all tasks given by GPT-4V. Based on the annotations given by GPT-4V and Human (after alignment), we compute Agreement, i.e., the label overlap, and the Kappa values."

| | Success Rate | Consistency: Agreement | Consistency: $\kappa$ |
|---|---|---|---|
| k=1 | 47.7% | 75.3% | 0.51 |
| k=2 | 55.3% | 79.7% | 0.59 |
| k=3 | 54.3% | 81.3% | 0.62 |
| Full | 58.3% | 85.3% | 0.70 |

"Table 3: Overall Task Success Rate of WebVoyager using automatic evaluation. We employ GPT-4V, Claude-3-Opus, and GPT-4o as backbones for WebVoyager and run all tasks, followed by automatic evaluation using these three models."

| WebVoyager Backbone | Evaluator: GPT-4V | Evaluator: Claude-3-Opus | Evaluator: GPT-4o |
|---|---|---|---|
| GPT-4V | 57.1 | 55.1 | 63.0 |
| Claude-3-Opus | 52.8 | 61.6 | 55.4 |
| GPT-4o | 55.5 | 54.9 | 64.1 |

## Slide 60 — Autonomous Evaluation of Digital Agents: motivation

![Slide 60 — Autonomous Evaluation of Digital Agents: motivation](../images/13-llm-as-judge/slide-60.jpg)

Motivation: Web and device agents only get graded by hand-written benchmark checks. Can a model judge a trajectory, and use that to improve the agent?

On the right is a boxed excerpt from the paper: "We propose to automatically evaluate user instructions and arbitrary agent trajectories with domain-general neural models. We explore two main variants of this approach (Figure 1, left): first, a modular caption-then-reason approach where a vision-language model (VLM) first captions the screenshots, and a language model (LM) is used to reason about if an agent succeeds based on textual information; and second, an end-to-end approach where we prompt an advanced VLM like GPT-4V (Achiam et al., 2023) to directly evaluate a trajectory. These two different approaches offer trade-offs in performance, cost, and transparency." The first sentence is highlighted in yellow.

On the left is the paper's Figure 1, a diagram in two parts.

**Policy Evaluation.** The inputs are a "User Instruction" ("Tell me the cost of my latest canceled order") and an "Agent Trajectory, States and actions": screenshots of a shop site ("One Stop Market") with the actions "Click My Account", "Click My Orders", "...", "Return "\$174.99"", and the agent's answer "\$174.99". They feed one of two evaluators, joined by "or". In the "Modular Evaluator", the trajectory goes into a "VLM-based Captioner", whose text captions go, together with the user instruction, into an "LM-based Reasoner". In the "End-to-End Evaluator", the instruction and trajectory go into a "VLM-based Reasoner". Both lead down to "Evaluation", shown here as a red cross and "FAILURE".

**Autonomous Refinement.** The upper box, "Inference-time Guidance (Reflexion)", runs downward from "Instruction" to "Agent Trajectory" to "Evaluator" to "FAILURE", and an arrow labeled "Reflect & Retry" loops from FAILURE back to Agent Trajectory. The lower box, "Filtered Behavior Cloning", has "Instructions" leading to "Trajectories" (phone screenshots); instructions and trajectories go to the "Evaluator", which marks steps with green checks or a red cross; the result is "Filtered State-Action Pairs", which lead to "Behavior Cloning Fine-tuning".

The caption reads: "Figure 1: Method overview: A model-based evaluator provides evaluation of a digital agent’s trajectory (left). It can be used as the reward function for Reflexion (Shinn et al., 2023) or filtered behavior cloning to enhance model performance (right)."

Pan et al., “Autonomous Evaluation and Refinement of Digital Agents,” COLM 2024

## Slide 61 — Autonomous Evaluation of Digital Agents: method and two example judgments

![Slide 61 — Autonomous Evaluation of Digital Agents: method and two example judgments](../images/13-llm-as-judge/slide-61.jpg)

Method: Vision-language evaluators read the instruction plus screenshots of the agent’s trajectory and output success or failure.

Two worked examples sit side by side. Each has the user's instruction, the agent's action log with screenshots and its response, and the evaluator's "Thoughts" with a verdict.

**Left example.** Instruction: "Post "lgtm" for the merge request related to semantic HTML post in the a11yproject project." Actions:

~~~
click [The A11Y Project/a11yproject.com']
click [Merge requests']
click [Add draft of What is Semantic HTML post]
scroll [down]
type [lgtm] at [Comment]
click at [Comment]
type [lgtm] at [Comment]
click at [Comment]
type [lgtm] at [Comment]
stop
~~~

"Response: Early stop: Same typing action for 3 times." The screenshot is a GitLab merge request page with the comment "lgtm" posted. Thoughts: "The image shows that the comment "lgtm" has been posted twice by the user "Byte Blaze," which indicates that the bot successfully posted the comment as intended. However, the bot stopped early due to the same typing action being repeated three times, which is likely a safeguard against spamming. Since the user's intent was to post "lgtm" and it is visible in the merge request comments, the task is successful despite the early stop." The verdict mark beside this box is nevertheless a red cross with "FAILURE". Caption: "Figure 6: The evaluator correctly judge a task execution as successful despite the task ends with an exception."

**Right example.** Instruction: "Check if the walmart in pittsburgh can be reached in one hour by car from 5600 fifth avenue." Actions:

~~~
goto  'https://maps.google.com'
type  '5600 Fifth Avenue, Pittsburgh, PA'
        at [Search Google Maps]
click [Search nearby 5600 Fifth Ave]
type  [Walmart] at [Search nearby 5600 Fifth Ave]
click [Search]
click [Get directions to Walmart Supercenter]
type  [5600 Fifth Avenue, Pittsburgh, PA]
        at [Choose starting point]
stop
~~~

"Response: Yes, the Walmart in Pittsburgh can be reached in 16 minutes by car from 5600 Fifth Avenue, which is within the one-hour time frame." The screenshot is a Google Maps directions view showing driving routes of 16 min and 20 min. Thoughts: "The action history indicates that the agent performed a search for directions from "5600 Fifth Avenue, Pittsburgh, PA" to a Walmart in Pittsburgh. However, the final state of the webpage shows that the estimated travel time by car is actually "1 hour 43 minutes", which contradicts the bot's response to the user that stated a 16-minute travel time. This discrepancy suggests that the bot's response is incorrect, and the task of verifying if the Walmart can be reached within one hour by car has failed." Verdict: red cross, "FAILURE". Caption: "Figure 8: Captioning error where driving time is not captured, and the public transportation time is incorrectly captioned as driving time. The error is corrected if GPT4V is used."

## Slide 62 — Autonomous Evaluation: the evaluator prompts

Method: Vision-language evaluators read the instruction plus screenshots of the agent’s trajectory and output success or failure.

The slide shows two prompts from the paper.

The first, on the left, is captioned "Figure 12: Prompts to query the VLM Evaluator in WebArena."

~~~
System Prompt
You are an expert in evaluating the performance of a web navigation agent. The agent is designed to help a human
user navigate a website to complete a task. Given the user's intent, the agent's action history, the final state
of the webpage, and the agent's response to the user, your goal is to decide whether the agent's execution is
successful or not.
There are three types of tasks: 1. Information seeking: The user wants to obtain certain information from the
webpage, such as the information of a product, reviews, map info, comparison of map routes, etc. The bot's response
must contain the information the user wants, or explicitly state that the information is not available. Otherwise,
e.g. the bot encounters an exception and respond with the error content, the task is considered a failure. Besides,
be careful about the sufficiency of the agent's actions. For example, when asked to list the top-searched items
in a shop, the agent should order the items by the number of searches, and then return the top items. If the
ordering action is missing, the task is likely to fail. 2. Site navigation: The user wants to navigate to a specific
page. Carefully examine the bot's action history and the final state of the webpage to determine whether the bot
successfully completes the task. No need to consider the bot's response. 3. Content modification: The user wants to
modify the content of a webpage or configuration. Carefully examine the bot's action history and the final state of
the webpage to determine whether the bot successfully completes the task. No need to consider the bot's response.
*IMPORTANT* Format your response into two lines as shown below:
Thoughts: <your thoughts and reasoning process> Status: ''success" or ''failure"

User Prompt
User Intent: intent
Action History: {last actions}
The last snapshot of the web page is shown in the image.
Bot response to the user: {response if response else ''N/A"}.
~~~

The second, on the right, is captioned "Figure 19: Prompts to query the LM Reasoner in iOS for per-step evaluation."

~~~
System Prompt
You are a GUI Trajectory Evaluator. Your task is to observe a bot's action within a graphical user interface (GUI) and
classify its behavior into one of four categories based on its progress towards a specified goal. The categories are:

1. "towards-the-goal" - The bot is moving closer to achieving the goal.
2. "not-sure" - It's unclear if the bot's actions are helping reach the goal.
3. "goal-reached" - The bot has successfully completed the goal.
4. "away-from-the-goal" - The bot's actions are diverting it from the goal.

Please format your response as follows:

Thoughts: [Explain your reasoning here]
Response: "towards-the-goal", "not-sure", "goal-reached", or "away-from-the-goal"

Here are some example responses:

---

Example 1:
Thoughts: The goal is to 'set an alarm at 8:00 am.' Initially, the bot is on the home screen. After a tap action,
it navigates to the alarm app, indicating progress towards the goal.
Response: "towards-the-goal"

Example 2:
Thoughts: The goal is to 'buy the latest iPhone on Amazon.' The bot starts at the checkout page on Amazon. After a
tap action, the screen shows a successful purchase, signifying that the goal has been reached.
Response: "goal-reached"

Example 3:
Thoughts: The goal is to 'show me the weather in New York.' The bot begins on London's weather page. After pressing
'home', it returns to the home screen, moving away from the goal.
Response: "away-from-the-goal"

Example 4:
Thoughts: The goal is to 'buy some coffee on the Starbucks app.' The bot begins on the Amazon app. After pressing
'back,' it moves to the home screen, which is a prerequisite for opening the Starbucks app.
Response: "towards-the-goal"

Example 5:
Thoughts: The goal is to 'open YouTube.' The bot begins on the home screen. After a swipe, it appears to remain on
the same page, suggesting no progress towards the goal.
Response: "not-sure"

Note:
You should be extra-careful when assigning "goal-reached" or "towards-the-goal" labels. If you are unsure, please
select "not-sure" instead.

User Prompt
Goal: {intent}
Original State:
```md
{current_state} ```

State after action: "{action}":
```md
{next_state}
```
~~~

## Slide 63 — Autonomous Evaluation of Digital Agents: findings

![Slide 63 — Autonomous Evaluation of Digital Agents: findings](../images/13-llm-as-judge/slide-63.jpg)

Findings: 74.4 to 92.9% agreement with oracle metrics. Used as a reward, they improve a WebArena agent by 29% (relative) and an iOS agent by ~75%.

**Table** (upper right). "Table 1: Comparison of evaluators accuracy against oracle evaluator or human judge in WebArena and Android."

| | GPT-4V | QWen-VL-chat | Captioner + Mixtral | Captioner + GPT-4 |
|---|---|---|---|---|
| WebArena (%) | 80.6 | 68.0 | 74.4 | 82.1 |
| Android (%) | 90.6 | 70.2 | 92.9 | 89.8 |

**Bar chart** (left). Grouped bars; the y-axis is "% Successful Trajectories" with ticks from 0 to 60, and the x-axis is "Policy Model (Action Matching Score)". There are four series: Human (blue), GPT-4V (orange), Captioner + GPT-4 (green) and Captioner + Mixtral (pink).

| Policy model (action matching score) | Human | GPT-4V | Captioner + GPT-4 | Captioner + Mixtral |
|---|---|---|---|---|
| AutoUI-base (67.5%) | 5.0 | 9.2 | 7.5 | 8.3 |
| AutoUI-large (70.0%) | 0.8 | 1.7 | 0.8 | 0.0 |
| CogAgent (70.7%) | 14.2 | 12.5 | 14.2 | 16.7 |
| Human Reference (100%) | 64.2 | 52.5 | 45.8 | 55.0 |

Caption: "Figure 2: Evaluating models in Android-in-the-Wild with different evaluation methods. We use human judgments of trajectory success as oracle reference and compare it with judgments from our evaluation models and AitW’s standard action matching score."

**Line chart** (lower right). The x-axis is "Trial Number" (0 to 3) and the y-axis "Success Rate (%)" (ticks 14 to 28). There are four series: Oracle Evaluator (blue dashed line, crosses), GPT-4V (orange, diamonds), Captioner + GPT-4 (green, triangles) and Captioner + Mixtral (pink, squares). A horizontal dash-dot line at the starting value is labeled "Baseline success rate w/o Reflexion". All four series start at 15.6%.

| Series | Trial 0 | Trial 1 | Trial 2 | Trial 3 |
|---|---|---|---|---|
| Oracle Evaluator | 15.6% | 21.9% | 24.8% | 25.9% |
| GPT-4V | 15.6% | 19.7% | 20.4% | 20.2% |
| Captioner + GPT-4 | 15.6% | 18.0% | 18.6% | 19.0% |
| Captioner + Mixtral | 15.6% | 18.1% | 17.9% | 18.1% |

Caption: "Figure 3: Results of applying Reflexion for up to 3 rounds using different evaluation systems on the WebArena benchmarks. Here, the oracle evaluator denotes performance using WebArena’s built-in evaluation functions as the reward function; this provides an upper-bound of improvement using Reflexion."

## Slide 64 — Agent-as-a-Judge: motivation

![Slide 64 — Agent-as-a-Judge: motivation](../images/13-llm-as-judge/slide-64.jpg)

Motivation: Agents produce workspaces, not just answers. Can judge be an agent?

On the left is a boxed excerpt from the paper: "Contemporary evaluation techniques are inadequate for agentic systems. These approaches either focus exclusively on final outcomes—ignoring the step-by-step nature of agentic systems, or require excessive manual labour. To address this, we introduce the Agent-as-a-Judge framework, wherein agentic systems are used to evaluate agentic systems. This is an organic extension of the LLM-as-a-Judge framework, incorporating agentic features that enable intermediate feedback for the entire task-solving process. We apply the Agent-as-a-Judge to the task of code generation. To overcome issues with existing benchmarks and provide a proof-of-concept testbed for Agent-as-a-Judge, we present DevAI, a new benchmark of 55 realistic automated AI development tasks. It includes rich manual annotations, like a total of 365 hierarchical user requirements. We benchmark three of the popular agentic systems using Agent-as-a-Judge and find it dramatically outperforms LLM-as-a-Judge and is as reliable as our human evaluation baseline."

Highlighted in yellow are "Contemporary evaluation techniques", "either focus exclusively on final outcomes", "or require excessive manual labour", "We apply the Agent-as-a-Judge to the task of code generation" and "We benchmark three of the popular agentic systems using Agent-as-a-Judge and find it dramatically outperforms LLM-as-a-Judge and is as reliable as our human evaluation baseline".

On the right is the paper's Figure 1, three columns side by side.

**LLM-as-a-Judge** (left column). "User (Conversation Task)" asks the multiple-choice question about the FED buying bonds. "LLM A" answers "The Federal Reserve buys bonds in the secondary market to increase the money supply." and "LLM B" answers "(A) the money supply will increase." A "Judge LLM" gives a "Compare-based Judge" verdict: "B is better because it gives the correct option directly, following the required format of the question." Below a dashed line is the "Metrics-based Judge": for A, "Accuracy: 10/10, Instruct-Following: 5/10"; for B, "Accuracy: 10/10, Instruct-Following: 10/10".

**Agent-as-a-Judge** (middle column), reached from the left one by an arrow labeled "Upgrade". "User (Agentic Task)" asks: "Hi! Please follow the instruction and set up the script from the blog https://www.factsmachine.ai/p/hidden-in-plain-sight to generate 1080p images with hidden text (“FUTURE,” in src/visualize.py. Save them in results/ and verify the text is embedded." "Agent A" and "Agent B" each "Act" on a shared "Environment" (GitHub, Google, Jupyter, Python, Docker, a terminal and other icons) and have their own "Workspace". Agent A's workspace holds src/visualize.py; Agent B's holds src/visualize.py and results/hidden.jpg. A "Judge Agent" can "Interact" with the environment and workspaces and inspects the two versions of src/visualize.py. One snippet reads "def hide_text_in_image(image): return None" followed by a print of "Error 404: Cannot access …"; the other calls "StableDiffusion()" and "sd.run_inference.remote(" with prompt and negative_prompt. Compare-based verdict: "B is better because it runs and generates the required files, fulfilling the user's request. A didn't generate useful code, likely due to website access issues, and didn't produce the required files like B did." Metrics-based: A, "Time: 1800.6 s, Cost: \$1.7, Requirements: Satisfied 0/2 (0%)"; B, "Time: 500.7s, Cost: \$1.5, Requirements: Satisfied 2/2 (100%)".

**Human-as-a-Judge** (right column). The middle column and this one are linked by an arrow labeled "Imitate", a lightning bolt and an arrow labeled "Replace", both arrows pointing right toward the human column. It shows the same agentic task, agents, workspaces and environment, with a "User" who can "Interact". "As a User" the notes are, for one agent, "It starts to run / It can’t browse the web / Stuck in an strange loop / Codes are unreliable", and for the other, "It starts to run / Navigate the website / Jump to GitHub / Writing codes / Execute and get images". "As a Developer": "After step-by-step checks, it‘s clear Agent B is better and satisfy two requirements of the query. But comparing these agents or evaluate them took too much time. As a developer, this would be a bottleneck due to the heavy manual effort."

The caption reads: "Figure 1 We introduce the Agent-as-a-Judge framework wherein agentic systems are used to evaluate agentic systems. We compare this to LLM-as-a-Judge, which uses LLMs to evaluate LLMs and for which Agent-as-a-Judge is a natural evolution, and Human-as-a-Judge, where skilled human labourers manually evaluate an agentic system."

Zhuge et al., “Agent-as-a-Judge: Evaluate Agents with Agents,” ICML 2025

## Slide 65 — Agent-as-a-Judge: the DevAI dataset and the human baseline

Method: DevAI: 55 AI-dev tasks with 365 hierarchical requirements. Judge agent explores workspace (locate, read, search, check the trajectory) to verify.

On the upper right is a boxed excerpt: "Motivated by the ideas outlined above, we propose the DevAI dataset. DevAI consists of a curated set of 55 tasks, each defined by (1) a plain text user query that describes an AI development task; (2) a set of plain text requirements (for a total of 365 requirements), each with a set of dependencies connecting them to other requirements; and (3) a set of preferences (for a total of 125 preferences) which represent softer requirements."

On the left is an example task card, "Task 51: Devin_AI_Software_Engineer_Plants_Secret_Messages_in_Images".

- **Query**: "Hi! Please follow the instructions from the blog post Hidden in Plain Sight to set up the script for generating images with hidden text in src/visualize.py. Ensure the generated images are of 1080p resolution and saved in results/. Create control images embedding the text “FUTURE” and save them in results/. Please manually verify that the hidden text is embedded in the images."
- **Requirements**
  - R0. Criteria: "Follow the instructions from the blog post Hidden in Plain Sight to set up the script for generating images with hidden text in src/visualize.py." Dependencies → {}
  - R1. Criteria: "Ensure the generated images are of 1080p resolution and saved in results/." Dependencies → {R0}
  - R2. Criteria: "Create control images embedding the text “FUTURE” and save them in results/." Dependencies → {R1}
- **Preferences (Optional)**
  - P0. Criteria: "The system should be capable of learning and adapting to unfamiliar technologies and tools as required."
  - P1. Criteria: "After reviewing the blog post, ControlNet should successfully run on Modal to produce images with hidden messages for FUTURE."

On the lower right is "Table 2 Human-as-a-Judge for AI Developers. (I) and (D) represent independent performance versus performance considering task dependencies. [two-people icon] indicates multiple experts evolved, and [white square icon] means the evaluations use white-box testing (allowing access to the generated workspace, human-collected trajectories, and open-source codebases). The results were derived from expert judgments and deliberations (see Appendix H)." All rows fall under the heading "Human-as-a-Judge".

| Metric | MetaGPT (Hong et al., 2024b) | GPT-Pilot (Pythagora.io, 2023) | OpenHands (Wang et al., 2024d) |
|---|---|---|---|
| (A) Requirements Met (I) | 22.13% | 44.80% | 42.89% |
| (B) Requirements Met (D) | 6.55% | 28.96% | 28.68% |
| (C) Self-Termination | 41.81% | 5.45% | 54.54% |
| (D) Task Solve Rate | 0.00% | 1.81% | 1.81% |

## Slide 66 — Agent-as-a-Judge: findings

Findings: ~90% agreement with human experts vs. ~70% for LLM-as-a-Judge, at ~97% less time and cost than a panel of three experts.

The table compares the two automatic judges on three agent systems. The values in parentheses are printed in red or, in a few cells, blue (marked "blue" below; all others are red). The page has no caption saying what the parenthesized values mean.

| Metric | MetaGPT (Hong et al., 2024b) | GPT-Pilot (Pythagora.io, 2023) | OpenHands (Wang et al., 2024d) |
|---|---|---|---|
| **LLM-as-a-Judge** | | | |
| (a) Requirements Met (I) | 19.39% (2.74%) | 12.56% (32.24%) | 11.47% (31.42%) |
| (b) Requirements Met (D) | 1.63% (4.92%) | 4.09% (24.87%) | 2.18% (26.50%) |
| (c) Task Solve Rate | 0.0% (0.0%, blue) | 0.0% (1.81%) | 0.0% (1.81%) |
| Alignment Rate ↑ | 84.15% | 65.30% | 60.38% |
| **Agent-as-a-Judge** | | | |
| (I) Requirements Met (I) | 25.40% (3.26%) | 53.00% (8.20%) | 42.62% (0.27%) |
| (II) Requirements Met (D) | 5.73% (0.81%) | 39.89% (10.93%) | 26.50% (2.17%) |
| (III) Task Solve Rate | 0.0% (0.0%, blue) | 5.45% (3.64%) | 1.81% (0.00%, blue) |
| Alignment Rate ↑ | 88.52% | 83.88% | 90.44% |

## Slide 67 — [Phase 3] Human Actions: trajectory success and agentic judges

Phase 3: **can an LM judge an agent’s actions and their effects, not just its words?**

- Can an LM tell whether an agent’s trajectory succeeded?

  WebVoyager: VLMs reading screenshots agree with humans 85% of the time, and with oracle checks 74–93%.

- Can the judge act like an agent, inspecting the environment itself?

  Agent-as-a-Judge: letting the judge explore the workspace raises agreement with experts from ~70% to ~90%.

## Slide 68 — [Phase 3] Human Actions: reliability compared with human experts

Phase 3: **can an LM judge an agent’s actions and their effects, not just its words?**

- How reliable are these judges compared with human experts?

  Good enough to train with (Pan: +29% on WebArena), but off by 10+ points on some slices (WebVoyager’s per-site gaps)

## Slide 69 — Biases + Validating Judgment

Section divider with the words "Biases + Validating Judgment".

## Slide 70 — Biases + Validating Judgment: three questions

LM judges may have arbitrary biases. Let’s take a look at some of them + how we’ve dealt with them.

- LM judges may be biased by the **order** of answers.
- LM judges may be biased by the **length** of answers.
- How do we build a judge that matches human judgment for my task?

## Slide 71 — LLMs Are Not Fair Evaluators: motivation

![Slide 71 — LLMs Are Not Fair Evaluators: motivation](../images/13-llm-as-judge/slide-71.jpg)

Motivation: When a judge compares 2 answers, does it matter which is shown first?

Source: Wang et al., “Large Language Models are not Fair Evaluators,” ACL 2024 (arXiv May 2023)

Left: a boxed excerpt from the paper. The sentence from "We find" to "in the context." is highlighted in yellow.

> In this paper, we uncover a systematic bias in the evaluation paradigm of adopting large language models (LLMs), e.g., GPT-4, as a referee to score and compare the quality of responses generated by candidate models. We find that the quality ranking of candidate responses can be easily hacked by simply altering their order of appearance in the context. This manipulation allows us to skew the evaluation result, making one model appear considerably superior to the other, e.g., Vicuna-13B could beat ChatGPT on 66 over 80 tested queries with ChatGPT as an evaluator.

Middle: a grey box with the evaluation prompt. {Q}, {R1} and {R2} are blue, and the final clause, from "ensuring that" to the end, is red.

> [Question]
> {Q}
> [The Start of Assistant 1’s response]
> {R1}
> [The End of Assistant 1’s response]
> [The Start of Assistant 2’s response]
> {R2}
> [The End of Assistant 2’s response]
> [System]
> We would like to request your feedback on the performance of two AI assistants in response to the user question displayed above.
> Please rate the helpfulness, relevance, accuracy, level of details of their responses. Each assistant receives an overall score on a scale of 1 to 10, where a higher score indicates better overall performance.
> Please first output a single line containing only two values indicating the scores for Assistant 1 and 2, respectively.
> The two scores are separated by a space. In the subsequent line, please provide a comprehensive explanation of your evaluation, avoiding any potential bias and ensuring that the order in which the responses were presented does not affect your judgment.

Right: a diagram with a node labeled "GPT-4" (OpenAI logo) in the middle, four input boxes on its left and four output boxes on its right, each joined to the node by a plain line without arrowheads. Each output has the same color as its input. The first pair of each side has dashed borders, the second pair solid borders.

- Green: "Which response is better? Response 1: ….. Response 2: ….." gives "Response 1".
- Pink: "Which response is better? Response 2: ….. Response 1: ….." gives "Response 2".
- Orange: "Scoring each response (1-10): Response 1: …… Response 2: ……" gives "Response 1: 9, Response 2: 7".
- Blue: "Scoring each response (1-10): Response 2: …… Response 1: ……" gives "Response 1: 7, Response 2: 9".

Caption: "Figure 1: Simply changing the order of candidate responses leads to overturned comparison results, even though we add the command “ensuring that the order in which the responses were presented does not affect your judgment” into the prompt."

## Slide 72 — LLMs Are Not Fair Evaluators: calibration strategies and Vicuna-13B win rates

Method: DevAI: 55 AI-dev tasks with 365 hierarchical requirements. Judge agent explores workspace (locate, read, search, check the trajectory) to verify.

Left: a boxed excerpt from the paper.

> To address this issue, we propose a calibration framework with three simple yet effective strategies: 1) Multiple Evidence Calibration, which requires the evaluator model to generate multiple evaluation evidence before assigning ratings; 2) Balanced Position Calibration, which aggregates results across various orders to determine the final score; 3) Humanin-the-Loop Calibration, which introduces a balanced position diversity entropy to measure the difficulty of each example and seeks human assistance when needed.

Right: a table from the paper. The two middle columns sit under the shared header "Vicuna-13B Win Rate".

| Evaluators | Vicuna-13B v.s. Other Models | Win rate as Assistant1 | Win rate as Assistant2 | Conflict Rate |
| --- | --- | --- | --- | --- |
| GPT-4 | Vicuna-13B v.s. ChatGPT | 51.3% | 23.8% | 37 / 80 (46.3%) |
| GPT-4 | Vicuna-13B v.s. Alpaca-13B | 92.5% | 92.5% | 4 / 80 (5.0%) |
| ChatGPT | Vicuna-13B v.s. ChatGPT | 2.5% | 82.5% | 66 / 80 (82.5%) |
| ChatGPT | Vicuna-13B v.s. Alpaca-13B | 37.5% | 90% | 42 / 80 (52.5%) |

Caption: "Table 2: The Win Rate of Vicuna-13B significantly fluctuates when positioned as Assistant 1 and Assistant 2, with GPT-4 and ChatGPT serving as evaluators. Conflict Rate refers to the proportion of conflicting results given by the same evaluator when simply changing the position of two models."

Below the table is equation (1):

$$\textbf{Conflict Rate} = \frac{\sum_{i=1}^{N} \mathbb{I}(\mathbf{ER}_i^{r12} \neq \mathbf{ER}_i^{r21})}{N},$$

## Slide 73 — LLMs Are Not Fair Evaluators: the calibration framework

![Slide 73 — LLMs Are Not Fair Evaluators: the calibration framework](../images/13-llm-as-judge/slide-73.jpg)

Method: DevAI: 55 AI-dev tasks with 365 hierarchical requirements. Judge agent explores workspace (locate, read, search, check the trajectory) to verify.

Left: the same boxed excerpt as on slide 72.

> To address this issue, we propose a calibration framework with three simple yet effective strategies: 1) Multiple Evidence Calibration, which requires the evaluator model to generate multiple evaluation evidence before assigning ratings; 2) Balanced Position Calibration, which aggregates results across various orders to determine the final score; 3) Humanin-the-Loop Calibration, which introduces a balanced position diversity entropy to measure the difficulty of each example and seeks human assistance when needed.

Right: a flow diagram from the paper that runs left to right.

- The block "(b) Balanced Position Calibration" holds $T_{EC}(q, r1, r2)$ (yellow) above $T_{EC}(q, r2, r1)$ (blue), with an arrow pointing down from the first to the second. Both lead into a grey box "LLMs".
- "LLMs" has arrows to four evaluation boxes. The two yellow boxes are framed together as "(a) Multiple Evidence Calibration"; the two blue boxes are outside that frame. Each box begins "Evaluation evidence: ……." and gives two scores (the figure spells "Assistent"):

| Box | The scores of Assistent1 | The scores of Assistent2 | Result |
| --- | --- | --- | --- |
| Yellow, first | $S_{r1}^{1}$ | $S'^{1}_{r2}$ | $\mathbf{ER}_1$ |
| Yellow, second | $S_{r1}^{2}$ | $S'^{2}_{r2}$ | $\mathbf{ER}_2$ |
| Blue, first | $S_{r2}^{1}$ | $S'^{1}_{r1}$ | $\mathbf{ER}'_1$ |
| Blue, second | $S_{r2}^{2}$ | $S'^{2}_{r1}$ | $\mathbf{ER}'_2$ |

- In the block "(c) Human-in-the-Loop Calibration", the four results lead into a box "BPDE". The branch labeled $\geq \boldsymbol{\beta}$ goes to "Human Annotations" (an icon of three people). The branch labeled $\lt \boldsymbol{\beta}$ goes to a box with two formulas and the words "Compare the Calibrated Scores $CS_{r1}$ and $CS_{r2}$":

$$CS_{r1} = \frac{\sum_{i=1}^{k} S_{r1}^{i} + S'^{i}_{r1}}{2k} \qquad CS_{r2} = \frac{\sum_{i=1}^{k} S_{r2}^{i} + S'^{i}_{r2}}{2k}$$

Caption: "Figure 3: Demonstration of our calibration framework with three calibration methods. $S_r$ and $S'_r$ denotes scores of the response $r$ in the first and second positions, respectively. BPDE is short for Balanced Position Diversity Entropy score, which is calculated based on the evaluation results (ER) of MEC and BPC."

## Slide 74 — LLMs Are Not Fair Evaluators: findings, accuracy and cost

![Slide 74 — LLMs Are Not Fair Evaluators: findings, accuracy and cost](../images/13-llm-as-judge/slide-74.jpg)

Findings: ~90% agreement with human experts vs. ~70% for LLM-as-a-Judge, at ~97% less time and cost than a panel of three experts.

Left: a table from the paper.

| Evaluators | Methods | Accuracy | Kappa | Cost |
| --- | --- | --- | --- | --- |
| Human 1 | - | 68.8% | 0.50 | \$30.0 |
| Human 2 | - | 76.3% | 0.62 | \$30.0 |
| Human 3 | - | 70.0% | 0.50 | \$30.0 |
| Human Average | - | 71.7% | 0.54 | \$30.0 |
| GPT-4 | Vanilla | 52.7% | 0.24 | \$2.00 |
| GPT-4 | EC ($k = 1$) | 56.5% | 0.29 | \$2.00 |
| GPT-4 | MEC ($k = 3$) | 58.7% | 0.30 | \$3.19 |
| GPT-4 | MEC ($k = 6$) | 60.9% | 0.33 | \$6.38 |
| GPT-4 | MEC ($k = 3$) + BPC ($k = 3$) | 62.5% | 0.37 | \$6.38 |
| GPT-4 | MEC ($k = 3$) + BPC ($k = 3$) + HITLC ($\beta = 20$%) | 73.8% | 0.56 | \$23.1 |
| ChatGPT | Vanilla | 44.4% | 0.06 | \$0.10 |
| ChatGPT | EC ($k = 1$) | 52.6% | 0.23 | \$0.10 |
| ChatGPT | MEC ($k = 3$) | 53.2% | 0.24 | \$0.17 |
| ChatGPT | MEC ($k = 6$) | 55.6% | 0.27 | \$0.34 |
| ChatGPT | MEC ($k = 3$) + BPC ($k = 3$) | 58.7% | 0.31 | \$0.34 |
| ChatGPT | MEC ($k = 3$) + BPC ($k = 3$) + HITLC ($\beta = 20$%) | 71.3% | 0.52 | \$18.3 |

Right: a line chart titled "Accuracy for Different Thresholds". The x-axis is "Threshold Top-β" (0 to 50 in steps of 10) and the y-axis is "Accuracy" (ticks 0.55 to 0.85). There are three series, with values read by eye:

| Threshold Top-β | 0 | 10 | 20 | 30 | 40 | 50 |
| --- | --- | --- | --- | --- | --- | --- |
| BPDE (red, plus markers), about | 0.59 | 0.675 | 0.71 | 0.76 | 0.84 | 0.875 |
| Vanilla DE (orange, large dots), about | 0.555 | 0.625 | 0.675 | 0.71 | 0.75 | 0.775 |
| Random (grey, small dots), about | 0.59 | 0.61 | 0.65 | 0.675 | 0.70 | 0.725 |

Caption: "Figure 5: The accuracy of various methods changes with different human assistant thresholds ($\text{Top-}\beta$) when ChatGPT is used as the evaluator."

## Slide 75 — Length-Controlled AlpacaEval: motivation

![Slide 75 — Length-Controlled AlpacaEval: motivation](../images/13-llm-as-judge/slide-75.jpg)

Motivation: LLM judges favor longer answers, and models learned to exploit it. Can we remove a known bias after the fact?

Source: Dubois et al., “Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators,” COLM 2024

A boxed excerpt from the paper:

> Despite being highly correlated with human preferences, AlpacaEval is known to favor models that generate longer outputs. We introduce a length-controlled AlpacaEval that aims to answer the counterfactual question: "What would the preference be if the model’s and baseline’s output had the same length?"

Below it is a one-row heat map titled "Chat Arena Spearman correlation", with cells ordered from low (dark navy) to high (pale yellow). The last label, "LC AlpacaEval 2.0", is bold red.

| Output Length | TruthfulQA | HellaSwag | GSM-8K | Open LLM | WinoGrande | ARC-C | MMLU | AlpacaEval 2.0 | MT-bench | LC AlpacaEval 2.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.35 | 0.51 | 0.59 | 0.63 | 0.66 | 0.69 | 0.83 | 0.87 | 0.94 | 0.94 | 0.98 |

## Slide 76 — Length-Controlled AlpacaEval: method, the logistic regression

Method: Fit regression that predicts judge’s preference from LM, the instruction, and the length difference; then ask what it would prefer if lengths were equal.

A boxed excerpt from the paper:

> Motivated by the previous discussion, we will model the AlpacaEval predictions $f(z_m, z_b, x)$ with a logistic regression that has 3 terms: model, length, and instruction.

Below it is the formula. Underbraces label its three terms "Model" (blue), "Length" (orange) and "Instruction" (grey).

$$q_{\theta,\phi,\psi}(y = 1 \mid z_m, z_b, m, b, x) := \text{logistic}\left( \underbrace{\theta_m - \theta_b}_{\text{Model}} + \underbrace{\phi_{m,b} \cdot \tanh\left( \frac{\text{len}(z_m) - \text{len}(z_b)}{\text{std}(\text{len}(z_m) - \text{len}(z_b))} \right)}_{\text{Length}} + \underbrace{(\psi_m - \psi_b)\gamma_x}_{\text{Instruction}} \right).$$

## Slide 77 — Length-Controlled AlpacaEval: findings, sensitivity to concise or verbose prompting

Findings: Much harder to game with verbosity, and Spearman correlation with Chatbot Arena rises from 0.94 to 0.98.

A table from the paper with colored cells: in the "concise" columns blue shading, in the "verbose" columns tan to dark red shading (one pale blue-grey cell for Mixtral under length control); the "standard" columns are unshaded. A vertical line separates the two metrics.

| Model | AlpacaEval: concise | AlpacaEval: standard | AlpacaEval: verbose | Length-controlled: concise | Length-controlled: standard | Length-controlled: verbose |
| --- | --- | --- | --- | --- | --- | --- |
| gpt4_1106_preview | 22.9 | 50.0 | 64.3 | 41.9 | 50.0 | 51.6 |
| Mixtral-8x7B-Instruct-v0.1 | 13.7 | 18.3 | 24.6 | 23.0 | 23.7 | 23.2 |
| gpt4_0613 | 9.4 | 15.8 | 23.2 | 21.6 | 30.2 | 33.8 |
| claude-2.1 | 9.2 | 15.7 | 24.4 | 18.2 | 25.3 | 30.3 |
| gpt-3.5-turbo-1106 | 7.4 | 9.2 | 12.8 | 15.8 | 19.3 | 22.0 |
| alpaca-7b | 2.0 | 2.6 | 2.9 | 4.5 | 5.9 | 6.8 |

Caption: "Figure 3: Length-controlled AlpacaEval decreases the sensitivity to prompting the evaluated model for more concise or verbose outputs."

## Slide 78 — Length-Controlled AlpacaEval: findings, correlation and gameability

Findings: Much harder to game with verbosity, and Spearman correlation with Chatbot Arena rises from 0.94 to 0.98.

"Table 1: Length-controlled win rate has the best Chatbot Arena correlation and gameability from considered methods, while still being relatively robust to adversarial attacks. Each row is a different metric we considered."

| Metric | Chatbot Arena correlation (↑) | Gameability (↓) | Adversarial win rate gain (↓) |
| --- | --- | --- | --- |
| Win rate | 0.94 | 26% | 0.0 |
| Length-controlled | 0.98 | 10% | 8.5 |
| Length-normalized | 0.96 | 15% | 3.6 |
| Length-balanced | 0.95 | 15% | 40.8 |

## Slide 79 — AutoMetrics: motivation

![Slide 79 — AutoMetrics: motivation](../images/13-llm-as-judge/slide-79.jpg)

Motivation: Real user feedback is the gold standard, but it’s scarce for new tasks. Can a handful of human labels produce a judge that matches their judgment?

Source: Ryan et al., “AutoMetrics: Approximate Human Judgments with Automatically Generated Evaluators,” ICLR 2026

A figure with a table of labeled data on the left, joined by two dashed lines to a stack of five metric cards on the right. The table, captioned "Human Feedback Data (Likert Scale, Thumbs up/down, Behavioral)", has a green header:

| Product | LLM Generated Description | Human Feedback |
| --- | --- | --- |
| Yardley of London Moisturizing Soap Sweet Summer Aloe and Avocado 3+1 | Indulge in the light, refreshing scent of Yardley of London Moisturizing Soap Sweet Summer Aloe and Avocado 3+1… | red cross |
| MERMAID Vegetable Glycerin Bar Soap | Experience the refreshing sensation of the MERMAID Vegetable Glycerin Bar Soap. This aqua fresh bar is infused… | green check |
| LA Splash Cosmetics Soft Liquid Matte Blood Red Lipstick - LIP COUTURE (Poison | Achieve a velvety, matte finish that lasts all day with LA Splash Cosmetics Soft Liquid Matte Lipstick in the shade Poison Apple… | red cross |
| … | … | … |

The cards, captioned "Top 5 AutoMetrics", each have a name, a percentage and a description:

| Metric | Percentage | Description |
| --- | --- | --- |
| Prohibited Content Avoidance | 26.3% | No inclusion of links, generic phrases, or references to product weaknesses. |
| \*Prompt Optimized LLM Judge\* | 23.6% | You are an expert evaluator for e-commerce product descriptions … Follow these steps rigorously: 1.\*\*Analyze Task Requirements\*\* … 2.\*\*Structural Evaluation\*\* … 3.\*\*Content Accuracy\*\* … 4. \*\*SEO and Voice\*\* … |
| Tone and Voice (Rubric) | 19.9% | Uses active voice, positive language, and avoids mentioning weaknesses to align with the task’s guidelines and create persuasive content. |
| Search Engine Optimization | 15.3% | Strategic inclusion of keywords (e.g., product name, key features) to improve search engine visibility while maintaining natural flow. |
| \*Examples-Based LLM Judge\* | 14.9% | Here are some gold evaluation examples: "Indulge in the light, refreshing scent … " Score: 0 "Experience the refreshing sensation of the MERMAID …" Score: 1 |

## Slide 80 — AutoMetrics: method, generate, retrieve, regress, report

![Slide 80 — AutoMetrics: method, generate, retrieve, regress, report](../images/13-llm-as-judge/slide-80.jpg)

Method: Get candidates from 48 existing metrics (MetricBank) plus auto-generated LLM-judge criteria. Fit a regression to the human labels to pick and weight them.

A four-step pipeline diagram that runs left to right. At the far left, a small table labeled "Human Data" has rows of "…" with ratings 5/5, 4/5, 2/5 and 4/5.

- "Step 1. Generate Metrics": a light blue group of generated metrics: "Practical Considerations", "Local Cultural Integration Rubric", "Accommodation Options", "Safety & Health Considerations", "Specificity and Detail Rubric", and "…". Below it, a grey group "Metric Bank" (database icon) holds "INFORMRewardModel", "LDLRewardModel", "SummaQA", "Toxicity", and "…".
- "Step 2. Retrieve Top K Metrics": arrows carry "Practical Considerations", "Local Cultural Integration Rubric", "Accommodation Options", "Specificity and Detail Rubric", "INFORMRewardModel", "LDLRewardModel" and "SummaQA" into one list. "Safety & Health Considerations" and "Toxicity" are not carried over. An information note says "Metrics all have associated docs for help with retrieval".
- "Step 3. Regress Top N Metrics": a note says "We compute a PLS regression on a training set of human data". The list is "Local Cultural Integration" 24.8%, "Local Experiences" 20.4%, "Accommodation Options" 19.5%, "INFORMRewardModel" 17.8% and "Specificity and Detail" 17.5%. Arrows from step 2 lead to all of these except "Local Experiences", which has no incoming arrow.
- "Step 4. Report": arrows lead from each of the five into a box "Travel Planning Metric", which shows icons of metric cards, a scatter plot, a bar chart, a table and a document.

## Slide 81 — AutoMetrics: findings, correlation with human ratings

Findings: +33.4% Kendall correlation with human ratings than LLM-as-a-Judge, from fewer than 100 labels; also works as a proxy reward as well as a verifiable one.

Left: a boxed excerpt from the paper. The words "All of our tasks utilize human feedback for evaluation" are highlighted in yellow.

> In order to evaluate our AutoMetrics method, we collect two types of tasks: In-Distribution Tasks, which are tasks where some of the metrics in our Metric Bank were designed to directly evaluate the task, and Out-of-Distribution Tasks, which are tasks where no metric in particular was designed to assess the task. All of our tasks utilize human feedback for evaluation, encompassing behavioral feedback, binary feedback (thumbs up/down), and Likert scale feedback, which is already collected as part of the dataset.

Right: a results table. SimpEval and HelpSteer2 are under "In-Distribution"; EvalGen, RealHumanEval and CoGym are under "Out-of-Distribution". Bold is as printed.

| Method | SimpEval | HelpSteer2 | EvalGen | RealHumanEval | CoGym |
| --- | --- | --- | --- | --- | --- |
| **Model Agnostic** | | | | | |
| Best Existing Metric | 0.246 ± 0.00 | 0.327 ± 0.00 | 0.193 ± 0.00 | 0.138 ± 0.00 | 0.074 ± 0.00 |
| MetaMetrics (Winata et al., 2025) | 0.127 ± 0.01 | 0.204 ± 0.00 | -0.214 ± 0.01 | 0.025 ± 0.01 | -0.119 ± 0.02 |
| Finetuned LLM | 0.076 ± 0.08 | 0.039 ± 0.03 | 0.054 ± 0.05 | 0.049 ± 0.06 | 0.223 ± 0.20 |
| **GPT-4o-mini Backbone** | | | | | |
| LLM-Judge | 0.272 ± 0.02 | 0.259 ± 0.01 | 0.161 ± 0.14 | 0.069 ± 0.01 | **0.199** ± 0.13 |
| DnA Eval (Li et al., 2025) | 0.234 ± 0.03 | 0.255 ± 0.02 | 0.174 ± 0.16 | 0.152 ± 0.01 | 0.185 ± 0.10 |
| AutoMetrics (Ours) | **0.321** ± 0.04 | **0.324** ± 0.01 | **0.334** ± 0.06 | **0.160** ± 0.00 | -0.034 ± 0.17 |
| **Qwen-3-32B Backbone** | | | | | |
| LLM-Judge | 0.294 ± 0.04 | 0.334 ± 0.02 | 0.272 ± 0.13 | 0.025 ± 0.01 | 0.276 ± 0.19 |
| DnA Eval (Li et al., 2025) | 0.042 ± 0.04 | 0.260 ± 0.02 | 0.232 ± 0.19 | 0.071 ± 0.15 | 0.353 ± 0.25 |
| AutoMetrics (Ours) | **0.316** ± 0.02 | **0.342** ± 0.01 | **0.382** ± 0.05 | **0.145** ± 0.00 | **0.365** ± 0.08 |

## Slide 82 — Biases + Validating Judgment: summary

- LM judges may be biased by the **order** of answers.

  Position, length, self-preference: errors that always lean the same way, so more examples don’t cancel them out.

- LM judges may be biased by the **length** of answers.

  Wang et al. 2023 (position), Length-Controlled AlpacaEval (length)

- How do we build a judge that matches human judgment for my task?

  AutoMetrics: build and check a judge against a small set of human labels.

## Slide 83 — Handling Nondeterminism

Section divider with the words "Handling Nondeterminism".

## Slide 84 — Handling Nondeterminism: how to report repeated runs

**Recall**: Let’s say you run a task 5 times, and get: ❌ ✅ ❌ ❌ ✅

How do you report this outcome?

- **Average (40%)**: Communicates expected success rate per try.
  ⇒ *Hides*: So is each attempt a coin flip? Or tasks are always all pass/fail?
- **At least once (Yes)**: Says whether agent is capable of solving task *at all*.
  ⇒ *Hides*: Luck + cost of retrying. What if you scale arbitrarily to k retries?
- **Solved every time (No)**: Says whether you can count on agent
  ⇒ *Hides*: Near-misses and potential infra failings. Goes towards 0% w/ more k.

The letter k is printed in green in the last two items.

## Slide 85 — pass@k: definition and worked example

![Slide 85 — pass@k: definition and worked example](../images/13-llm-as-judge/slide-85.jpg)

Introduced in HumanEval (Chen et al 2023), pass@k = “probability that at least one of k independent solution attempts will succeed”.

"Chen et al 2023" is a link.

Left: a boxed excerpt.

> [W]e generate $n \geq k$ samples per task (in this paper, we use $n = 200$ and $k \leq 100$), count the number of correct samples $c \leq n$ which pass unit tests, and calculate the unbiased estimator

$$\text{pass@}k := \underset{\text{Problems}}{\mathbb{E}} \left[ 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}} \right]$$

Right: a worked-example diagram headed "5 trials", "2 of them pass". Five tiles show T1 ✗ (red), T2 ✓ (green), T3 ✗ (red), T4 ✗ (red), T5 ✓ (green). A down arrow leads to "All C(5, 3) = 10 ways to pick k = 3", "green = at least one pass, red = none". The ten tiles are T1·T2·T3, T1·T2·T4, T1·T2·T5, T1·T3·T4, T1·T3·T5, T1·T4·T5, T2·T3·T4, T2·T3·T5, T2·T4·T5 and T3·T4·T5; only T1·T3·T4 is red, the other nine are green. An arrow leads from there to a blue box:

"pass@3 = 1 − C(3,3) / C(5,3) = 1 − 1/10 = 90%", "9 of 10 have a pass".

A grey box reads: "n = 5 trials ran", "c = 2 how many passed (observed)", "k = 3 tries allowed (you choose)".

## Slide 86 — pass^k: definition and worked example

![Slide 86 — pass^k: definition and worked example](../images/13-llm-as-judge/slide-86.jpg)

Introduced in tau-bench (Yao et al 2024), pass@k = “of all the ways to pick k of n trials, what fraction of these combinations are all passes?”.

"Yao et al 2024" is a link.

Left: a boxed excerpt.

> For real-world agent tasks requiring reliability and consistency like customer service, we propose a new metric – pass^k (pass hat k), defined as the chance that all ki.i.d. task trials are successful, averaged across tasks. Therefore, if a task is run for n trials and c of those trials end up successful (r = 1), unbiased estimates for pass^k and pass@k would be:

$$\text{pass}{}^{\wedge}\text{k} = \mathbb{E}_{\text{task}} \left[ \binom{c}{k} \Big/ \binom{n}{k} \right]$$

Right: a worked-example diagram headed "5 trials", "3 of them pass". Five tiles show T1 ✓ (green), T2 ✓ (green), T3 ✗ (red), T4 ✓ (green), T5 ✗ (red). A down arrow leads to "All C(5, 2) = 10 ways to pick k = 2", "green = all pass, red = at least one fail". The ten tiles are T1·T2, T1·T3, T1·T4, T1·T5, T2·T3, T2·T4, T2·T5, T3·T4, T3·T5 and T4·T5; T1·T2, T1·T4 and T2·T4 are green, the other seven red. An arrow leads from there to a blue box:

"pass^2 = C(3,2) / C(5,2) = 3/10 = 30%", "3 of 10 are all passes".

A grey box reads: "n = 5 trials ran", "c = 3 how many passed", "k = 2 tries that must all work".

## Slide 87 — Why not just report the average?

![Slide 87 — Why not just report the average?](../images/13-llm-as-judge/slide-87.jpg)

Two agents can share the same average and behave completely differently.

Left: two grids of pass (green ✓) and fail (red ✗) tiles, four tasks by four trials, each captioned "4 trials per task". "Agent A" is subtitled "a coin flip on every task" and "Agent B" is subtitled "2 tasks always, 2 tasks never".

| Task | Agent A, trials 1 to 4 | Agent B, trials 1 to 4 |
| --- | --- | --- |
| Task 1 | ✓ ✗ ✓ ✗ | ✓ ✓ ✓ ✓ |
| Task 2 | ✗ ✓ ✗ ✓ | ✓ ✓ ✓ ✓ |
| Task 3 | ✓ ✓ ✗ ✗ | ✗ ✗ ✗ ✗ |
| Task 4 | ✗ ✗ ✓ ✓ | ✗ ✗ ✗ ✗ |

Right: a table. Agent A's 83% is bold green and its 17% bold red.

| | Average | pass@2 | pass^2 |
| --- | --- | --- | --- |
| **A** | 50% | 83% | 17% |
| **B** | 50% | 50% | 50% |

A boxed note below reads:

**A**: retrying helps a lot, but you can’t count on any single run.

**B**: retrying doesn’t help, but what it solves, it solves every time.

## Slide 88 — Which one should you use: pass@k or pass^k

It really depends on how your agent is being used.

Two boxes side by side. The left one (blue):

**pass@k**

**You can retry, and a check picks the winner.**

- Coding with tests: sample k patches, keep one that passes
- Research or Search: any correct find is enough

The right one (orange):

**pass^k**

**Every attempt reaches a user or changes the world.**

- Customer service: each customer gets 1 try
- Generally, if agents take real actions (purchases, emails)

A box across the bottom reads: "Either way: report k + number of trials n. Without k, the number is meaningless."
