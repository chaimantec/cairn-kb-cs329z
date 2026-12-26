# Linear attention and context length

**Covered so far in:** [lecture 2](02-llms-for-builders.md), 29:39–35:57. Slide numbers are lecture 2's. This page assumes [attention](attention-and-transformers.md).

Standard attention builds an $n \times n$ matrix for a sequence of $n$ tokens. Linear attention rearranges the computation so that this matrix never exists.

## Drop the softmax, then regroup

Attention computes $\text{Softmax}(QK^T / \sqrt{d_k}) V$, with queries $Q$, keys $K$ and values $V$. The softmax forces the order: $QK^T$ must be finished first. Remove it, and what is left is a product of matrices, which can be grouped either way (slides 64–67, ≈30:25):

$$(QK^T)V = Q(K^T V)$$

![Slide 64 — Attention Layer → Linear Attention](../raw/images/02-llms-for-builders/slide-64.png)

*Lecture 2, slide 64: The starting point: ordinary attention, with the softmax still in place. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 67 — Linear Attention](../raw/images/02-llms-for-builders/slide-67.png)

*Lecture 2, slide 67: With the softmax gone everything is linear, so K and V can be multiplied first. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The left side goes through an $n \times n$ matrix. The right side goes through $K^T V$, whose size depends only on the hidden dimension $d$. In the lecture's picture a $4 \times 4$ matrix becomes a $3 \times 3$ one.

## The state

The product $K^T V$ can be built up one token at a time. Call it the state $S_t$ after token $t$. For each new token, with its own query, key and value rows $Q_t, K_t, V_t$ (slides 69–82, ≈30:25–31:12):

$$S_t = S_{t-1} + K_t^T V_t$$

$$\text{output}_ t = Q_t S_t$$

After each token, everything except $S_t$ can be thrown away, so memory stays constant however long the text is. (The slides draw these steps and print no equations; the notation here writes out the drawing. In the recording Ryan swaps two letters at ≈31:12, but the slides and the earlier explanation at 30:25 agree with the version above.)

## Faster, but forgetful

In slide 83's measurements linear attention's time and memory grow in proportion to length, while softmax attention grows with the square and stops at $2^{12}$ tokens in the chart.

![Slide 83 — Linear Attention is way faster and has a better memory footprint](../raw/images/02-llms-for-builders/slide-83.jpg)

*Lecture 2, slide 83: Time (left) and memory (right) against sequence length. Black is linear attention, red is softmax attention. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The cost is recall. Full attention can look back at the exact token it needs. Linear attention has to have already squeezed it into a fixed-size matrix, before knowing what the question would be (≈31:58–32:45). On needle-in-a-haystack tests from the RULER benchmark, at 4k tokens Llama 2 7B with full attention scores about 85, RWKV-v5-7B about 52 and Mamba-2.8B about 17 (slide 84, read off a chart). Full attention does not rescue Llama 2 at 8k, where it also falls to about 0; the lecture does not comment on that point. Ryan groups RWKV and Mamba with the linear-attention models.

Slide 87 sums up the comparison (≈33:36):

| | Full softmax attention | Linear attention |
| --- | --- | --- |
| Compute in context length $n$ | $O(n^2)$ | $O(n)$ |
| What a new token sees | every earlier token | a compressed state |
| Memory while generating | KV cache, grows with $n$ | constant |
| Long context | helped | harder |

![Slide 84 — However… it struggles more with longer context](../raw/images/02-llms-for-builders/slide-84.jpg)

*Lecture 2, slide 84: Right: needle-in-a-haystack accuracy against length. Llama 2 uses full attention; RWKV and Mamba do not. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## In practice: mix them

Most layers can be linear, with a few that look at everything (slide 88, ≈33:36–34:22). Slide 89 shows what adding other layers does to DeltaNet, a linear-attention model:

| Model | Wikipedia perplexity (lower is better) | Common sense | Retrieval |
| --- | --- | --- | --- |
| DeltaNet | 28.24 | 42.1 | 22.7 |
| with sliding-window attention | 27.06 | 42.1 | 30.2 |
| with global attention | 27.51 | 42.1 | 32.7 |

Retrieval from context improves. Common-sense questions, which need no looking back, do not change (≈34:22). Kimi K3 follows the same recipe: its repeated block has three linear-attention layers (Kimi Delta Attention) for each multi-head latent attention layer (slide 90).

![Slide 90 — Kimi K3](../raw/images/02-llms-for-builders/slide-90.jpg)

*Lecture 2, slide 90: Kimi K3's repeated block, with the lecture's labels: linear attention, feed-forward, multi-head latent attention, feed-forward. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## What sets the context limit

Neither design contains a maximum length. The limit comes from positional embeddings, which the model has to learn to use, so a model works up to about the lengths it was trained on (slide 85, ≈32:45).

## Why it matters for agents

Agents have to deal with extremely long contexts, and inference efficiency is also a design consideration (slide 91). Ryan's advice is that knowing the architecture helps you choose the model and build the harness around its limits. His example is an agent on long-context tasks, for which a model with full global attention may be a better choice than one with linear attention (≈35:10–35:57).
