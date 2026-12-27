# Lecture 5 — Frameworks and Orchestration

**Lecturer:** Michael Ryan · Wed Oct 7, 2026 ·
[video](https://www.youtube.com/watch?v=q0Q-Hy8TTps) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) ·
[slide text](../raw/slides/05-frameworks-and-orchestration.md) ·
[transcript](../raw/transcripts/05-frameworks-and-orchestration.md) ·
[code](https://github.com/cs329z/lecture5-frameworks)

This is a hands-on lecture. One small program, which reads an email and puts the event on a calendar, is written in DSPy, then in LangGraph, then in Temporal. Around it Ryan places the frameworks on a map, compares ready-made agent harnesses, and gives advice on building agents that can be debugged. PyTorch lets you write `loss.backward()` instead of deriving gradients, and agent frameworks hide details in the same way; the rest of the course is about those details, and this lecture is about the abstractions (slides 4–5, ≈0:05–0:53).

Slide N here is page N of the PDF. Slides 24–48, 60–75 and 100–117 are screenshots of the notebook, kept as a backup for the live demo. Ryan ran the Temporal program and showed its web interface, but did not walk through the code, for lack of time (≈1:03:41–1:06:04).

## Building an agent and engineering one

An AI system has three pillars: the **system** (a model, workflow or agent), the **data** (training data, rollouts, demonstrations, human feedback) and the **evaluation** (a metric such as pass rate, exact match or an LLM judge). You can throw a system together with only the first. To *engineer* it you need all three (slides 10–12, ≈2:26–3:13).

![Slide 12 — Three Pillars of AI Systems (AI System Engineering)](../raw/images/05-frameworks-and-orchestration/slide-12.png)

*Lecture 5, slide 12: Building the green box alone gives you a system; engineering one takes all three. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## The framework landscape

Systems lie on a spectrum according to where the control flow is (slides 14–16, ≈3:59–6:18). At one end is a single model call. In the middle is a workflow, or compound AI system, where your program decides what happens next. At the other end is an agent, where the model decides.

![Slide 16 — Framework Landscape (the lecture's three parts)](../raw/images/05-frameworks-and-orchestration/slide-16.jpg)

*Lecture 5, slide 16: Part 1 is workflows, part 2 is agents, part 3 is reliability and observability. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

| Level | Examples on the slide |
| --- | --- |
| Model | OpenAI API, Anthropic API, LiteLLM |
| Workflow | [DSPy](dspy.md), [LangGraph](langgraph.md) |
| Agent | SWE-agent, OpenHands ([harnesses](agent-harnesses.md)) |
| Reliability, across all levels | [Temporal](durable-execution-and-observability.md) |
| Observability, across all levels | [Langfuse, MLflow](durable-execution-and-observability.md#observability) |

The levels blend: DSPy and LangGraph can both build agents as well as workflows (≈5:31). See also [workflows and agents](workflows-vs-agents.md).

## DSPy: say what goes in and out

DSPy has three ideas (slide 22, ≈9:25). A **signature** declares the inputs and outputs of a model call. A **module** decides how that call is made, and modules can be combined with ordinary Python. An **optimizer** rewrites the prompts, or tunes the weights, to raise a metric. Ryan discloses that he worked on DSPy and is biased toward it (≈8:38).

The optimizer demonstration asks whether a small open-weights model can do the same task (≈26:23). Extracting events from 20 test emails, GPT-5.4 nano is right on all of them and Gemma 3 12B on 55%. After DSPy's GEPA optimizer rewrites the small model's instructions, using 30 training emails, it is right on all 20. Only the instructions changed (slides 40–44, ≈30:21–31:57). Code, the optimized prompt and the questions it raised are on [DSPy](dspy.md); how GEPA works is on [prompt optimization](prompt-optimization.md#gepa-evolve-prompts-on-the-pareto-frontier).

## LangGraph: draw the control flow

LangGraph describes the same program as a graph (slides 53–58, ≈42:00–43:33). A shared **state** holds the data, **nodes** are functions that read and write it, and **edges** say what runs next. Some edges are conditional. An agent is a small graph with a loop between a model node and a tools node.

![Slide 56 — Outline of a LangGraph Workflow (Edges)](../raw/images/05-frameworks-and-orchestration/slide-56.png)

*Lecture 5, slide 56: The state box is shared by the whole graph. Dashed edges are conditional. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

![Slide 70 — Graph](../raw/images/05-frameworks-and-orchestration/slide-70.jpg)

*Lecture 5, slide 70: The calendar program as a graph: if no event is found in the email, the route goes straight to the end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

Asked for the main difference, Ryan says he thinks DSPy is built more around regular Python control flow and optimizing your prompts, and LangGraph more around orchestrating robust graphs. They can be combined, with DSPy calls inside LangGraph nodes, and the choice is partly a matter of preference (≈49:43–50:29). Code is on [LangGraph](langgraph.md).

## Agent harnesses

The **harness** is everything in an agent except the outside world: the tools, memory, context management and execution built around the model (slide 80, ≈55:51). The lecture compares four open ones, Mini SWE-Agent, OpenHands, Pi and OpenClaw, to make one point: there is no single way to build one, and the choices matter (≈59:00). On Terminal-Bench 2 the same model succeeds at different rates in different harnesses. Claude Haiku 4.5 ranges from 31.1% to 47.8% (slide 86).

![Slide 80 — What is an Agent Harness?](../raw/images/05-frameworks-and-orchestration/slide-80.jpg)

*Lecture 5, slide 80: The red outline is the harness with its model; only the environment is outside it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

Details, and a harness whose code is written by a model, are on [agent harnesses](agent-harnesses.md).

## Orchestration and telemetry

Models are taking on longer tasks, so the machinery under them has to keep running, and you need to see what happened when it did not (slides 92–93, ≈1:02:07). **Temporal** runs each step that can fail as an *activity*, records its result on a server, and retries it when it fails. In the demo an emoji-picking step fails twice and then succeeds, without restarting the program (slides 108–111, ≈1:05:16). Between them, **MLflow**, **LangSmith** and **Langfuse** show inputs, outputs, tokens, latency and cost (slides 119–121, ≈1:06:04–1:06:51). See [durable execution and observability](durable-execution-and-observability.md).

![Slide 98 — Temporal Execution Model](../raw/images/05-frameworks-and-orchestration/slide-98.png)

*Lecture 5, slide 98: Your code defines activities and links them into a workflow; the server holds the queues and the history. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## Best practices

**Keep it simple** (slide 124, ≈1:07:39–1:09:10). You may not need an agent. Putting the events in your email on your calendar is a narrow task and suits a workflow, which is more reliable and easier to debug. Managing your calendar is open-ended and may need an agent. In that case, think carefully about which tools to include. With a lot of data for a task such as information extraction, you may even prefer to train a single model for it.

**Make failures observable and recoverable** (slide 125, ≈1:09:10). Trace model calls, tool calls, state changes and errors. Set timeouts, retry limits and budgets. Errors can also go back to the agent, as Claude Code does when it blocks a command and tells the model what to do instead (≈1:09:58). The research example is **Shepherd**, in which a meta-agent watches another agent and can revert or fork its run (slide 126, ≈1:09:58–1:10:44). With the meta-agent, the pass rate on a pair-coding benchmark goes from 28.8% to 54.7% with the stronger of two overseers.

![Slide 126 — Example: Shepherd](../raw/images/05-frameworks-and-orchestration/slide-126.jpg)

*Lecture 5, slide 126: Top left: the meta-agent intercepts a buggy edit, reverts it, and forks a new branch that passes. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

**Run evaluations** (slides 127–128, ≈1:10:44–1:13:06). Design decisions are best grounded in evals, and building one is probably among the first things to do in a project. Choose metrics that fit, including cost and latency, and test edge cases and failures as well as the happy path. Ryan argues for an eval from your own domain. Headline benchmarks such as SWE-bench are the wrong target unless you are building a general coding harness: a calendar agent needs a calendar eval.

**Know what frameworks cost you** (slide 129, ≈1:13:52–1:15:22). They move you away from the details, so make sure you understand what happens underneath. Failures are hard to locate in long chains, so look at the traces. And your system now depends on someone else maintaining a library.

[Developing an agent](developing-agents.md) compares this advice with Andrew Ng's.

## Questions from the room

Questions about DSPy and LangGraph themselves are answered on [their](dspy.md#questions-from-the-room) [pages](langgraph.md#questions-from-the-room).

- *What is the difference between observability and reliability?* In practice they blend, and Ryan says he is drawing a line where there is not necessarily one. Observability tools show you an error so that you can fix it. Reliability tools also handle it, by bringing a crashed process back (≈7:51–8:38).
- *I need consistent output format over a huge dataset. Which tool?* Both handle structured output well. For massive distributed execution Ryan would maybe lean toward LangGraph, and you could use DSPy inside it (≈52:01–52:48).
- *Can an open harness run on a chat subscription instead of paying per API call?* People have done it, but it may be against some providers' terms of service, so read them. Claude Code itself works with a subscription (≈1:01:19–1:02:07).
