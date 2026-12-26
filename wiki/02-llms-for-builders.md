# Lecture 2 — LLMs for Builders

**Lecturer:** Michael Ryan · Mon Sep 28, 2026 ·
[video](https://www.youtube.com/watch?v=Vr1NzH8bT44) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf) ·
[slide text](../raw/slides/02-llms-for-builders.md) ·
[transcript](../raw/transcripts/02-llms-for-builders.md)

This lecture opens the LLM core of the agent diagram and explains the parts whose limits an agent builder runs into: how
text is sampled, why attention is quadratic in context length, what linear attention gives up, how models are trained, why
prompt processing and generation are bottlenecked differently, how reasoning effort is bought with tokens, and what to put
in the context window. The course works "at the highest level of the LLM stack" (slide 3); the aim is to know enough of the
layers below to choose models and design harnesses well. Afterwards the course mostly just uses models.

The deck prints no slide numbers. Slide N here is PDF page N, and many pages are animation steps of one diagram.

## What a language model is

A language model assigns a probability to a sequence of tokens $x_1, \ldots, x_T$, factored one token at a time (slide 7,
≈3:53):

$$P(x_{1:T}) = \prod_{t=1}^{T} P(x_t \mid x_{\lt t})$$

Here $x_{\lt t}$ means all tokens before position $t$. For "The class was about agents." the factors multiply to about
$1.2 \times 10^{-17}$ (slide 8), which is why implementations add log probabilities instead of multiplying.

Ryan asks whether this makes a language model generative or discriminative (slides 10–13, ≈5:26). His answer is generative,
because it models the probability of whole sequences, which also means that it can be sampled from (≈6:59). He calls the
boundary fuzzy, since each step does choose among tokens.

![Slide 11 — Discriminative vs. Generative](../raw/images/02-llms-for-builders/slide-11.jpg)

*Lecture 2, slide 11: A discriminative model learns the line between classes (left); a generative one learns how each class is distributed (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

### Sampling

At each step the model gives a probability to every token in its vocabulary, and a **decoding strategy** picks one
(slides 15–19, ≈7:47–9:20). *Greedy* decoding takes the most likely token. *Top-p* (nucleus) sampling keeps the most likely tokens
until their probabilities add up to $p$, then samples among them. *Top-k* samples among the $k$ most likely. *Beam search* keeps
several partial sequences alive and decides later, at a higher cost in time and memory (slides 21–22, ≈10:06–10:54).

![Slide 18 — Sampling strategies](../raw/images/02-llms-for-builders/slide-18.jpg)

*Lecture 2, slide 18: Decoding strategies need not pick the top token: here "begin" is chosen over the likelier "be". [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 21 — Beam Search](../raw/images/02-llms-for-builders/slide-21.jpg)

*Lecture 2, slide 21: Beam search follows several candidate words at each step (green) and decides later which sequence to keep. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Temperature** $T$ controls how spread out the distribution is. In the slide's example, "I am tired, I will take a ___", the word
"nap" has nearly all the probability at $T = 0.1$ and only about a third at $T = 2.0$ (slide 20). The slide says to divide the
*probabilities* by $T$ and renormalize; Ryan corrects this aloud to dividing the *logits*, before they are
turned into probabilities (≈10:06). Math and code are more predictable, so they may call for a lower temperature, while creative
writing may benefit from a higher one (slide 22, ≈10:54).

![Slide 20 — Temperature](../raw/images/02-llms-for-builders/slide-20.png)

*Lecture 2, slide 20: The same prediction at four temperatures: nearly all "nap" at 0.1, spread out at 2.0. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Architecture

After a one-slide history (n-grams, the first neural language model in 2003, recurrent models in 2010, LSTMs, slide 25), the
lecture builds a decoder-only transformer step by step (slides 28–60, ≈17:05–28:05). Tokens become embeddings, positional
embeddings are added, and a stack of blocks applies multi-head causal self-attention and a feed-forward layer, each with a
residual connection. A language-modeling head and a softmax give the next-token probabilities (slide 60). The mechanism, with the
reason for the causal mask, is on [attention and transformers](attention-and-transformers.md).

![Slide 60 — Decoder-only Transformer, one output distribution per position](../raw/images/02-llms-for-builders/slide-60.png)

*Lecture 2, slide 60: The full decoder-only transformer, with one output distribution per position. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The consequence for builders is in one table (slide 61, ≈28:05). Self-attention needs only $O(1)$ sequential operations, so a whole
sequence trains in one parallel pass, while a recurrent network needs $O(n)$. The price is $O(n^2)$ cost per layer in the
sequence length $n$: long context is expensive. Slide 62 adds that transformers were "better and cheaper" than the translation models of their time.

**Linear attention** drops the softmax so that keys and values can be multiplied first, which replaces the growing cache with a
fixed-size state (slides 63–82, ≈29:39). It is much faster and lighter (slide 83), but everything seen so far must be squeezed into that
state, so it degrades sooner on needle-in-a-haystack tasks (slide 84). Real models mix the two: adding a few global attention
layers to DeltaNet raises average retrieval from 22.7 to 32.7 and leaves common-sense scores unchanged (slides 88–89), and Kimi K3
interleaves linear and latent multi-head attention (slide 90). See [linear attention](linear-attention.md).

![Slide 84 — However… it struggles more with longer context](../raw/images/02-llms-for-builders/slide-84.jpg)

*Lecture 2, slide 84: Right: needle-in-a-haystack accuracy against length. Llama 2 uses full attention; RWKV and Mamba do not. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 88 — In practice people mix global and linear attention](../raw/images/02-llms-for-builders/slide-88.jpg)

*Lecture 2, slide 88: Two ways of mixing: alternating sliding-window layers (left), or an occasional global layer (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Nothing in either architecture sets a hard context limit except positional embeddings. In practice a model is limited to
the lengths it was trained on (slide 85, ≈32:45).

**Why an agent builder should care** (slide 91, ≈35:10): agents run into extremely long contexts, and a model built mostly on linear
attention may be the wrong choice for a task that must recall details from far back.

## Training

Training minimizes the cross-entropy loss: the negative log of the probability the model gave to the token that actually
came next (slides 93–100, ≈36:42). Then come three phases (slides 101–118):

- **Pretraining** on filtered web text. DCLM's pipeline keeps 1.4% of the Common Crawl documents it starts from (slide 103).
- **Midtraining**, which shifts the data mix toward the target domains (slides 108–111).
- **Post-training**: instruction fine-tuning, learning from human preferences, and reinforcement learning with verifiable
  rewards (slides 112–118).

![Slide 96 — Probabilities of the next-token candidates](../raw/images/02-llms-for-builders/slide-96.png)

*Lecture 2, slide 96: The model's top candidates after "The class was about". The training text continues with "how", which got 0.0124. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 100 — Cross Entropy Loss](../raw/images/02-llms-for-builders/slide-100.jpg)

*Lecture 2, slide 100: Cross-entropy: the blue term is 1 only for the token that is really in the data, so only its log probability counts. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 103 — Data](../raw/images/02-llms-for-builders/slide-103.jpg)

*Lecture 2, slide 103: Each band leaving the flow is a filter; 1.4% of the documents reach the end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 114 — Learning from Human Preferences](../raw/images/02-llms-for-builders/slide-114.jpg)

*Lecture 2, slide 114: The three steps of InstructGPT: demonstrations, a reward model from rankings, then reinforcement learning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Agent-specific training builds environments to practice in. SWE-smith turns repositories into coding tasks by inserting bugs, and
training on them brings a 32B open model to 40.2% on SWE-bench Verified (slides 117–118, ≈47:24). Details and caveats are on
[the LLM training pipeline](llm-training-pipeline.md).

## Inference

Generation has two stages with different bottlenecks (slides 119–135, ≈52:07–57:37). **Prefill** processes the whole prompt in one
parallel pass and is compute-bound. **Decode** produces one token at a time and is limited by memory bandwidth. What decode keeps between steps is the
**KV cache**: the keys and values of every token so far. The matching metrics are *time to first token* and *time per output token*
(slide 135). **Speculative decoding** lets a small draft model propose several tokens that the large model checks in one pass
(slides 136–137). See [KV cache, prefill and decode](kv-cache-prefill-decode.md).

![Slide 136 — Speculative Decoding](../raw/images/02-llms-for-builders/slide-136.png)

*Lecture 2, slide 136: The small draft model runs step by step (left); the large model checks all the drafts at once (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Inference-time scaling** spends more tokens for a better answer (slides 138–148, ≈59:57): chain-of-thought prompting, models trained to
reason at length, explicit reasoning-effort levels, and sampling many answers and picking one with a verifier or by majority.
Unlike model size, this is a dial in the user's hands. See [test-time scaling](test-time-scaling.md).

![Slide 142 — Agents' Last Exam: score versus cost per task](../raw/images/02-llms-for-builders/slide-142.jpg)

*Lecture 2, slide 142: Each line is one model at several effort levels: more cost per task, mostly higher scores. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 146 — Scaling with Repeated Sampling](../raw/images/02-llms-for-builders/slide-146.jpg)

*Lecture 2, slide 146: The chance that at least one of k samples is right keeps rising with k. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## LLMs for agents

The last part returns to the agent diagram of lecture 1, with the LLM core circled (slide 150, ≈1:04:41), and asks how to get information in and out of it.

![Slide 150 — Agents: Key Components](../raw/images/02-llms-for-builders/slide-150.jpg)

*Lecture 2, slide 150: The agent diagram from lecture 1, with the LLM core circled as this lecture's subject. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Structured output.** Components of a compound system need a shared contract (slide 152). Constrained decoding forces the output
into a format and is also faster (slides 153–154); DSPy signatures declare typed inputs and outputs (slides 155–156); and when the
answer is a choice, a classifier head or a "System One" model scores the options directly (slides 157–158). See
[structured output](structured-output.md).

![Slide 153 — Constrained Decoding](../raw/images/02-llms-for-builders/slide-153.jpg)

*Lecture 2, slide 153: A compressed state machine emits forced text in one step and calls the model only for real choices. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Context engineering.** The question is no longer how to word one prompt but what to curate into a limited window at every step
(slide 161, ≈1:10:00). Filling the window is costly and also hurts accuracy: on the OOLONG benchmark, the models that do well on short
inputs all get worse as the context grows (slides 163–164). Homework 1 asks students to design this themselves. The advice covers avoiding bloat, retrieving what is relevant,
appending rather than inserting so the KV cache stays valid, testing choices empirically, and being careful with compaction (slides 165–171).
Recursive language models, which treat the prompt as a variable to be explored with code, are presented as a different philosophy (slides 172–173). See
[context engineering](context-engineering.md).

![Slide 164 — Why not just put everything? Context Rot](../raw/images/02-llms-for-builders/slide-164.jpg)

*Lecture 2, slide 164: Scores on the OOLONG benchmark fall as the context grows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 166 — Avoid bloat](../raw/images/02-llms-for-builders/slide-166.jpg)

*Lecture 2, slide 166: Three harnesses on the same models: cost per rollout (left) and success rate (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 172 — Different Philosophy: Recursive LMs (RLMs)](../raw/images/02-llms-for-builders/slide-172.jpg)

*Lecture 2, slide 172: The prompt is loaded as a variable, and the model queries parts of it by calling itself. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Questions from the room

- *What are temperature's bounds?* There is no fixed range. It is a scaling factor, and a particular value is not very interpretable (≈11:40).
- *Can the temperature change during use?* Ryan has not seen it done much but thinks it would be fine. Off the top of his head, he cannot think of
  a reason it would invalidate the KV cache (≈13:14).
- *How do you choose among beams?* With an external verifier or value function if there is one, or by the model's own probability
  for the sequence a few tokens further on (≈13:14–14:02).
- *Why add positional embeddings if the causal mask already depends on order?* Without them attention cannot tell which token came first. An
  audience member adds that the mask does carry a little ordering information, but so little that models generally do not learn to use it (≈24:10–25:44).
- *What data trains long-horizon tasks?* A lot of it is agentic RL environments, built by hired people or synthetically, with code by far the easiest and
  most common. Separately, pretraining can be extended to longer documents, so that the model learns to handle long contexts (≈48:59–50:33).
- *Has the web's data plateaued?* Ryan thinks we will reach a point where the web has given what it can, and that RL may then have to push models further. He notes that open models use no more than about
  36 trillion pretraining tokens, and that fully synthetic pretraining is possible but not recommended, because the web's diversity is its strength (≈50:33–51:20).
