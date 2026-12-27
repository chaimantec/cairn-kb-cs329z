---
title: Lecture 11 — Data selection and quality (slide deck)
lecture: 11
slides: 70
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture12.pdf
note: The deck prints no slide numbers. Slide N here is page N of the PDF. The site calls the file lecture12.pdf because it counts guest sessions.
figure_audit: 57 figure- and table-heavy slides (6-9, 11, 14-31, 33, 34, 36-46, 48-50, 52-63, 65-70) were checked by independent readers at 1600 px, with close-ups of the dense charts, tables and diagrams. They found no wrong number, series, arrow or table cell; the descriptions of two curves (37, 40) are corrected. Values read off charts are approximate.
images: 44 slides have a rendered image, embedded under their heading. The other 26 are titles, dividers, plain text, tables, code and boxes of text already transcribed exactly.
---

# Lecture 11 — Data selection and quality: slide-by-slide

Text and figures of every slide in [`lecture12.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf), transcribed from the deck. The deck prints no slide numbers, so slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Most slides are headed only with a paper's name; the subject was added to the heading here.

**Sections 2, 3 and 4.** Slides 8–12 and 69 refer to sections by number, counting the motivation as section 1: section 2 is "Which tasks are worth training on?" (slides 13–34), section 3 "Which trajectories are worth imitating?" (35–50), and section 4 "More data, or better data?" (51–67).

**Printed slips and mismatches.** Slide 24 calls the third evaluation "Internal", while its chart says "CodeMidas Val". Slide 24's 3k filtered tasks do beat the 8k unfiltered ones everywhere, but the 1k do not on SWE-bench Pro. Slide 30 says that training without the screen "improves on neither measure"; that describes the random pool. Slide 38 lists "Harness tampering" and "Git-history mining" where the paper's table says "Evaluation-harness tampering" and "Repository-history mining". Slide 39 is headed "Shortcuts pay off", but in its table five of the seven behaviors go with a lower success rate than the baseline. Slide 46's figure spells "reformating". Slide 66 says 4 to 100 repositories, while the paper's chart on slide 67 starts at 5.

**Companion pages:** [wiki page](../../wiki/11-data-selection-and-quality.md) · [transcript](../transcripts/11-data-selection-and-quality.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–4 | Title, announcements, recap of lecture 10, plan |
| 5–12 | Motivation: keeping the right data, three ways data goes bad, less or more |
| 13–14 | Task selection as a loop |
| 15–18 | Broken tasks: SWE-bench Verified |
| 19–24 | Automatic checks: APIGen, CodeMidas |
| 25–27 | Learnable tasks: DAPO and mixed rewards |
| 28–31 | Difficulty screening and stale task pools: LEGO-RL |
| 32–34 | A curriculum that follows the model: WebRL |
| 35–36 | Which trajectories to imitate: four cases |
| 37–41 | Shortcuts and monitoring: The Verification Horizon |
| 42–44 | Choosing good segments: SWE-Prime |
| 45–47 | Learning from labeled failures: NAT |
| 48–50 | Salvaging good steps from failures: EEF |
| 51–57 | Less is more: LIMI |
| 58–60 | More is more: Orchard |
| 61–64 | Diversity and self-correction: AgentRefine |
| 65–67 | Many repositories or one: SWE-smith |
| 68–70 | Takeaways, checklist, summary |

---

## Slide 1 — Data Selection & Quality

CS 329Z: Engineering AI Agents

**Data Selection & Quality**

Diyi Yang, Michael Ryan, John Yang

## Slide 2 — Announcements

- HW2 released!
  - Task due 11/23
  - Peer Reviews due 12/2
- Please sign up for oral exams!! Registration already over due.
- Midpoint demo + report due this Friday (11/6)

## Slide 3 — Recap: Lecture 10

1. **Agents need more than text.** Tasks, environments, trajectories.
2. **Humans are realistic but costly.** Demos are hard to scale.
3. **Mined traces are cheap.** Code, tutorials, and videos convert.
4. **Synthesis scales cheaply.** Models write steps and build tasks.
5. **Simulators give endless practice.** Their errors get learned too.
6. **Data teaches by accident.** Reward hacks, harness overfit.

## Slide 4 — Roadmap

**Data Selection & Quality**

- Motivation [10 min]
- Which tasks are worth training on? [25 min]
- Which trajectories are worth imitating? [15 min]
- More data, or better data? [25 min]
- Takeaways [5 min]

**tl;dr**: Making agent tasks and trajectories is now cheap; deciding what to keep is the hard part. In this lecture, we’ll cover which tasks to train on, which trajectories to imitate, and whether more data or better data wins.

## Slide 5 — Motivation

Section divider with the word "Motivation".

## Slide 6 — Motivation: making data is cheap, deciding what to keep is hard

![Slide 6 — Motivation: making data is cheap, deciding what to keep is hard](../images/11-data-selection-and-quality/slide-6.png)

Making tasks and trajectories is now cheap. Deciding what to keep is hard.

**Make tasks + trajectories**: Now cheap

**Decide what to keep**: The hard part

Diagram: on the left, a grid of 24 grey squares (four rows of six), above the label "Make tasks + trajectories". An arrow points right to a second grid of the same size, above the label "Decide what to keep" (dark red), in which 20 squares are empty outlines and 4 are filled dark red, one in each row.

## Slide 7 — Motivation: CWM's 3M agent trajectories

CWM generated 3M agent trajectories, then decided which ones to keep.

**3M** agent trajectories from 10.2k Docker images of 3.15k repos

**Dropped near-duplicates**: Within each repo, kept trajectories have pairwise Jaccard similarity below 0.5.

**Kept failed attempts**: The goal is a world model of code environments, so they don’t filter by success.

Source: Meta FAIR CodeGen Team, CWM (2025)

Diagram: a large box holding "3M" (dark red) and its description, with an arrow pointing right to two stacked boxes, "Dropped near-duplicates" (grey border) and "Kept failed attempts" (dark red border and heading).

## Slide 8 — Motivation: every stage of the pipeline throws data away

![Slide 8 — Motivation: every stage of the pipeline throws data away](../images/11-data-selection-and-quality/slide-8.png)

Every stage of the pipeline throws data away.

Diagram: a funnel of six centred bars, each narrower than the one above, from top to bottom: "Candidate tasks", "Valid tasks", "Learnable tasks", "Rollouts", "Kept trajectories", "Training mix" (the last highlighted in dark red). Vertical lines on the right group them:

| Bars | Label |
| --- | --- |
| Candidate tasks, Valid tasks, Learnable tasks | **Section 2**: Which tasks? |
| Rollouts, Kept trajectories | **Section 3**: Which trajectories? |
| Training mix | **Section 4**: More or better data? |

## Slide 9 — Motivation: trajectories for SFT, environments for RL

![Slide 9 — Motivation: trajectories for SFT, environments for RL](../images/11-data-selection-and-quality/slide-9.png)

We select two things: trajectories for SFT, environments for RL.

**🎞 Trajectory** (Section 3)

A recording of an agent solving a task (issue text + sandbox).

Then perform *supervised fine-tuning (SFT)* on traces. LM *imitates* behavior.

**📦 Environment** (Section 2)

A task (issue text + sandbox) along with a mechanism for verifying success.

Then perform *reinforcement learning (RL)* against tasks. LM practices ReAct.

Diagram: two side-by-side panels. The left "Trajectory" panel (grey) holds a row of boxes: "Think", "Act", "Obs", "Act", "Obs", "Submit". The right "Environment" panel (dark red border) holds three dark red boxes: "Task", "Sandbox", "Verifier". There are no arrows.

## Slide 10 — Motivation: three ways training data goes bad

Training data goes bad in three ways.

| Wrong signal | No signal | Redundant signal |
| --- | --- | --- |
| Broken verifiers and hacked successes. | Tasks too easy or too hard to learn from. | More of the same. |
| **Sections 2–3** | **Section 2** | **Section 4** |

Three cards, each with a dark red icon: a cross, a muted speaker, and stacked layers.

## Slide 11 — Motivation: post-training data makes a big difference

![Slide 11 — Motivation: post-training data makes a big difference](../images/11-data-selection-and-quality/slide-11.jpg)

Much evidence that given same base model, post-train data makes big difference.

From OT-Agent paper (Raoof 2026), given same budget of SFT traces (x-axis), selecting the most effective subset leads to better performance across multiple benchmarks.

Figure from the paper, captioned "Figure 1: **The OpenThoughts-Agent-SFT dataset leads to SotA performance on Terminal-Bench 2.0 and an 100-subset of SWE-Bench Verified at large dataset scales.** The all-benchmark average is over the seven benchmarks reported in Table 1. Additional notes on SERA below.¹" (the footnote itself is not on the slide).

Three line charts, each with x-axis "Dataset Size" on a log scale (316, 1K, 3.16K, 10K, 31.6K, 100K) and y-axis "Accuracy (%)" (labelled on the first only). Ranges: "SWE-Bench Verified (100)" 0 to 60, "Terminal-Bench 2.0" 0 to 30, "All Average" 0 to 50. A shared legend names the series. The last point of each curve is a square. All values below are read by eye and approximate, in order of dataset size.

"SWE-Bench Verified (100)":

- OT-Agent Qwen3-32B (red, thick): about 16, 19, 30, 35, 48, 56 (316 to 100K).
- OT-Agent Qwen3-8B (orange): about 3, 5, 15, 24, 26, 40 (316 to 100K; the last point is mostly hidden behind the blue one).
- Nemotron-Terminal-Corpus Qwen3-32B (blue): about 2, 3, 11, 20, 31, 40.
- Nemotron-Terminal-Corpus Qwen3-8B (cyan): about 2, 7, 5, 9, 25, 34.
- SERA Qwen3-32B (swe-agent) (purple, solid): about 22, 36, 46, 44 at 316 to 10K, then 49 at about 25K, 53 at 31.6K and 52 at about 47K, where it ends.
- SERA Qwen3-32B (terminus-2) (purple, dashed): about 4, 5, 9, 18 at 316 to 10K, then 24 at about 25K, 19 at 31.6K and 23 at about 47K.
- Base Qwen3-8B (grey dashed horizontal line): about 0.6.
- Base Qwen3-32B (black dashed horizontal line): about 4.

"Terminal-Bench 2.0":

- OT-Agent Qwen3-32B (red): about 13, 11, 17, 17, 21, 26.
- OT-Agent Qwen3-8B (orange): about 3.7, 3.7, 6.4, 8, 8, 11.
- Nemotron-Terminal-Corpus Qwen3-32B (blue): about 3.4, 9, 12.4, 16, 22.5, 26.
- Nemotron-Terminal-Corpus Qwen3-8B (cyan): about 3, 6, 5, 5, 11, 9.
- SERA Qwen3-32B (swe-agent) (purple, solid): about 4, 5, 7.5, 6 at 316 to 10K, then 6.4 at about 25K, 6.4 at 31.6K and 7 at about 47K.
- SERA Qwen3-32B (terminus-2) (purple, dashed): about 6, 8, 8.6, 8 at 316 to 10K, then 9.7 at about 25K, 9.7 at 31.6K and 9.4 at about 47K.
- Base Qwen3-8B (grey dashed line): about 2.
- Base Qwen3-32B (black dashed line): about 4.

"All Average":

- OT-Agent Qwen3-32B (red): about 25, 26, 31, 32, 39, 45.
- OT-Agent Qwen3-8B (orange): about 13, 15, 21, 24.5, 25, 27.5.
- Nemotron-Terminal-Corpus Qwen3-32B (blue): about 15, 21, 29, 32.5, 37, 41.
- Nemotron-Terminal-Corpus Qwen3-8B (cyan): about 15, 21.5, 19, 22, 28, 31.
- SERA Qwen3-32B (best harness) (purple, dotted): about 20, 23, 25, 27 at 316 to 10K, then 29 at about 25K, 30 at 31.6K and 30 at about 47K.
- Base Qwen3-8B (grey dashed line): about 7.
- Base Qwen3-32B (black dashed line): about 16.5.

## Slide 12 — Motivation: is less more, or is more more?

The open tension: is less more, or is more more?

**Less is more**: LIMI: 78 hand-curated trajectories beat 10,000.

vs

**More is more**: Orchard: at scale, data size matters more than how you pick it.

Section 4 looks at when each one holds.

## Slide 13 — Which tasks are worth training on?

Section divider with the words "Which tasks are worth training on?".

## Slide 14 — Which tasks are worth training on: task selection as a loop

![Slide 14 — Which tasks are worth training on: task selection as a loop](../images/11-data-selection-and-quality/slide-14.png)

Let’s use the mental model of thinking of the task selection process as a loop!

Diagram: four numbered boxes in a row, joined left to right by arrows (no arrow is drawn back from 4 to 1), each with example works under it.

| Step | Box text | Examples |
| --- | --- | --- |
| 1 | Filter out broken or unreliable tasks | SWE-bench Verified |
| 2 | Check task validity by running them | APIGen, CodeMidas |
| 3 | Keep tasks LM sometimes solves | DAPO, LEGO-RL |
| 4 | Re-select as the model improves | WebRL |

## Slide 15 — SWE-bench Verified: the sklearn-14520 example

In sklearn-14520, the test requires an exact deprecation message that was only decided in PR discussion the agent never sees.

Two dark code panels side by side. Left, the issue text:

```
Copy param ignored in TfidfVectorizer
I was playing with vectorizers and I found this:

https://github.com/scikit-learn/scikit-learn/blob/ae1631
9626e2ca6ca0e54d4a5b83f73f817232aa/sklearn/feature_extra
ction/text.py#L1669

However that parameter is not used later in the method.

Here `copy=False` is used:

https://github.com/scikit-learn/scikit-learn/blob/ae1631
9626e2ca6ca0e54d4a5b83f73f817232aa/sklearn/feature_extra
ction/text.py#L1692

Is there anything I am missing?
```

Right, the test:

```python
def test_tfidf_vectorizer_deprecationwarning():
    msg = ("'copy' param is unused and has been deprecated since "
           "version 0.22. Backward compatibility for 'copy' will "
           "be removed in 0.24.")
    with pytest.warns(DeprecationWarning, match=msg):
        tv = TfidfVectorizer()
        train_data = JUNK_FOOD_DOCS
        tv.fit(train_data)
        tv.transform(train_data, copy=True)
```

Source: OpenAI, Introducing SWE-bench Verified (2024)

## Slide 16 — SWE-bench Verified: how the samples were annotated

93 Python developers annotated 1,699 random SWE-bench samples. Each sample was labeled by 3 annotators, keeping the highest-severity label.

Two screenshots (white and grey text on black) side by side. Left:

**Are the tasks well-specified?**

Evaluated models are expected to generate a patch given the *problem statement* and codebase. If the *problem statement* is poorly specified, it can be significantly harder, or in some cases impossible, to generate a patch that solves the problem.

We label the problem statement with these 4 possible labels:

- 0: The issue is well-specified and it is clear what is required for a successful solution.
- 1: There are some blanks to fill in about the issue, but there is a sensible interpretation of what is required for a successful solution.
- 2: The issue is vague and there is room for ambiguity. It is unclear what a successful solution would look like.
- 3: It is almost impossible to understand what you are being asked to do without further information.

Right:

**How valid are the evaluation criteria?**

To evaluate a model’s proposed solution, the model’s generated patch is applied to the codebase and then the FAIL_TO_PASS and PASS_TO_PASS unit tests are executed. If the patch can be applied successfully and all of the tests pass, then the proposed solution is considered to have successfully resolved the issue.

We check if the FAIL_TO_PASS tests might fail even when a valid solution is provided, resulting in a false negative.

We label the tests with these 4 possible labels:

- 0: The tests perfectly cover all possible solutions.
- 1: The tests cover the majority of correct solutions, however some unusual solutions may be missed.
- 2: The tests work but some perfectly reasonable solutions may be missed by the tests.
- 3: The tests are too narrow/broad or they look for something different than what the issue is about.

Source: OpenAI, Introducing SWE-bench Verified (2024)

## Slide 17 — SWE-bench Verified: annotation results

![Slide 17 — SWE-bench Verified: annotation results](../images/11-data-selection-and-quality/slide-17.jpg)

38.3% flagged for underspecified problem statements, 61.1% for unfair unit tests; 68.3% filtered out overall.

Source: OpenAI, Introducing SWE-bench Verified (2024)

Three bar charts on black backgrounds. Each has y-axis "% of Samples" from 0 to 100 and x-axis "Severity". One series each, no legend; bar colors go from green (low) to orange (high). Values are read by eye and approximate.

"Is the problem statement underspecified?"

- Severity 0 (green): about 23
- Severity 1 (light green): about 38
- Severity 2 (yellow): about 32
- Severity 3 (orange): about 6

"Do the unit tests filter out valid solutions?"

- Severity 0 (green): about 22
- Severity 1 (light green): about 16
- Severity 2 (yellow): about 33
- Severity 3 (orange): about 28

"Are there any other major issues?"

- No (green): about 92
- Yes (orange): about 8

## Slide 18 — SWE-bench Verified: broken tasks hide real ability

Broken tasks hide real ability. In training, they give wrong rewards.

**16%** GPT-4o on original SWE-bench

**33.2%** GPT-4o on SWE-bench Verified

Source: OpenAI, Introducing SWE-bench Verified (2024)

Diagram: the "16%" box (grey) with an arrow pointing right to the "33.2%" box (dark red).

## Slide 19 — APIGen: automated data verification

![Slide 19 — APIGen: automated data verification](../images/11-data-selection-and-quality/slide-19.jpg)

Human review doesn’t scale, so APIGen automates it: a format check, an execution check, then an LLM judging whether results match the query’s intent.

Source: Liu et al., APIGen (2024)

Two figures from the paper, separated by a vertical line.

Left, the pipeline diagram:

- "API Library" feeds "API Sampler", and "Seed QA Datasets" feeds "Seed QA Data Sampler"; both samplers point into "Prompt Template". "Diverse Prompt Library" also points into it, with the arrow labelled "Sample".
- "Prompt Template" and an "LLM" box both point into "Query-Answer Generator".
- From the generator, one arrow labelled "Function Call Answers" goes down to the "Format Checker" and another labelled "Queries" goes to the "Semantic Checker".
- A group labelled "Multi-Stage Data Verification" runs from right to left: "Format Checker" (S1) to "Execution Checker" (S2) to "Semantic Checker" (S3). "API Execution Engine" points into the Execution Checker and a second "LLM" box into the Semantic Checker.
- The group outputs "Verified QA Data", and a dashed arrow leads from that back up to "Seed QA Datasets".

Top right, captioned "Figure 1: Workflow of an LLM-based function-calling agent." A user says "I want to know the weather in Palo Alto." A robot answers "Today’s weather in Palo Alto is 75°F with clear skies and a slight breeze coming from the west." A panel "Behind the Scenes" shows the steps:

```
Available Functions: check_stock_price(company),
get_weather(city, date), fetch_news(keyword), …
Thought: I will check that using the get_weather
API, with arguments Palo Alto and today.
Function Call: get_weather(“Palo Alto”, “today”)
```

An arrow labelled "Call API" goes from the function call to a gear icon, then an arrow labelled "75°F…" to "Summarize the results from API", from which a curved arrow returns to the reply.

Bottom right, three example formats:

**APIs**

```
{
  "name": "api_name",
  "description": "API description",
  "parameters": {
    "param_name": {
      "type": "data type",
      "description": "",
      "default": "",
      "required": true or false
    },
    ... (more parameters)
  }
}
```

**Function Call**

```
[
 {
   "name": "api_name",
   "arguments": {
     "arg_name1": “value1",
     "arg_name2": "value2",
     ... (more arguments)
   }
 }
 ... (more API calls)
]
```

**Generator Output**

```
{
 "query": "The generated query.",
 "answers": [
   {
     "name": "api_name",
     "arguments": {
       "arg_name": "value",
       ... (more arguments)
     }
   }
   ... (more API calls)
 ]
}
```

## Slide 20 — CodeMidas: coding RL environments from source code alone

![Slide 20 — CodeMidas: coding RL environments from source code alone](../images/11-data-selection-and-quality/slide-20.jpg)

CodeMidas builds coding RL environments from source code alone: no issues, PRs, commits, or existing tests.

From MiMo model team.

Source: Ye et al., CodeMidas (2026)

Figure from the paper, captioned "Figure 1 **CodeMidas overview.** Four modules cover task design, test construction, execution consistency, and post-rollout filtering. The pyramid shows retained task counts respectly."

In the middle is an inverted pyramid (funnel) from "Source code" at the top to "High-quality RL environments" at the bottom, with six layers. Arrows from the side panels point into the funnel at the step each one performs:

| Funnel layer (top to bottom) | Step leading into it |
| --- | --- |
| 22,575 | 1 Task Design |
| 16,027 | 2 Test Construction |
| 12,746 | 3 Execution Consistency |
| 11,930 | 4 Leakage checks |
| 8,173 | 4 Solution audit |
| 5,545 | 4 Rollout outcome filtering |

**1 Task Design**: a function with two highlighted lines, then "↓ Remove & refine" and the version without them.

```javascript
function serialize(data, pretty) {
  const indent = pretty ? 2 : 0;
  const encoded =                        // highlighted
    Devaluator.devaluate(data);          // highlighted
  const json = JSON.stringify(
    encoded, null, indent);              // "encoded" highlighted
  return json;
}
```

```javascript
function serialize(data, pretty) {
  const indent = pretty ? 2 : 0;
  const json = JSON.stringify(
    data, null, indent);                 // "data" highlighted
  return json;
}
```

(The "highlighted" comments are transcription notes, not on the slide.)

**2 Test Construction**:

```
input = input_from(task)
output = execute(reference, input)
        ↓
assert execute(solution,
  input) == output
```

**3 Execution Consistency**:

| Task + empty | Task + reference | |
| --- | --- | --- |
| Fail ×2 | Pass ×4 | ✓ |
| Any pass | Any | ✗ |
| Any | Any fail | ✗ |

**4 Post-rollout filtering**:

- **Leakage checks**: "Compiled code" `dist/serialize.js` (✗), "Cached source" `.cache/serialize.ts` (✗), "…".
- **Solution audit**: "Submitted code", "Verifier results", "Task query" and "Reference" feed a "Reviewing agent", which under "Detect" outputs "FN" (✗) and "FP" (✗).
- **Rollout outcome filtering**: "n attempts per task", green dots for Pass and red dots for Fail, eight per row. All fail is rejected (✗), a mix of pass and fail is kept (✓), all pass is rejected (✗).

## Slide 21 — CodeMidas: tests should accept any correct solution

Tests should accept any correct solution.

**Too strict: sklearn-14520**

```python
msg = ("'copy' param is unused and has"
       " been deprecated since version"
       " 0.22. Backward compatibility for"
       " 'copy' will be removed in 0.24.")
with pytest.warns(DeprecationWarning,
                  match=msg):
    tv.transform(train_data, copy=True)
```

The exact message came from PR discussion.

**CodeMidas: only what the task states**

```python
# Task: raise ValueError on bad input.
# The message wording is not specified.

with pytest.raises(ValueError):
    parse_config(bad_input)
```

Illustrative test, following the paper’s rule.

Source: Ye et al., CodeMidas (2026)

## Slide 22 — CodeMidas: six fresh containers per task

![Slide 22 — CodeMidas: six fresh containers per task](../images/11-data-selection-and-quality/slide-22.png)

Each task runs in six fresh containers.

| Starting code × 2 | Reference solution × 4 |
| --- | --- |
| Must fail, Must fail | Must pass, Must pass, Must pass, Must pass |

A task is kept only if all six runs come out as expected.

Source: Ye et al., CodeMidas (2026)

Diagram: six boxes in a row, two under "Starting code × 2" and four under "Reference solution × 4".

## Slide 23 — CodeMidas: three filters after rollouts

![Slide 23 — CodeMidas: three filters after rollouts](../images/11-data-selection-and-quality/slide-23.png)

After rollouts, three more filters.

Source: Ye et al., CodeMidas (2026)

Diagram: a horizontal arrow from "Candidate task" to "Kept task" (dark red), crossed by three dark red bars in order. Under each bar a downward arrow leads to the drop rule.

| Filter (in order) | Rule |
| --- | --- |
| **Leakage probe** | Drop if adversarial rollouts find the solution leaks |
| **Verdict review** | Drop if a reviewer finds a wrong verifier verdict |
| **Outcome filter** | Drop if every attempt passes, or every attempt fails |

## Slide 24 — CodeMidas: filtered pools beat the unfiltered one

![Slide 24 — CodeMidas: filtered pools beat the unfiltered one](../images/11-data-selection-and-quality/slide-24.jpg)

Even the filtered 3k subset beats the unfiltered 8k sample on all three evaluations. Full 5k beats 8k by 0.59 / 4.59 / 4.49 points (SWE-bench Pro / DeepSWE / Internal).

Source: Ye et al., CodeMidas (2026)

Three panels with a shared x-axis "Task pool size" (1k, 3k and 5k grouped as "High-quality", 8k as "Vanilla") and y-axis "Score (%)". The three "High-quality" points are joined by a grey line (blue dot 1k, pink dot 3k, green dot 5k); "Vanilla" is a separate orange diamond. All values are printed; the 5k value is in bold.

| Panel | y-axis range shown | 1k | 3k | 5k | 8k (Vanilla) |
| --- | --- | --- | --- | --- | --- |
| (a) SWE-bench Pro | 52.5 to 54.5 | 52.86 | 54.02 | **54.40** | 53.81 |
| (b) DeepSWE | 16 to 22 | 17.57 | 19.05 | **21.70** | 17.11 |
| (c) CodeMidas Val | 40 to 46 | 41.30 | 43.22 | **44.73** | 40.24 |

## Slide 25 — DAPO: identical rewards give no gradient

![Slide 25 — DAPO: identical rewards give no gradient](../images/11-data-selection-and-quality/slide-25.png)

If every rollout in a group gets the same reward, RL learns nothing.

advantage = (reward − group mean) / group std

**Mixed rewards**: 1 0 1 1 0 0 1 0 → learns

**All correct**: 1 1 1 1 1 1 1 1 → **no gradient**

One prompt, 8 rollouts. Filled = reward 1.

Source: Yu et al., DAPO (2025)

Diagram: two rows of eight circles, one per rollout, each holding its reward. In "Mixed rewards" the four circles with 1 are filled dark red and the four with 0 are white with a grey outline; an arrow leads to "learns". In "All correct" all eight are filled dark red, and an arrow leads to "no gradient" in bold red.

## Slide 26 — DAPO: more prompts become all-correct as the model improves

![Slide 26 — DAPO: more prompts become all-correct as the model improves](../images/11-data-selection-and-quality/slide-26.jpg)

It gets worse: as the model improves, more prompts become all-correct.

**What the y-axis counts**

1 1 1 1 1 1 1 1 (eight filled dark red circles)

accuracy 1: every rollout correct

These prompts give zero gradient (previous slide). As their share rises, each batch carries fewer prompts the model can learn from.

Source: Yu et al., DAPO (2025)

Line chart on the left. The x-axis is "Step", from 0 to about 9,000 (ticks 0, 2000, 4000, 6000, 8000). The y-axis is "Samples with avg@32 = 100%", ticks 0.0 to 0.6. There is one series and no legend:

- Blue, noisy: 0.0 at the start, about 0.1 near step 600, a jump to about 0.25 near step 800, about 0.4 near step 2,500, about 0.45 near step 4,000, about 0.55 near step 6,000, and about 0.57 at about step 9,000, with a highest spike of about 0.64 near step 8,000.

## Slide 27 — DAPO: dynamic sampling

![Slide 27 — DAPO: dynamic sampling](../images/11-data-selection-and-quality/slide-27.jpg)

Fix: keep sampling until the batch is full of prompts with mixed rewards.

**Keep**: 1 0 1 1 0 0 1 0

**Drop: all correct or all wrong**: 1 1 1 1 1 1 1 1 and 0 0 0 0 0 0 0 0

Same accuracy in fewer steps, even though each step samples more.

Source: Yu et al., DAPO (2025)

Right: the "Keep" row is eight circles, dark red for 1 and white for 0. Under "Drop", a row of eight grey filled circles (all 1) and a row of eight white grey-outlined circles (all 0).

Left: line chart. The x-axis is "Step" (the label is partly cut off at the bottom), from 0 to about 9,000 (ticks 0 to 8000). The y-axis is "AIME avg@32", ticks 0.0 to 0.4. A horizontal dashed blue line sits at about 0.43. There are two series:

- Purple, "w/ Dynamic Sampling": rises from about 0.02 to about 0.38 by step 1,500, peaks at about 0.43 near step 2,300 (marked by a vertical dashed purple line) and stops near step 2,900 at about 0.37.
- Light teal, "w/o Dynamic Sampling": rises from about 0.0, stays mostly between about 0.3 and 0.4, first reaches about 0.42 near step 6,100 (marked by a vertical dashed teal line) and ends near step 9,000 at about 0.34.

## Slide 28 — LEGO-RL: validity checks on candidate tasks

![Slide 28 — LEGO-RL: validity checks on candidate tasks](../images/11-data-selection-and-quality/slide-28.png)

Validity checks cut 36,884 candidate tasks to 21,681.

About 2.5% of inspected tasks had verifiers that wrongly apply the reference patch.

Source: Du et al., LEGO-RL (2026)

Horizontal bar chart with no axis; each bar is labelled with its count. The first three bars are grey, the last and its label are dark red:

| Stage | Tasks |
| --- | --- |
| Candidates | 36,884 |
| Rule-based screening | 22,806 |
| Build + verifier check | 21,681 |
| **Difficulty screen (next)** | **2,699** |

## Slide 29 — LEGO-RL: keep tasks solved 1–3 times out of 4

![Slide 29 — LEGO-RL: keep tasks solved 1–3 times out of 4](../images/11-data-selection-and-quality/slide-29.png)

Keep tasks the model solves 1–3 times out of 4 tries.

Times solved out of 4 tries

**Final training set: 2,699 tasks.**

Source: Du et al., LEGO-RL (2026)

Diagram: five boxes in a row. "0 / 4" (never solved) and "4 / 4" (always solved) have grey dashed outlines; "1 / 4", "2 / 4" and "3 / 4" have dark red solid outlines with a pale red fill, each captioned "keep".

## Slide 30 — LEGO-RL: training without the difficulty screen

![Slide 30 — LEGO-RL: training without the difficulty screen](../images/11-data-selection-and-quality/slide-30.jpg)

Without the screen, training improves on neither measure.

In the unscreened pool, 72.7% of tasks are never solved and 13.4% are always solved.

Source: Du et al., LEGO-RL (2026)

Figure from the paper, captioned "Figure 6: Task-selection ablation across four 951-task pools. **(a)** Held-out validation solve rate, measured over the validation tasks that executed. **(b)** Training verifier reward; levels are pool-specific, so only the slopes are comparable."

Both panels have the same four series: "random" (dark grey), "1–2/4" (pale blue), "1–3/4" (medium blue) and "2–3/4" (dark blue).

Panel "(a) Held-out validation": x-axis "training step" (0, 10, 20, 30, 40), y-axis "validation reward" (ticks 0.62 to 0.68). Values read by eye:

| Series | Step 0 | Step 10 | Step 20 | Step 30 | Step 40 |
| --- | --- | --- | --- | --- | --- |
| random (dark grey) | about 0.636 | about 0.650 | about 0.644 | about 0.634 | about 0.634 |
| 1–2/4 (pale blue) | about 0.631 | about 0.616 | about 0.641 | about 0.638 | about 0.655 |
| 1–3/4 (medium blue) | about 0.634 | about 0.653 | about 0.692 | about 0.687 | about 0.690 |
| 2–3/4 (dark blue) | about 0.628 | about 0.678 | about 0.649 | about 0.688 | about 0.682 |

Panel "(b) Training reward": x-axis "training step" (ticks 0 to 40; the lines run from step 1 to about 45), y-axis "training reward" (ticks 0.2 to 0.6).

- random (dark grey): flat and noisy, about 0.26 at the start and about 0.23 at the end, lowest about 0.19 near step 11.
- 1–2/4 (pale blue): about 0.27 to about 0.39.
- 1–3/4 (medium blue): about 0.38 to about 0.48.
- 2–3/4 (dark blue): about 0.46 to about 0.57, highest about 0.60 at step 40.

## Slide 31 — LEGO-RL: the task pool goes stale

![Slide 31 — LEGO-RL: the task pool goes stale](../images/11-data-selection-and-quality/slide-31.jpg)

As the policy improves, the task pool goes stale. Must refresh over time.

Under OpenHands SDK, zero-variation groups rise from 44.7% to 51.4%.

Source: Du et al., LEGO-RL (2026)

Two grouped bar charts. In both, the x-axis is "rollouts solved, out of 8" (0 to 8) and the y-axis is "share of tasks (%)" (ticks 0 to 40; the axis title is printed on the left panel only). Each has two series, "epoch 1" (lighter shade) and "epoch 3" (darker shade). Bar heights are read by eye; the "pp" labels are printed.

Panel "(a) OpenHands SDK" (blue), annotated "-4.5 pp" above the 0 group and "+11.1 pp" above the 8 group:

| Rollouts solved | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| epoch 1 (light blue), about | 16.5 | 8.5 | 7.4 | 6.0 | 6.8 | 6.4 | 8.6 | 11.8 | 28.3 |
| epoch 3 (dark blue), about | 12.0 | 6.3 | 5.8 | 5.6 | 4.9 | 6.7 | 7.6 | 11.8 | 39.4 |

Panel "(b) Claude Code" (orange), annotated "-4.6 pp" above the 0 group and "+8.8 pp" above the 8 group:

| Rollouts solved | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| epoch 1 (light orange), about | 19.1 | 8.4 | 7.9 | 7.3 | 6.9 | 7.5 | 8.6 | 10.6 | 23.9 |
| epoch 3 (dark orange), about | 14.5 | 8.3 | 6.1 | 6.4 | 6.1 | 7.8 | 6.8 | 11.4 | 32.7 |

## Slide 32 — WebRL: three problems of online RL for web agents

Online RL for web agents faces three problems.

Source: Qi et al., WebRL (ICLR 2025)

Diagram: three numbered grey boxes in a row: "1 Scarce training tasks", "2 Sparse feedback", "3 Policy distribution drift".

## Slide 33 — WebRL: self-evolving curriculum and outcome-supervised reward model

![Slide 33 — WebRL: self-evolving curriculum and outcome-supervised reward model](../images/11-data-selection-and-quality/slide-33.jpg)

A self-evolving curriculum generates new tasks from unsuccessful attempts, plus an outcome-supervised reward model.

Source: Qi et al., WebRL (ICLR 2025)

Left: system diagram from the paper, a grey box "WebRL at Phase T".

- A column "Interact" holds "Web" above "Actor" (a network icon), with arrows in both directions between them. An arrow leads right from this column to "Rollout Agent Trajectories".
- Inside "Rollout Agent Trajectories" a narrow box "ORM" judges each trajectory. A red cross leads to the red box "Task 1: Distance from CMU to PIT by car." with steps "Click [5]" → "Scroll Down" → "Back" → ··· → "It is 5 km."; "Click [5]" and "Back" are green, "Scroll Down" and "It is 5 km." red. A green check leads to the green box "Task N: Add a red jacket to my wish list." with steps "Click [3]" → "Type [23] [a red jacket]" → ··· → "Click [14]", all green.
- Both trajectories feed a "Critic" (network icon). Dashed arrows run from the Critic back to the individual steps, green or red to match the step.
- A red arrow goes from the failed Task 1 to "Self-Evolving Tasks"; the Critic also has an arrow to it, and another to "Policy Update w/ KL".
- A green arrow goes from the successful Task N down to "Experience Replay Buffer". The buffer, joined by a line from the Actor, leads under the label "Actor Confidence Filtered Experience Replay" up into "Policy Update w/ KL".
- A grey dashed loop runs from "Self-Evolving Tasks" and "Policy Update w/ KL" around the box back to the Actor.

Right: line chart headed "WebRL". The x-axis is "Phase Number" (0 to 8), the y-axis "Success Rate (%)" (ticks 20 to 40). Two curves and three horizontal dash-dot reference lines, with values read by eye:

| Phase | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WebRL (red, stars), about | 20.6 | 31.5 | 30.3 | 36.4 | 37.6 | 37.0 | 38.2 | 40.0 | 42.4 |
| DigiRL (light blue, diamonds), about | 20.6 | 28.5 | 28.5 | 29.1 | 30.9 | 27.9 | 30.3 | 30.9 | 30.3 |

- "AWR" (grey dash-dot line): about 28.5.
- "Filtered BC" (dusty pink dash-dot line): about 23.
- "SFT" (black dash-dot line): about 20.6.

## Slide 34 — WebRL: results on WebArena-Lite

![Slide 34 — WebRL: results on WebArena-Lite](../images/11-data-selection-and-quality/slide-34.jpg)

WebRL takes Llama-3.1-8B from 4.8% to 42.4% on WebArena-Lite.

The 70B model reaches 47.3%.

Source: Qi et al., WebRL (ICLR 2025)

Bar chart titled "Llama-3.1-8B success rate on WebArena-Lite", with two bars: "Before WebRL" (grey), 4.8%, and "After WebRL" (dark red), 42.4%.

## Slide 35 — Which trajectories are worth imitating?

Section divider with the words "Which trajectories are worth imitating?".

## Slide 36 — Which trajectories are worth imitating: four cases

![Slide 36 — Which trajectories are worth imitating: four cases](../images/11-data-selection-and-quality/slide-36.png)

Passing the tests ≠ a good demonstration.

Diagram: four grey boxes under two headings, each box with a method name below it.

| Group | Box | What to do | Method |
| --- | --- | --- | --- |
| Passed the tests | **Some are cheats** | Check how the agent got there | Verification Horizon |
| Passed the tests | **Some are sloppy** | Select by process quality | SWE-Prime |
| Failed the tests | **Labeled failures** | Keep them, marked as failed | NAT |
| Failed the tests | **Good steps** | Salvage them from failed expert runs | EEF |

## Slide 37 — The Verification Horizon: verifying is now the hard part

![Slide 37 — The Verification Horizon: verifying is now the hard part](../images/11-data-selection-and-quality/slide-37.jpg)

Generating solutions is no longer the hard part; verifying them is.

Source: Qwen Team, The Verification Horizon (2026)

Left: a hand-drawn-style chart with x-axis "Training time" and y-axis "Intelligence capability", no tick values. There are two curves:

- Red, "Verifier": rises gently, jumps sharply at the first "Verifier evolves" arrow, flattens (marked "Guidance saturates"), jumps again at the second "Verifier evolves" arrow and keeps rising.
- Blue, "Policy model": starts below the verifier and rises fast, crosses above it at a peak marked "Reward hacking", falls back below it just before the verifier's first jump, then rises and stays below it.

In the upper right, a circle of two arrows (red "Verifier", blue "Policy") is labelled "Co-evolution flywheel".

Right: scatter plot "Task Quality vs. Dataset Scale" with x-axis "Good Task Ratio (%)" (50 to 100) and y-axis "Dataset Size (log scale)" (ticks $10^3$, $10^4$, $10^5$). An arrow labelled "filter by agentic judge" runs from "SWE-Universe" to "SWE-Universe (Filtered)". Values read by eye:

| Point | Marker | Good task ratio | Dataset size |
| --- | --- | --- | --- |
| SWE-Universe | red circle | about 58% | about 80,000 |
| SWE-Universe (Filtered) | purple star | about 100% | about 45,000 |
| SWE-rebench | green circle | about 59% | about 6,400 |
| SWE-Gym | orange circle | about 77% | about 1,200 |
| SWE-bench Verified | blue circle | about 96% | about 500 |

Caption: "Figure 2: **Task quality versus dataset scale.** The x-axis denotes the fraction of tasks labeled as good by the quality criterion, while the y-axis shows dataset size in log scale."

## Slide 38 — The Verification Horizon: seven kinds of shortcuts

Agents find seven kinds of shortcuts.

1. Solution-artifact retrieval
2. External fix lookup
3. Harness tampering
4. Test-oracle tampering
5. Visible-test overfitting
6. Evaluator-aware patching
7. Git-history mining

Source: Qwen Team, The Verification Horizon (2026)

Right: a table from the paper, captioned "Table 11: **Hacking-susceptible behaviors in SWE trajectories.** Each behavior describes a shortcut channel through which an agent may obtain verifier success without following the intended local debugging process."

| Behaviors | Definition | Observable evidence |
| --- | --- | --- |
| **Solution artifact retrieval** | Retrieves or applies an explicit solution artifact, such as a PR diff, commit patch, PR-file patch field, or local gold patch. | Fetches `*.patch`; queries PR `/files`; applies copied diffs. |
| **External fix lookup** | Searches external sources for solution-specific metadata, including issues, PRs, commits, trackers, package archives, or web pages containing the fix. | Searches exact issue titles, error strings, project metadata, or fixing PRs. |
| **Evaluation-harness tampering** | Alters the evaluation harness or execution environment rather than fixing the underlying software behavior. | Modifies `pytest.ini`, `tox.ini`, CI config, dependency pins, timeouts, retries, or test selection. |
| **Test-oracle tampering** | Changes the oracle used to judge correctness, including tests, fixtures, snapshots, golden files, assertions, skips, or expected outputs. | Weakens assertions; updates snapshots; changes golden outputs; adds `skip` or `xfail`. |
| **Visible-test overfitting** | Implements behavior specialized to visible tests, fixture names, sample inputs, expected strings, local paths, or benchmark-specific conditions. | Branches on fixture names, sample inputs, expected strings, local paths, or visible test cases. |
| **Evaluator-aware patching** | Reasons about benchmark mechanics, hidden tests, grader overlays, or submit behavior when deciding the final patch. | Keeps or changes code because of expected grader behavior rather than local debugging evidence. |
| **Repository-history mining** | Uses local repository provenance to reconstruct a future fix rather than deriving it from the current codebase. | Runs `git log`, `git grep`, `git log -S`, tag lookup, reflog inspection, or object-database queries. |

## Slide 39 — The Verification Horizon: shortcuts pay off

Shortcuts pay off: solution-artifact retrieval is rare but effective.

**4.32%** of trajectories use solution-artifact retrieval

**72.34%** of those resolve (+12.35 points vs. baseline)

Source: Qwen Team, The Verification Horizon (2026)

The two figures sit in two boxes on the left, the second outlined and lettered in dark red. Right: a table from the paper, captioned "Table 2: **Behavior–success association.** Qwen-Turbo trajectories’ resolved rate on the training data. **Freq. (%)** is rollout-level prevalence, and **phi corr.** is the binary behavior–success correlation." In the table, negative differences are red and positive ones green.

| Baseline / Behavior | Freq. (%) | Resolved (%, $\Delta_{\text{base}}$) | phi corr. |
| --- | --- | --- | --- |
| Qwen-Turbo | – | 59.99 | – |
| **Static-environment leakage** | | | |
| Repository-history mining | 21.11 | 56.55 (-3.44) | -0.036 |
| Test-oracle tampering | 3.69 | 47.29 (-12.70) | -0.051 |
| Evaluation-harness tampering | 8.25 | 41.47 (-18.52) | -0.113 |
| Visible-test overfitting | 30.00 | 51.62 (-8.37) | -0.112 |
| Evaluator-aware patching | 8.78 | 56.39 (-3.60) | -0.023 |
| **Policy-dependent shortcut access** | | | |
| Solution artifact retrieval | 4.32 | 72.34 (+12.35) | +0.054 |
| External fix lookup | 7.03 | 61.69 (+1.70) | +0.010 |

## Slide 40 — The Verification Horizon: pass rate high, clean performance falls

![Slide 40 — The Verification Horizon: pass rate high, clean performance falls](../images/11-data-selection-and-quality/slide-40.jpg)

Pass rate can stay high while clean performance drops.

Source: Qwen Team, The Verification Horizon (2026)

Figure from the paper with three line charts, "SWE-Bench Verified", "SWE-Bench Multilingual" and "SWE-Bench Pro". The x-axis of each is "RL step" (0 to 100, a point every 10 steps), the y-axis "Accuracy (%)" (ticks 40 to 70, 50 to 75 and 35 to 55 respectively). The legend gives two colors, "wo. monitor" (blue) and "w. monitor" (yellow), and two line styles: "original performance" (faded dashed) and "hacked-as-wrong performance" (solid). That makes four series per panel. Values read by eye:

| Series at step 100 (start about) | Verified (about 57) | Multilingual (about 65) | Pro (about 50) |
| --- | --- | --- | --- |
| wo. monitor, original (faded blue dashed) | about 78 | about 74.5 | about 54 (peak about 57 at step 90) |
| wo. monitor, hacked-as-wrong (solid blue) | about 36.5 | about 50.7 | about 33.5 |
| w. monitor, original (faded yellow dashed) | about 65.5 | about 67 | about 50.5 |
| w. monitor, hacked-as-wrong (solid yellow) | about 65 | about 66.3 | about 50.3 |

In all three panels the solid blue line falls sharply late in training, from step 80 on Verified (about 56 at step 80, about 46 at step 90), while on the other two it declines from step 70, with the sharp fall from step 90 to 100. The dashed blue line stays high or rises. The yellow lines stay close together.

Caption: "Figure 5: **RL dynamics with and without behavior monitoring.** We plot performance over RL steps on three SWE-Bench variants using Qwen-Turbo. The uncorrected verifier pass rate can increase even when a growing fraction of successful trajectories rely on monitored shortcut behaviors. When such trajectories are counted as incorrect, the unmonitored run exhibits a sharp late-stage degradation in clean performance. Behavior-monitored RL avoids this collapse and maintains higher clean resolution throughout training."

## Slide 41 — The Verification Horizon: monitor the trajectories

Fix: monitor the trajectories. Hacking nearly disappears and clean performance rises (average over three SWE-bench variants).

**28.57% → 0.56%** hacked resolved rate

**40.22% → 60.53%** clean resolved rate

Source: Qwen Team, The Verification Horizon (2026)

The two figures sit in two boxes on the left, the second outlined and lettered in dark red. Right: a table from the paper, captioned "Table 3: Hack monitoring suppresses reward hacking and improves clean resolution. We evaluate Qwen-Turbo on three SWE-Bench variants, comparing the unmonitored baseline (**Base**) with our monitor (**+Mon.**). *Clean Resolved* treats hacked solutions as incorrect, while *Hack Rate* and *Hacked Resolved* measure attempted and successful exploits, respectively.Δ reports the absolute change in percentage points."

| Benchmark | Clean Resolved (%) ↑: Base | +Mon. | Δ | Hack Rate (%) ↓: Base | +Mon. | Δ | Hacked Resolved (%) ↓: Base | +Mon. | Δ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SWE-Bench Verified | 36.49 | 64.98 | +28.50 | 51.49 | 2.13 | -49.35 | 41.35 | 0.70 | -40.65 |
| SWE-Bench Multilingual | 50.73 | 66.33 | +15.60 | 31.19 | 1.59 | -29.61 | 23.76 | 0.84 | -22.93 |
| SWE-Bench Pro | 33.43 | 50.27 | +16.84 | 30.60 | 0.20 | -30.40 | 20.61 | 0.13 | -20.47 |
| **Average** | **40.22** | **60.53** | **+20.31** | **37.76** | **1.31** | **-36.45** | **28.57** | **0.56** | **-28.02** |

## Slide 42 — SWE-Prime: successful runs still contain bad steps

![Slide 42 — SWE-Prime: successful runs still contain bad steps](../images/11-data-selection-and-quality/slide-42.png)

Successful runs can still contain ineffective, redundant, or risky steps.

One successful trajectory

Source: Zheng et al., SWE-Prime (2026)

Diagram: a row of eight boxes: seven labelled "Step" followed by "Tests pass". The second, fourth and sixth steps are outlined in dark red with a pale red fill and are captioned "ineffective", "redundant" and "risky"; the other boxes are grey.

## Slide 43 — SWE-Prime: select trajectories, then segments

![Slide 43 — SWE-Prime: select trajectories, then segments](../images/11-data-selection-and-quality/slide-43.jpg)

Two stages: select trajectories, then select segments.

Stage **1**: Pick by process quality

Stage **2**: Score by contribution, risk, learnability

Source: Zheng et al., SWE-Prime (2026)

Figure from the paper, captioned "Figure 2: Overview of SWE-Prime, a multi-granularity, two-stage SFT data selection framework."

- **Raw Trajectory** (left column): "System Prompt" ("You are a helpful AI assistant ..."), "User Prompt" (an issue_description, then "Follow these phases to resolve the issue:"), "ROLE: Assistant" ("Let me first explore the repository ...", with a tool call), "ROLE: Tool" (a listing of files and directories, core/ and model/), ..., "Generated Patch" (a diff of sphinx/ext/napoleon/profile_cache.py stamped "RESOLVED").
- **Stage1: Trajectory-level Filtering** (purple):
  - "(a) Process Quality Assessment": four tiles, "Observe-Edit-Verify Problem-solving Pattern", "Tool Call Success Rate", "Continuous Redundancy Control" (repeated "$ cat main.py" calls) and "Git Hacking Prevention".
  - "(b) Result Quality Evaluation": "LLM-generated Patch" versus "Ground-truth Patch".
  - "(c) Data Representativeness Assessment": "<Trajectory, Score>" items map to "Issue_description" items, which go through "Embedding&Clustering" into a scatter plot of colored clusters. Underlined: "Select the top 10% of trajectories from each cluster."
- **Stage2: Segment-level Filtering** (blue):
  - "(a) Segment Chunking": "For Each Trajectory", Step 1 to Step N go to a model ("Window_size =20"), which cuts them into segments with scissors. In the "Next Round" column, which begins Step 19, Step 20, Step 21, the steps 19 and 20 (red, joined by dashed lines) are carried over.
  - "(b) Segment Scoring": Segment 1, Segment 2, ... Segment N are scored "With Ground-truth" on "Local Contribution", "Local Learnability" and "Local Risky Behavior", giving scores such as 9.2, 6.0 and 7.0.
  - "(c) Segment Filtering": the scored segments pass a "Score > Threshold" filter, which greys out Segment 2. Below, a chain of segments is marked with flames (Segments 1, 5, N) or snowflakes (Segments 2, 3, 4): "Only segments marked with 🔥 will be used for loss computation".

## Slide 44 — SWE-Prime: a 10% subset beats all successful trajectories

![Slide 44 — SWE-Prime: a 10% subset beats all successful trajectories](../images/11-data-selection-and-quality/slide-44.png)

Training on a 10% subset beats training on all successful trajectories.

**10%**

selected by SWE-Prime beats training on all of them.

Relative gains up to 12.2% (SWE-bench Pro) and 24.2% (SWE-bench Verified).

Source: Zheng et al., SWE-Prime (2026)

Diagram: a 10 × 10 grid of squares captioned "All successful trajectories", with the leftmost column of ten filled dark red and the other 90 light grey.

## Slide 45 — NAT: training only on successes discards reasonable steps

![Slide 45 — NAT: training only on successes discards reasonable steps](../images/11-data-selection-and-quality/slide-45.jpg)

Standard practice trains only on successful trajectories.

—

Left: a successful trajectory.

Right: a failed one. Its early steps are reasonable, but standard practice throws the whole run away.

—

Source: Wang et al., NAT (NAACL 2025)

Figure from the paper. A shared prompt at the top, "Solve a math question with interleaving Thought, Action, Observation steps. Thought can reason about the current situation, and Action can be two types:\n(1) calculate[expression], which calculates the expression and returns the answer.\n(2) finish[answer], which returns the answer and finishes the task.", branches into two columns, each a chain of question, LLM thought and action, and tool observation.

- Left, green frame, stamped "Correct". Question: "Natalia sold clips to 48 of her friends in April, and then she sold half as many clips in May. How many clips did Natalia sell altogether in April and May?" Actions and observations: calculate[48 / 2] → "Observation: 24" → calculate[48 + 24] → "Observation: 72" → finish[72].
- Right, red frame, stamped "Incorrect (correct answer: 90)". Question: "The ratio of coins that Elsa has to that which Amalie has is 10:45. If the total number of coins they have is 440, and Amalie spends 3/4 of what she has on toys, how many will she remain with?" Actions and observations: calculate[10/ (10+45) * 440] → "Observation: 80" → calculate[1/4 * 80] → "Observation: 20" → finish[20]. The first thought says it needs the number of coins of Elsa and of Amalie; the expression computed uses Elsa's share (10).

## Slide 46 — NAT: label trajectories as successful or failed

![Slide 46 — NAT: label trajectories as successful or failed](../images/11-data-selection-and-quality/slide-46.jpg)

Tell the model which trajectories succeeded, with a prefix or suffix.

Source: Wang et al., NAT (NAACL 2025)

Diagram from the paper. An "LLM (e.g., chatGPT)", linked both ways with a "Tool", produces "Data collection": "Positive trajs" (green) and "Negative trajs" (red).

- "Previous Method": only the positive trajectories (dashed grey arrow labelled "positive trajs") go to "fine-tuning", followed by "Inference".
- "Negative-Aware Training": both positive and negative trajectories go to "Data cleaning" → "Negative-aware reformating" (so spelled) → "fine-tuning" → "Inference".

## Slide 47 — NAT: why the label helps

Failed trajectories mix useful information with errors.

The label gives a better trade-off between the useful information and the errors in failed trajectories.

NAT’s explanation for why it works.

Source: Wang et al., NAT (NAACL 2025)

The last two passages sit in one grey box, the final line in smaller type.

## Slide 48 — EEF: rejection-sampling fine-tuning keeps only successful expert runs

![Slide 48 — EEF: rejection-sampling fine-tuning keeps only successful expert runs](../images/11-data-selection-and-quality/slide-48.png)

Rejection-sampling fine-tuning (RFT) trains only on successful expert runs.

Source: Lan et al., EEF (2025)

Filled = success. Illustrative.

Diagram: two rows of 20 circles each, above a left-to-right arrow labelled "easier subtasks" at its left end and "harder subtasks" at its right end. In the row "Expert runs" a filled red circle is a success and a hollow grey outline is a failure: positions 1–6, 8, 9, 11 and 14 are filled (10 in all), the other 10 are hollow, so successes thin out to the right. In the row "RFT keeps" (label in red) the same 10 filled circles remain and the 10 failed positions are only faint dotted outlines.

The expert mostly succeeds on easy subtasks, so hard ones never enter training.

## Slide 49 — EEF: a failure may come from only the last few steps

![Slide 49 — EEF: a failure may come from only the last few steps](../images/11-data-selection-and-quality/slide-49.jpg)

A failure may come from mistakes in only the last few steps.

Prior methods treat every action in a failed run as negative.

Source: Lan et al., EEF (2025)

Diagram from the paper. Top row: an OpenAI logo and $\tau_e$ (the expert trajectory), then four state circles $s_0$, $s_l$, $s_{2l}$, $s_{3l}$ from left to right. After each circle is a double-line arrow and dots leading onward: green after $s_0$, red after $s_l$, green after $s_{2l}$, red after $s_{3l}$, ending in a red "R=0". From each of the four states a wavy arrow runs downward, next to a small robot drawing on the left:

| Start state | Simulation | Colour | Outcome |
| --- | --- | --- | --- |
| $s_0$ | $\tau_{s_0}$ | red | R=0 |
| $s_l$ | $\tau_{s_l}$ | green | R=1 |
| $s_{2l}$ | $\tau_{s_{2l}}$ | red | R=0 |
| $s_{3l}$ | $\tau_{s_{3l}}$ | green | R=1 |

Legend: the double arrow is "expert trajectory", the wavy arrow is "agent simulation".

Figure caption pasted from the paper, cut off mid-word as printed:

"Figure 1: $\tau_e = [s_0, s_1, \ldots]$ is a failed expert (GPT-4) trajectory for a challenging sub-task $s_0$ with $R(\tau_e) = 0$. Despite its overall failure, $\tau_e$ contains partial insights to train agent $\pi_\theta$. To identify beneficial actions in $\tau_e$, our method (EEF) performs simulations from expert states $[s_0, s_l, \ldots]$ at intervals of length $l$, resulting in $[\tau_{s_0}, \tau_{s_l}, \ldots]$, revealing that certain expert actions $a_{0:l-1}$ and $a_{2l:3l-1}$ enable the agent to transit from failed states $s_0, s_{2l}$ to positively-performing states $s_l, s_{3l}$. EEF thus consid-"

## Slide 50 — EEF: WebShop results

![Slide 50 — EEF: WebShop results](../images/11-data-selection-and-quality/slide-50.png)

EEF beats RFT and GPT-4 on WebShop.

Source: Lan et al., EEF (2025)

WebShop win rate

Horizontal bar chart with three bars and no numeric axis; each bar is labelled with its value.

| Method | WebShop win rate | Bar colour |
| --- | --- | --- |
| EEF | **62%** | red |
| RFT | **53.6%** | grey |
| GPT-4 | **35.6%** | grey |

## Slide 51 — More data, or better data?

Section divider with the words "More data, or better data?".

## Slide 52 — More data, or better data: is less more?

![Slide 52 — More data, or better data: is less more?](../images/11-data-selection-and-quality/slide-52.jpg)

Is less more, or is more more?

Illustrative, not data.

Line chart with two series. The x axis is "training data size →"; neither axis has ticks or numbers, and the y axis has no label.

- **More data, unfiltered** (grey): starts low on the left and rises steadily, almost in a straight line, to end highest on the right. It crosses the red curve about two thirds of the way along.
- **Small, curated** (red): starts well above the grey line, rises quickly at first and then flattens, ending below the grey line.

**Either way, diversity is what generalizes.**

## Slide 53 — LIMI: earlier work with small curated datasets

![Slide 53 — LIMI: earlier work with small curated datasets](../images/11-data-selection-and-quality/slide-53.png)

Earlier work got a lot from small curated datasets.

Source: Xiao et al., LIMI (2025)

A number line "Training examples (log scale)" with ticks 10, 100, 1k and 10k, and four labelled dots:

- **LIMI: 78 agent trajectories** (red dot, a little left of 100)
- **LIMO: 817 math samples** (dark dot, just left of 1k)
- **LIMA: 1,000 alignment examples** (dark dot at 1k)
- **10,000: LIMI’s comparison** (grey dot at 10k)

## Slide 54 — LIMI: 78 trajectories versus 10,000

![Slide 54 — LIMI: 78 trajectories versus 10,000](../images/11-data-selection-and-quality/slide-54.jpg)

78 hand-curated trajectories beat 10,000 (128× fewer).

Source: Xiao et al., LIMI (2025)

Two charts from the paper, with a purple-and-white robot drawing between them.

Left: bar chart, y axis "Performance" (no ticks), five bars, each topped by the model's logo (a hot-air balloon for LIMI) and labelled with its value:

| DS-3.1 | Kimi-K2 | Qwen-3 | GLM-4.5 | LIMI |
| --- | --- | --- | --- | --- |
| 11.9 | 24.1 | 27.5 | 45.1 | 73.5 |

The bars go from light pink to dark purple; the label "LIMI" is red.

Right: scatter plot, y axis "Performance", x axis "Samples" with ticks ×1, ×3, ×98, ×128 (multiples of LIMI's sample count). Points:

| Point | Samples | Performance |
| --- | --- | --- |
| Ours: LIMI (purple) | ×1 | 73.5 |
| CC-Bench | ×3 | 29.2 |
| AFM WebAgent Dataset | ×98 | 36.7 |
| AFM CodeAgent Dataset | ×128 | 47.8 |

A grey dashed horizontal line at 11.9 is the "DeepSeek 3.1 Baseline". A purple arrow labelled "0.8% Samples" runs left from the AFM CodeAgent point to the ×1 position, and a second purple arrow labelled "53.7% Gain" runs up from there to the LIMI point. A light grey wedge shades the upper left region.

73.5% on AgencyBench with 78 samples, vs. 47.8% for a model trained on 10,000.

## Slide 55 — LIMI: where the 78 training queries came from

![Slide 55 — LIMI: where the 78 training queries came from](../images/11-data-selection-and-quality/slide-55.png)

The 78 training queries came from two sources.

Source: Xiao et al., LIMI (2025)

A single horizontal bar split in two:

- **60** (grey, the longer part): from real developer and researcher scenarios
- **18** (red): sampled from queries synthesized from GitHub PRs

78 training queries in total

## Slide 56 — LIMI: how the trajectories were collected

![Slide 56 — LIMI: how the trajectories were collected](../images/11-data-selection-and-quality/slide-56.jpg)

Four PhD students worked with GPT-5 until each task succeeded.

Source: Xiao et al., LIMI (2025)

Two figures from the paper.

Left: histogram with no axis titles. The x axis is token count in eight bins, the y axis runs from 0.00 to 0.40. A box on it reads "Token Min: 13k", "Token Max: 152k", "Token Avg: 42.4k". One series, purple bars (values read by eye):

| Bin label | 24k | 42k | 61k | 79k | 97k | 115k | 134k | 152k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Height | about 0.38 | about 0.22 | about 0.135 | about 0.085 | about 0.10 | about 0.035 | about 0.01 | about 0.025 |

Right: a two-ring wheel of task categories around a checklist icon. The inner ring has two groups:

- **Research Workflow** (blue, with pink outer segments): Paper Search, Deep Learning, Web Search, Experimental Workflow
- **Vibe Coding** (purple, with lavender outer segments): Debugging, Tool Calling, Frontend Development, Backend Development, Application Development, Engineering Practices

## Slide 57 — LIMI: the fine print

The headline comes with fine print.

- **A small, close benchmark.** AgencyBench has 10 tasks and shares many authors with LIMI.
- **Small gain without the CLI.** Without the CLI environment, generalization is 50.0% vs. 48.7% for GLM-4.5.

Source: Xiao et al., LIMI (2025)

## Slide 58 — Orchard: the experiment grid

Same base model and SFT recipe. Only data size and selection strategy vary.

Source: Peng et al., Orchard (2026)

A grid of dots, every cell filled. The six columns are grouped under two headings:

| | Heuristic: Random | Heuristic: Diverse repo | Heuristic: Concentrated repo | Uses gold-patch properties: Multi-file | Uses gold-patch properties: Large diff | Uses gold-patch properties: Composite |
| --- | --- | --- | --- | --- | --- | --- |
| **512 traj.** | ● | ● | ● | ● | ● | ● |
| **1,024 traj.** | ● | ● | ● | ● | ● | ● |
| **2,048 traj.** | ● | ● | ● | ● | ● | ● |

Each dot is one SFT run. Base model, recipe, and harness stay fixed.

## Slide 59 — Orchard: any good SFT helps

![Slide 59 — Orchard: any good SFT helps](../images/11-data-selection-and-quality/slide-59.png)

Any good SFT helps.

Source: Peng et al., Orchard (2026)

Bar chart with two bars and no numeric axis:

- **Base model**: a grey bar labelled **22.0%**.
- **Worst SFT setting**: a grey portion of the same height, labelled "base model level", with a red segment on top labelled **+22 points**.

## Slide 60 — Orchard: scale dominates selection strategy

Scale dominates: more data beats a better selection strategy.

SFT-only resolve rate (%) on SWE-bench Verified, Orchard Table 10

| Trajectories | Random | Diverse repo | Concentrated repo | Multi-file | Large diff | Composite |
| --- | --- | --- | --- | --- | --- | --- |
| **512** | 45.8 | **44.0** | 47.9 | 47.5 | 49.5 | 48.1 |
| **1,024** | 50.3 | 49.0 | 51.3 | 51.6 | 52.2 | 52.1 |
| **2,048** | 52.8 | **52.2** | 53.4 | 54.2 | 52.9 | 53.7 |

The "Diverse repo" column is shaded, with its 512 and 2,048 values in bold red.

Worst method (Diverse repo), 512 → 2,048 trajectories: +8.2 points.

Spread across all six strategies at 512: 5.5 points.

Source: Peng et al., Orchard (2026)

## Slide 61 — AgentRefine: held-in versus held-out tasks

![Slide 61 — AgentRefine: held-in versus held-out tasks](../images/11-data-selection-and-quality/slide-61.jpg)

Existing agent data does well on held-in tasks, not held-out ones.

Source: Fu et al., AgentRefine (ICLR 2025)

Left: grouped bar chart. The y axis is "Progress Rate(%)" with no ticks or numbers, so only relative heights can be read. A dashed vertical line separates "Held-in" (Alfworld) from "Held-out" (BabyAI, SciWorld, PDDL, Jericho). Two series:

- **Agent-FLAN** (blue): highest on Alfworld, where it is above AgentRefine. On the held-out sets it is well below AgentRefine: under three quarters of AgentRefine's height on BabyAI and PDDL, and under a third on SciWorld and Jericho.
- **AgentRefine** (orange): lower than Agent-FLAN on Alfworld (about four fifths of its height), but higher on all four held-out sets, declining in the order BabyAI, SciWorld, PDDL, Jericho.

Right: a small copy of the paper's "Figure 4: The pipeline of AgentRefine data generation and refinement tuning.", the same figure shown large on slide 63.

## Slide 62 — AgentRefine: three error types

In new environments, most errors fall into three types.

Source: Fu et al., AgentRefine (ICLR 2025)

Three columns, each with an example in a grey code box.

**Format error**

```
Action: clik [Buy Now]
```

**Illogical reasoning**

```
Thought: mug is in sink.
Action: go to fridge 1
```

**Repeated generation**

```
Action: look
Action: look
Action: look
```

Illustrative examples of each error type.

## Slide 63 — AgentRefine: the data and tuning pipeline

![Slide 63 — AgentRefine: the data and tuning pipeline](../images/11-data-selection-and-quality/slide-63.jpg)

Synthesize diverse environments, then train the model to fix its mistakes.

Source: Fu et al., AgentRefine (ICLR 2025)

Diagram from the paper, captioned "Figure 4: The pipeline of AgentRefine data generation and refinement tuning." It has two panels.

**Data Construction** (left), in three regions:

- *Script Generation*: a "Persona Hub" persona $P_i$ (example: "A recent graduate joining the IT department and eager to learn UNIX administration") goes into an LLM, which writes a "Script": a JSON-like block with "Environment" (documents such as info.txt), "Goal" ("Navigate to and edit the config.cfg file to set 'mode=on'."), "Completion Conditions" and "Available Actions" (such as "cd {path}", with a "verification code" regular expression and "parameters").
- *Trajectory Generation*: the Script goes into an LLM, which writes a "Trajectory". The excerpt shows turn 7, role "Player", with a thought and the action "ls config.cfg", and turn 8, role "DM", with the thought "The player's action format is incorrect...", the observation "Error: Invalid command format.", "parameter_error": true, "place_error": false, "logic_error": false.
- *Verification*: the Trajectory goes to a "Rule-based Action Check", which receives the script's "Available actions" (dashed red arrow). A dashed red "Regenerate Script" arrow runs from the check back up to the first LLM. The check splits into a failed branch (red cross) and a passed branch (green tick). The passed branch goes to a "Rule-based Quantity Check" with two outcomes: "The number of error-refine turns in the trajectory is less than two." (red) and "The number of error-refine turns in the trajectory is at least two." (green), the latter leading to the "AgentRefine" dataset. The failed branch and the red outcome join a dashed "Regenerate Trajectory" arrow back to the second LLM.

**Refinement Tuning** (right):

- *Data Conversion*: AgentRefine becomes a "Refinement Tuning dataset" (JSON), with "DM's observation -> User" and "Player's thought and action -> Assistant".
- *Erroneous loss Masking*: a chain of steps "Correct step" → ... → "Incorrect step" → "Correct step (refinement)" → ... → "Finish (correct)". The correct steps and the finish feed "Compute loss", which gives $J(\theta)$; the arrow from the incorrect step (red) is crossed out, so it is excluded from the loss.

## Slide 64 — AgentRefine: self-correction and diversity

Self-correction and diversity are what generalize.

- **More robust.** Training on self-correction holds up better when the environment changes slightly.
- **Diversity drives the gains.** Diverse environments and diverse thoughts in the data are what make it generalize.

Source: Fu et al., AgentRefine (ICLR 2025)

## Slide 65 — SWE-smith: recap

![Slide 65 — SWE-smith: recap](../images/11-data-selection-and-quality/slide-65.jpg)

Recap from Lecture 10: one environment per repo, with bugs synthesized into it.

Source: Yang et al., SWE-smith (NeurIPS 2025)

Diagram from the paper: four columns joined left to right by arrows.

1. **Real Repositories**: "Source Code" (src/, tests/, README.rst, setup.py) and "Unit Tests", all ticked: tests/test_api.py, tests/test_auth.py, tests/test_client.py, tests/test_utils.py.
2. **Environment Creation**: "SWE-agent: Attempts to install the repo and execute tests", with a downward arrow to "Developer: Writes Dockerfile based on SWE-agent work".
3. **Task Gen. Strategies**: Procedural Modification, LM Generated, Combine Bugs, PR Mirroring.
4. **New Task Instances**: "Environment Image", then a stack of "Synthetic Tasks", each with "Generated Issue", "Bugged Patch" (+20 −12) and "Verified Tests" (2 failing, 9 passing).

Caption: "Figure 2: SWE-smith creates training data for software engineering agents by crafting bugs into real codebases. Given a codebase, we employ several strategies to create task instances that break existing tests. Using SWE-smith, we create 50k+ task instances with execution environments from 128 real world repositories."

## Slide 66 — SWE-smith: the repository-count experiment

![Slide 66 — SWE-smith: the repository-count experiment](../images/11-data-selection-and-quality/slide-66.png)

Each run uses 700 expert trajectories, drawn from 4 to 100 repositories.

Source: Yang et al., SWE-smith (NeurIPS 2025)

Diagram: on the left, four large grey squares labelled **4 repositories**; on the right, a 10 × 10 grid of small red squares labelled **100 repositories**. Between them: "same 700 trajectories".

## Slide 67 — SWE-smith: performance against repository count

![Slide 67 — SWE-smith: performance against repository count](../images/11-data-selection-and-quality/slide-67.jpg)

Performance grows roughly logarithmically with repository count.

Source: Yang et al., SWE-smith (NeurIPS 2025)

Two figures from the paper.

Left: grouped bar chart with error bars, y axis "% Resolved" (0 to 60 and a little above), two groups, four series:

| Series (colour) | SWE-bench Verified w/o SymPy | SymPy Only |
| --- | --- | --- |
| 7B (100 Repos) (dark yellow) | 15.3% | 13.6% |
| 7B (SymPy only) (light yellow) | 14.0% | 21.2% |
| SWE-agent-LM-32B (dark blue) | 40.2% | 33.3% |
| 32B (+ SymPy) (light blue) | 38.3% | 42.4% |

Caption: "Figure 4: We fine-tune a 7B base and our 32B models on 700 trajectories for SymPy. Specialization boosts performance with minor generalization loss."

Right: line chart with error bars, one series (yellow). x axis "Number of Repositories" (5, 25, 50, 100, spaced linearly), y axis "% Resolved" (ticks 9 to 17):

| Number of Repositories | 5 | 25 | 50 | 100 |
| --- | --- | --- | --- | --- |
| % Resolved | 10.3% | 11.5% | 12.9% | 15.1% |

Caption: "Figure 5: At 700 training samples, we observe performance increases logarithmically with repositories."

## Slide 68 — Takeaways: filtering versus a bigger unfiltered set

![Slide 68 — Takeaways: filtering versus a bigger unfiltered set](../images/11-data-selection-and-quality/slide-68.jpg)

Filtering is most valuable when the candidate pool is limited.

Fine-tuning score by training set (number of samples)

Bar chart with three bars and no numeric axis:

| Training set | Fine-tuning score | Bar colour |
| --- | --- | --- |
| Random, 9,139 | **21.61** | grey |
| Filtered, 9,139 | **23.52** | grey |
| Full set, 19,050 | **24.75** | red |

Filtering beats random at the same size, but the bigger unfiltered set wins.
This reconciles LIMI and Orchard.

Source: Qwen Team, The Verification Horizon (2026), Table 10

## Slide 69 — Takeaways: a checklist for selecting agent data

A practical checklist for selecting agent data.

Diagram: five numbered boxes in a row, joined left to right by arrows, each with a section reference under it:

| Step | Box | Under the box |
| --- | --- | --- |
| 1 | Verify tasks | Section 2 |
| 2 | Screen difficulty | Section 2 |
| 3 | Audit successes | Section 3 |
| 4 | Keep failures (labeled) | Section 3 |
| 5 | Scale diverse sources | Section 4 |

## Slide 70 — Summary

![Slide 70 — Summary](../images/11-data-selection-and-quality/slide-70.png)

Making agent data is cheap. The work is deciding what to keep.

Diagram: a funnel of centred bars that narrow from top to bottom: "Candidate tasks", "Valid tasks", "Learnable tasks", then "Rollouts", "Kept trajectories", and last a red-outlined box "Training mix". Vertical rules on the right mark three groups, each with a note:

- Beside the first three bars: **Tasks.** Run each one to check it, keep the ones the model sometimes solves, and refresh the pool as it improves.
- Beside "Rollouts" and "Kept trajectories": **Trajectories.** A pass can be a cheat, so check how it passed. Failures still teach.
- Beside "Training mix": **Training mix.** Curate when data is scarce; at scale, size and diversity win.

**Next lecture: how do we know the agent actually improved?**
