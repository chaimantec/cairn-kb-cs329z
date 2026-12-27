# Lecture 12 — Evaluation fundamentals and benchmark design

**Lecturer:** John Yang · Wed Nov 4, 2026 ·
[video](https://www.youtube.com/watch?v=_iVIugwpiUI) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) ·
[slide text](../raw/slides/12-evaluation-and-benchmark-design.md) ·
[transcript](../raw/transcripts/12-evaluation-and-benchmark-design.md)

The course has shown how to build an agent and how to train one. This lecture asks how you would know that any of it works. It explains what a benchmark is and why benchmarks matter, splits an agent benchmark into a task and an evaluation protocol, tours twelve agent benchmarks, and lists what makes a benchmark good and a score trustworthy. It opens the course's part on evaluation.

The site's file for this lecture is `lecture13.pdf`, because the site counts guest sessions. Slide N here is page N of that PDF. "John Yang" is written out on these pages, since lectures 1, 3 and 4 are by Diyi Yang.

## What a benchmark is

"Working" only means something against a measurement. Is the model better at a kind of task, and is it solving that task the way you want, or gaming the reward (≈1:41–2:30)? A benchmark is generally a set of prompts together with a metric for reporting performance. Beyond that, benchmarks come in all shapes and sizes (slide 24).

A low training loss is not enough, because predicting the next token is not a job anyone needs done (≈3:18–4:06). So early language models were tested on tasks that linguists had long studied, such as finding named entities or answering a question about a paragraph. T5 then showed that all of these fit one form, `response = LM(prompt)`, and large collections such as GLUE and MMLU bundled many of them. As models improved, three further families appeared: exams, chat and safety benchmarks.

[Benchmarks for language models](language-model-benchmarks.md) covers all of this, with MMLU, GPQA, Chatbot Arena, HarmBench and others.

## Why benchmarks matter

Benchmarks are not special to language models. Computer vision had ImageNet, recommender systems had the Netflix Prize, robotics had the DARPA Grand Challenge, and protein folding has CASP (slide 26). They do three things for a field (slide 27, ≈27:27–29:00):

- **Measurement.** You can develop models, prompts and scaffolds against experiments.
- **Direction.** People propose many benchmarks, and the community unites around the ones it cares about.
- **Communication.** "+5 on X" means the same to everyone. Companies also use benchmarks in model cards to tell customers what a model can do.

The common theme is common ground: if everybody works on a separate benchmark, progress is much harder to make (≈29:00).

The danger is that a benchmark becomes the goal. Slide 28 quotes Goodhart's law: "When a measure becomes a target, it ceases to be a good measure." The popular word is **benchmaxing**: tuning a model so hard for one test that the number rises while the model gets worse to use. [Benchmark design](benchmark-design.md#when-the-measure-becomes-the-target) explains how that happens.

## Agent benchmarks

An agent benchmark "asks a system to accomplish a task by acting in an environment over many steps, then grades what it accomplished" (slide 30). A hard math problem is not one, however long the model thinks, because the model never interacts with anything outside itself (≈34:27–35:14).

![Slide 31 — Agent Benchmarks: LM benchmarks versus agent benchmarks](../raw/images/12-evaluation-and-benchmark-design/slide-31.jpg)

*Lecture 12, slide 31: Left: a prompt goes in, a response comes out, and the response is graded. Right: the agent acts and observes many times, and the verifier looks at the state it left behind and at its trajectory. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

John Yang suggests reading every agent benchmark as two parts (slide 32, ≈36:00–36:48):

1. **Task formulation:** the problem statement, the environment, and the verification.
2. **Evaluation protocol:** everything that must be held constant when someone else runs it, so that scores compare "apples to apples". Examples are the number of attempts, the budget, the model settings and the harness.

Environments for benchmarks and environments for training are "very much one and the same" in form. A benchmark just needs attention to different things (≈33:42).

The lecture then applies this to twelve benchmarks, from text games to real desktops, tournaments between code bases, and machine learning research. [Agent benchmarks](agent-benchmarks.md) covers each of them and compares them.

## What makes a benchmark good

The three instructors name seven qualities from their own experience, and say the list is not complete (slide 52, ≈1:10:59):

| Quality | Question to ask (slide 62) |
| --- | --- |
| Challenging | Is there headroom for the model to improve? |
| Natural | Are the tasks something that reflects real work? |
| Discriminative | Does it separate the systems you care about? |
| Easy to run | Can a classmate run it in an afternoon? |
| Easy to verify | Can tasks be verified automatically and correctly? |
| Interpretable | When an agent fails, can you tell why? |
| Durable | Is it resistant to shortcuts and contaminations? |

They pull against each other, and they change as models improve. You could make a harder SWE-bench by asking for 200 issues at once, but it would hardly be more natural (≈1:11:46).

![Slide 52 — "Good" Benchmarks: seven qualities and their tension](../raw/images/12-evaluation-and-benchmark-design/slide-52.jpg)

*Lecture 12, slide 52: SWE-bench at launch (red) and today (blue). It is as natural as ever and easier to run, but no longer as challenging, discriminative or durable. The chart has no numbers. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

Behind all seven is one idea: a benchmark is a **vehicle for communicating** what your model can and cannot do, so make it as easy as possible for others to run (slide 53, ≈1:11:46–1:12:33). [Benchmark design](benchmark-design.md#seven-qualities-of-a-good-benchmark) goes through them one by one, with the usual life cycle: propose, adapt, saturate, replace.

## What makes a score trustworthy

The lecture ran out of time here, and slides 63–71 were not presented. According to the slides, a good benchmark is about the task, while a trustworthy score is about respecting the protocol when you run it. The score should be **fair**, **reproducible**, **transparent** and **honest** (slide 64). [Benchmark design](benchmark-design.md#four-qualities-of-a-trustworthy-score) has the details, from the slides alone.

## Questions from the room

- *If a model does poorly on a benchmark, what is the usual process?* (Part of the question is inaudible.) "Nothing beats looking at the results." If you trust the benchmark, there are typically two paths. One is to change the model with data, for example with demonstrations of refusing. The other is to leave a capable model alone and change the system around it, such as the prompt or its access to the internet. You may also find that the question itself is unrealistic, and go back to fix the evaluation (≈25:54–26:40).
- *How would a model provider "benchmax", and is it for a specific kind of task?* (The start is inaudible.) In general, the data used after pre-training leans too much towards one domain. When everyone reported SWE-bench Verified, models trained heavily on coding became worse at following instructions or browsing the web. Around Claude Opus 4.5 people noticed that the model put try-except statements around everything it wrote. John Yang reads that as a trace of training that penalized errors: the code runs, because the errors are hidden (≈30:33–32:56).
- *On slide 36, the scores say "OpenHands" after each model's name. Do we score a model with one specific harness?* This is one of the core questions of an evaluation protocol, and it is up to the benchmark's designer. You can argue that a harness belongs to the benchmark, so that numbers are comparable. Terminal-Bench and SWE-bench allow any harness on their leaderboards, and the same model gets different numbers in Claude Code, OpenCode or mini-SWE-agent. A reviewer may well say that your harness holds the models back; "you can deal with it" (≈45:23–47:41).
- *(Inaudible question; the answer is about reward hacking.)* For the environment, use what lecture 10 said about [reward hacking](what-agent-data-teaches.md#reward-hacking). For the leaderboard, you can have a language model read the submitted trajectories to check that problems were solved in the right way, for instance that a repository was written from scratch and not looked up online (≈47:41–48:29).

## Takeaways

The summary slide was not discussed. It says that benchmarks are the main way to measure agent systems; that a benchmark breaks down into a problem statement, an environment and a metric; that a protocol sets the "hyperparameters" of a run so that systems compare fairly; and that no single evaluation rules them all, so saying how capable a model is means following many benchmarks (slide 71).

[The next lecture](13-llm-as-judge.md) is on graders, and above all on language models as judges, which this one mentions several times.
