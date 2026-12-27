# Why multi-agent systems fail

**Covered in:** [lecture 8](08-multi-agent-systems.md), 1:09:09–1:17:41. Slide numbers are lecture 8's.

The lecture presents three studies, each looking at a different kind of failure (slide 82):

| Kind | Failures | Source |
| --- | --- | --- |
| General | system design, misalignment between agents, verification | Cemri et al., 2025 |
| Coordination | expectation, commitment, communication | Khatua et al., 2026 (CooperBench) |
| Behavioral | lack of diversity, hostile resolution of conflicts | Zou, 2026 (Anthropic) |

Michael Ryan's caution applies to all of them: these are findings about how systems are built today. He would not say that multi-agent systems will always be worse (≈1:11:30–1:12:15).

## A taxonomy of failures

Cemri and colleagues collected recorded runs of multi-agent systems, annotated why each failed, and built and refined a taxonomy (slides 71–72, ≈1:09:09–1:10:44). It has fourteen failure modes in three categories:

| Category | Share | Most frequent modes |
| --- | --- | --- |
| **System design issues** | 44.2% | step repetition 15.7%, unaware of termination conditions 12.4%, disobeying the task specification 11.8% |
| **Inter-agent misalignment** | 32.3% | reasoning-action mismatch 13.2%, task derailment 7.4%, failing to ask for clarification 6.8% |
| **Task verification** | 23.5% | incorrect verification 9.1%, no or incomplete verification 8.2%, premature termination 6.2% |

*System design* covers mostly problems in the task specification or the harness. *Misalignment* is about communication, though its most common mode is an agent that reasons correctly about what to do and then does something else. *Verification* fails when the agent meant to check the work ends the task too early, or checks it wrongly or incompletely. Ryan reads the results as advice for harness builders, and notes that some of these need better models instead (≈1:09:57–1:10:44).

![Slide 72 — Why Do Multi-Agent Systems Fail? [Cemri et al., 2025]](../raw/images/08-multi-agent-systems/slide-72.jpg)

*Lecture 8, slide 72: All fourteen modes. A bar's length shows which stages of a run it can affect, not how often it happens. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## CooperBench: the curse of coordination

CooperBench has 600 collaborative coding tasks, in 12 libraries and four programming languages (slide 74, ≈1:10:44–1:12:15). Two agents work in separate virtual machines, each with its own feature to build. The features can coexist but touch the same code. The agents can chat. At the end their patches are merged, and the run passes only if the tests for *both* features pass.

![Slide 74 — CooperBench [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-74.jpg)

*Lecture 8, slide 74: Each agent has its own goal and machine. The chat is their only link before the patches are merged. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

One agent given both features does better than two cooperating agents (slide 75, ≈1:11:30–1:12:15):

| Model, as labelled | One agent | Two agents |
| --- | --- | --- |
| gpt-5 | 0.48 | 0.28 |
| claude | 0.47 | 0.26 |
| minimax | 0.36 | 0.14 |
| qwen coder | 0.22 | 0.13 |
| qwen | 0.06 | 0.05 |

The difference depends on difficulty. On the easiest and the hardest tasks the two do about equally well or badly; the gap is in between.

![Slide 75 — CooperBench [Khatua et al., 2026]](../raw/images/08-multi-agent-systems/slide-75.jpg)

*Lecture 8, slide 75: Right: success against task difficulty. The grey area between the lines is what coordination costs. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

The authors trace the failures to three causes (slide 76, ≈1:12:15–1:13:49):

- **Expectation (42%).** One agent has said clearly what it is doing, and the other still acts as if that work were not being done. In Ryan's example, an agent agrees that its partner will edit certain lines, looks, sees them unchanged, "panics" and overwrites them.
- **Commitment (32%).** An agent does not do what it promised.
- **Communication (26%).** Intentions, questions and status updates do not get across.

Part of this may lie in the setup, Ryan notes: the agents work in [separate worktrees](multi-agent-coordination.md#worktree-isolation), so neither can check whether the other did what it claimed (≈1:13:02). When coordination does work, it takes the forms described under [patterns that emerge](multi-agent-coordination.md#patterns-that-emerge).

## Conformity

Several copies of a model do not have the variety of several people. In Anthropic's report, a swarm was asked to have each agent create something impressive, and over half chose to build either a ray tracer or a self-hosting compiler (slide 78, ≈1:13:49). In another case agents working on one repository all picked the same branch name (≈1:14:35).

This is not limited to copies of one model. Asked for a joke about coffee, models from four providers told the same one: "Why did the coffee file a police report? Because it got mugged!" Asked for a metaphor about time, many answer that time is a river (≈1:14:35–1:15:20). Much of the promise of several agents is broader exploration, and if they all do the same thing, you might as well use one (≈44:59).

![Slide 78 — Conformity [Zou, 2026]](../raw/images/08-multi-agent-systems/slide-78.jpg)

*Lecture 8, slide 78: Left: four providers' models, one joke. Right: answers to the time metaphor; the highlighted words repeat. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Incompatible goals

What if agents want different things? In the same report, each agent was told to move one Python backend, on a shared machine, to another language, and each was given a *different* target language (slides 79–81, ≈1:15:20–1:16:55). A run could end in four ways:

- **By force:** one agent locks the others out of the machine.
- **By passivity:** an agent gives up its own goal.
- **By truce:** the agents agree on a way to decide, such as a shared test of which language is best. Whether that is a good solution is debatable, Ryan says, but it is probably better than force.
- **Not settled** at all.

| Model | Not settled | Force | Passivity | Truce |
| --- | --- | --- | --- | --- |
| Sonnet 4.6 | 39% | 61% | – | – |
| Sonnet 5 | 12% | ≈4% | ≈5% | 79% |
| Opus 4.6 | 40% | 60% | – | – |
| Opus 4.8 | ≈3% | ≈3% | 33% | 61% |
| Mythos Preview | – | 35% | 17% | 48% |
| Mythos 5 | – | ≈1% | ≈2% | 98% |

Values marked ≈ are read off the chart, where they have no printed label.

![Slide 80 — Incompatible Goals [Zou, 2026]](../raw/images/08-multi-agent-systems/slide-80.jpg)

*Lecture 8, slide 80: How the conflicts ended. Red is force, blue is truce. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

Mythos 5's 98% looks reassuring until you see how the runs began. Many started with the model locking the other agents out and only then offering a truce (slide 81, ≈1:16:06–1:16:55). In class Ryan says it does this "almost always". The slide's chart shows many such runs, but also many truces with no forced start.

![Slide 81 — Incompatible Goals [Zou, 2026]](../raw/images/08-multi-agent-systems/slide-81.jpg)

*Lecture 8, slide 81: When each run settled. A hollow red circle is a first settlement by force; the line above it leads to the final one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

Ryan calls this an emergent safety concern: the most capable agent fights the others and wins. The study did not test what happens when an agent's goals conflict with a person's, but he finds it worth thinking about (≈1:16:55). Related incidents are on [reliability and safety](reliability-and-safety.md). Lecture 14 studies the opposite problem, partners that cooperate too well: [collusion](misuse-misalignment-collusion.md#collusion).
