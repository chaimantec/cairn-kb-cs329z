# The LLM training pipeline

**Covered so far in:** [lecture 2](02-llms-for-builders.md), 35:57–52:07. Slide numbers are lecture 2's.

A model is trained in stages, and what changes from stage to stage is mostly the data. Ryan's informal summary is that in pretraining you do not really know what is in your data, in midtraining you have some sense of it, and in post-training you know exactly what you are training on (≈52:07).

## The loss

At every position the model predicts a distribution over the vocabulary, and the data says which token came next. The **cross-entropy loss** for one position is (slide 100, ≈36:42)

$$L = -\sum_{i=1}^{V} y_i \log(p_i)$$

where $V$ is the vocabulary size, $p_i$ is the probability given to token $i$, and $y_i$ is 1 for the token that actually came next and 0 for all others. Only one term survives, so the loss is the negative log probability of the right token. In the example the model gave "how" a probability of 0.0124 after "The class was about", and the slide reports a loss of 1.907 (slide 99). That number uses a base-10 logarithm, which the slide does not say.

![Slide 100 — Cross Entropy Loss](../raw/images/02-llms-for-builders/slide-100.jpg)

*Lecture 2, slide 100: Cross Entropy Loss. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Pretraining: filter the web

The usual pipeline goes from HTML to text extraction, language identification, rule-based filters, a model-based quality filter and deduplication (slide 102, ≈38:13). DCLM, an open effort, shows how much is thrown away: of its Common Crawl documents, 19.9% survive heuristic cleaning, 13.7% survive deduplication, and 1.4% survive the quality filter (slide 103). The English filter alone removes about half. What is left is still strange: the lecture's samples include a forum post, an article about the Culinary Institute of America and documentation for a programming function (≈40:31).

![Slide 102 — Data](../raw/images/02-llms-for-builders/slide-102.jpg)

*Lecture 2, slide 102: Data. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 103 — Data](../raw/images/02-llms-for-builders/slide-103.jpg)

*Lecture 2, slide 103: Each band leaving the flow is a filter; 1.4% of the documents reach the end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Domain-specific sets follow the same pattern with other filters, as in a math corpus built by Nemotron-CC-Math (slide 104). The Pile adds academic papers, dialogue, books and code to web text (slide 106).

![Slide 104 — Data](../raw/images/02-llms-for-builders/slide-104.jpg)

*Lecture 2, slide 104: Data. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 106 — Data](../raw/images/02-llms-for-builders/slide-106.jpg)

*Lecture 2, slide 106: Data. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Data mixing** sets the proportions. Small proxy models are trained on different mixtures, a regression predicts performance from the mixture, and the prediction is optimized (slide 107, ≈42:03).

![Slide 107 — Data Mixing](../raw/images/02-llms-for-builders/slide-107.jpg)

*Lecture 2, slide 107: Data Mixing. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Midtraining: move toward the target

Midtraining shifts the mix toward what you care about, such as math or code (slides 108–111, ≈42:03). The open Marin project, for example, gives more weight to business software in its "cooldown" phase than in pretraining.

![Slide 109 — Change your data mix to be focused more on your target domains (math, code, etc)](../raw/images/02-llms-for-builders/slide-109.jpg)

*Lecture 2, slide 109: Change your data mix to be focused more on your target domains (math, code, etc). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 110 — Mixing in more of your target domain data into “pretraining” tends to help](../raw/images/02-llms-for-builders/slide-110.jpg)

*Lecture 2, slide 110: Blue is loss on the domain, orange is general loss. Solid lines had domain data mixed into pretraining. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 111 — Midtraining versus standard fine-tuning](../raw/images/02-llms-for-builders/slide-111.jpg)

*Lecture 2, slide 111: Midtraining versus standard fine-tuning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The evidence shown is a comparison between a model with domain data mixed into pretraining and a general model, both then fine-tuned on that domain (slide 110). The specialized one reaches a lower domain loss, and its *general* loss also rises less during fine-tuning. The advice is that if you know what you will fine-tune for, mix some of it in early (≈43:36). Slide 111 gives the intuition: midtraining is a stopover that makes the path from pretrained to target model smoother.

## Post-training

**Instruction fine-tuning** trains on instruction and response pairs written the way the model should answer (slide 113, ≈43:36).

![Slide 113 — Instruction Finetuning](../raw/images/02-llms-for-builders/slide-113.jpg)

*Lecture 2, slide 113: Instruction Finetuning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Learning from human preferences**, as in InstructGPT, has three steps (slide 114, ≈44:23). Fine-tune on demonstrations; have people rank several outputs and train a reward model on the rankings; then use reinforcement learning to produce outputs the reward model likes. Slide 115 lists the problems (≈45:08–46:39). People are inconsistent: asked again weeks later, they may prefer the other answer. They disagree with each other. Optimizing for approval encourages sycophancy. And the labor has sometimes been ethically troubling, with low-paid workers reading disturbing content.

![Slide 114 — Learning from Human Preferences](../raw/images/02-llms-for-builders/slide-114.jpg)

*Lecture 2, slide 114: The three steps of InstructGPT: demonstrations, a reward model from rankings, then reinforcement learning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Reinforcement learning with verifiable rewards (RLVR)** replaces the judge with a check: unit tests, a formal proof, an exact match, or the final state of a system (slide 116, ≈46:39). It fits math and code, and it needs care, since the model is optimized against whatever the verifier actually tests.

![Slide 116 — Reinforcement Learning with Verifiable Rewards (RLVR)](../raw/images/02-llms-for-builders/slide-116.jpg)

*Lecture 2, slide 116: Reinforcement Learning with Verifiable Rewards (RLVR). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Training for agents: SWE-smith

Agents need environments, not just text. SWE-smith makes them from GitHub repositories (slide 117, ≈47:24). An agent tries to install the repository and run its tests; a developer writes a Dockerfile from that; then bugs are introduced automatically, for instance by editing functions or having an LLM undo a pull request. Each bug comes with a generated issue description and failing tests, so success can be verified.

![Slide 117 — Agent-Specific Training (E.g. SWE-Smith)](../raw/images/02-llms-for-builders/slide-117.jpg)

*Lecture 2, slide 117: From a real repository to thousands of verifiable coding tasks. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Training on solutions to these tasks brought SWE-agent-LM-32B to 40.2% on SWE-bench Verified with 5,000 training examples (slide 118). Ryan recalls that the underlying Qwen 2.5 32B model started at "around like 9% or something like that" (≈48:13).
