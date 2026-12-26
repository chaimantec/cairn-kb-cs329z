---
title: Lecture 3 — Retrieval-Augmented Generation (RAG + Agents) (slide deck)
lecture: 3
slides: 63
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture03.pdf
note: Headings use the printed slide numbers, 1 to 64. Slide 21 is not in the published PDF. Slides 1-20 are PDF pages 1-20; from slide 22 on, the PDF page is the slide number minus 1.
figure_audit: 16 figure- and table-heavy slides (20, 22, 30, 32, 34, 35, 43, 48, 49, 52, 54, 58-62) were checked against high-resolution crops of the PDF by an independent reader. All agreed except slide 34, where one arrow of the RAPTOR tree was reassigned. The other 13 slides with a rendered image (12, 14, 25, 28, 31, 33, 36, 38, 39, 44, 45, 51, 53) were checked later by an independent reader at 1800 pixels, six of them (14, 28, 31, 33, 36, 38) again in close-up; 10 agreed, and 14, 33 and 36 are corrected. The group headings of slide 62's table were also corrected. Values read off charts are approximate.
images: 26 slides have a rendered image, embedded under their heading. The other 37 are the title, agenda and project-advice slides, and text, formulas and tables already transcribed exactly.
---

# Lecture 3 — Retrieval-Augmented Generation (RAG + Agents): slide-by-slide

Text and figures of every slide in [`lecture03.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf), transcribed from the deck. Headings use the printed slide numbers, 1 to 64. Slide 21 is not in the published PDF. Slides 1-20 are PDF pages 1-20; from slide 22 on, the PDF page is the slide number minus 1. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted.

**Slides that only repeat.** 3, 9, 15, 23, 40, 56 and 63 are the agenda with a different item highlighted.

**A printed claim to read with care.** Slide 49 says DPR "also beats ORQA and REALM end to end". Its table supports that on Natural Questions, but single-dataset DPR scores below both on WebQuestions and TREC.

**Companion pages:** [wiki page](../../wiki/03-retrieval-augmented-generation.md) · [transcript](../transcripts/03-retrieval-augmented-generation.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–8 | Announcements and course-project advice |
| 9–14 | Why retrieve; open-domain QA; the RAG idea |
| 15–22 | The RAG model: retriever, generator, results, variants |
| 23–26 | Embeddings and chunking |
| 27–32 | Contextual retrieval and late chunking |
| 33–36 | RAPTOR and GraphRAG |
| 37–39 | Vector search and HNSW |
| 40–49 | BM25, DPR, retrieval metrics, results |
| 50–55 | Hybrid search, cross-encoders, ColBERT, comparison table |
| 56–62 | Agentic RAG: Self-RAG, CRAG, Search-R1 |
| 63–64 | Failure modes |

---

## Slide 1 — CS 329Z:Engineering AI Agents: RAG + Agents

CS 329Z:Engineering AI Agents

**RAG + Agents**

Diyi Yang

A Stanford logo (red block "S" with a green tree) is in the top right corner.

## Slide 2 — Announcements

- Waitlist and Audit
- Compute (see Canvas/email)
- Office hours (hybrid: half Zoom; half in-person)
- Homework 1 will be released on Oct 5
- Project proposal due on Oct 9

## Slide 3 — Lecture Overview

- Project (5 mins)
- Why RAG (5 mins)
- The RAG pipeline (10 mins)
- Indexing: chunking, contextual retrieval (15 mins)
- Retrieval: BM25, DPR, ColBERT (20 mins)
- Agentic RAG: Self-RAG, Search-R1 (10 mins)
- Failure modes (15 mins)

## Slide 4 — Pick A Topic that You’re Excited About

- What task does your agent do?
- What research question drives it?
- What data or APIs does it need?
- Which frameworks will you use?
- How will you evaluate it?

Illustration on the right: a cartoon robot (orange body with a `</>` symbol on its chest, gear-shaped antenna) holding a blue wrench.

## Slide 5 — Pick A Topic that You’re Excited About

- **Goal:** design, build, and evaluate an agentic system of your own
- **Focus:** building agents (retrieval, tool use, memory, multi-agent systems, optimization), the data agents need, or evaluating and making agents safe.
- **Rigorous evaluation:** ("Rigorous" is in red)
  - A demo that works once will not score highly
  - **Define early:** tasks, where the data comes from, what counts as success
  - **Measure:** code graders, LLM-as-judge, human ratings, or a mix
  - **Report:** many tasks, baselines, and where and why the agent fails

## Slide 6 — Example Topics for CS329Z Course Projects

**Research topics** (left column, each bulleted with a robot-face icon)

- Evaluating agents on cost, latency, and safety
- Adapting to new tools, APIs, or UIs
- Robustness to prompt injection and tool errors
- Why agents misuse tools
- Learning tool use from little data
- Interpreting agent behaviors
- Long-tail and long-horizon edge cases
- Human-agent/agent-agent teaming
- Multi-agent systems, memory, planning, oversight, reward hacking

**Example ideas** (right, in a light blue speech bubble, each bulleted with a magnifying-glass icon)

- Syllabus reader that puts deadlines on your calendar
- Course-schedule optimizer for next quarter
- Research-paper discovery and summarization agent
- Campus-event aggregator and recommender
- Coding agent specialized for one codebase, framework, or language
- Rigorous evaluation of an existing agent that surfaces its failure modes

## Slide 7 — Project Team and Key Considerations

- Recommend 1-3 people
- Clearly divide the work among team members
- Reach out to us if you need anything
- Feel free to talk to your neighbors or use Ed Discussion
- Consider the availability of data, agentic frameworks, computation, and evaluation
- Example project ideas are coming later this week (in red)

## Slide 8 — Recommendations for Successful Projects

- Start early and work on it every week rather than rushing at the end
- Get your data first!
- Have a clear, well-defined research question (creative ones ++)
- **Results should teach us something** (in bold red)
- Present and visualize results well
- Come to office hours and talk to us!

## Slide 9 — Lecture Overview

- Project (5 mins)
- Why RAG (5 mins)
- The RAG pipeline (10 mins)
- Indexing: chunking, contextual retrieval (15 mins)
- Retrieval: BM25, DPR, ColBERT (20 mins)
- Agentic RAG: Self-RAG, Search-R1 (10 mins)
- Failure modes (15 mins)

**Learning Objective:** learn how the RAG pipeline is built and where it breaks, what to index, and how to search it

## Slide 10 — Why Retrieval?

“Which office hour this week is least crowded?”

Two side-by-side boxes compare the answers.

**LLMs Alone**

“Try the Wednesday afternoon session - midweek hours are usually quietest.”

**LLMs + Retrieval**

*Retrieved: “Queue log, last 3 weeks — Tue 4pm: 14 waiting avg; Thu 9am: 3.”*

“Thursday 9am — about 3 students ahead of you.”

## Slide 11 — Using Retrieval to Overcome LMs’ Shortcomings

- Instead of asking the LM to memorize everything, can we provide the LM with relevant and useful content just-in-time?
- Retrieval is a common mechanism for identifying such relevant information.
  - **Dynamic**: it’s easy to update / add documents to your retrieval system
  - **Interpretable**: LM can generate pointers to retrieved documents that support human verification of its generations (citations)

Diagram at the bottom, a left-to-right pipeline:

1. Green box (question): "What protects the digestive system against infection?"
2. Arrow to a dark blue box "Retriever". Below it is a cylinder "Text Collection" with a magnifying glass; one arrow goes down from the Retriever to the collection and one comes back up.
3. Arrow to a stack of blue document sheets reading: "In the stomach, **gastric acid and proteases** serve as powerful chemical defenses against ingested pathogens. *[1] Wikipedia - Immune system*"
4. Arrow to a dark blue box "Reader".
5. Arrow to a green box (answer): "gastric acid and proteases [1]"

## Slide 12 — Retrieval Often Used in Open-Domain QA

![Slide 12 — Retrieval Often Used in Open-Domain QA](../images/03-retrieval-augmented-generation/slide-12.jpg)

Diagram in two shaded regions, flowing left to right.

- Left region (light blue, with a magnifying-glass icon): the question "How many of Warsaw's inhabitants spoke Polish in 1933?" has an arrow down to the Wikipedia puzzle-globe logo ("WIKIPEDIA"). From it an arrow labelled **Document Retriever** points right.
- Right region (light yellow, with a gears icon): the retriever arrow leads to a screenshot of the Wikipedia article "Warsaw" (the opening paragraphs, covering location, population, city limits and economy). From the article an arrow labelled **Document Reader** points to the answer **833,500**.

https://github.com/facebookresearch/DrQA

Chen et al., 2017. Reading Wikipedia to Answer Open-domain Questions

## Slide 13 — Retriever-Reader Framework

**Input:** a large collection of documents $\mathcal{D} = D_1, D_2, \ldots, D_N$ and $Q$

**Output:** an answer string $A$

Retriever (formula in red): $f(\mathcal{D}, Q) \longrightarrow P_1, \ldots, P_K$ — K is pre-defined (e.g., 100)

Reader (formula in blue): $g(Q, \lbrace P_1, \ldots, P_K \rbrace ) \longrightarrow A$ — A reading comprehension problem!

**Retriever** = A standard TF-IDF information-retrieval sparse model (a fixed module)

**Reader** = a neural reading comprehension model

- Could be trained on SQuAD and other distantly-supervised QA datasets
- Or a zero-shot LLM (ChatGPT etc)

## Slide 14 — Retrieval Augmented Generation (RAG)

![Slide 14 — Retrieval Augmented Generation (RAG)](../images/03-retrieval-augmented-generation/slide-14.jpg)

Architecture diagram of the RAG model, flowing left to right.

**Inputs (x), left:**

- "Define "middle ear" (x)" — Question Answering: Question Query
- "Barack Obama was born in Hawaii. (x)" — Fact Verification: Fact Query
- "The Divine Comedy (x)" — Jeopardy Question Generation: Answer Query

**Retriever $p_\eta$ (Non-Parametric)**, a large green box containing:

- "Query Encoder" $q$: the input x goes into it and it outputs the vector $q(x)$.
- $q(x)$ feeds "MIPS".
- Dashed arrows go from MIPS to four document vectors $d(z)$ in the "Document Index", shown as green bars of different shades, attached to documents $z_1, z_2, z_3, z_4$.
- A solid line also carries the input x along the bottom up into the retrieved documents, with an arrowhead into $z_1$ and another into $z_3$. Only these two documents, drawn with thick borders, carry the purple segment that stands for x.

**Generator $p_\theta$ (Parametric)**, a blue box: two arrows, one from $z_1$ and one from $z_3$, carry the retrieved documents with x attached into $p_\theta$. Its output passes through "Marginalize" to the output y.

**Outputs (y), right:**

- "The middle ear includes the tympanic cavity and the three ossicles. (y)" — Question Answering: Answer Generation
- "supports (y)" — Fact Verification: Label Generation
- "This 14th century work is divided into 3 sections: "Inferno", "Purgatorio" & "Paradiso" (y)" — Question Generation

A dashed arrow across the top points from the output side back to the input side, labelled "End-to-End Backprop through $\mathbf{q}$ and $\mathbf{p_\theta}$".

See also works like REALM, DPR, etc.. [sic]

[Lewis et al., 2021]

## Slide 15 — Lecture Overview

- Why RAG (5 mins) (greyed out, as already covered)
- The RAG pipeline (10 mins)
- Indexing: chunking, contextual retrieval (15 mins)
- Retrieval: BM25, DPR, ColBERT (20 mins)
- Agentic RAG: Self-RAG, Search-R1 (10 mins)
- Failure modes (15 mins)

## Slide 16 — Deep Dive into RAG

- A **retriever** $p(z|x)$ that returns the top-K passages for a query $x$
- A **generator** $p(y|x,z)$ that writes the answer one token at a time, given the query $x$ and a retrieved passage $z$

$$p(y|x) \approx \sum_{z \in \text{top-}K} p(z|x) p(y|x,z)$$

Note in red beside the equation: "Weight each passage's answer by how likely the retriever rates that passage"

**RAG-Sequence:** pick one passage, generate the whole answer with it.

**RAG-Token:** re-pick the passage at every token of the answer

## Slide 17 — Deep Dive into RAG

- A **retriever** $p(z|x)$ that returns the top-K passages for a query $x$
- A **generator** $p(y|x,z)$ that writes the answer one token at a time, given the query $x$ and a retrieved passage $z$
- Jointly train the retriever and generator to minimize the negative marginal log-likelihood $\sum_j -\log p(y_j|x_j)$

## Slide 18 — Retriever: DPR

- A retriever $p(z|x)$ that returns the top-K passages for a query $x$

$$p(z|x) \propto \exp(\mathbf{d}(z)^\top \mathbf{q}(x)) \quad \mathbf{d}(z) = \text{BERT}_ d(z), \quad \mathbf{q}(x) = \text{BERT}_ q(x)$$

- $\text{top-}k(p(\cdot|x))$: the k highest-scoring passages, solved using Maximum Inner Product Search (MIPS)

## Slide 19 — Generator: BART

- A generator $p(y|x,z)$ that writes the answer one token at a time, given the query $x$ and a retrieved passage $z$
- The generator can be modeled using any encoder-decoder
- $x$ and $z$ are concatenated when generating from BART

## Slide 20 — RAG Performance on Open-Domain QA

Left table (bold marks as printed):

| | Model | NQ | TQA | WQ | CT |
|---|---|---|---|---|---|
| Closed Book | T5-11B [52] | 34.5 | - /50.1 | 37.4 | - |
| Closed Book | T5-11B+SSM[52] | 36.6 | - /60.5 | 44.7 | - |
| Open Book | REALM [20] | 40.4 | - / - | 40.7 | 46.8 |
| Open Book | DPR [26] | 41.5 | **57.9**/ - | 41.1 | 50.6 |
| | RAG-Token | 44.1 | 55.2/66.1 | **45.5** | 50.0 |
| | RAG-Seq. | **44.5** | 56.8/**68.0** | 45.2 | **52.2** |

Caption: RAG on Natural Questions (NQ), TriviaQA (TQA), WebQuestions (WQ) and CuratedTrec (CT), using Exact Match score

Right table:

| | Factuality | Specificity |
|---|---|---|
| BART better | 7.1% | 16.8% |
| RAG better | **42.7%** | **37.4%** |
| Both good | 11.7% | 11.8% |
| Both poor | 17.7% | 6.9% |
| No majority | 20.8% | 20.1% |

Caption: Human assessments for the Jeopardy question generation task

## Slide 22 — Different Variants of RAG

![Slide 22 — Different Variants of RAG](../images/03-retrieval-augmented-generation/slide-22.jpg)

(Gao et al, 2024)

A figure with three panels comparing Naive RAG, Advanced RAG and Modular RAG.

**Naive RAG** (flow, top to bottom, blue arrows):

- "User Query" goes to "Retrieval".
- "Documents" go to "Indexing", then to "Retrieval".
- "Retrieval" goes to a box "Prompt → Frozen LLM", then to "Output".

**Advanced RAG**: the same flow with two added orange stages.

- **Pre-Retrieval** (between "User Query" and "Retrieval"): Query Routing, Query Rewriting, Query Expansion
- **Post-Retrieval** (between "Retrieval" and "Prompt → Frozen LLM"): Rerank, Summary, Fusion
- "Documents" still go through "Indexing" into "Retrieval", and the LLM leads to "Output".

**Modular RAG**, two sections:

- **Modules**: "RAG" at the centre. An inner dashed ring holds Retrieve, Rerank, Read, Rewrite (Retrieve and Read outlined in orange). An outer dashed ring holds Search, Predict, Fusion, Memory, Demonstrate, Routing.
- **Patterns**, four columns, each a top-to-bottom sequence:
  - Naive RAG: Retrieve → Read
  - Advanced RAG: Rewrite → Retrieve → Rerank → Read
  - DSP [Khattab et al.,2022]: Demonstrate → Search → Predict
  - ITER-RETGEN [Shao et al., 2023]: Retrieve → Read → Retrieve → Read, with a loop arrow from the last Read back to the first Retrieve

## Slide 23 — Lecture Overview

- Why RAG (5 mins) (greyed out)
- The RAG pipeline (10 mins) (greyed out)
- Indexing: chunking, contextual retrieval (15 mins)
- Retrieval: BM25, DPR, ColBERT (20 mins)
- Agentic RAG: Self-RAG, Search-R1 (10 mins)
- Failure modes (15 mins)

## Slide 24 — What Makes A Good Retriever? Embeddings

| Type | Examples | One vector covers |
|---|---|---|
| Static word | word2vec, GloVe | a word type |
| Contextual | BERT, RoBERTa | a token in context |
| Passage | Sentence-BERT, DPR, E5 | a chunk |
| Multimodal | CLIP | text or image, shared space |
| Graph | node2vec, GNN encoders | a node or relation |

Retrieval needs both a fixed-dimension vector per chunk, and a similarity metric (cosine or inner product).

## Slide 25 — Chunking: Basic Unit in Retrieval

![Slide 25 — Chunking: Basic Unit in Retrieval](../images/03-retrieval-augmented-generation/slide-25.jpg)

**Fixed-size chunking:**

- Segment based on size (e.g., 100–500 tokens)
  - *Too small:* the vector has no context
  - *Too large:* one vector averages many topics
- *Overlap:* 10–20%; no sentence lost at chunk boundary

**Semantic chunking:** segment via logical boundaries (e.g., sentences, sections)

**Context-enriched chunking:** carry additional metadata or summaries per chunk

**AI-driven dynamic chunking:** use LLMs to detect natural breakpoints

Illustration (top right): a "Large document" icon branches by arrows into four coloured columns, "Section 1" to "Section 4", and each section has a down arrow to a stack of pages labelled "Chunk 1" to "Chunk 4" respectively.

https://community.databricks.com/t5/technical-blog/the-ultimate-guide-to-chunking-strategies-for-rag-applications/ba-p/113089

## Slide 26 — Chunking: Same Text, Three Splits

Source text (in a box across the top):

```
Grading. The project milestone is due Week 6, Thursday 11:59pm. Late days may not be
applied to the milestone. The final report is due Week 10.
```

Three columns below show the resulting chunks.

**Fixed-size chunking (50 tokens)** — two chunks; the split falls between "Thursday" and "11:59pm":

```
… The project milestone is due Week 6, Thursday
```

```
11:59pm. Late days may not be applied to the milestone …
```

**Fixed-size chunking + overlap** — two chunks sharing "due Week 6, Thursday 11:59pm.":

```
… The project milestone is due Week 6, Thursday 11:59pm.
```

```
… due Week 6, Thursday 11:59pm. Late days may not be applied …
```

**Structure (split on headings)** — one chunk:

```
Grading — Milestone: Week 6, Thu 11:59pm. Late days: not allowed on the milestone. Final report: Week 10.
```

## Slide 27 — Why Contextual Retrieval

**Query:** “What was the revenue growth for ACME Corp in Q2 2023?”

Two side-by-side boxes.

**Chunk**

“The company’s revenue grew by 3% over the previous quarter.”

**Contextualized Chunk**

“From ACME Corp’s Q2 2023 SEC filing; Q1 2023 revenue was \$314M. The company’s revenue grew by 3% over the previous quarter.”

The added context ("From ACME Corp’s Q2 2023 SEC filing; Q1 2023 revenue was \$314M.") is highlighted in yellow.

## Slide 28 — Contextual Retrieval

![Slide 28 — Contextual Retrieval](../images/03-retrieval-augmented-generation/slide-28.jpg)

Diagram titled "PREPROCESSING (new)", flowing left to right:

1. "Corpus" (a grid of documents, one highlighted). The highlighted document is split into "Chunk 1", "Chunk 2", ..., "Chunk X".
2. The chunks, and also the whole document (a separate arrow), go into a box marked with the Claude logo: "Run prompt for every chunk to situate it within the document".
3. Its output, an arrow downward, is "Context 1 + Chunk 1", "Context 2 + Chunk 2", ..., "Context X + Chunk X".
4. These feed two branches: "Embedding model" → (Embeddings) → "Vector database", and "TF-IDF" → (TF-IDF vectors) → "TF-IDF index".
5. A "Query" (person icon, top right) has arrows into both the "Vector database" and the "TF-IDF index". Lines leave both to the right, where the figure is cut off.

Note in the figure: "For every prompt, Claude responds with 50–100 tokens of context, which is then prepended to the corresponding chunk"

Callout bubble overlaid on the slide: "Hybrid retrieval: embeddings catch meaning, TF-IDF/BM25 catches exact terms; results are merged"

https://www.anthropic.com/engineering/contextual-retrieval

## Slide 29 — Contextual Retrieval

Build step of slide 28: the same diagram, with the "Hybrid retrieval" bubble replaced by a light blue callout pointing to the Claude logo on the "Run prompt for every chunk" box (the callout covers part of the diagram's top right). It shows the prompt:

```
{{WHOLE_DOCUMENT}}
Here is the chunk we want to situate
within the whole document
{{CHUNK_CONTENT}}
Please give a short succinct context to
situate this chunk within the overall
document for the purposes of improving
search retrieval of the chunk. Answer
only with the succinct context and
nothing else.
```

https://www.anthropic.com/engineering/contextual-retrieval

## Slide 30 — Contextual Embeddings Reduced Retrieval Failure Rate

![Slide 30 — Contextual Embeddings Reduced Retrieval Failure Rate](../images/03-retrieval-augmented-generation/slide-30.png)

Bar chart. Y axis: "AVERAGE % Failed Retrievals @20", gridlines from 1% to 6%, baseline at 0. X axis: four bars in two groups separated by a dotted vertical line. There is no legend; grey bars are the embedding-only variants and tan bars are those with BM25 added.

| Group | Bar | Colour | Failed retrievals @20 |
|---|---|---|---|
| Standard Retrieval | Embedding | grey | 5.7% |
| Standard Retrieval | Embedding + BM25 | tan | 5.0% |
| Contextual Retrieval | Contextual embedding | grey | 3.7% |
| Contextual Retrieval | Contextual embedding + contextual BM25 | tan | 2.9% |

Two orange arrows start at the "Embedding" bar (5.7%): a solid one points down to "Contextual embedding" (3.7%), and a dashed one points down to "Contextual embedding + contextual BM25" (2.9%).

## Slide 31 — Late Chunking

![Slide 31 — Late Chunking](../images/03-retrieval-augmented-generation/slide-31.jpg)

- **Late chunking:** embed the whole document with a long-context encoder; then mean-pool the token vectors within each chunk’s span
- Compared to *Contextual Retrieval:* no LLM call and no added tokens per chunk; the context is carried in the vector

(Günther et al., 2024)

Two diagrams side by side, both read bottom to top.

- **NAIVE CHUNKING** (headed by a red cross and "i.i.d. embeddings"): "Long document" is split into "Chunk1", "Chunk2", "ChunkN". Each chunk goes separately (a box repeated "N" times) through "Chunk" → "Embedding model" → "Pooling" → "Chunk embedding".
- **LATE CHUNKING** (headed by a teal check mark and "conditional embeddings"): "Long document" → "Embedding model" → a row of "Token emb" boxes (seven drawn) → grouped into "Chunk1", "Chunk2", "ChunkN" → each through its own "Pooling" → "Chunk1 embedding", "Chunk2 embedding", "ChunkN embedding". Dashed teal arrows above link later chunk embeddings back to earlier ones.

## Slide 32 — Retrieval Results with Long Late Chunking for Different Chunk Sizes

![Slide 32 — Retrieval Results with Long Late Chunking for Different Chunk Sizes](../images/03-retrieval-augmented-generation/slide-32.jpg)

Table (bold as printed; J2s, J3 and Nom are the column labels under each dataset):

| Boundaries | Method | SciFact J2s | SciFact J3 | SciFact Nom | NFCorpus J2s | NFCorpus J3 | NFCorpus Nom | FiQA J2s | FiQA J3 | FiQA Nom | TRECCOVID J2s | TRECCOVID J3 | TRECCOVID Nom | AVG |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fixed-Size (256 Tokens per Chunk) | Naive | 64.2 | 71.8 | **70.7** | 23.5 | 35.6 | 35.3 | 33.3 | 46.3 | 37.0 | 63.4 | 73.0 | 72.9 | 52.2 |
| Fixed-Size (256 Tokens per Chunk) | Late | **66.1** | **73.2** | 70.6 | **30.0** | **36.7** | 35.3 | **33.8** | **47.6** | **38.3** | **64.7** | **77.2** | **75.0** | **54.0** |
| Sentence (5 Sentences per Chunk) | Naive | 64.7 | 71.4 | 71.3 | 28.3 | 35.8 | 34.7 | 30.4 | 43.7 | 35.1 | 66.5 | 72.4 | 74.2 | 52.4 |
| Sentence (5 Sentences per Chunk) | Late | **65.2** | **73.2** | **71.4** | **30.0** | **36.6** | **35.5** | **33.9** | **48.0** | **37.7** | **66.6** | **76.5** | **76.8** | **54.3** |

Below the table are three grouped bar charts: WikiMultiHopQA, SummScreenFD and QMSum. Each has x axis "Chunk Size" (8, 16, 32, 64, 128, 256, 512), y axis "nDCG@10 [%]" from 0 to 100, and two series: Naive (blue) and Late (green). Values below are approximate, read from the chart.

**WikiMultiHopQA**

| Series | 8 | 16 | 32 | 64 | 128 | 256 | 512 |
|---|---|---|---|---|---|---|---|
| Naive (blue) | 90 | 88 | 92 | 95 | 95 | 93 | 90 |
| Late (green) | 97 | 97 | 96 | 96 | 96 | 95 | 94 |

**SummScreenFD**

| Series | 8 | 16 | 32 | 64 | 128 | 256 | 512 |
|---|---|---|---|---|---|---|---|
| Naive (blue) | 64 | 72 | 77 | 81 | 85 | 86 | 87 |
| Late (green) | 92 | 92 | 90 | 90 | 89 | 89 | 87 |

**QMSum**

| Series | 8 | 16 | 32 | 64 | 128 | 256 | 512 |
|---|---|---|---|---|---|---|---|
| Naive (blue) | 34 | 42 | 46 | 51 | 51 | 51 | 51 |
| Late (green) | 63 | 62 | 62 | 61 | 59 | 57 | 55 |

## Slide 33 — Hierarchical/Tree-Structured Indexing: RAPTOR

![Slide 33 — Hierarchical/Tree-Structured Indexing: RAPTOR](../images/03-retrieval-augmented-generation/slide-33.jpg)

(Sarthi et al., 2025)

Figure in three panels, linked left to right by dashed arrows from magnifying glasses.

- **RAPTOR Tree**: "Leaf layer" nodes 1–5, a middle layer of nodes 6, 7, 8, and a "Root layer" with nodes 9 and 10. Edges run from parent to child: 9 → 6, 7; 10 → 6, 8; 6 → 3, 5; 7 → 1, 4; 8 → 2, 3. (The middle panel also puts chunk 5 in node 7's cluster; the tree draws no such edge.)
- **Formation of one tree layer**: "Text chunks" 1–5 go through "1. Clustering" into three clusters: {3, 5}, {1, 4, 5} and {2, 3} (a chunk can be in more than one cluster). Then "2. Summarization by LLM" turns them into nodes 6, 7 and 8 respectively.
- **Contents of a node**: "Index #8"; "Child Nodes: 2, 3"; "Text: summary of nodes 2 and 3"; "Text Embedding", a column vector with entries 3, .1, 4, .1, 5.

Bullets:

- For questions whose answer is spread across a document, single chunk representation can’t help
- **Build a tree, bottom up:** embed chunks → cluster them → summarize each cluster with an LLM → embed the summaries → repeat
- **Retrieve across levels:** a detail question matches a leaf, a thematic question matches a node

## Slide 34 — Hierarchical/Tree-Structured Indexing: RAPTOR

![Slide 34 — Hierarchical/Tree-Structured Indexing: RAPTOR](../images/03-retrieval-augmented-generation/slide-34.jpg)

Tree diagram with three layers: leaves 0–15, a middle layer of nodes 16–22, and a top layer of nodes 23–26.

Parent-to-child arrows (read from thin, crossing lines):

- Top to middle: 23 → 22; 24 → 17, 21; 25 → 16, 20; 26 → 18, 19.
- Middle to leaves: 16 → 1, 2, 11; 17 → 0, 12, 15; 18 → 6, 8; 19 → 3, 5, 7; 20 → 4, 10; 21 → 13, 14; 22 → 9.

Legend and markings:

| Marking | Meaning | Nodes |
|---|---|---|
| Peach outline | RAPTOR retrieved for Question 1 | 25, 16, 18, 19, 11, 15 |
| Purple outline | RAPTOR retrieved for Question 2 | 25, 16, 17, 19 |
| Peach arrow (under leaf) | DPR retrieved for Question 1 | 3, 7, 8, 9, 11 |
| Purple arrow (under leaf) | DPR retrieved for Question 2 | 2, 3, 4, 5, 11 |

Cinderella queries: Q1 “*central theme of the story?*” and Q2 “*how did she find a happy ending?*”

Highlighted = RAPTOR’s selection; arrows = DPR’s leaves.

RAPTOR’s context usually already contains DPR’s, directly or inside a summary.

## Slide 35 — GraphRAG: query-focused over LLM-built graph

![Slide 35 — GraphRAG: query-focused over LLM-built graph](../images/03-retrieval-augmented-generation/slide-35.jpg)

Flowchart of the pipeline in two columns, with a graph visualization on the right. The legend along the bottom reads "Pipeline Stage": purple boxes are *Indexing Time*, green boxes are *Query Time*.

Left column, arrows pointing downward:

1. Source Documents → (text extraction and chunking) → Text Chunks
2. Text Chunks → (domain-tailored summarization) → Entities & Relationships
3. Entities & Relationships → (domain-tailored summarization) → Knowledge Graph

A horizontal arrow labelled "community detection" goes from Knowledge Graph to Graph Communities, at the bottom of the right column.

Right column, arrows pointing upward:

1. Graph Communities → (domain-tailored summarization) → Community Summaries
2. Community Summaries → (query-focused summarization) → Community Answers
3. Community Answers → (query-focused summarization) → Global Answer

Global Answer and Community Answers are green (query time); all the other boxes, including Community Summaries and Graph Communities, are purple (indexing time).

Right figure, captioned "Graph communities detected": a dense network of many small nodes and edges forming a roughly round cloud, coloured by cluster (pink, orange, teal/cyan, green, olive, blue and others), with a few larger nodes, the largest in the pink cluster.

(Edge et al., 2024)

## Slide 36 — GraphRAG: More Variants

![Slide 36 — GraphRAG: More Variants](../images/03-retrieval-augmented-generation/slide-36.jpg)

(Han et al., 2025)

A comparison figure. A central column runs top to bottom: a user icon → **Query Processor** → **Retriever** → **Data Source** → **Organizer** → **Generator**. Arrows point from Query Processor, Data Source and Generator leftward to a green panel and rightward to a brown panel. A gradient double arrow along the bottom is labelled **RAG** at the left (green) end and **GraphRAG** at the right (brown) end.

Left panel, **Text and Image Data**:

- Sample image grids labelled "MNIST" (handwritten digits) and "CIFAR-10" (small natural images).
- A stack of pictures linked to tokens, then an arrow to "Vision-Image" (an astronaut riding a horse).
- Rows of building and landmark photos, with red arrows down to a grid of learned visual filters. Caption: "Different Images share the same latent visual / Different Sentences share common tokens".
- "Wikipedia" (puzzle-globe logo), "Language Word Cloud" (greetings in many languages, "HELLO" largest), and a stack of documents with an arrow to "Language-Text", a box reading "Barack Obama is a politician who served as the 44th president of US."
- A tokenization diagram that splits the sentence "Let's go to N.Y.!" (with quotation marks) step by step, each step tagged PREFIX, EXCEPTION, SUFFIX, SUFFIX, EXCEPTION, DONE. The final tokens are: " , Let, 's, go, to, N.Y., !, ".

Right panel, **Graph-structured Data**:

- Node (circle) and Edge (pink line) → Entity, Paper, Product, Customer (icons).
- Graph (six nodes joined by edges) → "Text+Image Triplet Knowledge": California → USA, edge labelled "State"; and "Protein" (a 3D protein structure).
- Cellular Complex (the same six nodes with both regions filled purple; here two diagonals cross in the left square, where the graph above has one diagonal in the right square) → Benzene (molecule), Math Club (four people all interconnected), Protein Interaction (overlapping groups of nodes).
- **Homophily** (Facebook and X logos, birds captioned "Birds of a feather flock together", a clustered network) "VS" **Heterophily** (dating app logos, a "Dating Network" of crossing arrows, a network mixing two node colours).
- A tree of nodes 1 to 7 (1 is the parent of 2 and 3; 2 of 4 and 5; 3 of 6 and 7). A blue ellipse around nodes 2 and 4 is labelled "Proximity Similar"; a red ellipse around nodes 2 and 3 is labelled "Role Similar".
- "Benzene: 6-cycle" and "Road: 4-cycle" (a road-network drawing).

## Slide 37 — Vector Search

- **The task:** given a query vector, return the top-k of N chunk vectors
- **Exact search:** brute-force scan, $O(N \cdot d)$ per query
- **Approximate nearest neighbor (ANN):** trade a little recall for a lot of speed
  - **Inverted File Index (IVF):** cluster the index, probe only the nearest centroids
  - **Product Quantization (PQ):** compress each vector into a short code
  - **HNSW:** multi-layer proximity graph, greedy descent from a coarse layer

## Slide 38 — HNSW (Hierarchical Navigable Small World)

![Slide 38 — HNSW (Hierarchical Navigable Small World)](../images/03-retrieval-augmented-generation/slide-38.jpg)

- **Layers:** all vectors at the bottom, thinner samples above
- **Search:** start at the top, greedy hop toward the query, drop a layer when stuck
- **Fast:** ~log N hops, high recall

Diagram of three stacked planes labelled Layer=2 (top), Layer=1 and Layer=0 (bottom), with a downward black arrow beside them labelled "Decreasing characteristic radius". Thin dashed vertical lines connect the copies of the same node across layers.

- Layer=2 has two nodes: a red one on the right and a blue one on the left. A solid red arrow goes from the red node to the blue node.
- A dashed red arrow drops from that blue node to its copy in Layer=1.
- Layer=1 has four blue nodes joined by black edges. A solid red arrow hops from the dropped-to node to another node, from which a dashed red arrow drops to Layer=0.
- Layer=0 is the densest, with seven blue nodes and one green node joined by black edges. A final solid red arrow goes from the dropped-to node to the green node.

## Slide 39 — HNSW: How the graph is built (backup)

![Slide 39 — HNSW: How the graph is built (backup)](../images/03-retrieval-augmented-generation/slide-39.jpg)

- **Insert** one vector at a time
- **Pick its top layer at random:** most nodes stay in layer 0, few reach the top
- **Link it at each layer:** M nearest neighbors, plus a heuristic link across to another cluster so the greedy walk cannot get trapped

Diagram: a square containing two groups of blue nodes, each bounded by a dashed curve. "Cluster 1" is at the bottom left and "Cluster 2" at the top right. A green node labelled "Inserted element", in Cluster 1, has short edges to three nearby Cluster 1 nodes and one long edge, labelled "Extra link selected by the heuristic", to a node in Cluster 2. The label $e_2$ appears in Cluster 2 beside that region.

## Slide 40 — Lecture Overview

The first three items are greyed out (already covered); the last three are in black.

- Why RAG (5 mins) (greyed)
- The RAG pipeline (10 mins) (greyed)
- Indexing: chunking, contextual retrieval (15 mins) (greyed)
- Retrieval: BM25, DPR, ColBERT (20 mins)
- Agentic RAG: Self-RAG, Search-R1 (10 mins)
- Failure modes (15 mins)

## Slide 41 — Different Types of Retrievers

**How should we retrieve relevant passages for our retrieval system?**

- Word-overlap (BM25)
- Vector retrieval (DPR, Sentence vectors)
- Other, neural systems (ColBERT)

## Slide 42 — BM25: the most widely used (even today)

$$\text{score}(D,Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i,D) \cdot (k_1 + 1)}{f(q_i,D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

$$\text{IDF}(q_i) = \ln\left(\frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}\right)$$

Coloured highlights annotate the terms:

- $\text{IDF}(q_i)$: "How rare $q_i$ is"
- $f(q_i,D)$ in the numerator: "How often $q_i$ occurs in $D$"
- $|D| / \text{avgdl}$: "Doc length vs. the average"
- $N$: "Docs in the collection"
- $n(q_i)$ in the denominator: "Docs that contain $q_i$"

## Slide 43 — IDF Comparison and Term Frequency Saturation

![Slide 43 — IDF Comparison and Term Frequency Saturation](../images/03-retrieval-augmented-generation/slide-43.jpg)

**Left chart: "IDF Comparison: BM25 vs Standard (N = 10,000)".** x-axis: Document Frequency (% of collection), 0 to 100. y-axis: IDF Score, ticks from -10.0 to 10.0. Two data series, plus a dashed red vertical "50% threshold" line at x = 50 and a pink shaded "Negative IDF region" between zero and the BM25 curve for x above 50.

- BM25 IDF (solid blue): very high (near the top of the axis) as x approaches 0, approximately 1.4 at 20, 0.4 at 40, 0 at 50, -0.4 at 60, -1.4 at 80, then plunging to approximately -10 at 100.
- Standard IDF (dashed teal/green): follows the blue curve at very low x, approximately 1.6 at 20, 0.9 at 40, 0.7 at 50, 0.5 at 60, 0.2 at 80 and 0 at 100. It never goes negative.

**Right chart: "BM25 Term Frequency Saturation".** x-axis: Term Frequency, 0.0 to 20.0. y-axis: TF Component Score, 0 to 6. Four data series with point markers. All are 0 at term frequency 0 and 1 at term frequency 1.

- $k_1 = 0.5$ (blue): approximately 1.36 at 5, 1.43 at 10, 1.45 at 15, 1.46 at 20.
- $k_1 = 1.2$ (teal/green): approximately 1.8 at 5, 1.96 at 10, 2.04 at 15, 2.08 at 20.
- $k_1 = 2.0$ (orange): approximately 2.15 at 5, 2.5 at 10, 2.65 at 15, 2.73 at 20.
- $k_1 = 5.0$ (red/crimson): approximately 3.0 at 5, 4.0 at 10, 4.5 at 15, 4.8 at 20.

Figure credit to https://mbrenndoerfer.com/writing/bm25-search-algorithm-elasticsearch-implementation

## Slide 44 — DPR: dense passage retrieval

![Slide 44 — DPR: dense passage retrieval](../images/03-retrieval-augmented-generation/slide-44.png)

(Karpukhin et al., 2020)

Diagram in two rows.

**OFFLINE** (purple): Passages → Passage encoder $E_P(p)$ → Passage vectors → Vector index.

**ONLINE** (teal): Query $q$ → Query encoder $E_Q(q)$ → Query vector → "Dot product $E_Q(q)^T E_P(p)$".

A downward arrow feeds the Vector index into the Dot product box, whose output arrow leads to "Top-k passages", a ranked list numbered 1, 2, ..., k with the first entry highlighted in orange.

## Slide 45 — DPR: dense passage retrieval

![Slide 45 — DPR: dense passage retrieval](../images/03-retrieval-augmented-generation/slide-45.jpg)

(Karpukhin et al., 2020)

Training diagram, read from bottom to top.

- **Question encoder** $E_Q(\cdot ; \theta_Q)$ (blue box) produces $\mathbf{h}_ {q_i} = E_Q(q_i) \in \mathbb{R}^d$, drawn as a row of blue circles.
- **Passage encoder** $E_P(\cdot ; \theta_P)$ (orange box) produces $\mathbf{h}_ p = E_P(p) \in \mathbb{R}^d$, drawn as a row of orange circles.
- The two vectors feed into **Inner-product similarity**:

$$s(q_i, p) = E_Q(q_i)^T E_P(p)$$

- The similarity feeds the **Contrastive training loss** box:

$$\mathcal{L}_ i = -\log \frac{\exp\left(s(q_i, p_i^{+})\right)}{\exp\left(s(q_i, p_i^{+})\right) + \sum_{j=1}^{n} \exp\left(s(q_i, p_{i,j}^{-})\right)}$$

Red dashed arrows labelled "Update encoder" run from the loss box back to each encoder, carrying $\nabla_{\theta_Q} \mathcal{L}_ i$ to the question encoder and $\nabla_{\theta_P} \mathcal{L}_ i$ to the passage encoder.

## Slide 46 — Scoring a Retriever: Hit@k, Failed@k, nDCG@k

$$\text{Hit@}k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[R_q \cap \text{Top}_ k(q) \neq \emptyset\right]$$

Annotations on the indicator: "1 if any relevant passage is in the top k, else 0" and "Position in the top k does not matter".

$$\text{Failed@}k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[R_q \cap \text{Top}_ k(q) = \emptyset\right] = 1 - \text{Hit@}k$$

Annotation: "Queries with no relevant passage in the top k".

$$\text{nDCG@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{\text{DCG}_ q \text{@}k}{\text{IDCG}_ q \text{@}k}$$

Annotation: "Normalized by the ideal ranking's DCG".

$$\text{DCG}_ q \text{@}k = \sum_{i=1}^{k} \frac{\text{rel}_ {q,i}}{\log_2 (i+1)}$$

Annotations: on $\text{rel}_ {q,i}$, "Relevance of the passage at rank i"; on the denominator, "Discounted by rank position".

## Slide 47 — Scoring a Retriever: MRR@k, Recall@k

$$\text{MRR@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{1}{\text{rank}_ q}$$

Annotations: on $1/|Q|$, "Average over all queries"; on $1/\text{rank}_ q$, "Rank of the first relevant passage"; on "@k", "Counts as 0 if not in the top k".

$$\text{Recall@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{\left|R_q \cap \text{Top}_ k(q)\right|}{\left|R_q\right|}$$

Annotations: on the numerator, "Relevant passages found in the top k"; on the denominator, "All relevant passages for the query".

## Slide 48 — DPR beats BM25 on 4 of 5 datasets

(Karpukhin et al., 2020)

**Training:** contrastive loss with in-batch negatives + BM25 hard negatives

Top-20 retrieval accuracy (bold as printed):

| Training | Retriever | NQ | TriviaQA | WQ | TREC | SQuAD |
|---|---|---|---|---|---|---|
| None | BM25 | 59.1 | 66.9 | 55.0 | 70.9 | 68.8 |
| Single | DPR | 78.4 | 79.4 | 73.2 | 79.8 | 63.2 |
| Single | BM25 + DPR | 76.6 | 79.8 | 71.0 | 85.2 | **71.5** |
| Multi | DPR | **79.4** | 78.8 | **75.0** | **89.1** | 51.6 |
| Multi | BM25 + DPR | 78.0 | **79.9** | 74.7 | 88.5 | 66.2 |

Top-100 retrieval accuracy (bold as printed):

| Training | Retriever | NQ | TriviaQA | WQ | TREC | SQuAD |
|---|---|---|---|---|---|---|
| None | BM25 | 73.7 | 76.7 | 71.1 | 84.1 | 80.0 |
| Single | DPR | 85.4 | **85.0** | 81.4 | 89.1 | 77.2 |
| Single | BM25 + DPR | 83.8 | 84.5 | 80.5 | 92.7 | **81.3** |
| Multi | DPR | **86.0** | 84.7 | **82.9** | 93.9 | 67.6 |
| Multi | BM25 + DPR | 83.9 | 84.4 | 82.3 | **94.1** | 78.6 |

Caption: "Top-20 & Top-100 retrieval accuracy on test sets. Single and Multi denote that our Dense Passage Retriever (DPR) was trained using individual or combined training datasets"

## Slide 49 — 1,000 QA pairs are enough to beat BM25

![Slide 49 — 1,000 QA pairs are enough to beat BM25](../images/03-retrieval-augmented-generation/slide-49.jpg)

No extra pretraining: DPR also beats ORQA and REALM end to end

**Left chart.** x-axis: "k: # of retrieved passages", roughly 5 to 100. y-axis: "Top-k accuracy (%)", 40 to 90. Six data series with x markers. Approximate values:

| Series (colour) | k=5 | k=10 | k=20 | k=40 | k=60 | k=80 | k=100 |
|---|---|---|---|---|---|---|---|
| BM25 (blue) | 43 | 52 | 60.5 | 68 | 71.5 | 73.5 | 75.5 |
| # Train: 1k (orange) | 48 | 56.5 | 63.5 | 69.5 | 72.5 | 74.5 | 75.5 |
| # Train: 10k (green) | 58 | 66.5 | 73 | 77.5 | 79.5 | 81 | 82 |
| # Train: 20k (red) | 61.5 | 69.5 | 75.5 | 79.5 | 81.5 | 83 | 83.5 |
| # Train: 40k (purple) | 64 | 71.5 | 77.5 | 81 | 82.5 | 83.5 | 84.5 |
| # Train: all (59k) (brown) | 66 | 73 | 78 | 81.5 | 83 | 84 | 85 |

**Right table** (bold as printed):

| Training | Model | NQ | TriviaQA | WQ | TREC |
|---|---|---|---|---|---|
| Single | BM25+BERT (Lee et al., 2019) | 26.5 | 47.1 | 17.7 | 21.3 |
| Single | ORQA (Lee et al., 2019) | 33.3 | 45.0 | 36.4 | 30.1 |
| Single | HardEM (Min et al., 2019a) | 28.1 | 50.9 | - | - |
| Single | GraphRetriever (Min et al., 2019b) | 34.5 | 56.0 | 36.4 | - |
| Single | PathRetriever (Asai et al., 2020) | 32.6 | - | - | - |
| Single | $\text{REALM}_ {\text{Wiki}}$ (Guu et al., 2020) | 39.2 | - | 40.2 | 46.8 |
| Single | $\text{REALM}_ {\text{News}}$ (Guu et al., 2020) | 40.4 | - | 40.7 | 42.9 |
| Single | BM25 | 32.6 | 52.4 | 29.9 | 24.9 |
| Single | DPR | **41.5** | 56.8 | 34.6 | 25.9 |
| Single | BM25+DPR | 39.0 | 57.0 | 35.2 | 28.0 |
| Multi | DPR | **41.5** | 56.8 | **42.4** | 49.4 |
| Multi | BM25+DPR | 38.8 | **57.9** | 41.1 | **50.6** |

## Slide 50 — Hybrid Search and Reciprocal Rank Fusion

- The two approaches fail differently: BM25 misses paraphrase, dense retrieval misses rare literals (e.g., error codes, product IDs)
- **Hybrid search:** run both retrievers, then fuse the two ranked lists
- **Reciprocal rank fusion:** merge positions instead of raw scores
  - no per-corpus tuning and works with any number of retrievers

$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_ r (d)} \qquad k = 60$$

## Slide 51 — Cross-Encoders and Reranking

![Slide 51 — Cross-Encoders and Reranking](../images/03-retrieval-augmented-generation/slide-51.jpg)

(Humeau et al., 2020)

- **Bi-encoder (retrieval):** query and passage encoded separately
- **Cross-encoder (reranking):** query and passage go through the model together, full attention across both

Two architecture diagrams, data flowing upward.

**(a) Bi-encoder:** two separate towers. Inputs $\text{In}_ x$ 1, 2, ..., $N_x$ → Context Encoder → outputs $\text{Out}_ x$ 1 ... $N_x$ → Context Aggregator → Ctxt Emb. Inputs $\text{In}_ y$ 1, 2, ..., $N_y$ → Candidate Encoder → outputs $\text{Out}_ y$ 1 ... $N_y$ → Candidate Aggregator → Cand Emb. The two embeddings meet in a dot-product node that outputs the Score.

**(b) Cross-encoder:** all inputs $\text{In}_ x$ 1 ... $N_x$ and $\text{In}_ y$ 1 ... $N_y$ → a single Encoder → outputs $\text{Out}_ x$ and $\text{Out}_ y$ → Aggregator → Cand Emb → Dim Reduction → Score.

## Slide 52 — Late Interaction: Score Tokens, Not Documents

![Slide 52 — Late Interaction: Score Tokens, Not Documents](../images/03-retrieval-augmented-generation/slide-52.jpg)

**Late interaction:** keep one vector per token, encode query and passage independently, and interact only at scoring time; scoring is MaxSim

$$S_{\text{q,d}} = \sum_{i \in \text{q}} \max_{j} \mathbf{q}_ i \cdot \mathbf{d}_ j$$

Four diagrams compare ways of matching a query (green) with a document (blue), each ending in a score node "s". The fourth is circled in red.

- **(a) Representation-based Similarity** (e.g., DSSM, SNRM): query and document pass through separate stacks of layers, each ending in one vector; the two vectors are combined into the score.
- **(b) Query-Document Interaction** (e.g., DRMM, KNRM, Conv-KNRM): an interaction grid between query tokens and document tokens, followed by "CNN / Match Kernels", "CNN / Match Kernels / MLP" and "MLP" layers.
- **(c) All-to-all Interaction** (e.g., BERT): query and document tokens are densely connected to each other in every layer; the score comes from the top of the first query position.
- **(d) Late Interaction** (i.e., the proposed ColBERT): query and document are encoded in separate networks; each query token vector goes to a MaxSim operator over all document token vectors, and the MaxSim outputs are summed ($\Sigma$) into the score.

## Slide 53 — General Architecture of ColBERT

![Slide 53 — General Architecture of ColBERT](../images/03-retrieval-augmented-generation/slide-53.jpg)

Diagram, data flowing upward. Three Query token boxes (green) → **Query Encoder, $f_Q$** → three query vectors. Document token boxes (blue, three plus "..." plus one more) → **Document Encoder, $f_D$** → document vectors. The whole document side sits in a grey box labelled **Offline Indexing**.

Dotted green arrows send each query vector to its own **MaxSim** box; every document vector connects to every MaxSim box. The three MaxSim outputs feed a $\Sigma$ node, which outputs **score**.

Khattab, Omar, and Matei Zaharia. "Colbert: Efficient and effective passage search via contextualized late interaction over bert." SIGIR 2020.

## Slide 54 — ColBERT vs. Other Approaches

| Method | MRR@10 (Dev) | MRR@10 (Local Eval) | Latency (ms) | Recall@50 | Recall@200 | Recall@1000 |
|---|---|---|---|---|---|---|
| BM25 (official) | 16.7 | - | - | - | - | 81.4 |
| BM25 (Anserini) | 18.7 | 19.5 | 62 | 59.2 | 73.8 | 85.7 |
| doc2query | 21.5 | 22.8 | 85 | 64.4 | 77.9 | 89.1 |
| DeepCT | 24.3 | - | 62 (est.) | 69 [2] | 82 [2] | 91 [2] |
| docTTTTTquery | 27.7 | 28.4 | 87 | 75.6 | 86.9 | 94.7 |
| $\text{ColBERT}_ {\text{L2}}$ (re-rank) | 34.8 | 36.4 | - | 75.3 | 80.5 | 81.4 |
| $\text{ColBERT}_ {\text{L2}}$ (end-to-end) | 36.0 | 36.7 | 458 | 82.9 | 92.3 | 96.8 |

| Method | MRR@10 (Dev) | MRR@10 (Eval) | Re-ranking Latency (ms) | FLOPs/query |
|---|---|---|---|---|
| BM25 (official) | 16.7 | 16.5 | - | - |
| KNRM | 19.8 | 19.8 | 3 | 592M (0.085×) |
| Duet | 24.3 | 24.5 | 22 | 159B (23×) |
| fastText+ConvKNRM | 29.0 | 27.7 | 28 | 78B (11×) |
| $\text{BERT}_ {\text{base}}$ [25] | 34.7 | - | 10,700 | 97T (13,900×) |
| $\text{BERT}_ {\text{base}}$ (our training) | 36.0 | - | 10,700 | 97T (13,900×) |
| $\text{BERT}_ {\text{large}}$ [25] | 36.5 | 35.9 | 32,900 | 340T (48,600×) |
| ColBERT (over $\text{BERT}_ {\text{base}}$) | 34.9 | 34.9 | 61 | 7B (1×) |

## Slide 55 — Fast vs Slow Retrievers

| Retriever | Precomputed offline | Query latency | Wins on | Breaks on |
|---|---|---|---|---|
| **BM25 (sparse)** | Inverted index | 62 ms **fast** | Exact terms: IDs, names, error codes | Paraphrase, synonyms |
| **DPR (bi-encoder)** | One vector per passage | Tens of ms **fast** | Semantic match at corpus scale | Rare literals; needs labeled pairs |
| **ColBERT (late interaction)** | One vector per token | 458 ms end-to-end **middle** | Token-level evidence at scale | Index size: tokens, not documents |
| **Cross-encoder (BERT-base)** | Nothing | 10,700 ms per 1k passages **slow** | Accuracy on a shortlist | Cannot scan a corpus |

Latencies from Khattab & Zaharia (2020), MS MARCO; DPR from Karpukhin et al. (2020), different hardware

## Slide 56 — Lecture Overview

Repeat of the outline on slide 40, now with the first four items greyed out (Why RAG, The RAG pipeline, Indexing, Retrieval). "Agentic RAG: Self-RAG, Search-R1 (10 mins)" and "Failure modes (15 mins)" remain in black.

## Slide 57 — Agentic RAG: Retrieval inside the Loop

Everything so far answers one question well. None of it decides **whether** to retrieve, **what** to ask, or **when to stop**.

- **Retrieval should be an action the agent takes**
- **Three decisions:** (1) retrieve or answer directly; (2) what query to issue; (3) whether the result is good enough

Illustration of a cartoon robot in three stages joined by arrows: at a laptop beside an unticked checklist, then examining documents with a magnifying glass, then at the laptop with the checklist ticked.

## Slide 58 — Self-RAG: Self-reflective RAG (Asai et al., 2024)

![Slide 58 — Self-RAG: Self-reflective RAG (Asai et al., 2024)](../images/03-retrieval-augmented-generation/slide-58.jpg)

**SELF-RAG** learns to retrieve, critique, and generate text passages to enhance overall generation quality, factuality, and verifiability.

Diagram of a worked example. Prompt: "How did US states get their names?"

- **Step 1: Retrieve on demand.** The model writes "US states got their names from a variety of sources." and emits a `Retrieve` token, which leads to a search (magnifying glass) returning passages 1, 2 and 3.
- **Step 2: Generate segment in parallel.** The model runs once each on Prompt + passage 1, 2 and 3:
  - Passage 1: tagged "Relevant" (green); "11 of 50 state names come from persons."; tagged "Supported" (green).
  - Passage 2: tagged "Irrelevant" (red); "Texas is named after a Native American tribe." (red, underlined).
  - Passage 3: tagged "Relevant" (green); "California's name has its origins in a 16th-century novel Las Sergas de Esplandián."; tagged "Partially" (orange).
- **Step 3: Critique outputs and select best segment.** Ranking: 1 (two green tags) > 3 (green and orange) > 2 (red). Segment 1 is selected and fed back to the model, which continues: `Retrieve` → "Repeat...." → "US states got their names from a variety of sources. 11 of 50 states names are come [sic] from persons. [1] 26 states are named after Native Americans, including Utah. [4]" (the bracketed numbers are passage markers, drawn as black circles).

## Slide 59 — CRAG: a critic grades the retrieval (Yan et al., 2024)

![Slide 59 — CRAG: a critic grades the retrieval (Yan et al., 2024)](../images/03-retrieval-augmented-generation/slide-59.jpg)

Callout pointing at the Retrieval Evaluator: "To evaluate the relevance of the retrieved docs to the input, and estimate a confidence based on which different knowledge retrieval actions can be triggered."

Diagram in three stages, top to bottom.

- **Retrieval:** input $x$, "Who was the screenwriter for *Death of a Batman*?" → Retrieved Documents $d_1$, $d_2$.
- **Knowledge Correction:** a **Retrieval Evaluator** (small neural network; "Ask: If retrieved documents are correct to $x$?") gives one of three verdicts:
  - **Correct** (green) → Knowledge Refinement.
  - **Ambiguous** (yellow) → both Knowledge Refinement and Knowledge Searching.
  - **Incorrect** (red) → Knowledge Searching.
  - *Knowledge Refinement:* $d_1$, $d_2$ → Decompose → strip 1, strip 2, ..., strip k → Filter (strip 2 is shaded and does not survive) → remaining strips → Recompose → $k_{in}$.
  - *Knowledge Searching:* $x$ → Rewrite → $q$: "Death of a Batman; screenwriter; Wikipedia" → Web Search → $k_1$, $k_2$, ..., $k_n$ → Select → $k_{ex}$.
- **Generation:** the Generator receives $x + k_{in}$ (Correct), $x + k_{in} + k_{ex}$ (Ambiguous), or $x + k_{ex}$ (Incorrect).

## Slide 60 — Search-R1: learn the search policy with RL (Jin et al., 2025)

![Slide 60 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../images/03-retrieval-augmented-generation/slide-60.jpg)

Screenshot of an example model trajectory on a dark background. The retrieved document texts are summarized in square brackets here; the rest is as shown.

```
Question: Who is older, Jed Hoyer or John William Henry II?

Ground Truth: John William Henry II

<think> I need to determine if Jed Hoyer or John William Henry II is older. I'll search for their ages. </think>
<search> Jed Hoyer or John William Henry II </search>
<information> Doc 1(Title: "Jed Hoyer") [biography excerpt: Wesleyan University, baseball, jobs in admissions, joining the Red Sox at 28, marriage in June 2010] ... </information>

<think> I found out that Jed Hoyer is a person. Now I need to find his age and compare it to John William Henry II's age. </think>
<search> John William Henry II </search>
<information> Doc 1(Title: "John W. Henry") [excerpt including: "John William Henry II was born on September 13, 1949 in Quincy, Illinois."] ... </information>

<think> I found out that John William Henry II was born on September 13, 1949. Now I need to find Jed Hoyer's birth year to compare. </think>
<search> Jed Hoyer birth year </search>
<information> Doc 1(Title: "Jed Hoyer") [same excerpt as the first search] ... </information>

<think> I found out that Jed Hoyer was born on December 7, 1973. Now I can compare his birth year to John William Henry II's birth year. </think>
<answer> John William Henry II </answer>
```

The visible part of the retrieved "Jed Hoyer" text (which is truncated with "...") does not show the December 7, 1973 birth date that the last think step states.

Search-R1 optimizes LLM reasoning trajectories with multi-turn search interactions

## Slide 61 — Search-R1: learn the search policy with RL (Jin et al., 2025)

![Slide 61 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../images/03-retrieval-augmented-generation/slide-61.jpg)

Two training-loop diagrams separated by a dashed line. Legend: yellow = Trained Models, green = Frozen Model, blue = Search Engine. In both, a **Rollout Module** holds a Search Engine and a Policy LLM that exchange messages in both directions.

- **PPO w. Search Engine:** $q$ → Rollout Module → $o$. $o$ goes to a Value LLM (trained), a Reward Model (frozen) and a Reference LLM (frozen). The Value LLM gives $v$; the Reward Model and Reference LLM outputs are summed ($\oplus$) into $r$. $v$ and $r$ → GAE → $A$. $A$ feeds back to the Policy LLM, and an arrow from GAE feeds back to the Value LLM.
- **GRPO w. Search Engine:** $q$ → Rollout Module → a group of outputs $o_1, o_2, \ldots, o_G$ → Reward Model and Reference LLM → rewards $r_1, r_2, \ldots, r_G$ (from the Reward Model) → Group Computation → $A_1, A_2, \ldots, A_G$. These feed back to the Policy LLM, together with a "KL" link from the Reference LLM.

Below the diagrams is the prompt template:

> Answer the given question. You must conduct reasoning inside `<think>` and `</think>` first every time you get new information. After reasoning, if you find you lack some knowledge, you can call a search engine by `<search>` query `</search>`, and it will return the top searched results between `<information>` and `</information>`. You can search as many times as you want. If you find no further external knowledge needed, you can directly provide the answer inside `<answer>` and `</answer>` without detailed illustrations. For example, `<answer>` xxx `</answer>`. Question: question.

## Slide 62 — Search-R1: learn the search policy with RL (Jin et al., 2025)

![Slide 62 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../images/03-retrieval-augmented-generation/slide-62.jpg)

Results table with two group headings, "General QA" on the left and "Multi-Hop QA" on the right. No rule separates the groups; the headings are centered as if NQ, TriviaQA and PopQA were the first group and HotpotQA, 2wiki and Musique, with the table cut off at the right, the second. The rows are under the heading **Qwen2.5-7b-Base/Instruct**, and a dashed line separates the two Search-R1 rows from the baselines. Bold as printed.

| Methods | NQ† | TriviaQA⋆ | PopQA⋆ | HotpotQA† | 2wiki⋆ | Musique⋆ |
|---|---|---|---|---|---|---|
| Direct Inference | 0.134 | 0.408 | 0.140 | 0.183 | 0.250 | 0.031 |
| CoT | 0.048 | 0.185 | 0.054 | 0.092 | 0.111 | 0.022 |
| IRCoT | 0.224 | 0.478 | 0.301 | 0.133 | 0.149 | 0.072 |
| Search-o1 | 0.151 | 0.443 | 0.131 | 0.187 | 0.176 | 0.058 |
| RAG | 0.349 | 0.585 | 0.392 | 0.299 | 0.235 | 0.058 |
| SFT | 0.318 | 0.354 | 0.121 | 0.217 | 0.259 | 0.066 |
| R1-base | 0.297 | 0.539 | 0.202 | 0.242 | 0.273 | 0.083 |
| R1-instruct | 0.270 | 0.537 | 0.199 | 0.237 | 0.292 | 0.072 |
| Rejection Sampling | 0.360 | 0.592 | 0.380 | 0.331 | 0.296 | 0.123 |
| Search-R1-base | **0.480** | **0.638** | **0.457** | **0.433** | 0.382 | **0.196** |
| Search-R1-instruct | 0.393 | 0.610 | 0.397 | 0.370 | **0.414** | 0.146 |

Two charts to the right, each with two noisy series against training "Step", one on a left axis (blue circles) and one on a right axis (red squares, "Train Reward", 0.1 to 0.5).

**Top chart.** x-axis: Step, 0 to about 230. Left axis: Response Length, 900 to 1150.

- Response Length (blue): approximately 1100 at step 0, 1050 at 50, 960 at 100, 1020 at 150, 1100 at 200, dropping to about 1010 at the end.
- Train Reward (red): approximately 0.13 at step 0, 0.14 at 50, 0.29 at 100, 0.39 at 150, 0.42 at 200.

**Bottom chart.** x-axis: Step, 0 to 200. Left axis: # Valid Search, ticks 1.4 to 2.0.

- # Valid Search (blue): approximately 1.4 at step 0, 1.42 at 50, 1.5 at 100, 1.68 at 150, 1.9 at 200.
- Train Reward (red): approximately 0.13 at step 0, 0.14 at 50, 0.28 at 100, 0.39 at 150, 0.41 at 200.

## Slide 63 — Lecture Overview

Repeat of the outline on slide 40, now with the first five items greyed out. Only "Failure modes (15 mins)" remains in black.

## Slide 64 — Issues with RAG

Three coloured cards side by side, each with a highlighted heading and an icon.

**Retrieval-side** (blue card, magnifying-glass icon)

- **Recall ceiling:** Missing evidence limits agent
- **Stale index:** Embeddings not update [sic]
- **Permission leak:** Use content not allowed to access

**Reader-side** (orange card, book icon)

- **Lost in the middle:** Position bias
- **Distraction:** Similar but irrelevant content
- **Evidence conflict:** Sources or knowledge conflicts

**Loop-side** (green card, circular-arrows icon)

- **Compounding error:** Early mistakes affect later decision
- **No stopping rule:** Lack clear conditions for finishing
- **Prompt injection:** Retrieved text steers the agent
