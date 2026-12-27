# Validating a judge: order bias, length bias, and matching people

**Covered in:** [lecture 13](13-llm-as-judge.md), 41:15–44:22, 53:43–55:17 and 1:10:46–1:15:25. Slide numbers are lecture 13's.

A [language-model judge](llm-as-a-judge.md) can prefer an answer for the wrong reason. Some of its errors are random, and asking several times averages them out. A **bias** always leans the same way, so "more examples don't cancel" it (slide 82). If the judge also supplies a reward, training will push the model toward the bias (≈1:10:46). This part of the lecture was rushed, and much of the detail below comes from the slides.

## Order: which answer comes first

Show a judge answers A and B, then show the same two in the opposite order. A fair judge picks the same answer. Table 2 of the MT-Bench paper measures how often that happens (slide 47, ≈53:43–54:29):

| Judge, with the default prompt | Same choice after swapping | Favors the first | Favors the second |
| --- | --- | --- | --- |
| Claude-v1 | 23.8% | 75.0% | 0.0% |
| GPT-3.5 | 46.2% | 50.0% | 1.2% |
| GPT-4 | 65.0% | 30.0% | 5.0% |

Wang et al. ("Large Language Models are not Fair Evaluators", ACL 2024) study this directly. They found that simply telling the judge to ignore the order does not solve it (slide 71).

![Slide 71 — LLMs Are Not Fair Evaluators: motivation](../raw/images/13-llm-as-judge/slide-71.jpg)

*Lecture 13, slide 71: Right: the same two responses, shown in both orders. The verdict flips each time, even though the prompt (middle, in red) asks the judge to ignore the order. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

With ChatGPT as the judge, Vicuna-13B beats ChatGPT in 2.5% of the questions when its answer comes first, and in 82.5% when it comes second. With GPT-4 as the judge the figures are 51.3% and 23.8% (slide 72). So the direction of the bias is not fixed. It can be toward the first answer or the second, depending on the judge and the prompt. It also depends on the pair being compared: between Vicuna-13B and Alpaca-13B, GPT-4 changed its mind in only 5% of cases, though ChatGPT still did in 52.5%.

**Three remedies** (slides 72–73):

1. **Ask for evidence first, several times.** The judge explains before it scores, and the scores of several samples are averaged.
2. **Show both orders,** and average.
3. **Ask a person about the hard cases.** The more the results differ between samples and orders, the harder the case. The top 20% go to people.

![Slide 73 — LLMs Are Not Fair Evaluators: the calibration framework](../raw/images/13-llm-as-judge/slide-73.jpg)

*Lecture 13, slide 73: Both orders are sampled several times. If the results disagree too much, a person decides (top right); otherwise the averaged scores are compared. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

| Accuracy (slide 74) | GPT-4 | ChatGPT |
| --- | --- | --- |
| Plain judge | 52.7% | 44.4% |
| Evidence, three samples | 58.7% | 53.2% |
| … and both orders | 62.5% | 58.7% |
| … and people for the top 20% | 73.8% | 71.3% |

One human judge scores 71.7% on average. The lines headed "Method" and "Findings" on slides 72–74 belong to another paper, Agent-as-a-Judge, and were left there by mistake; the figures and tables are the right ones.

If you train your own judge, John Yang suggests a simple fix: add training examples with the same question and the order swapped, until the behavior is gone (≈55:17).

## Length: the longer answer wins

Judges like long answers, and models learn to exploit that. [AlpacaEval](language-model-benchmarks.md#alpacaeval-a-model-votes) is a benchmark in which a model votes, and in its original form a model does better if you simply prompt it to be wordy.

**Length-controlled AlpacaEval** (Dubois et al., COLM 2024) removes the effect after the fact. It asks: "What would the preference be if the model's and baseline's output had the same length?" (slide 75). A logistic regression predicts the judge's preference from three terms: which model wrote the answer, the difference in length, and the instruction. Then the length term is taken out (slide 76).

| Win rate against GPT-4 Preview (slide 77) | Asked to be concise | Standard | Asked to be verbose |
| --- | --- | --- | --- |
| GPT-4 Preview, original score | 22.9 | 50.0 | 64.3 |
| GPT-4 Preview, length-controlled | 41.9 | 50.0 | 51.6 |

Asking the same model for longer answers moved its original score by 14 points, and the controlled one by less than 2. For the other models in the table the effect also shrinks, though not always that much. The rank correlation with Chatbot Arena rose from 0.94 to 0.98 (slide 78). In the comparison on that slide, a deliberate attack could still raise the controlled score, by 8.5 points.

![Slide 75 — Length-Controlled AlpacaEval: motivation](../raw/images/13-llm-as-judge/slide-75.jpg)

*Lecture 13, slide 75: Bottom: how well different scores follow human votes in the Arena. The length of the output alone reaches 0.35; length-controlled AlpacaEval, on the right, 0.98. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

John Yang describes the method as a length penalty, applied to the benchmark and also to the training objective (≈1:12:20). The slides show only the correction of the benchmark score.

## Other biases

- **Its own answers.** The MT-Bench paper found "self-enhancement" (slide 47). A related question is whether, say, Opus 5.5 grades its own output more kindly than that of other models. John Yang says that models, at least a year or two ago, did tend to prefer their own generations, and that a separate line of papers studies it (≈41:15–42:01).
- **Unnatural text.** Judges were more lenient than experts with strange text (slide 35). John Yang's example is a summary that says the same sentence three times and is graded higher for it (≈43:35–44:22).

## AutoMetrics: a judge that fits your task

The sections above fix known faults. The general question is how to get a judge that matches people **on your task**, when you have few labels. AutoMetrics is work by the course's own Michael Ryan (Ryan et al., ICLR 2026). It combines many simple metrics and lets a small set of human labels decide which ones count (slides 79–80, ≈1:13:06–1:14:39).

![Slide 80 — AutoMetrics: method, generate, retrieve, regress, report](../raw/images/13-llm-as-judge/slide-80.jpg)

*Lecture 13, slide 80: Many candidate metrics on the left, five weighted ones on the right, here for judging travel plans. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

1. **Generate** new criteria for the task, each judged by a language model, and add a bank of 48 existing metrics.
2. **Retrieve** the most promising ones, using the documentation of each metric.
3. **Regress.** Fit a regression to the human ratings, which picks the top metrics and gives each a weight.
4. **Report** the weighted combination as the metric for the task.

For product descriptions, the result can be read and checked: "Prohibited Content Avoidance" has a weight of 26.3%, tone and voice 19.9%, search engine optimization 15.3% (slide 79).

The slide reports a 33.4% better rank correlation (Kendall) with human ratings than a plain judge, from fewer than 100 labels. In its table AutoMetrics beats the plain judge in nine of ten comparisons. The exception is CoGym with GPT-4o-mini, at −0.034 against 0.199. The correlations themselves are modest, at most 0.382 (slide 81).

## A checklist

Put together from the lecture:

- Compare the judge with human labels on your own task, and report the agreement. Compare it with how well people agree with each other.
- In pairwise judging, run both orders.
- Check whether scores follow length.
- Do not let a model be the only judge of its own output.
- Sample several times, and average.
- Send the cases where the judge is unsure to a person.
