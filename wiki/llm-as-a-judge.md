# Language models as judges

**Covered in:** [lecture 13](13-llm-as-judge.md), 27:16–42:49 and 52:54–59:50. Slide numbers are lecture 13's.

Human judgment is the best measure of open-ended work, but it is slow, expensive and hard to repeat. So people ask a language model to judge instead. This page explains how to ask, and the evidence that it works for text. Related pages: [when to use a model and when to use code or people](grader-types.md), [judging what agents do](judging-agents.md), and [biases and how to check a judge](validating-llm-judges.md).

## Ways to ask a judge

There are two basic forms (≈28:04). The judge applies a rubric to **one** answer, or it chooses between **two**.

![Slide 52 — Briefly, what do rubrics look like? [Pointwise vs. Pairwise]](../raw/images/13-llm-as-judge/slide-52.jpg)

*Lecture 13, slide 52: Two answers for a 10-year-old, one of them with a formula. Rated separately, both get 4 out of 5. Compared directly, B wins. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

- **Pointwise:** rate each answer on a scale, one at a time.
- **Pairwise:** show both and ask which is better. You can add a rubric here too (≈28:50).

John Yang has not seen a paper that clearly shows one to be better than the other (≈59:05). Slide 20 lists two further forms. In a **reference-based** check the judge sees the correct answer and decides only whether the response matches it. With **assertions** it decides whether a statement about the output is true.

Benchmarks differ in how much judgment they ask for (slide 21). For BrowseComp and Humanity's Last Exam, the judge only decides whether two answers are equivalent. For MT-Bench it scores a conversation from 1 to 10 or picks the better of two. For AlpacaEval it says which reply it prefers.

![Slide 21 — LM-as-a-Judge Graders: how much judgment different benchmarks ask for](../raw/images/13-llm-as-judge/slide-21.png)

*Lecture 13, slide 21: From a narrow check (left) to an open preference (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## Phase 1: replacing word-overlap metrics

Summaries used to be graded by comparing them with a reference summary and counting shared word sequences (n-grams), as BLEU and ROUGE do. That misses meaning. It is the weakness of [BM25](retrievers.md) again: a search for "queen" does not find "empress" (≈31:54–33:29).

### G-Eval: a prompt and a weighted score

G-Eval (Liu et al., EMNLP 2023) gives GPT-4 a task and a criterion, such as coherence. The model first writes out the steps by which it will judge, and then gives a score from 1 to 5 (slide 28).

![Slide 28 — G-Eval: method](../raw/images/13-llm-as-judge/slide-28.jpg)

*Lecture 13, slide 28: Bottom right of the diagram: the model's probabilities for the scores 1 to 5, combined into one score of 2.59. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

The same model does not give the same score every time. So G-Eval does not take one answer. It averages the scores 1 to 5, weighted by how likely the model finds each one (slide 28, ≈33:29–34:16).

How do you show that the judge is good? You check that its scores rank texts the way people do. Averaged over four qualities, G-Eval with GPT-4 reaches a rank correlation (Spearman) of 0.514 with human ratings. ROUGE scores are around 0.2, and the best earlier metric in the table, UniEval, has 0.474 (slide 29). "Aligns with human preference" is the test that every later paper in the lecture uses (≈35:52).

The slide adds an early warning. G-Eval scored summaries by GPT-3.5 above human-written ones even in the cases where human judges preferred the human summary.

![Slide 29 — G-Eval: findings](../raw/images/13-llm-as-judge/slide-29.jpg)

*Lecture 13, slide 29: Right: in all three groups the blue bar (written by GPT-3.5) is higher than the green one (written by a person). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

### GPTScore: many tasks and many qualities

GPTScore (Fu et al., NAACL 2024) describes the task and the quality in words, and then measures how probable the model finds the text as a continuation (slide 31). It was tested with 19 models on 4 tasks, 22 aspects and 37 datasets. Describing the task and the aspect made the scores more reliable on average, though not for every model and aspect (slide 32).

John Yang sees a pattern in this (≈36:38–38:11). Papers of the time listed ever more qualities of a good text, each for one task. Then language models let people unite the tasks, and the grading with them, much as T5 had done for [language tasks](language-model-benchmarks.md). In the end, projects such as Chatbot Arena stopped splitting quality into parts and simply asked people which answer they preferred.

### Can a model fill in the human questionnaire?

Chiang and Lee (ACL 2023) gave language models the same instructions, samples and questions that expert raters, English teachers, had received (slides 33–34). The slides report that models rank texts as experts do, and that their ratings are stable when the wording or the sampling changes. They also report that models are **more lenient than experts on unnatural text** (slide 35).

![Slide 33 — Can LLMs Replace Human Evaluation?: motivation](../raw/images/13-llm-as-judge/slide-33.jpg)

*Lecture 13, slide 33: The same questionnaire goes to people (top) and to a model (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

The table on slide 35 covers stories. Experts, davinci and ChatGPT all rate human stories above those by GPT-2 on all four questions. Two other models, T0 and curie, do not manage that on every question. ChatGPT is stricter than the experts in seven of the eight averages, so the remark about leniency presumably comes from the paper's other task, adversarial attacks, whose results are not on the slide.

## Phase 2: standing in for a person's preference

[Chatbot Arena](language-model-benchmarks.md#chatbot-arena-people-vote) collects votes between two answers. Its paper (Zheng et al., NeurIPS 2023) asks whether a model could cast those votes. It tests three formats on Arena votes and on MT-Bench, 80 questions with a follow-up turn: comparing a pair, grading a single answer, and grading with a reference answer (slide 46).

![Slide 46 — MT-Bench + Chatbot Arena: method](../raw/images/13-llm-as-judge/slide-46.jpg)

*Lecture 13, slide 46: Right: GPT-4 compares two assistants. It marks down assistant A for a repetitive answer without clear examples. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

GPT-4 agreed with people over 80% of the time, the same rate at which people agree with each other (slide 47). It also showed three biases: for the position of an answer, for longer answers, and for its own answers. [Validating a judge](validating-llm-judges.md) takes these up.

John Yang presents slide 48 as evidence that the judge agrees with people across categories such as coding, math and extraction (≈56:03). The table on that slide is titled "Category-wise win rate of models". It shows how often each model wins in each category, not how often judge and people agree.

## Prometheus: an open judge that follows your rubric

Using GPT-4 as the judge has drawbacks. It is closed, its versions change without your control, and it costs money. Prometheus (Kim et al., ICLR 2024) asks whether an open model can do the job (slide 49).

It is Llama-2-Chat-13B, fine-tuned on 100,000 pieces of feedback **written by GPT-4**, covering 1,000 rubrics and 20,000 instructions (slide 50). For each case the judge receives four things: the instruction, the response to evaluate, a rubric that describes every score from 1 to 5, and a reference answer that would earn a 5. It returns written feedback and a score.

![Slide 50 — Prometheus: method and the Feedback Collection](../raw/images/13-llm-as-judge/slide-50.jpg)

*Lecture 13, slide 50: Right: an example. The rubric asks one precise question, about regulation, and says what each score means. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

Its scores correlate with people's at 0.897 overall, against 0.882 for GPT-4 and 0.392 for GPT-3.5 (slide 51). One column goes the other way: on Vicuna Bench, GPT-3.5 has the highest value, 0.743.

![Slide 51 — Prometheus: findings](../raw/images/13-llm-as-judge/slide-51.jpg)

*Lecture 13, slide 51: Left: correlation with human scores; darker is better. Prometheus (bottom row) is close to GPT-4 everywhere. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

John Yang's advice on reading such a heat map: this is a paper about a model, so it has to show both that the model is close to the state of the art and that the method works on many datasets, not just one (≈58:19).

## Two uses of the same judge

A judge of preferences can **score** a model, as on this page, or **reward** it in training (slide 37). The second use led to reinforcement learning from human feedback: see [learning from human preferences](learning-from-human-preferences.md).
