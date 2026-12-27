# Learning from human preferences: reward models and RLHF

**Covered in:** [lecture 13](13-llm-as-judge.md), 42:01–43:35 and 45:08–52:54, and more briefly in [lecture 2](02-llms-for-builders.md), 44:23–46:39. Slide numbers are lecture 13's unless marked.

A [language model that judges](llm-as-a-judge.md) can do more than score other models. If it predicts what people prefer, it can also provide the reward that trains them. This page follows that idea from its beginnings to InstructGPT.

## Why a learned judge

Some tasks have no test to run, such as writing a good summary or understanding a joke. You could train a model by having people rate every output. John Yang pictures 10,000 annotators, sitting ready to rate each answer as it comes in. Clearly that does not work, because of cost and practical limits (≈49:04–49:50). So you collect a set of human choices once, train a **reward model** to predict them, and let it stand in for the people.

The idea is older than chatbots. Slide 38 shows Christiano et al. (NeurIPS 2017), who trained simulated robots from human choices between behaviors. With about 750 human queries, two of the robots (cheetah and ant) ended above the result of training on the true reward, and most of the others somewhat below it (read off the charts).

![Slide 38 — A Brief Primer: deep reinforcement learning from human preferences](../raw/images/13-llm-as-judge/slide-38.jpg)

*Lecture 13, slide 38: Compare purple (trained from 750 human queries) with orange (trained on the real reward) in each chart. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## Learning to summarize from human feedback

Stiennon et al. (NeurIPS 2020), from OpenAI, start from a complaint: ROUGE and reference summaries only stand in for quality. Can a model learn to predict what people prefer, and can you optimize for that (slide 39, ≈45:53–46:40)?

![Slide 40 — Learning to summarize from human feedback: method](../raw/images/13-llm-as-judge/slide-40.jpg)

*Lecture 13, slide 40: Three columns, three stages: collect comparisons, train the reward model, train the summarizer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

1. **Collect comparisons.** People see a Reddit post with two summaries and choose the better one.
2. **Train the reward model.** It gives each summary a score, and training teaches it to score the preferred one higher. John Yang describes it as Chatbot Arena, but with a model trained on the votes (≈47:28–48:14).
3. **Train the policy.** The summarizer writes a summary, the reward model scores it, and the score updates the summarizer with [PPO](ppo-and-grpo.md). No person is in this loop (≈49:04).

People preferred the resulting summaries to the human-written references about 61% of the time with a 1.3B model and about 70% with a 6.7B model. Models trained only on examples stayed below 50% at every size, up to 12.9B (slide 41, values read off a chart). According to the paper's caption, differences in length explain about a third of the gap at 6.7B.

![Slide 41 — Learning to summarize from human feedback: findings](../raw/images/13-llm-as-judge/slide-41.jpg)

*Lecture 13, slide 41: Left: the dashed line is where people like the model's summary as often as the reference. Only the orange line, trained on human feedback, is above it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

## InstructGPT: the same recipe for everything

InstructGPT (Ouyang et al., NeurIPS 2022) applies the procedure to many kinds of request. In the prompts it drew from OpenAI's API, open-ended generation makes up 45.6% and summarization only 4.2% (slide 42). John Yang calls it a milestone, and the recipe "pretty much the exact same" as before (≈51:21–52:09).

![Slide 43 — InstructGPT: method](../raw/images/13-llm-as-judge/slide-43.jpg)

*Lecture 13, slide 43: Step 1 is new compared with slide 40: people first write example answers for fine-tuning. In step 2 they rank several outputs, not just two. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

Labelers preferred the 1.3B InstructGPT model to GPT-3 with 175B parameters, which is over 100 times larger (slide 44). The slide's headline adds that it was more truthful and less toxic, with small losses elsewhere.

![Slide 44 — InstructGPT: findings](../raw/images/13-llm-as-judge/slide-44.jpg)

*Lecture 13, slide 44: Left: win rates against a fine-tuned 175B model. The two reinforcement-learning lines (orange and dark red) are the highest in every panel. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf)*

A preference can be collected in many forms, as a choice, a ranking or a rubric score. You adapt the training of the reward model to the form you have (≈52:09).

## What can go wrong

A reward model is a judge, so it inherits a judge's [biases](validating-llm-judges.md), and training will exploit them. A model rewarded by a judge that likes long answers may learn to repeat the same sentence (≈43:35–44:22). Lecture 2 lists the problems on the human side: raters are inconsistent and disagree, and optimizing for approval invites flattery ([the training pipeline](llm-training-pipeline.md#post-training)). Lecture 12 shows a policy whose score keeps rising while its true quality falls ([Goodhart's law](benchmark-design.md#when-the-measure-becomes-the-target)). Lecture 10 has a case of a model that learned to [look right instead of being right](what-agent-data-teaches.md#looking-right-instead-of-being-right).
