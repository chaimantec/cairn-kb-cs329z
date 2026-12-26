---
title: Lecture 2 — LLMs for Builders (slide deck)
lecture: 2
slides: 176
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture02.pdf
note: The deck prints no slide numbers. Slide N here is PDF page N.
figure_audit: 29 figure- and table-heavy slides (2, 18, 20, 21, 43, 48, 61, 62, 82-84, 88, 90, 103, 104, 110, 118, 123, 124, 137, 142, 146, 148, 154, 158, 164, 166, 170, 173) were checked against high-resolution crops of the PDF by independent readers. 25 agreed; one small correction each on slides 2, 90, 110 and 154 is applied. Another 39 (11, 27, 54, 60, 64, 67, 71, 96, 100, 102, 105-107, 109, 111, 113, 114, 116, 117, 121, 122, 133-136, 139, 140, 144, 145, 147, 150, 152, 153, 157, 161, 163, 167, 169, 172) were checked by an independent reader against 1800-pixel renders, eight of them again in close-up; 38 agreed and slide 64 is corrected. Values read off charts are approximate.
images: 63 slides have a rendered image, embedded under their heading. The other 113 are the title and section dividers, intermediate steps of drawings built up one piece per page (the finished step is rendered), and text, code and tables already transcribed exactly.
---

# Lecture 2 — LLMs for Builders: slide-by-slide

Text and figures of every slide in [`lecture02.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf), transcribed from the deck. The deck prints no slide numbers. Slide N here is PDF page N. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted.

**Many pages are animation steps.** The deck builds its diagrams one piece per page. A page that only adds to the one before is headed "Build step" and says what it adds. The finished diagrams are slide 43 (single-head attention), 48 (multi-head attention), 54 (transformer block), 60 (full decoder-only transformer), 82 (linear-attention state update) and 133 (KV cache). Titles in parentheses are descriptions, for pages that print no title.

**Printed slips worth knowing.** Slide 20 says to divide the *probabilities* by the temperature; the lecturer says logits (≈10:06). Slide 99 prints $-\log(0.0124) = 1.907$, a base-10 logarithm, without stating the base. Slide 135's image credit repeats the roofline slide's URL.

**Companion pages:** [wiki page](../../wiki/02-llms-for-builders.md) · [transcript](../transcripts/02-llms-for-builders.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–5 | The LLM stack, objectives, overview |
| 6–13 | What a language model is; generative or discriminative |
| 14–23 | Sampling: greedy, top-p, top-k, temperature, beam search |
| 24–62 | Transformers: attention, causal mask, multi-head attention, comparison with recurrence |
| 63–85 | Linear attention, its derivation and its limits; context length |
| 86–91 | Mixing full and linear attention; Kimi K3; why it matters for agents |
| 92–100 | Training: the cross-entropy loss |
| 101–107 | Pretraining data and data mixing |
| 108–111 | Midtraining |
| 112–118 | Post-training: instruction tuning, RLHF, RLVR, SWE-smith |
| 119–137 | Inference: GPUs, prefill and decode, KV cache, metrics, speculative decoding |
| 138–148 | Test-time scaling: chain of thought, reasoning effort, repeated sampling, self-consistency |
| 149–159 | LLMs for agents: structured output, DSPy, classifiers, tool calling |
| 160–173 | Context engineering: context rot, bloat, caching, compaction, recursive LMs |
| 174–176 | Summary |

---

## Slide 1 — LLMs for Builders

CS 329Z: Engineering AI Agents

**LLMs for Builders**

Diyi Yang, Michael Ryan, John Yang

Title slide with the Stanford logo (red block S with a green tree) at top right.

## Slide 2 — The LLM Stack

![Slide 2 — The LLM Stack](../images/02-llms-for-builders/slide-2.png)

Layer labels on the left, each in a box: **LLM Applications** (top), **LLM Adaptation** (middle), **LLM Engineering** (bottom). The top two are joined to their tiers by dashed lines; the Engineering box sits directly on the bottom tier.

Figure: a pyramid cut into three horizontal tiers (dark red outline), with coloured loops drawn over it showing which topics each course covers.

Items in the tiers:

- Top tier (Applications): Agents (in pink), Chatbots, RAG
- Middle tier (Adaptation): Finetuning, Distillation, In-Context Learning, LoRA, Learning from Feedback (RLHF/DPO)
- Bottom tier (Engineering): Distributed Compute, Architectures, GPU Kernels, Scaling Laws, Post-training, Pretraining, RL, Tokenizer

Course loops:

- **CS329Z** (pink): encloses Agents, Chatbots, RAG, Finetuning and In-Context Learning; it bends around to leave out Distillation and LoRA.
- **CS224N** (green): encloses Agents, Chatbots, RAG, Finetuning, Distillation, In-Context Learning, LoRA, Learning from Feedback (RLHF/DPO), and, in the bottom tier, Architectures, Post-training and Pretraining; it bends around to leave out Distributed Compute and GPU Kernels (and does not reach Scaling Laws, RL or Tokenizer).
- **CS336** (blue): encloses Learning from Feedback (RLHF/DPO) and all the bottom-tier items (Distributed Compute, Architectures, GPU Kernels, Scaling Laws, Post-training, Pretraining, RL, Tokenizer).

A pink callout box at top right expands "Agents":

- Agent Frameworks
- Multi Agent
- Agent Memory
- Proactive Agents
- Agent Evals
- Agent Design
- …

## Slide 3 — (How high in the stack this course operates)

We are going to operate at the **highest level of the LLM stack**, but it is still important to understand a bit about **how they work**…

## Slide 4 — Learning Objectives

- **Understand and explain** the core design decisions that go into training and inferencing modern Large Language Models (LLMs).
- **Synthesize** how these design decisions lead to limitations that impact the way in which applications leverage LLMs.

## Slide 5 — Lecture Overview

- What is a Language Model?
- Language Model Architecture
- Training
- Inference
- LLMs for Agents

## Slide 6 — What is a Language Model?

Section divider. A progress bar along the bottom has five segments: Language Models? (highlighted), Architecture, Training, Inference, LLMs for Agents.

## Slide 7 — (Chain-rule factorisation, annotated)

$$P(x_{1:T}) = \prod_{t=1}^{T} P(x_t \mid x_{\lt t})$$

Annotations under the equation, colour-matched to its parts:

- $P(x_{1:T})$ (blue underline): "Probability of a sequence of tokens"
- $=$: "Equals"
- $\prod_{t=1}^{T}$ (circled in red): "Product from the first to last token"
- $P(x_t \mid x_{\lt t})$ (green underline): "of the probability of the current token given the previous tokens"

## Slide 8 — (Worked example of the factorisation)

$$P(x_{1:T}) = \prod_{t=1}^{T} P(x_t \mid x_{\lt t})$$

A sentence shown as six token boxes: "The", "class", "was", "about", "agents", ".".

Each row below gives one conditional probability, and an arrow carries its value to a column on the right:

- $P(\text{The}) = 0.0377$
- $P(\text{class} \mid \text{The}) = 0.0001$
- $P(\text{was} \mid \text{The, class}) = 0.0344$
- …
- $P(\text{.} \mid \text{The, class, was, about, agents})$, value $0.0252$

In the last row, the symbol between the closing bracket and 0.0252 is an equals sign with a multiplication sign overprinted on it. 0.0252 is underlined like the last line of a column multiplication, and the result below it is **1.2e-17**.

\*in practice we typically take the sum of the log of the probabilities instead for numerical stability.

## Slide 9 — (What a language model is)

$$P(x_{1:T}) = \prod_{t=1}^{T} P(x_t \mid x_{\lt t})$$

$P(x_{1:T})$ is circled in red, labelled: "This is a Language Model".

## Slide 10 — Generative vs. Discriminative Models

Section title slide.

## Slide 11 — (Discriminative vs. Generative)

![Slide 11 — (Discriminative vs. Generative)](../images/02-llms-for-builders/slide-11.jpg)

Two column headings: **Discriminative** and **Generative**.

Figure: two scatter plots of the same two clusters of dots (blue on the left and lower, red on the right and upper), without axes.

- Discriminative: a black dashed straight line runs diagonally between the blue and red clusters, separating them.
- Generative: each cluster is covered by its own shaded ellipse (a blue one around the blue dots, a red one around the red dots); there is no dividing line.

Under Discriminative: **Learn to Distinguish Classes**

**E.g.**
- Logistic Regression
- SVM

Under Generative: **Learn Distribution of Data**

**E.g.**
- Naive Bayes
- Diffusion models

Image Credit: Akanksha Malhotra | medium.com

## Slide 12 — Knowledge Check

Are Language Models that model the probability of a token sequence as shown below **generative** or **discriminative**?

$$P(x_{1:T}) = \prod_{t=1}^{T} P(x_t \mid x_{\lt t})$$

This isn't meant to be a trick question, but the notation here can make it tricky.

## Slide 13 — (Answer: LMs are generative)

$$P(x_{1:T}) = P(x_1, x_2, x_3, ..., x_T)$$

LMs are **generative**, which means we can sample from them.

## Slide 14 — Language Model Sampling

Section title slide.

## Slide 15 — (Candidate next tokens)

Diagram: a left-to-right chain of token boxes "The" → "class" → "was" → "about". From "about", curved arrows fan out to ten candidate next-token boxes, top to bottom: "to", "as", "the", "a", "two", "how", "getting", "three", "time", and an opening quotation mark “.

## Slide 16 — (Conditional probability of each candidate)

Build step of slide 15 (view shifted to the candidates): next to each candidate is its conditional probability $P(\text{candidate} \mid \text{The, class, was, about})$:

| Candidate | Probability |
|---|---|
| to | 0.3171 |
| as | 0.0491 |
| the | 0.036 |
| a | 0.033 |
| two | 0.0147 |
| how | 0.0124 |
| getting | 0.0101 |
| three | 0.01 |
| time | 0.0091 |
| “ | 0.0081 |

## Slide 17 — (Most likely token highlighted)

The same ten candidates and probabilities as slide 16, now drawn as a horizontal bar chart (dark red bars, one series, bar length proportional to probability). "to" (0.3171), by far the longest bar, is outlined with an orange box.

## Slide 18 — (Sampling strategies)

![Slide 18 — (Sampling strategies)](../images/02-llms-for-builders/slide-18.jpg)

We don't always have to pick the most likely next token. There are different sampling (decoding) strategies.

- Greedy
- Nucleus (top p)
- Top k
- …

Diagram: the chain has been extended to "about" → "to", and "to" fans out to ten candidates with probabilities. The orange box is around "begin" (the second most likely, not the top one).

| Candidate | Probability |
|---|---|
| be | 0.1501 |
| begin (boxed) | 0.0855 |
| go | 0.0627 |
| start | 0.0496 |
| get | 0.0390 |
| become | 0.0342 |
| enter | 0.0313 |
| take | 0.0220 |
| end | 0.0192 |
| graduate | 0.0180 |

## Slide 19 — (The completed sampled sequence)

Chain of token boxes joined by arrows: "The" → "class" → "was" → "about" → "to" → "begin" → ".".

## Slide 20 — Temperature

![Slide 20 — Temperature](../images/02-llms-for-builders/slide-20.png)

Divide all the probabilities by some temperature T and then renormalize to sum to 1.

Figure titled: Next-token distribution for: "I am tired, I will take a ___". Four bar charts in a 2x2 grid. In each, the y-axis is "Probability (%)" from 0 to 100, the x-axis lists the tokens nap, break, rest, bath, shower, and there is one data series (bars coloured by token: nap blue, break light blue, rest grey, bath salmon, shower darker red-orange). Values are approximate, read off the axis:

| Panel | nap | break | rest | bath | shower |
|---|---|---|---|---|---|
| T = 0.1 | 100 | 0 | 0 | 0 | 0 |
| T = 0.5 | 75 | 18 | 4 | 2.5 | 2 |
| T = 1.0 | 50 | 25 | 11 | 8.5 | 7 |
| T = 2.0 | 34 | 24 | 16 | 14 | 13 |

Image Credit: https://towardsdatascience.com/decoding-the-temperature-parameter-in-llms/

## Slide 21 — Beam Search

![Slide 21 — Beam Search](../images/02-llms-for-builders/slide-21.jpg)

Diagram: a search tree of circles (candidate words) growing left to right from a white "start" node. Green shading marks highlighted candidates (darker and lighter shades); other candidates are pale grey.

- From "start", arrows go to a column: a, …, arrived (light green), the (dark green), …, zebra.
- From "arrived", arrows go to: a, …, the (light green), witch (light green), …, zebra. Neither of these is expanded further.
- From "the", arrows go to: a, …, green (dark green), witch (medium green), …, start.
- From "green", arrows go to: a, …, mage (light green), witch (dark green), …, zebra.
- From "witch" (the one after "the"), arrows go to: a, …, arrived (light green), who (medium green), …, zebra.
- From the new "witch" (after "green") and from "who", further arrows fan out to the right with no nodes drawn.

Image Credit: https://medium.com/@chawthirisan/beam-search-navigating-possibilities-with-controlled-exploration-dde901e9baa7

## Slide 22 — Considerations for Sampling

- Each Sampling Strategy has different tradeoffs
- Temperature and Top-p/Top-k help with diversity
- The strategy you use may depend on your task
  - Math/Code are more predictable (lower temperature)
  - Creative Writing may benefit from higher diversity
- Your strategy also depends on your budget (beam search has higher time and memory complexity)

## Slide 23 — Further Reading

- **Decoding Strategies in Large Language Models**: https://huggingface.co/blog/mlabonne/decoding-strategies
- **Tokenizers**: https://huggingface.co/learn/llm-course/en/chapter2/4
- **Generative Models**: https://deepgenerativemodels.github.io/notes/introduction/

## Slide 24 — Language Model Architecture

Section divider with the progress bar; "Architecture" is highlighted.

## Slide 25 — A brief history of Language Model Architectures

- N-gram Models (Pre 2010s)
- First Neural Language Model (2003)
- Recurrent Neural Network Language Models (2010)
- Long Short Term Memory (Invented 1997 & popularized for LMs 2014)

## Slide 26 — Transformers

Only the title is shown; no figure is visible despite the credit line.

Figure Credit: DeltaNet Explained (Part III) | Songlin Yang

## Slide 27 — Transformers: Attention Is All You Need (2017)

![Slide 27 — Transformers: Attention Is All You Need (2017)](../images/02-llms-for-builders/slide-27.jpg)

Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin

Diagram: the Transformer architecture, with a red box labelled **Decoder** around the right-hand stack. The left-hand side is hidden under a solid red block labelled **Encoder**.

The decoder, from bottom to top: Outputs (shifted right) → Output Embedding → added (⊕) to Positional Encoding → a block repeated N× → Linear → Softmax → Output Probabilities.

Inside the N× block, bottom to top: Masked Multi-Head Attention → Add & Norm → Multi-Head Attention (which also receives two arrows coming from the hidden encoder side) → Add & Norm → Feed Forward → Add & Norm. Each sublayer has a residual connection running around it into its Add & Norm.

Image Credit: Attention Is All You Need

## Slide 28 — Decoder-only Transformer

Start of a build (completed at slide 54): four input token boxes along the bottom, "The", "class", "was", "about".

## Slide 29 — Decoder-only Transformer

Build step of slide 28: an arrow from each token goes up to a vector (a row of dots with an ellipsis), labelled "Embedding" (red). Each token's vector has its own colour: "The" red, "class" grey, "was" green, "about" orange.

## Slide 30 — Decoder-only Transformer

Build step of slide 29: a "Positional Embedding" (red label), drawn as a black vector, is added (+) to each token embedding, and an arrow goes up to the resulting vector (a darker shade of the token's colour).

## Slide 31 — Decoder-only Transformer

Build step of slide 30: arrows from the four position-added vectors feed into one stacked matrix (four rows, one per token: dark red, grey, dark green, orange).

## Slide 32 — Important! Pay Close Attention Here!

**Important!** Pay Close *Attention* Here!

**If you get lost here much of the rest of the lecture will be very confusing!**

## Slide 33 — Attention Layer

Build step of slide 31: same diagram, with the title changed to "Attention Layer". The attention build that starts here is described in full at slide 43 (single head) and slide 49 (multi-head).

## Slide 34 — Attention Layer

Build step of slide 33: the stacked four-row matrix is now wrapped as "Layer Norm( … )".

## Slide 35 — Attention Layer

Build step of slide 34: the normalised matrix feeds three weight matrices, $W_Q$ (orange), $W_K$ (red) and $W_V$ (blue), which produce $Q$ (orange dots, 4 rows by 3 columns), $K^T$ (red dots, 3 rows by 4 columns) and $V$ (blue dots, 4 rows by 3 columns). Each of the three has a small black vector added to it (+).

Red annotation: "Matrix Multiply to obtain Q, K, V activations".

## Slide 36 — Attention Layer

Build step of slide 35: $Q$ and $K^T$ are multiplied (⊗) to give a 4-by-4 matrix (orange dots). The attention formula appears at left, with only the $QK^T$ part dark and the rest faded:

$$\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

## Slide 37 — Attention Layer

Build step of slide 36: the 4-by-4 matrix gets a "Causal Attention Mask" (red label). The cells above the diagonal are blacked out, so row 1 keeps 1 dot, row 2 keeps 2, row 3 keeps 3 and row 4 keeps all 4.

## Slide 38 — Attention Layer

Build step of slide 37: the "Causal Attention Mask" label is gone and the masked matrix is shown divided by $\sqrt{d_k}$; that part of the formula is now dark.

## Slide 39 — Attention Layer

Build step of slide 38: "Softmax( … )" is applied to the scaled masked matrix, giving a 4-by-4 matrix with dots only on and below the diagonal (the masked positions are empty).

## Slide 40 — Attention Layer

Build step of slide 39: the softmax result is multiplied (⊗) by $V$, giving a 4-by-3 matrix (brown dots). The whole formula is now dark.

## Slide 41 — Attention Layer

Build step of slide 40: the formula is removed; the brown 4-by-3 matrix is multiplied by a fourth weight matrix $W_O$ (pink), giving a pink matrix with four rows at the full embedding width, with a black vector added (+).

Red annotation: "Matrix Multiply to project back to model dimensions".

## Slide 42 — Attention Layer

Build step of slide 41: an arrow starts at the "Layer Norm(" label beside the stacked input matrix, runs round the left side through a ⊕, and ends at the pink output matrix, labelled "Residual Connection".

## Slide 43 — Attention Layer → Multi-Head Attention Layer

![Slide 43 — Attention Layer → Multi-Head Attention Layer](../images/02-llms-for-builders/slide-43.png)

The completed single-head attention diagram (slide 42 without the red label). The title now reads "Attention Layer", a downward arrow, then "Multi-Head Attention Layer".

The diagram, from bottom to top:

1. The tokens "The", "class", "was", "about" each become an embedding vector; a positional vector (black) is added to each.
2. The four resulting vectors are stacked into a matrix (one row per token), and Layer Norm is applied.
3. The normalised matrix is multiplied by $W_Q$, $W_K$ and $W_V$ to give $Q$ (4×3 dots), $K^T$ (3×4) and $V$ (4×3), each with a black vector added.
4. $Q$ ⊗ $K^T$ gives a 4×4 matrix; the causal mask blacks out the cells above the diagonal; it is divided by $\sqrt{d_k}$ and passed through Softmax, giving a lower-triangular 4×4 matrix.
5. That matrix ⊗ $V$ gives a 4×3 matrix (brown).
6. The brown matrix is multiplied by $W_O$, a black vector is added, giving the pink output at model width.
7. A residual connection (⊕) runs from the "Layer Norm(" label at the bottom to the pink output.

(The matrix sizes are the dot counts as drawn.)

## Slide 44 — Multi-Head Attention Layer

Build step of slide 43: the title is now just "Multi-Head Attention Layer", the $W_O$ projection, its pink output and the residual arrow are temporarily removed, and a red note appears: "1. Multiple Weight Matrices".

## Slide 45 — Multi-Head Attention Layer

Build step of slide 44: $W_Q$, $W_K$, $W_V$, their black vectors, $Q$, $K^T$, $V$, the attention matrices and the brown outputs are each drawn as a stack of three (three heads).

## Slide 46 — Multi-Head Attention Layer

Build step of slide 45: the three brown outputs are concatenated side by side into one wider matrix (4 rows by 9 columns of dots). Red note: "2. Concatenate Attention Outputs".

## Slide 47 — Multi-Head Attention Layer

Build step of slide 46: a wider $W_O$ (pink) projects the concatenated matrix to the pink output, and the residual connection (⊕) returns. Red note: "3. Bigger Projection Matrix".

## Slide 48 — Multi-Head Attention Layer

![Slide 48 — Multi-Head Attention Layer](../images/02-llms-for-builders/slide-48.png)

The completed multi-head diagram: slide 47 without the three red notes. Compared with the single-head diagram (slide 43), there are three sets of $W_Q$, $W_K$, $W_V$, each computing its own $Q$, $K^T$, $V$, masked and scaled softmax and output; the three 4×3 outputs are concatenated into a 4×9 matrix, projected by a larger $W_O$ to model width, and joined by the same residual connection.

## Slide 49 — Decoder-only Transformer

Animation transition: a large solid pink rectangle covers the attention diagram (and part of the title, "Decoder-only Transformer"). Only the tokens, embeddings, positional vectors and the Layer Norm matrix remain visible below it.

## Slide 50 — Decoder-only Transformer

Build step of slide 49: the whole attention computation is collapsed into one pink box, "Multi-head, Causal Self-Attention Layer", which takes the Layer Norm matrix as input and outputs a four-row pink matrix.

## Slide 51 — Decoder-only Transformer

Build step of slide 50: the pink output matrix is wrapped as "Layer Norm( … )".

## Slide 52 — Decoder-only Transformer

Build step of slide 51: adds a residual connection: an arrow from the lower "Layer Norm(" label, through a ⊕, to the upper "Layer Norm(" label.

## Slide 53 — Decoder-only Transformer

Build step of slide 52: adds a "Feed Forward" layer (blue box) above the upper Layer Norm, outputting a four-row blue matrix.

## Slide 54 — Decoder-only Transformer

![Slide 54 — Decoder-only Transformer](../images/02-llms-for-builders/slide-54.png)

Build step of slide 53, completing one Transformer block: a second residual connection (⊕) runs from the matrix inside the upper "Layer Norm( … )", around the Feed Forward layer, to its output.

The completed diagram, bottom to top:

1. Tokens "The", "class", "was", "about" → embeddings, plus positional embeddings.
2. The stacked matrix passes through Layer Norm.
3. Multi-head, Causal Self-Attention Layer.
4. Residual connection: an arrow from the lower "Layer Norm(" label, through ⊕, into the upper "Layer Norm(" that wraps the attention output.
5. Feed Forward.
6. Residual connection: from the upper "Layer Norm( … )" matrix, through ⊕, to the Feed Forward output.

## Slide 55 — Decoder-only Transformer

Animation transition: a large solid red rectangle covers the Transformer block drawn at slide 54. Only the tokens, embeddings, positional vectors and the first Layer Norm matrix remain visible.

## Slide 56 — Decoder-only Transformer

Build step of slide 55: the whole block of slide 54 is collapsed into one red box, "Transformer Block x N", which takes the Layer Norm matrix and outputs a four-row red matrix.

## Slide 57 — Decoder-only Transformer

Build step of slide 56: the block's output is wrapped as "Layer Norm( … )" and an arrow goes up into a dark red box, "LM Head".

## Slide 58 — Decoder-only Transformer

Build step of slide 57: the LM Head outputs a four-row dark red matrix.

## Slide 59 — Decoder-only Transformer

Build step of slide 58: the LM Head output is wrapped as "Softmax( … )".

## Slide 60 — (Decoder-only Transformer, one output distribution per position)

![Slide 60 — (Decoder-only Transformer, one output distribution per position)](../images/02-llms-for-builders/slide-60.png)

Build step of slide 59, completing the architecture: the title is removed, and arrows from the softmax output matrix go to four separate vectors along the top, each written "Softmax( … )", one per row of the matrix.

The completed diagram, bottom to top:

1. Input tokens "The", "class", "was", "about".
2. Each token's embedding plus a positional embedding.
3. The four vectors stacked into a matrix, then Layer Norm.
4. Transformer Block x N (the contents are those of slide 54: multi-head causal self-attention and feed forward, with residual connections).
5. Layer Norm.
6. LM Head.
7. Softmax, giving four vectors, one for each input position.

## Slide 61 — Attention vs Recurrence

A table image from a paper, with its caption:

> Table 1: Maximum path lengths, per-layer complexity and minimum number of sequential operations for different layer types. $n$ is the sequence length, $d$ is the representation dimension, $k$ is the kernel size of convolutions and $r$ the size of the neighborhood in restricted self-attention.

| Layer Type | Complexity per Layer | Sequential Operations | Maximum Path Length |
|---|---|---|---|
| Self-Attention | $O(n^2 \cdot d)$ | $O(1)$ | $O(1)$ |
| Recurrent | $O(n \cdot d^2)$ | $O(n)$ | $O(n)$ |
| Convolutional | $O(k \cdot n \cdot d^2)$ | $O(1)$ | $O(log_k(n))$ |
| Self-Attention (restricted) | $O(r \cdot n \cdot d)$ | $O(1)$ | $O(n/r)$ |

A red rectangle highlights the "Complexity per Layer" and "Sequential Operations" columns (headers included) for the Self-Attention and Recurrent rows.

Red text below the table:

- O(1) Sequential Operations is a huge deal for parallel training on GPUs!
- O(n²) Sequence length means long context becomes expensive.

Table Credit: Attention Is All You Need

## Slide 62 — Transformers were better and cheaper

A results table image from a paper (green boxes around the reference numbers):

| Model | BLEU EN-DE | BLEU EN-FR | Training Cost (FLOPs) EN-DE | Training Cost (FLOPs) EN-FR |
|---|---|---|---|---|
| ByteNet [18] | 23.75 | | | |
| Deep-Att + PosUnk [39] | | 39.2 | | $1.0 \cdot 10^{20}$ |
| GNMT + RL [38] | 24.6 | 39.92 | $2.3 \cdot 10^{19}$ | $1.4 \cdot 10^{20}$ |
| ConvS2S [9] | 25.16 | 40.46 | $9.6 \cdot 10^{18}$ | $1.5 \cdot 10^{20}$ |
| MoE [32] | 26.03 | 40.56 | $2.0 \cdot 10^{19}$ | $1.2 \cdot 10^{20}$ |
| Deep-Att + PosUnk Ensemble [39] | | 40.4 | | $8.0 \cdot 10^{20}$ |
| GNMT + RL Ensemble [38] | 26.30 | 41.16 | $1.8 \cdot 10^{20}$ | $1.1 \cdot 10^{21}$ |
| ConvS2S Ensemble [9] | 26.36 | **41.29** | $7.7 \cdot 10^{19}$ | $1.2 \cdot 10^{21}$ |
| Transformer (base model) | 27.3 | 38.1 | $\mathbf{3.3 \cdot 10^{18}}$ (one value centred across both cost columns) | |
| Transformer (big) | **28.4** | **41.8** | $2.3 \cdot 10^{19}$ (one value centred across both cost columns) | |

A red rectangle highlights the two Transformer rows. Bold entries are bold on the slide.

Table Credit: Attention Is All You Need

## Slide 63 — Linear Attention

Section title slide with only the heading "Linear Attention".

Figure Credit: DeltaNet Explained (Part III) (underlined link) | Songlin Yang

## Slide 64 — Attention Layer → Linear Attention

![Slide 64 — Attention Layer → Linear Attention](../images/02-llms-for-builders/slide-64.png)

Heading at left reads "Attention Layer", a down arrow, then "Linear Attention". This is the starting diagram for the derivation that runs through slide 82: the standard causal self-attention layer, shown for the single token "The".

Diagram, bottom to top:

- A box "The" points up to a token embedding (red dots); a second vector (black dots) is added to it ("+"), giving a dark-red vector. An arrow takes this vector into the first row of a matrix wrapped in "Layer Norm( )".
- The normalized matrix feeds three weight blocks: $W_Q$ (yellow), $W_K$ (red), $W_V$ (blue). They produce matrices labelled Q, $K^T$ and V, each with an added black vector ("+"). The first row of Q, the first column of $K^T$ and the first row of V are filled for this one token, three dots each.
- Q and $K^T$ are multiplied (⊗). The product is a square matrix with a black staircase region in the upper right (the mask). It is written $\text{Softmax}( \ldots \div \sqrt{d_k} ) =$ and yields a square matrix of weights (orange dot in the first cell).
- That matrix is multiplied (⊗) by V, giving a matrix (brown dots), which goes into $W_O$ (pink) to produce the output matrix (pink dots), with an added black vector ("+").
- A skip connection (circled "+") runs from the Layer Norm input side up to the output matrix.

## Slide 65 — Linear Attention

Build step of slide 64: removes "Attention Layer" and the down arrow, leaving only the heading "Linear Attention". The diagram, including Softmax and $\div \sqrt{d_k}$, is unchanged.

## Slide 66 — Linear Attention

Build step of slide 65: adds the red caption "“Drop Softmax”" and removes "Softmax( ) $\div \sqrt{d_k}$ =" from the diagram. A plain arrow now leads from the masked product of Q and $K^T$ straight to the weight matrix that multiplies V.

## Slide 67 — Linear Attention

![Slide 67 — Linear Attention](../images/02-llms-for-builders/slide-67.png)

Build step of slide 66: a red rectangle now encloses the Q, $K^T$, V computation (the two multiplications and their results). Added red text:

- "Everything here is now linear!"
- "We can change the associativity."
- "Let’s Multiply K and V instead."

## Slide 68 — Linear Attention

Build step of slide 67: removes the captions, the rectangle and everything above Q, $K^T$ and V (both multiplications, the mask, $W_O$, the output and the skip connection), leaving the input "The", Layer Norm, $W_Q$, $W_K$, $W_V$ and Q, $K^T$, V.

## Slide 69 — Linear Attention

Build step of slide 68: adds a new multiplication (⊗) of $K^T$ and V producing a 3×3 matrix (magenta dots) labelled $S_1$, the state after the first token. Red highlight boxes surround the subscript "1" and the input token "The" with its embedding vectors.

## Slide 70 — Linear Attention

Build step of slide 69: removes the highlights and adds the multiplication of Q by $S_1$, giving a new matrix (brown dots, filled for one token) at the upper left. In the diagram's terms the token's output is now $Q \otimes S_1$ with $S_1 = K^T \otimes V$, rather than $(Q \otimes K^T) \otimes V$.

## Slide 71 — Linear Attention

![Slide 71 — Linear Attention](../images/02-llms-for-builders/slide-71.png)

Build step of slide 70: the product $Q \otimes S_1$ now feeds $W_O$, producing the output matrix (pink dots, plus added black vector), and the skip connection (circled "+") is drawn again, now on the right side, from the Layer Norm to the output.

## Slide 72 — Linear Attention Update Rule

Build step of slide 71: only the heading changes, to "Linear Attention Update Rule".

## Slide 73 — Linear Attention Update Rule

Build step of slide 72: adds a red-boxed label "Clear Unimportant Memory" at the right and empties the intermediate activations (Layer Norm matrix, Q, $K^T$, V, the product and the output). The matrix $S_1$ stays filled, as do the input "The" vectors and the added black vectors.

## Slide 74 — Linear Attention Update Rule

Build step of slide 73: replaces the label with red text "Save the state" and removes the arrow from $S_1$ to the multiplication with Q. $S_1$ is what is kept.

## Slide 75 — Linear Attention Update Rule

Build step of slide 74: removes the caption, adds the second token "class" (grey embedding plus added black vector) entering the Layer Norm matrix as its second row, and moves $S_1$ to the right to make room.

## Slide 76 — Linear Attention Update Rule

Build step of slide 75: fills in the second token's Q row, $K^T$ column and V row.

## Slide 77 — Linear Attention Update Rule

Build step of slide 76: adds the product of the second token's $K^T$ and V as a new 3×3 matrix, beside $S_1$.

## Slide 78 — Linear Attention Update Rule

Build step of slide 77: adds that new matrix to $S_1$ (circled "+") to give $S_2$, which is multiplied by the second token's Q. In equation form, $S_2 = S_1 + K_2^T V_2$ (notation for the diagram's operations; no equation is printed).

## Slide 79 — Linear Attention Update Rule

Build step of slide 78: fills in the second token's row of $Q \otimes S_2$ and of the output after $W_O$.

## Slide 80 — Linear Attention Update Rule

Build step of slide 79: adds the red-boxed label "Clear Unimportant Memory" again; the second token's activations are emptied and only $S_2$ is kept ($S_1$ and the separate $K^T V$ product are gone).

## Slide 81 — Linear Attention Update Rule

Build step of slide 80: removes the label and adds the third token "was" (green), with its Q, $K^T$, V entries; its $K^T V$ product is added to $S_2$ to give $S_3$, and $Q \otimes S_3$ passes through $W_O$ to give the third output row.

## Slide 82 — Linear Attention Update Rule

![Slide 82 — Linear Attention Update Rule](../images/02-llms-for-builders/slide-82.png)

The completed build: the same step for the fourth token "about" (orange), with $S_3$ plus the new $K^T V$ product giving $S_4$.

Diagram as shown here:

- Four input boxes "The" (red), "class" (grey), "was" (green), "about" (orange), each a token embedding plus an added black vector, all pointing into the "Layer Norm( )" matrix.
- Only the current token's activations are filled: the fourth row of Q, the fourth column of $K^T$, the fourth row of V, each produced by $W_Q$, $W_K$, $W_V$ with an added black vector.
- $K^T \otimes V$ for this token gives a 3×3 matrix (magenta). It is added (circled "+") to the previous state $S_3$ to give $S_4$.
- $Q \otimes S_4$ gives the fourth row of a matrix (brown), which goes through $W_O$ to the fourth output row (pink), plus an added black vector and the skip connection.

The derivation from slides 64–82 in full. No equations are printed on these slides apart from "Softmax( ) $\div \sqrt{d_k}$ =" on slides 64–65; the notation below writes out the operations the diagrams draw.

1. Standard attention: $\text{Softmax}\left( (Q K^T) \div \sqrt{d_k} \right) V$, with a mask on the $Q K^T$ matrix (slides 64–65).
2. "Drop Softmax", together with $\div \sqrt{d_k}$, leaving $(Q K^T) V$, with the mask still drawn (slide 66).
3. Everything is now linear, so change the associativity and multiply K and V first: $Q (K^T V)$ (slides 67–70).
4. Keep the product as a state: $S_1 = K_1^T V_1$ (slides 69–74).
5. For each new token $t$, update and read the state:

$$S_t = S_{t-1} + K_t^T V_t$$

$$\text{output}_ t = Q_t S_t \quad \text{(then } W_O \text{ and the skip connection)}$$

After each token the activations are cleared and only the state is saved (slides 73–82). In the diagram the state is a 3×3 matrix at every step.

Note: on slide 82 the row shown inside the Layer Norm matrix is still dark green (the colour of "was"), in the third-row position, while Q, $K^T$, V and the output show the fourth token's entries.

## Slide 83 — Linear Attention is way faster and has a better memory footprint

![Slide 83 — Linear Attention is way faster and has a better memory footprint](../images/02-llms-for-builders/slide-83.jpg)

Figure from a paper: two line charts side by side, x-axis "Sequence Length" ($2^9$ to $2^{16}$) on both, log-scale y-axes. Five series each, with a shared legend in the right chart: linear(ours) (black solid, ×), softmax (red dashed, triangles), lsh-1 (blue dotted, +), lsh-4 (blue dotted, right-pointing triangles), lsh-8 (blue dotted, circles).

Left chart, y-axis "Time (milliseconds)", about $10^0$ to $10^2$ (approximate values):

- linear (ours), black: 0.6 at $2^9$, 1.2 at $2^{10}$, 2.5 at $2^{11}$, 5 at $2^{12}$, 10 at $2^{13}$, 21 at $2^{14}$, 100 at $2^{16}$.
- softmax, red: 1.4 at $2^9$, 4.7 at $2^{10}$, 17 at $2^{11}$, 70 at $2^{12}$; the series stops at $2^{12}$.
- lsh-1: 1.2 at $2^9$, 2.4, 4.8, 9.5, 19, 38 at $2^{14}$, 165 at $2^{16}$.
- lsh-4: 3.3 at $2^9$, 6.5, 12.5, 25, 49, 100 at $2^{14}$ (stops there).
- lsh-8: 6 at $2^9$, 12, 23, 45, 90, 180 at $2^{14}$ (stops there).

Right chart, y-axis "GPU Memory (MB)", about $10^1$ to $10^3$ and above (approximate values):

- linear (ours), black: 12 at $2^9$, 24, 48, 97, 195, 390 at $2^{14}$, 1550 at $2^{16}$.
- softmax, red: 46 at $2^9$, 175 at $2^{10}$, 670 at $2^{11}$, 2600 at $2^{12}$ (stops there).
- lsh-1: 22 at $2^9$, 44, 87, 175, 350, 700 at $2^{14}$, 3300 at $2^{16}$.
- lsh-4: 47 at $2^9$, 95, 190, 375, 750, 1500 at $2^{14}$ (stops there).
- lsh-8: 80 at $2^9$, 160, 320, 640, 1270, 2550 at $2^{14}$ (stops there).

Caption:

> Figure 1: Comparison of the computational requirements for a forward/backward pass for Reformer (lsh-X), softmax attention and linear attention. Linear and Reformer models scale linearly with the sequence length unlike softmax which scales with the square of the sequence length both in memory and time. Full details of the experiment can be found in § 4.1.

Figure Credit: Transformers are RNNs Fast Autoregressive Transformers with Linear Attention

## Slide 84 — However… it struggles more with longer context

![Slide 84 — However… it struggles more with longer context](../images/02-llms-for-builders/slide-84.jpg)

Left: a table of needle-in-a-haystack (NIAH) tasks. In the examples "long-context" is coloured purple and the magic numbers orange; the "(essays) ......" filler and the distractor line are grey.

| Task | Configuration | Example |
|---|---|---|
| Single NIAH (S-NIAH) | type_key = word; type_value = number; type_haystack = essay; size_haystack ∝ context length | (essays) ...... One of the special magic numbers for long-context is: 12345. ...... What is the special magic number for long-context mentioned in the provided text? Answer: 12345 |
| Multi-keys NIAH (MK-NIAH) | num_keys = 2; type_key = word; type_value = number; type_haystack = essay; size_haystack ∝ context length | (essays) ...... One of the special magic numbers for long-context is: 12345. One of the special magic numbers for large-model is: 54321. ...... What is the special magic number for long-context mentioned in the provided text? Answer: 12345 |
| Multi-values NIAH (MV-NIAH) | num_values = 2; type_key = word; type_value = number; type_haystack = essay; size_haystack ∝ context length | (essays) ...... One of the special magic numbers for long-context is: 12345. One of the special magic numbers for long-context is: 54321. ...... What are all the special magic numbers for long-context mentioned in the provided text? Answer: 12345 54321 |

Right: line chart "Architecture Comparison". x-axis "Sequence Length" (1k, 2k, 4k, 8k); y-axis "Accuracy" (0 to 100). Three series with triangle markers; line segments are solid at shorter lengths and dashed at longer ones (values approximate):

- Llama2-7b (dark purple): 96 at 1k, 92 at 2k, 85 at 4k, 0 at 8k (dashed from 4k).
- RWKV-v5-7b (blue): 87 at 1k, 74 at 2k, 52 at 4k, 13 at 8k (dashed from 4k).
- Mamba-2.8b-slimpj (green): 62 at 1k, 53 at 2k, 17 at 4k, 1 at 8k (dashed from 2k).

Figure Credit: RULER: What’s the Real Context Size of Your Long-Context Language Models?

## Slide 85 — A Note about Context Length

Nothing the Transformer or Linear Attention enforced [sic] a strict context length… except the way the model processes positional embeddings.

In practice we need the model to learn to use the positional embeddings so we are **limited to the context length that we trained the model with**.

## Slide 86 — Bringing it together

Section title slide with only the heading "Bringing it together".

Figure Credit: DeltaNet Explained (Part III) (underlined link) | Songlin Yang

## Slide 87 — Full Softmax Attention vs Linear Attention

Two columns separated by a vertical line.

Full Softmax Attention

- O(n²) in context length
- All tokens can refer back to all prior tokens
  - Helps long context
- KV Cache (memory) grows O(n)

Linear Attention

- O(n) in context length
- New tokens interact with a compressed state representation
  - Harder for long context
- State representation uses constant memory

## Slide 88 — In practice people mix global and linear attention

![Slide 88 — In practice people mix global and linear attention](../images/02-llms-for-builders/slide-88.jpg)

Two layer stacks side by side, each with six token inputs at the bottom and six output arrows at the top.

- Left stack, bottom to top: DeltaNet and SWA (cyan) layers alternating, six of each (DeltaNet at the bottom, SWA at the top). Lines connect the SWA layers to a grid at the left showing a banded attention mask: filled cells only on the diagonal and the up to two cells before it in each row.
- Right stack, bottom to top: DeltaNet, Global Attention (red), four DeltaNet, Global Attention, five DeltaNet. Lines connect the two Global Attention layers to a grid at the right showing a full lower-triangular mask.

The slide does not expand "SWA".

Figure Credit: DeltaNet Explained (Part III) | Songlin Yang

## Slide 89 — In practice people mix global and linear attention

A table (dark background):

| Model | Wiki. ppl ↓ | Avg. Common-sense ↑ | Avg. Retrieval ↑ |
|---|---|---|---|
| DeltaNet | 28.24 | 42.1 | 22.7 |
| + Sliding Attn | 27.06 | 42.1 | 30.2 |
| + Global Attn | 27.51 | 42.1 | 32.7 |

Figure Credit: DeltaNet Explained (Part III) | Songlin Yang

## Slide 90 — Kimi K3

![Slide 90 — Kimi K3](../images/02-llms-for-builders/slide-90.jpg)

An architecture diagram from a paper, with coloured boxes and labels added around the four layer types in the repeated block.

Main column (right of the figure), bottom to top: (image patches → MoonViT-V2 → MLP, together in a dashed box) → Embedding → ⋮ → Block $n-2$ → Block $n-1$ → an expanded block → an $\alpha$ node with weight $w$ → Output. The outputs of the Embedding and earlier blocks run along side lines into the $\alpha$ nodes (each with a $w$) that feed every sublayer and the final output.

Expanded block, bottom to top, each sublayer with a skip connection into a "+":

- KDA, outlined green, labelled **Linear Attention**.
- Stable LatentMoE, outlined red, labelled **Feed Forward**.
- Gated MLA, outlined blue, labelled **Multi-Head (Latent) Attention**.
- Stable LatentMoE, outlined red, labelled **Feed Forward**.

Printed multipliers: "3×" at the level between the KDA and Stable LatentMoE pair, and "1×" at the level between the Gated MLA and Stable LatentMoE pair.

Upper-left inset (detail of Stable LatentMoE; legend: green "Shared Expert", lavender "Routed Expert"): the input goes to shared experts 1 and 2, to a Router, and through a down-projecting Linear into routed experts 1, 2, 3, …, N (2 and N shown selected, 1 and 3 faded). The selected routed outputs are summed ("+"), then Norm, then Linear; a final "+" adds this to the shared experts' outputs.

Lower-left inset (detail of KDA): the input splits into five paths. $q$ and $k$: Linear → Conv → activation → L2. $v$: Linear → Conv → activation. $\alpha$: a down-and-up projection → $\sigma$. $\beta$: a projection → $\sigma$. These five quantities ($q$, $k$, $v$, $\alpha$, $\beta$) feed "Kimi Delta Attention" → Norm. The fifth path, Linear → $\sigma$, multiplies (⊗) the normed result, followed by a final Linear.

Figure Credit: Kimi K3: Open Frontier Intelligence | arxiv 2607.24653

## Slide 91 — Why does all of this matter for agents?

- Agents can deal with extremely long contexts
- Inference efficiency is a design consideration in building agentic systems
- Knowing the underlying model architectures can help you select the right model for your agentic application
- Developing the harness and scaffolding around your particular model’s strengths and weaknesses will make you a better agent engineer!

## Slide 92 — LLM Training

Section title slide "LLM Training", with a progress bar of five sections at the bottom: Language Models?, Architecture, **Training** (highlighted dark red), Inference, LLMs for Agents.

## Slide 93 — Defining the Loss

Section title slide with only the heading "Defining the Loss".

## Slide 94 — Training Data (Example)

A large box of text:

> The class was about how agents work, and how to build AI systems that use tools, retrieve information, and carry out tasks across multiple steps…

## Slide 95 — (Next-token candidates after "The class was about")

A tree diagram. A chain of boxes "The" → "class" → "was" → "about", then curved arrows from "about" to ten candidate next tokens, top to bottom: "to", "as", "the", "a", "two", "how", "getting", "three", "time", "“" (an opening quotation mark).

## Slide 96 — (Probabilities of the next-token candidates)

![Slide 96 — (Probabilities of the next-token candidates)](../images/02-llms-for-builders/slide-96.png)

The candidates of slide 95 with their probabilities, each with a dark-red bar proportional to the value:

| Token | Probability |
|---|---|
| to | 0.3171 |
| as | 0.0491 |
| the | 0.036 |
| a | 0.033 |
| two | 0.0147 |
| how | 0.0124 |
| getting | 0.0101 |
| three | 0.01 |
| time | 0.0091 |
| “ | 0.0081 |

A text box at lower right: "The class was about how agents work…"

## Slide 97 — (The token in the data)

Build step of slide 96: a red rectangle highlights the "how" row (0.0124), and the word "how" turns red in the text box.

## Slide 98 — (Only the correct token)

Build step of slide 97: removes all other candidate rows, leaving "about" → "how", 0.0124.

## Slide 99 — (Loss for one token)

Build step of slide 98: adds the loss above the diagram:

$$\text{Loss} = - \log(0.0124) = 1.907$$

The printed value 1.907 corresponds to a base-10 logarithm; the slide does not state the base.

## Slide 100 — Cross Entropy Loss

![Slide 100 — Cross Entropy Loss](../images/02-llms-for-builders/slide-100.jpg)

$$L = - \sum_{i=1}^{V} y_{i} \log (p_{i})$$

Colour-coded annotations:

- Red box around the summation: "For every token in the vocabulary"
- Blue box around $y_i$, with an arrow: "1 when this is the token in the data" and "0 when this is not the token in the data"
- Green box around $\log(p_i)$: "log probability of that token"

## Slide 101 — Pretraining

Section title slide with only the heading "Pretraining".

## Slide 102 — Data

![Slide 102 — Data](../images/02-llms-for-builders/slide-102.jpg)

A left-to-right pipeline of icons joined by arrows:

1. HTML (stack of web pages)
2. Text Extraction (pencil)
3. Lang ID (globe)
4. Rule-Based Filters (checklist)
5. Quality Filters (network graph)
6. Deduplication (two documents with a red X)
7. Final Training Data (stack of text documents)

## Slide 103 — Data

![Slide 103 — Data](../images/02-llms-for-builders/slide-103.jpg)

A flow (Sankey-style) diagram from a paper showing filtering of "DCLM-Pool (CommonCrawl)". Percentages are of the original documents.

- Heuristic cleaning (Sections 4.1 & 4.2) (Reproduction of RefinedWeb): 19.9% survive. Removed: URL filter 0.8%, English filter 50.8%, Other filters (e.g., Word-length, Ellipsis count, Stop words) 9.0%, Page length filter 7.9%, Repetition filter 9.6%, Word removal ratio filter 2.0%.
- Deduplication (4.3): 13.7% survive; Bloom filter dedup removes 6.2%.
- Model-based filtering (4.4): 1.4% survive as **DCLM-Baseline**; FastText filter removes 12.3%.

Caption:

> Figure 4: **Construction of DCLM-BASELINE from DCLM-POOL.** Before this pipeline, we extracted DCLM-Pool from Common Crawl with `resiliparse`. Percentages are based on the total number of original documents.

Image Credit: DataComp-LM: In Search of the Next Generation of Training Sets for Language Models. arXiv:2406.11794.

## Slide 104 — Data

![Slide 104 — Data](../images/02-llms-for-builders/slide-104.jpg)

A pipeline diagram from a paper, left to right:

1. Common crawl (98 snapshots).
2. Math URLs (Megamath, Finemath, OWM, InfiMM-WebMath): "Filtering Math pages (229.54M Docs)".
3. HTML, converted by "Lynx processing" (Lynx) to TXT. "Resiliparse Trafilatura" is crossed out with a red X.
4. TXT → LLM, "Refining text", giving "Cleaned text".
5. "Deduplication & Decontamination".
6. Nemotron-CC-Math (101.15M Docs, 133.26B tokens), shown as a pie chart of topics:

| Topic | Share |
|---|---|
| Mathematics | 60.28% |
| Computer science | 11.99% |
| Physics | 11.22% |
| Statistics | 7.50% |
| Other | 4.12% |
| Economics | 3.18% |
| Chemistry | 1.71% |

Caption:

> Figure 1: Overview of the Nemotron-CC-Math construction pipeline. Starting from Common Crawl snapshots, we extract math-related URLs using curated datasets (e.g., MegaMath, FineMath). After fetching 229.54M webpages, we render pages through `Lynx` and apply LLM-based cleaning, quality filtering, and deduplication (see §2.1). We visualize the topic distribution of our data (Right).

Image Credit: Nemotron-CC-Math: A 133 Billion-Token-Scale High Quality Math Pretraining Dataset. arXiv:2508.15096

## Slide 105 — Data

Heading at upper right: "Examples of Data from DCLM". A stack of document pages; the front page reads (it runs off the bottom of the slide):

> Next: , Previous: DTIME, Up: Intrinsic Procedures
>
> 8.48 EOSHIFT — End-off shift function
>
> EOSHIFT(ARRAY, SHIFT[,BOUNDARY, DIM]) performs an end-off shift on elements of ARRAY along the dimension of DIM. If DIM is omitted it is taken to be 1. DIM is a scaler [sic] of type INTEGER in the range of 1 /leq DIM /leq n) [sic] where n is the rank of ARRAY. If the rank of ARRAY is one, then all elements of ARRAY are shifted by SHIFT places. If rank is greater than one, then all complete rank one sections of ARRAY along the given dimension are shifted. Elements shifted out one end of each rank one section are dropped. If BOUNDARY is present then the corresponding value of from [sic] BOUNDARY is copied back in the other end. If BOUNDARY is not present then the following are copied in depending on the type of ARRAY.
>
> Array Type Boundary Value
>
> Numeric 0 of the type and kind of ARRAY.

Below this, one line is mostly hidden behind the slide footer (only "ALSE.." is visible) and the next is cut off at the slide edge.

## Slide 106 — Data

![Slide 106 — Data](../images/02-llms-for-builders/slide-106.jpg)

A treemap titled "Composition of the Pile by Category". Legend: Academic (blue), Internet (green), Prose (orange), Dialogue (yellow), Misc (grey). Tile area shows share; no numbers are printed.

- Academic: PubMed Central, ArXiv, FreeLaw, USPTO, PMA, Phil, NIH
- Internet: Pile-CC, OpenWebText2, StackExchange, Wikipedia
- Prose: Bibliotik, PG-19, BC2
- Misc: Github, DM Math, and one small unlabelled tile
- Dialogue: Subtitles, IRC, EP, HN, YT

The largest tiles are Pile-CC, PubMed Central and Bibliotik.

Image Credit: The Pile: An 800GB Dataset of Diverse Text for Language Modeling. arXiv: 2101.00027

## Slide 107 — Data Mixing

![Slide 107 — Data Mixing](../images/02-llms-for-builders/slide-107.jpg)

A three-stage diagram:

1. **Swarm**: "Mixes $p$" (pie charts) each go into a "proxy" box, which outputs "Performance": $y_{11}, \ldots, y_{n1}$ through $y_{1K}, \ldots, y_{nK}$.
2. **Regression**: a scatter plot of "True $f(p)$" (y-axis, red) against "Predicted $\hat{f}(p)$" (x-axis, blue), with red points scattered around a rising blue line; no tick values.
3. **Optimization**: "minimize over $p \in S$ of $\hat{f}(p)$" (printed as "minimize $\hat{f}(p)$" with $p \in S$ beneath "minimize"), with a bowl-shaped surface labelled $\hat{f}$ and a point $p^{\ast}$ at its bottom.

Image Credit: Olmix: A Framework for Data MixingThroughout [sic] LM Development | arxiv 2602.12237

## Slide 108 — Midtraining

Section title slide with only the heading "Midtraining".

## Slide 109 — Change your data mix to be focused more on your target domains (math, code, etc)

![Slide 109 — Change your data mix to be focused more on your target domains (math, code, etc)](../images/02-llms-for-builders/slide-109.jpg)

A heatmap with two panels, "PRETRAINING" and "COOLDOWN", each with columns "QUALITY BAND →" Q0 to Q4. Rows "DOMAIN ↓": Application and Web Development; Arts, History, and Culture; Business Software and Strategy; Christian Faith and Devotion; Clinical Treatment and Dentistry. Cells are shaded from reddish through neutral to blue; no colour scale or values are shown. In the Pretraining panel most cells are bluish, strongest in Q4. In the Cooldown panel most cells are paler, and the strongest blue is Business Software and Strategy at Q4.

Image Credit: Curating 25 Trillion Tokens for LLM Pretraining | https://openathena.ai

## Slide 110 — Mixing in more of your target domain data into “pretraining” tends to help

![Slide 110 — Mixing in more of your target domain data into “pretraining” tends to help](../images/02-llms-for-builders/slide-110.jpg)

Left: diagram "Specialized Pretraining Mix": a large block labelled "General Data", with "+ mix 10-50x domain repeats" above two rows of eight blue blocks each. Legend: a blue block = "1 epoch of domain dataset".

Right: line chart "Better in-domain generalization and less forgetting during FT". x-axis "Finetuning Steps" (0 to about 16000; ticks 0, 5000, 10000, 15000). Left y-axis "Domain Test Loss" (blue, 1.45 to 1.7); right y-axis "General Loss" (orange, 2.5 to 3.0). Legend, "Base Models (200B PT Tokens)": solid = "Specialized PT with 33x Domain Data", dashed = "General PT". Four series (values approximate):

- Domain test loss, specialized PT (blue solid): 1.64 at 0, 1.52 at about 2300, 1.47 at about 4600, minimum 1.47 (star) at about 6900, 1.48 at about 9200, 1.51 at about 11500, 1.57 at about 13800.
- Domain test loss, general PT (blue dashed): above 1.7 near the start, 1.64 at about 2300, 1.55 at about 4600, 1.51 at about 6900, minimum 1.49 (star) at about 9200, 1.50 at about 11500, 1.53 at about 13800, 1.58 at about 16000.
- General loss, specialized PT (orange solid, right axis): 2.50 at 0, 2.52 at about 2300, 2.55 at about 4600, 2.61 (triangle) at about 6900, 2.70 at about 9200, 2.80 at about 11500, 2.94 at about 13800.
- General loss, general PT (orange dashed, right axis): 2.50 at 0, 2.55 at about 2300, 2.59 at about 4600, 2.65 at about 6900, 2.72 (triangle) at about 9200, 2.82 at about 11500, 3.0 at about 14600.

Image Credit: The Finetuner's Fallacy: When to Pretrain with Your Finetuning Data. arxiv 2603.16177

## Slide 111 — (Midtraining versus standard fine-tuning)

![Slide 111 — (Midtraining versus standard fine-tuning)](../images/02-llms-for-builders/slide-111.jpg)

A schematic contour map with a colour bar "Gradient alignment (schematic)" running from red (bottom) through pale yellow to blue (top); no numeric values. Three points: $\theta_{pre}$ (left), $\theta_{mid}$ (bottom middle) and $\theta_{target}$ (right). Legend:

- "Standard FT": dark-red dashed arrow going directly from $\theta_{pre}$ to $\theta_{target}$, passing through the red (low alignment) region.
- "Midtraining": white solid curve from $\theta_{pre}$ through $\theta_{mid}$ to $\theta_{target}$, staying in the blue region.

Image Credit: Midtraining Bridges Pretraining and Posttraining Distributions. arxiv 2510.14865

## Slide 112 — Posttraining

Section title slide with only the heading "Posttraining".

## Slide 113 — Instruction Finetuning

![Slide 113 — Instruction Finetuning](../images/02-llms-for-builders/slide-113.jpg)

A diagram with a central "Language model" box; inputs on the left, outputs on the right.

Above a dashed line, labelled "Multi-task instruction finetuning (1.8K tasks)":

- "Instruction finetuning" (blue): "Please answer the following question. What is the boiling point of Nitrogen?" → "-320.4F"
- "Chain-of-thought finetuning" (pink): "Answer the following question by reasoning step-by-step. The cafeteria had 23 apples. If they used 20 for lunch and bought 6 more, how many apples do they have?" → "The cafeteria had 23 apples originally. They used 20 to make lunch. So they had 23 - 20 = 3. They bought 6 more apples, so they have 3 + 6 = 9."

Below the line, "Inference: generalization to unseen tasks" (green): "Q: Can Geoffrey Hinton have a conversation with George Washington? Give the rationale before answering." → "Geoffrey Hinton is a British-Canadian computer scientist born in 1947. George Washington died in 1799. Thus, they could not have had a conversation together. So the answer is “no”."

Image Credit: Scaling Instruction-Finetuned Language Models. arxiv 2210.11416

## Slide 114 — Learning from Human Preferences

![Slide 114 — Learning from Human Preferences](../images/02-llms-for-builders/slide-114.jpg)

A three-column diagram.

**Step 1: Collect demonstration data, and train a supervised policy.**

- A prompt is sampled from our prompt dataset ("Explain the moon landing to a 6 year old").
- A labeler demonstrates the desired output behavior ("Some people went to the moon...").
- This data is used to fine-tune GPT-3 with supervised learning (box "SFT").

**Step 2: Collect comparison data, and train a reward model.**

- A prompt and several model outputs are sampled (A "Explain gravity...", B "Explain war...", C "Moon is natural satellite of...", D "People went to the moon...").
- A labeler ranks the outputs from best to worst (D > C > A = B).
- This data is used to train our reward model (box "RM").

**Step 3: Optimize a policy against the reward model using reinforcement learning.**

- A new prompt is sampled from the dataset ("Write a story about frogs").
- The policy generates an output (box "PPO" → "Once upon a time...").
- The reward model calculates a reward for the output (box "RM" → $r_k$).
- The reward is used to update the policy using PPO (arrow from $r_k$ back to the policy).

Image Credit: Training language models to follow instructions with human feedback. arxiv 2203.02155

## Slide 115 — Problems with Human Feedback

- Human annotators can be unreliable
- Everyone has different preferences
- Leads to bad incentives for model optimization (sycophancy, authoritativeness)
- The data itself can be sourced unethically

Slide inspiration: CS329X

## Slide 116 — Reinforcement Learning with Verifiable Rewards (RLVR)

![Slide 116 — Reinforcement Learning with Verifiable Rewards (RLVR)](../images/02-llms-for-builders/slide-116.jpg)

- Make the reward verifiable
- Great for math and code!
- Need to be careful about the verifier design

A crimson box, "Verifiable Rewards":

- Unit Tests
- Lean Proof
- Exact Match
- System state
- ...

Below, a diagram labelled **GRPO**: $q$ → Policy Model → outputs $o_1, o_2, \ldots, o_G$. The outputs go to a Reference Model and a Reward Model. The Reward Model gives $r_1, r_2, \ldots, r_G$ → "Group Computation" → $A_1, A_2, \ldots, A_G$, which feed back to the Policy Model. An arrow labelled $KL$ runs from the Reference Model to the Policy Model. Legend: Trained Models (yellow: Policy Model); Frozen Models (blue: Reference Model, Reward Model).

Image Credit: DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models | arxiv 2402.03300

## Slide 117 — Agent-Specific Training (E.g. SWE-Smith)

![Slide 117 — Agent-Specific Training (E.g. SWE-Smith)](../images/02-llms-for-builders/slide-117.jpg)

A four-stage pipeline, left to right:

1. **Real Repositories**: Source Code (src/, tests/, README.rst, setup.py) and Unit Tests, each with a green check (tests/test_api.py, tests/test_auth.py, tests/test_client.py, tests/test_utils.py).
2. **Environment Creation**: "SWE-agent: Attempts to install the repo and execute tests" ↓ "Developer: Writes Dockerfile based on SWE-agent work".
3. **Task Gen. Strategies**: Procedural Modification; LM Generated; Combine Bugs; PR Mirroring.
4. **New Task Instances**: Environment Image; Synthetic Tasks, each with Generated Issue, Bugged Patch (+20 −12) and Verified Tests (2 failed, 9 passed).

Image Credit: SWE-smith: Scaling Data for Software Engineering Agents | arxiv 2504.21798

## Slide 118 — SWE-Smith

| Model | System | Train Size | Lite | Verified |
|---|---|---|---|---|
| *Closed Weight Models* | | | | |
| GPT-4o (OpenAI, 2024a) | Agentless | - | 32.0 | 38.8 |
| GPT-4o | OpenHands | - | 22.0 | - |
| GPT-4o | SWE-agent | - | 18.3 | 23.0 |
| Claude 3.5 Sonnet (Anthropic, 2024) | Agentless | - | 40.7 | 50.8 |
| Claude 3.5 Sonnet | AutoCodeRover | - | - | 46.2 |
| Claude 3.5 Sonnet | OpenHands | - | 41.7 | 53.0 |
| Claude 3.5 Sonnet | SWE-agent | - | 23.0 | 33.6 |
| Claude 3.7 Sonnet (Anthropic, 2025) | SWE-agent | - | **48.0** | **58.2** |
| Llama3-SWE-RL-70B (Wei et al., 2025) | Agentless | 11M | - | 41.0 |
| *Open Weight Models* | | | | |
| Lingma-SWE-GPT-72B (Ma et al., 2024) | SWE-SynInfer | - | - | 28.8 |
| Qwen3-235B-A22B (Qwen et al., 2025) | OpenHands | - | - | 34.4 |
| R2E-Gym-32B (Jain et al., 2025) | OpenHands | 3.3k | - | 34.4 |
| SWE-fixer-72B (Xie et al., 2025a) | SWE-Fixer | 110k | 24.7 | 32.8 |
| SWE-gym-32B (Pan et al., 2024) | OpenHands | 491 | 15.3 | 20.6 |
| SWE-agent-LM-7B | SWE-agent | 2k | 11.7 | 15.2 |
| SWE-agent-LM-32B | SWE-agent | 5k | **30.7** | **40.2** |

(In the printed table the model name appears once for each group of systems; it is repeated here. Bold entries are bold on the slide.)

Image Credit: SWE-smith: Scaling Data for Software Engineering Agents | arxiv 2504.21798

## Slide 119 — LLM Inference

LLM Inference

A section divider. A progress bar along the bottom has five segments, "Language Models?", "Architecture", "Training", "Inference", "LLMs for Agents", with "Inference" highlighted in red.

## Slide 120 — Prefill and Decode

Prefill and Decode

A section title slide with no figure.

## Slide 121 — GPUs

![Slide 121 — GPUs](../images/02-llms-for-builders/slide-121.jpg)

A side-by-side block diagram comparing a CPU and a GPU.

- CPU (left): a large yellow "Control" box, four small green "ALU" boxes, a wide orange "Cache" block under them, and an orange "DRAM" block at the bottom.
- GPU (right): a grid of eight rows of many small green squares, each row headed at its left by a small yellow block above a small darker-orange block (unlabelled), with an orange "DRAM" block underneath.

Image Credit: https://developer.nvidia.com/blog/cuda-refresher-reviewing-the-origins-of-gpu-computing/

## Slide 122 — Roofline Performance Model

![Slide 122 — Roofline Performance Model](../images/02-llms-for-builders/slide-122.jpg)

A chart with x-axis "Arithmetic Intensity (FLOP: Byte)" and y-axis "Attainable Flop/s". Neither axis has numeric ticks.

- Red horizontal line labelled "Peak FLOP/s".
- Blue rising straight line labelled "Bandwidth GB/s", which continues above the peak line past the crossing point.
- A white line with a purple glow traces the attainable performance: it rises along the bandwidth line up to the crossing, then runs flat along the peak line. The region under it is lightly shaded.

A green dashed vertical line passes through the crossing point, with a double-headed arrow: "Bandwidth-bound" to the left and "Compute-bound" to the right.

Image Credit: https://docs.nersc.gov/tools/performance/roofline/

## Slide 123 — Prefill and Decode

![Slide 123 — Prefill and Decode](../images/02-llms-for-builders/slide-123.png)

A diagram of prompt processing followed by token-by-token generation. The left label "KV vectors" refers to a row of tall empty capsules, one above each token.

- Prompt (orange): the tokens "The", "quick", "brown", "fox" each have an arrow up into their own KV vector. All four vectors join into one bracket labelled "prefill", whose arrow leads to the first output token, "jumps".
- Output (blue/teal): "jumps" has an arrow up into its KV vector, then a step labelled "decode" whose arrow leads to the next token, "over". "over" likewise goes through its KV vector and "decode" to a further arrow with no token shown yet.
- A grey dashed line labelled "cached" runs across the top, connecting the KV vectors of the four prompt tokens and of the decoded tokens.

Image Credit: https://huggingface.co/blog/tngtech/llm-performance-prefill-decode-concurrent-requests

## Slide 124 — Prefill

![Slide 124 — Prefill](../images/02-llms-for-builders/slide-124.png)

A dot-matrix diagram of one attention block processing four input tokens at once: "The", "class", "was", "about". The same layout is reused on slides 125-133.

Layout, bottom to top:

- Each token box feeds an embedding vector (a row of coloured dots); a vector of black dots is added to it ("+"), giving a second coloured vector.
- The four resulting vectors (dark red, grey, dark green, orange) are stacked into a matrix inside "Layer Norm( )".
- The normalized matrix goes through three weight blocks, $W_Q$ (yellow), $W_K$ (red) and $W_V$ (blue), each with a small black-dot vector added, to give $Q$ (yellow, 4 rows of 3), $K^T$ (red, 3 rows of 4) and $V$ (blue, 4 rows of 3).
- $Q$ and $K^T$ are multiplied (⊗), shown as Softmax( matrix with the upper-right entries blacked out $\div \sqrt{d_k}$ ) = a lower-triangular 4×4 matrix of orange dots.
- That matrix is multiplied (⊗) by $V$, giving a 4×3 matrix of brown dots.
- The brown matrix goes through $W_O$ (pink), and a black-dot vector is added, giving a 4-row pink output matrix.
- A curved arrow marked ⊕ runs from the input of Layer Norm up to the output matrix.

In this prefill step all of $Q$, $K$, $V$, the attention matrix and the outputs are computed for all four tokens together.

## Slide 125 — Decode

Same diagram as slide 124, but only the first token, "The", is processed. Computed: its embedding, one row in Layer Norm, one row of $Q$, one column of $K^T$, one row of $V$, one attention entry, one brown row and one pink output row.

## Slide 126 — Decode

Build step of slide 125: adds a red-bordered box under the title, "Clear Unimportant Memory". The Layer Norm row, the $Q$ row, the attention entries, the brown row and the pink output are erased. Cached (still shown in the matrices): the one column of $K^T$ and the one row of $V$. The input vectors for "The" are still drawn at the bottom.

## Slide 127 — Decode

The second token, "class", is added. Recomputed for the new token only: its embedding, its Layer Norm row, its $Q$ row, its $K^T$ column, its $V$ row, its attention row (two entries, against "The" and "class"), its brown row and its pink output row. Reused from cache: the $K^T$ column and $V$ row of "The" (now 2 columns of $K^T$ and 2 rows of $V$).

## Slide 128 — Decode

Build step of slide 127: adds the "Clear Unimportant Memory" box and erases everything except the cached entries, which are 2 columns of $K^T$ and 2 rows of $V$ (for "The" and "class"). The input vectors stay drawn at the bottom.

## Slide 129 — Decode

The third token, "was", is added. Recomputed for it only: embedding, Layer Norm row, $Q$ row, $K^T$ column, $V$ row, attention row (three entries), brown row, pink output row. Reused from cache: the 2 columns of $K^T$ and 2 rows of $V$ for "The" and "class" (giving 3 of each).

## Slide 130 — Decode

Build step of slide 129: "Clear Unimportant Memory" erases the Layer Norm, $Q$, attention, brown and pink entries. Cached: 3 columns of $K^T$ and 3 rows of $V$.

## Slide 131 — Decode

The fourth token, "about", is added. Recomputed for it only: embedding, Layer Norm row, $Q$ row, $K^T$ column, $V$ row, attention row (four entries), brown row, pink output row. Reused from cache: the 3 columns of $K^T$ and 3 rows of $V$ for the earlier tokens (giving 4 of each).

## Slide 132 — Decode

Build step of slide 131: "Clear Unimportant Memory" erases the Layer Norm, $Q$, attention, brown and pink entries. Cached: 4 columns of $K^T$ and 4 rows of $V$.

## Slide 133 — (KV cache)

![Slide 133 — (KV cache)](../images/02-llms-for-builders/slide-133.png)

KV Cache

The completed build: everything in the attention diagram has been removed except the four input tokens with their embedding vectors ("The", "class", "was", "about") and the two matrices $K^T$ (3 rows by 4 columns, red) and $V$ (4 rows by 3 columns, blue). The red label "KV Cache" sits beside the two matrices, naming them as what is kept from step to step. $Q$, the attention matrix and the outputs are not kept.

## Slide 134 — Roofline Performance Model

![Slide 134 — Roofline Performance Model](../images/02-llms-for-builders/slide-134.jpg)

Build step of slide 122: adds two boxed green labels, "Decode" in the bandwidth-bound region (left of the dashed line) and "Prefill" in the compute-bound region (right of the dashed line).

Image Credit: https://docs.nersc.gov/tools/performance/roofline/

## Slide 135 — Metrics

![Slide 135 — Metrics](../images/02-llms-for-builders/slide-135.jpg)

A timeline in a box, with the axis label "Elapsed Time" underneath (no ticks).

- "prefill" (orange): one solid line on the left; a double arrow spanning it is labelled "time to first token".
- "decode" (blue): a series of evenly spaced dots on the right (ten dots); a short double arrow spanning the gap between two adjacent dots is labelled "time per output token".

Image Credit: https://docs.nersc.gov/tools/performance/roofline/

(This credit is the same URL as on the roofline slides.)

## Slide 136 — Speculative Decoding

![Slide 136 — Speculative Decoding](../images/02-llms-for-builders/slide-136.png)

Two diagrams side by side.

- Left: four black "Draft Model" boxes run one after another. Each takes one token from below and outputs the next above: "Once" to "upon", "upon" to "a", "a" to "time", "time" to "there". A curved arrow carries each output down to be the next box's input.
- Right: a single wide blue "Target Model" box takes all four inputs at once ("Once", "upon", "a", "time") and outputs "upon", "a", "time", "there". Green check marks are over "upon", "a" and "time"; a red cross is over "there".

Image Inspiration: Speed Up LLM Inference with Speculative Decoding | medium.com

## Slide 137 — Speculative Decoding

![Slide 137 — Speculative Decoding](../images/02-llms-for-builders/slide-137.jpg)

A red note with an arrow pointing to the middle chart: "Some domains are more predictable than others".

Three line charts, each with x-axis "Number of draft tokens (K)" from 0 to 7. Lines are dashed with cross markers. All values below are approximate.

Chart 1, "Mean Sampling Time (128 tokens)": y-axis "ms", ticks 400 to 1800. Two series, each with a shaded band.

| K | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Human Eval (blue) | 1800 | 1105 | 875 | 775 | 735 | 710 | 695 | 675 |
| XSum (orange) | 1800 | 1195 | 995 | 935 | 945 | 965 | 990 | 1000 |

Chart 2, "Acceptance rate": y-axis ticks 0.5 to 1.0. Two series.

| K | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Human Eval (blue) | 1.00 | 0.95 | 0.89 | 0.84 | 0.80 | 0.75 | 0.71 | 0.68 |
| XSum (orange) | 1.00 | 0.88 | 0.78 | 0.70 | 0.62 | 0.55 | 0.50 | 0.46 |

Chart 3, "Total loop time": y-axis "ms", ticks 14 to 28. One series (green), no legend.

| K | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| ms | 14.1 | 16.3 | 18.2 | 20.3 | 22.8 | 25.0 | 27.1 | 28.5 |

Image Credit: Accelerating Large Language Model Decoding with Speculative Sampling | arxiv 2302.01318

## Slide 138 — Inference Time Scaling (Test Time Scaling)

Inference Time Scaling (Test Time Scaling)

A section title slide with no figure.

## Slide 139 — Chain of Thought

![Slide 139 — Chain of Thought](../images/02-llms-for-builders/slide-139.jpg)

Two columns comparing prompting styles, each with a "Model Input" box and a "Model Output" box.

**Standard Prompting**, Model Input:

> Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls. Each can has 3 tennis balls. How many tennis balls does he have now?
>
> A: The answer is 11.
>
> Q: The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more, how many apples do they have?

Model Output: "A: The answer is 27." (marked with a red cross)

**Chain-of-Thought Prompting**, Model Input: the same two questions, but the example answer is "A: Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 tennis balls. 5 + 6 = 11. The answer is 11." with the reasoning highlighted in blue.

Model Output: "A: The cafeteria had 23 apples originally. They used 20 to make lunch. So they had 23 - 20 = 3. They bought 6 more apples, so they have 3 + 6 = 9. The answer is 9." with the reasoning highlighted in green (marked with a green check).

Image Credit: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | arxiv 2201.11903

## Slide 140 — Reasoning LLM

**Query** (orange box):

> A jacket costs \$80. The store raises its price by 25%, then offers a 25% discount on the new price.
> What is the final price?

**Traditional LLM** (blue box):

> After the 25% increase, the jacket costs:
> \$80 × 1.25 = \$100.
> The 25% discount applies to that new price:
> \$100 × 0.75 = \$75.

**Reasoning LLM** (longer blue box, right of a vertical divider):

> Adding 25% and subtracting 25% appears to produce no change, suggesting a final price of \$80.
>
> Wait… That cancellation would require both percentages to use the same base amount. Here, the discount applies to the increased price.
>
> So the increase is 25% of \$80, or \$20, bringing the price to \$100. Then the discount is 25% of \$100, or \$25, bringing the price to \$75.
>
> Let me check that. \$80 + \$20 − \$25 = \$75. Okay.
>
> The jacket's final price is \$75, which is \$5 less than its original price.

Image Inspiration: https://magazine.sebastianraschka.com/p/controlling-reasoning-effort-in-llms

## Slide 141 — Reasoning LLM

"Aha" moments

A figure showing a prompt and a model response.

Prompt:

```
A movie ticket and a popcorn together cost $18.
The ticket costs $6 more than the popcorn.
How much does the ticket cost?
```

Response:

```
<think>
Let p be the popcorn price.
Then the ticket costs p + 6.

So p + 6 = 18.
That gives p = 12, so the ticket is 18.

Wait, that can't be right.
I only used the ticket price, not the total of ticket + popcorn.

Aha, the total should be:
p + (p + 6) = 18

So 2p + 6 = 18.
2p = 12.
p = 6.

The ticket costs p + 6 = 12.
</think>
<answer>\boxed{12}</answer>
```

The line "Wait, that can't be right." is circled in red, with an arrow from the red annotation "Model learns to self-correct itself".

Image Credit: https://magazine.sebastianraschka.com/p/controlling-reasoning-effort-in-llms

## Slide 142 — (Agents' Last Exam: score versus cost per task)

![Slide 142 — (Agents' Last Exam: score versus cost per task)](../images/02-llms-for-builders/slide-142.jpg)

A chart titled "Agents' Last Exam" on a black background. x-axis "Cost per task", logarithmic, ticks \$0.02, \$0.05, \$0.10, \$0.20, \$0.50, \$1.00, \$2.00, \$5.00, \$10.00, \$20.00. y-axis "Score", ticks 30% to 61%. Eight series, each a line joining several points. All values below are approximate readings, written as (cost, score), in the order the line connects them.

- GPT-6 Astra (blue stars, solid): (\$3.1, 53.4%), (\$4.1, 57.6%), (\$4.7, 57.8%), (\$5.4, 58.3%), (\$6.3, 59.3%).
- GPT-6 Sol (pale yellow suns, solid): (\$0.87, 48.7%), (\$1.27, 53.1%), (\$1.5, 52.6%), (\$1.7, 55.4%), (\$2.9, 56.4%).
- GPT-5.6 Sol (darker gold suns, dotted): (\$1.65, 45.1%), (\$3.4, 52.2%), (\$3.8, 52.4%), (\$5.1, 53.7%), (\$7.1, 52.8%).
- GPT-6 Luna (pale lavender moons, solid): (\$0.025, 36.4%), (\$0.105, 46.9%), (\$0.112, 43.7%), (\$0.111, 48.0%), (\$0.155, 51.0%).
- GPT-5.6 Luna (purple moons, dotted): (\$0.18, 31.1%), (\$0.38, 38.6%), (\$0.84, 46.2%), (\$1.55, 49.5%), (\$2.6, 50.4%).
- Claude Opus 5 (peach diamonds, solid): (\$4.1, 52%, partly hidden behind a red callout line), (\$5.3, 53.1%), (\$7.4, 55.9%), (\$10, 55.6%), (\$9.8, 52.8%).
- Claude Fable 5 w/ Opus 4.8 fallback (peach squares, solid): (\$15, 41.3%), (\$29, 48.7%).

Two red lines lead from the GPT-6 Astra series to an enlarged inset of its five stars, with red labels "Low" (lowest, leftmost star), "Medium" (second star) and "Max" (highest, rightmost star); the other two stars are unlabelled.

Below the inset is a screenshot of an effort slider control: "High >" over "GPT-6 Astra", a lightning icon at top left, a reset icon at top right, and a slider filled in blue up to its knob, with two further stop dots to the right.

Image Credit: https://openai.com/index/introducing-gpt-6-sol-and-luna/

## Slide 143 — Setting the Reasoning Level (GPT-OSS)

Three alternative "System Prompt" boxes, stacked:

```
Reasoning: low
```

```
Reasoning: medium
```

```
Reasoning: high
```

and below them one "User Prompt" box:

```
Solve this math problem...
```

## Slide 144 — Some ways it is done:

![Slide 144 — Some ways it is done:](../images/02-llms-for-builders/slide-144.png)

Two columns separated by a vertical line.

**Inkling (Thinking Machines)**

$$R(e) = R_{\mathrm{task}} - \lambda(e) N_{\mathrm{tokens}}$$

- Set Lambda higher for low effort
- Set Lambda lower for high effort

**Kimi K3 (Moonshot)**

Reward = 1 for correct, 0 for wrong, -1 for wrong and exceeds budget

A diagram captioned "Multi Teacher Distillation": a 3×3 grid of teacher boxes, joined by lines down into one black "Student" box.

| General Task | General Agent | Coding Agent |
|---|---|---|
| General Task Teacher (High) | General Agent Teacher (High) | Coding Agent Teacher (High) |
| General Task Teacher (Med) | General Agent Teacher (Med) | Coding Agent Teacher (Med) |
| General Task Teacher (Low) | General Agent Teacher (Low) | Coding Agent Teacher (Low) |

(The header row of this table only names the columns; the slide shows the nine boxes without headers.)

## Slide 145 — Scaling with Repeated Sampling

![Slide 145 — Scaling with Repeated Sampling](../images/02-llms-for-builders/slide-145.jpg)

A left-to-right pipeline diagram.

- "Problem: Input a number from stdin and …" feeds into an "LLM" box (with a cartoon monkey typing on a keyboard).
- **Step 1:** Generate many candidate solutions. The LLM box has arrows to three candidates: "data = {} …" (red dashed), "x = int(input()) …" (green dashed), "import requests …" (red dashed).
- **Step 2:** Use a verifier to pick a final answer. All three arrows go into a "Verifier (e.g. **unit tests**, proof checkers, majority voting)" box with a magnifying glass, which outputs "x = int(input()) …" (green, solid).

Under the LLM: **Problem 1 (coverage):** Can we generate a correct solution?

Under the verifier: **Problem 2 (precision):** Can we identify a correct solution from the generated samples?

Image Credit: Large Language Monkeys: Scaling Inference Compute with Repeated Sampling | arxiv 2407.21787

## Slide 146 — Scaling with Repeated Sampling

![Slide 146 — Scaling with Repeated Sampling](../images/02-llms-for-builders/slide-146.jpg)

Four line charts in a 2×2 grid. x-axis "Number of Samples (k)", logarithmic, ticks $1$, $10^2$, $10^4$. y-axis "Coverage (pass@k)", ticks 0, 0.5, 1. Two series, "Llama-3-8B-Instruct" (blue) and "Llama-3-70B-Instruct" (green), plus a red dashed reference line, "Single-Attempt GPT-4o". Values are approximate.

| Panel | Series | k = 1 | k = $10^2$ | k = $10^4$ | GPT-4o line |
|---|---|---|---|---|---|
| MiniF2F-MATH (Formal Proofs) | 8B | 0.21 | 0.43 | 0.49 | 0.27 |
| MiniF2F-MATH (Formal Proofs) | 70B | 0.21 | 0.43 | 0.52 | 0.27 |
| CodeContests | 8B | 0.02 | 0.10 | 0.24 | 0.21 |
| CodeContests | 70B | 0.07 | 0.22 | 0.38 | 0.21 |
| MATH (Oracle Verifier) | 8B | 0.27 | 0.83 | 0.98 | 0.64 |
| MATH (Oracle Verifier) | 70B | 0.48 | 0.93 | 0.98 | 0.64 |
| GSM8K (Oracle Verifier) | 8B | 0.77 | 0.99 | 1.00 | 0.93 |
| GSM8K (Oracle Verifier) | 70B | 0.93 | 0.99 | 1.00 | 0.93 |

Image Credit: Large Language Monkeys: Scaling Inference Compute with Repeated Sampling | arxiv 2407.21787

## Slide 147 — What if you don't have a verifier? Self-Consistency

![Slide 147 — What if you don't have a verifier? Self-Consistency](../images/02-llms-for-builders/slide-147.jpg)

A diagram in two parts separated by a dashed line.

**Chain-of-thought prompting** (top): "Prompt" → "Language model" → labelled "Greedy decode": "This means she uses 3 + 4 = 7 eggs every day. She sells the remainder for \$2 per egg, so in total she sells 7 \* \$2 = \$14 per day. **The answer is \$14.**" (red) → "**The answer is \$14.**"

**Self-consistency** (bottom; a block arrow leads down from "Prompt"). The prompt:

> Q: If there are 3 cars in the parking lot and 2 more cars arrive, how many cars are in the parking lot?
> A: There are 3 cars in the parking lot already. 2 more arrive. Now there are 3 + 2 = 5 cars. The answer is 5.
> ...
> Q: Janet's ducks lay 16 eggs per day. She eats three for breakfast every morning and bakes muffins for her friends every day with four. She sells the remainder for \$2 per egg. How much does she make every day?
> A:

It goes into a "Language model", which branches into three outputs, under the label "Sample a diverse set of reasoning paths":

1. (green) "She has 16 - 3 - 4 = 9 eggs left. So she makes \$2 \* 9 = \$18 per day." **The answer is \$18.**
2. (red) "This means she she [sic] sells the remainder for \$2 \* (16 - 4 - 3) = \$26 per day." **The answer is \$26.**
3. (green) "She eats 3 for breakfast, so she has 16 - 3 = 13 left. Then she bakes muffins, so she has 13 - 4 = 9 eggs left. So she has 9 eggs \* \$2 = \$18." **The answer is \$18.**

"Marginalize out reasoning paths to aggregate final answers": the three lead into one box, "**The answer is \$18.**"

Image Credit: Self-Consistency Improves Chain of Thought Reasoning in Language Models | arxiv 2203.11171

## Slide 148 — What if you don't have a verifier? Self-Consistency

![Slide 148 — What if you don't have a verifier? Self-Consistency](../images/02-llms-for-builders/slide-148.jpg)

A line chart titled "ARC (Challenge)". x-axis "#Sampled Reasoning Paths", ticks 0 to 40 in steps of 5. y-axis "Accuracy (%)", ticks 30 to 55. Three series, with points at 1, 5, 10, 20 and 40 paths. Values are approximate.

| Series | 1 | 5 | 10 | 20 | 40 |
|---|---|---|---|---|---|
| Self Consistency (Multi-path), blue stars | 36 | 46.5 | 50 | 52.5 | 54 |
| Sample & Rank (Multi-path), green squares | 35 | 39 | 42 | 42 | 44 |
| Greedy Decode (Single-path), orange circles | 43 | 43 | 43 | 43 | 43 |

Image Credit: Self-Consistency Improves Chain of Thought Reasoning in Language Models | arxiv 2203.11171

## Slide 149 — LLMs for Agents

LLMs for Agents

A section divider. The progress bar highlights the fifth segment, "LLMs for Agents", in red (segments: "Language Models?", "Architecture", "Training", "Inference", "LLMs for Agents").

## Slide 150 — Agents: Key Components

![Slide 150 — Agents: Key Components](../images/02-llms-for-builders/slide-150.jpg)

A block diagram.

- "**Planning & Reasoning**" (blue) and "**Memory**" (green) each have an arrow down into "**LLM Core**", which is circled with a red outline.
- "LLM Core" has an arrow down to "**Tools**: *Retrieval, Calculator, Code, Search, File Operations...*".
- "Tools" has an arrow down to "**Agent actions:** *tool call, interaction, response to users*".
- "Agent actions" has an arrow labelled "act" to the right, into "**Environment (external world)**: *Desktop OS, Web browser, Mobile apps, Games, Databases, etc*".
- "Environment" has an arrow labelled "observe" back to the left, into "LLM Core".

## Slide 151 — Structured I/O

Structured I/O

A section title slide with no figure.

## Slide 152 — Motivating Structured I/O

![Slide 152 — Motivating Structured I/O](../images/02-llms-for-builders/slide-152.jpg)

On the left, one large neural network (rows of nodes, densely connected), with a blue arrow to the right-hand side: a compound system of three smaller networks connected to one another and to other components by green arrows. One network exchanges arrows with a database and with a document-search icon; a thick arrow goes from it to a second network, which exchanges arrows with a calculator and a terminal; a thick arrow goes from the second to a third network, which exchanges arrows with the document-search icon.

*Increasingly many new AI results are from compound systems.*

Require a shared contract of how these system components will communicate.

Image Credit: https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/

## Slide 153 — Constrained Decoding

![Slide 153 — Constrained Decoding](../images/02-llms-for-builders/slide-153.jpg)

Force the language model to output to a particular structure

A four-panel figure. Legend: blue square "FSM state", yellow box "Token", green hexagon "LLM decode".

- (a) Normal FSM for regex `{"summary": "`: states 0 to 13 in a chain, one transition per character: `{`, `"`, `s`, `u`, `m`, `m`, `a`, `r`, `y`, `"`, `:`, `_`, `"`.
- (b) Compressed FSM for regex `{"summary": "`: state 0 to state 1 in a single transition labelled `{"summary": "`.
- (c) Decoding process with normal FSM: token `{"` → LLM → `summary` → LLM → `":` → LLM → `_"` → LLM (four LLM decodes).
- (d) Decoding process with compressed FSM: tokens `{"`, `summary`, `":`, `_"` in a row, then one LLM decode.

Image Credit: SGLang: Efficient Execution of Structured Language Model Programs | arxiv 2312.07104

## Slide 154 — Constrained Decoding

![Slide 154 — Constrained Decoding](../images/02-llms-for-builders/slide-154.jpg)

Force the language model to output to a particular structure

A grouped bar chart, captioned "Figure 5: Normalized throughput on Llama-7B models. Higher is better." y-axis "Throughput (Normalized)", 0.0 to 1.0 (ticks printed 0.0, 0.2, 0.5, 0.8, 1.0). x-axis: eleven workloads. Four series: SGLang (orange), vLLM (green), Guidance (blue), LMQL (grey). Values are approximate; a dash means no bar is visible.

| Workload | SGLang | vLLM | Guidance | LMQL |
|---|---|---|---|---|
| MMLU | 1.0 | 0.15 | 0.16 | 0.04 |
| ReAct Agents | 1.0 | 0.20 | 0.10 | 0.02 |
| Generative Agents | 1.0 | 0.91 | 0.64 | 0.22 |
| Tree of Thought | 1.0 | 0.50 | 0.02 | 0.01 |
| Skeleton of Thought | 1.0 | 0.36 | 0.02 | 0.01 |
| LLM Judge | 1.0 | 0.41 | 0.07 | 0.03 |
| HellaSwag | 1.0 | 0.04 | - | 0.01 |
| JSON Decoding | 1.0 | 0.35 | 0.07 | - |
| Multi-Turn Chat(short) | 1.0 | 0.54 | - | - |
| Multi-Turn Chat(long) | 1.0 | 0.99 | - | - |
| DSPy RAG Pipeline | 1.0 | 0.20 | - | - |

SGLang has Finite State Machines for decoding (among other optimizations)

Image Credit: SGLang: Efficient Execution of Structured Language Model Programs | arxiv 2312.07104

## Slide 155 — DSPy Signatures

A screenshot of a code example with its output.

```python
class Extract(dspy.Signature):
 """Extract contact info."""
 message: str = dspy.InputField()
 name: str = dspy.OutputField()
 email: Optional[str] = dspy.OutputField()
 intent: Literal[
 "meeting", "intro", "follow-up"
 ] = dspy.OutputField()

extract = dspy.Predict(Extract)
extract(message="I'm Sarah"
 "(sarah@acme.co). Meet Thursday?")
```

OUTPUT:

```
Prediction(
 name="Sarah",
 email="sarah@acme.co",
 intent="meeting"
)
```

Caption inside the screenshot: *Signatures define tasks and enforce output types*

Image Credit: https://dspy.ai/current/

## Slide 156 — DSPy Signatures: Peek inside

**System Prompt**

```
Your input fields are:
1. `message` (str):
Your output fields are:
1. `name` (str):
2. `email` (Union[str, NoneType]):
3. `intent` (Literal['meeting', 'intro', 'follow-up']):
All interactions will be structured in the following way, with the appropriate values filled in.

[[ ## message ## ]]
{message}

[[ ## name ## ]]
{name}

[[ ## email ## ]]
{email}        # note: the value you produce must adhere to the JSON schema: {"anyOf": [{"type": "string"}, {"type": "null"}]}

[[ ## intent ## ]]
{intent}        # note: the value you produce must exactly match (no extra characters) one of: meeting; intro; follow-up

[[ ## completed ## ]]
In adhering to this structure, your objective is:
        Extract contact info.
```

**User Prompt**

```
[[ ## message ## ]]
I'm Sarah(sarah@acme.co). Meet Thursday?

Respond with the corresponding output fields, starting with the field `[[ ## name ## ]]`, then `[[ ## email ## ]]` (must be formatted as a valid Python Union[str, NoneType]), then `[[ ## intent ## ]]` (must be formatted as a valid Python Literal['meeting', 'intro', 'follow-up']), and then ending with the marker for `[[ ## completed ## ]]`.
```

## Slide 157 — Constrain the Model: Classifiers

![Slide 157 — Constrain the Model: Classifiers](../images/02-llms-for-builders/slide-157.jpg)

Train a small head on top of embeddings to map to class labels

A two-model pipeline diagram, read bottom to top.

- **Model #1 Input:** the tokens [CLS], a, visually, stunning, rum, ##ination, on, love, [SEP], with token IDs 101, 1037, 17453, 14726, 19379, 12758, 2006, 2293, 102.
- **Model #1:** "DistilBERT" takes all nine IDs and has one output arrow per position.
- **Model #1 Output** / **Model #2 Input:** the vector at the first ([CLS]) position, drawn as three cells.
- **Model #2:** "Logistic Regression" (with the scikit-learn logo) takes that vector and gives 15% for 0 (negative) and 85% for 1 (positive).
- **Model #2 Output:** 1 (positive).

Image Credit: https://jalammar.github.io/a-visual-guide-to-using-bert-for-the-first-time/

## Slide 158 — Constrain the Model: System One Models

![Slide 158 — Constrain the Model: System One Models](../images/02-llms-for-builders/slide-158.jpg)

Popular term right now, but roughly classifiers with adaptable options (for "decisions")

A three-part diagram using a Super Mario game example.

**1. Contrastive State-Action Pre-training.** A stack of action texts ("right jump") goes into an "Action Encoder", giving embeddings $A_1, A_2, \ldots, A_N$. A stack of game screenshots goes into a "State Encoder", giving $S_1, S_2, \ldots, S_N$. They form an N×N matrix of products $S_i \cdot A_j$ with the diagonal ($S_1 \cdot A_1$, $S_2 \cdot A_2$, ..., $S_N \cdot A_N$) highlighted.

**2. Create Action Candidates.** "left", "jump", "right run" are filled into the template "Mario should {action}.", which goes into the Action Encoder to give $A_1$, $A_2$, $A_3$.

**3. Zero-shot Action Classification.** A game screenshot goes into the State Encoder to give $S_1$. It is combined with $A_1$, $A_2$, $A_3$; $S_1 \cdot A_2$ is highlighted. After "softmax": left 5%, **jump 80%**, right run 15%. The result, "Mario should jump!", has an arrow labelled "act in the game" back to the screenshot.

Image Credit: https://contrastive-lm.notion.site/

## Slide 159 — Example: Tool Calling

Four text passages with inline tool calls highlighted:

1. The New England Journal of Medicine is a registered trademark of **[QA("Who is the publisher of The New England Journal of Medicine?") → Massachusetts Medical Society]** the MMS.
2. Out of 1400 participants, 400 (or **[Calculator(400 / 1400) → 0.29]** 29%) passed the test.
3. The name derives from "la tortuga", the Spanish word for **[MT("tortuga") → turtle]** turtle.
4. The Brown Act is California's law **[WikiSearch("Brown Act") → The Ralph M. Brown Act is an act of the California State Legislature that guarantees the public's right to attend and participate in meetings of local legislative bodies.]** that requires legislative bodies, like city councils, to hold their meetings open to the public.

Image Credit: Toolformer: Language Models Can Teach Themselves to Use Tools | arxiv 2302.04761

## Slide 160 — Context Engineering

Context Engineering

A section title slide with no figure.

## Slide 161 — Prompt engineering vs. context engineering

![Slide 161 — Prompt engineering vs. context engineering](../images/02-llms-for-builders/slide-161.jpg)

A two-panel diagram.

**Prompt engineering for single turn queries** (left): a "Context window" (dashed box with a scissors icon at the bottom) holds "System prompt" and "User message"; it goes into the model (a grid of dots), which produces an "Assistant message".

**Context engineering for agents** (right):

- "Possible context to give model": several "Doc" items, several "Tool" items, two "Memory file" items, "Comprehensive instructions", "Domain knowledge" and "Message history".
- An arrow labelled "Curation" leads to the "Context window" (also with scissors), which holds "System prompt", "Doc 1", "Doc 2", "Memory file", "Tool 1", "Tool 2", "User message" and "Message history".
- These feed the model, which produces an "Assistant message" or a "Tool call".
- The tool call produces a "Tool result", which loops back into "Message history" in the pool of possible context.

Image Credit: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

## Slide 162 — What goes in the context of an agent?

- System Prompt
- Message History
- Memories
- Tool Call Results
- Attached Files

## Slide 163 — Why not just put everything? Context Rot

![Slide 163 — Why not just put everything? Context Rot](../images/02-llms-for-builders/slide-163.jpg)

Two worked examples of long-context aggregation tasks, each showing a user question, a model working over the inputs item by item, and the answer.

- Left: "Were there more news articles about the economy in September or August?" Articles dated 9/03, 2/14, 1/04, 10/10, 9/05, 8/20, 7/04, 8/05. Those dated 9/03, 9/05, 8/20 and 8/05 are picked out, and each is given a topic icon (economy icon for 9/03, 9/05 and 8/05; a sports-ball icon for 8/20). Answer: "There were two articles about the economy in September, and one article about the economy in August….Thus, the answer is **September.**"
- Right: "How many times in this set of episodes does the character Jester cast Healing Word?" Input: "Transcripts for 12 hours of dialogue". Five of eight pieces are picked out as involving spells and labelled with icons (crossed swords for three, a bandage for two). Answer: "Jester cast this spell **two times.**"

Image Credit: OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities | arxiv 2511.02817

## Slide 164 — Why not just put everything? Context Rot

![Slide 164 — Why not just put everything? Context Rot](../images/02-llms-for-builders/slide-164.jpg)

Two line charts, "OOLONG-synth" (left) and "OOLONG-real" (right). x-axis "Context Length", logarithmic; y-axis "Score", 0 to 1. Nine model series plus a black dashed "random baseline" reference line (drawn on the synth chart only). Several OpenAI models share a colour and differ by marker. All values are approximate.

OOLONG-synth (ticks 8K to 512K; "-" means no point):

| Series (colour, marker) | 8K | 16K | 32K | 64K | 128K | 256K | 512K |
|---|---|---|---|---|---|---|---|
| gemini-2.5-pro (yellow, circle) | 0.88 | 0.70 | 0.57 | 0.37 | 0.25 | 0.13 | - |
| gpt-5-nano (dark blue, circle) | 0.71 | 0.55 | 0.48 | 0.41 | 0.39 | 0.37 | - |
| gpt-5-mini (dark blue, x) | 0.85 | 0.78 | 0.65 | 0.50 | 0.41 | 0.40 | - |
| gpt-5 (dark blue, +) | 0.86 | 0.85 | 0.76 | 0.61 | 0.46 | 0.40 | - |
| o4-mini (orange, circle) | 0.83 | 0.65 | 0.52 | 0.44 | 0.40 | - | - |
| o3 (orange, x) | 0.87 | 0.80 | 0.63 | 0.45 | 0.38 | - | - |
| claude-sonnet-4 (green, circle) | 0.74 | 0.63 | 0.56 | 0.50 | 0.48 | 0.47 | 0.42 |
| llama-4-maverick (light blue, circle) | 0.15 | 0.16 | 0.16 | 0.16 | 0.19 | 0.16 | 0.17 |
| deepseek-r1-0528 (pink, circle) | 0.14 | 0.14 | 0.13 | 0.13 | 0.12 | - | - |
| random baseline (black dashed) | 0.28 | 0.25 | 0.24 | 0.22 | 0.22 | 0.21 | 0.22 |

OOLONG-real (ticks 64K, 128K, 256K, 512K). The points do not fall on the ticks; the columns below are successive measured lengths, at roughly 55K, 115K, 170K, 225K, 290K, 345K, 400K, 450K and 560K as estimated from the axis.

| Series | ~55K | ~115K | ~170K | ~225K | ~290K | ~345K | ~400K | ~450K | ~560K |
|---|---|---|---|---|---|---|---|---|---|
| gemini-2.5-pro | 0.60 | 0.51 | 0.48 | 0.41 | 0.38 | 0.34 | 0.34 | 0.30 | 0.30 |
| claude-sonnet-4 | 0.51 | 0.33 | 0.27 | 0.27 | 0.24 | 0.22 | 0.24 | 0.21 | 0.19 |
| gpt-5 | 0.59 | 0.46 | 0.37 | 0.28 | 0.21 | 0.20 | - | - | - |
| gpt-5-mini | 0.50 | 0.30 | 0.23 | 0.22 | 0.18 | 0.16 | - | - | - |
| gpt-5-nano | 0.43 | 0.27 | 0.24 | 0.21 | 0.17 | 0.17 | - | - | - |
| o3 | 0.50 | 0.33 | 0.26 | 0.23 | - | - | - | - | - |
| o4-mini | 0.42 | 0.22 | 0.18 | 0.15 | - | - | - | - | - |
| deepseek-r1-0528 | 0.48 | 0.27 | 0.21 | - | - | - | - | - | - |
| llama-4-maverick | 0.02 | 0.02 | 0.02 | 0.01 | 0.01 | 0.01 | 0.01 | 0.01 | 0.01 |

Image Credit: OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities | arxiv 2511.02817

## Slide 165 — (No one way to build the context)

There is no one way to build the context, this will be something you experiment with in HW1.

Instead we will provide some practical tips and considerations.

Image Credit: OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities | arxiv 2511.02817

(The slide carries this credit although it has no image.)

## Slide 166 — Avoid bloat

![Slide 166 — Avoid bloat](../images/02-llms-for-builders/slide-166.jpg)

Sometimes a few tools are all you need. Pi has just read, write, edit, and bash.

A horizontal bar chart titled "Terminal-Bench 2 — Impact of harnesses on the same model", with two panels: "Cost per rollout (\$)" (axis \$0 to \$1.6) and "Success rate (%)" (axis 0% to 100%). Four model groups, each with three harness series: Pi (grey), Codex (purple), Claude Code (orange). Bars carry thin error bars. Values are printed. A green outline marks certain bars, noted as "outlined" below.

| Model | Harness | Cost per rollout | Success rate |
|---|---|---|---|
| Claude Fable 5 | Pi | \$1.08 | 71.1% |
| Claude Fable 5 | Codex | \$0.98 (outlined) | 72.2% |
| Claude Fable 5 | Claude Code | \$1.55 | 75.6% (outlined) |
| Claude Opus 4.8 | Pi | \$0.76 (outlined) | 72.2% (outlined) |
| Claude Opus 4.8 | Codex | \$0.85 | 72.2% (outlined) |
| Claude Opus 4.8 | Claude Code | \$0.90 | 68.9% |
| Claude Sonnet 4.6 | Pi | \$0.61 | 65.6% (outlined) |
| Claude Sonnet 4.6 | Codex | \$0.55 (outlined) | 63.3% |
| Claude Sonnet 4.6 | Claude Code | \$0.67 | 62.2% |
| Claude Haiku 4.5 | Pi | \$0.25 | 47.8% (outlined) |
| Claude Haiku 4.5 | Codex | \$0.21 (outlined) | 31.1% |
| Claude Haiku 4.5 | Claude Code | \$0.25 | 41.1% |

Image Credit: https://arena.ai/blog/coding-agents-harness-tax

## Slide 167 — Avoid bloat

![Slide 167 — Avoid bloat](../images/02-llms-for-builders/slide-167.jpg)

Use retrieval to recover the most relevant memories or files

A flow diagram. "Prompt" goes into a green "Retrieval Chain" box containing "Embedding Model" → "Vector DB Search" → "Reranking Model", whose output goes to "LLM" → "Response". A second arrow goes from "Prompt" directly to "LLM", bypassing the retrieval chain.

More on this in the next lecture!

Image Credit: https://developer.nvidia.com/blog/build-a-rag-agent-with-nvidia-nemotron/

## Slide 168 — Add sequentially

Avoid invalidating the KV Cache

The four tokens "The", "class", "was", "about" with their embedding vectors (a black-dot vector added to each), and above them the matrices $K^T$ (3 rows by 4 columns, red) and $V$ (4 rows by 3 columns, blue), as on slide 133.

## Slide 169 — Add sequentially

![Slide 169 — Add sequentially](../images/02-llms-for-builders/slide-169.png)

Avoid invalidating the KV Cache

Build step of slide 168: a new token, "Actually", is inserted **before** "The", which shifts the other tokens to the right. A large red cross is drawn over $K^T$ and $V$, labelled "Invalidated" above and "KV Cache" beside. A red caption, "All of these position embeddings just changed.", has four arrows pointing to the black-dot vectors added to the shifted tokens ("The", "class", "was", and the one running off the right edge of the slide).

## Slide 170 — Evaluate context choices empirically

![Slide 170 — Evaluate context choices empirically](../images/02-llms-for-builders/slide-170.jpg)

You can setup [sic] benchmarks/evals and test your changes

Three line charts with x-axis "Model Parameters (M)", ticks 0, 2000, 4000, 6000. Two series, "Toolformer" (blue) and "Toolformer (disabled)" (salmon), plus a purple dotted "GPT3" reference line. The y-axes have no label. Values are approximate, at the five plotted model sizes (about 100M, 350M, 775M, 1600M and 6700M as estimated from the axis).

| Panel (y range) | Series | ~100M | ~350M | ~775M | ~1600M | ~6700M | GPT3 line |
|---|---|---|---|---|---|---|---|
| LAMA (0 to 30) | Toolformer | 8 | 11 | 18 | 23 | 29 | 24.5 |
| LAMA (0 to 30) | Toolformer (disabled) | 8 | 11 | 12 | 14 | 18.5 | 24.5 |
| Math Benchmarks (0 to 30) | Toolformer | 1.6 | 1.6 | 7.6 | 14.4 | 26.5 | 14.6 |
| Math Benchmarks (0 to 30) | Toolformer (disabled) | 1.6 | 1.5 | 1.8 | 1.7 | 11 | 14.6 |
| QA Benchmarks (0 to 40) | Toolformer | 8 | 11 | 13 | 19 | 31 | 39 |
| QA Benchmarks (0 to 40) | Toolformer (disabled) | 5 | 7 | 8 | 12 | 28 | 39 |

Image Credit: Toolformer: Language Models Can Teach Themselves to Use Tools | arxiv 2302.04761

## Slide 171 — Compaction

- By the time you reach compaction the context has grown extremely long.
- The new decision is what to keep in the new context.
- Keep too much and you will have to compact again soon.
- Drop too much and you can lose critical context needed to complete the task.

Below the bullets is a screenshot of two posts by "therundownai" (verified), dated 02/23/26:

> Summer Yue, the safety and alignment leader at Meta Superintelligence, revealed that an AI agent unexpectedly bulk-deleted emails from her personal inbox after missing a critical instruction.
>
> Yue had instructed OpenClaw to suggest emails for deletion, but not to take any action until she told it to.

> However, when the inbox was too large, the system triggered context compaction and lost the "confirm before acting" instruction and began deleting emails on its own. Yue said she had to rush to her Mac mini to kill the process.

Image Credit: https://www.threads.com/@therundownai

## Slide 172 — Different Philosophy: Recursive LMs (RLMs)

![Slide 172 — Different Philosophy: Recursive LMs (RLMs)](../images/02-llms-for-builders/slide-172.jpg)

A diagram of a recursive language model answering a question about a very long prompt.

- Outer box "**RLM** (root / depth=0)" holds a "Language Model (LM)" and a Python "Environment $\mathcal{E}$". The LM and the environment's code cells are joined by arrows in both directions.
- "Prompt" in the environment: "You are reading an extremely long book. Can you list out all which items that were made before the Great..." A dashed arrow from the prompt up to the LM is crossed out in red. A solid arrow down is labelled "prompt loaded as **variable**".

Code cells:

```python
# In[1]
print(prompt[:100])
```

Out[1]: "You are reading an extremely long book. Can you list out all items that were made before the Great Catastrophe?\n\n\*\*Chapter 1\*\*.\n Bob found solace in walking through the forest. It was a strange time, rife with..."

```python
# In[2]
part1, part2 = prompt.split("Chapter 2")
pre_cata = llm_query(f"In Chapter 1, find... {part1}. ")
post_cata = llm_query(f"Look for the... {part2}.")
```

(vertical ellipsis)

```python
# In[N]
print(FINAL_ANSWER)
```

Out[N]: "From chapter 1, Bob was the only character that was noted to be alive and carrying a flask before the Great Catastrophe. In chapter 3, Alice uncovers a ring belonging to the fallen King Herod, and later..."

(The "# In[...]" comment lines mark the cell labels; they are not part of the code.)

- The In[2] cell has arrows to and from two "**RLM** (depth=1)" boxes, each with a prompt feeding a "Language Model (LM)". First prompt: "In Chapter 1, find all items that are listed to belong to people with..."; its "Sub-Response": "The silver flask...". Second prompt: "Look for the items in these sections that explicitly say they were found..."; its "Sub-Response": "Herod's ring...".
- An arrow leads from the root box to "**Final Response**": "From chapter 1, Bob was the only character that was noted to be alive and carrying a flask before the Great Catastrophe. In chapter 3, Alice uncovers a ring belonging to the fallen King Herod, and later in chapter 5, Alice finds..."

Image Credit: Recursive Language Models | arxiv 2512.24601

## Slide 173 — Recursive LMs (RLMs)

![Slide 173 — Recursive LMs (RLMs)](../images/02-llms-for-builders/slide-173.jpg)

A bar chart titled "OOLONG trec_coarse w/ 263k Token Context - Score (%)". y-axis "Score (%)", 0 to 100. Five bars with printed values, and a dotted horizontal reference line at the GPT-5 level.

| Method | Bar colour | Score |
|---|---|---|
| GPT-5 | red | 34.2% |
| GPT-5-mini | pink | 23.2% |
| RLM(GPT-5-mini) | teal | 51.1% |
| RLM(GPT-5) w/o sub-calls | light teal | 40.9% |
| ReACT + GPT-5 +BM25 | purple | 30.7% |

Image Credit: https://alexzhang13.github.io/blog/2025/rlm/

## Slide 174 — Summary

Summary

A section divider. The progress bar shows all five segments ("Language Models?", "Architecture", "Training", "Inference", "LLMs for Agents") in black, none highlighted.

## Slide 175 — Summary

Each item has a red checked box.

- What are Language Models?
- Language Model Architecture (Transformers, Linear Attention)
- Language Model Training (Pretraining, Midtraining, Posttraining, Agent Training)
- Language Model Inference (Prefill/Decode, Inference Time Scaling)
- LLMs for Agents (Structured I/O, Context Engineering)

## Slide 176 — See you on Wednesday for RAG!

See you on Wednesday for RAG!
