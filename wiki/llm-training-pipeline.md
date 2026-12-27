# The LLM training pipeline

**Covered in:** [lecture 2](02-llms-for-builders.md), 35:57–52:07. Slide numbers are lecture 2's. Fine-tuning, reinforcement learning and distillation *for agents* are in lecture 9: see [weight optimization](weight-optimization.md). What data agents are trained on is lecture 10's subject: see [trajectories and environments](trajectories-and-environments.md).

A model is trained in stages. From pretraining to midtraining, what changes is mostly the mix of data; post-training also brings in other methods, such as reinforcement learning. Asked where the line falls, Ryan calls it a matter of "vibes" and passes on how people have described it to him: in pretraining you do not really know what is in your data, in midtraining you have some sense of it, and in post-training you know exactly what you are training on (≈52:07).

## The loss

At every position the model predicts a distribution over the vocabulary, and the data says which token came next. The **cross-entropy loss** for one position is (slide 100, ≈36:42)

$$L = -\sum_{i=1}^{V} y_i \log(p_i)$$

where $V$ is the vocabulary size, $p_i$ is the probability given to token $i$, and $y_i$ is 1 for the token that actually came next and 0 for all others. Only one term survives, so the loss is the negative log probability of the right token. In the example the model gave "how" a probability of 0.0124 after "The class was about", and the slide reports a loss of 1.907 (slide 99). That number uses a base-10 logarithm, which the slide does not say.

![Slide 100 — Cross Entropy Loss](../raw/images/02-llms-for-builders/slide-100.jpg)

*Lecture 2, slide 100: Cross-entropy: the blue term is 1 only for the token that is really in the data, so only its log probability counts. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Pretraining: filter the web

The pipeline goes from HTML to text extraction, language identification, rule-based filters, a model-based quality filter and deduplication (slide 102, ≈38:13). DCLM, an open effort, shows how much is thrown away: of its Common Crawl documents, 19.9% survive heuristic cleaning, 13.7% survive deduplication, and 1.4% survive the quality filter (slide 103). The English filter alone removes about half. What is left is still strange: the lecture's samples include a forum post, an article about the Culinary Institute of America and documentation for a programming function (≈40:31).

![Slide 102 — Data](../raw/images/02-llms-for-builders/slide-102.jpg)

*Lecture 2, slide 102: The filtering pipeline, from raw HTML on the left to the final training data on the right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 103 — Data](../raw/images/02-llms-for-builders/slide-103.jpg)

*Lecture 2, slide 103: Each band leaving the flow is a filter; 1.4% of the documents reach the end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Domain-specific sets follow the same pattern with other filters, as in Nemotron-CC-Math, a math corpus (slide 104, ≈40:31). The Pile adds academic papers, dialogue, books and code to web text (slide 106); Ryan thinks some of the books may since have been removed over copyright (≈41:17).

![Slide 104 — Data](../raw/images/02-llms-for-builders/slide-104.jpg)

*Lecture 2, slide 104: Building Nemotron-CC-Math from web pages about math. The pie chart shows which topics remain. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 106 — Data](../raw/images/02-llms-for-builders/slide-106.jpg)

*Lecture 2, slide 106: The Pile by source. Area is share: web text is green, academic text blue, books orange. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Data mixing** sets the proportions. Small proxy models are trained on different mixtures, a regression predicts performance from the mixture, and the prediction is optimized (slide 107, ≈42:03).

![Slide 107 — Data Mixing](../raw/images/02-llms-for-builders/slide-107.jpg)

*Lecture 2, slide 107: Small proxy models score sample mixtures, a regression learns to predict the score, and the prediction is optimized. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Midtraining: move toward the target

Midtraining shifts the mix toward what you care about, such as math or code (slides 108–111, ≈42:03). The open Marin project, for example, gives a little more weight to business software in its "cooldown" phase than in pretraining (≈42:50). In the slide's heatmap the gain is in the top quality band (slide 109).

![Slide 109 — Change your data mix to be focused more on your target domains (math, code, etc)](../raw/images/02-llms-for-builders/slide-109.jpg)

*Lecture 2, slide 109: Data weights in pretraining (left) and cooldown (right). The darkest cell is top-quality business software, in cooldown. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 110 — Mixing in more of your target domain data into “pretraining” tends to help](../raw/images/02-llms-for-builders/slide-110.jpg)

*Lecture 2, slide 110: Blue is loss on the domain, orange is general loss. Solid lines had domain data mixed into pretraining. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 111 — Midtraining versus standard fine-tuning](../raw/images/02-llms-for-builders/slide-111.jpg)

*Lecture 2, slide 111: Standard fine-tuning (dashed) crosses a region of poor gradient alignment; midtraining (white) goes around it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The evidence shown is a comparison between a model with domain data mixed into pretraining and a general model, both then fine-tuned on that domain (slide 110). The specialized one reaches a lower domain loss, and its *general* loss also rises less during fine-tuning (≈42:50). The advice is that if you know what you will fine-tune for, mix a little of it in early (≈43:36). Slide 111 gives the intuition: midtraining can bridge the gap between the pretrained model and the target, by a route on which the gradients stay aligned.

## Post-training

**Instruction fine-tuning** trains on instruction and response pairs written the way the model should answer (slide 113, ≈43:36–44:23).

![Slide 113 — Instruction Finetuning](../raw/images/02-llms-for-builders/slide-113.jpg)

*Lecture 2, slide 113: Instruction and answer pairs used for fine-tuning (above the line), and an unseen task at inference (below). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Learning from human preferences**, as in InstructGPT, has three steps (slide 114, ≈44:23–45:08). Fine-tune on demonstrations; have people rank several outputs and train a reward model on the rankings; then use reinforcement learning to produce outputs the reward model likes. Slide 115 lists the problems (≈45:08–46:39). People are inconsistent: asked again weeks later, they may prefer the other answer. They disagree with each other. Optimizing for approval encourages sycophancy. And the labor has sometimes been ethically troubling, with low-paid workers reading disturbing content. Lecture 13 tells how this method developed and what it achieved: see [learning from human preferences](learning-from-human-preferences.md).

![Slide 114 — Learning from Human Preferences](../raw/images/02-llms-for-builders/slide-114.jpg)

*Lecture 2, slide 114: The three steps of InstructGPT: demonstrations, a reward model from rankings, then reinforcement learning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Reinforcement learning with verifiable rewards (RLVR)** replaces the judge with a check: unit tests, a formal proof, an exact match, or the state of a system (slide 116, ≈46:39). It is a good fit for math and code. The slide warns that the verifier has to be designed with care. How GRPO and PPO turn rewards into updates is on [PPO and GRPO](ppo-and-grpo.md).

![Slide 116 — Reinforcement Learning with Verifiable Rewards (RLVR)](../raw/images/02-llms-for-builders/slide-116.jpg)

*Lecture 2, slide 116: Checks that can serve as rewards (box), and GRPO, which scores a group of sampled outputs (below). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Training for agents: SWE-smith

Agents need environments, not just text. SWE-smith makes them from GitHub repositories (slide 117, ≈47:24). An agent tries to install the repository and run its tests; a developer writes a Dockerfile from that; then bugs are introduced automatically, for instance by editing functions or having an LLM undo a pull request. Each bug comes with a generated issue description and failing tests, so success can be verified. Lecture 10, by one of its authors, explains how the bugs are made and what they cost: see [building environments](building-training-environments.md#breaking-working-code-swe-smith).

![Slide 117 — Agent-Specific Training (E.g. SWE-Smith)](../raw/images/02-llms-for-builders/slide-117.jpg)

*Lecture 2, slide 117: From a real repository to coding tasks with tests that can verify the fix. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Training on solutions to these tasks brought SWE-agent-LM-32B to 40.2% on SWE-bench Verified with about 5,000 training examples (slide 118). Ryan thinks that the underlying Qwen 2.5 32B model started at "around like 9% or something like that" (≈48:13). Lecture 11 shows how the result depends on the [number of repositories](more-or-better-data.md#swe-smith-many-repositories-or-one).
