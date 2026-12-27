# Scaffolds for coding agents, from SWE-agent to 100 lines

**Covered in:** [lecture 15](15-coding-agents.md), 43:44–45:16 and 1:00:01–1:13:20. Slide numbers are that lecture's. "Scaffold" and [harness](agent-harnesses.md) mean the same here. [SWE-agent](swe-agent.md) has its own page.

After SWE-agent came what slide 64 calls "an explosion of scaffold innovations". Two questions run through them. Should the model decide the steps, or should code? And how much tooling does a model need? By now the field has answered both in the same direction: let the model decide, and keep the tooling small.

![Slide 64 — Agents: the explosion of scaffold innovations on SWE-Bench Verified](../raw/images/15-coding-agents/slide-64.jpg)

*Lecture 15, slide 64: Scores reported on SWE-bench Verified over time. The blue line is the best so far, from about 0.17 in 2024 to about 0.95 in 2026. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Two camps: agents and workflows

In an agent such as SWE-agent the model gets a terminal and no instructions about the order of work. If it wants to reproduce the bug first, it can. In a workflow the phases are fixed: first find the files, then repair (≈1:00:47). [Workflows and agents](workflows-vs-agents.md) explains the difference in general. In 2024 and early 2025 researchers pursued both, and "by mid 2025, essentially all AI coding systems are agent based" (slide 65). John Yang links this to the models getting better (≈1:00:47–1:01:33).

| System | Who decides the steps | Main idea |
| --- | --- | --- |
| SWE-agent | the model | an interface designed for models |
| AutoCodeRover | code, with loops | much better retrieval, then patching |
| OpenHands | the model | more tools, more benchmarks |
| Agentless | code | localize, repair, validate |
| SWE-Search | a tree search around the model | explore many paths and back up |
| CodeMonkeys | code around many runs | generate many solutions, then choose one |
| mini-SWE-agent | the model | about 100 lines, Bash only |
| live-SWE-agent | the model | the model writes its own tools |

## AutoCodeRover: better retrieval

AutoCodeRover (Zhang et al., 2024) came right after SWE-agent. Its view was that models could not yet be trusted with the overall plan, but could do specific things when given the right information (≈1:01:33). It improves SWE-bench's retrieval baseline in two stages, each with a loop (slide 66). In the first, the model calls search functions until it judges that it has enough context to name the buggy places. In the second, it writes a patch, and tries again if the patch cannot be applied.

The second loop answers a practical problem. In the original SWE-bench baseline the model had to write the patch itself, in the format that `git diff` prints, which is a "pretty tricky format". An agent does not have to: it edits the files, and `git diff` then produces the patch (≈1:02:20).

![Slide 66 — Agents: AutoCodeRover](../raw/images/15-coding-agents/slide-66.jpg)

*Lecture 15, slide 66: Two stages, each with its own test: is the context sufficient, and can the patch be applied?. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## OpenHands: more tools, more tasks

OpenHands (Wang et al., 2024) is close to SWE-agent in design and built out the infrastructure around it, with Python, a shell and a browser in a sandbox (slide 67, ≈1:02:20–1:03:07). New tools showed new abilities: give a model a way to view images, and it turns out that it can use them. That led to benchmarks beyond the original, such as SWE-bench Multimodal, where the issue is an image or a video (≈1:03:07–1:03:54).

It was evaluated on 15 benchmarks for software, web browsing and general assistance. The slide asks: "Coding agents = general agents?" John Yang's answer is yes: many kinds of task can be brought into a terminal, and the last two years have borne that out (≈1:03:54–1:04:41).

![Slide 67 — Agents: OpenHands](../raw/images/15-coding-agents/slide-67.jpg)

*Lecture 15, slide 67: Left: the 15 benchmarks. Right: every action and observation passes through one event stream, between the agent and a sandbox. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Agentless: a fixed pipeline

If you want to look at one workflow, John Yang would choose Agentless (≈1:04:41). It "removes the decisions entirely": localize, repair, validate (slide 68). A model narrows the search from files to classes and functions to lines. It writes several patches. Then it writes tests that reproduce the bug, and uses them to filter and rank the patches. The slide says that it "stays competitive at a fraction of the cost".

![Slide 68 — Agents: Agentless](../raw/images/15-coding-agents/slide-68.jpg)

*Lecture 15, slide 68: Localization (blue) narrows from files to lines, repair (purple) writes several patches, validation (green) tests and ranks them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

What he finds interesting is how it draws on older research on programming languages, such as syntax trees, or a graph of which function calls which, as context for the model. He says that this helps (≈1:05:27). The figure on slide 68 shows a listing of the repository's structure, and no such graph.

For a long time OpenAI tested its reasoning models on SWE-bench with this kind of fixed pipeline and not with an agent (≈1:05:27–1:06:13).

## SWE-Search and CodeMonkeys: more compute at test time

SWE-agent commits to one trajectory. **SWE-Search** (Antoniades et al., 2024) explores many with tree search. It rates the states it reaches and turns back from dead ends (slide 69). All five models tested on SWE-bench Lite gain: GPT-4o goes from 25.7% of issues without search to 31.0% with it, and Qwen 2.5 72B from 18.0% to 24.7%. (The table prints a mean gain of 23%. Its percentages are shares of the higher score; measured from the lower score, as is usual, the mean is about 30%.)

![Slide 69 — Agents: SWE-Search](../raw/images/15-coding-agents/slide-69.jpg)

*Lecture 15, slide 69: Left table: every model gains from search. Right: a tree of actions, with green, orange and red outlines for states rated high, medium and low. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**CodeMonkeys**, from Stanford, starts from the meaning of $\mathrm{pass@}k$ ([explained here](reporting-repeated-runs.md)). If one of 100 runs would solve the task, do 100 runs when the task arrives, and add a step that picks the right one (≈1:06:13–1:06:59). It is only described aloud and has no slide.

Both show that the more [compute at test time](test-time-scaling.md) you spend, the better the performance, and this in turn encouraged people to train on such runs (≈1:06:59).

## The return to simplicity

Complicated harnesses raised a worry: is this set of tools and prompts fitted to Claude rather than to GPT (≈1:07:48)? John Yang's account of what changed, offered as what he thinks happened inside the frontier labs, goes as follows (≈1:07:48–1:10:14).

1. The labs decided that a model should work well in anybody's harness.
2. So they trained models to solve the same problem in many harnesses, and not only in their own.
3. Solving a problem with different tools also makes the model better at the problem.
4. In effect, "the model is almost like consuming the harness". A harness is a stopgap for something the model does badly. With enough training the model no longer needs it.

Models no longer stumble over `sed`, so the harness can shrink. When the source code of Claude Code leaked, it showed an agent loop that is "really, really simple" apart from some compaction. Most of the code is features for the user, such as plugins and rewinding (≈1:10:14–1:11:01). A model that can write Bash and reach the internet has "pretty much all it needs" (≈1:11:01).

This is not the whole story: [overfitting to a harness](what-agent-data-teaches.md#overfitting-to-the-harness) describes a model that failed when moved to a different one.

**mini-SWE-agent** (Lieret et al., 2025) is the direct descendant of SWE-agent. By John Yang's account SWE-agent had at some point grown to hundreds of thousands of lines. The new one is about 100 lines of Python, with Bash as the only tool, and scores above 74% on SWE-bench Verified by its own documentation (slide 70, ≈1:11:01–1:11:47). "Back to InterCode!", says the slide. How it executes commands is on [agent harnesses](agent-harnesses.md#four-open-harnesses).

![Slide 70 — Agents: mini-SWE-agent](../raw/images/15-coding-agents/slide-70.jpg)

*Lecture 15, slide 70: The documentation of mini-SWE-agent, whose question is whether an agent 100 times simpler could work nearly as well. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**live-SWE-agent** (Xia et al., 2025) adds a line to its prompt: "You can also create your own tools to help with your workflow". If the model notices that it repeats an action, it writes a script that does five turns of work in one (≈1:11:47–1:12:34). With Gemini 3 Pro it reaches 77.4% on SWE-bench Verified, against 74.2% for mini-SWE-agent with the same model (slide 71). So perhaps people do not need to design the tools at all (≈1:12:34).

![Slide 71 — Agents: live-SWE-agent](../raw/images/15-coding-agents/slide-71.jpg)

*Lecture 15, slide 71: Left: resolve rates, with live-SWE-agent in green. Right: the agent writes a tool, uses it, and is asked to reflect on whether another would help. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## From harnesses to recursive self-improvement

John Yang traces a line from this work to today's talk of recursive self-improvement, "RSI" (≈43:44–45:16). In 2024 people asked what a harness should look like. In 2025 they pointed the harness at itself, as in the [Darwin Gödel Machine and Meta-Harness](agents-as-optimizers.md). Once that seemed to work, the question moved back a step at a time: can an agent improve the training after pre-training, and then pre-training itself? Without coding agents, he says, "you can't really make an argument for RSI", because a lot of it is based on them.

The market followed. Devin was announced with 13.86% on SWE-bench, and coding became a business for Cognition, Cursor, Factory and the model makers (slide 72). SWE-bench went from about 2% to 98% as of the Opus 5.5 model card, by John Yang's figures, and he calls fixing a basic GitHub issue "borderline solved" (≈1:13:20). [What to measure next](coding-benchmarks.md#what-comes-after-swe-bench) is the lecture's last topic.
