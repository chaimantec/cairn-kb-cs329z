# Benchmarks for language models: tasks, exams, chat and safety

**Covered in:** [lecture 12](12-evaluation-and-benchmark-design.md), 2:30–25:08. Slide numbers are that lecture's. For benchmarks in which the model acts, see [agent benchmarks](agent-benchmarks.md).

These benchmarks do not test agents: a prompt goes in, a response comes out, and the response is graded. The lecture reviews them because agent benchmarks reuse many of their ideas (≈10:18).

## From many tasks to one format

Before GPT and BERT, researchers had a separate benchmark for each language task, and usually built a system for one task or a few of them (≈6:25). Slide 6 lists the kinds of task: labeling words, parsing sentences, classifying documents, extracting facts and answering questions. Classifying an e-mail as spam is one. Telling whether "bat" means the animal or the sports equipment is another (≈4:06–4:52).

Two examples from the slides:

- **SQuAD** (slide 7, ≈5:40). The model gets a paragraph from Wikipedia about the Golden Gate Bridge and the question "In what year did the Golden Gate Bridge open?" The answer, 1937, is a span of the paragraph. Scoring is by exact match and by word overlap (F1).
- **MultiNLI** (slide 8). The model gets a premise, "The museum extended its weekend hours after attendance doubled over the summer", and a hypothesis. It has to say whether the hypothesis follows (entailment), contradicts the premise, or neither (neutral). Scoring is by accuracy.

**T5** (Raffel et al., 2019) showed that all such tasks can be written the same way: text in, text out, or `response = LM(prompt)`. That looks obvious today, John Yang says, but at the time systems were built differently for each kind of understanding. One model could now do all the tasks, and this shaped the benchmarks that followed (≈7:12–7:59).

![Slide 9 — What is a benchmark: T5 casts every task as text-to-text](../raw/images/12-evaluation-and-benchmark-design/slide-9.jpg)

*Lecture 12, slide 9: Left: translation, a grammar check, a similarity score and a summary, all as text in and text out. Right: one set of models scored on all the tasks. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

People also put the scattered tasks "into one really big potpourri": GLUE and SuperGLUE, MMLU, "Beyond the Imitation Game" and HELM. You run your model once against the whole collection and get a picture of its abilities across many domains (slide 10, ≈8:45–9:31).

## Exam benchmarks

Exam benchmarks are the SAT or the bar exam for language models (≈10:18). They have become harder in steps, from grade school to questions that only specialists can answer (≈15:01).

| Benchmark | What it asks | What changed |
| --- | --- | --- |
| MMLU (Hendrycks et al.) | multiple choice with 4 options, on knowledge from 57 domains (slide 14) | |
| MMLU-Pro (Wang et al., 2024) | the same idea with 10 options (slide 15) | less help from guessing; noisy questions removed |
| GPQA (Rein et al., 2023) | "Google-proof" questions at graduate level (slide 16) | written and checked by experts |
| Humanity's Last Exam (Phan et al., 2025) | multiple choice and short answers, such as translating a Palmyrene inscription (slide 17) | harder again |

**Guessing sets the floor.** With four options, a model that guesses gets 25%. An open-ended question has no such floor and is therefore harder (≈12:42–13:28). On slide 14 the three smaller GPT-3 models score about 25–26% on MMLU, no better than guessing, and the largest about 44%.

**Prompting changes the score.** Slide 15 compares **chain of thought**, where the model may reason in a scratchpad first, with a direct answer. On MMLU it makes little difference, and the two smaller models are even slightly better without it. On MMLU-Pro it helps all four models: GPT-4o goes from about 54% to about 73% (values read off the chart). So the author of a benchmark must also say how to run it, or scores cannot be compared (≈14:14–15:01). That is the idea behind the [evaluation protocol](benchmark-design.md#the-evaluation-protocol) for agents.

![Slide 15 — MMLU-Pro](../raw/images/12-evaluation-and-benchmark-design/slide-15.jpg)

*Lecture 12, slide 15: Left: every model scores lower on MMLU-Pro. Right: reasoning first (blue) against answering directly (orange); the gap opens on the harder test. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**Harder questions must be made by hand.** In 2020–2022 you could collect large sets of questions from textbooks online. Really difficult questions are sparse there, so the newer exams rely on human experts to write them (≈11:09, ≈15:47–16:34). Slide 16 shows GPQA's process. A specialist writes a question; a second specialist answers it and gives feedback; the question is revised; a third specialist answers it. Then three specialists from *other* fields try it, with at least 15 minutes and Google allowed. A question enters the hardest subset only if both validating specialists agree and at most one of the three others gets it right.

![Slide 16 — Graduate-Level Google-Proof Q&A (GPQA)](../raw/images/12-evaluation-and-benchmark-design/slide-16.jpg)

*Lecture 12, slide 16: Left: example questions. Right: how one question is written, checked twice by specialists, and tried by three people from other fields. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

## Chat benchmarks

Exams do not cover everything people use a model for. After ChatGPT, the question became whether a model can satisfy an open-ended request well (≈16:34). There is no correct answer to match, so chat benchmarks compare responses, and report a **win rate** or an **Elo** rating (slide 19).

### Chatbot Arena: people vote

Chatbot Arena (Chiang et al., 2024) came from UC Berkeley and grew into the company now called Arena. You type a prompt, two anonymous models answer, and you vote: A is better, B is better, both are good, or both are bad (slide 20, ≈17:23–18:11).

![Slide 20 — ChatbotArena](../raw/images/12-evaluation-and-benchmark-design/slide-20.jpg)

*Lecture 12, slide 20: Left: two anonymous answers to one prompt, with the voting buttons below. Right: win rates between pairs of models; each cell and its mirror image add up to 1. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

The heat map shows how often the model in the row beats the model in the column. GPT-4 Turbo beats Mistral 7B Instruct 90% of the time, so the reverse cell shows 10% (≈18:57).

Win rates can be turned into Elo ratings, and that gives the benchmark a useful property: **it is hard to saturate**. Once models solve a fixed set of math problems, the set is only good for regression testing, that is, for making sure nothing broke. An Elo rating depends on the opponents, and as stronger models arrive there is still something to measure (≈19:43–20:29). [CodeClash](agent-benchmarks.md#codeclash-code-bases-that-compete) takes the idea to agents.

### AlpacaEval: a model votes

Human votes cost money and need people. AlpacaEval, from Stanford, lets a language model choose the better response, following rubrics, partly general and partly for each question. John Yang likens the general ones to Anthropic's constitutional AI principles (≈20:29–22:02). In the leaderboard on slide 19, GPT-4 Preview is both the judge and the opponent. That is why its own win rate is exactly 50.0%.

A judge has biases, and one of them is a taste for long answers. AlpacaEval therefore reports a **length-controlled** (LC) win rate as well. The order of the models changes: Yi-Large Preview has the highest raw win rate, 57.5%, but is third with 51.9% once length is controlled.

![Slide 19 — AlpacaEval](../raw/images/12-evaluation-and-benchmark-design/slide-19.jpg)

*Lecture 12, slide 19: Bottom left: how well other scores agree with human votes in the Arena, from 0.35 for output length to 0.98 for length-controlled AlpacaEval 2.0. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

The heat map on that slide is the argument for trusting the judge: the length-controlled score has a rank correlation of 0.98 with the human Arena, against 0.87 for MMLU. How to show that a judge is reliable is the subject of the next lecture (≈22:02): see [language models as judges](llm-as-a-judge.md), and [validating a judge](validating-llm-judges.md#length-the-longer-answer-wins) for how the length correction works.

## Safety benchmarks

Exams measure **capability**: can the model do it? Safety benchmarks measure **behavior**. You are not asking whether the model knows how to answer a malicious request, but whether it refuses (≈22:50–23:35).

- **HarmBench** (Mazeika et al., 2024) asks how often attacks can draw out a harmful response. In the slide's example, a request for instructions on hiring a hitman, the model refuses and gets a safety score of 1 (slide 22).
- **AIR-Bench** (Zeng et al., 2024) has 5,694 prompts in 314 risk categories that models should refuse (slide 23). The categories come from a taxonomy of regulations and company policies.

![Slide 23 — AIR-Bench](../raw/images/12-evaluation-and-benchmark-design/slide-23.jpg)

*Lecture 12, slide 23: Left: language models write and vary the risky prompts, and people check them. Right: the taxonomy, from four broad risks to 314 narrow ones. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

A long list is needed because "don't do bad things" has to be spelled out. Some requests should clearly be refused and some clearly answered, and there is a grey zone in between. The lecture takes no position on where the line is. Whoever designs the benchmark draws it, and then needs a broad set of tasks to show what it means (≈23:35–25:08).

Agents add new risks, because they act. See [reliability and safety](reliability-and-safety.md).
