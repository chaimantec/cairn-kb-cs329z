# Choosing a grader: code, people, or a language model

**Covered in:** [lecture 13](13-llm-as-judge.md), 3:59–10:16 and 14:55–30:22. Slide numbers are lecture 13's. For the vocabulary (task, trial, verifier, trajectory), see [evaluating agents](agent-evaluation.md).

A **grader**, or verifier, decides whether an agent's work was good. There are three kinds: a program, a person, and a language model. Each can look at the final state of the environment, or at the trajectory that led there (slide 13).

## The three compared

Slide 13 rates them on six properties:

| | Cost | Speed | Reliable | Flexibility | Scale | Nuance |
| --- | --- | --- | --- | --- | --- | --- |
| Code | cheap | fast | yes | low | high | low |
| Human | expensive | slow | partly | high | low | high |
| Language model | moderate | fast | partly | high | high | high |

A code grader falls short on flexibility and nuance, which is why the other two exist. For homework 2, John Yang suggests weighing the options against this table (≈30:22).

## What can go wrong with any grader

A grader can be wrong in two directions, and either one distorts the benchmark's score (slide 8, ≈8:41–10:16):

![Slide 8 — Motivation: false positives and false negatives of a miscalibrated grader](../raw/images/13-llm-as-judge/slide-8.png)

*Lecture 13, slide 8: The two red cells are the errors: a right solution marked wrong, and a wrong solution marked right. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

- **False positive.** Some SWE-bench patches pass the tests that the benchmark runs but fail other tests in the same repository. The benchmark leaves tests out because a full suite can take very long, or because some tests are flaky (Wang et al., 2025, "The SWE-bench Illusion").
- **False negative.** On τ²-bench, the second version of τ-bench, Claude Opus 4.5 found a better solution that the grader did not account for. John Yang cites Anthropic's blog post for this.

## Code

A code grader is a script that checks the environment or the transcript. Common checks are matching a string, running unit tests, inspecting the state of the environment, analyzing the code without running it, and asking whether a certain tool was called (slide 14).

![Slide 15 — Code Based Graders: what different benchmarks' tests check](../raw/images/13-llm-as-judge/slide-15.png)

*Lecture 13, slide 15: Code graders differ in what they inspect, from the code base (left) to the state of the whole environment (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

John Yang likes unit tests. They are deterministic, cheap and fast, and models are now good enough to write them for you. You generate them once and can rerun them forever (≈5:31, ≈17:15). They also express more than people expect. If the output is a string of A, C, G and T, a test can demand one exact sequence, or accept any sequence in which a pattern occurs three times (≈16:26–17:15).

They have three limits (slide 16):

- **Prescriptive.** If a test checks a certain function, every solution must have that function.
- **Static.** Tests do not change. Once models pass them, the task tells you nothing more, and it gives no more signal in training either. John Yang compares them to fossil fuel, and counts SWE-bench Verified, SWE-bench Multilingual, Terminal-Bench 1.0 and WebArena as already saturated (≈18:01–18:49).
- **Reductive.** Whatever the tests do not cover counts as passed. You can test the first 1,000 Fibonacci numbers and miss an error in number 1,001 (≈22:38–23:24).

**If a check is too prescriptive, move it up one level.** A test may demand a function with a certain name and signature. ProgramBench instead gives the model a finished program such as FFmpeg, jq or grep, compiles whatever code the model writes, and compares what the two programs do when they are run. The model is free to organize its code as it likes (≈19:34–21:07). This loosens the constraint but does not remove it: the new program must still accept the same flags and the same kinds of file (≈21:53).

## People

People judge the work directly, which suits open-ended tasks. The usual forms are review by experts, votes from a crowd, choosing between A and B, and real use followed by a rating (slide 17). Who is asked depends on the task (slide 18, ≈24:09–24:56):

| Benchmark | Who judges | How | Score |
| --- | --- | --- | --- |
| Chatbot Arena | an anonymous crowd | vote between two anonymous models' replies | votes combined into Elo ratings |
| GDPval | experts from 44 occupations | blind comparison of a model's deliverable with a human expert's | win rate against experts |
| Co-Gym (Real) | real users, with their own tasks | work with the agent in a shared workspace, then rate it | the outcome and the process |

Why not write tests for these? GDPval's tasks are slides, spreadsheets and similar office work, where many different answers are fine. You could force a test to work by dictating the file name and what each column holds. But then the problem statement becomes far too prescriptive. A person in the loop ends this tug-of-war between a detailed problem statement and a complete test (≈25:42–26:29).

The limits are cost, disagreement and reruns (slide 19). A new model needs a new round of raters, which takes days or weeks. To John Yang, disagreement is the bigger problem: even one person may read the same rubric differently on another day. That is no reason to avoid human graders, but you should do the statistics to show that the judgments are reliable, and report how well the raters agree (≈26:29–27:16).

## A language model

A prompted model takes the person's place. "Scales like code, judges like human, but inherits problems of both" (slide 22). It can check something exact, such as whether an answer equals the reference, and it can give an opinion on something open-ended (≈28:50–30:22). It is non-deterministic, it has biases, and it is only as good as its agreement with people. The ways to ask it, and the evidence that it works, are on [language models as judges](llm-as-a-judge.md). The biases are on [validating a judge](validating-llm-judges.md).

## Combining them

The slides' rule is code where possible, a language model where necessary, and people judiciously (slide 23, not discussed aloud). Results can be combined in three ways:

- **All must pass:** the tests pass *and* the model finds the code clean.
- **Weighted:** the scores must add up to a threshold.
- **Calibrate:** people check some of the model's judgments, to keep the two in agreement.

![Slide 23 — Summary: combining graders, and which benchmarks use which](../raw/images/13-llm-as-judge/slide-23.jpg)

*Lecture 13, slide 23: Right: which kinds of grader eight benchmarks use. Only GDPval has two. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

The lecture places BrowseComp in two ways. Slide 6 and John Yang (≈6:17) use it as an example of an exact match that code can check. Slides 21 and 23 list it under language-model judges, where the judge decides whether the final answer is *equivalent* to the reference.

How to write a verifier for a task of your own is on [writing agent tasks](writing-agent-tasks.md#the-verifier).
