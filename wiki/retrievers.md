# Retrievers: BM25, DPR, hybrid search, cross-encoders and ColBERT

**Covered so far in:** [lecture 3](03-retrieval-augmented-generation.md), 44:47–1:08:06. Slide numbers are lecture 3's printed numbers. Metrics such as Hit@k and MRR are defined on [retrieval metrics](retrieval-metrics.md).

A retriever scores passages against a query and returns the best few. The designs below differ mainly in one respect: **how much can be computed before the query arrives?** Yang calls this the key difference (≈1:05:02–1:05:49).

## BM25: count words, wisely

BM25 dates from the 1990s, needs no training and no vectors, and remains the baseline in retriever papers (≈49:26). Yang adds that it is very hard to beat on exact terms (≈50:11). For a query $Q$ with terms $q_1, \ldots, q_n$ and a document $D$ (slide 42):

$$\text{score}(D,Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i,D) \cdot (k_1 + 1)}{f(q_i,D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

$$\text{IDF}(q_i) = \ln\left(\frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}\right)$$

Here $f(q_i, D)$ is how often the term occurs in $D$, $|D|$ is the document's length, $\text{avgdl}$ is the average length, $N$ is the number of documents, $n(q_i)$ is how many of them contain the term, and $k_1$ and $b$ are parameters.

Two ideas are at work (slide 43, ≈50:59–52:35):

- **IDF decides which words matter.** Rare terms score high. A term found in more than half of all documents gets a *negative* score with this formula.
- **Saturation stops one word from dominating.** Each repeat adds less than the one before. With a small $k_1$ the count is almost binary, present or absent. With a larger $k_1$ repeats keep earning credit for longer.

![Slide 43 — IDF Comparison and Term Frequency Saturation](../raw/images/03-retrieval-augmented-generation/slide-43.jpg)

*Lecture 3, slide 43: Left: IDF turns negative for terms in over half the documents. Right: repeats earn less and less credit. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## DPR: compare meanings as vectors

Dense passage retrieval uses two separate BERT encoders, $E_Q$ for questions and $E_P$ for passages (slide 44, ≈52:35–53:22). Passages are encoded offline and stored in a vector index. At query time only the question is encoded, and the score is the inner product

$$s(q, p) = E_Q(q)^T E_P(p)$$

![Slide 44 — DPR: dense passage retrieval](../raw/images/03-retrieval-augmented-generation/slide-44.png)

*Lecture 3, slide 44: Passages are encoded once, offline; only the query is encoded online. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Training pulls a question toward its correct passage $p^{+}$ and away from $n$ wrong ones $p^{-}$ with a contrastive loss (slide 45, ≈54:11):

$$\mathcal{L}_ i = -\log \frac{\exp\left(s(q_i, p_i^{+})\right)}{\exp\left(s(q_i, p_i^{+})\right) + \sum_{j=1}^{n} \exp\left(s(q_i, p_{i,j}^{-})\right)}$$

![Slide 45 — DPR: dense passage retrieval](../raw/images/03-retrieval-augmented-generation/slide-45.jpg)

*Lecture 3, slide 45: The contrastive loss at the top updates both encoders, along the red dashed arrows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

A key design question is where the wrong passages come from. The other passages in the same batch can serve (*in-batch negatives*). **Hard negatives** from BM25 share the question's words but do not contain the answer, and they are what teaches the model to go beyond word overlap (≈54:57).

**Results.** DPR beats BM25 on four of five datasets in top-20 accuracy, for example 78.4 against 59.1 on Natural Questions. SQuAD is the exception, at 63.2 against 68.8 (slide 48). Slide 49 shows that a DPR trained on 1,000 question–answer pairs is already ahead of BM25 when few passages are retrieved, about 48 against 43 at 5 passages; by 100 passages the two are level, and more training data widens the lead (values read off the chart). Yang describes the 1,000-pair model as "much better than BM25" (≈59:30), which is stronger than the chart shows.

![Slide 49 — 1,000 QA pairs are enough to beat BM25](../raw/images/03-retrieval-augmented-generation/slide-49.jpg)

*Lecture 3, slide 49: Left: DPR accuracy by number of training examples, against BM25 in blue. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## Hybrid search

The two fail in different ways. BM25 misses paraphrases. Dense retrieval misses rare literal strings such as error codes and product IDs. So run both and merge (slide 50, ≈1:00:21).

Their raw scores cannot easily be combined, so **reciprocal rank fusion** merges positions instead (≈1:01:08). For a set of retrievers $R$, with $\text{rank}_ r(d)$ the position of document $d$ in the list from retriever $r$, and $k$ a constant:

$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + \text{rank}_ r(d)} \qquad k = 60$$

It needs no tuning per corpus and works with any number of retrievers.

## Cross-encoders: accurate and slow

DPR is a **bi-encoder**: the query and the passage never see each other until the final dot product. A **cross-encoder** feeds both through one model with full attention between them (slide 51, ≈1:02:43). Nothing can be computed in advance, because the document and the query go in together (≈1:05:02). Its role is **reranking**: it is accurate on a shortlist and too slow to scan a corpus (slide 55).

![Slide 51 — Cross-Encoders and Reranking](../raw/images/03-retrieval-augmented-generation/slide-51.jpg)

*Lecture 3, slide 51: A bi-encoder scores two separate vectors (a); a cross-encoder reads both texts together (b). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## ColBERT: late interaction

ColBERT keeps the encoders separate, so passages can still be processed offline, but stores one vector *per token* instead of one per passage (slides 52–53, ≈1:05:49). At scoring time each query token finds its best match among the document's tokens, and these maxima are added up:

$$S_{q,d} = \sum_{i \in q} \max_{j} \mathbf{q}_ i \cdot \mathbf{d}_ j$$

This operation is called MaxSim. On MS MARCO, slide 54 reports an MRR@10 of 36.0 for ColBERT end to end at 458 ms, against 18.7 for BM25 at 62 ms. As a reranker it scores 34.9 in 61 ms, where BERT-base as a cross-encoder scores 36.0 (in the authors' training) in 10,700 ms.

![Slide 53 — General Architecture of ColBERT](../raw/images/03-retrieval-augmented-generation/slide-53.jpg)

*Lecture 3, slide 53: Each query token takes its best match among the document tokens, and the matches are summed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 52 — Late Interaction: Score Tokens, Not Documents](../raw/images/03-retrieval-augmented-generation/slide-52.jpg)

*Lecture 3, slide 52: Four ways of matching a query with a document; the last is ColBERT's late interaction. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## Choosing one

| Retriever | Computed offline | Query latency | Wins on | Breaks on |
| --- | --- | --- | --- | --- |
| BM25 | inverted index | 62 ms | exact terms | paraphrase, synonyms |
| DPR | one vector per passage | tens of ms | meaning, at corpus scale | rare literals; needs labeled pairs |
| ColBERT | one vector per token | 458 ms end to end | token-level evidence at scale | index size |
| Cross-encoder | nothing | 10,700 ms per 1k passages | accuracy on a shortlist | cannot scan a corpus |

(Slide 55, which notes that DPR's latency was measured on different hardware from the others.)

## Searching the vectors

Finding the nearest of $N$ vectors of dimension $d$ exactly means comparing with all of them, $O(N \cdot d)$ per query. **Approximate nearest neighbor** search gives up a little recall for a lot of speed (slide 37, ≈44:47–46:21):

- **Inverted file index (IVF)**: cluster the vectors and search only the clusters nearest the query.
- **Product quantization (PQ)**: compress each vector into a short code.
- **HNSW**: a layered graph.

HNSW puts every vector in the bottom layer and ever fewer in the layers above (slide 38, ≈46:21–47:06). A search starts at the top, moves greedily to whichever neighbor is closest to the query, and drops a layer when it can no longer improve. It takes about $\log N$ hops. To build it, vectors are inserted one at a time, each with a randomly chosen top layer; each is linked to its nearest neighbors, plus an extra link toward another cluster so that the greedy walk does not get trapped (slide 39, ≈47:54).

![Slide 38 — HNSW (Hierarchical Navigable Small World)](../raw/images/03-retrieval-augmented-generation/slide-38.jpg)

*Lecture 3, slide 38: The search starts in the sparse top layer and drops down as it gets closer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

![Slide 39 — HNSW: How the graph is built (backup)](../raw/images/03-retrieval-augmented-generation/slide-39.jpg)

*Lecture 3, slide 39: Inserting the green element: links to its nearest neighbors, plus one long link to the other cluster. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*
