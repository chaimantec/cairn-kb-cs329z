---
title: Lecture 4 — Tool Use (slide deck)
lecture: 4
slides: 68
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture04.pdf
note: Headings use the printed slide numbers, 1 to 71. Slides 14, 66 and 67 are not in the published PDF. Slides 1-13 are PDF pages 1-13; slides 15-65 are the page after (PDF page = slide number minus 1); slides 68-71 are PDF pages 65-68 (slide number minus 3). Eight pages print no number (slides 1, 5, 6, 7, 46, 52, 53, 70); each fits only one place in the sequence.
figure_audit: 26 figure- and table-heavy slides (6, 7, 9, 11, 12, 16, 17, 25, 28, 29, 31-33, 36, 39, 41, 44-46, 53, 57, 59, 61, 64, 65, 68) were checked against high-resolution crops of the PDF by an independent reader. No error was found in a figure or table; one phrase about bold type on slide 68 was corrected. The other 9 slides with a rendered image (8, 19, 21, 23, 24, 40, 49, 52, 63) were checked later by an independent reader at 200 dpi with close-ups. No word, number or code character was wrong; the descriptions of the figures on 8, 19, 21 and 63 were made exact. Values read off charts are approximate.
images: 30 slides have a rendered image, embedded under their heading. The other 38 are the title, agendas, repeats and build steps, and text, code, formulas and tables already transcribed exactly.
---

# Lecture 4 — Tool Use: slide-by-slide

Text and figures of every slide in [`lecture04.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf), transcribed from the deck. Headings use the printed slide numbers, 1 to 71. Slides 14, 66 and 67 are not in the published PDF. Slides 1–13 are PDF pages 1–13; for slides 15–65 the PDF page is the slide number minus 1; slides 68–71 are PDF pages 65–68. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted.

**Slides that only repeat.** 15, 22, 37, 47 and 58 are the agenda with a different item highlighted. Slide 13 is slide 4 again. Slide 38 is an unfinished version of slide 39.

**Printed slips.** Slide 62's title says 16k real APIs while its bullet says "6000+ real-world APIs"; slides 38, 39 and 46 say 16k. Slide 40's Gorilla code has `'silero_sst’`, with mismatched quotation marks. Slide 32 is titled "GPT-2 Models" although its horizontal axis runs to about 6,700M parameters.

**Companion pages:** [wiki page](../../wiki/04-tool-use.md) · [transcript](../transcripts/04-tool-use.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–3 | Announcements, overview |
| 4–13 | Wrapping up RAG: lost in the middle, hallucinated citations, needle in a haystack |
| 15–18 | Why tools: multiplication and other tasks LLMs fail |
| 19–21 | What a tool is; categories; two examples |
| 22–32 | Toolformer: sample, execute, filter; results |
| 33–36 | ToolkenGPT: tools as tokens |
| 37–39 | ToolLLM and ToolBench |
| 40–46 | Gorilla: retrieval-aware training, AST matching; summary table |
| 47–51 | Standard interfaces: REST, function calling |
| 52–57 | MCP: architecture, discovery, execution, a course LMS example, authentication |
| 58–63 | Evaluation: BFCL, ToolBench |
| 64–69 | τ-bench, pass^k |
| 70–71 | Failure modes, summary |

---

## Slide 1 — CS 329Z:Engineering AI Agents: Tool Use

CS 329Z:Engineering AI Agents

**Tool Use**

Diyi Yang

A Stanford logo (red block "S" with a green tree) is in the top right corner.

## Slide 2 — Announcements

- Project proposal examples (see Canvas)
- Compute credit
  - Big thanks to Google, Tinker, Laude
  - More to come
- Homework 1 out today
- Proposal due on Oct 9 (Friday)

## Slide 3 — Lecture Overview

- Wrap up RAG (5 mins)
- Why tools? (5 mins)
- What are tools? (5 mins)
- Learning to call tools: Toolformer (15 mins)
- Scaling to many tools: Gorilla (10 mins)
- Standard interfaces: REST, function calling, MCP (15 mins)
- Evaluating tool use: BFCL, ToolBench, τ-bench (15 mins)

**Learning Objective:** understand why LLMs need tools, how models learn to call them, how tools are exposed through standard interfaces, and how tool use is evaluated

## Slide 4 — Issues with RAG

Three rounded columns, each with a yellow-highlighted heading and an icon. A red outline box surrounds "Lost in the middle" in the middle column.

| **Retrieval-side** (blue column, magnifying-glass icon) | **Reader-side** (orange column, book icon) | **Loop-side** (green column, circular-arrows icon) |
| --- | --- | --- |
| **Recall ceiling**: Missing evidence limits agent | **Lost in the middle**: Position bias (boxed in red) | **Compounding error**: Early mistakes affect later decision |
| **Stale index**: Embeddings not update | **Distraction**: Similar but irrelevant content | **No stopping rule**: Lack clear conditions for finishing |
| **Permission leak**: Use content not allowed to access | **Evidence conflict**: Sources or knowledge conflicts | **Prompt injection**: Retrieved text steers the agent |

## Slide 5 — Problem: How many documents can we use?

Why not get lots of documents and pass it to the LM?

A figure shows a box labelled **Input Context** (Document [2] is printed in bold):

```text
Write a high-quality answer for the given question using only the provided search
results (some of which might be irrelevant).

Document [1](Title: Asian Americans in science and technology) Prize in physics for
discovery of the subatomic particle J/ψ. Subrahmanyan Chandrasekhar shared...
Document [2](Title: List of Nobel laureates in Physics) The first Nobel Prize in
Physics was awarded in 1901 to Wilhelm Conrad Röntgen, of Germany, who received...
Document [3](Title: Scientist) and pursued through a unique method, was essentially
in place. Ramón y Cajal won the Nobel Prize in 1906 for his remarkable...

Question: who got the first nobel prize in physics
Answer:
```

Below it, a box labelled **Desired Answer**:

```text
Wilhelm Conrad Röntgen
```

## Slide 6 — LM’s can’t pay attention to the entire context [Liu+ 2023]

![Slide 6 — LM’s can’t pay attention to the entire context [Liu+ 2023]](../images/04-tool-use/slide-6.jpg)

Three line charts side by side. In each, the x axis is "Position of Document with the Answer" and the y axis is "Accuracy" (ticks 50 to 75). The panels are:

- "10 Total Retrieved Documents (~2K tokens)", positions 1st, 5th, 10th.
- "20 Total Retrieved Documents (~4K tokens)", positions 1st, 5th, 10th, 15th, 20th.
- "30 Total Retrieved Documents (~6K tokens)", positions 1st, 5th, 10th, 15th, 20th, 25th, 30th.

A shared legend lists six series. Values are approximate, read off the chart, in position order.

| Series (colour) | 10 docs: 1st, 5th, 10th | 20 docs: 1st, 5th, 10th, 15th, 20th | 30 docs: 1st, 5th, 10th, 15th, 20th, 25th, 30th |
| --- | --- | --- | --- |
| claude-1.3 (blue, solid) | 63, 58, 60 | 60, 56, 57, 57, 60 | 59, 55, 55, 56, 56, 56, 60 |
| claude-1.3-100k (orange, dashed) | 63, 58, 60 | 60, 56, 57, 57, 60 | 59, 55, 55, 56, 57, 56, 60 |
| gpt-3.5-turbo-0613 (purple, solid) | 77, 61, 62 | 76, 57, 54, 55, 63 | not plotted |
| gpt-3.5-turbo-16k-0613 (brown, dashed) | 77, 61, 62 | 76, 57, 54, 55, 63 | 73, 55, 50.5, 51, 52, 55, 64 |
| mpt-30b-instruct (light blue, dashed) | 60, 56, 60 | 54, 52, 52, 53, 56 | 52, 51, 51, 49, 50, 51, 54 |
| longchat-13b-16k (grey, dashed) | 72, 59, 58 | 69, 57, 55, 53, 55 | 67, 55, 53, 53, 52, 51, 55 |

The curves are mostly U-shaped: accuracy is higher when the answer document is first (and often when it is last) than when it is in the middle.

Below the charts:

Best Closed-Book performance: GPT-3.5-Turbo, ~56%

Best Oracle (only feed in relevant doc) performance: GPT-3.5-Turbo, ~88.5%

## Slide 7 — In practice: LMs cannot use many documents

![Slide 7 — In practice: LMs cannot use many documents](../images/04-tool-use/slide-7.jpg)

- Retriever performance (yellow) rises slowly to 90% recall
- RAG performance (other lines) saturates very quickly, after 10-20 documents.

Line chart on the right. X axis: "Number of Retrieved Docs" (5, 10, 20, 30, 40, 50). Y axis: "Metric" (ticks 50 to 90). Approximate values at those six x positions:

- contriever recall (yellow-orange, dashed): 68, 77, 84, 86.5, 88, 89
- gpt-3.5-turbo-16k-0613 (brown, dashed): 55, 56, 58.5, 58, 60, 60
- longchat-13b-16k (grey, dashed): 52.5, 56, 58, 58, 58, 58
- claude-1.3 (blue, solid): 52.5, 54, 55, 55, 56 (drawn up to 40 only)
- claude-1.3-100k (orange, dashed): 52.5, 54, 55, 55, 56, 55
- mpt-30b-instruct (light blue, dashed): 48, 51, 51, 52, 51, 52
- gpt-3.5-turbo-0613 (purple, solid): listed in the legend; only a point at 5 (about 55), under the brown one, can be made out

## Slide 8 — LLMs citation and hallucinations

![Slide 8 — LLMs citation and hallucinations](../images/04-tool-use/slide-8.jpg)

- Unique benefit of RAG: citing the source
- These citations themselves are generated by LLMs
- So the citations could *also be hallucinated* .. How often does that happen?

Screenshot on the right. A search bar reads "Create an itinerary for exploring Toronto over a span of two days." Below it are two panels of a Bing Chat answer. Four pink arrows run from one point (just above the "Learn more" list) to four of the small numbered citation markers: the second [1] in the left panel (after "hands-free walk"), and [4], the [3] of [3][5], and the last [3] in the right panel.

Left panel:

> Toronto is a vibrant and diverse city with many attractions and activities to suit different tastes and preferences. Here are some suggestions for creating an itinerary for exploring Toronto over two days:
>
> - **Day 1**: Start your day with a visit to the **CN Tower**, the iconic landmark that offers panoramic views of the city and beyond [1]. You can also experience the thrill of walking on the glass floor or the EdgeWalk, the world’s highest hands-free walk [1]. Next, head to the nearby **St. Lawrence Market**, one of the world’s best food markets, where you can sample a variety of cuisines and local specialties [2]. After lunch, take a stroll along **Queen West**, a trendy neighborhood with eclectic shops, galleries, cafes and street art [3]. In the evening, enjoy a show at one of the many theaters or comedy clubs in the **Entertainment District**, or catch a game at the **Scotiabank Arena** if you’re a sports fan.

Right panel:

> - **Day 2**: Explore the history and culture of Toronto at the **Royal Ontario Museum**, one of the largest and most comprehensive museums in North America, featuring exhibits on art, natural history, world cultures and more [4]. Then, hop on a ferry to the **Toronto Islands**, a group of islands that offer a relaxing escape from the city, with beaches, parks, trails and amusement rides [3][5]. You can also rent a bike or kayak to explore the islands at your own pace. For dinner, head to **Chinatown**, one of the largest and most vibrant in North America, where you can find a variety of Asian cuisines and shops [3].
>
> I hope this helps you plan your trip to Toronto. Have fun! (smiley face)
>
> **Learn more:** 1. cntower.ca 2. travel.usnews.com 3. bing.com 4. rom.on.ca 5. tripadvisor.com

## Slide 9 — LLMs citation and hallucinations (Liu et al., 2023)

The same three bullets as slide 8:

- Unique benefit of RAG: citing the source
- These citations themselves are generated by LLMs
- So the citations could *also be hallucinated* .. How often does that happen?

**Outputs are easy to read / appear useful to rater (1-5 scale)**

| System (average over all queries) | Perceived Utility (↑) | Fluency (↑) |
| --- | --- | --- |
| Bing Chat | 4.34 | 4.40 |
| NeevaAI | 4.48 | 4.43 |
| perplexity.ai | 4.56 | 4.51 |
| YouChat | 4.62 | 4.59 |
| Average | 4.50 | 4.48 |

**But precision and recall are both low..**

| System (average over all queries) | Citation Precision (%; ↑) | Citation Recall (%; ↑) |
| --- | --- | --- |
| Bing Chat | 89.5 | 58.7 |
| NeevaAI | 72.0 | 67.6 |
| perplexity.ai | 72.7 | 68.7 |
| YouChat | 63.6 | 11.1 |
| Average | 74.5 | 51.5 |

## Slide 10 — LLMs citation and hallucinations

Two overlapping screenshots.

The one behind (partly covered) is an article tagged "INVESTIGATIONS" and "FEATURED". The visible parts of its headline read "GPTZero finds… hallucinations… 2025 accepte…", and of its subtitle "GPTZero's analysis 4841 papers accep… least 100 with confirmed hallucination…". Byline: "NAZAR SHMATKO, ALEX ADAM, PA…", "JAN 21, 2026 · 26 MIN READ".

The one in front has the ICLR (International Conference On Learning Representations) logo and the heading **Taking Actions on Hallucinated References**:

> As in reviews, there are many ways an LLM could be used in the preparation of an ICLR submission, some of which might improve its quality and others that might be harmful. Similar to our approach to reviews, we ran automated LLM content detection on all submissions and flagged submissions with a high proportion of LLM-generated content to ACs. Additionally, we found one widespread issue stemming from LLM use that was relatively straightforward to detect: hallucinated references. Specifically, we found that many submissions included one or more references that referred to documents that didn’t exist and/or contained egregiously incorrect bibliographic information. To automatically detect these cases, we made use of a system that automatically extracted references from a given submission and checked them against multiple standard bibliographic databases and a standard web search. This system had a significant false positive rate (for example, it would flag a reference to a paper with a non-English title that a submission’s authors had translated to English), so we relied on area chairs to perform a first round of human review of flagged references. Then, we (the program chairs) checked all flagged references manually ourselves. Ultimately, each paper with flagged references was reviewed by at least three humans. Finally, all papers with confirmed hallucinated references were desk rejected, together with an appeal channel to take care of any erroneously flagged papers. This process partially explains the relatively high desk rejection rate at this year’s ICLR compared to past years.

## Slide 11 — Pressure Testing Claude-2.1 200K via "Needle In A HayStack"

![Slide 11 — Pressure Testing Claude-2.1 200K via "Needle In A HayStack"](../images/04-tool-use/slide-11.jpg)

Subtitle: Asking Claude 2.1 To Do Fact Retrieval Across Context Lengths & Document Depth

A heatmap. X axis: "Context Length (# Tokens)", 35 columns from 1K to 200K (1K, 7K, 13K, 19K, 24K, 30K, 36K, 42K, 48K, 54K, 60K, 65K, 71K, 77K, 83K, 89K, 95K, 101K, 106K, 112K, 118K, 124K, 130K, 136K, 141K, 147K, 153K, 159K, 165K, 170K, 177K, 182K, 188K, 194K, 200K). Y axis: "Placed Fact Document Depth", 35 rows from 0% ("Top Of Document") to 100% ("Bottom Of Document"): 0%, 0.89%, 1.19%, 1.60%, 2.13%, 2.84%, 3.78%, 5.01%, 6.61%, 8.68%, 11.31%, 14.62%, 18.68%, 23.56%, 29.26%, 35.70%, 42.70%, 50%, 57.30%, 64.29%, 70.73%, 76.43%, 81.31%, 85.38%, 88.68%, 91.31%, 93.38%, 94.98%, 96.21%, 97.15%, 97.86%, 98.39%, 98.80%, 99.10%, 100%. Colour scale: green is 100% accuracy of retrieval, yellow 50%, red 0%.

Pattern: the columns up to 19K are almost entirely green, and so is the top row (0% depth). Red cells appear from about 24K onwards, and the upper right is mostly red. The rows near the bottom of the document stay mostly green. A dashed outline encloses the upper-right region (from about 83K to 200K, narrowing diagonally downward toward the bottom right), with the callout "Claude 2.1 200K retrieval accuracy progressively decreased as context lengths increased."

Box below: **Goal: Test Claude 2.1 Ability To Retrieve Information From Large Context Windows.** A fact was placed within a document. Claude 2.1 (200K) was then asked to retrieve it. The output was evaluated (with GPT-4) for accuracy. This test was run at 35 different document depths (top > bottom) and 35 different context lengths (1K >200K tokens). Document Depths followed a sigmoid distribution.

## Slide 12 — Pressure Testing GPT-4 128K via "Needle In A HayStack"

![Slide 12 — Pressure Testing GPT-4 128K via "Needle In A HayStack"](../images/04-tool-use/slide-12.jpg)

Subtitle: Asking GPT-4 To Do Fact Retrieval Across Context Lengths & Document Depth

A heatmap with 15 context lengths on the x axis (1K, 10K, 19K, 28K, 37K, 46K, 55K, 64K, 73K, 82K, 91K, 100K, 109K, 118K, 128K) and 15 rows of "Placed Fact Document Depth" on the y axis, from "Top Of Document" to "Bottom Of Document", with ticks at 25%, 50% and 75%. Colour scale: green 100% accuracy of retrieval, yellow 50%, red 0%. All cells are green (unlabelled) except the following. Rows are counted from the top, 1 to 15; an empty entry is a green cell.

| Row (of 15) | 73K | 82K | 91K | 100K | 109K | 118K | 128K |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | | 0% | | 0% | 55% | 55% | 0% |
| 3 | 0% | 65% | | 0% | 0% | 65% | 55% |
| 4 (near the 25% tick) | | | | 65% | 65% | 40% | 0% |
| 5 | | 55% | | 65% | | 65% | |
| 6 | 55% | | | | | 65% | |
| 7 | | 85% | | 65% | | 55% | 65% |
| 8 (near the 50% tick) | | | | | | 40% | |
| 12 (near the 75% tick) | | | | | | | 65% |
| 13 | | | | | | | 65% |

A rounded box outlines rows 2 to 8 of the 100K to 128K columns, with the callout "GPT-4 retrieval accuracy **started to degrade** at large context lengths when the fact was placed between 10%-50% document depth".

Box below: **Goal: Test GPT-4 Ability To Retrieve Information From Large Context Windows.** A fact was placed within a document. GPT-4 (1106-preview) was then asked to retrieve it. The output was evaluated for accuracy. This test was run at 15 different document depths (top > bottom) and 15 different context lengths (1K >128K tokens). 2x tests were run for larger contexts for a larger sample size.

https://github.com/gkamradt/needle-in-a-haystack

## Slide 13 — Issues with RAG

The same figure as slide 4: three columns (Retrieval-side: recall ceiling, stale index, permission leak; Reader-side: lost in the middle, distraction, evidence conflict; Loop-side: compounding error, no stopping rule, prompt injection), with "Lost in the middle" boxed in red.

## Slide 15 — Lecture Overview

- Wrap up RAG (5 mins)
- Why tools? (5 mins)
- What are tools? (5 mins)
- Learning to call tools: Toolformer (15 mins)
- Scaling to many tools: Gorilla (10 mins)
- Standard interfaces: REST, function calling, MCP (15 mins)
- Evaluating tool use: BFCL, ToolBench, τ-bench (15 mins)

"Wrap up RAG" is greyed out; "Why tools?" is the next item.

## Slide 16 — LLMs Cannot Solving That?

![Slide 16 — LLMs Cannot Solving That?](../images/04-tool-use/slide-16.jpg)

Three overlapping screenshots, each partly covering the one behind.

1. At the back: "Who is the current President of the United States?" with a question-mark icon and an answer beginning "I don't have real-time data or i…" (cut off).
2. In the middle: "Does sparks of AGI (i.e., GPT4) solv…" (cut off). A chat shows the user asking "Multiply 999 by 867." and GPT4 replying "The product of multiplying 999 by 867 is…" (cut off). A yellow banner reads "**GPT4** achieves only **59% accuracy** on … multiplication." (the rest is hidden).
3. In front: a heatmap titled "Accuracy of o1-mini", with "Digits in Number 1" (1 to 20) across the top and "Digits in Number 2" (1 to 20) down the side; colour scale "Accuracy (%)" from 0 (red) to 100 (green). Source: https://x.com/yuntiandeng/status/1836114401213989366

Heatmap values (rows: digits in Number 2; columns: digits in Number 1):

| No. 2 \ No. 1 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 100 | 100 | 96.2 | 100 | 96.2 | 100 | 96.2 | 100 | 92.3 | 100 | 88.5 | 92.3 | 96.2 | 88.5 | 92.3 | 80.8 | 92.3 | 88.5 |
| 2 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 96.2 | 100 | 92.3 | 100 | 84.6 | 69.2 | 76.9 | 80.8 | 69.2 | 65.4 | 80.8 | 80.8 | 46.2 |
| 3 | 100 | 100 | 100 | 92.3 | 96.2 | 92.3 | 100 | 100 | 88.5 | 84.6 | 76.9 | 84.6 | 73.1 | 57.7 | 57.7 | 65.4 | 53.8 | 34.6 | 42.3 | 26.9 |
| 4 | 100 | 100 | 100 | 100 | 100 | 100 | 92.3 | 92.3 | 88.5 | 92.3 | 84.6 | 73.1 | 53.8 | 42.3 | 50.0 | 46.2 | 46.2 | 30.8 | 11.5 | 26.9 |
| 5 | 100 | 100 | 100 | 92.3 | 96.2 | 92.3 | 88.5 | 76.9 | 76.9 | 69.2 | 57.7 | 38.5 | 65.4 | 61.5 | 34.6 | 23.1 | 26.9 | 30.8 | 7.7 | 3.8 |
| 6 | 96.2 | 96.2 | 92.3 | 100 | 92.3 | 84.6 | 69.2 | 73.1 | 61.5 | 57.7 | 61.5 | 46.2 | 19.2 | 15.4 | 15.4 | 23.1 | 11.5 | 0.0 | 15.4 | 7.7 |
| 7 | 96.2 | 100 | 92.3 | 100 | 80.8 | 76.9 | 61.5 | 73.1 | 50.0 | 57.7 | 46.2 | 46.2 | 26.9 | 11.5 | 11.5 | 7.7 | 3.8 | 11.5 | 3.8 | 7.7 |
| 8 | 96.2 | 100 | 88.5 | 92.3 | 84.6 | 69.2 | 65.4 | 61.5 | 57.7 | 61.5 | 34.6 | 26.9 | 7.7 | 23.1 | 3.8 | 0.0 | 3.8 | 0.0 | 3.8 | 0.0 |
| 9 | 100 | 100 | 100 | 80.8 | 57.7 | 57.7 | 50.0 | 50.0 | 53.8 | 19.2 | 34.6 | 19.2 | 3.8 | 3.8 | 3.8 | 0.0 | 15.4 | 0.0 | 0.0 | 0.0 |
| 10 | 96.2 | 96.2 | 96.2 | 80.8 | 73.1 | 50.0 | 30.8 | 34.6 | 19.2 | 3.8 | 0.0 | 7.7 | 0.0 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 11 | 96.2 | 96.2 | 84.6 | 73.1 | 57.7 | 42.3 | 23.1 | 26.9 | 11.5 | 3.8 | 7.7 | 7.7 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 12 | 92.3 | 92.3 | 69.2 | 69.2 | 50.0 | 23.1 | 3.8 | 7.7 | 15.4 | 11.5 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 13 | 88.5 | 80.8 | 84.6 | 57.7 | 42.3 | 26.9 | 7.7 | 0.0 | 3.8 | 7.7 | 3.8 | 0.0 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 14 | 84.6 | 76.9 | 73.1 | 65.4 | 38.5 | 11.5 | 3.8 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 15 | 96.2 | 84.6 | 73.1 | 34.6 | 7.7 | 26.9 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 16 | 88.5 | 76.9 | 57.7 | 23.1 | 19.2 | 7.7 | 7.7 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 17 | 84.6 | 88.5 | 65.4 | 38.5 | 23.1 | 11.5 | 11.5 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 18 | 92.3 | 69.2 | 53.8 | 30.8 | 11.5 | 19.2 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 19 | 80.8 | 61.5 | 34.6 | 15.4 | 3.8 | 3.8 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 20 | 84.6 | 61.5 | 26.9 | 23.1 | 3.8 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

## Slide 17 — LLMs Struggle as Task Complexity Increases

![Slide 17 — LLMs Struggle as Task Complexity Increases](../images/04-tool-use/slide-17.jpg)

A figure labelled "(a)" with heatmaps of zero-shot accuracy and a colour bar from 0.00 (rust) through 0.50 (white) to 1.00 (blue).

**GPT4 zero-shot (Multiplication)** (lower triangle only; rows and columns are numbers of digits):

| | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | |
| 2 | 1 | 0.99 | | | |
| 3 | 1 | 0.97 | 0.59 | | |
| 4 | 0.96 | 0.78 | 0.23 | 0.04 | |
| 5 | 0.91 | 0.54 | 0.09 | 0.01 | 0 |

**GPT4 zero-shot (Puzzle)** (rows labelled 2 to 6, columns 2 to 6):

| | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| 2 | 1 | 0.9 | 0.72 | 0.6 | 0.6 |
| 3 | 0.7 | 0.6 | 0.2 | 0.1 | 0.3 |
| 4 | 0.8 | 0.2 | 0.1 | 0 | 0 |
| 5 | 0.1 | 0.1 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 |

**DP task** (by sequence length):

| Model (zero-shot) | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| GPT4 | 0.88 | 0.63 | 0.45 | 0.38 | 0.31 |
| GPT3.5 | 0.51 | 0.21 | 0.12 | 0.08 | 0.04 |
| GPT3 | 0.3 | 0.23 | 0.05 | 0.04 | 0.04 |

Caption: Zero-shot accuracy. Axes refer to problem sizes (number of digits in multiplication, number of houses and attributes in puzzle, and sequence length in the DP task) (Dziri et al., 2023)

## Slide 18 — Why Tools?

| What LLMs can’t compute | What Agents can do |
| --- | --- |
| 1. Arithmetic at scale | → Calculator, code interpreter |
| 2. Multi-step logical deduction | → Symbolic solver, verifier |
| 3. Exact, verifiable operations | → Deterministic execution |

| What LLMs never saw in training | What Agents can do |
| --- | --- |
| 1. Long-tail facts | → Web search, retrieval |
| 2. Post-cutoff events | → Live APIs, news feeds |
| 3. Private and proprietary data | → RAG over internal corpora |

| What LLMs can’t reach | What Agents can do |
| --- | --- |
| 1. Non-language interfaces (e.g., APIs, databases) | → Function calling, MCP |
| 2. The physical world | → Browsers, robots |
| 3. Live state (e.g., time, prices, sensors) | → Clocks, sensors, market data |

On the right, a two-panel SpongeBob meme: ordinary SpongeBob on top, a heavily muscled SpongeBob in a boxing ring (with Mr. Krabs) below.

## Slide 19 — What Are Tools?

![Slide 19 — What Are Tools?](../images/04-tool-use/slide-19.jpg)

An LM-used tool is a **function interface** to a computer program that runs **externally** to the LM, where the LM generates the function calls and input arguments in order to use the tool

("function interface" and "externally" are in red.)

Figure on the right: a cartoon brain wired as a circuit, with two boxes.

- Top box (blue), labelled "extend": a robot arm reaches to a globe labelled "real world"; an arrow goes from the globe to `get_time()`, and from there to a clock showing "3 pm".
- Bottom box (green): the problem "(35.223 x 1.6)² / 7 = ?". two green arrows labelled "facilitate" point from "basic textgen" (a text-cursor icon) to "calculator", which answers "① 453.7". The text-generation route is a chain of steps: "① multiply 1.6 to 35.223 yields .." → "② square the number" → "③ we then divide the number by 7 .." → "④ result is 453.7".

Wang, Zhiruo, Zhoujun Cheng, Hao Zhu, Daniel Fried, and Graham Neubig. "What are tools anyway? a survey from the language model perspective." *arXiv preprint arXiv:2403.15452* (2024).

## Slide 20 — Scenarios of Tool Use

| Category | Example Tools |
| --- | --- |
| Knowledge access | `sql_executor(query: str) -> answer: any`<br>`search_engine(query: str) -> document: str`<br>`retriever(query: str) -> document: str` |
| Computation activities | `calculator(formula: str) -> value: int \| float`<br>`python_interpreter(program: str) -> result: any`<br>`worksheet.insert_row(row: list, index: int) -> None` |
| Interaction w/ the world | `get_weather(city_name: str) -> weather: str`<br>`get_location(ip: str) -> location: str`<br>`calendar.fetch_events(date: str) -> events: list`<br>`email.verify(address: str) -> result: bool` |
| Non-textual modalities | `cat_image.delete(image_id: str) -> None`<br>`spotify.play_music(name: str) -> None`<br>`visual_qa(query: str, image: Image) -> answer: str` |
| Special-skilled LMs | `QA(question: str) -> answer: str`<br>`translation(text: str, language: str) -> text: str` |

Each category has a small icon.

## Slide 21 — Basic Tool Use Examples

![Slide 21 — Basic Tool Use Examples](../images/04-tool-use/slide-21.jpg)

Two diagrams.

Left: a user (computer icon) asks "What is 17,423 × 892?". A thought cloud reads "It is calculate(17423 × 892)", with the call highlighted in yellow. A red arrow labelled "call the tool" points from the cloud to a calculator, and a red arrow labelled "return result" points from the calculator to the reply "It is 15,541,316".

Right: a person asks "How is the weather today?". A brain (the model) thinks "It is check_weather()", with the call highlighted in lavender. An arrow labelled "call remote server" goes from the call to a "weather server" icon; an arrow labelled "return API output" goes from the server to the answer "It is sunny today"; an arrow labelled "replace" goes from the call down to the word "sunny", which is highlighted in pale yellow.

## Slide 22 — Lecture Overview

The agenda of slide 15, with the first three items greyed out; "Learning to call tools: Toolformer" is the next item.

## Slide 23 — LLMs can teach **themselves** to use tools (Schick et al., 2023)

![Slide 23 — LLMs can teach **themselves** to use tools (Schick et al., 2023)](../images/04-tool-use/slide-23.jpg)

- Toolformer trains LMs to decide which APIs to call, when to call them, what arguments to pass, and how to best incorporate the results.
- Use self-supervised learning with a handful of demonstrations for each API.

Four example texts on the right, each with its API call highlighted in a different colour:

> The New England Journal of Medicine is a registered trademark of **[QA(“Who is the publisher of The New England Journal of Medicine?”) → Massachusetts Medical Society]** the MMS.

> Out of 1400 participants, 400 (or **[Calculator(400 / 1400) → 0.29]** 29%) passed the test.

> The name derives from “la tortuga”, the Spanish word for **[MT(“tortuga”) → turtle]** turtle.

> The Brown Act is California’s law **[WikiSearch(“Brown Act”) → The Ralph M. Brown Act is an act of the California State Legislature that guarantees the public's right to attend and participate in meetings of local legislative bodies.]** that requires legislative bodies, like city councils, to hold their meetings open to the public.

## Slide 24 — Toolformer: Candidate Tools

![Slide 24 — Toolformer: Candidate Tools](../images/04-tool-use/slide-24.jpg)

- Q&A system, calculator, search engine, translation system, calendar.

Five columns, each showing an input, an arrow down to a tool icon, and an arrow down to the output:

| Tool (icon) | Input | Output |
| --- | --- | --- |
| Q&A (question bubble) | What other name is Pittsburgh known by? | The Steel City |
| Search (magnifying glass) | War memorial Flodden | […] was created in memory of the Battle of Flodden. |
| Calculator | 3435*235/9 | 89691.67 |
| Calendar | ∅ (no input) | Thursday, March 10, 2019 |
| Translation | Os Melhores Escolas em Jersey | The Best Schools in Jersey |

## Slide 25 — Toolformer: Method

![Slide 25 — Toolformer: Method](../images/04-tool-use/slide-25.jpg)

- Create a new dataset augmented with API calls
- Finetune GPT-J (6B) using this new dataset

Pipeline diagram, left to right: "LM Dataset" → "1 Sample API Calls" → "2 Execute API Calls" → "3 Filter API Calls" → "LM Dataset with API Calls". An example is written under the stages.

- LM Dataset: $\mathbf{x}_ {1:i-1}$ = "Pittsburgh is also known as"; $\mathbf{x}_ {i:n}$ = "the Steel City".
- Sample: $c_i^1$ = "What other name is Pittsburgh known by?"; $c_i^2$ = "Which country is Pittsburgh in?"
- Execute: $r_i^1$ = "Steel City"; $r_i^2$ = "United States".
- Filter: $L_i(c_i^1 \to \text{Steel City}) \lt \min(L_i(c_i^1 \to \varepsilon), L_i(\varepsilon))$ (highlighted green); $L_i(c_i^2 \to \text{United States}) \gt \min(L_i(c_i^2 \to \varepsilon), L_i(\varepsilon))$ (highlighted red).
- Result: $\mathbf{x}^{\ast}$ = "Pittsburgh is also known as [QA(What …? → Steel City)] the Steel City."

## Slide 26 — Toolformer: (1) Sample API Calls

For an input $\mathbf{x}$, select positions $i$ where $p_i \gt \tau_s$, then sample API call candidates $c_i^1, c_i^2, \ldots c_i^m$.

On the left, the first stage of the pipeline from slide 25 with $c_i^1$ and $c_i^2$. On the right, a prompt box, with a large blue arrow pointing from it to the sampled calls:

> *Your task is to add calls to a Question Answering API to a piece of text […]*
> **Input:** Pittsburgh is known as the Steel City.
> **Output:**

Below it, the model's completion, with the call highlighted in pink: "Pittsburgh is known as [QA("What other name is Pittsburgh known by?")] the Steel City."

$$p_i = p_M(\mathtt{\lt API \gt} \mid P(\mathbf{x}), x_{1:i-1})$$

## Slide 27 — Toolformer: (2) Execute API Calls

We then execute these API calls and filter out all calls which do not reduce the loss $L_i$ over the next tokens.

The pipeline up to stage 2: $c_i^1$ = "What other name is Pittsburgh known by?" gives $r_i^1$ = "Steel City"; $c_i^2$ = "Which country is Pittsburgh in?" gives $r_i^2$ = "United States".

On the right, a box with the question "What other name is Pittsburgh known by?" is joined through a "?" box to the answer "**The Steel city**". Below: "Pittsburgh is known as [QA("What other name is Pittsburgh known by?") → the Steel City] the Steel City." A blue arrow points from here to the results column.

## Slide 28 — Toolformer: (3) Filter API Calls

Weighted cross-entropy loss:

$$L_i(\mathbf{z}) = -\sum_{j=i}^{n} w_{j-i} \cdot \log p_M(x_j \mid \mathbf{z}, x_{1:j-1})$$

Compare two differences of this loss:

$$L_i^+ = L_i(\mathrm{e}(c_i, r_i))$$

(highlighted) *Both API call and execution output*

$$L_i^- = \min\left(L_i(\varepsilon), L_i(\mathrm{e}(c_i, \varepsilon))\right)$$

(highlighted) *Doing no API call and doing an API call without output*

Keep API calls larger than a threshold $\tau_f$:

$$L_i^- - L_i^+ \geq \tau_f$$

On the right, stage 3 of the slide 25 diagram with its green and red inequalities and the resulting $\mathbf{x}^{\ast}$.

## Slide 29 — Toolformer: (3) Filter API Calls - Example

![Slide 29 — Toolformer: (3) Filter API Calls - Example](../images/04-tool-use/slide-29.jpg)

A box overlaid on the stage 3 diagram. It defines $L_\bullet(\text{PREFIX}) = -\log p(\text{the Steel City.} \mid \text{PREFIX})$ and compares three prefixes:

| Case | Prefix | Loss |
| --- | --- | --- |
| A. No API Call | (Pittsburgh is known as) | **2.5** |
| B. Non-executed API Call | $L_B$(Pittsburgh is known as [QA("What other name is Pittsburgh known by?") → ?]) | **2.1** |
| C. Executed API Call | $L_C$(Pittsburgh is known as [QA("What other name is Pittsburgh known by?") → Steel City]) | **0.8** |

$$\text{Usefulness} = \min(L_A, L_B) - L_C = \min(2.5, 2.1) - 0.8 = 1.3$$

## Slide 30 — Example Text and Usefulness Scores

Three examples, each with its usefulness score in a box on the left:

| Score | Text (the API call is coloured) |
| --- | --- |
| 2.11 | The WL will be open on Friday, [Calendar() → Today is Thursday, March 9, 2017.] March 10, and Sunday, March 19 for regular hours. |
| 1.59 | If Venus had an atmosphere similar to Earth’s, then you would expect Venus’ main temperature to be 499 K rather than 735 K which is [Calculator(735 / 499) → 1.47] 1.47 times hotter. |
| -1.23 | The last time I was with [QA("Who was the last time I was with?") → The Last Time] him I asked what he likes about me. |

## Slide 31 — Toolformer Result on Diverse Tasks

![Slide 31 — Toolformer Result on Diverse Tasks](../images/04-tool-use/slide-31.png)

Grouped bar chart with three series: GPT-J (6B) (light blue), Toolformer (6B) (dark blue), GPT-3 (175B) (orange). The y axis is unlabelled; each bar carries its value.

| Task | GPT-J (6B) | Toolformer (6B) | GPT-3 (175B) |
| --- | --- | --- | --- |
| Fact Completion | 18.3 | 33.3 | 24.7 |
| Question Answering | 25.3 | 31.0 | 39.3 |
| Math | 7.7 | 37.7 | 14.7 |
| Temporal | 4.0 | 27.0 | 1.0 |
| Multilingual | 11.0 | 11.0 | 4.0 |

## Slide 32 — GPT-2 Models with and without Toolformer

![Slide 32 — GPT-2 Models with and without Toolformer](../images/04-tool-use/slide-32.jpg)

Three line charts: "LAMA" (y 0 to 30), "Math Benchmarks" (y 0 to 30) and "QA Benchmarks" (y 0 to 40). The x axis of each is "Model Parameters (M)", 0 to about 6700. There are two model series, Toolformer (blue) and Toolformer (disabled) (red), and a dotted purple horizontal reference line labelled GPT3. Values are approximate, at the plotted model sizes (about 120, 350, 770, 1,600 and 6,700 M):

| Chart / line | 120M | 350M | 770M | 1600M | 6700M |
| --- | --- | --- | --- | --- | --- |
| LAMA, Toolformer | 8 | 11 | 18 | 23 | 29 |
| LAMA, Toolformer (disabled) | 8 | 11 | 12 | 14 | 18.5 |
| Math, Toolformer | 1.5 | 1.5 | 7.5 | 14.5 | 26.5 |
| Math, Toolformer (disabled) | 1.5 | 1.5 | 2 | 1.5 | 11 |
| QA, Toolformer | 8 | 11 | 13 | 19 | 31 |
| QA, Toolformer (disabled) | 5 | 6.5 | 8 | 12 | 28 |

GPT3 reference line: about 24.5 (LAMA), 14.5 (Math), 39 (QA). Toolformer passes the GPT3 line on LAMA and on Math as size grows, but stays below it on QA.

## Slide 33 — View Tools as “Words”? Toolken GPT [Hao et al., 2024]

![Slide 33 — View Tools as “Words”? Toolken GPT [Hao et al., 2024]](../images/04-tool-use/slide-33.jpg)

- Represent each tool as a token (“toolken”) and learns an embedding for it.
- Once a toolken is triggered, LM will complete arguments for the tool to execute.

Diagram. On the left, a list of tokens, each with a row of embedding cells ("Embeddings") and a bar in a "Token Dist." column:

- Word Tokens: "Liverpool", "1", "find"
- KB Toolkens (orange): winner_of, father_of
- Math Toolkens (blue): square, GCD (square has the longest bar)
- Robot Toolkens (pink): grab, walk

On the right, a worked example in two modes.

**Reasoning mode** box: "*Question:* John has a rectangular garden, of which the length is 64 meters and the width is 48 meters. He wants to divide the garden into identical square sections, each with the largest possible area. What’s the area of each section?" A GCD toolken is applied to (64, 48). "*Answer:* The maximal side length of each section is 16 meters. Therefore, the area is 256." (256 written in a blank).

A dashed red arrow goes from the blank back to the token distribution, then "① mode switch" leads to the **Tool mode** box ("Argument completion"): "[square] demonstrations. The maximal side length of each section is 16 meters, so the area is <square>(16)". "② call the tool" leads to **Execution**: square(16) → 256. "③ fill in text" leads from execution back into the answer.

## Slide 34 — ToolkenGPT Framework

- LLM predicts the next token (either a word or a toolken)

$$P(t_i \mid t_{\lt i}) = \mathrm{softmax}([W_\nu; W_\tau] \cdot h_{i-1})$$

Five boxes in a row joined by arrows:

1. **Toolken predicted**: mode switch
2. **Generation pauses**: context moved to a new prompt
3. **Tool-mode prompt**: demos in `[tool](args)` syntax
4. **Arguments filled**: ICL does the easy work
5. **Tool executes**: return value re-enters reasoning mode

## Slide 35 — Learning Toolken Embeddings

*“the area is 256 square feet”*

| | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **s** | the | area | is | 2 | 5 | 6 | square | feet |
| **s′** | the | area | is | **[square]** (red) | [N/A] | [N/A] | square | feet |

- [square]: toolken, predicted at the first result token
- [N/A]: the result tokens, skipped in the loss

Annotation in red: "loss only at toolken positions".

$$\mathcal{L}(W_\tau) = \sum_{(s,s') \in \mathcal{D}} \sum_{i=1 \ldots N} -\log P(t'_i \mid t_{\lt i}) \cdot \mathbb{1}[t'_i \neq \text{N/A}]$$

**Training data:** dataset with groundtruth tool calls; synthetic data

## Slide 36 — ToolkenGPT involving different numbers of tools

![Slide 36 — ToolkenGPT involving different numbers of tools](../images/04-tool-use/slide-36.jpg)

Table on the left (the Multi-Hops column is circled with a red rounded box; the last row is in bold values):

| Method | GSM8K-XL (4) | FuncQA (13) One-Hop | FuncQA (13) Multi-Hops |
| --- | --- | --- | --- |
| 0-shot ChatGPT | 0.17 | 0.55 | 0.09 |
| CoT [65] | 0.18 | 0.20 | 0.03 |
| ReAct [69] | 0.32 | 0.57 | 0.06 |
| ToolkenGPT (Ours) | **0.33** | **0.73** | **0.15** |

Line chart on the right. X axis: "Number of relations (used tools) in test set" (30, 60, 100, 234). Y axis: "Accuracy" (ticks 0.2 to 1.0). Five series, approximate values at 30, 60, 100, 234:

- ToolkenGPT (sup) (blue): 0.98, 0.97, 0.97, 0.93
- ToolkenGPT (syn) (orange): 0.59, 0.39, 0.32, 0.25
- ICL (green): 0.50, 0.24, 0.14, 0.08
- ICL (desc) (red): 0.21, 0.14, 0.13, 0.06
- Prompting (purple): 0.23, 0.21, 0.19, 0.19

## Slide 37 — Lecture Overview

The agenda of slide 15, with the first four items greyed out; "Scaling to many tools: Gorilla" is the next item.

## Slide 38 — ToolLLM: Enable LLMs to Use 16k+ APIs

Fine-tune LLaMA to obtain an LLM ToolLLaMA, and equip it with a neural API retriever to recommend appropriate APIs for each instruction

Pipeline diagram (only its left, data-construction and training part is shown on this slide):

- "RapidAPI" → (dashed) "API Collection" → "Instruction Generation" → "Solution Path Annotation" → (dashed) "ToolBench" (open book icon).
- A ChatGPT logo has dashed arrows to both Instruction Generation and Solution Path Annotation.
- A green dashed arrow labelled "Instructions & relevant APIs" goes from Instruction Generation to "API Retriever".
- A dashed arrow goes from ToolBench to "LLaMA", and a green arrow labelled "SFT" goes from LLaMA to "ToolLLaMA".

https://github.com/OpenBMB/ToolBench

## Slide 39 — ToolLLM: Enable LLMs to Use 16k+ APIs

![Slide 39 — ToolLLM: Enable LLMs to Use 16k+ APIs](../images/04-tool-use/slide-39.jpg)

The same text, link and diagram as slide 38, now with the title "Data Construction & **Train** & **Inference**" ("Train" in green, "Inference" in orange) and the inference part added on the right, in orange arrows:

- "Instruction" → "API Retriever" → "Retrieved APIs" (icons) → ToolLLaMA.
- ToolLLaMA loops with RapidAPI, marked "x N" (dashed arrows).
- ToolLLaMA → "Final Answer" → "ToolEval" (checklist icon).

## Slide 40 — Arising Issue in Tool Use and Hallucination

![Slide 40 — Arising Issue in Tool Use and Hallucination](../images/04-tool-use/slide-40.jpg)

Prompt: Help me find an API to convert the spoken language in a recorded audio to text using Torch Hub.

Three columns of model output. In the code, the parts noted as highlighted are shaded red on the slide.

**GPT-4** (red cross, "Hallucinate!"); `'asr',` and `source='local')` are highlighted:

```text
<domain>: Speech-to-Text
<api_provider>: TorchHub
<code>:
asr_model =
     torch.hub.load(
     'snakers4/silero-models',
     'asr',
     source='local')
result =
     asr_model.transcribe(
     audio_path)
```

**Claude** (red cross, "Wrong library!"); the three lines from `Torchaudio.pipelines.` to `"audio.wav")` are highlighted:

```text
<domain>: Audio-Translation
<api_provider>: Pytorch
<code>:
import torchaudio
translation =
     Torchaudio.pipelines.
     WAV2VEC2_ASR_PIPELINE(
     "audio.wav")
```

**Gorilla** (green check, "Good to go!"):

```text
<domain>: Speech-to-Text
<api_provider>: TorchHub
<code>:
asr_model =
     torch.hub.load(
     'snakers4/silero-models',
     'silero_sst’)
result =
     asr_model.transcribe(
     audio_path)
```

## Slide 41 — Gorilla: LLMs connected with massive APIs (Patil et al., 2023)

![Slide 41 — Gorilla: LLMs connected with massive APIs (Patil et al., 2023)](../images/04-tool-use/slide-41.jpg)

A diagram in two parts.

Top row, left to right: screenshots of model hubs (PyTorch Hub in front) → a JSON file icon → a chat-bubbles icon → the Gorilla logo. Captions:

- "Dataset curation: 1,645 API calls. 94 from Torch Hub (exhaustive), 626 from TensorFlow Hub v2 (exhaustive) and 925 from HuggingFace (Top 20 in each domain)."
- "Self-instruct with in-context examples to generate 16,450 {instruction,API} pairs"
- "This is then used to train Gorilla-7B"

Bottom (inference): the curated data feeds an "API Database" (entries such as "API: torch.hub.load(…)"). A user's request, "I want to see some cats dancing in celebration!", goes to an "Information Retriever", which also reads the API Database. Its output is the model input:

```text
Input:
###Task: Generate image from text
###Reference API: StableDiffusionPipeline.from_pretrained (…)
```

This goes to Gorilla, which outputs `API:StableDiffusionPipeline.from_pretrained(stabilityai/stable-diffusion-2-1)`, leading to "Execution Results!", a picture of dancing cats. A second path labelled "Zero-shot" goes from the user's request directly to Gorilla.

## Slide 42 — Data: Scaling to Many Tools

- APIs: HuggingFace’s “The Model Hub”, PyTorch Hub, and TensorFlow Hub
- 1645 API calls in json format `{domain, framework, functionality, api_name, api_call, api_arguments, environment_requirements, example_code, performance, description}`
- Use GPT-4 to generate synthetic instruction data

Below, the top row of the slide 41 diagram with its three captions (dataset curation of 1,645 API calls; self-instruct to generate 16,450 {instruction,API} pairs; used to train Gorilla-7B).

## Slide 43 — Retrieval Aware Training

- Fine-tune the model to use or ignore retrieval context
- Introduce correct and incorrect retrieval during instruction fine-tuning
- RAT ensures the model is robust to low-quality retrieval

**Gorilla Inference**: zero-shot or retrieval

Beside it, the inference part of the slide 41 diagram (user request → Information Retriever with API Database → Gorilla → API call → execution result, plus the "Zero-shot" path).

## Slide 44 — AST Sub-Tree Matching to measure hallucination

![Slide 44 — AST Sub-Tree Matching to measure hallucination](../images/04-tool-use/slide-44.jpg)

The call, printed in red:

```python
torch.hub.load(’pytorch/vision:v0.10.0’,
       ‘densenet121’, pretrained=True)
```

An arrow goes down from it to a chain of tree nodes: torch — hub — load — pytorch/vision — densenet121 — pretrained = True. An "element of" symbol ($\in$) relates this chain to a larger API tree on the right:

- torch
  - utils
    - model_zoo
  - hub
    - load
      - repo: pytorch/vision
        - model: densenet161
        - model: densenet121
          - pretrained: True
          - pretrained: False
        - model: densenet201
      - repo: huggingface/pytorch-transformers
  - Tensor

The nodes and edges torch → hub → load → repo: pytorch/vision → model: densenet121 are drawn in orange.

## Slide 45 — Improved accuracy with reduced hallucination

![Slide 45 — Improved accuracy with reduced hallucination](../images/04-tool-use/slide-45.jpg)

Top row: three bar charts of Accuracy (0 to 100).

| Model (bar colour) | Torch Hub with GPT-Retriever | HuggingFace with GPT-Retriever | Tensorflow Hub with GPT-Retriever |
| --- | --- | --- | --- |
| LLAMA (red) | 14.51 | 10.17 | 15.62 |
| GPT-3.5 (blue) | 60.21 | 47.34 | 65.59 |
| GPT-4 (orange) | 59.13 | 44.57 | 43.94 |
| Claude (purple) | 60.21 | 41.37 | 55.62 |
| Gorilla (green) | 61.82 | 47.45 | 64.96 |

Bottom row: four scatter plots with x axis "Hallucination" (0 to 100) and y axis "Accuracy" (0 to 100). A large arrow in the first, labelled "Better", points to the upper left (higher accuracy, less hallucination). Values are approximate, as (hallucination, accuracy):

| Model (marker) | 0-shot | with BM25-Retriever | with GPT-Retriever | with Oracle Retriever |
| --- | --- | --- | --- | --- |
| Gorilla (green star) | (8, 72) | (5, 34) | (4, 58) | (3, 84) |
| GPT-3.5 (blue) | (34, 36) | (6, 37) | (4, 58) | (3, 84) |
| GPT-4 (orange) | (51, 26) | (21, 29) | (15, 49) | (16, 69) |
| Claude (purple) | (77, 11) | (14, 30) | (13, 53) | (15, 72) |
| LLAMA (red) | (33, 0) | (77, 7) | (76, 13) | (81, 15) |

## Slide 46 — Learning to Use Tools: Summary

| | Toolformer | ToolkenGPT | ToolLLM | Gorilla |
| --- | --- | --- | --- | --- |
| **Tool call is** | text | one new token | ReAct-style trace | text, API call code |
| **What is trained** | model (GPT-J 6B) | embeddings | model (LLaMA 7B) | model (LLaMA 7B) |
| **Labels** | self-supervised | ground-truth or synthetic calls | ChatGPT traces | GPT-4 self-instruct |
| **Learns when** | loss filter | embedding | fine-tuning | fine-tuning |
| **Learns what** | fine-tuning | in-context | fine-tuning | fine-tuning |
| **Scale** | 5 tools | 234 tools | 16k APIs | 1.6k APIs |

## Slide 47 — Lecture Overview

The agenda of slide 15, with the first five items greyed out; "Standard interfaces: REST, function calling, MCP" is the next item.

## Slide 48 — Why Standard Interfaces?

Two boxes, with an arrow from the left (grey) to the right (dark red).

| Left box (grey) | Right box (dark red) |
| --- | --- |
| Change the **model** to fit the tools | Change how the **tools** are described so any model can use them |
| Toolformer, ToolkenGPT, Gorilla: every new API means another training | REST, function calling, MCP: a schema at runtime instead of fine-tune per API |

## Slide 49 — Standard Interfaces: Three Generations

![Slide 49 — Standard Interfaces: Three Generations](../images/04-tool-use/slide-49.png)

Three boxes in a row, joined by arrows from left to right.

**Human-facing: REST API** (orange)

- endpoints + docs
- auth per service
- LLM must read docs and hand-write requests
- no machine-readable contract

Example: `GET /v1/weather?city=SF`

**Model-facing: Function Calling** (green)

- JSON schema per tool
- model emits name + args
- harness validates and dispatches
- schemas live in codebase

Example:

```json
{"name":"get_weather",
 "arguments":{"city":"SF"}}
```

**Ecosystem-facing: MCP** (blue)

- one protocol, any client
- servers expose tools, resources, prompts
- discovery at runtime
- write once, reuse across hosts

Example: `tools/list` → `tools/call`

## Slide 50 — REST APIs: Tools Over HTTP

```http
GET  https://api.weather.com/v1/current?city=Stanford

200  {"temp_f": 74, "conditions": "sunny"}
```

**GET** read   **POST** create   **PUT** update   **DELETE** remove

Limitation: the model must know the URL, parameter names and response shape

## Slide 51 — Function Calling: Tools as JSON Schemas

Two code boxes, with an arrow from **Tool Schema** to **Model Output**.

Tool Schema:

```json
{ "name": "get_weather",
  "description": "Current weather",
  "parameters": {
    "type": "object",
    "properties": {
      "city": {"type": "string"} },
    "required": ["city"] } }
```

Model Output:

```json
{ "tool_call": {
    "name": "get_weather",
    "arguments": {"city": "Stanford"} } }
```

**schema** tool inputs   **tool_call** model output   **result** back to the model

Limitation: a tool written for one API has to be rewritten for the next

## Slide 52 — Model Context Protocol (MCP)

![Slide 52 — Model Context Protocol (MCP)](../images/04-tool-use/slide-52.jpg)

Diagram with a central blue box, "MCP — Standardized protocol", joined by two-headed arrows ("Bidirectional data flow") to three boxes on each side.

- Left, "AI applications": **Chat interface** (Claude Desktop, LibreChat); **IDEs and code editors** (Claude Code, Goose); **Other AI applications** (5ire, Superinterface).
- Right, "Data sources and tools": **Data and file systems** (PostgreSQL, SQLite, GDrive); **Development tools** (Git, Sentry, etc.); **Productivity tools** (Slack, Google Maps, etc.).

## Slide 53 — MCP Architecture: MCP Host, MCP Client, MCP Server

![Slide 53 — MCP Architecture: MCP Host, MCP Client, MCP Server](../images/04-tool-use/slide-53.jpg)

Diagram. A yellow box "MCP Host (AI Application)" contains MCP Client 1, 2, 3 and 4. Each client has a line labelled "Dedicated connection" to a server below:

- Client 1 to "MCP Server A - Local (e.g. Filesystem)"
- Client 2 to "MCP Server B - Local (e.g. Database)"
- Clients 3 and 4 both to "MCP Server C - Remote (e.g. Sentry)"

## Slide 54 — MCP: Tool Discovery (tools/list)

REQUEST:

```json
{ "jsonrpc": "2.0", "id": 2,
  "method": "tools/list",
  "params": { "_meta": { … } } }
```

RESPONSE:

```json
{ "id": 2, "result": { "tools": [
  { "name": "weather_current",
    "title": "Weather Information",
    "description": "Current weather for a location",
    "inputSchema": { "type": "object",
      "properties": {
        "location": {"type": "string"},
        "units": {"enum": ["metric", "imperial"]} },
      "required": ["location"] } },
  { "name": "calculator_arithmetic", … } ],
  "ttlMs": 300000 } }
```

**“What tools do you have?”**

- Server returns a list
- Each tool has a name, description and JSON inputSchema

## Slide 55 — MCP: Tool Execution (tools/call)

REQUEST:

```json
{ "jsonrpc": "2.0", "id": 3,
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": {
      "location": "Stanford",
      "units": "imperial" },
    "_meta": { … } } }
```

RESPONSE:

```json
{ "id": 3, "result": {
    "content": [
      { "type": "text",
        "text": "Current weather in Stanford:
         68°F, partly cloudy, wind W 8 mph" }
    ] } }
```

**“Run this tool with these arguments”**

- **name** picks a listed tool
- **arguments** follow its inputSchema
- Result is a content array the host hands back to the LLM

## Slide 56 — Example: Course LMS API → MCP Tools

On the left, each REST route has an arrow to an MCP tool (the `post_grade` box is outlined in red):

| REST route | MCP tool |
| --- | --- |
| GET /assignments | list_assignments |
| GET /submissions | get_submissions |
| POST /grade | post_grade |

On the right:

```python
from fastmcp import FastMCP
import httpx

api = httpx.AsyncClient(
    base_url="https://lms.stanford.edu/api/v1")

spec = (await api.get("/openapi.json")).json()

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=api,
    name="Course MCP",
)

# → list_assignments, get_submissions, post_grade
```

https://gofastmcp.com/integrations/openapi

## Slide 57 — Example: Inbound vs. Outbound Auth

![Slide 57 — Example: Inbound vs. Outbound Auth](../images/04-tool-use/slide-57.png)

On the left, a stack of layers from top to bottom: **Agent**; a dashed red band "inbound · AGENT_TOKEN"; **Course MCP server**; a dashed grey band "outbound · LMS_TOKEN"; **LMS REST API**.

On the right:

```python
import os, httpx
from fastmcp import FastMCP
from fastmcp.server.auth.providers.jwt import StaticTokenVerifier

# outbound: server → LMS
api = httpx.AsyncClient(
    base_url="https://lms.stanford.edu/api/v1",
    headers={"Authorization":
             f"Bearer {os.environ['LMS_TOKEN']}"})

# inbound: agent → server
who_may_call = StaticTokenVerifier(tokens={
    os.environ["AGENT_TOKEN"]: {"client_id": "ta-agent"}})

mcp = FastMCP.from_openapi(openapi_spec=spec, client=api,
                           name="Course MCP", auth=who_may_call)
mcp.run(transport="http", port=8001)
```

https://gofastmcp.com/servers/auth/token-verification

## Slide 58 — Lecture Overview

The agenda of slide 15, with the first six items greyed out; "Evaluating tool use: BFCL, ToolBench, τ-bench" is the next item.

## Slide 59 — BFCL: Berkeley Function-Calling Leaderboard (Patil et al., 2025)

A leaderboard screenshot with colour-coded columns. The column groups are Agentic (Web Search, Memory), Multi Turn (Multi turn) and Single Turn (Non-live (AST), Live (AST)); each score is an overall accuracy.

| Rank | Overall Acc | Model | Cost (\$) | Web Search | Memory | Multi turn | Non-live (AST) | Live (AST) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 77.47 | Claude-Opus-4-5-20251101 (FC) | 86.55 | 84.5 | 73.76 | 68.38 | 88.58 | 79.79 |
| 2 | 73.24 | Claude-Sonnet-4-5-20250929 (FC) | 43.73 | 81 | 64.95 | 61.37 | 88.65 | 81.13 |
| 3 | 72.51 | Gemini-3-Pro-Preview (Prompt) | 298.47 | 80 | 61.72 | 60.75 | 90.65 | 83.12 |
| 4 | 72.38 | GLM-4.6 (FC thinking) | 4.64 | 77.5 | 55.7 | 68 | 87.56 | 80.9 |
| 5 | 69.57 | Grok-4-1-fast-reasoning (FC) | 17.26 | 82.5 | 53.98 | 58.87 | 88.27 | 78.46 |

https://gorilla.cs.berkeley.edu/leaderboard.html — Leaderboard snapshot, Nov 2025

## Slide 60 — Berkeley Function Calling Leaderboard

- **BFCL:** a comprehensive evaluation framework of a LLM’s ability to invoke functions (also known as tool calling)
- **Evaluation:**
  - Abstract syntax tree (AST) based offline evaluation
  - Execution of the function for real-world evaluation
  - State based evaluation for multi-step and multi-turn function calls
- **Datasets:**
  - Sourced from real-world use-cases
  - Establish different taxonomies for function calling
  - Evaluation Python, C++, Java, SQL, …
  - Tests relevance and irrelevance (none of the function choices provided are relevant to the user query)

https://icml.cc/virtual/2025/poster/46593

## Slide 61 — Example Function Calls

![Slide 61 — Example Function Calls](../images/04-tool-use/slide-61.jpg)

| | Multiple Functions | Parallel Functions | Relevance Detection |
| --- | --- | --- | --- |
| **USER** | What is 2 + 3? | What is (2+3) and (4+5)? | What is 2\*3? |
| **FUNCTIONS** | add(a, b), mult(a, b) | add(a, b) | add(a, b) |
| **AGENT** | add(a=2, b=3) | add(a=2, b=3), add(a=4, b=5) | Error: request is multiplication; only add is available. (shaded pink) |

On the right, a sunburst chart of test categories with their counts, from the centre outward:

- **Crowd-Sourced (2251)** (blue)
  - AST (1351): Simple (258), Multiple (1053), Parallel (16), Parallel Multiple (24)
  - Hallucination Measure (900): Irrelevance (882), Relevance (18)
- **Single-Turn (1700)** (orange)
  - AST (1150): Simple (Python) (400), Parallel Multiple (200), Parallel (200), Multiple (200), Simple (Java) (100), Simple (JS) (50)
  - Execute (310): Simple (Python) (100), Simple (REST) (70), Parallel (50), Multiple (50), Parallel Multiple (40)
  - Hallucination Measure (240): Irrelevance (240)
- **Multi-Turn (800)** (pink)
  - State & Response Based (800): Base (200), Long Context (200), Miss Func (200), Miss Param (200)
- **Agentic (300)** (green)
  - Middle ring: GraphQL (100) and Sub-String (200); outer ring: Database (SQL) (100), Memory (100), Web Search (100)

## Slide 62 — ToolBench / ToolLLM: 16k Real APIs (Qin et al., 2023)

- Crawl 6000+ real-world APIs from RapidAPI, and curate realistic human instructions that involve them

Below, the complete ToolLLM pipeline diagram of slide 39 ("Data Construction & Train & Inference").

https://github.com/OpenBMB/ToolBench

## Slide 63 — ToolBench / ToolLLM: 16k Real APIs (Qin et al., 2023)

![Slide 63 — ToolBench / ToolLLM: 16k Real APIs (Qin et al., 2023)](../images/04-tool-use/slide-63.jpg)

A two-panel figure.

**Left: the RapidAPI hierarchy**, with three levels.

- Category / Collection: two separate branches under RapidAPI. The one on the side labelled "Category" holds Finance, Movies and Jobs; the one on the side labelled "Collection" holds Top QR Code APIs and "…"
- Tool (under Movies): Star Wars Characters, Streaming Availability, …, IMDB Search
- API (under Streaming Availability): GET Services, GET Search By Title, …, GET Genres

"API Documentation" for Search By Title:

> **API Name**: Search By Title. **API Description**: Search movies and series by title, …
> **Required Parameters**: (1) title (*string, title to search for*), (2) country (*string, …*)
> **Optional Parameters**: (1) show_type (*string, Type of shows to include in the results, either “movie”, “series”, or “all”. Default is “all”*), (2) output_language (string, …)
> **Code Snippets**: GET /v2/search/title?title=batman&country=us&show…
> **Example Response**: type:"movie", title:"Batman", overview:"Japanese…

**Right: how instructions are generated.**

1. Single-tool instructions: in a Category → Tool → API tree, the sampled APIs all sit under one tool.
2. plus 3. Intra-category multi-tool instructions and intra-collection multi-tool instructions: in a Category / Collection → Tool → API tree, the sampled APIs come from more than one tool under the same category or collection.

The "Sampled APIs" and their documentation (Sampled API1: API Name: xxx, API Description: xxx, Required Parameters: xxx, …; Sampled API2: …) go to ChatGPT, which produces "Instructions & Relevant APIs". Example: Instruction: "We are planning a movie night in the mountains. Can you suggest …"; Relevant APIs: API1, API2, API5…

## Slide 64 — τ-bench: Tool-Agent-User Interaction (Yao et al., 2024)

![Slide 64 — τ-bench: Tool-Agent-User Interaction (Yao et al., 2024)](../images/04-tool-use/slide-64.jpg)

**(a) τ-bench setup.** Three stacked boxes: Tools, Agent and User, with two-headed arrows between Tools and Agent and between Agent and User.

- **Tools** (database icon): get_user_details, book_reservation, …, cancel_reservation, update_reservation_flights
- **Agent**, *Domain policy as system prompt*: "Current time is 2024-5-15 15:00:00 EST. - Basic economy cannot be modified. - Basic economy cannot be cancelled after 24 hours of booking… (more rules omitted)"
- **User**, *User instruction as system prompt*: "You are mia_li_2017, and want to change the your most recent reservation to fly to SF instead of LA on the same day. If change is not possible, you want the agent to cancel and rebook … You are concise."

**(b) Example trajectory in τ-airline:**

| Speaker | Message |
| --- | --- |
| User | Change flight …… |
| Agent | get_reservation_details[JK9O19] |
| Database (*Read database*) | {‘cabin’: ‘basic_economy’, ‘created_at’: ‘20240514-1800’…} |
| Agent | JK9O19 is basic economy and cannot be changed. But since it is within 24h, I can cancel it and book a new one. Do you want me to do it? |
| User | Oh… In that case just cancel it |
| Agent | cancel_reservation[JK9O19] |
| Database (*Write database*) | {…, ’status’: ‘cancelled’} …… |

## Slide 65 — Pass^k to reward reliability and consistency

$$\mathrm{pass}^{\wedge}k = \mathbb{E}_{\text{task}}\left[\binom{c}{k} \Big/ \binom{n}{k}\right]$$

(in red) P(all $k$ sampled trials succeed), given $c$ of $n$ succeed

$$\mathrm{pass@}k = 1 - \mathbb{E}_{\text{task}}\left[\binom{n-c}{k} \Big/ \binom{n}{k}\right]$$

(in red) P(≥1 of $k$ sampled trials succeeds), given $c$ of $n$ succeed

| | τ-retail | τ-airline |
| --- | --- | --- |
| **Databases** | 500 users, 50 products, 1,000 orders | 500 users, 300 flights, 2,000 reservations |
| **API tools** | 7 write, 8 non-write | 6 write, 7 non-write |
| **Tasks** | 115 | 50 |

## Slide 68 — τ-bench results: models, methods and pass^k

![Slide 68 — τ-bench results: models, methods and pass^k](../images/04-tool-use/slide-68.jpg)

The slide has no title. It reproduces a table and two figures.

**Table 2:** Pass^1 across models via function calling, except Llama-3 via text-ReAct. Average is weighted by domains, not by tasks. (The gpt-4o scores are in bold.)

| Model | retail | airline | avg |
| --- | --- | --- | --- |
| gpt-4o | **61.2** | **35.2** | **48.2** |
| gpt-4-turbo | 57.7 | 32.4 | 45.1 |
| gpt-4-32k | 56.5 | 33.0 | 44.8 |
| gpt-3.5-turbo | 20.0 | 10.8 | 15.4 |
| claude-3-opus | 44.2 | 34.7 | 39.5 |
| claude-3-sonnet | 26.3 | 27.6 | 27.0 |
| claude-3-haiku | 19.0 | 14.4 | 16.7 |
| gemini-1.5-pro | 21.7 | 14.0 | 17.9 |
| gemini-1.5-flash | 17.4 | 26.0 | 21.7 |
| mistral-large | 30.7 | 22.4 | 26.6 |
| mixtral-8x22b | 17.7 | 31.6 | 24.7 |
| meta-llama-3-70B | 14.8 | 14.4 | 14.6 |

**Figure 3:** pass^1 across models/methods in τ-retail. Grouped bar chart (y ticks 0 to 60) with three series: FC (green), ReAct (orange), Act (blue). Approximate values:

| Model | FC | ReAct | Act |
| --- | --- | --- | --- |
| gpt-4o | 61 | 53 | 40 |
| gpt-4-turbo | 58 | 38 | 34 |
| gpt-4-32k | 57 | 40 | 19 |
| gpt-3.5-turbo | 23 | 9 | 10 |

**Figure 4:** pass^k (solid) and pass@k (dotted) in τ-retail. Line chart, y from 0 to 100, x is "k=#trials" (ticks 1, 2, 4, 8, 16, 32). Five models, each with a solid and a dotted curve. As $k$ grows, pass^k falls and pass@k rises. Only gpt-4-turbo is drawn beyond $k = 8$. Approximate values:

| Model (colour) | pass^1 | pass^8 | pass@8 |
| --- | --- | --- | --- |
| gpt-4o (orange) | 61 | 25 | 89 |
| gpt-4-turbo (blue) | 58 | 21 | 88 |
| gpt-4-32k-0613 (green) | 57 | 17 | 89 |
| claude-3-opus (purple) | 44 | 10 | 85 |
| gpt-3.5-turbo (red) | 20 | 3 | 45 |

For gpt-4-turbo, pass^k is about 12 at $k = 16$ and about 4 at the right end of the curve (beyond 32), where pass@k is about 95.

## Slide 69 — τ-bench Has Evolved

A screenshot of a timeline, newest first. Each entry has "Paper" and "Blog" links, except the task audit, which has only "Blog".

| Release (tag) | Date | Description | Domains line |
| --- | --- | --- | --- |
| τ-voice (τ³-BENCH) | March 2026 | Real-time voice: full-duplex conversations with interruptions, accents, and background noise — the same task rigor, now in speech. | Voice mode: Retail, Airline, Telecom, Banking |
| τ-knowledge (τ³-BENCH) | March 2026 | Knowledge-intensive tasks: agents retrieve and reason over a realistic knowledge base of ~700 documents, combining retrieval with policy application. | Adds domain: Banking |
| Task audit & fixes (τ³-BENCH) | February 2026 | Audited and fixed 50+ tasks across the airline and retail domains — correcting expected actions, ambiguous instructions, and impossible constraints. | Updates: Retail, Airline |
| τ²-bench | June 2025 | Dual control: the user can now act on the world too. Agents must guide users through steps only the user can perform, not just act on their behalf. | Adds domain: Telecom |
| τ-bench | June 2024 | The original benchmark for tool-agent-user interaction. Agents converse with a simulated user and call tools, scored against verifiable database outcomes with the $\text{pass}^k$ reliability metric. | Domains: Retail, Airline |

## Slide 70 — Failure Modes in Tool Use

Three columns.

**Single call** (blue)

- **Selection:** wrong tool, or a tool when none was needed
- **Arguments:** made-up fields, wrong types or units
- **Hallucinated tool:** calls an API that doesn't exist

**Multi-step chain** (orange)

- **Sequencing:** skips a prerequisite call, wrong order
- **Recovery:** retries the same failing call instead of backing off

**Conversation** (green)

- **Policy:** acts where the rules say not to
- **Interaction:** assumes instead of asking the user
- **Non-determinism:** passes once, fails on the retry (pass^k)

## Slide 71 — Lecture Summary

A checklist:

- **Why tools:** what LLMs didn’t see in training, or can't reach
- **Toolformer:** the LM teaches itself which APIs to call, when, and with what args
- **Gorilla:** train on 1.6k API; AST matching measures hallucination
- **REST / function calling/ MCP:** from hand-written requests to tools/list, tools/call
- **BFCL / ToolBench / τ-bench:** single call, multi-step chain, tool-agent-user
- **Failure modes:** wrong tool, made-up arguments, wrong order
