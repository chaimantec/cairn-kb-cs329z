# Evaluating tool use: BFCL, ToolBench, τ-bench and pass^k

**Covered in:** [lecture 4](04-tool-use.md), 59:22–1:01:44 and 1:15:12–1:18:20. Slide numbers are lecture 4's.

The lecture covers these benchmarks quickly, so most detail here comes from the slides. They widen step by step: one function call, a chain of real APIs, and a conversation with a customer. For the general terms and the kinds of grader, see [evaluating agents](agent-evaluation.md).

## Ways to check a call

- **Match the structure.** Parse the call into an abstract syntax tree and compare it with known APIs. This separates an invented API from a real API wrongly chosen, and is explained under [Gorilla](learning-to-use-tools.md#gorilla-many-similar-apis-and-a-measure-of-hallucination).
- **Execute it** and look at the result.
- **Check the state** of the system after several calls, for multi-step and multi-turn tasks.

All three are used by BFCL (slide 60, ≈1:15:12).

## BFCL: function calls

The Berkeley Function-Calling Leaderboard (Patil et al., 2025) tests calls in several programming languages (slide 60). Slide 61's examples include choosing among several functions and making several calls in parallel. There is also **relevance detection**: asked for 2 × 3 when the only function is `add`, the right answer is to say that no suitable tool exists (≈1:15:59).

![Slide 61 — Example Function Calls](../raw/images/04-tool-use/slide-61.jpg)

*Lecture 4, slide 61: Left: three kinds of test. Right: the test categories and how many cases each has. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

In the slide's snapshot from November 2025 the best overall accuracy is 77.47, by Claude Opus 4.5. The columns differ a great deal: that model scores 88.58 on offline single-turn calls and 68.38 on multi-turn ones (slide 59). The leaderboard is live, so current numbers will differ.

## ToolBench: real APIs

ToolBench, from [ToolLLM](learning-to-use-tools.md#toolllm-a-large-model-writes-the-lessons), collects real APIs from RapidAPI and has ChatGPT write instructions for them. Some need a single tool, and some need several tools from the same category or collection (slides 62–63). The title of slide 62 says 16k APIs and its bullet says "6000+"; the other slides say 16k.

![Slide 63 — ToolBench / ToolLLM: 16k Real APIs (Qin et al., 2023)](../raw/images/04-tool-use/slide-63.jpg)

*Lecture 4, slide 63: Left: RapidAPI's levels of category, tool and API. Right: instructions are written for sampled sets of APIs. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## τ-bench: a tool, an agent and a user

In τ-bench (Yao et al., 2024) the agent talks to a simulated customer (slide 64, ≈1:16:45). The agent has a policy, for example that basic economy tickets cannot be changed. The user, played by a model, has private instructions, such as wanting to change a flight, or to cancel and rebook if a change is not possible. The agent reads and writes a database with tools, and success is judged on the outcome in the database (slide 69). Lecture 10 uses it as the model for *training* with [simulated users](building-training-environments.md#simulated-users), and lecture 12 places it among [other agent benchmarks](agent-benchmarks.md#τ-bench-a-user-and-a-database).

![Slide 64 — τ-bench: Tool-Agent-User Interaction (Yao et al., 2024)](../raw/images/04-tool-use/slide-64.jpg)

*Lecture 4, slide 64: Left: who knows what. Right: a run in which the agent refuses the change, as policy requires, offers to cancel and rebook, and cancels when the user asks for only that. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

There are 115 retail tasks and 50 airline tasks (slide 65). In the original results, GPT-4o with function calling was best, solving 61.2% of retail and 35.2% of airline tasks. On the retail tasks, native function calling beat both ReAct and Act for all four GPT models charted, and ReAct beat Act for the three GPT-4-class ones (slide 68). The benchmark has since grown: τ²-bench (June 2025) lets the user act too, and 2026 brought versions for voice and for knowledge-heavy tasks, along with fixes to more than 50 of the original tasks (slide 69).

## pass@k and pass^k

Run a task $n$ times and let $c$ be the number of successes. Two different questions can be asked about $k$ tries (slide 65, ≈1:17:32).

**Does at least one succeed?**

$$\mathrm{pass@}k = 1 - \mathbb{E}_{\text{task}}\left[\binom{n-c}{k} \Big/ \binom{n}{k}\right]$$

**Do all of them succeed?**

$$\mathrm{pass}^{\wedge}k = \mathbb{E}_{\text{task}}\left[\binom{c}{k} \Big/ \binom{n}{k}\right]$$

The first suits a setting where you can try several times and keep the best. The second suits a customer: "The user is not going to try your systems eight times", and one failure makes them angry (≈1:17:32).

The two move in opposite directions as $k$ grows. For GPT-4o on retail tasks, both start at about 61% for one try. At eight tries $\mathrm{pass@}k$ is about 89% and $\mathrm{pass}^{\wedge}k$ about 25% (slide 68, values read off a chart). A system that looks good by the first measure can be unreliable by the second, so choose the metric that matches how the system will be used (≈1:18:20). Lecture 1 draws the same line between [accuracy and reliability](reliability-and-safety.md). Lecture 13 returns to both metrics with worked examples: see [reporting repeated runs](reporting-repeated-runs.md).

![Slide 68 — τ-bench results: models, methods and pass^k](../raw/images/04-tool-use/slide-68.jpg)

*Lecture 4, slide 68: Bottom right: the dotted lines (at least one success) rise with k while the solid lines (all succeed) fall. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## Failure modes

Slide 70 lists what goes wrong. It is not discussed in the recording.

| Level | Failure |
| --- | --- |
| Single call | *Selection*: the wrong tool, or a tool when none was needed. *Arguments*: made-up fields, wrong types or units. *Hallucinated tool*: an API that does not exist. |
| Multi-step chain | *Sequencing*: skips a prerequisite, or calls in the wrong order. *Recovery*: repeats the failing call instead of backing off. |
| Conversation | *Policy*: acts where the rules say not to. *Interaction*: assumes instead of asking the user. *Non-determinism*: passes once and fails on the retry. |
