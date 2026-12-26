# Retrieval metrics: Hit@k, nDCG@k, MRR@k, Recall@k

**Covered so far in:** [lecture 3](03-retrieval-augmented-generation.md), 55:42–58:45. Slide numbers are lecture 3's printed numbers.

Each metric looks at the top $k$ results for every query $q$ in a set $Q$ and averages. They differ in what they reward. Throughout, $R_q$ is the set of passages relevant to $q$, and $\text{Top}_ k(q)$ is the set of passages retrieved.

## Did we find anything? Hit@k and Failed@k

$$\text{Hit@}k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[R_q \cap \text{Top}_ k(q) \neq \emptyset\right]$$

The indicator is 1 if at least one relevant passage is in the top $k$. Its position there does not matter (slide 46, ≈55:42). $\text{Failed@}k = 1 - \text{Hit@}k$ is the share of queries with nothing relevant, which is the metric used for [contextual retrieval](chunking-and-indexing.md#contextual-retrieval).

## Did we find everything? Recall@k

$$\text{Recall@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{\left|R_q \cap \text{Top}_ k(q)\right|}{\left|R_q\right|}$$

This is the fraction of all relevant passages that were found in the top $k$ (slide 47, ≈57:59).

## How soon was the first one? MRR@k

$$\text{MRR@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{1}{\text{rank}_ q}$$

Here $\text{rank}_ q$ is the position of the first relevant passage, and the query counts as 0 if there is none in the top $k$ (slide 47, ≈57:59). Only the first hit counts.

## Is the whole order good? nDCG@k

$$\text{DCG}_ q\text{@}k = \sum_{i=1}^{k} \frac{\text{rel}_ {q,i}}{\log_2(i+1)} \qquad \text{nDCG@}k = \frac{1}{|Q|} \sum_{q \in Q} \frac{\text{DCG}_ q\text{@}k}{\text{IDCG}_ q\text{@}k}$$

Each result contributes its relevance $\text{rel}_ {q,i}$, discounted by its position $i$. The sum is divided by $\text{IDCG}$, the value an ideal ranking would get, so a perfect order scores 1 (slide 46, ≈56:28–57:14). Its formula takes a relevance value for each position, where the other three only ask whether a passage is in $R_q$.
