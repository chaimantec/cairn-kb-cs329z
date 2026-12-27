# Lecture 13 — Language models as judges, and evaluation infrastructure

**Lecturer:** John Yang · Wed Nov 11, 2026 ·
[video](https://www.youtube.com/watch?v=J61-q-mk9y0) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) ·
[slide text](../raw/slides/13-llm-as-judge.md) ·
[transcript](../raw/transcripts/13-llm-as-judge.md)

[Lecture 12](12-evaluation-and-benchmark-design.md) split a benchmark into a problem statement, an environment and a verification. This lecture looks closely at the third part. It compares the three kinds of grader, follows the idea of using a language model as a judge from summaries to agents, shows how such judges are biased and what to do about it, and ends with how to report a score when an agent runs several times.

The site's file for this lecture is `lecture15.pdf`, because the site counts guest sessions and the fireside chat. Slide N here is page N of that PDF. "John Yang" is written out on these pages, since lectures 1, 3 and 4 are by Diyi Yang.

## Why verification needs care

Many benchmarks check an answer with code: does it match, do the tests pass, is the order in the database (slide 6)? That is cheap and always gives the same result. But many tasks have no single right answer (slide 7, ≈6:17–7:06). Why models improve more slowly on those is on [verifiable tasks and judgment tasks](judgment-and-verifiable-tasks.md).

![Slide 7 — Motivation: tasks without deterministic, singular solutions](../raw/images/13-llm-as-judge/slide-7.png)

*Lecture 13, slide 7: From tasks that code can check (left) to tasks that need judgment (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

Three difficulties set up the rest of the lecture (slide 11):

- **More than one good answer.** An answer may also change with time, as when a task depends on a web search (≈7:52).
- **Graders make mistakes,** in both directions. Good solutions get rejected and bad ones pass (slide 8, ≈8:41–10:16).
- **Agents vary from run to run,** even at temperature zero (≈11:03–11:48).

## Three kinds of grader

Code is cheap, fast and reliable, but rigid. People are flexible and notice nuance, but are expensive, slow, and do not always agree. A language model sits between them: it "scales like code, judges like human, but inherits problems of both" (slides 13 and 22). Use code where possible, a model where necessary, and people judiciously (slide 23).

[Choosing a grader](grader-types.md) compares them, with examples, their limits, and a tip for tests that are too rigid: check one level higher, at what the program does and not how it is written.

## Language models as judges, in three phases

The slides divide the development into three phases (slide 25, ≈31:08–31:54).

| Phase | Question | Papers | Page |
| --- | --- | --- | --- |
| 1. NLP metrics | Can a model replace BLEU and ROUGE? | G-Eval, GPTScore, Chiang & Lee | [Language models as judges](llm-as-a-judge.md) |
| 2. Human preferences | Can a model decide which answer people would prefer? | Learning to summarize, InstructGPT, MT-Bench and Chatbot Arena, Prometheus | [Language models as judges](llm-as-a-judge.md), [learning from human preferences](learning-from-human-preferences.md) |
| 3. Human actions | Can a model judge what an agent did? | WebVoyager, Pan et al., Agent-as-a-Judge | [Judging agents](judging-agents.md) |

One argument runs through all three. To show that a judge works, show that it agrees with people (≈35:52). And one judge has two uses: it can **score** a model, or **reward** it during training (slide 37). The second use is how reinforcement learning from human feedback began.

Some results to remember, all from the slides:

- G-Eval's scores had a rank correlation of 0.514 with human ratings of summaries, where ROUGE had about 0.2 (slide 29).
- GPT-4 agreed with people over 80% of the time on chat answers, as often as people agree with each other (slide 47).
- A judge that explores the agent's files agreed with experts about 90% of the time, against about 70% for one that does not (slide 66). The gap was much smaller for one of the three systems tested.

![Slide 64 — Agent-as-a-Judge: motivation](../raw/images/13-llm-as-judge/slide-64.jpg)

*Lecture 13, slide 64: From a model that compares two texts (left), to an agent that inspects two workspaces (middle), to a person doing the same by hand (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## Biases, and how to check a judge

A judge can change its mind when you swap the order of two answers, prefer the longer one, or prefer its own (slides 47 and 82). Such errors do not average out, and in training they are rewarded. The remedies in the lecture are to run both orders, to correct for length, and to ask people about the hard cases. To build a judge that fits your own task, compare it with a small set of human labels; AutoMetrics, by Michael Ryan and others, automates that. [Validating a judge](validating-llm-judges.md) has the numbers.

![Slide 71 — LLMs Are Not Fair Evaluators: motivation](../raw/images/13-llm-as-judge/slide-71.jpg)

*Lecture 13, slide 71: Right: the verdict flips when the two responses change places. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## Reporting repeated runs

If an agent passes two runs out of five, you can report the average (40%), that it succeeded at least once (yes), or that it always succeeds (no). $\mathrm{pass@}k$ and $\mathrm{pass}^{\wedge}k$ make the last two precise. The first suits hard problems where one success is enough, and the second suits customer service, where every attempt counts.

![Slide 87 — Why not just report the average?](../raw/images/13-llm-as-judge/slide-87.jpg)

*Lecture 13, slide 87: Two agents with the same average of 50% that behave completely differently. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

[Reporting repeated runs](reporting-repeated-runs.md) has the formulas and worked examples.

## Questions from the room

- *What does "unnatural text" mean on slide 35, where models are said to be more lenient than experts?* (The question itself is inaudible; John Yang repeats it.) It is close to a strange form of reward hacking. A judge may be biased towards longer responses, so a summary that says the same sentence three times can be graded higher than one that says it once. A follow-up, also inaudible, leads John Yang to add that the notion is gray, because we project our own preferences onto it. In the paper's case, the answer goes, it means something that everybody agrees is really weird (≈42:49–44:22). The slides say that the paper tested adversarial attacks (slide 34), but do not show an example.

## What was rushed

Agent-as-a-Judge, order bias, AutoMetrics and the last section were covered quickly, so those passages rest more on the slides. The title also promises evaluation infrastructure, and the course site's description lists harness design and Anthropic's 8-step roadmap. Neither the slides nor the recording treat these. The [Terminal-Bench guest lecture](agent-evaluation.md#infrastructure-that-runs-evaluations) covers infrastructure and draws on the same Anthropic post.

The next sessions are a guest lecture on SWE-bench, which is not in this knowledge base, and [lecture 14 on agent safety](14-agent-safety.md) (≈1:19:22).
