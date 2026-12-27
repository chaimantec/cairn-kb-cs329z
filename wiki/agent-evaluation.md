# Evaluating agents: terms, graders and infrastructure

**Covered so far in:** the [Terminal-Bench guest lecture](90-guest-terminal-bench.md), 25:05–29:44, 36:46–39:52, 43:46–46:50 and 56:10–56:56. Slide numbers are that lecture's. Lecture 12 goes further on two sides: [benchmark design](benchmark-design.md) and a tour of [agent benchmarks](agent-benchmarks.md). Lecture 13 is about graders: [choosing one](grader-types.md), and [language models as judges](llm-as-a-judge.md).

Much of this section of the lecture follows Anthropic's post [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), which Marten says everyone in the class should read (≈25:05–25:51).

## Why evaluation matters more for agents

You can read traditional code to learn what it does. With agents, and everything they touch, the behavior is stochastic, so evaluations become the source of truth (slide 40, ≈25:05). That is the argument of the lecture's [first part](90-guest-terminal-bench.md#from-writing-rules-to-checking-outputs). What you want from an evaluation is a good hill to climb: a score that gets better when the agent does (≈56:56).

## What changes when the model is an agent

![Slide 41 — Comparison: Single-Turn vs Agent Evaluations](../raw/images/90-guest-terminal-bench/slide-41.jpg)

*Guest lecture (Terminal-Bench), slide 41: Top: one prompt, one response, one string to compare. Bottom: the agent acts on an environment, and the grader runs tests. The figure is from Anthropic's post. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

For a single model call, you send a prompt and compare the response with the expected string. An agent has tools and an environment that it changes as it works, and its closing "I did it!" proves nothing. The grader has to run something, such as tests that check whether the server the agent wrote really works (slide 41, ≈25:51).

## The terms

These definitions are on slide 42 (≈26:38–27:23). Other names for the same thing are in brackets.

| Term | Meaning |
| --- | --- |
| Task | one test, with defined inputs (the prompt and the environment) and success criteria (the verifier) |
| Trial | one attempt at a task, for example Claude Code with Opus 5.5 trying it once |
| Benchmark [evaluation suite] | a set of tasks that measure particular capabilities |
| Verifier [grader] | the logic that scores the agent's performance |
| Trajectory [trace, transcript] | the complete record of a trial: messages, reasoning, tool calls and responses |
| Evaluation harness | the infrastructure that runs the evaluation from end to end |
| Agent harness | the system around the model that lets it act as an agent; see [agent harnesses](agent-harnesses.md) |

To run an evaluation you need three of these together: a benchmark, an evaluation harness and an agent harness (≈27:23). The two harnesses are easy to confuse. One belongs to the test, the other to what is being tested.

## Three kinds of grader

Slide 50 compares them. The lecture discusses the first two (≈38:18–39:05).

| Grader | Good at | Weak at |
| --- | --- | --- |
| Code: string matching, unit tests, static analysis, checks of the outcome or of the tool calls | fast, cheap, objective, reproducible, easy to debug | rejects valid answers that differ from the expected pattern; poor on subjective tasks |
| Model: a rubric, pairwise comparison, comparison with a reference, several judges | flexible, handles open-ended tasks and free-form output | gives different answers on different runs; costs more; must be calibrated against people |
| Human: expert review, crowdsourcing, spot checks, A/B tests | the gold standard, used to calibrate model graders | expensive and slow |

Ideally a verifier has no randomness at all, so bringing in a model judge is a heavy trade-off. If you do, treat the judge as something to evaluate in its own right: build a small benchmark for it, and optimize it on that (≈38:18–39:05). How to design a verifier for a particular task is on [writing agent tasks](writing-agent-tasks.md#the-verifier). Lecture 13 compares the three kinds in more depth ([choosing a grader](grader-types.md)) and shows how to [validate a judge](validating-llm-judges.md).

## The life cycle of an evaluation

![Slide 55 — Roadmap to Excellent Evals](../raw/images/90-guest-terminal-bench/slide-55.jpg)

*Guest lecture (Terminal-Bench), slide 55: Read the columns from left to right: write the tasks, build the harness that runs them, then keep reading trajectories and maintaining. The figure is from Anthropic's post. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

Writing tasks is only the first of three stages (slide 55, ≈42:59–43:46). The second is the infrastructure below, and the third is [maintenance](writing-agent-tasks.md#checking-tasks-before-release).

## Infrastructure that runs evaluations

It should be four things (slide 56, ≈43:46–45:18):

- **Reliable.** It does not break all the time.
- **Reproducible.** Agents already vary from run to run, and the infrastructure should not add variance of its own.
- **Fast.** Independent trials can run in parallel. That is trickier than it sounds, because they compete for token limits, sandboxes and outside services such as a container registry.
- **Portable.** Others should be able to run your benchmark the way you did, and a run on your laptop should be comparable with one at scale.

These matter because you make decisions by comparing results, so the results have to be comparable, and quick and cheap to get (≈45:18).

**Test, training and production are close relatives.** For agents, training data and test data have the same form, like the two halves of a train–test split. The task format shown for Terminal-Bench is, Marten says, the same thing that people sell to AI labs to train models on. The infrastructure that runs evaluations therefore faces the same problems as the server that produces rollouts for training, and often the same as running agents in production (slide 57, ≈45:18–46:04). [Weight optimization](weight-optimization.md) shows such training.

## Other ways to evaluate

Everything above is one kind of evaluation: automated and offline. Slide 63 sets it beside three others (≈56:10–56:56):

| Method | For | Against |
| --- | --- | --- |
| Automated evals | fast, reproducible, no users affected, can run on every commit | work to build and maintain; false confidence if they do not match real use |
| Production monitoring | shows real behavior at scale | problems reach users first; noisy; no ground truth for grading |
| Manual review of transcripts | builds intuition; finds subtle problems | slow, does not scale, uneven coverage |
| Systematic human studies | gold-standard judgments, also for subjective tasks | expensive, slow, raters disagree |

Marten's reason for working on the first is that automated offline evaluations give the tightest loop for improving an agent (≈56:56). Running agents that you can observe in production is covered under [observability](durable-execution-and-observability.md).

## Evaluation elsewhere in the course

- [Benchmark design](benchmark-design.md): the parts of an agent benchmark, what makes it good, and what makes a score trustworthy.
- [Agent benchmarks](agent-benchmarks.md): twelve of them, from TextWorld to AIRS-bench, compared.
- [Benchmarks for language models](language-model-benchmarks.md): exams, chat and safety, without actions.
- [Choosing a grader](grader-types.md): code, people or a language model, with the limits of each.
- [Language models as judges](llm-as-a-judge.md), [judging agents](judging-agents.md) and [validating a judge](validating-llm-judges.md).
- [Reporting repeated runs](reporting-repeated-runs.md): the average, pass@k and pass^k.
- [Evaluating tool use](evaluating-tool-use.md): BFCL, ToolBench and τ-bench, and the difference between passing once and passing every time.
- [Evaluating agent memory](evaluating-agent-memory.md): what a memory benchmark needs, with four examples.
- [Reliability and safety](reliability-and-safety.md): what an accuracy score leaves out.
- [Broken tasks in SWE-bench](selecting-training-tasks.md#broken-tasks-swe-bench-verified): how a survey of tasks led to SWE-bench Verified.
- [What agent data teaches by accident](what-agent-data-teaches.md#remembering-the-answers): benchmarks that models have memorized or recognized.
- [Developing an agent](developing-agents.md): when in a project to prototype and when to build rigorous evals, and error analysis.
- [Optimization](09-optimization.md#when-to-optimize): using an evaluation to improve prompts or weights.
