# Developing an agent: from prototype to production

**Covered in:** the [fireside chat with Andrew Ng](91-fireside-chat-andrew-ng.md), 0:51–8:33 and 11:40–14:02. All times are that session's unless marked. Related advice from [lecture 5](05-frameworks-and-orchestration.md#best-practices) and the [Terminal-Bench guest lecture](90-guest-terminal-bench.md) is at the end.

How should you work when you build an agent? Andrew Ng's answer has two parts. The process changes with the stage of the project, and at every stage you find out what to do next by looking at where the agent fails.

It is not guesswork. Ng has often seen experienced AI people look at the same project and give much the same advice on what to try next. The agreement is not perfect but "actually pretty high", which suggests that there is a method behind it (≈1:36).

## Two ways of working, and the change between them

| | Early in a project | Late in a project |
| --- | --- | --- |
| Process | quick and dirty: build something, look at it, change the prompt or a tool | rigorous evals and regression tests that run automatically (CI) |
| Speed | fast | "frankly, slower" |
| What it gives | often 0% to 80% accuracy quite quickly | one percentage point at a time, to 90%, 95% or 98%, whatever you need to deploy |
| If you use only this | improvements and regressions alternate, and you hit a ceiling below production quality | you cannot run a fast cycle of building something, looking at it and changing it |

(≈2:23–3:55.)

Teams fail in both directions. Some know only the quick process: they prompt a coding agent, reach 80%, and then keep adding and removing tools without getting further. Others, often people who have only worked in large companies, know only the rigorous one. What is difficult is to master both and to move gradually from one to the other (≈3:55–4:40).

As an example of the quick end, Ng built four versions of a design over a weekend, showed all four to the team, and discussed which to choose (≈3:55).

## Why you cannot plan it all in advance

Traditional software is relatively predictable. It is not completely deterministic, since networks and databases fail, but most of the time you can predict what code written to a specification will do. AI systems are different, whether agents or supervised learning. They were built by training on data, and "often we just don't quite know what happened in the data, what happened in the learning process". So building them is much more iterative, and it is possible to overthink it (≈5:26–6:13).

Suppose you build your own coding agent. Where will it fail? Perhaps at compacting its memory, following instructions, using its tools, or guessing what the user wants, or perhaps it uses too many tokens. Unless you have built one before, it is very hard to know, and easy to pick the wrong thing. You might spend three months on better tools when a simple set would have been enough. Ng would give it a bash shell, a sandbox and guardrails, and see what works (≈7:00–7:47).

The same holds for the world outside the agent. Ng once used a public API whose real rate limits were far below what the company's website said. Only trying it showed that (≈7:47–8:33).

**Do it safely.** Quick does not mean careless. A prototype needs suitable sandboxing and monitoring, so that it does not do damage or erase your production data (≈7:47). [Writing and reviewing code with AI](reviewing-ai-code.md#trust-without-reading) has Ng's example of a sandbox that comes from the tools themselves.

## Error analysis: compare with what a person would do

Error analysis means finding out *where* the agent went wrong, and letting that decide what to work on. It is easiest when the agent automates something people can already do (≈11:40–13:15).

Ng's example is a business workflow: download an invoice, extract it from the PDF, let a model process and tag it, and route it to the right place. People know what a good result looks like after every step. So you do not have to judge the agent as a whole. You can find the exact step where it began to "deviate from what a human would have done", and use that to steer the agent (≈12:29).

If you automate something nobody can do, such as proving a new theorem, that reference is missing and it is harder to know what to try next. One way around it is to debug on theorems that people have already proven (≈13:15).

**Automation is not mainly about saving costs.** Many business applications automate what people do. The more interesting ones, to Ng, do it a thousand times faster, or a thousand times more often (≈13:15–14:02).

## What the rest of the course adds

- **Evals early.** In lecture 5, Michael Ryan says that building an evaluation is probably among the first things to do in a project, and that it should come from your own domain (lecture 5, slides 127–128, ≈1:10:44–1:13:06 there). Ng puts more weight on a first prototype, but both decide by measurement rather than by argument.
- **A loop, not a line.** In the guest lecture, Alex Shaw describes the new life cycle of software in the same spirit: set an objective, build an evaluation, run experiments, optimize, and return to the evaluation (guest lecture, slide 22, ≈13:21 there).

![Slide 22 — (Old SWE lifecycle and the new one)](../raw/images/90-guest-terminal-bench/slide-22.jpg)

*Guest lecture (Terminal-Bench), slide 22: The old life cycle runs in a line; the new one loops from optimization back to evaluation. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

- **How to build the evals:** [evaluating agents](agent-evaluation.md), [writing agent tasks](writing-agent-tasks.md) and [choosing a grader](grader-types.md).
- **How to see what the agent did:** [observability](durable-execution-and-observability.md).
- **Letting a method do the tuning.** Yang asks whether agents could improve themselves where the signal is clear (≈9:21–10:07). Ng does not take that up; [agents as optimizers](agents-as-optimizers.md) and [prompt optimization](prompt-optimization.md) do.
