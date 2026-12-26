# Agentic RAG: Self-RAG, CRAG and Search-R1

**Covered so far in:** [lecture 3](03-retrieval-augmented-generation.md), 1:08:06–1:16:00. Slide numbers are lecture 3's printed numbers.

The RAG pipeline so far answers one question well, but it cannot decide whether to retrieve, what to ask, or when to stop (≈1:08:06). In agentic RAG, retrieval becomes **an action the agent takes**, which means it makes three decisions (slide 57, ≈1:08:57):

1. Retrieve, or answer directly?
2. What query to issue?
3. Is the result good enough to stop?

The three systems below differ in where they put the decision-making.

## Self-RAG: train it into the generator

One model learns to retrieve, critique and generate, by emitting special *reflection tokens* along with its text (slide 58, ≈1:08:57–1:10:30). For "How did US states get their names?":

1. **Retrieve on demand.** The model starts writing and emits a `Retrieve` token when it decides it needs evidence.
2. **Generate in parallel.** It writes one candidate segment for each retrieved passage.
3. **Critique.** It marks whether each passage is relevant and whether the segment is supported, ranks the candidates, keeps the best and continues.

![Slide 58 — Self-RAG: Self-reflective RAG (Asai et al., 2024)](../raw/images/03-retrieval-augmented-generation/slide-58.jpg)

*Lecture 3, slide 58: One question worked through: retrieve, generate a segment per passage, critique, keep the best. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

This builds decisions 1 and 3 into the generator. The cost is a training pipeline with labeled critiques (≈1:10:30).

## CRAG: add a separate judge

CRAG leaves the generator alone and puts a lightweight **retrieval evaluator** between it and the retriever (slide 59, ≈1:10:30). The evaluator's confidence triggers one of three actions:

- **Correct**: refine the documents by splitting them into strips and filtering out the irrelevant ones.
- **Incorrect**: discard them, rewrite the query and search the web.
- **Ambiguous**: do both.

![Slide 59 — CRAG: a critic grades the retrieval (Yan et al., 2024)](../raw/images/03-retrieval-augmented-generation/slide-59.jpg)

*Lecture 3, slide 59: The evaluator's verdict decides whether to refine, to search the web, or both. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

It handles decision 3 and can be plugged into any RAG system without touching the generator (≈1:11:18).

## Search-R1: learn the whole policy

Search-R1 does not design the loop by hand. It trains the model with reinforcement learning to reason and search in turns (slides 60–62, ≈1:11:18–1:13:40). In the example, "Who is older, Jed Hoyer or John William Henry II?", the model thinks, searches for both, searches for one, searches again for a birth year, and answers. Nobody wrote that plan, and Yang recalls the difference between [workflows and agents](workflows-vs-agents.md) here (≈1:12:05).

![Slide 60 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../raw/images/03-retrieval-augmented-generation/slide-60.jpg)

*Lecture 3, slide 60: A real trajectory: three searches, each prompted by what was still missing. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 61 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../raw/images/03-retrieval-augmented-generation/slide-61.jpg)

*Lecture 3, slide 61: Ordinary PPO and GRPO loops, with a search engine added to the rollout. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 62 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../raw/images/03-retrieval-augmented-generation/slide-62.jpg)

*Lecture 3, slide 62: Results on six datasets (left); response length, searches and reward during training (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Training is ordinary [PPO or GRPO](ppo-and-grpo.md) with one addition: when the model writes a search query during a rollout, the search engine runs and the results are put into the context (≈1:12:55). The reward looks only at whether the final answer is right (≈1:13:40).

With Qwen2.5-7B, one of the two Search-R1 versions has the best score on each of the six datasets in slide 62. On HotpotQA the base version scores 0.433 against 0.299 for standard RAG. During training the number of searches per question rises from about 1.4 to about 1.9 as the reward improves (read off a chart): the model learns to search more.

One caution about the printed trace: the final step states a birth date for Jed Hoyer that does not appear in the excerpts shown. Yang notes that retrieved passages are truncated on the slide, so the trace does not show everything the model saw (≈1:12:55).

## Side by side

| System | Where the decisions are made | What it costs |
| --- | --- | --- |
| Self-RAG | inside the generator, through reflection tokens | training with critique labels |
| CRAG | in a separate evaluator | a small extra model; the generator is untouched |
| Search-R1 | in a policy learned with RL | an RL run with a search engine in the loop |

## New ways to fail

A loop adds its own failure modes to those of retrieval (slide 64, ≈1:15:13–1:16:00): **compounding error**, where an early mistake affects later decisions; **no stopping rule**; and **prompt injection**, where retrieved text steers the agent. The retrieval-side and reader-side failures are listed in [lecture 3](03-retrieval-augmented-generation.md#how-rag-fails), and the security side is on [agent reliability and safety](reliability-and-safety.md).
