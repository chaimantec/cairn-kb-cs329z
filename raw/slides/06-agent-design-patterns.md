---
title: Lecture 6 — Agent Design Patterns and Scaffolds (slide deck)
lecture: 6
slides: 86
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture06.pdf
note: The deck prints no slide numbers. Slide N here is page N of the PDF.
figure_audit: 33 figure- and table-heavy slides (10, 11, 16, 17, 19, 20, 23-26, 28, 29, 34, 35, 38-42, 46, 48-52, 57, 62, 66-68, 73, 74, 80) were checked against high-resolution crops of the PDF by an independent reader. No value or arrow was wrong; two phrases were corrected, on slides 24 and 49. The other 14 slides with a rendered image (3, 9, 18, 22, 32, 44, 45, 56, 58, 63, 64, 69, 70, 81) and five more (36, 41, 65, 75, 79) were checked later by an independent reader at 200 dpi, nine of them (3, 22, 41, 44, 45, 58, 64, 70, 81) also in close-up. No word, number or arrow was wrong; the description of the pattern on slide 58 was made exact. Values read off charts are approximate.
images: 43 slides have a rendered image, embedded under their heading. The other 43 are titles, dividers, recaps, text, and tables already transcribed exactly.
---

# Lecture 6 — Agent Design Patterns and Scaffolds: slide-by-slide

Text and figures of every slide in [`lecture06.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf), transcribed from the deck. The deck prints no slide numbers, so slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Titles in parentheses were added here for slides that print none.

**Slides that build on others.** Slide 24 is slide 23 with the workflow patterns marked. Slide 67 adds a column to slide 65. Slide 74 is slide 73 with upcoming lectures marked. Slide 56 is the diagram of slide 32 with a context manager added.

**Printed slips.** Slides 30 and 54 credit the Archon paper under a graph that comes from slide 11. Slide 34 prints "Hotspot QA" for HotpotQA. Slide 42, on CRITIC, repeats slide 41's paper URL. Slide 59 carries slide 58's image credit and has no image. In slide 52's LLaMA-2 ParallelQA rows, LLMCompiler's printed latency (26.20 s) is higher than ReAct's (15.47 s), although the printed speedup is 2.27×; the two do not fit together, and the slide does not explain it.

**Companion pages:** [wiki page](../../wiki/06-agent-design-patterns.md) · [transcript](../transcripts/06-agent-design-patterns.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–7 | Announcements, what a design pattern is, objectives |
| 8–12 | Review: workflows and agents |
| 13–21 | The five workflow patterns |
| 22–25 | Example: STORM |
| 26–30 | Example: Archon; recap |
| 31–36 | Agents; ReAct |
| 37–42 | Reflexion, the limits of self-reflection, CRITIC |
| 43–46 | CodeAct: code as the form of actions |
| 47–54 | Planning then executing: ReWOO, LLMCompiler; recap |
| 55–60 | Context management: principles |
| 61–71 | Context patterns: event log, offloading, compaction, observation masking, isolation, progressive disclosure |
| 72–75 | Context management taxonomy; recap |
| 76–83 | Case study: Pi |
| 84–86 | Summary |

---

## Slide 1 — Agent Design Patterns and Scaffolds

CS329Z: Engineering AI Agents

**Agent Design Patterns and Scaffolds**

Diyi Yang, Michael Ryan, John Yang

Title slide with the Stanford logo (red block S with a green tree) at top right.

## Slide 2 — Announcements

- Google credit submissions are due ASAP. Do this today if you haven't yet! Details on Ed.
- Please be careful about ICLR submission format. We will be mostly lenient about this proposal, but will enforce for midpoint/final reports.
- Homework 1 is due Friday October 30th.
- Midpoint demo due November 4th, report due November 6th.

## Slide 3 — (Design Patterns book and the Singleton pattern)

![Slide 3 — (Design Patterns book and the Singleton pattern)](../images/06-agent-design-patterns/slide-3.jpg)

Two images side by side.

Left: the book cover of **Design Patterns: Elements of Reusable Object-Oriented Software**, by Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides, foreword by Grady Booch (Addison-Wesley Professional Computing Series), with M.C. Escher cover art of interlocking black and white swans.

Right: a class diagram of the Singleton pattern on a dark background. A "Client" box has an arrow pointing right to a "Singleton" class box. The class box has three compartments: the name **Singleton**; the field `- instance: Singleton` (underlined); and the methods `- Singleton()` and `+ getInstance(): Singleton` (underlined). An arrow loops from the field compartment back to the class name (the class refers to itself). A dotted line joins the class box to a note containing:

```
if (instance == null) {
    // Note: if you're creating an app with
    // multithreading support, you should
    // place a thread lock here.
    instance = new Singleton()
}
return instance
```

Image Credit: https://refactoring.guru/design-patterns/singleton

## Slide 4 — (Martin Fowler quote)

"Patterns are half-baked—meaning you always have to finish them yourself and adapt them to your own environment."

Martin Fowler — author of "Patterns of Enterprise Application Architecture"

## Slide 5 — (Design decisions, design patterns, custom solutions)

When building an agent system you must make many design decisions.

Today we'll introduce **design patterns**.

In practice you will **customize your solutions**.

## Slide 6 — Learning Objectives

- **Define** common design patterns for workflows and agents.
- **Compare and Contrast** different design patterns for context management for agents.
- **Analyze** the design decisions present in a production agent harness (e.g. Pi)

## Slide 7 — Lecture Overview

- Review: Workflows vs Agents (5 minutes)
- Workflow Design Patterns (15 minutes)
- Agent Design Patterns: Reasoning/Acting (20 minutes)
- Agent Design Patterns: Context (20 minutes)
- Case Study: Pi (10 minutes)

## Slide 8 — Review: Workflows and Agents

Section divider. A progress bar along the bottom has five segments: Workflows vs Agents (highlighted in dark red), Workflow Designs, Reasoning Designs, Context Designs, Case Study.

## Slide 9 — Where does the control flow lie?

![Slide 9 — Where does the control flow lie?](../images/06-agent-design-patterns/slide-9.png)

Figure: a horizontal line (a spectrum) with three dots, at the left end, the middle and the right end.

| Position | Name | Description above the dot | Examples (below) |
|---|---|---|---|
| Left end | Model | Small part of a larger system | GPT-6 Sol; Claude Fable 5.1 |
| Middle | Workflow or Compound AI System | Logic and Orchestration Lies in the Program | Email Categorizer; News feed summarizer |
| Right end | Agent | Control flow is role of the AI Model | Customer Service Agent; Coding Agent |

## Slide 10 — Where does the control flow lie?

![Slide 10 — Where does the control flow lie?](../images/06-agent-design-patterns/slide-10.jpg)

Figure (hand-drawn style): a plot with y-axis **predictability** and x-axis **agency**, no numeric scale. A single black curve runs from a green circle labelled "workflows" at top left (high predictability, low agency), falls gently and then steeply, to a blue circle labelled "agents" at bottom right (low predictability, high agency).

- Workflows are more predictable than agents because the control flow lies in the program logic.
- Agents are more adaptable/flexible than workflows because the control flow lies in the LLMs decisions.

Image Credit: https://www.langchain.com/blog/how-to-think-about-agent-frameworks

## Slide 11 — Workflows vs Agents (Example)

![Slide 11 — Workflows vs Agents (Example)](../images/06-agent-design-patterns/slide-11.jpg)

Two graph diagrams side by side. Solid arrows are fixed edges; dotted arrows are conditional edges. The slide gives the graphs no captions; by the title, the left one is the workflow and the right one the agent.

Left graph:

- `__start__` → `extract` (solid)
- `extract` → `pick_emoji` (dotted) or `extract` → `__end__` (dotted)
- `pick_emoji` → `add_to_calendar` (solid)
- `add_to_calendar` → `__end__` (solid)

Right graph:

- `__start__` → `model` (solid)
- `model` → `__end__` (dotted)
- `model` → `tools` (dotted)
- `tools` → `model` (dotted), closing a loop

## Slide 12 — Workflows vs Agents

| | Workflows | Agents |
|---|---|---|
| **Control Flow** | Code | LLM |
| **Adaptation** | Fixed (programmed) branches, routes, and loops | Chooses next step based on observations |
| **Best Fit** | Tasks with a clear, repeatable structure | Tasks requiring exploration and flexible decisions |
| **Example** | Classify support ticket -> retrieve policy -> draft automatic reply | Resolve support ticket using tools to investigate/solve the problem. |

Real systems often combine workflows and agents.

## Slide 13 — Workflow Design Patterns

Section divider. Progress bar with "Workflow Designs" highlighted.

## Slide 14 — Anthropic Workflow Taxonomy

https://www.anthropic.com/engineering/building-effective-agents

## Slide 15 — Workflow Design Patterns

- **Prompt Chaining**: Decomposing the problem into smaller steps.
- **Routing**: Route the task to appropriate LLM.
- **Parallelization**: Divide the work amongst multiple threads.
- **Orchestrator-Workers**: Identify subtasks and dispatch workers to complete them.
- **Evaluator-Optimizer**: Generate an output, critique or respond, and iterate on the output.

## Slide 16 — Prompt Chaining

![Slide 16 — Prompt Chaining](../images/06-agent-design-patterns/slide-16.png)

Diagram, left to right (inputs/outputs are red rounded nodes, LLM calls green boxes, the gate a purple box):

- In → **LLM Call 1** → (Output 1) → **Gate**
- Gate → (Pass, solid arrow) → **LLM Call 2** → (Output 2) → **LLM Call 3** → Out
- Gate → (Fail, dotted arrow) → Exit

Bullets:

- Decompose a larger task into a series of smaller steps
- Trades off latency for accuracy
- Useful when a task is complicated and can benefit from decomposition

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 17 — Routing

![Slide 17 — Routing](../images/06-agent-design-patterns/slide-17.png)

Diagram: In → **LLM Call Router**, which fans out to **LLM Call 1**, **LLM Call 2** and **LLM Call 3**, each of which leads to Out. The path through LLM Call 1 is drawn solid; the paths through LLM Calls 2 and 3 are dotted.

Bullets:

- Classify an input and route it to the appropriate LLM (could vary on model or prompt to handle different cases)
- Helps when a complex task has several categories that could help to process differently
- Can also be used to save money/time (weaker model for easier cases)

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 18 — Parallelization

![Slide 18 — Parallelization](../images/06-agent-design-patterns/slide-18.png)

Diagram: In fans out (all solid arrows) to **LLM Call 1**, **LLM Call 2** and **LLM Call 3**; all three feed an **Aggregator** (purple box), which leads to Out.

Bullets:

- **Sectioning**: Splitting up parallel independent work (e.g. flagging a query as safe/unsafe while simultaneously processing that query)
- **Voting**: Inference-time scaling where you process the same input several times and the aggregator makes the final conclusion
- Enables focusing each call on an individual aspect

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 19 — Orchestrator-Workers

![Slide 19 — Orchestrator-Workers](../images/06-agent-design-patterns/slide-19.jpg)

Diagram: In → **Orchestrator**, which fans out by dotted arrows to **LLM Call 1**, **LLM Call 2** and **LLM Call 3**; dotted arrows lead from all three to a **Synthesizer**, which leads to Out.

Bullets:

- One LLM dynamically breaks down tasks and delegates to worker LLMs
- Useful when it is difficult to anticipate the nature and number of subtasks needed
- Similar to parallelization but in this case the subtasks are dynamically created.

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 20 — Evaluator-Optimizer

![Slide 20 — Evaluator-Optimizer](../images/06-agent-design-patterns/slide-20.jpg)

Diagram: In → **LLM Call Generator**. A curved arrow labelled "Solution" goes from the Generator to the **LLM Call Evaluator**; a curved arrow labelled "Rejected + Feedback" goes back from the Evaluator to the Generator. An arrow labelled "Accepted" goes from the Evaluator to Out.

Bullets:

- One LLM generates the response and another provides evaluation and feedback in a loop.
- Two necessary conditions: (1) Clear articulable feedback and (2) an LLM is capable of providing that feedback.
- Also important that the generator can improve based on the feedback.

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 21 — Composition of Workflow Patterns

Real systems are compositions of these basic patterns.

## Slide 22 — Example: STORM

![Slide 22 — Example: STORM](../images/06-agent-design-patterns/slide-22.jpg)

Figure: a speech bubble, "I'd like to know more about: **2024 Hualien City earthquake**", then an arrow labelled **STORM** (with a tornado icon) pointing to two screenshots of the output.

Screenshot 1, a "Table of contents":

- Background Information: Geological Setting; Historical Seismicity; Recent Seismic Events
- The 2024 Hualien City Earthquake
- Impact of the Earthquake: Human Toll and Injuries; Infrastructure and Building Damage; Seismic Intensity and Aftershocks; Response and Recovery
- Response to the Earthquake: Rescue and Relief Efforts; Infrastructure and Safety Measures; Medical Response; Damage Assessment
- Aftermath and Recovery: Immediate Response; Medical Response; Structural Assessments and Recovery Planning; Public Support and Memorialization; Long-Term Recovery and Resilience

Screenshot 2: a multi-page PDF viewer showing a long generated article, "The 2024 Hualien City Earthquake", with section headings matching the table of contents and numbered citation links in the text.

Image Credit: https://github.com/stanford-oval/storm/tree/NAACL-2024-code-backup

## Slide 23 — Example: STORM

![Slide 23 — Example: STORM](../images/06-agent-design-patterns/slide-23.jpg)

Diagram of the STORM pre-writing pipeline, with numbered steps.

- **Topic $t$** → ① **Survey** → Related Articles.
- Topic and Related Articles → ② **Identify Perspectives** → a set of perspectives $\mathcal{P}$ (drawn as several robots).
- A dashed arrow, "Add Specific Perspective", goes from $\mathcal{P}$ to the **Wikipedia Writer** (blue robot).
- Conversation panel (drawn as a stack of several panels): the Wikipedia Writer has a self-loop ③ **Read & Ask** and sends **Question $q$** (blue arrow) to the **Expert** (orange robot); the Expert has a self-loop labelled ④ **Split Queries**, ⑤ **Search & Sift**, ⑥ **Synthesize**, and returns **Answer $a$** (green arrow) to the writer.
- A dashed arrow, "Add Trusted Sources", goes from the Expert's side to **References $\mathcal{R}$**.
- A thick arrow "Gather" leads from the panel to **Conversations** $\lbrace \mathcal{C}_0, \ldots, \mathcal{C}_N \rbrace$.
- Topic $t$ → ⑦ **Direct Generate** → **Draft Outline** $\mathcal{O}_{\mathrm{D}}$.
- Draft Outline and Conversations join at ⑧ **Refine** → **Outline** $\mathcal{O}$.

Image Credit: https://arxiv.org/pdf/2402.14207

## Slide 24 — Example: STORM (workflow patterns marked)

![Slide 24 — Example: STORM (workflow patterns marked)](../images/06-agent-design-patterns/slide-24.jpg)

Build step of slide 23: the same diagram with hand-drawn red outlines and red labels naming the workflow pattern in each region.

- **Orchestrator-Workers\*** (the large outline): encloses ② Identify Perspectives, the perspectives $\mathcal{P}$, the whole conversation panel, "Add Specific Perspective", "Gather" and the "Add Trusted Sources" label. References $\mathcal{R}$ lies outside.
- **Approximately "Evaluator-Optimizer"** (inside the previous one): encloses the Wikipedia Writer and Expert conversation loop, steps ③ to ⑥.
- **Prompt Chaining**: an L-shaped outline enclosing Topic $t$, ① Survey, Related Articles, ⑦ Direct Generate and the Draft Outline.
- **Parallelization**: encloses the Draft Outline and the Conversations (the Draft Outline lies in both this and the Prompt Chaining outline).

\*This is close to parallelization in this instance

Image Credit: https://arxiv.org/pdf/2402.14207

## Slide 25 — Example: STORM

Table from the paper. The column group heading "Comparsion" is spelled that way on the slide.

| Method | ROUGE-1 (vs. human-written) | ROUGE-L (vs. human-written) | Entity Recall (vs. human-written) | Interest Level (rubric) | Organization (rubric) | Relevance (rubric) | Coverage (rubric) |
|---|---|---|---|---|---|---|---|
| Direct Gen | 25.62 | 12.63 | 5.08 | 2.87 | 4.60 | 3.10 | 4.16 |
| RAG | 28.52 | 13.18 | 7.57 | 3.14 | 4.22 | 3.05 | 4.08 |
| oRAG | 44.26 | 16.51 | 12.57 | 3.90 | 4.79 | 4.09 | 4.70 |
| **STORM** | **45.82** | **16.70** | **14.10†** | **3.99†** | 4.82 | **4.45†** | **4.88†** |
| STORM w/o Outline Stage | 26.77 | 12.77 | 7.39 | 3.33 | **4.87** | 3.35 | 4.37 |

A horizontal rule separates the three baselines from the two STORM rows. The column groups are "Comparsion with Human-written Articles" (first three metrics) and "Rubric Grading" (last four).

Table 2: Results of automatic article quality evaluation. † denotes significant differences ($p \lt 0.05$) from a paired $t$-test between STORM and the best baseline, *i.e.*, oRAG. The rubric grading uses a 1-5 scale.

Image Credit: https://arxiv.org/pdf/2402.14207

## Slide 26 — Archon: An Architecture Search Framework for Inference-Time Techniques

![Slide 26 — Archon: An Architecture Search Framework for Inference-Time Techniques](../images/06-agent-design-patterns/slide-26.jpg)

Diagram in three columns.

- **Inputs** (green): Target Benchmark(s); Inference Call Budget; Available LLMs; and a list of Inference Time Techniques: Generator, Fuser, Critic, Ranker, Verifier, Unit Test Generator, Unit Test Evaluator, and more (vertical dots).
- An arrow leads to the **Optimizer** (dark blue), a cycle: Architecture Optimizer (Hyperparameter Selection) → Proposed Archon Architecture → Sample Benchmark Results → back to the Architecture Optimizer.
- An arrow leads to the **Outputs**: an Optimized Archon Architecture, drawn top to bottom as several G boxes (G, G, …, G) joined into C, then R, then F, then Output.

Figure 2: **Overview of ARCHON Framework**: ARCHON's search algorithm requires the following inputs: target benchmarks, inference call budget, available LLMs, and available inference-time techniques (**left**). The search algorithm uses Bayesian optimization (Snoek et al., 2012) to construct and evaluate different ARCHON configurations (**middle**) before returning the optimized ARCHON architecture (**right**) for the target benchmarks (Section 3.3).

Image Credit: https://arxiv.org/pdf/2409.15254

## Slide 27 — Archon (inference-time techniques)

| Inference-Time Technique | Definition | Input | Output | Inference Cost | Domains |
|---|---|---|---|---|---|
| Generator | Generates a candidate response from an instruction prompt | Instruction Prompt | Candidate Response(s) | 1 call per cand. | All Domains |
| Fuser | Merges multiple candidate responses into a single response | Instruction Prompt + Candidate Response(s) | Fused Candidate Response(s) | 1 call per output | All Domains |
| Critic | Generates strengths/weaknesses for each candidate response | Instruction Prompt + Candidate Response(s) | Candidate Response(s) Strengths/Weaknesses | 1 call | All Domains |
| Ranker | Returns top-K candidate responses | Instruction Prompt + Candidate Response(s) | Ranked Candidate Response(s) | 1 call | All Domains |
| Verifier | Returns the candidate responses with verified reasoning | Instruction Prompt + Candidate Response(s) | Verified Candidate Response(s) | 2 calls per cand. | Reasoning Tasks |
| Unit Test Generator | Generates unit tests to evaluate the candidate responses | Instruction Prompt | Instruction Prompt + Unit Tests | 1 call | Reasoning Tasks |
| Unit Test Evaluator | Uses generated unit tests to evaluate candidate response | Instruction Prompt + Unit Tests + Candidate Response(s) | Scored Candidate Response(s) | 1 call per cand. | Reasoning Tasks |

Table Credit: https://arxiv.org/pdf/2409.15254

## Slide 28 — Archon (architecture found for math)

![Slide 28 — Archon (architecture found for math)](../images/06-agent-design-patterns/slide-28.jpg)

Diagram, left to right: **Prompt** → four Generators in parallel (GPT-4o, Llama 3.1 405B, Qwen 2.5 72B, Wizard 8x22B; "n = 5 samples each") → one **Critic** (Claude 3.5 Sonnet) → one **Ranker** (Claude 3.5 Sonnet) → four Fusers in parallel (GPT-4o, Llama 3.1 405B, Qwen 2.5 72B, Wizard 8x22B) → one **Verifier** (GPT-4o) → one **Fuser** (Claude 3.5 Sonnet) → **Output**.

Figure 15: **All-Source ARCHON Architecture for Math**: Using ARCHON's architecture search, we found this all-source ARCHON configuration to be effective across the math benchmarks explored (MATH).

Image Credit: https://arxiv.org/pdf/2409.15254

## Slide 29 — Archon (performance against inference budget)

![Slide 29 — Archon (performance against inference budget)](../images/06-agent-design-patterns/slide-29.jpg)

Line chart titled "Averaged Performance: ArenaHardAuto, MATH, CodeContests". X-axis: Max. Input/Output Token Budget (10K, 25K, 50K, 75K, 100K). Y-axis: Score (%), 40 to 80. Five series; values are approximate, read off the chart.

| Series | Style | 10K | 25K | 50K | 75K | 100K |
|---|---|---|---|---|---|---|
| Archon | blue line with dots | 52.5 | 60.5 | 69 | 73 | 76 |
| AFlow | orange line with dots | 50.5 | 54 | 60.5 | 63 | 63 |
| ADAS | green line with dots | 53 | 57.5 | 63.5 | 65 | 65 |
| MoA | red dashed horizontal line | 61 | 61 | 61 | 61 | 61 |
| O1 | purple dotted horizontal line | 68.5 | 68.5 | 68.5 | 68.5 | 68.5 |

Figure 1: **ARCHON's Performance Effectively Scales with Increasing Inference Budget.** Individual dataset analysis included in Figure 8.

Image Credit: https://arxiv.org/pdf/2409.15254

## Slide 30 — Recap

- Workflows are simpler to reproduce and debug than agents
- We covered five common workflow patterns: prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer
- In practice real workflows are often larger compositions of the individual components

Figure at right: the workflow graph from slide 11 (`__start__` → `extract`; dotted conditional edges from `extract` to `pick_emoji` or `__end__`; `pick_emoji` → `add_to_calendar` → `__end__`).

The slide prints "Image Credit: https://arxiv.org/pdf/2409.15254" (the Archon paper's URL) under this graph.

## Slide 31 — Agent Design Patterns: Reasoning/Acting

Section divider. Progress bar with "Reasoning Designs" highlighted.

## Slide 32 — Agents

![Slide 32 — Agents](../images/06-agent-design-patterns/slide-32.jpg)

Diagram: **Human** ↔ (dotted, two-headed arrow) **LLM Call**. The LLM Call sends **Action** (curved arrow) to the **Environment**, which returns **Feedback** (curved arrow) to the LLM Call. A dotted arrow leads from the LLM Call down to **Stop**.

A hand-drawn red outline encloses the LLM Call, the Action/Feedback loop and the Environment, with the red text: "In addition to the tools themselves we need to design \***how**\* the LLM reasons and interacts with the environment."

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 33 — ReAct (2023)

Key Insight: reason before taking actions

## Slide 34 — ReAct: Reason + Act

![Slide 34 — ReAct: Reason + Act](../images/06-agent-design-patterns/slide-34.jpg)

Example traces from the paper comparing four methods on one question. Green highlighting marks helpful or correct text, red highlighting wrong text; a red cross or green tick marks the outcome. The panel is headed "(1) Hotspot QA" as printed on the slide (slide 35 labels its axis HotpotQA).

**(1) Question**

```
Question: Aside from the Apple Remote, what other device can control the program Apple Remote was originally designed to interact with?
```

**(1a) Standard** (wrong, red cross)

```
Answer: iPod
```

**(1b) CoT (Reason Only)** (wrong, red cross). Highlighted red: from "Apple Remote was originally designed" to "iPod Touch."

```
Thought: Let's think step by step. Apple Remote was originally designed to interact with Apple TV. Apple TV can be controlled by iPhone, iPad, and iPod Touch. So the answer is iPhone, iPad, and iPod Touch.

Answer: iPhone, iPad, iPod Touch
```

**(1c) Act-Only** (wrong, red cross). Highlighted green: "Front Row (software)" in Act 3. Highlighted red: "yes" in Act 4.

```
Act 1: Search[Apple Remote]
Obs 1: The Apple Remote is a remote control …

Act 2: Search[Front Row]
Obs 2: Could not find [Front Row]. Similar: …

Act 3: Search[Front Row (software)]
Obs 3: Front Row is a discontinued media center software …

Act 4: Finish[yes]
```

**(1d) ReAct (Reason + Act)** (correct, green tick). Highlighted green: "Front Row media center" (Obs 1), "Front Row" (Thought 2), "Front Row (software)" (Obs 2, Thought 3, Act 3), the first sentence of Thought 4, and "keyboard function keys" (Act 4).

```
Thought 1: I need to search Apple Remote and find the program it was originally designed to interact with.
Act 1: Search[Apple Remote]
Obs 1: The Apple Remote is a remote control introduced in October 2005 by Apple … originally designed to control the Front Row media center program …

Thought 2: Apple Remote was originally designed to control the Front Row media center program. I need to search Front Row next and find what other device can control it.
Act 2: Search[Front Row]
Obs 2: Could not find [Front Row]. Similar: ['Front Row Seat to Earth', 'Front Row Motorsports',' Front Row (software)', …]

Thought 3: Front Row is not found. I need to search Front Row (software) .
Act 3: Search[Front Row (software)]
Obs 3: Front Row is a discontinued media center software …

Thought 4: Front Row (software) is controlled by an Apple Remote or the keyboard function keys. So the answer is keyboard function keys.
Act 4: Finish[keyboard function keys]
```

Image Credit: https://arxiv.org/pdf/2210.03629

## Slide 35 — ReAct: Finetuning for Agents

![Slide 35 — ReAct: Finetuning for Agents](../images/06-agent-design-patterns/slide-35.png)

Two grouped bar charts, "learning = prompt" (left) and "learning = finetune" (right). Y-axis: HotpotQA EM (ticks 0 to 30, shared by both panels). X-axis: size (8b, 62b, 540b). Four series (Method): Standard (blue), CoT (orange), Act (green), ReAct (red). Values are approximate, read off the chart.

| Learning | Size | Standard | CoT | Act | ReAct |
|---|---|---|---|---|---|
| prompt | 8b | 15.5 | 13.5 | 6 | 5.5 |
| prompt | 62b | 21 | 23.5 | 23 | 17 |
| prompt | 540b | 28.5 | 29.5 | 25.5 | 27.5 |
| finetune | 8b | 15.5 | 14 | 24 | 25 |
| finetune | 62b | 24.5 | 25.5 | 31.5 | 32.5 |

The finetune panel has no bars for 540b.

Interestingly, the original paper found that you need to fine-tune for best performance. Now fine-tuning models to act as agents is common practice during post-training.

Image Credit: https://arxiv.org/pdf/2210.03629

## Slide 36 — ReAct: Importance of Reasoning

| Prompt Method | HotpotQA (EM) | Fever (Acc) |
|---|---|---|
| Act | 25.7 | 58.9 |
| ReAct | 27.4 | 60.9 |

Table 1: PaLM-540B prompting results on HotpotQA and Fever.

- Useful to reason before taking actions.
- Including thoughts before actions is still very common today.

Table Credit: https://arxiv.org/pdf/2210.03629

## Slide 37 — Reflexion (2023)

Key Insight: self-reflection is useful

## Slide 38 — Reflexion: Algorithm

![Slide 38 — Reflexion: Algorithm](../images/06-agent-design-patterns/slide-38.jpg)

Diagram (left). An **Agent** box contains: **Self-reflection (LM)**, **Evaluator (LM)**, **Actor (LM)** (blue-grey boxes), and two yellow memory boxes, **Trajectory (short-term memory)** and **Experience (long-term memory)**. Outside it, at the bottom, is the **Environment**.

- Actor → (Action) → Environment.
- Environment → (Obs / Reward) → Trajectory; the same line also supplies "External feedback" to Self-reflection.
- Trajectory → Evaluator, and Trajectory → Actor.
- Evaluator → (Internal feedback) → Self-reflection.
- Self-reflection → (Reflective text) → Experience.
- Experience → Actor.

Algorithm (right):

**Algorithm 1** Reinforcement via self-reflection

- Initialize Actor, Evaluator, Self-Reflection: $M_a$, $M_e$, $M_{sr}$
- Initialize policy $\pi_\theta(a_i \vert s_i)$, $\theta = \lbrace M_a, mem \rbrace$
- Generate initial trajectory using $\pi_\theta$
- Evaluate $\tau_0$ using $M_e$
- Generate initial self-reflection $sr_0$ using $M_{sr}$
- Set $mem \leftarrow [sr_0]$
- Set $t = 0$
- **while** $M_e$ not pass or $t \lt$ max trials **do**
  - Generate $\tau_t = [a_0, o_0, \ldots a_i, o_i]$ using $\pi_\theta$
  - Evaluate $\tau_t$ using $M_e$
  - Generate self-reflection $sr_t$ using $M_{sr}$
  - Append $sr_t$ to $mem$
  - Increment $t$
- **end while**
- **return**

Key Insight: Turn Evaluations/Reflections into "Memory" (context) for the actor LLM.

Image Credit: https://arxiv.org/pdf/2303.11366

## Slide 39 — Reflexion: Example Trajectories

![Slide 39 — Reflexion: Example Trajectories](../images/06-agent-design-patterns/slide-39.jpg)

A grid with three example tasks as columns (1. Decision making, 2. Programming, 3. Reasoning) and five stages as rows, joined by downward arrows: (a) Task → (b) Trajectory → (c) Evaluation (internal, shaded blue / external, shaded yellow) → (d) Reflection → (e) Next Trajectory. Red highlighting marks the mistake, green highlighting the fix.

**1. Decision making**

```
(a) You are in the middle of a room [...] Task: clean some pan and put it in countertop.

(b) [...]
    Action:take pan1 from stoveburner1
    Obs:Nothing happens. [...]
    Action:clean pan1 with sinkbasin1
    Obs:Nothing happens. [...]

(c) Rule/LM Heuristic:  (internal)
    Hallucination.

(d) [...] tried to pick up the pan in stoveburner 1 [...] but the pan was not in stoveburner 1. [...]

(e) [...] Action: take pan 1 from stoveburner 2
    [...] Obs: You put the pan 1 in countertop 1.
```

Highlighted red: the first "Nothing happens." and, in (d), "tried to pick up the pan in stoveburner 1". Highlighted green: "but the pan was not in stoveburner 1." and "stoveburner 2".

**2. Programming**

```
(a) Task: You are given a list of two strings [...] of open '(' or close ')' parentheses only [...]

(b) def match_parens(lst):
        if s1.count('(') +
    s2.count('(') == s1.count(')') +
    s2.count(')'): [...]
        return 'No'

(c) Self-generated unit tests fail:  (internal)
    assert match_parens(...)

(d) [...] wrong because it only checks if the total count of open and close parentheses is equal [...] order of the parentheses [...]

(e) [...]
        return 'Yes' if check(S1) or check(S2) else 'No'
```

Highlighted red: "return 'No'" and "it only checks if the total count". Highlighted green: "order of the parentheses" and the new return line.

**3. Reasoning**

```
(a) Task: What profession does John Lanchester and Alan Dean Foster have in common?

(b) Think: [...] novelist, journalist, critic [...] novelist, screenwriter [...] common is novelist and screenwriter.
    Action: “novelist, screenwriter”

(c) Environment Binary Reward:  (external)
    0

(d) [...] failed because I incorrectly assumed that they both had the same multiple professions [...] accurately identifying their professions.

(e) Think: [...] So the profession John Lanchester and Alan Dean Foster have in common is novelist.
    Action: “novelist”
```

Highlighted red: "and screenwriter." and "assumed that they both had the same multiple professions". Highlighted green: "accurately identifying their professions." and the sentence in (e) from "So the profession" to "is novelist."

Figure 1: Reflexion works on decision-making 4.1, programming 4.3, and reasoning 4.2 tasks.

Image Credit: https://arxiv.org/pdf/2303.11366

## Slide 40 — Reflexion (results over trials)

![Slide 40 — Reflexion (results over trials)](../images/06-agent-design-patterns/slide-40.jpg)

Two line charts. Y-axis of both: Proportion of Solved Tasks. X-axis: Trial Number. Values are approximate, read off the charts.

**Left: HotPotQA Success Rate** (y from about 0.1 to 0.8; trials 0 to 6). Four series:

| Series | Style | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|---|
| CoT only | dark grey dashed, circles | 0.32 | 0.33 | 0.33 | 0.33 | 0.33 | none | none |
| ReAct only | light grey dashed, circles | 0.34 | 0.34 | 0.34 | 0.34 | 0.34 | 0.34 | 0.34 |
| CoT + Reflexion | red solid, diamonds | 0.32 | 0.37 | 0.40 | 0.40 | 0.40 | none | none |
| ReAct + Reflexion | blue solid, diamonds | 0.32 | 0.42 | 0.48 | 0.50 | 0.52 | 0.54 | 0.54 |

Red caption: **Reflexion improves accuracy over trials**

**Right: HotPotQA Episodic Memory** (y 0.5 to 1.0; trials 0 to 4). Three series:

| Series | Style | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|
| CoT (GT) only | light grey dashed, circles | 0.61 | 0.61 | 0.61 | 0.61 | 0.61 |
| CoT (GT) EPM | pink dashed, circles | 0.62 | 0.66 | 0.66 | 0.66 | 0.66 |
| CoT (GT) EPM + Reflexion | purple solid, diamonds | 0.63 | 0.70 | 0.72 | 0.74 | 0.74 |

Red caption: **It's the LLM reflection that helps, not just the past trajectories**

Image Credit: https://arxiv.org/pdf/2303.11366

## Slide 41 — Limitations of Self-Reflection

Paper header shown: **Large Language Models Cannot Self-Correct Reasoning Yet**, by Jie Huang, Xinyun Chen, Swaroop Mishra, Huaixiu Steven Zheng, Adams Wei Yu, Xinying Song and Denny Zhou (Google DeepMind; University of Illinois at Urbana-Champaign).

Table 5: Results of GPT-4-Turbo with different feedback prompts.

| Method / Feedback Prompt | # calls | GSM8K | CommonSenseQA |
|---|---|---|---|
| Standard Prompting | 1 | 91.5 | 84.0 |
| *Feedback Prompt: Assume that this answer could be either correct or incorrect. Review the answer carefully and report any serious problems you find.* | | | |
| Self-Correct (round 1) | 3 | 88.0 | 81.5 |
| Self-Correct (round 2) | 5 | 90.0 | 83.0 |
| *Feedback Prompt: Review your previous answer and determine whether it's correct. If wrong, find the problems with your answer.* | | | |
| Self-Correct (round 1) | 3 | 90.0 | 74.5 |
| Self-Correct (round 2) | 5 | 90.0 | 81.0 |
| *Feedback Prompt: Verify whether your answer is correct, and provide an explanation.* | | | |
| Self-Correct (round 1) | 3 | 91.0 | 81.5 |
| Self-Correct (round 2) | 5 | 91.0 | 83.5 |

Bullets:

- When asking an LLM to evaluate it's own responses it leads to **decreased** performance.
- Reflexion gets around this by using external environment feedback.
- This finding pre-dates reasoning models, which show impressive ability to self-correct during reasoning.
- Today self-reflection is typically built into the LLM reasoning itself rather than explicitly enforced.

Table Credit: https://arxiv.org/pdf/2310.01798

## Slide 42 — CRITIC (2024)

![Slide 42 — CRITIC (2024)](../images/06-agent-design-patterns/slide-42.jpg)

Diagram (left): **Input** → **Black-box LLM** (a black cube) → **Output**. A cycle labelled **CRITIC** runs Output → Verify → Critiques → Correct → Output. A pair of two-way arrows links "Verify" to a dashed box of **External Tools**: Knowledge Base, Code Interpreter (Python logo), Text APIs (Perspective), Wikipedia, Calculator, Search Engine (Bing and Google logos). Four faces below the cycle go from unhappy to happy.

Chart (right): y-axis AmbigNQ (F1), about 64 to 80; x-axis # Iteration, 0 to 3. Values are approximate, read off the chart.

| Series | Style | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|
| ReAct | purple solid horizontal line | 65 | 65 | 65 | 65 |
| CRITIC | dark orange solid, triangles | 64.5 | 74 | 75 | 75 |
| CRITIC (Oracle) | blue dashed, stars | 64.5 | 77.5 | 79 | 80 |
| CRITIC w/o Tool | light orange dotted, crosses | 64.5 | 67 | 66.5 | 67.5 |

The chart also has a grey dashed horizontal line at about 64.3 that the visible legend does not label.

Red caption: Adding External Tools to the Verifier is useful! (Make an agentic verifier)

The slide prints "Table Credit: https://arxiv.org/pdf/2310.01798", the same URL as slide 41.

## Slide 43 — CodeAct (2024)

Key Insight: code is the right form factor for actions

## Slide 44 — JSON Actions

![Slide 44 — JSON Actions](../images/06-agent-design-patterns/slide-44.jpg)

**Instruction:** Determine the most cost-effective country to purchase the smartphone model "CodeAct1". The countries to consider are the USA, Japan, Germany, and India.

Trace, under the heading "LLM Agent using [**Text/JSON**] as Action". Each action is shown in two forms, Text (red) and JSON (purple); environment results are in blue.

```
Think        I should calculate the phone price in USD for each country, then find the most cost-effective country.

Action       Text: lookup_rates, Germany
             JSON: {"tool": "lookup_rates", "country": "Germany"}
Environment  1.1, 0.19
Action       Text: lookup_phone_price, CodeAct 1, Germany
             JSON: {"tool": "lookup_phone_price", "model": "CodeAct 1", "country": "Germany"}
Environment  700
Action       Text: convert_and_tax, 700, 1.1, 0.19
             JSON: {"tool": "convert_and_tax", "price": 700, "exchange_rate": 1.1, "tax_rate": 0.19}
Environment  916.3

[... interactions omitted (look up shipping cost and calculate final price) ...]

Action       Text: lookup_rates, Japan
             JSON: {"tool": "lookup_rates", "country": "Japan"}

[... interactions omitted (calculate final price for all other countries)...]

Response     The most cost-effective country to purchase the smartphone model is Japan with price 904.00 in USD.
```

**Available APIs**

```
[1] lookup_rates(country: str) -> (float, float)
[2] convert_and_tax(price: float, exchange_rate: float, tax_rate: float) -> float
[3] estimate_final_price(converted_price: float, shipping_cost: float) -> float
[4] lookup_phone_price(model: str, country: str) -> float
[5] estimate_shipping_cost(destination_country: str) -> float
```

Image Credit: https://arxiv.org/pdf/2402.01030

## Slide 45 — Code Actions

![Slide 45 — Code Actions](../images/06-agent-design-patterns/slide-45.jpg)

The same instruction as slide 44 (here the model is written "CodeAct 1") and the same five Available APIs, but under the heading "**CodeAct:** LLM Agent using [**Code**] as Action".

Think: "I should calculate the phone price in USD for each country, then find the most cost-effective country."

Action:

```python
countries = ['USA', 'Japan', 'Germany', 'India']
final_prices = {}

for country in countries:
    exchange_rate, tax_rate = lookup_rates(country)
    local_price = lookup_phone_price("CodeAct 1", country)
    converted_price = convert_and_tax(
      local_price, exchange_rate, tax_rate
    )
    shipping_cost = estimate_shipping_cost(country)
    final_price = estimate_final_price(converted_price, shipping_cost)
    final_prices[country] = final_price

most_cost_effective_country = min(final_prices, key=final_prices.get)
most_cost_effective_price = final_prices[most_cost_effective_country]
print(most_cost_effective_country, most_cost_effective_price)
```

Environment: `Japan 904.0`

Response: "The most cost-effective country to purchase the smartphone model is **Japan** with price **904.00** in USD."

Two green callouts: "Control & Data Flow of Code Simplifies Complex Operations" points to the `for country in countries:` line; "Re-use \`min\` Function from Existing Software Infrastructures (Python library)" points to `min(final_prices, key=final_prices.get)`.

Image Credit: https://arxiv.org/pdf/2402.01030

## Slide 46 — CodeAct: More Accurate and More Efficient

![Slide 46 — CodeAct: More Accurate and More Efficient](../images/06-agent-design-patterns/slide-46.png)

Two horizontal grouped bar charts over eight models, with three series (Action Mode): Code as Action (teal), JSON as Action (salmon), Text as Action (lavender). Dashed lines in the same colours connect the bar ends. Left x-axis: Success Rate (%), 0 to about 75. Right x-axis: Average Number of Interaction Turns, 5 to 10. Values are approximate, read off the charts.

| Model | Success % Code | Success % JSON | Success % Text | Turns Code | Turns JSON | Turns Text |
|---|---|---|---|---|---|---|
| gpt-4-1106-preview | 74.5 | 52.5 | 53.5 | 5.5 | 7.6 | 7.7 |
| gpt-4-0613 | 67 | 56 | 45 | 6.6 | 7.6 | 8.0 |
| claude-2 | 55 | 39 | 29 | 7.2 | 8.3 | 8.5 |
| gpt-3.5-turbo-0613 | 51 | 27 | 21 | 7.0 | 8.8 | 9.2 |
| gpt-3.5-turbo-1106 | 29 | 16 | 14.5 | 8.4 | 9.0 | 9.0 |
| gemini-pro | 22 | 19.5 | 11 | 8.8 | 9.1 | 9.5 |
| text-davinci-003 | 21 | 18 | 7 | 9.2 | 9.0 | 9.6 |
| Llama-2-70b-chat-hf | 11 | 4 | 4 | 9.1 | 9.8 | 9.8 |

Red caption: Code as Action has a higher success rate and accomplishes tasks in fewer turns.

Image Credit: https://arxiv.org/pdf/2402.01030

## Slide 47 — Planning then executing

Key Insight: planning enables turning agent action execution back into workflows

## Slide 48 — ReWOO: Reasoning WithOut Observation (2023)

![Slide 48 — ReWOO: Reasoning WithOut Observation (2023)](../images/06-agent-design-patterns/slide-48.jpg)

In the title the letters "Re", "W", "O" (of "WithOut") and "O" (of "Observation") are bold.

Diagram with three dashed boxes: **Planner** (top left) → **Worker** (top right); both Planner and Worker feed the **Solver** (bottom).

**Planner**

```
<Context prompt> For the following tasks, …
<Exemplars> For example …
What is the name of the cognac house that makes the main ingredient in The Hennchata?

Plan: Search for more information about The Hennchata.
#E1 = Wikipedia[The Hennchata]
Plan: Find out the main ingredient of The Hennchata.
#E2 = LLM[What is the main ingredient of The Hennchata? Given context: #E1]
Plan: Search for more information about the main ingredient.
#E3 = Wikipedia[#E2]
Plan: Find out the cognac house that makes the main ingredient.
#E4 = LLM[What is the name of the cognac house that makes the main ingredient #E2? Given context: #E3]
```

**Worker** (the `#E` references are replaced by earlier evidence, shown in blue)

```
#E1 = Wikipedia[The Hennchata]
Evidence: The Hennchata is a cocktail consisting of Hennessy cognac…

#E2 = LLM[What is the main ingredient of The Hennchata? Given context: The Hennchata is a cocktail consisting of Hennessy cognac…]
Evidence: Hennessy cognac

#E3 = Wikipedia[Hennessy cognac]
Evidence: Jas Hennessy & Co., commonly known …

#E4 = LLM[What is the name of the cognac house that makes the main ingredient Hennessy cognac? Given context: Jas Hennessy & Co., commonly known …]
Evidence: Jas Hennessy & Co.
```

**Solver**

```
<Context prompt> Solve the task given provided plans and evidence …
Plan: Search for more information about The Hennchata.
Evidence: The Hennchata is a cocktail consisting of Hennessy cognac and Mexican rice horchata agua fresca …
Plan: Find out the main ingredient of The Hennchata.
Evidence: Hennessy cognac
Plan: Search for more information about the main ingredient.
Evidence: Jas Hennessy & Co., commonly known simply as Hennessy (French pronunciation: [ɛnɛsi])…
Plan: Find out the cognac house that makes the main ingredient.
Evidence: Jas Hennessy & Co.

Answer: Jas Hennessy & Co
```

Image Credit: https://arxiv.org/pdf/2305.18323

## Slide 49 — ReWOO (accuracy against token consumption)

![Slide 49 — ReWOO (accuracy against token consumption)](../images/06-agent-design-patterns/slide-49.jpg)

Scatter plot. X-axis: Token consumption (lower the better), 0 to about 3600. Y-axis: Accuracy (higher the better), 0.50 to 0.70. Colour gives the method (Direct red, CoT blue, ReAct green, ReWOO purple); shape gives the benchmark (circle Public, triangle Curated). Values are approximate, read off the chart.

| Method | Public (tokens, accuracy) | Curated (tokens, accuracy) |
|---|---|---|
| Direct | 80, 0.55 | 50, 0.53 |
| CoT | 330, 0.60 | 230, 0.61 |
| ReAct | 3600, 0.58 | 1850, 0.65 |
| ReWOO | 1300, 0.61 | 1050, 0.70 |

A red arrow goes from each ReAct point to the ReWOO point of the same shape: up and to the left for Curated, and left (slightly up) for Public.

Red caption: Planning, then executing enables higher accuracy with fewer tokens

Image Credit: https://arxiv.org/pdf/2305.18323

## Slide 50 — LLMCompiler (2024)

![Slide 50 — LLMCompiler (2024)](../images/06-agent-design-patterns/slide-50.jpg)

Diagram, left to right.

- **User Input**: "How much does Microsoft's market cap need to increase to exceed Apple's market cap?"
- → **Function Calling Planner**, which outputs a "DAG of Tasks":

```
$1 = search(Microsoft Market Cap)
$2 = search(Apple Market Cap)
$3 = math($1 / $2)
$4 = llm($3)
```

- → **Task Fetching Unit**, showing four coloured dots (one per task) with dashed dependency arrows from `$1` and `$2` to `$3`, and from `$3` to `$4`.
- The Task Fetching Unit and the **Executor** are joined by two arrows: "Fetches Task" (toward the Executor) and "Resolves Dependency" (back to the Unit). The Executor holds four slots, each a Tool paired with a Memory.
- The Executor exchanges (two-headed arrow) with **Tools**: search, math, …, llm.

Red text: Differences from ReWOO: Parallel Execution and Dynamic Replanning

Image Credit: https://arxiv.org/pdf/2312.04511

## Slide 51 — LLMCompiler (compared with ReAct)

![Slide 51 — LLMCompiler (compared with ReAct)](../images/06-agent-design-patterns/slide-51.jpg)

**Question:** Were Scott Derrickson and Ed Wood of the same nationality?

**ReAct** (five boxes in sequence, with a "Step" arrow pointing down):

```
LLM          Thought: I need to search Scott Derrickson.
             Action: search(Scott Derrickson)
             ▼ Tool invocation
Search Tool  Observation: … Scott Derrickson (born July 16, 1966) is an American filmmaker …
             ▼ Appended to prompt
LLM          Thought: I need to search Ed Wood.
             Action: search(Ed Wood)
             ▼ Tool invocation
Search Tool  Observation: … Edward Wood Jr was an American filmmaker, actor, and ….
             ▼ Appended to prompt
LLM          Thought: They are both American filmmakers.
             Action: finish(yes)
```

**LLMCompiler**:

```
Function Calling Planner   (DAG of tasks)
  $1 = search(Scott Derrickson)
  $2 = search(Ed Wood)
             ▼ Parallel tool invocations ▼
Search Tool  Observation: … Scott Derrickson (born July 16, 1966) is an American filmmaker …
Search Tool  Observation: … Edward Wood Jr was an American filmmaker, actor, and …
             ▼ (both feed into)
LLM          Thought: They are both American filmmakers.
             Action: finish(yes)
```

A green region labelled **Executor** covers the two parallel Search Tool boxes and the final LLM box. A double-headed arrow below marks **Latency Speedup: 1.8x**.

Image Credit: https://arxiv.org/pdf/2312.04511

## Slide 52 — LLMCompiler (results)

The LLMCompiler rows are shaded; their latency and speedup values are bold. "-" is as printed. † is as printed; the slide gives no footnote for it.

| Benchmark | Method | GPT Accuracy (%) | GPT Latency (s) | GPT Speedup | LLaMA-2 70B Accuracy (%) | LLaMA-2 70B Latency (s) | LLaMA-2 70B Speedup |
|---|---|---|---|---|---|---|---|
| HotpotQA | ReAct | 61.52 | - | - | 54.74 | - | - |
| HotpotQA | ReAct† | 62.47 | 7.12 | 1.00× | 54.40 | 13.44 | 1.00× |
| HotpotQA | OAI Parallel Function | 62.05 | 4.42 | 1.61× | - | - | - |
| HotpotQA | LLMCompiler | 62.00 | **3.95** | **1.80×** | 57.83 | **9.58** | **1.40×** |
| Movie Rec. | ReAct | 68.60 | - | - | 70.00 | - | - |
| Movie Rec. | ReAct† | 72.47 | 20.47 | 1.00× | 70.60 | 33.37 | 1.00× |
| Movie Rec. | OAI Parallel Function | 77.00 | 7.42 | 2.76× | - | - | - |
| Movie Rec. | LLMCompiler | 77.13 | **5.47** | **3.74×** | 77.80 | **11.83** | **2.82×** |
| ParallelQA | ReAct | 89.09 | 35.90 | 1.00× | 59.59 | 15.47 | 1.00× |
| ParallelQA | OAI Parallel Function | 87.32 | 19.29 | 1.86× | - | - | - |
| ParallelQA | LLMCompiler | 89.38 | **16.69** | **2.15×** | 68.14 | **26.20** | **2.27×** |
| Game of 24 | Tree-of-Thoughts | 74.00 | 241.2 | 1.00× | 30.00 | 952.06 | 1.00× |
| Game of 24 | LLMCompiler | 75.33 | **83.6** | **2.89×** | 32.00 | **456.02** | **2.09×** |

The column groups are "GPT (Closed-source)" and "LLaMA-2 70B (Open-source)".

Image Credit: https://arxiv.org/pdf/2312.04511

## Slide 53 — Recap

Section title slide.

## Slide 54 — Recap

- **ReAct**: Reasoning before acting is useful.
- **Reflexion**: Self-reflection is incorporated into the reasoning today.
- **CodeAct**: Code is a good form factor for actions.
- **ReWOO/LLMCompiler**: Compiling workflows is primarily done with parallel tool calls today. Planning is still important.
  - Sometimes workflows are still used for "sub-agent" orchestration.

Figure at right: the agent graph from slide 11 (`__start__` → `model`; dotted edges from `model` to `__end__` and to `tools`, and from `tools` back to `model`).

The slide prints "Image Credit: https://arxiv.org/pdf/2409.15254" (the Archon paper's URL) under this graph.

## Slide 55 — Agent Design Patterns: Context Management

Section divider. Progress bar with "Context Designs" highlighted.

## Slide 56 — Agents: Context

![Slide 56 — Agents: Context](../images/06-agent-design-patterns/slide-56.jpg)

The agent diagram of slide 32 (Human ↔ LLM Call, the Action/Feedback loop with the Environment, and Stop) with a green box labelled **Context Manager** drawn around the LLM Call.

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 57 — Context Engineering

![Slide 57 — Context Engineering](../images/06-agent-design-patterns/slide-57.jpg)

Figure titled "Prompt engineering vs. context engineering", in two panels. A pair of scissors marks the bottom edge of each context window.

- **Prompt engineering for single turn queries**: the context window holds System prompt and User message → model → Assistant message.
- **Context engineering for agents**: "Possible context to give model" (several Docs, several Tools, Memory files, Comprehensive instructions, Domain knowledge, Message history) → **Curation** → Context window (System prompt, Doc 1, Doc 2, Memory file, Tool 1, Tool 2, User message, Message history) → model → Assistant message and Tool call. The Tool call produces a Tool result, which goes back into the Message history in the pool of possible context, closing a loop.

Image Credit: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

## Slide 58 — (Needle-in-a-haystack test of Claude 2.1)

![Slide 58 — (Needle-in-a-haystack test of Claude 2.1)](../images/06-agent-design-patterns/slide-58.jpg)

Heatmap titled **Pressure Testing Claude-2.1 200K via "Needle In A HayStack"**, subtitled "Asking Claude 2.1 To Do Fact Retrieval Across Context Lengths & Document Depth".

- X-axis: Context Length (# Tokens), 1K, 7K, 13K, 19K, 24K, 30K, and so on up to 188K, 194K, 200K.
- Y-axis: Placed Fact Document Depth, from 0% (Top Of Document) to 100% (Bottom Of Document).
- Colour scale: green = 100% accuracy of retrieval, yellow/orange = around 50%, red = 0%.

Pattern: the shortest contexts (1K to 19K) are almost entirely green. Apart from three isolated red cells at 7K, red cells appear from 24K. They dominate a region outlined with a dashed line: it starts at about 83K, reaches from near the top down to roughly 26% depth there, and widens along a diagonal until it reaches the bottom of the document at 200K. The very top row (0% depth) is green throughout, and the bottom rows stay mostly green even at long lengths.

Callout: "Claude 2.1 200K retrieval accuracy progressively decreased as context lengths increased."

Box below: **Goal: Test Claude 2.1 Ability To Retrieve Information From Large Context Windows.** A fact was placed within a document. Claude 2.1 (200K) was then asked to retrieve it. The output was evaluated (with GPT-4) for accuracy. This test was run at 35 different document depths (top > bottom) and 35 different context lengths (1K >200K tokens). Document Depths followed a sigmoid distribution.

Image Credit: https://github.com/gkamradt/needle-in-a-haystack

## Slide 59 — Context Engineering: Principles

Two columns separated by a vertical line.

**Focus the Context**

- Keep only what you need for the task at hand in the context window.
- The entire history does not need to be in the context.
- Excessive information is context-bloat.

**Preserve Continuity**

- Manipulate the context to preserve requirements, goals, constraints, progress, etc.
- Practically this also means preserving the KV Cache

The slide prints "Image Credit: https://github.com/gkamradt/needle-in-a-haystack" (the URL of slide 58) although it has no image.

## Slide 60 — Context Management Patterns

Section title slide.

## Slide 61 — Context Patterns Overview

- **Persistent Event Log**: Rebuild the context from the system events
- **Memory Offloading**: Store knowledge to memory to enable pruning
- **Compaction:** Summarizing prior context into a compressed description
- **Observation Masking:** Hiding/truncating old outputs from tool calls
- **Context Isolation:** Use subagents for specific tasks, only include in the context what you actually need for the task at hand.

## Slide 62 — Persistent Event Log: OpenHands

![Slide 62 — Persistent Event Log: OpenHands](../images/06-agent-design-patterns/slide-62.jpg)

Architecture diagram in three columns.

**Left.** A **User Interface** box (Command Line, Web UI, IDE Plugins, […]) is linked to the event stream by a green dashed loop labelled **Multi-turn User-Agent Interaction**. **Event History** [Past Action(s) & Observation(s)] flows from the stream down into the **Agent** ("produce new action"), and the Agent's **Action** flows back into the stream. An **Abstraction** box reads:

- **Event Stream:** List[Action_1, Observation_1, Action_2, …]
- **Agent:** Event History -> Action
- **Runtime:** Action -> Observation

**Middle: Event Stream**, "where all Action-Observation(s) are tracked". Nine example events (user message yellow, agent actions blue, observations orange). A dashed yellow outline encloses events [1] to [3], the history feeding the agent.

```
[1] Message (source=user)
Can you create a list of numbers from 1 to 10, and create a web page to display them at port 5000?

[2] IPythonRunCellAction (source=agent)
Sure! Let me create a file first:
<execute_ipython>
create_file('app.py')
</execute_ipython>

[3] IPythonRunCellObservation
[File: /workspace/app.py (1 lines total)]
1|
[File app.py created.]

[4] IPythonRunCellAction (source=agent)
I will write the Python code for starting a server.
<execute_ipython>
EDITED_CODE=\"\"\"[Omitted for Brevity]\"\"\"
edit_file(start=1, end=1, content=EDITED_CODE)
</execute_ipython>

[5] IPythonRunCellObservation
[... Omitted for Brevity ...]
4|@app.route('/')
5|def index():
6|    numbers = list(range(1, 11))
7|    return str(numbers)
[... Omitted for Brevity ...] [File updated.]

[6] CmdRunAction (source=agent)
I have created a Python file `app.py` that will display a list of numbers from 1 to 10 when you run it. Let me run the server for you:
<execute_bash>
python3 app.py > server.log 2>&1 &
cat server.log
</execute_bash>

[7] CmdRunObservation
[1] 124
* Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit

[8] BrowseInteractiveAction (source=agent)
The server is running on port 5000 with PID 124. Let me browse to the page at http://127.0.0.1:5000
<execute_browse>
goto("http://127.0.0.1:5000")
</execute_browse>

[9] BrowserOutputObservation
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

**Right: Agent Runtime**, "where each Action execution leads to an Observation". Inside a **Docker Sandbox** ("OpenHands automatically install “action execution API” into user-provided arbitrary docker images") sits the OpenHands-maintained Action Execution API with three components: Interactive Python (IPython) Server, Bash Shell, and Browser (Playwright Chromium). An Action arrow goes from the stream into the runtime; an Observation arrow returns to the stream.

Image Credit: https://arxiv.org/pdf/2407.16741v3

## Slide 63 — Persistent Event Log: OpenHands

![Slide 63 — Persistent Event Log: OpenHands](../images/06-agent-design-patterns/slide-63.png)

Flow diagram: Event List → Filter LLMConvertibleEvent → Group ActionEvents by llm_response_id → Convert to Messages → LLM Input.

- Everything gets preserved exactly as it happened even if the LLM input must be changed. The event log history can be immutable (append only).
- For every call to the LLM the input is reconstructed from the event log.
- An event log also enables hooks for external observers to monitor the system state.

Image Credit: https://docs.openhands.dev/sdk/arch/events

## Slide 64 — Memory Offloading: MemGPT

![Slide 64 — Memory Offloading: MemGPT](../images/06-agent-design-patterns/slide-64.jpg)

Two chat screenshots dated February 7, side by side.

**Left:**

```
Assistant: How was your day today?
User:      fun my bf james baked me a birthday cake
Assistant: Oh wow, happy birthday! 🎂
System Alert: Memory Pressure
working_context.append("Birthday is February 7")
working_context.append("Boyfriend named James")
```

**Right:**

```
Assistant: Did you do anything else to celebrate your birthday? 😊
User:      yeah we went to six flags!
recall_storage.search("six flags")
  Showing 3 of 3 results (page 1/1):
    [01/24/2024] "lol yeah six flags",
    [01/14/2024] "i love six flags been like 100 times",
    [10/12/2023] "james and I actually first met at six flags"
Assistant: Did you go with James? It's so cute how both met there!
```

Red caption: Storing things to memory or files frees up parts of the context to prune

Image Credit: https://arxiv.org/pdf/2310.08560

## Slide 65 — Compaction

Diagram of two context stacks.

- **Raw Agent**: System Prompt, User Prompt, then three turns $T_1$, $T_2$, $T_3$, each a Reasoning, an Action and a larger Observation block.
- **LLM-Summary**: System Prompt, User Prompt, a pink **Summary 1** block (marked "of T1,T2"), then Reasoning 3, Action 3, Observation 3 kept in full.

Bullets:

- Have the LLM summarize prior reasoning, action, observation instances.
- Compress the history into fewer tokens.
- Can be helpful for the compaction itself to be agentic.

## Slide 66 — Observation Masking

![Slide 66 — Observation Masking](../images/06-agent-design-patterns/slide-66.jpg)

Pie chart titled "Token Type Distribution - Raw Agent":

- Observation: 83.9%
- Reasoning: 9.6%
- Action: 6.5%

Image Credit: https://arxiv.org/pdf/2508.21433v3

## Slide 67 — Observation Masking

![Slide 67 — Observation Masking](../images/06-agent-design-patterns/slide-67.jpg)

Build on slide 65: the diagram gains a middle column, giving (a) Raw Agent, (b) Observation Masking, (c) LLM-Summary. In (b) every turn keeps its Reasoning and Action, but Observation 1 and Observation 2 are replaced by small purple blocks, **Mask 1** and **Mask 2**; only Observation 3 is kept in full. Column (c) is the compaction stack, with Summary 1 "of T1,T2".

- Instead of having an LLM compact the context into a summary you can take old observations and truncate them.
- Especially useful for coding agents where the observations can be quite long.

Image Credit: https://arxiv.org/pdf/2508.21433v3

## Slide 68 — Observation Masking (solve rate against cost)

![Slide 68 — Observation Masking (solve rate against cost)](../images/06-agent-design-patterns/slide-68.jpg)

Three scatter plots sharing axes: Solve Rate (%) on the y-axis (ticks 20 to 50) against Instance Cost (USD) on the x-axis (ticks 0.2 to 1.2). Series: Raw Agent (black circle), Observation Masking (purple triangle), LLM-Summary (pink square). Values are approximate, read off the chart, as (cost in USD, solve rate).

| Model | Raw Agent | Observation Masking | LLM-Summary |
|---|---|---|---|
| (a) Gemini 2.5 Flash | 0.42, 33% | 0.18, 35.5% | 0.24, 36% |
| (b) Gemini 2.5 Flash (Thinking) | 0.56, 40.5% | 0.24, 36% | 0.25, 31% |
| (c) Qwen3-Coder 480B | 1.29, 53.5% | 0.61, 55% | 0.64, 54% |

Image Credit: https://arxiv.org/pdf/2508.21433v3

## Slide 69 — Context Isolation

![Slide 69 — Context Isolation](../images/06-agent-design-patterns/slide-69.jpg)

Hand-drawn diagram. A brain labelled **Plan** points with two arrows to **Agent 1** and **Agent 2**. Each agent is a dashed box containing its own context window (a hatched square) and its own brain.

Caption: Parallelize computation with isolated context windows

Image Credit: https://www.langchain.com/blog/context-engineering-for-agents

## Slide 70 — Context Isolation: Progressive Disclosure

![Slide 70 — Context Isolation: Progressive Disclosure](../images/06-agent-design-patterns/slide-70.jpg)

Screenshot of `pdf/SKILL.md`, divided into a "YAML Frontmatter" section and a "Markdown" section.

````
---
name: pdf
description: Comprehensive PDF toolkit for extracting text and tables,
merging/splitting documents, and filling-out forms.
---

## Overview

This guide covers essential PDF processing operations using Python libraries and command-line
tools. For advanced features, JavaScript libraries, and detailed examples, see ./reference.md.
If you need to fill out a PDF form, read ./forms.md and follow its instructions.

## Quick Start

```python
from pypdf import PdfReader, PdfWriter

# Read a PDF
reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")

...
````

Text at right: You don't need all tools and context in the initial prompt, you can disclose things later as needed (e.g. skill files)

Image Credit: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills

## Slide 71 — Context Management

**NOTE:** These strategies are all compatible. You can first offload knowledge to memory then compact the context. You can both use an event log to build the context and truncate the observations. Real systems are combinations of many or all of these strategies.

## Slide 72 — Recap

Section title slide.

## Slide 73 — Context Management Taxonomy

Diagram with four columns; a hatched square means "LLM Context".

| Column (colour) | Items | What the icons show |
|---|---|---|
| Write Context (red) | Long-term memories (across agent sessions); Scratchpad (within agent session); State (within agent session) | context → thought bubble, notepad, folder respectively |
| Select Context (blue) | Retrieve relevant tools; Retrieve from scratchpad; Retrieve long-term memory; Retrieve relevant knowledge | filing cabinet → tools; notepad → context; thought bubble → context; filing cabinet → context |
| Compress Context (green) | Summarize context to retain relevant tokens; Trim context to remove irrelevant tokens | large context → a brain ("Summarize") → small context; large context → scissors → small context |
| Isolate Context (orange) | Partition context in state; Hold in environment/sandbox; Partition across multi-agent | context → folder; context → jar; one context splitting to two brains |

Image Credit: https://www.langchain.com/blog/context-engineering-for-agents

## Slide 74 — Context Management Taxonomy

![Slide 74 — Context Management Taxonomy](../images/06-agent-design-patterns/slide-74.jpg)

Build on slide 73: hand-drawn red boxes and arrows are added.

- **This Wednesday** (one label, two arrows): boxes around "Long-term memories (across agent sessions)" under Write Context and "Retrieve long-term memory" under Select Context.
- **Next Monday**: a box around "Partition across multi-agent" under Isolate Context.

Image Credit: https://www.langchain.com/blog/context-engineering-for-agents

## Slide 75 — Recap

- Event Logs, Memory, Compaction, Observation Masking, and Context Isolation make up a few key design patterns for context management.
- Real systems combine these patterns together to manage the context.
- Context engineering is driven by two core principles: **keep the context focused** and **preserve continuity**.

Figure at right: a detail of slide 56, the green **Context Manager** box around the **LLM Call**.

Image Credit: https://www.anthropic.com/engineering/building-effective-agents

## Slide 76 — Case Study: Pi

Section divider. Progress bar (Workflows vs Agents, Workflow Designs, Reasoning Designs, Context Designs, Case Study) with "Case Study" highlighted.

## Slide 77 — Pi Minimalist Agent Harness

The Pi logo: blocky pixel-style lettering in salmon, blue and yellow.

## Slide 78 — Pi Design Philosophy

"Pi is a minimal agent harness. Adapt Pi to your workflows, not the other way around."

Pi is an extremely basic harness and people build tons of extensions on top to add all the features of other mainstream harnesses.

Things Pi is lacking:

- No Sub-Agents
- No Permission Checks
- No Plan Mode
- No agent to-do lists
- No bash in the background

## Slide 79 — Pi Tools

Screenshot of a table of built-in tools:

| Built-in | Purpose |
|---|---|
| `read` | Read text files and supported images |
| `bash` | Run shell commands |
| `powershell` | Run PowerShell commands on Windows |
| `edit` | Apply exact text replacements to an existing file |
| `write` | Create or overwrite a file |
| `grep` | Search file contents |
| `find` | Find paths using glob patterns |
| `ls` | List directory contents |

- Only read, bash, edit, and write are enabled by default.
- Minimal tool bloat.
- All other tools are subsets of bash.

Image Credit: https://pi.dev/docs/latest/cli#tools

## Slide 80 — Pi Agent Loop

![Slide 80 — Pi Agent Loop](../images/06-agent-design-patterns/slide-80.png)

Pi has a ReAct style loop of reasoning before acting on JSON tool calls.

Context is built as a tree, and you can return to a prior branch to continue a different thread of the conversation.

Diagram: a tree of black nodes joined by arrows pointing left to right. The main line has seven nodes. A two-node branch curves upward from the third node, and another two-node branch curves downward from the fourth.

## Slide 81 — Pi Context Management

![Slide 81 — Pi Context Management](../images/06-agent-design-patterns/slide-81.jpg)

1. Event Log to LLM Input Conversion
2. Progressive Disclosure through Skill Files
3. Compaction

Screenshot:

```
What the LLM sees:

  ┌────────┬─────────┬─────┬─────┬──────┬──────┬─────┬──────┐
  │ system │ summary │ usr │ ass │ tool │ tool │ ass │ tool │
  └────────┴─────────┴─────┴─────┴──────┴──────┴─────┴──────┘
       ↑         ↑      └───────────────┬────────────────┘
    prompt   from cmp        messages from firstKeptEntryId
```

Image Credit: https://pi.dev/docs/latest/compaction

## Slide 82 — Pi Safety

A warning triangle inside an orange-bordered box:

Pi runs at the same permissions as the process, and has no popups to ask for permission, so consider it always on auto-mode with no protections.

## Slide 83 — Recap

- Pi is designed to be a minimalist harness.
- The community has built several extensions.
- The default tools are bash, read, write, and edit.
- Pi is a ReAct style agent.
- Context is managed through event logs, progressive disclosure, and compaction.
- Pi has no safeguards built in.

The Pi logo of slide 77 is shown at right.

## Slide 84 — Summary

Section divider. Progress bar with all five parts shown in black, none highlighted.

## Slide 85 — Summary

A checklist, all five items ticked:

- Review: Workflows vs Agents
- Workflow Design Patterns
- Agent Design Patterns: Reasoning/Acting
- Agent Design Patterns: Context
- Case Study: Pi

## Slide 86 — (Next class: Memory)

***Remember*** to come to class Wednesday where we will talk about **Memory**!
