# KV cache, prefill and decode

**Covered so far in:** [lecture 2](02-llms-for-builders.md), 52:07–59:57. Slide numbers are lecture 2's. This page assumes [attention](attention-and-transformers.md).

Generating text has two phases that stress hardware in opposite ways. Knowing which one your agent is waiting on tells you what to optimize.

## Prefill and decode

**Prefill** processes the prompt. All its tokens are known, so they go through the model in one parallel pass, producing the first new token (slides 123–124, ≈54:28).

![Slide 123 — Prefill and Decode](../raw/images/02-llms-for-builders/slide-123.png)

*Lecture 2, slide 123: Prefill and Decode. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 124 — Prefill](../raw/images/02-llms-for-builders/slide-124.png)

*Lecture 2, slide 124: Prefill. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Decode** produces the rest one token at a time, because each token depends on the previous one (slides 125–133).

![Slide 133 — KV cache](../raw/images/02-llms-for-builders/slide-133.png)

*Lecture 2, slide 133: What survives between decode steps: the keys and values of every token so far. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## What the KV cache is

When a new token arrives, its query has to be compared with the keys of all earlier tokens and then mixes their values. Those keys and values do not change, so they are stored. Everything else (the queries, the attention matrix, the outputs of earlier tokens) can be cleared (≈56:02). The stored keys and values are the **KV cache** (slide 133). It grows by one row and one column per token, which makes it the thing that eats memory in long generations.

Because cached entries depend on token positions, changing something early in the context invalidates everything after it. That is the reason to [append rather than insert](context-engineering.md#add-sequentially).

## Two bottlenecks

The **roofline model** plots attainable speed against arithmetic intensity, the number of operations done per byte moved (slide 122, ≈53:42). At low intensity the chip waits for data and is *bandwidth-bound*. At high intensity the arithmetic is the limit and it is *compute-bound*.

- Prefill does a great deal of multiplication on little data, so it is **compute-bound**.
- Decode moves the cache to compute a single token, so it is **memory-bound** (slide 134, ≈56:49).

![Slide 122 — Roofline Performance Model](../raw/images/02-llms-for-builders/slide-122.jpg)

*Lecture 2, slide 122: Left of the dashed line the chip waits for data; right of it, for arithmetic. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 134 — Roofline Performance Model](../raw/images/02-llms-for-builders/slide-134.jpg)

*Lecture 2, slide 134: Decode sits in the memory-bound region, prefill in the compute-bound one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The metrics match (slide 135): **time to first token** measures prefill, and **time per output token** measures decode.

![Slide 135 — Metrics](../raw/images/02-llms-for-builders/slide-135.jpg)

*Lecture 2, slide 135: Metrics. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Speculative decoding

Decode leaves compute idle, and speculative decoding uses it (slide 136, ≈57:37). A small *draft model* generates several tokens one by one. The large *target model* then checks all of them in a single parallel pass, since checking known tokens works like prefill. With greedy decoding, a draft token is kept if it is what the target would have chosen. At the first mismatch the rest is discarded and drafting resumes from there (≈58:23).

![Slide 136 — Speculative Decoding](../raw/images/02-llms-for-builders/slide-136.png)

*Lecture 2, slide 136: The small draft model runs step by step (left); the large model checks all the drafts at once (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

In the example the draft continues "Once" with "upon a time there". The target accepts "upon", "a" and "time" and rejects "there".

How many tokens to draft depends on the domain (slide 137, ≈59:10). On HumanEval, which is code, time keeps falling up to 7 draft tokens, and about 68% of drafts are still accepted. On XSum, which is summarization, acceptance falls to about 46%, and sampling time is lowest at about 3 draft tokens. (Values are read off a chart.) Ryan suggests that code may simply be more predictable.

![Slide 137 — Speculative Decoding](../raw/images/02-llms-for-builders/slide-137.jpg)

*Lecture 2, slide 137: Sampling time, acceptance rate and loop time against the number of drafted tokens. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*
