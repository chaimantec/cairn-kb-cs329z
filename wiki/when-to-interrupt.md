# When to interrupt: deciding to help, and judging it

**Covered in:** [lecture 16](16-proactive-agents.md), 7:10–8:44, 22:42–25:04 and 43:44–54:02. Slide numbers are lecture 16's.

An agent that speaks up every second is annoying. One that is silent all day is useless. An urgent, valuable message is welcome even while you are deep in your writing; a discount on ice cream is not. There is no magic threshold (≈44:30–45:16). This page covers a rule for the decision, how to measure whether an agent decides well, and a system that learns it from you.

## The idea from 1999

Eric Horvitz's paper on **mixed-initiative** systems asks whether an agent should act when it is not sure that the user has a certain goal. There are four outcomes, and each has a utility $u$ (slide 12, ≈7:10–7:58):

| | User has the goal ($G$) | User does not ($\neg G$) |
| --- | --- | --- |
| Agent acts ($A$) | $u(A,G)$ | $u(A,\neg G)$ |
| Agent does not act ($\neg A$) | $u(\neg A,G)$ | $u(\neg A,\neg G)$ |

Let $p(G \mid E)$ be the probability that the user has the goal, given the evidence $E$. The more likely the goal, the better it is to act and the worse to do nothing. The two lines cross at a threshold $p^{\ast}$. Above it, act.

![Slide 12 — 1990s: Mixed-Initiative Systems (Horvitz, 1999)](../raw/images/16-proactive-agents/slide-12.jpg)

*Lecture 16, slide 12: The rising line is acting, the falling line is not acting. To the right of the arrow, acting is worth more. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Clippy, the paperclip assistant, was largely inspired by such systems, Yang says, and "pretty ahead of its time" (≈22:42).

## GUMBO: the same rule with a user model

[GUMBO](user-models.md#gumbo-suggestions-on-top-of-gum) applies the idea to suggestions. At each critical moment it compares the expected utility of interrupting with that of not interrupting (slide 27, ≈22:42–24:16):

$$E[U_{interrupt}] = P(\tau) \cdot B + (1 - P(\tau)) \cdot (-C_{FP})$$

$$E[U_{\neg\thinspace interrupt}] = P(\tau) \cdot (-C_{FN}) + (1 - P(\tau)) \cdot 0$$

- $P(\tau)$ is the confidence that the suggestion $\tau$ is useful.
- $B$ is the benefit of carrying out a useful suggestion.
- $C_{FP}$ is the cost of a false positive: interrupting with something unhelpful.
- $C_{FN}$ is the cost of a false negative: missing a chance to help.

It speaks up when the first value is larger than the second.

![Slide 27 — GUMBO: When to Suggest](../raw/images/16-proactive-agents/slide-27.jpg)

*Lecture 16, slide 27: The rule with each term named, and Clippy in the corner. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**What is new is where the numbers come from.** Researchers and companies used to build a separate model with its own features for each term, and the errors added up. Now you can ask the user model: what is $P(\tau)$ here, what is $B$? A better user model gives better estimates, and better estimates improve the user model (≈24:16–25:04).

## Four things to judge

Slide 40 names four criteria for a proactive agent (≈43:44–45:16):

| Criterion | Question |
| --- | --- |
| Timing | when to chime in, and when to stay quiet |
| Relevance | what to suggest, and does it fit the context |
| Boundaries | what not to suggest; [contextual integrity](proactive-agents.md#privacy) |
| Outcome | was the task completed, and did the user like it |

They depend on each other. The right moment with bad content still wastes your time (≈44:30–45:16).

## ProactiveBench: accept or reject

Lu et al. (2024) treat it as a prediction with a reward (slide 41, ≈46:05–46:52). From the state of the environment $E_t$ and the user's activity $A_t$, the agent predicts a task to offer, $P_t = f_{\theta}(E_t, A_t)$, which may be nothing. The user accepts or rejects it, $R_t = g(P_t, A_t)$, and the agent is trained for the highest expected acceptance, $\max_{\theta} \mathbb{E}[R_t]$.

Real data for this are hard to get, so the study simulates a world. Starting from examples of real computer use in coding, writing and daily life, a simulated user plays the person at work, and an "environment gym" turns their actions into events. The agent sees the events and offers help. If the simulated user accepts, the agent carries out the task, and that produces new events (slide 42, ≈46:52–47:39). Repeating the loop gave 6,790 training events. Human annotators judged whether they would accept the help offered, and a reward model learned to judge as they do, with an F1 score of 91.8% (≈47:39).

![Slide 42 — Synthetic Data to Train Proactive Agent](../raw/images/16-proactive-agents/slide-42.jpg)

*Lecture 16, slide 42: Events go to the agent, predicted tasks to the simulated user, and accepted tasks back into the simulated world. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Does training on synthetic data help? Both open models improved (slide 43, ≈48:26). False alarm is the share of offers that were not wanted, so lower is better.

| Model | F1 before | F1 after | False alarm before | False alarm after |
| --- | --- | --- | --- | --- |
| LLaMA-3.1-8B | 55.06% | 66.25% | 61.84% | 50.24% |
| Qwen2-7B | 60.74% | 66.47% | 56.00% | 50.22% |

For comparison, GPT-4o without such training has an F1 of 64.60% and a false-alarm rate of 51.85%. Yang points to the last column: even after training, about half of what the agent offers is rejected. Offering the right support at the right time is "not easy at all" (≈48:26).

## Scoring timing and content apart

Tang et al. (2026) separate the two questions (slide 44, ≈49:16). *When* to assist is a yes-or-no decision at each moment, scored by accuracy, precision and recall. *How* to assist is a piece of content, scored by whether it matches the user's intention and by its similarity in meaning to the reference.

The best results of the models tested (slide 45, ≈49:16–50:05):

| Question | Measure | Best result |
| --- | --- | --- |
| When | accuracy | 64.4% (Deepseek-V3.2) |
| When | F1 | 71.3% (GPT-4o-mini and Deepseek-V3.2, both with chain of thought) |
| How | intention accuracy | 38.2% (Qwen3-Max with chain of thought) |

*When* looks easier than *how*, but read it with care. GPT-4o-mini with chain of thought has a recall of 99.5% and a precision of 55.6%: it misses almost no moment, and nearly half of its interventions come at the wrong one.

**The ground truth is shaky.** The study counts the moment at which someone opened an AI tool as the right one. Would that person have welcomed the suggestion two minutes earlier, or one minute later? It is hard to draw the line (≈50:05).

## Coco: learning when to help

[Coco](https://github.com/collaborative-agents/coco) follows what you do across apps and over days, and decides when it has enough context to offer help (slide 46, ≈50:50). It consists of two agents (slide 47, ≈50:50–51:38):

- An **observer**, always on, on your own computer. It learns about you and decides whether you need support.
- An **execution agent**, called on demand. It can be a stronger model on a server.

![Slide 47 — Dual-Agent Architecture for Proactive Agent](../raw/images/16-proactive-agents/slide-47.jpg)

*Lecture 16, slide 47: The observer writes what it saw, your goal, why help is useful now, and yes or no. Your reaction flows back to it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

The observer improves from two signals (≈51:38–52:25):

**Your reactions** (slide 48). You accept a suggestion, ignore it, or change it, and the change itself says something about you. There are four cases, with $N_t = 1$ when the user needs help and $P_t \neq \emptyset$ when the agent prompts:

| | Agent does not prompt ($P_t = \emptyset$) | Agent prompts ($P_t \neq \emptyset$) |
| --- | --- | --- |
| Needs help ($N_t = 1$) | missed | correct |
| Does not ($N_t = 0$) | correctly silent | false alarm |

A thumbs-down or closing the card shows a false alarm. If you open Coco's chat yourself, it missed a moment.

![Slide 48 — Two Learning Signals for Observer Agent: user reactions](../raw/images/16-proactive-agents/slide-48.jpg)

*Lecture 16, slide 48: The arrows show which click in the interface reveals which kind of mistake. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**Your workflow** (slide 49). The model looks through how you worked, for signs that you were stuck or doing the same thing again and again, and for times when you were focused and should be left alone. The example card says: "You've been copying totals from 12 vendor PDFs into the sheet by hand."

![Slide 49 — Two Learning Signals for Observer Agent: analyze workflows](../raw/images/16-proactive-agents/slide-49.jpg)

*Lecture 16, slide 49: About five hours of work, divided into workflows (top bar), with the moments when support would fit, by kind (second bar). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Ten people used Coco for a week. On a proxy for good timing, a macro-averaged F1, it went from 0.199 to 0.515, or 2.59 times as high (slide 50, ≈52:25–53:13).

How the observer runs locally, and is trained there, is on [always-on agents](always-on-agents.md#running-it-on-your-own-machine).
