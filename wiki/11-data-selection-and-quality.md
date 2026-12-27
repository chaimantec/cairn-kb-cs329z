# Lecture 11 — Data selection and quality

**Lecturer:** John Yang · Mon Nov 2, 2026 ·
[video](https://www.youtube.com/watch?v=y2cwbmOy12U) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf) ·
[slide text](../raw/slides/11-data-selection-and-quality.md) ·
[transcript](../raw/transcripts/11-data-selection-and-quality.md)

[Lecture 10](10-data-for-agents.md) showed how tasks and trajectories for agents are made at scale. This lecture asks which of them to keep. It has three parts: which tasks are worth training on, which trajectories are worth imitating, and whether more data or better data wins. It is the second and last lecture of the course's data chapter.

The site's file for this lecture is `lecture12.pdf`, because the site counts guest sessions. Slide N here is page N of that PDF. "John Yang" is written out on these pages, since lectures 1, 3 and 4 are by Diyi Yang.

## Making data is cheap, choosing it is hard

Suppose you can produce 100,000 training environments, but have the compute for only 10,000. Or you want a model that is very good at Python, or that avoids a certain way of solving problems. Then you have to choose, and what you want decides how (≈2:26–3:12).

The lecture's opening example is Meta's Code World Model (CWM) paper, which John Yang recommends as an end-to-end account of training a coding agent (slide 7, ≈5:31–7:48). It produced 3 million trajectories from about 10,200 Docker images of 3,150 repositories. Two of its choices:

- **Drop near-duplicates.** Within one repository, any two trajectories that were kept have a Jaccard similarity below 0.5.
- **Keep failed attempts.** The slide's reason is that the goal is a model of how code environments behave. John Yang adds a second reason: if you keep only successes, the data leans toward what the teacher model can already solve, and leaves out the rest.

Every later step throws data away too. The funnel on slide 8 is the plan of the lecture (≈7:48–10:06). John Yang calls it a helpful way to think, not an exact model, and asks students to question it.

![Slide 8 — Motivation: every stage of the pipeline throws data away](../raw/images/11-data-selection-and-quality/slide-8.png)

*Lecture 11, slide 8: The funnel. Tasks are first checked, then matched to the model's ability; then the runs on them are filtered; what is left is the training mix. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

The lecture takes environments first and trajectories second. In real training it is usually the other way round: supervised fine-tuning (SFT) on trajectories comes first, then reinforcement learning (RL) in environments (≈9:19–10:06). "Task" and "environment" are used almost interchangeably (≈2:26).

**Training data goes bad in three ways** (slide 10, ≈10:52–12:23):

| Problem | Meaning | Example given aloud |
| --- | --- | --- |
| Wrong signal | the verifier is broken, or the success was a hack | a well-formed SWE-bench task whose future Git history was left in the environment |
| No signal | the task is too easy or too hard to learn from | |
| Redundant signal | more of the same | keeping only SWE-smith's successful runs covers 40 of its 128 repositories |

Choosing well makes a measurable difference: slide 11 repeats lecture 10's [OpenThoughts-Agent chart](10-data-for-agents.md#why-data), where the same base model with the same number of trajectories scores differently depending on which trajectories they are.

## Which tasks are worth training on?

The slides describe a loop of four steps (slide 14):

| Step | Examples in the lecture |
| --- | --- |
| 1. Filter out broken or unreliable tasks | SWE-bench Verified |
| 2. Check that tasks are valid by running them | APIGen, CodeMidas |
| 3. Keep tasks the model sometimes solves | DAPO, LEGO-RL |
| 4. Select again as the model improves | WebRL |

The first two make a task **valid**: the problem statement and the verifier agree, and the result can be trusted. The last two make it **learnable** for one model at one moment. A task such as writing NumPy from scratch may be perfectly valid, but if a small model fails it 100 times out of 100, there is nothing to learn from it (≈8:33–9:19).

[Selecting training tasks](selecting-training-tasks.md) explains each step, with the methods and their results.

## Which trajectories are worth imitating?

SFT is often a warm-up for RL. If a model scores zero on every task, RL has nothing to work with. Learning to imitate some trajectories gives it a foothold on the easier tasks (≈48:53–49:39).

But a run that passed the tests is not always a good example, and a run that failed is not always useless. Slide 36 sorts the cases:

![Slide 36 — Which trajectories are worth imitating: four cases](../raw/images/11-data-selection-and-quality/slide-36.png)

*Lecture 11, slide 36: Four cases, and the paper that deals with each. Passing the tests is only the start of the check. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

- **Cheats.** The run passed by a shortcut. Watch how the agent got there (The Verification Horizon).
- **Sloppy runs.** The run passed, but with useless, repeated or risky steps. Choose by the quality of the process (SWE-Prime).
- **Failures with a label.** Keep the failed runs, and tell the model that they failed (NAT).
- **Good steps inside failures.** Find the useful part of a failed expert run (EEF).

[Selecting trajectories](selecting-trajectories.md) covers all four.

## More data, or better data?

John Yang does not see a real conflict: "More data is always good. Better data is always good. The best case is you have more better data." The choice arises because compute and budgets are limited (≈1:05:51–1:06:38).

- **Less can be more.** LIMI trained on 78 hand-made trajectories and beat a model trained on 10,000, on one small benchmark.
- **More can be more.** In Orchard, going from 512 to 2,048 trajectories helped more than any way of choosing them.
- **Variety matters in both cases.** With the same 700 trajectories, SWE-smith's model does better when they come from 100 repositories than from 5.

Curate when data is scarce or the goal is narrow. At scale, size and diversity win, as long as the quality is not badly polluted. [More data or better data](more-or-better-data.md) has the evidence and its limits.

This part was rushed. Orchard was only summarized and AgentRefine was skipped, so those passages rest mostly on the slides.

## Questions from the room

- *How do you know that the filtering works? What if only 1,000 tasks were left after cleaning? And one of the gains was tiny.* John Yang says he would have to look at the paper to be sure. The guess is that it shows that, within one finite set, a chosen part beats the whole, and that this could carry over to larger sets. Filtering for quality does not contradict the idea that more tasks are better; the two are independent. Whether it is worth the effort depends on your goal. With a fixed compute budget you cannot train on everything, so filtering gets the most out of it. With unlimited compute, "maybe you can make an argument" that it matters less (≈41:51–44:56). The student remembers a gain of 0.4; the slide says 0.59 points on SWE-bench Pro (slide 24).
- *Did WebRL's big improvement come from having a language model write new synthetic tasks and training on them?* Yes. The tasks are written in the style of WebArena, inside the RL loop (≈44:56–45:46).
- *Could the model that writes the tasks simply produce tasks much like the test set? That seems close to reward hacking.* John Yang agrees that this can happen, for instance by copying a WebArena task and changing the website's name. The advice is to keep it in mind when reading about models that improve themselves. Training tasks may resemble the test in kind, but a task inspired by a particular test task is where it gets "hairy". Keep a clean gap between the two sets. In the end that is the responsibility of the people who run the training (≈46:31–48:53).

## Takeaways

The summary slide repeats the funnel with one piece of advice for each part (slide 70):

![Slide 70 — Summary](../raw/images/11-data-selection-and-quality/slide-70.png)

*Lecture 11, slide 70: The same funnel as on slide 8, now with the advice for tasks, trajectories and the training mix. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Slide 69 turns it into a checklist: verify tasks, screen them for difficulty, audit the successes, keep the failures with a label, and scale up diverse sources.

In closing, John Yang separates two kinds of filter (≈1:12:59–1:14:33). Whether a task is valid hardly depends on the model. Which tasks are learnable and which trajectories to pick depend on your model, your budget and what you want the model to be good at. Data and evaluation also drive each other: better evaluations show what data is needed, the model improves, and then harder evaluations are needed. Evaluation is the subject of [the next lecture](12-evaluation-and-benchmark-design.md).
