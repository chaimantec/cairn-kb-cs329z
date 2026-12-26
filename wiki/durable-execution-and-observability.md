# Durable execution and observability

**Covered in:** [lecture 5](05-frameworks-and-orchestration.md), 1:02:07–1:07:39 and 1:09:10–1:10:44. Slide numbers are lecture 5's. In class Ryan ran the Temporal program and showed its web interface but did not walk through the code, so the explanation of the code here follows the slides and the comments in it.

Agents run for longer and longer. The lecture shows METR's chart of the length of task, measured in *human* working time, that models complete half of the time: a few seconds for GPT-2, minutes for GPT-4, about 12 hours for Claude Opus 4.6 (slide 92, values read off the chart, ≈1:02:07). If the machine running a long agent has a problem, the task fails, so the infrastructure must be reliable, and logs are needed for debugging (slide 93, ≈1:02:55).

![Slide 92 — Why is orchestration/telemetry needed?](../raw/images/05-frameworks-and-orchestration/slide-92.jpg)

*Lecture 5, slide 92: The vertical axis is how long the task takes a person, on a log scale, not how long the model runs. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

**Reliability and observability** overlap. An observability tool shows you the error. A reliability tool also recovers from it (≈7:51–8:38).

## Temporal

Temporal separates your code from a server that keeps track of it (slides 95–98, ≈1:02:55–1:03:41):

- An **activity** is a unit of work that can fail, such as a model call or a write to a calendar.
- A **workflow** links activities together.
- **Workers** are the processes that run them.
- The **server** holds the queues of work and a stored history of everything that ran.

![Slide 98 — Temporal Execution Model](../raw/images/05-frameworks-and-orchestration/slide-98.png)

*Lecture 5, slide 98: Left, your code and its workers. Right, the server with queues, history and storage. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

The calendar program from the [DSPy](dspy.md) page becomes three activities and one workflow (slide 102, shortened here):

```python
RETRY = RetryPolicy(initial_interval=timedelta(seconds=1), maximum_attempts=5)

@workflow.defn(sandboxed=False)
class CalendarWorkflow:
    @workflow.run
    async def run(self, email: str) -> str:
        details = await workflow.execute_activity(extract_event, email,
            start_to_close_timeout=timedelta(minutes=1), retry_policy=RETRY)
        if details is None:
            return "no event found in email"
        ...
```

The workflow itself must be deterministic, with no model calls or I/O of its own, because Temporal re-runs it from the record. Everything that can fail goes in an activity (comment on slide 102).

**Retries** (slides 108–111, ≈1:05:16). An activity is made to fail twice with "503 Service Unavailable". The server retries only that step under the policy, and the third attempt succeeds. The earlier extraction is not repeated.

![Slide 111 — Retrying Flaky Activities](../raw/images/05-frameworks-and-orchestration/slide-111.png)

*Lecture 5, slide 111: The long bar is the emoji step: two failed attempts, then success, shading from red to green. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

**Surviving a crash** (slides 113–117, not discussed in class). A reminder workflow adds an event and then sleeps for 20 seconds. The worker is killed during the sleep, and the server still reports the workflow as running. When a worker returns, the timer fires and the workflow finishes. The model steps are not run again, since their results were recorded, so the calendar has one "Lab meeting" and not two.

![Slide 117 — Server Based Timing](../raw/images/05-frameworks-and-orchestration/slide-117.png)

*Lecture 5, slide 117: The orange timer runs on the server for the whole 20 seconds, although the worker was stopped during it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## Observability

These tools record what a system did. Ryan says they all do similar things, such as showing inputs, outputs and what was executed (slides 119–121, ≈1:06:04–1:06:51):

- **MLflow** shows each call with its inputs and outputs.
- **LangSmith** belongs to the LangChain and LangGraph family, and shows runs, tokens, latency and evaluation scores.
- **Langfuse** also charts latency and cost over time, and adds up costs and scores.

![Slide 119 — MLFlow](../raw/images/05-frameworks-and-orchestration/slide-119.jpg)

*Lecture 5, slide 119: MLflow: one model call with its input and output. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

![Slide 120 — LangSmith](../raw/images/05-frameworks-and-orchestration/slide-120.jpg)

*Lecture 5, slide 120: LangSmith: a list of runs with latency and feedback scores, and filters to find the slow or bad ones. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

![Slide 121 — LangFuse](../raw/images/05-frameworks-and-orchestration/slide-121.jpg)

*Lecture 5, slide 121: Langfuse: latency, cost, traces and evaluation scores over a month. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## Practices

Trace model calls, tool calls, state changes and errors. Set timeouts, retry limits and execution budgets. Log outputs, and diagnose failures from them (slide 125, ≈1:09:10). An error can also be handed back to the agent to try again (≈1:09:58). **Shepherd** goes further and gives a *meta-agent* the ability to observe, revert and fork another agent's run (slide 126, ≈1:09:58–1:10:44).

![Slide 126 — Example: Shepherd](../raw/images/05-frameworks-and-orchestration/slide-126.jpg)

*Lecture 5, slide 126: Bottom: results for three uses of a meta-agent. In (a), pass rate rises from 28.8% to 45.3% or 54.7%. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

In the lecture's phrase, evals, monitoring and durable execution are "what separates building agents from engineering agents" (slide 122).
