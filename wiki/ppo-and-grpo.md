# PPO and GRPO

**Covered in:** [lecture 9](09-optimization.md), 59:06–1:07:39. Slide numbers are lecture 9's. When to use reinforcement learning at all is on [weight optimization](weight-optimization.md#reinforcement-learning-learn-from-rewards). For PPO and GRPO with a search engine in the loop, see [Search-R1](agentic-rag.md) from lecture 3.

Reinforcement learning for a language model means: let the model write outputs, score them, and make the better outputs more likely. PPO and GRPO are two common methods among many. They differ mainly in how they judge whether an output was *better than expected*. That quantity is the **advantage**. GRPO comes from the DeepSeekMath paper, where, Ryan notes, this very influential method is buried on page 10 (≈59:06).

![Slide 83 — PPO and GRPO](../raw/images/09-optimization/slide-83.jpg)

*Lecture 9, slide 83: PPO (top) needs a value model for its advantages; GRPO (bottom) computes them from a group of outputs. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## PPO: an advantage for every token

PPO uses four models (slides 83–84, ≈59:52–1:01:24):

| Model | Trained? | Role |
| --- | --- | --- |
| **Policy** | yes | the model being optimized; writes the output |
| **Reference** | no | the original model; keeps the policy from drifting into strange behavior |
| **Reward** | no | gives one score for the whole output |
| **Value** | yes | estimates, for every token, how useful it was on the way to the answer; typically the same model as the policy, but made to output a score |

![Slide 84 — PPO, annotated](../raw/images/09-optimization/slide-84.jpg)

*Lecture 9, slide 84: Yellow models are trained and blue ones are frozen. The red labels say what is computed once per output and what is computed for every token. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

One step goes like this:

1. The policy writes an output $o$ for a prompt $q$.
2. The reward for the output and the per-token KL divergence from the reference model are combined into a reward $r$ for each token.
3. The value model gives a value $v$ for each token.
4. **Generalized advantage estimation (GAE)** turns $r$ and $v$ into an advantage $A$ for each token: how useful was this token compared with others the model could have written here?
5. Tokens with a positive advantage become more likely, and the others less likely.

This is expensive, for three reasons (slide 87, ≈1:01:24–1:02:57). Four models have to be kept in memory. Two of them are trained at every step. And several of the computations run over every token.

![Slide 87 — PPO: several per-token steps](../raw/images/09-optimization/slide-87.jpg)

*Lecture 9, slide 87: The three costs of PPO. The red boxes mark the steps that run for every token. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## GRPO: compare outputs with each other

GRPO drops the value model. The policy writes a *group* of outputs for the same prompt, each gets one reward, and each is judged against the others (slide 88, ≈1:02:10–1:03:45).

![Slide 88 — GRPO, annotated](../raw/images/09-optimization/slide-88.jpg)

*Lecture 9, slide 88: One prompt gives a group of outputs, each with its own reward, and the advantage comes from comparing them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

The advantage is a z-score (slide 92, ≈1:03:45–1:04:32):

$$\hat{A}_{i,t} = \frac{R_i - \mathrm{mean}(\lbrace R_1, \ldots, R_G \rbrace)}{\mathrm{std}(\lbrace R_1, \ldots, R_G \rbrace)}$$

Here $G$ is the number of outputs in the group and $R_i$ is the reward of output $i$. The value is the same for every token $t$ of that output. For example, take a coding task with ten unit tests, where the group passes four on average. An output that passes seven gets a positive advantage: how many standard deviations it is above the mean. If all outputs get the same reward, the advantage is zero and nothing is learned, which is why the [choice of tasks](selecting-training-tasks.md#learnable-the-model-must-sometimes-succeed) matters (lecture 11).

![Slide 92 — GRPO: Advantage Calculation](../raw/images/09-optimization/slide-92.jpg)

*Lecture 9, slide 92: The boxed part of the diagram replaces PPO's value model with simple arithmetic over the group. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

This answers all three costs (slides 89–91, ≈1:02:57–1:03:45). There are three models in memory, or two if the reward is a check such as unit tests and not a model. Only one is trained. And only the KL term is per token, with everything else per output.

| | PPO | GRPO |
| --- | --- | --- |
| Models in memory | 4 | 3 (the reward need not be a model) |
| Models trained | 2 | 1 |
| Advantage | per token, from a value model | per output, from the group |
| Per-token work | KL, value, advantage | KL only |

### The objective

The full expression looks frightening but splits into parts (slide 93, ≈1:04:32–1:06:53):

$$\mathcal{J}_{GRPO}(\theta) = \mathbb{E}\left[q \sim P(Q), \lbrace o_i \rbrace_{i=1}^{G} \sim \pi_{\theta_{old}}(O \vert q)\right] \frac{1}{G} \sum_{i=1}^{G} \frac{1}{\vert o_i \vert} \sum_{t=1}^{\vert o_i \vert} \left\lbrace \min\left[ \rho_{i,t} \hat{A}_{i,t}, \mathrm{clip}\left(\rho_{i,t}, 1-\varepsilon, 1+\varepsilon\right) \hat{A}_{i,t} \right] - \beta \mathbb{D}_ {KL}\left[\pi_\theta \Vert \pi_{ref}\right] \right\rbrace$$

$$\rho_{i,t} = \frac{\pi_\theta(o_{i,t} \vert q, o_{i,\lt t})}{\pi_{\theta_{old}}(o_{i,t} \vert q, o_{i,\lt t})}$$

(The slide writes the ratio out in full; $\rho_{i,t}$ is used here only to shorten the line.)

- **Expectation and averages.** Take a prompt $q$ from the dataset and a group of outputs $o_1, \ldots, o_G$ sampled for it. Average over the group, and over the tokens of each output.
- **Ratio** $\rho_{i,t}$. How likely is this token under the current policy $\pi_\theta$, compared with the old policy $\pi_{\theta_{old}}$? A value of 1 means no change, and above 1 means that training has made the token more likely.
- **Advantage** $\hat{A}_{i,t}$. How good was this output compared with the rest of the group?
- **Clip and min.** Limit how much one token can gain, so that the model is not pushed too far on a single very good run. The bounds are set by $\varepsilon$.
- **KL term.** Do not drift too far from the reference model $\pi_{ref}$. Its weight is $\beta$.

![Slide 93 — GRPO objective, annotated](../raw/images/09-optimization/slide-93.jpg)

*Lecture 9, slide 93: Each coloured outline matches one of the parts above. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*

## Which works better?

On a math task from the DeepSeek-R1 paper, GRPO does better than PPO (slide 95, ≈1:06:53–1:07:39), and it is simpler and cheaper to run. The size of the gap depends on PPO's setting $\lambda$: with $\lambda = 0.95$ PPO ends at about 0.50 accuracy, and with $\lambda = 1.0$ it stays close behind GRPO, peaking at about 0.546 against 0.555 (read off the chart).

![Slide 95 — GRPO vs PPO for DeepSeekR1](../raw/images/09-optimization/slide-95.jpg)

*Lecture 9, slide 95: Green is GRPO. The two blue lines are PPO with different settings of lambda. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)*
