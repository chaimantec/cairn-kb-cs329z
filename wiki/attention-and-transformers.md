# Attention and the transformer

**Covered so far in:** [lecture 2](02-llms-for-builders.md), 17:05–29:39. Slide numbers are lecture 2's. The deck draws this one piece per page; the finished diagrams are slides 43, 48, 54 and 60.

A transformer turns a sequence of tokens into, for each position, a probability distribution over the next token. The lecture builds the **decoder-only** version, since the original encoder–decoder design (slide 27) is not what a lot of modern language models use; they are decoder-only (≈17:05).

![Slide 27 — Transformers: Attention Is All You Need (2017)](../raw/images/02-llms-for-builders/slide-27.jpg)

*Lecture 2, slide 27: The original encoder–decoder transformer. The encoder is covered up; the lecture builds only the decoder, on the right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## The attention layer, step by step

Take the four tokens "The class was about", so the sequence length is $n = 4$ (slides 33–43, ≈18:42).

1. **Embed.** Each token becomes a vector from a trained table, and a positional embedding is added.
2. **Normalize.** Layer norm rescales each vector using its mean and variance.
3. **Project three ways.** Multiplying by the weight matrices $W_Q$, $W_K$ and $W_V$ gives queries $Q$, keys $K$ and values $V$, one row per token. The small added vectors in the diagram are biases (≈22:38).
4. **Score.** $QK^T$ is an $n \times n$ matrix holding one score for every pair of tokens.
5. **Mask.** Scores for later tokens are blacked out.
6. **Scale and normalize.** Divide by $\sqrt{d_k}$, where $d_k$ is the dimension of the keys, for numerical stability. Softmax then makes each row sum to 1.
7. **Mix.** Multiply by $V$, so each token's output is a weighted average of the values it attends to.
8. **Project back** to the model's width with $W_O$, and add the layer's input as a residual connection, which keeps gradients flowing.

Without the mask, steps 4–7 are

$$\text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

![Slide 43 — Attention Layer → Multi-Head Attention Layer](../raw/images/02-llms-for-builders/slide-43.png)

*Lecture 2, slide 43: Single-head attention, complete. Dots are activations, solid blocks are weights, and the black staircase is the causal mask. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

### Why the causal mask

During training the whole sequence is visible, so "The" could look ahead at "class" and prediction would be trivial. At generation time the future does not exist yet. The mask makes training match generation (≈21:07, 23:24).

### Why positional embeddings, if the mask already depends on order

A student asks exactly this (≈24:10). Without positions, the same tokens would attend to each other in the same way whatever their order. An audience member adds a refinement: the mask does leak a little order information, but a model would have to learn to count from it, token by token, and networks generally do not. Simply telling it the position avoids that (≈24:58–25:44).

Positional embeddings matter to a builder in two more places. They are what limits [context length](linear-attention.md#what-sets-the-context-limit), and they are why [inserting text early in the context](context-engineering.md#add-sequentially) invalidates the cache.

## From one head to a language model

**Multi-head attention** runs several sets of $W_Q, W_K, W_V$ in parallel, concatenates the outputs and projects them back (slide 48, ≈26:31). Each head can represent the same sequence differently.

![Slide 48 — Multi-Head Attention Layer](../raw/images/02-llms-for-builders/slide-48.png)

*Lecture 2, slide 48: Multi-head attention: three heads side by side, concatenated and projected. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

A **transformer block** is a multi-head attention layer followed by a feed-forward layer, each with layer norm and a residual connection (slide 54, ≈27:19). Stack $N$ blocks, add a final layer norm and a **language-modeling head** that maps to the vocabulary, and apply softmax (slide 60). There is one distribution per input position. Training uses all of them; generation uses only the last.

![Slide 54 — Decoder-only Transformer](../raw/images/02-llms-for-builders/slide-54.png)

*Lecture 2, slide 54: One complete transformer block. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 60 — Decoder-only Transformer, one output distribution per position](../raw/images/02-llms-for-builders/slide-60.png)

*Lecture 2, slide 60: The full decoder-only transformer, with one output distribution per position. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## What it buys and what it costs

Slide 61 compares layer types, with $n$ the sequence length and $d$ the representation dimension:

| Layer | Work per layer | Sequential operations |
| --- | --- | --- |
| Self-attention | $O(n^2 \cdot d)$ | $O(1)$ |
| Recurrent | $O(n \cdot d^2)$ | $O(n)$ |

A recurrent network must finish token 1 before starting token 2. A transformer processes all positions at once, which suits GPUs and is a large part of why it won (≈28:54). Slide 62, on translation, is headed "Transformers were better and cheaper". The base model has the lowest training cost in the table, $3.3 \times 10^{18}$ FLOPs, and still beats every earlier model on English–German with 27.3 BLEU. The big model has the best score, 28.4, for $2.3 \times 10^{19}$. Ryan adds that "big" then meant, he thinks, about 200 million parameters (≈29:39).

The price is the $n^2$. Every token attends to every earlier one, so doubling the context quadruples the attention work. [Linear attention](linear-attention.md) is one response to this, and the [KV cache](kv-cache-prefill-decode.md) is what avoids redoing it for every generated token.
