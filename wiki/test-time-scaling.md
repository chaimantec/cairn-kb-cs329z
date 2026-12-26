# Test-time scaling and reasoning models

**Covered so far in:** [lecture 2](02-llms-for-builders.md), 59:57–1:04:41, and [lecture 1](01-intro-to-agentic-systems.md), 20:17–21:05 and 34:18. Slide numbers are lecture 2's.

Test-time (or inference-time) scaling means spending more computation *when answering* to get a better answer. A larger model is a decision its developer makes once. This is a dial the user can turn for each task (≈1:01:32).

## One longer answer

**Chain-of-thought prompting** asks the model to write its reasoning before the answer, by example or by an instruction such as "let's think step by step" (slide 139, ≈59:57). In the slide's example the direct answer to an arithmetic question is 27, wrong; with reasoning it is 9, right.

![Slide 139 — Chain of Thought](../raw/images/02-llms-for-builders/slide-139.jpg)

*Lecture 2, slide 139: The same question without reasoning (left, wrong) and with it (right, correct). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Reasoning models** are trained to do this at length, not just prompted (slides 140–141, ≈1:00:47). They catch their own errors in the middle of the text: "Wait, that can't be right." They cost more because they generate more tokens.

Releases now show this as a curve of score against cost per task, one point per effort level (slide 142). GPT-6 Astra goes from about 53% at about $3 per task to about 59% at about $6 on Agents' Last Exam. (Values are read off a log-scale chart.)

![Slide 142 — Agents' Last Exam: score versus cost per task](../raw/images/02-llms-for-builders/slide-142.jpg)

*Lecture 2, slide 142: Each line is one model at several effort levels: more cost per task, mostly higher scores. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## How effort levels are trained

In GPT-OSS, for instance, the level is a line in the system prompt, `Reasoning: low`, `medium` or `high` (slide 143, ≈1:02:20). Slide 144 gives two ways to teach a model to obey it (≈1:02:20–1:03:52).

![Slide 144 — Some ways it is done:](../raw/images/02-llms-for-builders/slide-144.png)

*Lecture 2, slide 144: Two reward designs: Inkling charges for each token (left); Kimi K3 penalizes being wrong and over budget (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Inkling (Thinking Machines)** charges for tokens. For an effort level $e$ the reward is

$$R(e) = R_{\mathrm{task}} - \lambda(e) N_{\mathrm{tokens}}$$

where $R_{\mathrm{task}}$ is the reward for solving the task, $N_{\mathrm{tokens}}$ the number of tokens used and $\lambda(e)$ the price per token. A high price teaches brevity (low effort) and a low price allows long reasoning (high effort).

**Kimi K3 (Moonshot)** gives 1 for a correct answer, 0 for a wrong one, and −1 for one that is wrong *and* over budget. So going over budget costs nothing if the answer is right. Nine teacher models, three domains at three effort levels, are trained this way and distilled into one student.

## Many answers

**With a verifier**, sample many times and keep an answer that passes (slides 145–146, ≈1:03:52). The question becomes *coverage*: how likely is it that at least one sample is right? It rises steadily with the number of samples. On CodeContests, Llama-3-70B goes from about 7% with one sample to about 38% with 10,000, passing a single attempt by GPT-4o at about 21%. The second problem is *precision*: picking the right one, which needs unit tests, a proof checker or a vote.

![Slide 145 — Scaling with Repeated Sampling](../raw/images/02-llms-for-builders/slide-145.jpg)

*Lecture 2, slide 145: Sample many candidates, then let a verifier pick. Each half has its own problem: coverage and precision. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 146 — Scaling with Repeated Sampling](../raw/images/02-llms-for-builders/slide-146.jpg)

*Lecture 2, slide 146: The chance that at least one of k samples is right keeps rising with k. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

**Without a verifier**, use **self-consistency**: take the most common final answer (slides 147–148, ≈1:03:52–1:04:41). On the ARC challenge set accuracy rises from about 36% with one sampled path to about 54% with 40, while a single greedy answer gets about 43%. At one path it is *worse* than greedy; the gain comes from voting. Lecture 1 presents the same method as a [reasoning technique](reasoning-in-agents.md#self-consistency-sample-several-times-and-vote).

![Slide 147 — What if you don't have a verifier? Self-Consistency](../raw/images/02-llms-for-builders/slide-147.jpg)

*Lecture 2, slide 147: One greedy answer is wrong (top); three samples vote for the right one (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 148 — What if you don't have a verifier? Self-Consistency](../raw/images/02-llms-for-builders/slide-148.jpg)

*Lecture 2, slide 148: Voting over many reasoning paths (blue) passes a single greedy answer (orange) by 5 paths. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Is it worth it?

In lecture 1 Yang notes that results are now often plotted as accuracy against price, because people have started to pay attention to efficiency (≈17:55–18:43 there). Asked why accuracy rises with cost, she says cost follows the number of tokens, and thinking longer generally improves performance (≈20:17–21:05 there).
