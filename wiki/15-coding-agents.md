# Lecture 15 — Coding and software agents

**Lecturer:** John Yang · Mon Nov 30, 2026 ·
[video](https://www.youtube.com/watch?v=kx6314HoVPI) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) ·
[slide text](../raw/slides/15-coding-agents.md) ·
[transcript](../raw/transcripts/15-coding-agents.md)

This lecture defines what a coding agent is and tells how the field got here: from compilers to language models, and then through a back-and-forth between benchmarks and agents, each making the other better. Many of the benchmarks and harnesses have appeared before in the course. The point here is why one led to the next (≈1:39, ≈21:03). It is John Yang's own research area and his last lecture of the course (≈0:05).

The site's file for this lecture is `lecture18.pdf`, because the site counts guest sessions and the fireside chat. Slide N here is page N of that PDF.

## What is a coding agent?

A coding agent is a [ReAct](reasoning-in-agents.md) loop in a terminal: "the environment is a terminal, and the action space is bash code" (slide 7, ≈4:44–5:30). The model writes a command, reads what it prints or looks at which files changed, and goes on. ReAct itself leaves open what the environment and the actions are, and this definition fills them in.

![Slide 9 — What's a Coding Agent?: the write-execute loop, step 1](../raw/images/15-coding-agents/slide-9.jpg)

*Lecture 15, slide 9: The first step of an agent that has to rebuild a program: it runs a command and reads the output. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

The other half of the definition is the tasks. They began with completing functions and fixing bugs, and turned out to include almost anything that can be done from a terminal (≈5:30–6:15).

## Before language models

Compilers in the 1950s were the first machines to write code for people. Then came **program synthesis**, which derives a program from a formal specification or searches for one that fits examples. In the 2010s researchers argued that code is much like natural language, and brought over its neural methods: code2vec, NL2Bash, CodeBERT. Generated code was scored by its similarity to a reference, with CodeBLEU. [Machines that code](code-generation-history.md) tells the story.

![Slide 13 — Machines that Code: timeline from symbolic synthesis to neural code generation](../raw/images/15-coding-agents/slide-13.jpg)

*Lecture 15, slide 13: From code (bottom) to natural language (top) as the way to say what you want. HumanEval, in red, is the last point. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Benchmarks, part 1: three observations

1. **Similar code is not correct code.** HumanEval (2021) runs the code against unit tests.
2. **Coding is interactive.** InterCode gives the model a terminal and several turns.
3. **Real problems are much harder.** SWE-bench (2023) uses issues from real repositories.

So the grading, the setting and the problems became realistic, one after the other (≈37:24). [Benchmarks for coding](coding-benchmarks.md) covers each step with results.

![Slide 29 — Observation 1: same behaviour, very different code (BLEU against tests)](../raw/images/15-coding-agents/slide-29.jpg)

*Lecture 15, slide 29: Why similarity fails: the candidate with the higher BLEU score is the wrong one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Agents: the scaffold grows, then shrinks

Putting a model in a terminal was not enough for SWE-bench. **SWE-agent** showed that the layer between model and computer can be designed: an edit command that rejects broken edits, search results in one list, a note when a command prints nothing. GPT-4 Turbo went from 1.31% with retrieval to 12.47% (slide 61, ≈53:51). See [SWE-agent and the agent-computer interface](swe-agent.md).

![Slide 56 — Agents: introducing SWE-agent and the Agent-Computer Interface](../raw/images/15-coding-agents/slide-56.jpg)

*Lecture 15, slide 56: SWE-agent: commands and feedback both pass through an interface made for the model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

Many systems followed, some letting the model decide and some fixing the steps in code. By mid 2025 nearly all let the model decide. And harnesses became simple again, because models were trained in many harnesses until they no longer needed the help. mini-SWE-agent has about 100 lines and one tool. [Scaffolds for coding agents](coding-agent-scaffolds.md) compares eight systems.

![Slide 64 — Agents: the explosion of scaffold innovations on SWE-Bench Verified](../raw/images/15-coding-agents/slide-64.jpg)

*Lecture 15, slide 64: The best score reported on SWE-bench Verified (blue line) rose from about 0.17 to about 0.95 in some two years. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

"The harness is almost a stopgap for something that the model doesn't do well" (≈1:09:26). That is the lecture's main idea about harnesses. [Agent harnesses](agent-harnesses.md) has comparisons of today's harnesses.

## Benchmarks, part 2: what now?

A harder benchmark leads to better agents and models, and these call for a harder benchmark (slides 75 and 84). With basic GitHub issues nearly solved, new benchmarks ask for large artifacts, machine learning research, whole code bases, security, and agents that find the problems themselves. They are on [benchmarks for coding](coding-benchmarks.md#what-comes-after-swe-bench).

John Yang ends "on a more optimistic note". People worry about what is left for them to do. In evaluations, agents and building models, he says, "there's still things to do in the near term" (≈1:21:57). Andrew Ng gives a different answer to the same worry: [verifiable tasks and judgment tasks](judgment-and-verifiable-tasks.md). Whether people should still review agents' code is [debated here](reviewing-ai-code.md).

## Questions from the room

- *How do you reward a conversation of many turns?* Either by its outcome or also by its process. Coding mostly rewards the outcome, because rewards for the process lead to odd behavior in training (≈30:23–32:43). [More on this](coding-benchmarks.md#reward-the-result-or-the-way-there).
- *And for customer support agents?* (Partly inaudible.) τ-bench is a good example. It checks the database after the conversation, for example whether the order is canceled (≈32:43–33:29).
- *When writing a paper, how do you order experiments and ablations, and how do you know that a score is good enough?* (Partly unclear in the recording.) Main results first. Run agents three to five times and give confidence bounds. Ablations may use a part of the test set (≈56:11–57:45). [More on this](swe-agent.md#how-to-run-such-experiments).

## Where slides and speech differ, and what was rushed

- **When SWE-bench Verified went out of use.** John Yang says around 2025 at one point (≈42:09) and 2026 at another (≈1:00:01). Slide 76 shows it reported for Claude models until the middle of 2026.
- **HumanEval's sampling.** He speaks of 100 generated solutions (≈27:17). The paper's text on slide 33 says 200, with $k$ up to 100.
- **Passed over quickly:** SWE-agent's search tool (slide 59) and the benchmarks in the last five minutes, so those passages rest more on the slides. CodeMonkeys and the simplicity of Claude Code's loop are only spoken about.
- **Announced but not treated.** The course site's description and the video title promise the architecture of Claude Code. The lecture says only that its loop is simple (≈1:10:14–1:11:01).

The guest lecture on SWE-bench by its authors, referred to several times, is not in this knowledge base. Its video is in the [schedule](course-logistics.md#schedule). The next and last lecture is on [proactive agents](16-proactive-agents.md).
