# Learning the user: user models and next action prediction

**Covered in:** [lecture 16](16-proactive-agents.md), 17:19–39:49. Slide numbers are lecture 16's. A [proactive agent](proactive-agents.md) needs a model of you before it can offer anything useful. This page covers two systems by Yang and colleagues: the General User Model, which writes down what it believes about you, and LongNAP, which predicts what you will do next.

## The General User Model (GUM)

GUM watches your screen and keeps a list of **propositions**: statements about you in plain language, each with a confidence. If you look at ice cream recipes, one could be that you enjoy ice cream, with a confidence of 0.8. It could also mean that you are learning to cook, or just browsing. That is why there is a confidence (≈18:51–19:36).

Yang shows what the model wrote about Yang: nervous about teaching CS224N (0.4), wakes up at 5 a.m. (0.9), excited about the faculty retreat (0.7) (slide 24, ≈19:36–20:22).

![Slide 24 — General User Model](../raw/images/16-proactive-agents/slide-24.jpg)

*Lecture 16, slide 24: Observations (top) become propositions with confidences (middle). Four of them lead to one suggestion (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

### How it works

Each step is carried out by a language model (slide 25, ≈21:10–21:57):

1. **Observe and audit.** Transcribe the screenshot in detail, and decide whether this information may be used at all. The slide's bank statement is crossed out. The test is [contextual integrity](proactive-agents.md#privacy).
2. **Propose** new propositions.
3. **Retrieve** similar ones that are already stored, as in [RAG](03-retrieval-augmented-generation.md).
4. **Revise:** skip, merge or update. "Excited about speaking at AACL" becomes "Excited about attending AACL 2025", for example.

![Slide 25 — Each Step in GUM Parameterized by LLMs](../raw/images/16-proactive-agents/slide-25.png)

*Lecture 16, slide 25: A message leads to a proposition; related ones are fetched, and their confidences change. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

This runs continuously, and the result is a local model of the user on which other things can be built.

### GUMBO: suggestions on top of GUM

GUMBO turns propositions into suggestions (slide 26, ≈21:57). Someone asks Yang where the slides for a talk are. The model knows that PowerPoint is open and that Yang is making no progress. It suggests: "I drafted a message to your student Omar: if you send it, he will finish talk slides for you". It does not offer to make the slides, because it has learned how Yang actually works (≈20:22–21:10).

When GUMBO should speak up is a decision of its own, on [when to interrupt](when-to-interrupt.md#gumbo-the-same-rule-with-a-user-model).

### Does it work?

**The propositions** were tested on 3,600 emails from 18 people. People judged 76.2% of the inferences accurate (slide 28, ≈25:04–25:54). The confidences lean to the careful side: at a stated confidence of 0.5, about 71% were right. That is acceptable, Yang says, because you want a model to make only confident statements about you. The slide says that the curve stays on the under-confident side, but at 0.9 it is slightly below the line.

![Slide 28 — GUMs Are Accurate and Calibrated](../raw/images/16-proactive-agents/slide-28.jpg)

*Lecture 16, slide 28: Above the dashed line the model is right more often than it claims. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**The suggestions** were tried by five people for over a week (≈25:54). They rated 46% of them useful, 5 or more on a scale of 7, and 10% perfect (slide 29). One of them was a student moving to Seattle, Yang thinks for an internship: "It knew what our budget was; where we were moving; that I was worried about this move. It worked backward from our move-in date, planned a schedule, and identified moving services. And half of my conversation wasn't in English." A reactive agent would have had to be told all of that, and many of us have no clear idea of what we need to prepare (≈26:40–28:12).

### People change

Propositions can go out of date or contradict each other, as in any [memory](memory-architectures.md). The system so far remembers about the last two or three weeks, keeps updating, and can store conflicting statements side by side, each with its confidence and context: when, and in what situation, did you say that you do not like ice cream? Yang calls this a big challenge that remains, above all when preferences are just changing (≈28:12–29:43). Lecture 7's [PersonaMem](evaluating-agent-memory.md#personamem-preferences-that-change) measures it.

## Next action prediction

GUM says what you are like. **Next action prediction** (NAP) asks what you will do in the next minutes. Not every proactive agent needs it, since triggers and other rules also work. Its attraction is that it is general: you do not have to write specific rules (≈29:43–30:30). It also tells the agent when *not* to help. If you are about to correct a typo, a suggestion to correct it is useless, because you will be faster (≈31:17–32:03).

The task: given the recent events, predict the next ones (slides 32–33, ≈32:03–32:52).

$$\widehat{\mathcal{E}}_ {t+1:t+h} \sim p_{\theta}^{\pi}\left( \cdot \mid \mathcal{E}_ {t-k:t} \right)$$

Here $\mathcal{E}$ is the sequence of events, each an action with a screenshot and a time; $t$ is now; $k$ is how far back the model looks; $h$ is how far ahead it predicts; and $p_{\theta}^{\pi}$ is the policy, a model that reads text and images. The hat marks a prediction. You choose both windows: look back two or five minutes, say, and predict the next second or the next three minutes. A whole hour ahead would be "very, very challenging" (≈32:03–32:52). LongNAP, below, looks about five minutes ahead (≈31:17).

### Data: NAPsack

A recording of someone's screen holds more than pictures: also key presses, mouse moves, clicks and scrolls. NAPsack collects these, groups the input events with the screenshots they belong to, and has a vision-language model describe each group in words, such as "Scrolled down and pressed CTRL+V" (slide 34, ≈33:39). The result is 1,800 hours of screen use, 1.9 million screenshots and 360,000 annotated actions. The recordings come from Screenomics, a Stanford project that followed more than 1,000 people for over a month; about 20 of them were sampled (≈39:01).

![Slide 34 — NAPsack: Labeling Interaction Data at Scale](../raw/images/16-proactive-agents/slide-34.jpg)

*Lecture 16, slide 34: Collect, compress, annotate. The colored dots are key presses, moves, clicks and scrolls. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

### LongNAP: recall, then predict

What you just did should immediately change the prediction. Learning by changing the weights is too slow for that, while learning from examples in the context is fast. So LongNAP trains a policy that **retrieves** relevant past reasoning about this user and uses it as examples (≈34:25–35:12).

1. Reason about what to look for, $z^{\text{retrieve}} \sim p_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t} \right)$, and fetch it from memory, $D = \mathcal{R}(z^{\text{retrieve}})$.
2. Reason again with what came back, $z^{\text{predict}} \sim p_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t}, z^{\text{retrieve}}, D \right)$.
3. Predict the next actions, $\mathcal{E}_ {t+1:t+h} \sim \pi_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t}, D, z^{\text{predict}} \right)$.

In these formulas $z$ is a piece of reasoning, $\mathcal{R}$ the retriever, $D$ the retrieved memories and $\pi_{\theta}$ the policy (slide 36, ≈35:58).

![Slide 36 — LongNAP: reasoning to retrieve, then reasoning to predict](../raw/images/16-proactive-agents/slide-36.jpg)

*Lecture 16, slide 36: Paper reviews arrive; the model recalls how this user works with co-authors, and predicts three actions. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**The reward is free.** Make several guesses, wait a little, and see what the user really did. The guesses that fit get a high reward (slide 35, ≈35:12–36:45). "You get reward by just 'watching and waiting'", says slide 36. No human has to label anything. For how a policy is trained from rewards, see [weight optimization](weight-optimization.md#reinforcement-learning-learn-from-rewards).

![Slide 35 — LongNAP: Long-context Next Action Prediction](../raw/images/16-proactive-agents/slide-35.jpg)

*Lecture 16, slide 35: Past context (left), reasoning (middle), and several guesses about the future (right), each scored by what really happened. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

### Results

| Method | Model | Judge score |
| --- | --- | --- |
| **LongNAP** | Qwen VL | **0.37** |
| Supervised fine-tuning | Qwen VL | 0.21 |
| Few-shot | Qwen VL | 0.20 |
| Zero-shot | Qwen VL | 0.18 |
| Few-shot | Gemini | 0.27 |
| Zero-shot | Gemini | 0.26 |

(Slide 37, ≈36:45. The slide does not describe the judge.) The headline gives the lead over the baselines as 39.4%.

**Some users are more predictable than others.** A separate model was trained for each user. On average the score rises from about 0.20 to about 0.37 over ten epochs. For single users it ends anywhere between about 0.28 and 0.47 (read off slide 37's chart, ≈36:45–37:30).

![Slide 37 — LongNAP outperforms baselines by 39.4%](../raw/images/16-proactive-agents/slide-37.jpg)

*Lecture 16, slide 37: Methods compared (left), and one grey line per user during training (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

The model does use its long memory: when predicting, it often goes back several days (slide 38, ≈37:30). Its reasoning reads like this: "The user's actions suggest a habitual and possibly patterned behavior of completing surveys and managing their Yahoo Mail inbox."

![Slide 38 — LongNAP retrieves over much of its past context](../raw/images/16-proactive-agents/slide-38.jpg)

*Lecture 16, slide 38: Each line joins a prediction (upper row) to a moment it recalled (lower row). Long slanted lines reach back days. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

With data this sensitive, the choice of model matters too: you may have to host it yourself (≈36:45, partly inaudible).
