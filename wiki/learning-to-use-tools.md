# Learning to use tools: Toolformer, ToolkenGPT, ToolLLM and Gorilla

**Covered in:** [lecture 4](04-tool-use.md), 31:13–1:01:44. [Lecture 1](01-intro-to-agentic-systems.md) introduces Toolformer and Gorilla, 46:48–50:41. Slide numbers are lecture 4's.

These four systems *train* a model to call tools. Each has to answer the same questions: when to call, which tool, with which arguments, and where the training examples come from. They matter today for the ideas in them. For why practice has moved toward [describing tools at runtime](tool-interfaces-and-mcp.md), see the end of this page.

## Toolformer: keep the calls that help

Toolformer (Schick et al., 2023) writes calls inside the text, such as "400 (or [Calculator(400 / 1400) → 0.29] 29%) passed the test" (slide 23, ≈31:59). It has five tools: question answering, a calculator, a search engine, translation and a calendar (slide 24). Nobody labels where the calls belong. The model produces a dataset from ordinary text in three steps and is then fine-tuned on it (slide 25, ≈35:03).

![Slide 25 — Toolformer: Method](../raw/images/04-tool-use/slide-25.jpg)

*Lecture 4, slide 25: Sample candidate calls, execute them, and filter out those that do not help. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

**1. Sample.** For a text $\mathbf{x}$, find the positions $i$ where the model itself gives a high probability to starting an API call, given a prompt $P(\mathbf{x})$ that asks for calls (slide 26, ≈36:37):

$$p_i = p_M(\mathtt{\lt API \gt} \mid P(\mathbf{x}), x_{1:i-1})$$

Positions with $p_i$ above a threshold $\tau_s$ are kept, and several candidate calls $c_i^1, \ldots, c_i^m$ are sampled at each.

**2. Execute.** Every candidate is really run, by the external tool, giving results $r_i$ (slide 27, ≈37:24).

**3. Filter.** A call is useful if it makes the rest of the text easier to predict (slide 28, ≈38:10). With $\mathbf{z}$ as a prefix placed before the text, the loss on the tokens from position $i$ on is

$$L_i(\mathbf{z}) = -\sum_{j=i}^{n} w_{j-i} \cdot \log p_M(x_j \mid \mathbf{z}, x_{1:j-1})$$

where the weights $w$ shrink with distance, so tokens just after the call count most. Two versions are compared. $L_i^+$ has the call *and* its result as the prefix. $L_i^-$ is the better of two baselines, no call at all and the call without its result. The call is kept when

$$L_i^- - L_i^+ \geq \tau_f$$

for a threshold $\tau_f$.

**The example** (slide 29, ≈39:43). For "Pittsburgh is known as the Steel City", the loss on "the Steel City" is 2.5 with no call, 2.1 with an unexecuted question-answering call, and 0.8 with the call and its answer. The usefulness is $\min(2.5, 2.1) - 0.8 = 1.3$, so the call stays.

![Slide 29 — Toolformer: (3) Filter API Calls - Example](../raw/images/04-tool-use/slide-29.jpg)

*Lecture 4, slide 29: The same sentence scored three ways: no call, a call without its answer, and the executed call. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Slide 30 shows the score telling good calls from bad ones: 2.11 for looking up the date before "March 10", and −1.23 for a pointless question inserted in a sentence about "the last time".

**Results.** Toolformer, built on GPT-J (6B), beats GPT-3 (175B) on fact completion, math and temporal questions, for example 37.7 against 14.7 on math. It stays below GPT-3 on question answering, 31.0 against 39.3, and the multilingual score is the same with and without Toolformer, 11.0 (slide 31, ≈42:53). Slide 32 varies the size of the model: with tools disabled the same models do worse at the larger sizes, and the gain on math appears only from about 770M parameters up.

![Slide 31 — Toolformer Result on Diverse Tasks](../raw/images/04-tool-use/slide-31.png)

*Lecture 4, slide 31: Toolformer in dark blue, the same base model without it in light blue, and GPT-3 in orange. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## ToolkenGPT: a tool is a word

ToolkenGPT (Hao et al., 2024) gives each tool its own token, a *toolken*, and learns an embedding for it (slides 33–34, ≈45:12–47:35). The model's next-token distribution covers words and tools together:

$$P(t_i \mid t_{\lt i}) = \mathrm{softmax}([W_\nu; W_\tau] \cdot h_{i-1})$$

Here $h_{i-1}$ is the hidden state, $W_\nu$ holds the word embeddings and $W_\tau$ the toolken embeddings. When a toolken is predicted, ordinary generation pauses. A second prompt with examples of that tool gets the model to fill in the arguments, the tool runs, and its result is written back into the text.

![Slide 33 — View Tools as “Words”? Toolken GPT Hao et al., 2024](../raw/images/04-tool-use/slide-33.jpg)

*Lecture 4, slide 33: Predicting the toolken for square switches the model to tool mode, where it fills in the argument; the result, 256, returns to the text. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Only $W_\tau$ is trained (slide 35). The training text has the result tokens replaced: the first becomes the toolken and the rest are marked N/A and skipped by the loss. The examples can come from data with known tool calls or be synthetic.

The results (slide 36) show both the strength and the open problem. On FuncQA with one call needed, ToolkenGPT scores 0.73 against 0.57 for ReAct. When several calls are needed in sequence, it scores 0.15, and everything else is lower still. Yang gives two reasons: the number of possible sequences explodes, and examples of long tool sequences are rare in the data (≈49:10).

![Slide 36 — ToolkenGPT involving different numbers of tools](../raw/images/04-tool-use/slide-36.jpg)

*Lecture 4, slide 36: Right: accuracy as the number of tools grows to 234. Learned toolkens (blue) hold up; listing tools in the prompt (green) does not. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## ToolLLM: a large model writes the lessons

ToolLLM (Qin et al., 2023) reaches more than 16,000 APIs (slides 38–39, ≈50:44–53:07). APIs are collected from RapidAPI. ChatGPT is shown some of them and asked to invent a user request that would need them, then asked to solve that request, trying other tools when one fails. The requests and solutions form the **ToolBench** dataset, and LLaMA is fine-tuned on it to give ToolLLaMA. At inference, an API retriever first finds candidate APIs for the instruction and ToolLLaMA then works with those.

![Slide 39 — ToolLLM: Enable LLMs to Use 16k+ APIs](../raw/images/04-tool-use/slide-39.jpg)

*Lecture 4, slide 39: Left, building the data and training; right, in orange, inference with a retriever in front of the model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Yang calls this a modern kind of distillation, different from Geoff Hinton's: a small model is trained with SFT on how a capable model solved problems (≈53:53).

## Gorilla: many similar APIs, and a measure of hallucination

With many similar tools, models invent plausible calls. Asked for a speech-to-text API on Torch Hub, GPT-4 makes up arguments that do not exist and Claude picks the wrong library (slide 40, ≈56:14).

![Slide 40 — Arising Issue in Tool Use and Hallucination](../raw/images/04-tool-use/slide-40.jpg)

*Lecture 4, slide 40: The same request to three models. Red shading marks invented or wrong parts of the call. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Gorilla (Patil et al., 2023) collects 1,645 calls from HuggingFace, Torch Hub and TensorFlow Hub, has GPT-4 write instructions for them, and trains a 7B model on 16,450 pairs (slides 41–42, ≈57:02).

**Retrieval-aware training** (slide 43, ≈58:35). If the documentation in the training prompt is always right, the model learns to copy it, and a wrong document at test time gives a wrong call. Gorilla is trained with both correct and incorrect retrieved documentation, so that it learns when to ignore it.

**AST sub-tree matching** (slide 44, ≈59:22–1:00:57). Comparing calls as strings is too strict. Gorilla parses the call into a syntax tree and checks whether it is a sub-tree of a real API in the database. If it matches no API at all, the model *hallucinated* it. If it matches an API but the wrong one, that is an *error*, not a hallucination.

![Slide 44 — AST Sub-Tree Matching to measure hallucination](../raw/images/04-tool-use/slide-44.jpg)

*Lecture 4, slide 44: The generated call, left, is a path through the tree of real APIs, right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

Slide 45 plots accuracy against hallucination. With no retriever, Gorilla reaches about 72% accuracy with about 8% hallucination, and the general models are far from that corner: GPT-4 is at about 26% and 51%. With an oracle retriever GPT-3.5 matches Gorilla, at about 84% and 3%. (Values are read off the plot.)

![Slide 45 — Improved accuracy with reduced hallucination](../raw/images/04-tool-use/slide-45.jpg)

*Lecture 4, slide 45: Bottom row: up and to the left is better. The green star is Gorilla. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## The limit they share

All four put knowledge of the tools into something trained. When an API changes or a new one appears, the model or the embeddings must be trained again (slide 48, ≈1:02:30). [Standard tool interfaces](tool-interfaces-and-mcp.md) avoid that by describing tools at runtime.
