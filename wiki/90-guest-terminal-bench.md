# Guest lecture — Evaluating agents: Terminal-Bench and Harbor

**Lecturers:** Alex Shaw and Ryan Marten (Laude Institute) · Mon Oct 26, 2026, between lectures 9 and 10 ·
[video](https://www.youtube.com/watch?v=7GW-9ug2nvw) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf) ·
[slide text](../raw/slides/90-guest-terminal-bench.md) ·
[transcript](../raw/transcripts/90-guest-terminal-bench.md)

Two creators of Terminal-Bench explain why evaluation is becoming the main work of building software, and how to do it well for agents. Shaw gives the argument: programs used to be written as rules that you could read, and now they are increasingly learned or generated, so you find out what they do by testing them. Marten then turns this into practice, with Terminal-Bench as the example benchmark and Harbor as the framework for building others.

The recording has no lecture number, because the course numbers only its own lectures. The site's file for it is `lecture10.pdf`, but the video called "Lecture 10" is [another one](10-data-for-agents.md). Slide N here is page N of that PDF. The captions do not say which of the two is talking, so a few answers below are credited to "the speakers".

## From writing rules to checking outputs

**Deductive software.** In the 1940s you gave the processor numbers, in the early 1950s assembly, and in the late 1950s high-level code such as Fortran (slides 2–9, ≈0:54–2:29). All of it works the same way: a person writes the rules, and the program applies them to new inputs (slide 11, ≈4:47). Shaw quotes Tony Hoare, who wrote in 1969 that everything a program will do can, in principle, be found out from its text "by means of purely deductive reasoning" (slide 10, ≈3:16).

**Inductive software.** Machine learning turns this around. You give inputs and outputs, and training infers the rules (slide 15, ≈6:22–7:09). You know how good the inferred rules are only by evaluating them on more examples. LLMs are the same thing with text as input and output, and in agents that text is turned into commands and programs that run on a computer (≈8:45–10:17).

Shaw's thesis is that all digital technology is slowly becoming inductive (slides 19–20, ≈11:03–12:34):

1. **Models** always were: they are learned from data.
2. **Agents** are, because the model calls inside them are stochastic. You cannot read an agent's code and know what it will do, so you develop it through evaluations.
3. **Software itself** is becoming so, because agents generate it. François Chollet's advice is to treat generated code as "a blackbox artifact" managed "via empirical evaluation, like with any ML model" (slide 21). Shaw adds that you could in theory read it all, but that there will be too much of it (≈12:34).

The way of working changes with it. The old life cycle is a line: specification, implementation, test, deploy. The new one is a loop: set an objective, build an evaluation, run experiments, optimize, and go back to the evaluation (slides 16 and 22, ≈7:09–8:45 and ≈13:21).

![Slide 22 — (Old SWE lifecycle and the new one)](../raw/images/90-guest-terminal-bench/slide-22.jpg)

*Guest lecture (Terminal-Bench), slide 22: The old life cycle runs in a line; the new one loops from optimization back to evaluation. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

**A small example.** In 2020, a function that extracts a phone number used a regular expression. Run it a million times and you know what comes out. In 2026 the same function calls a model. It is better by most measures, since it catches more kinds of phone number, but Shaw is "not 100% confident" that it gives the same output every time, and agents get much harder tasks than this (slides 24–25, ≈14:07–14:54).

![Slide 25 — (The same program in 2026)](../raw/images/90-guest-terminal-bench/slide-25.jpg)

*Guest lecture (Terminal-Bench), slide 25: The regular expression (red) is replaced by a model call (green). The program is more general, and less predictable. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

**Who are the evaluators?** Specification created a whole profession, software engineering. Shaw thinks the role of people is moving from specification and implementation toward evaluation, and says "the jury is still out" on whether that means a new kind of job or existing jobs that change (slides 26–28, ≈14:54–15:41). Part of the difficulty is that the data looks strange. For a model that predicts house prices, training and test data are a table. For automating the front desk of a dental practice, it is hard to picture either (slide 29, ≈16:28). The rest of the lecture is about what that data looks like for agents.

## Terminal-Bench and Harbor

The insight behind Terminal-Bench is that "bash is the one tool to rule them all" (slide 31, ≈17:14–18:00). Language models read and write text, the terminal is text, and from it you can run any program. Since that covers so much, the tasks came from a large community, over 171 contributors (slide 33, ≈18:49–19:36).

![Slide 31 — 1 insight: bash is the one tool to rule them all](../raw/images/90-guest-terminal-bench/slide-31.jpg)

*Guest lecture (Terminal-Bench), slide 31: Starting a server takes many clicks in the web console (left) and one command in the terminal (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

Terminal-Bench is one benchmark; **Harbor** is the set of tools that came out of building it, so that others can build their own (slide 39, ≈24:18). See [Terminal-Bench and Harbor](terminal-bench-and-harbor.md) for its origin, results and design.

## Evaluating an agent

An agent acts in an environment, so an evaluation needs more than a question and an expected answer: a place to act, and logic that checks what the agent did there (slide 41, ≈25:51). [Evaluating agents](agent-evaluation.md) defines the terms (task, trial, verifier, trajectory, harness), compares kinds of grader, and covers the infrastructure and the other ways to evaluate.

[Writing agent tasks](writing-agent-tasks.md) is the most practical part of the lecture. It covers the instruction, the environment, the verifier, reward hacking, the reference solution, quality checks, and what to do when a published task turns out to have a bug.

## Questions from the room

- *How do you sandbox agents, when each task may need different access?* Marten asks whether the student means internet access or isolating the runs. For isolation, it is built into Harbor: every trial is independent and shares no state with another. They began with local Docker, and moved to cloud sandboxes once they had hundreds or thousands of trials to run (≈35:12–36:46).
- *How does Harbor handle an agent that must ask a user for more information, instead of getting everything in the instruction?* You make the user part of the environment. The instruction goes to a user agent, which then talks to the agent being evaluated, over ACP. The student points out that this simulated user must itself be reliable. The answer is that this is the same problem as using an agent as a judge: one more source of randomness to tune, with no silver bullet. You could build an eval for the simulated user too, and so it is "evals all the way down" (≈56:56–59:18; the question is partly garbled in the captions).
- *How do Terminal-Bench and SWE-bench relate?* In method, SWE-bench is a subset: any of its tasks could be written as a Terminal-Bench task, but not the reverse. In content they differ. SWE-bench is about software engineering in real, large code bases, and agents tend to use many more tokens on it. Terminal-Bench is more diverse, and takes less directly from real-world data (≈1:00:05–1:00:52).
- *How do you make environments that reflect how people really work?* Choose which kind of realism you are after. One is mess, such as a simulated laptop with files scattered in several versions. Another is infrastructure, such as a company's microservices, which Harbor can represent with several containers (≈1:00:52–1:02:24).
- *How do you know that the tasks represent the ability you care about?* Tools can only do part of it; the rest has to come from someone who understands the task. That is why the speakers put their time into Harbor. They do not expect to be the ones whose benchmarks define the frontier for ten years, and would like people in every industry to build narrow evals for what they know deeply (≈1:02:24–1:04:46).
- *Where will this be in ten years?* The present format, one neat package per task, will probably look as simple as sentiment classification looks now. In the nearer term there is still "a lot of gasoline left in the tank": wider coverage, more complex environments and longer tasks (≈1:05:32–1:07:07).
- *What made you start?* One answer is about method: take an idea that may not be unique and implement it at an unreasonably high level of quality, pushing one or two dimensions that people care about further than anyone has. Shaw adds that the K Prize gave him the context, and that the team was a strong one (≈1:07:07–1:07:53).
- *Could an agent watch someone at the dental office's front desk and create the evals by itself?* Marten likes the idea of making offline evals from online observation. Watching usually gives you the instruction, and perhaps part of the environment. It does not give you the verifier, the hardest and most valuable part, because one observed run is a single data point for a decision boundary. So for now, capture real situations, use synthetic data to turn them into offline evals, and have a person check the verifier (≈1:08:42–1:11:05).
- *Should companies publish all their traces, and not just a number?* He thinks that would be best. The community finds reward hacks and odd behavior in published runs. Someone plotted the size of the script each model delivered, which showed which models write bloated code (≈1:11:56–1:12:43).

Questions about task checks and about changing a published benchmark are on [writing agent tasks](writing-agent-tasks.md#questions-from-the-room).
