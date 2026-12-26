# Chunking and indexing for retrieval

**Covered so far in:** [lecture 3](03-retrieval-augmented-generation.md), 23:39–44:47. Slide numbers are lecture 3's printed numbers.

Before anything can be retrieved, documents have to be cut into units and each unit turned into something searchable. The lecture's thread through this section is that a chunk taken out of its document loses meaning, and each technique below puts some of it back.

## What an embedding covers

One vector can stand for a word type (word2vec), a token in context (BERT), a whole passage (Sentence-BERT, DPR, E5), an image or text in a shared space (CLIP), or a node or relation in a graph (slide 24). Retrieval usually needs one fixed-size vector per chunk and a similarity measure. Cosine similarity or an inner product is the common, simple choice (≈26:01).

## Basic chunking

The simplest approach is **fixed-size** chunks of, for example, 100–500 tokens (slide 25, ≈26:01). If they are too small, the vector has no context. If they are too large, it averages many topics. An overlap of 10–20% keeps sentences from being lost at the boundaries (≈26:48).

![Slide 25 — Chunking: Basic Unit in Retrieval](../raw/images/03-retrieval-augmented-generation/slide-25.jpg)

*Lecture 3, slide 25: A document is divided into sections and then chunks. The bullets give typical sizes and overlap. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Slide 26 shows why the boundary matters. The policy "due Week 6, Thursday 11:59pm" split at 50 tokens puts "Thursday" in one chunk and "11:59pm" in the next, so neither chunk holds the whole deadline. Overlap repairs this, and splitting on headings keeps the whole policy together.

The alternatives are **semantic** chunking at sentence or section boundaries, **context-enriched** chunks that carry metadata or summaries, and **AI-driven** chunking, where an LLM finds the natural breaks (≈27:36).

## Contextual retrieval

A chunk may be the right one and still not say what it is about. "The company's revenue grew by 3% over the previous quarter" answers a question about ACME Corp in Q2 2023, but names neither the company nor the quarter (slide 27, ≈29:11).

Contextual retrieval, proposed by Anthropic, gives an LLM the whole document and one chunk, and asks for a short context that situates the chunk (slides 28–29, ≈30:44–32:17). The resulting 50–100 tokens are prepended, and the enriched chunk is indexed twice: as an embedding for meaning and in a keyword index (TF-IDF or BM25) for exact terms.

![Slide 28 — Contextual Retrieval](../raw/images/03-retrieval-augmented-generation/slide-28.jpg)

*Lecture 3, slide 28: Every chunk is given a short written context before it is embedded and indexed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

The failure rate is the share of queries for which the top 20 results contain nothing relevant (slide 30, ≈33:04):

| Indexing | Failed retrievals @20 |
| --- | --- |
| Embedding | 5.7% |
| Embedding + BM25 | 5.0% |
| Contextual embedding | 3.7% |
| Contextual embedding + contextual BM25 | 2.9% |

![Slide 30 — Contextual Embeddings Reduced Retrieval Failure Rate](../raw/images/03-retrieval-augmented-generation/slide-30.png)

*Lecture 3, slide 30: Failed retrievals fall from 5.7% to 2.9% with context and BM25 together. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

The price is an LLM call for every chunk, which Yang calls quite expensive (≈31:30–32:17). The model needs to be somewhat capable but not state of the art; in general people use small, capable ones (≈43:14).

## Late chunking

Late chunking gets context without an LLM call (slide 31, ≈33:51). Naive chunking splits first and embeds each piece alone. Late chunking runs the *whole* document through a long-context embedding model, so that every token vector already reflects its surroundings, and then averages the token vectors within each chunk.

![Slide 31 — Late Chunking](../raw/images/03-retrieval-augmented-generation/slide-31.jpg)

*Lecture 3, slide 31: Naive chunking splits first (left); late chunking embeds the whole document first (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

It beats naive chunking on average in slide 32's table, 54.0 against 52.2 with 256-token chunks. The gain is largest when chunks are small, since a small chunk has the most to gain from the document around it (≈35:26–36:15). On QMSum it is about 63 against 34 at 8 tokens per chunk, and about 55 against 51 at 512 (nDCG@10, read off a chart).

![Slide 32 — Retrieval Results with Long Late Chunking for Different Chunk Sizes](../raw/images/03-retrieval-augmented-generation/slide-32.jpg)

*Lecture 3, slide 32: Naive (blue) and late (green) chunking: the gap is widest for small chunks. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## RAPTOR: a tree of summaries

Some answers are spread over a document and no single chunk holds them (slide 33, ≈36:15). RAPTOR builds a tree from the bottom up: embed the chunks, cluster them, have an LLM summarize each cluster, embed the summaries, and repeat. Search covers all levels, so a detailed question can match a leaf and a thematic one a summary.

![Slide 33 — Hierarchical/Tree-Structured Indexing: RAPTOR](../raw/images/03-retrieval-augmented-generation/slide-33.jpg)

*Lecture 3, slide 33: Chunks are clustered, summarized and embedded again, layer by layer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

On the story of Cinderella, for "how did she find a happy ending?" DPR returns only leaf chunks, while RAPTOR selects summary nodes higher up (slide 34, ≈37:46). RAPTOR's selection usually already contains DPR's, directly or inside a summary.

![Slide 34 — Hierarchical/Tree-Structured Indexing: RAPTOR](../raw/images/03-retrieval-augmented-generation/slide-34.jpg)

*Lecture 3, slide 34: Outlined boxes are RAPTOR's selections; arrows are the leaves DPR retrieves. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## GraphRAG: a graph across documents

Some questions belong to no single document, such as how the public perceives a topic (≈40:50). GraphRAG works at two times (slide 35, ≈38:31–39:17):

- **Indexing**: an LLM extracts entities and relationships from the chunks, these form a knowledge graph, a community-detection algorithm finds clusters, and each cluster is summarized.
- **Query**: each community summary produces a partial answer, and these are merged into a global answer.

![Slide 35 — GraphRAG: query-focused over LLM-built graph](../raw/images/03-retrieval-augmented-generation/slide-35.jpg)

*Lecture 3, slide 35: Purple steps happen at indexing time, green ones at query time. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

Asked how to choose which communities to consult, Yang suggests scoring their relevance to the question and combining the partial answers of several (≈42:26). The same approach extends to other data with graph structure: molecules, social networks, citation networks (slide 36, ≈39:17–40:05).

![Slide 36 — GraphRAG: More Variants](../raw/images/03-retrieval-augmented-generation/slide-36.jpg)

*Lecture 3, slide 36: The same pipeline in the middle, for text and images (left) and for graph-structured data (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)*

## Which one to use

The more sophisticated structures are designed for higher-level questions rather than exact answer matches, and chunking methods differ in cost. Yang's practical note is that many large question-answering systems still prefer the earlier techniques, which are fast and cover the majority of questions (≈41:39).
