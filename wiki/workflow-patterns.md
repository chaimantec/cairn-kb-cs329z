# Workflow patterns: chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer

**Covered in:** [lecture 6](06-agent-design-patterns.md), 6:17–33:28. Slide numbers are lecture 6's. For what makes something a workflow, see [workflows and agents](workflows-vs-agents.md); for code, see [DSPy](dspy.md) and [LangGraph](langgraph.md).

The five patterns come from Anthropic's post "Building effective agents".

## Prompt chaining

One call's output feeds the next, optionally with a *gate* in between that can stop the chain (slide 16, ≈7:49–8:35). It trades latency for accuracy: two calls usually take longer than one, but each is easier. Use it when a task is complicated and splits naturally. Lecture 5's calendar program is a small example: extract the event, then pick the emoji.

![Slide 16 — Prompt Chaining](../raw/images/06-agent-design-patterns/slide-16.png)

*Lecture 6, slide 16: The gate is an ordinary condition: pass on to the next call, or exit. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Routing

A first call classifies the input and sends it to the right model or prompt, like a switch statement (slide 17, ≈8:35–10:06). It helps when inputs fall into categories that need different handling. It can also save money and time: easy math problems can go to a small model and hard ones to a strong model.

![Slide 17 — Routing](../raw/images/06-agent-design-patterns/slide-17.png)

*Lecture 6, slide 17: Only one of the branches is taken for a given input. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Parallelization

The program always branches, and an aggregator combines the results (slide 18, ≈10:06–11:39). There are two forms:

- **Sectioning** splits independent work. A chatbot can check whether a request is safe while it is already writing the reply. A grader with a ten-item rubric can judge all ten at once, each call focused on one item, with no added latency.
- **Voting** runs the same input several times and takes, for example, the most common answer.

![Slide 18 — Parallelization](../raw/images/06-agent-design-patterns/slide-18.png)

*Lecture 6, slide 18: All branches always run, and the aggregator combines them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Orchestrator-workers

A model breaks the task into subtasks and hands them to workers, and a synthesizer combines the results (slide 19, ≈11:39–13:14). It looks like parallelization. The difference is that the number and nature of the subtasks are decided at run time. Ryan's example is a very hard coding task, "build Photoshop from scratch": it needs many independent pieces, such as the user interface and the color picker, and each can go to its own worker. The pattern is useful when the subtasks are hard to anticipate. When the workers are full agents with their own goals, it becomes the [centralized multi-agent pattern](multi-agent-orchestration.md#centralized-an-orchestrator).

![Slide 19 — Orchestrator-Workers](../raw/images/06-agent-design-patterns/slide-19.jpg)

*Lecture 6, slide 19: Dotted arrows: which workers run is decided by the orchestrator. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Evaluator-optimizer

One model generates, another evaluates, and rejected work goes back with feedback (slide 20, ≈13:14–14:00). It needs two conditions: good and bad can be put into words, and a model is capable of giving that feedback. For something like human preferences, which a model may not have a good sense of, a person in the loop may be needed instead. The feedback could also come from an external verifier. The generator must also be able to improve from the feedback.

![Slide 20 — Evaluator-Optimizer](../raw/images/06-agent-design-patterns/slide-20.jpg)

*Lecture 6, slide 20: The loop runs until the evaluator accepts. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

| Pattern | Who decides what runs | Use it when |
| --- | --- | --- |
| Prompt chaining | the code | the task has clear stages |
| Routing | a model picks one path | inputs fall into different categories |
| Parallelization | the code | parts are independent, or you want a vote |
| Orchestrator-workers | a model picks how many and which | the subtasks cannot be listed in advance |
| Evaluator-optimizer | a model decides when to stop | feedback can be articulated and acted on |

## Example: STORM

STORM writes a full Wikipedia-style article, with citations, about a topic you name (slides 22–25, ≈14:45–24:52). The slides show its outline stage:

1. Survey articles related to the topic, and use them to identify *perspectives*. For an earthquake these might be a seismologist, a politician and a resident.
2. For each perspective, a simulated writer asks questions and an expert searches the web and answers. This continues as a conversation.
3. In parallel, draft an outline directly from the topic.
4. Refine the draft outline using the conversations.

![Slide 24 — Example: STORM (workflow patterns marked)](../raw/images/06-agent-design-patterns/slide-24.jpg)

*Lecture 6, slide 24: The same pipeline with its patterns outlined in red. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

In terms of the patterns: the survey and outline steps are **prompt chaining**. The perspectives are **orchestrator-workers**, because the model decides how many there are, up to a maximum that Ryan thinks is set in the code. The slide notes that here this is close to parallelization. The question-and-answer loop is *approximately* **evaluator-optimizer**. The direct draft running beside the conversations is **parallelization** (≈17:07–18:39).

Against human-written articles, STORM has higher overlap and entity recall than the baselines, and an LLM grader scores it highest on interest, relevance and coverage (slide 25). Without the outline stage most scores fall sharply, for example ROUGE-1 from 45.82 to 26.77. Organization is the exception, at 4.87 without the stage against 4.82 with it. The strongest baseline is labelled "oRAG". Ryan describes it, unsure, as RAG given the references a human used (≈24:06), and the slide does not define it.

## Example: Archon

Archon searches for a workflow instead of having you design it (slides 26–29, ≈24:52–32:42). You give it target benchmarks, a budget of model calls and a set of models. It has building blocks: a generator, a fuser that merges several answers, a critic, a ranker, a verifier, and a generator and evaluator of unit tests. Bayesian optimization proposes a combination, tests it, and repeats.

![Slide 26 — Archon: An Architecture Search Framework for Inference-Time Techniques](../raw/images/06-agent-design-patterns/slide-26.jpg)

*Lecture 6, slide 26: Inputs on the left, the search loop in the middle, and the architecture it finds on the right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

For math it found a pipeline that starts with four different models giving five answers each, then critiques, ranks, fuses, verifies and fuses again (slide 28). Diversity among the generators is essential: "If you don't have diversity, then your whole pipeline collapses" (≈30:24–31:09).

![Slide 28 — Archon (architecture found for math)](../raw/images/06-agent-design-patterns/slide-28.jpg)

*Lecture 6, slide 28: The pipeline that the search found for math problems. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

Its average score grows with the token budget, from about 52.5% at 10K tokens to about 76% at 100K, and passes o1's line of about 68.5% at around 50K (slide 29, values read off the chart). Ryan describes this as a result on math (≈32:42), but the chart averages three benchmarks: ArenaHardAuto, MATH and CodeContests. He is not recommending the pipeline for math, and thinks the method would suit more defined workflows better than the math and code it was mostly tested on (≈28:47). His point is that workflows can be generated and optimized for your own setting (≈31:56–32:42).

![Slide 29 — Archon (performance against inference budget)](../raw/images/06-agent-design-patterns/slide-29.jpg)

*Lecture 6, slide 29: Archon in blue. The dotted purple line is o1 and the dashed red line is the baseline labelled MoA. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## Questions from the room

- *Why not write STORM's outline directly?* It does that too, but the paper finds that surveying perspectives gives more diverse and better articles (≈19:28–20:14).
- *Does STORM have internet access?* Yes, it searches for its sources (≈19:28).
- *How many times does the conversation loop?* Ryan believes a maximum length is set in the script. If he remembers the paper correctly, the model can also end it earlier by thanking the expert for the answers (≈21:00–21:45).
- *Does a stronger model check the weaker ones' work?* Not in STORM, as far as Ryan recalls. You could add it, as an evaluator-optimizer loop (≈22:32–23:19).
- *Are all perspectives explored equally?* (The question is unclear in the captions.) Some conversations may go deeper than others, and Ryan does not think the authors controlled for that (≈23:19–24:06).
- *Are Archon's models trained for their roles?* No, they are off-the-shelf models with prompts (≈28:01).
- *Do Archon's generators give very different answers?* Ryan thinks that is the idea: it is why you would use so many, and the search also chooses the models (≈30:24).
- *What if a model keeps reasoning and never settles?* The pipeline itself is fixed, so it moves on once there is an answer. He thinks it assumes that each model does answer, or is discarded; prompting and a longer reasoning limit help (≈31:09).
- *Is there one fuser per generator model?* No. The name on a fuser is the model doing the fusing. It takes a group of the ranked answers, not only its own, though Ryan finds the figure a little unclear (≈31:56).

## In short

Workflows are easier to reproduce and debug than agents, and real ones are usually larger compositions of these pieces (slide 30, ≈32:42–33:28).
