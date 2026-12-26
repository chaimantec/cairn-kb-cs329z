# Reasoning in agents: ReAct, Reflexion, debate and orchestration

**Covered in:** [lecture 1](01-intro-to-agentic-systems.md), 28:07–42:55, and [lecture 6](06-agent-design-patterns.md), 33:28–45:10. Slide numbers are lecture 1's unless marked. Patterns that change the *form* of the actions are on [actions as code, and planning](code-actions-and-planning.md).

For an agent, reasoning is a set of "internal actions that update the agent's own state" (slide 33). It does not touch the environment. It changes what the agent will do next.

![Slide 33 — Reasoning and Planning](../raw/images/01-intro-to-agentic-systems/slide-33.jpg)

*Lecture 1, slide 33: What reasoning means for humans, LLMs and agents, with two chain-of-thought examples. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Why reason before acting

Mapping an observation straight to an action is hard, and it makes the agent difficult to audit or improve. In slide 34's example the agent is cooking, sees that the salt is out, and turns right. That action makes sense only with the step in between: the dish should be savory, so soy sauce will do, and it is in the cabinet on the right (≈29:40). Writing the step down has two benefits. **Generalization**: the same reasoning can work in new, similar situations. **Alignment**: a person can read why the agent acted (≈30:25). Yang adds a caution that the written chain may not faithfully reflect what the model actually computes (≈28:53).

## ReAct: interleave thought, action and observation

Chain-of-thought prompting produces all its reasoning in one pass. ReAct loops: think, act, read the observation, think again (≈38:15). Slides 35–36 show the difference on a HotpotQA question about what else can control the program the Apple Remote was designed for:

- Asked directly, the model answers "iPod". Wrong.
- Reasoning without acting, it assumes the program is Apple TV and answers with a list of Apple devices. Wrong, and confidently so.
- With ReAct it searches "Apple Remote", learns that the program was Front Row, searches "Front Row", finds nothing, notices "Front Row (software)" among the suggestions, searches that, and answers "keyboard function keys". Correct.

The failed search is the instructive part. The agent recovers because the failure came back as an observation it could reason about.

### What the numbers say

Slide 37 gives the paper's prompting results:

| Method | HotpotQA (exact match) | FEVER (accuracy) |
| --- | --- | --- |
| Standard prompting | 28.7 | 57.1 |
| Chain of thought (CoT) | 29.4 | 56.3 |
| CoT with self-consistency | 33.4 | 60.4 |
| Act only | 25.7 | 58.9 |
| ReAct | 27.4 | 60.9 |
| CoT-SC, then ReAct | 34.2 | **64.6** |
| ReAct, then CoT-SC | **35.1** | 62.0 |

ReAct beats acting alone on both. It does *not* beat chain of thought on HotpotQA; the best results come from combining it with self-consistency. A second table classifies the failures:

| Failure type | ReAct | CoT |
| --- | --- | --- |
| Reasoning error, including repetitive loops | 47% | 16% |
| Search returned nothing useful | 23% | – |
| Hallucinated reasoning or facts | 0% | 56% |
| Right answer, label mismatch | 29% | 28% |

Yang's reading is that hallucination is a serious problem for chain of thought and that ReAct mitigates it a lot (≈33:33). It does not remove it: 6% of ReAct's *successes* still contain a hallucinated trace or fact, against 14% for chain of thought. ReAct also has more reasoning errors, and depends on what the search returns.

### Prompting is not enough; training helps

Lecture 6 adds the paper's fine-tuning result (lecture 6, slide 35, ≈35:49–36:36). With prompting, ReAct is behind plain chain of thought at every model size. After fine-tuning on examples, it is the best of the four methods: about 32.5% exact match for the 62B model, against about 25.5% for fine-tuned chain of thought. (Values are read off the chart.) Training models to act as agents is now common practice, so Ryan says we should expect them to be good at this. He also says that prompted ReAct did worse than the baselines as models were scaled up, to 540B. The chart does show it below direct answering and chain of thought at 540B, about 27 against 28.5 and 29, but that gap is the smallest of the three sizes, and there ReAct beats acting without reasoning. He thinks the result is partly an artifact of the dataset.

![Slide 35 — ReAct: Finetuning for Agents](../raw/images/06-agent-design-patterns/slide-35.png)

*Lecture 6, slide 35: ReAct in red: lowest at the two smaller sizes when prompted, best after fine-tuning. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Self-consistency: sample several times and vote

Instead of one greedy chain of thought, sample several and take the most common final answer (slide 38, ≈34:18). In the example a greedy decode answers $14, while three samples give $18, $26 and $18, so the vote is $18. Lecture 2 returns to it as a form of [test-time scaling](test-time-scaling.md) that needs no verifier.

![Slide 38 — Self-Consistency Wang et al., 2023](../raw/images/01-intro-to-agentic-systems/slide-38.jpg)

*Lecture 1, slide 38: One greedy answer (top) against three sampled paths and a majority answer (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Reflexion: learn from a failed attempt in words

Reflexion, which lecture 7 also presents as a [memory pattern](memory-architectures.md#pattern-3-reflective-memory-consolidation), adds a loop around the whole attempt (slide 39, ≈35:05). An *actor* tries the task; an *evaluator* judges the trajectory, using a rule, an LLM or unit tests; and a *self-reflection* step writes down what went wrong. That text goes into long-term memory and is read on the next trial. In one example the agent tried to take a pan from stove burner 1; the reflection notes that the pan was not there, and the next attempt goes to burner 2.

![Slide 39 — Reflexion: agents reflect via natural language feedback](../raw/images/01-intro-to-agentic-systems/slide-39.jpg)

*Lecture 1, slide 39: The Reflexion loop (left) and two worked examples of a failed attempt, a written reflection and a corrected attempt (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

On ALFWorld, ReAct with Reflexion climbs from about 63% of environments solved to 94–97% after ten more trials, while ReAct alone levels off at about 75% (slide 40; read off a chart). Hallucination falls from about 32% of environments to about 3%.

![Slide 40 — Reflexion: agents reflect via natural language feedback](../raw/images/01-intro-to-agentic-systems/slide-40.jpg)

*Lecture 1, slide 40: Left: success rate over repeated trials, with and without Reflexion. Right: how often each kind of failure occurs. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Nothing is trained. In answer to a student, Yang says it is all prompting, with no fine-tuning and no gradient update, even though the paper keeps using the word "reinforce" (≈36:39–37:25).

Lecture 6 asks which part helps. On HotpotQA, giving the agent its past attempts raises accuracy a little, and adding written reflections on them raises it further (lecture 6, slide 40, ≈39:44–40:30).

![Slide 40 — Reflexion (results over trials)](../raw/images/06-agent-design-patterns/slide-40.jpg)

*Lecture 6, slide 40: Right: past attempts alone (light purple) against past attempts with reflections (dark purple). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## The limits of self-correction

Asking a model to check its own answer, with no new information, can make it worse. With GPT-4-Turbo, accuracy on the math benchmark GSM8K falls from 91.5% to between 88% and 91%, and on CommonsenseQA from 84.0% to as low as 74.5%, depending on the wording of the request (lecture 6, slide 41, ≈40:30–42:02). Reflexion avoids this by using feedback from the environment, such as unit tests. The finding is also older than reasoning models, which do correct themselves within their reasoning. Ryan's advice is to benchmark a reflection step to make sure it helps (≈41:16–42:02 there), and in general to rely on a reasoning model for it (≈43:35 there).

**CRITIC** gives the checker tools: search, a code interpreter, a calculator (lecture 6, slide 42, ≈44:21). On AmbigNQ this lifts the score from about 64.5 to about 75 after three rounds, against about 67.5 when the checker has no tools. (Values are read off the chart.)

![Slide 42 — CRITIC (2024)](../raw/images/06-agent-design-patterns/slide-42.jpg)

*Lecture 6, slide 42: Left: the check step can call external tools. Right: the effect of each round of correction. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Multi-agent debate

Several copies of a model answer the same question, read one another's answers and revise (slides 41–42, ≈40:38). On a word problem about gems, agent 1 first answers 225, moves to 560 after seeing agent 2's work, and agrees on the correct 595 in round 3.

![Slide 41 — Multi-agent debate to improve reasoning, round 1](../raw/images/01-intro-to-agentic-systems/slide-41.jpg)

*Lecture 1, slide 41: Round 1 of the debate: agent 1 answers 225 (wrong), agent 2 answers 595 (correct). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 42 — Multi-agent debate to improve reasoning Du et al., 2023](../raw/images/01-intro-to-agentic-systems/slide-42.jpg)

*Lecture 1, slide 42: Rounds 2 and 3: agent 1 moves to 560, then agrees on 595. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Yang thinks this no longer gives much of a performance boost with today's models. There are still other reasons to use several agents, such as efficiency and controlling which agent may see which data (≈41:25). Lecture 8 returns to the question of when several agents help: [multi-agent orchestration](multi-agent-orchestration.md).

## An orchestrator over specialists

In Microsoft's Magentic-One an orchestrator makes a task-specific plan and passes steps to specialized agents (slide 43, ≈42:10). To run Python code that appears in an image and then compile the C++ code its output links to, it uses in turn a file surfer, a coder, a terminal, a web surfer, the coder and the terminal again. How its orchestrator keeps track of the work is on [multi-agent coordination](multi-agent-coordination.md#task-ledger).

![Slide 43 — Coordinate with Orchestrator](../raw/images/01-intro-to-agentic-systems/slide-43.jpg)

*Lecture 1, slide 43: Six steps handed by the orchestrator to four different specialists. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Chain of thought and ReAct compared

Asked about the difference, Yang puts it this way (≈38:15–39:01): chain of thought is one prompt and one pass, while ReAct is a loop in which each thought can depend on what the environment just returned.
