# Lecture 3 — Retrieval-Augmented Generation (RAG + Agents)

**Lecturer:** Diyi Yang · Wed Sep 30, 2026 ·
[video](https://www.youtube.com/watch?v=psLc-46GqY0) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) ·
[slide text](../raw/slides/03-retrieval-augmented-generation.md) ·
[transcript](../raw/transcripts/03-retrieval-augmented-generation.md)

This lecture takes one component, retrieval, from the classic RAG paper to agents that decide for themselves when to
search. Its stated objective is to learn "how the RAG pipeline is built and where it breaks, what to index, and how to search
it" (slide 9), and Yang says it is related to homework 1 (≈6:20). It opens with advice on the course project, which is on the
[course logistics](course-logistics.md) page.

Slide numbers here are the ones printed on the slides. The deck has no slide 21, so from slide 22 on the PDF page is one lower
than the slide number.

## Why retrieve

Ask a model which office hour is least crowded and it guesses: "midweek hours are usually quietest." Give it the queue log and it
answers from evidence: Thursday at 9am has about 3 students waiting, while Tuesday at 4pm averages 14 (slide 10, ≈6:20–7:06). Both answers are fluent;
only the second can be checked.

The design principle is to stop asking the model to memorize everything and give it relevant content just in time (slide 11, ≈7:52).
Two advantages follow. The system is **dynamic**: when facts change you update the index, not the weights. It is
**interpretable**: the answer can point to the documents it came from.

Yang starts from a classic setup. Earlier work on open-domain question answering already used a *retriever* to narrow millions of documents to a few
passages and a *reader* to extract the answer (slides 12–13, ≈8:41–9:27). In the notation of slide 13, the retriever maps a collection
$\mathcal{D}$ and a question $Q$ to passages $P_1, \ldots, P_K$, and the reader maps $Q$ and those passages to an answer $A$.

![Slide 12 — Retrieval Often Used in Open-Domain QA](../raw/images/03-retrieval-augmented-generation/slide-12.jpg)

*Lecture 3, slide 12: The older two-stage setup: a retriever finds Wikipedia articles, and a reader extracts the answer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## The RAG model

RAG (Lewis et al.) joins the two parts and trains them end to end (slides 14–19, ≈10:58). For a query $x$, a retriever $p(z|x)$ scores
passages $z$, and a generator $p(y|x,z)$ writes the answer $y$. The answer's probability sums over the top-K passages:

$$p(y|x) \approx \sum_{z \in \text{top-}K} p(z|x) p(y|x,z)$$

![Slide 14 — Retrieval Augmented Generation (RAG)](../raw/images/03-retrieval-augmented-generation/slide-14.jpg)

*Lecture 3, slide 14: The query is encoded and matched against the document index; the generator then writes from the retrieved documents. The dashed arrow is the training signal. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Each passage's answer is weighted by how likely the retriever rates that passage (slide 16). **RAG-Sequence** uses one passage for the whole
answer; **RAG-Token** can switch passage at every token (≈14:11). Both parts are trained jointly to minimize the negative marginal log-likelihood
(slide 17). The gradient reaches the generator and the query encoder, but the document index stays frozen because it is huge (≈11:48).

The original retriever is DPR, two BERT encoders whose inner product is the score (slide 18, ≈14:57), and the generator shown is BART, which simply
receives the question and passage concatenated; any encoder-decoder would do (slide 19). Yang points out that because the passage is just extra text, the same idea
carries over to modern LLMs as a prompt (≈16:34).

RAG beat the closed-book and earlier open-book systems on three of the four question-answering sets; on TriviaQA the slide prints two scores without explaining them: on the first, DPR's 57.9 is above RAG's best, 56.8; on the second, RAG's 68.0 is above T5's 60.5 (slide 20). Yang adds that today's models score much higher on these datasets (≈17:24). In a human comparison
on Jeopardy question generation, RAG was judged more factual than BART in 42.7% of cases and BART more factual in 7.1%.

Later systems add stages (slide 22, ≈18:10). *Advanced RAG* puts query routing, rewriting and expansion before retrieval, and reranking,
summarizing and fusion after it. *Modular RAG* treats every step as a module to compose into patterns.

![Slide 22 — Different Variants of RAG](../raw/images/03-retrieval-augmented-generation/slide-22.jpg)

*Lecture 3, slide 22: Naive RAG (left), with stages added before and after retrieval (middle), and as modules composed into patterns (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## Indexing: what one vector stands for

An embedding can cover a word, a token in context, a passage, an image or a graph node (slide 24, ≈23:39). For RAG the usual unit is a **chunk**, and the
question of this section is how to make sure that each chunk carries enough context to be found.

Chunks that are too small carry no context, and chunks that are too large average many topics together. A typical setting is 100–500 tokens with 10–20%
overlap (slide 25, ≈26:01–26:48). Slide 26 shows the same grading policy split three ways, where a plain fixed-size split separates "due Week 6, Thursday" from
"11:59pm". The lecture then covers four techniques that go beyond isolated chunks:

- **Contextual retrieval** has an LLM write a short context for each chunk before indexing (slides 27–30, ≈29:11).
- **Late chunking** embeds the whole document first and splits afterwards (slides 31–32, ≈33:51).
- **RAPTOR** builds a tree of summaries, so that a thematic question can match a higher-level node (slides 33–34, ≈36:15).
- **GraphRAG** builds a knowledge graph and summarizes its communities, for questions no single passage or document answers (slides 35–36, ≈38:31).

![Slide 25 — Chunking: Basic Unit in Retrieval](../raw/images/03-retrieval-augmented-generation/slide-25.jpg)

*Lecture 3, slide 25: A document is divided into sections and then chunks. The bullets give typical sizes and overlap. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 28 — Contextual Retrieval](../raw/images/03-retrieval-augmented-generation/slide-28.jpg)

*Lecture 3, slide 28: Every chunk is given a short written context before it is embedded and indexed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 30 — Contextual Embeddings Reduced Retrieval Failure Rate](../raw/images/03-retrieval-augmented-generation/slide-30.png)

*Lecture 3, slide 30: Failed retrievals fall from 5.7% to 2.9% with context and BM25 together. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 33 — Hierarchical/Tree-Structured Indexing: RAPTOR](../raw/images/03-retrieval-augmented-generation/slide-33.jpg)

*Lecture 3, slide 33: Chunks are clustered, summarized and embedded again, layer by layer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 35 — GraphRAG: query-focused over LLM-built graph](../raw/images/03-retrieval-augmented-generation/slide-35.jpg)

*Lecture 3, slide 35: Purple steps happen at indexing time, green ones at query time. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

These, with their results, are on [chunking and indexing](chunking-and-indexing.md). Yang's view is that the elaborate versions
exist for higher-level questions, and that many large-scale question-answering systems still prefer the earlier, simpler techniques because they are fast and cover
the majority of questions (≈40:50–41:39).

Searching the vectors is a separate problem. Exact search costs $O(N \cdot d)$ per query for $N$ vectors of dimension $d$, so systems use approximate
search: IVF, product quantization, or **HNSW**, a layered graph searched from a sparse top layer downward in about $\log N$ hops
(slides 37–39, ≈44:47–47:54). See [retrievers](retrievers.md#searching-the-vectors).

![Slide 38 — HNSW (Hierarchical Navigable Small World)](../raw/images/03-retrieval-augmented-generation/slide-38.jpg)

*Lecture 3, slide 38: The search starts in the sparse top layer and drops down as it gets closer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 39 — HNSW: How the graph is built (backup)](../raw/images/03-retrieval-augmented-generation/slide-39.jpg)

*Lecture 3, slide 39: Inserting the green element: links to its nearest neighbors, plus one long link to the other cluster. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## Retrieval: how to score a match

- **BM25** (slides 42–43, ≈48:40) scores word overlap, weighting rare words more and letting repeated words saturate. It dates from the 1990s, needs no
  training, and is still the baseline.
- **DPR** (slides 44–45, ≈52:35) encodes question and passage separately and compares vectors. Passages are encoded offline. It is trained with a
  contrastive loss, and the hard negatives come from BM25.
- **Hybrid search** (slide 50, ≈1:00:21) runs both, because they fail differently: BM25 misses paraphrases and dense retrieval misses rare literals such as
  product IDs. Reciprocal rank fusion merges the two lists by position.
- **Cross-encoders** (slide 51, ≈1:02:43) read query and passage together. Nothing can be precomputed, so they are used to rerank: slide 55 credits
  them with accuracy on a shortlist and says they cannot scan a corpus.
- **ColBERT** (slides 52–54, ≈1:05:49) keeps one vector per token and compares them only at scoring time. Yang places it "somewhere in the middle" between the two (≈1:05:02).

![Slide 44 — DPR: dense passage retrieval](../raw/images/03-retrieval-augmented-generation/slide-44.png)

*Lecture 3, slide 44: Passages are encoded once, offline; only the query is encoded online. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 52 — Late Interaction: Score Tokens, Not Documents](../raw/images/03-retrieval-augmented-generation/slide-52.jpg)

*Lecture 3, slide 52: Four ways of matching a query with a document; the last is ColBERT's late interaction. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

DPR beats BM25 on four of five datasets, the exception being SQuAD (slide 48), and about 1,000 training pairs are enough to beat BM25 (slide 49,
≈59:30). Yang calls that DPR "much better", but on the slide's chart its lead is about 5 points when 5 passages are retrieved and is gone by 100. Slide 49 also says
that DPR "beats ORQA and REALM end to end". The slide's own table supports that on Natural Questions. On WebQuestions and TREC, DPR trained on a single dataset scores
below both, and only DPR trained on several datasets scores above them.

![Slide 49 — 1,000 QA pairs are enough to beat BM25](../raw/images/03-retrieval-augmented-generation/slide-49.jpg)

*Lecture 3, slide 49: Left: DPR accuracy by number of training examples, against BM25 in blue. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Slide 55 is the summary to remember:

| Retriever | Precomputed offline | Query latency | Wins on | Breaks on |
| --- | --- | --- | --- | --- |
| BM25 | inverted index | 62 ms | exact terms: IDs, names, error codes | paraphrase, synonyms |
| DPR | one vector per passage | tens of ms | semantic match at corpus scale | rare literals; needs labeled pairs |
| ColBERT | one vector per token | 458 ms end to end | token-level evidence at scale | index size |
| Cross-encoder | nothing | 10,700 ms per 1k passages | accuracy on a shortlist | cannot scan a corpus |

Formulas and trade-offs are on [retrievers](retrievers.md), and Hit@k, nDCG@k, MRR@k and Recall@k (slides 46–47, ≈55:42) on
[retrieval metrics](retrieval-metrics.md).

## Agentic RAG

Everything so far "answers one question well", but none of it decides *whether* to retrieve, *what* to ask, or *when to stop*
(slide 57, ≈1:08:06–1:08:57). Agentic RAG makes retrieval an action the agent takes. The lecture shows three systems: **Self-RAG**, which trains one model to
retrieve, critique and generate (slide 58); **CRAG**, which adds a separate evaluator between retriever and generator (slide 59); and **Search-R1**, which learns the
whole search policy with reinforcement learning (slides 60–62). See [agentic RAG](agentic-rag.md).

![Slide 58 — Self-RAG: Self-reflective RAG (Asai et al., 2024)](../raw/images/03-retrieval-augmented-generation/slide-58.jpg)

*Lecture 3, slide 58: One question worked through: retrieve, generate a segment per passage, critique, keep the best. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 59 — CRAG: a critic grades the retrieval (Yan et al., 2024)](../raw/images/03-retrieval-augmented-generation/slide-59.jpg)

*Lecture 3, slide 59: The evaluator's verdict decides whether to refine, to search the web, or both. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 61 — Search-R1: learn the search policy with RL (Jin et al., 2025)](../raw/images/03-retrieval-augmented-generation/slide-61.jpg)

*Lecture 3, slide 61: Ordinary PPO and GRPO loops, with a search engine added to the rollout. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## How RAG fails

Slide 64 groups the failures into three (≈1:14:28):

| Side | Failure |
| --- | --- |
| Retrieval | *Recall ceiling*: missing evidence limits the agent. *Stale index*: embeddings are out of date. *Permission leak*: it uses content it should not access. |
| Reader | *Lost in the middle*: position bias. *Distraction*: similar but irrelevant content. *Evidence conflict*: sources disagree. |
| Loop | *Compounding error*: an early mistake affects later decisions. *No stopping rule*. *Prompt injection*: retrieved text steers the agent. |

On the last of these Yang asks what happens if bad actors add something to the documents you search, and so attack the entire pipeline (≈1:16:00). See
[agent reliability and safety](reliability-and-safety.md).

## Questions from the room

- *When a method like RAG is proposed, is its speed compared too?* Yang calls it a key difference between methods. A document index can be built offline, while a model that must see query and document
  together cannot be precomputed (≈20:31–21:19).
- *Is RAG already built into frontier models?* For general internet search, Yang thinks many models have supported it since GPT-4. For private data, such as a company's own
  database, the model cannot know the content, so RAG still applies, with any frontier model (≈21:19–22:05).
- *Is BERT still used inside the retriever?* It is only an example here. Yang says BERT "now is viewed as very historical" and that the field has changed
  dramatically (≈22:53).
- *Do the more complex structures make very specific questions harder to answer?* Yang answers a slightly different question, why such structures are needed:
  single chunks are very localized, and some answers need several chunks or many documents. They are designed for higher-level questions "rather than exact answer
  match" (≈40:05–41:39).
- *Does a very cheap LLM hurt contextual retrieval?* The model has to be somewhat capable but need not be state of the art. Yang describes a trade-off between
  retrieval quality and the LLM's cost or speed, and says the models people use are in general small but capable (≈43:14).
- *Can errors be magnified along the pipeline, and is there a way to check against the source?* Yang calls this one of RAG's limitations: if the first retrieval is
  wrong, there is no way to get a good answer. Agentic RAG adds steps such as self-reflection and critique against it, but "in practice, this is still a concern"
  (≈44:01–44:47).
- *Does the dot product return the index of the passages?* Usually yes. The index is then used to look up the embeddings that were computed offline (≈1:01:08–1:01:55).
