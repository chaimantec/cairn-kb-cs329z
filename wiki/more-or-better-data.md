# More data or better data?

**Covered in:** [lecture 11](11-data-selection-and-quality.md), 13:09–13:55 and 1:05:51–1:12:59. Slide numbers are lecture 11's. How to judge single tasks and runs is on [selecting training tasks](selecting-training-tasks.md) and [selecting trajectories](selecting-trajectories.md).

If you had both, you would take both. The question matters when compute or money is limited, or when data is hard to get (≈1:05:51–1:06:38). Passages marked "slides only" were not discussed in the recording, which was short of time here.

![Slide 52 — More data, or better data: is less more?](../raw/images/11-data-selection-and-quality/slide-52.jpg)

*Lecture 11, slide 52: A sketch, not data. A small curated set (red) starts ahead, and a growing unfiltered one (grey) overtakes it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

## Less is more: LIMA and LIMI

The idea is older than agents. LIMA ("Less Is More for Alignment") showed that about 1,000 carefully chosen examples of dialogue could compete with much larger sets for instruction tuning (≈13:09–13:55, slide 53). LIMI (Xiao et al., 2025) makes the same claim for agents.

![Slide 54 — LIMI: 78 trajectories versus 10,000](../raw/images/11-data-selection-and-quality/slide-54.jpg)

*Lecture 11, slide 54: Left: LIMI against other models on AgencyBench. Right: performance against the number of training samples. LIMI is at the top left, with the fewest samples and the highest score. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Fine-tuned on **78 trajectories**, LIMI scores 73.5% on AgencyBench. A model trained on 10,000 samples, 128 times as many, scores 47.8% (slide 54). The 78 were curated by hand (slides only):

- Of the 78 tasks, 60 came from real work by developers and researchers, and 18 from queries that were synthesized from GitHub pull requests (slide 55).
- Four PhD students worked with GPT-5 on each task until it succeeded. The trajectories are 42,400 tokens long on average (slide 56).

**The fine print** (slide 57, ≈1:09:01). AgencyBench has only 10 tasks, and many of its authors are also LIMI's. Without the command-line environment, LIMI's lead almost disappears: 50.0% against 48.7% for GLM-4.5. John Yang finds the result impressive, but says that an evaluation has to be as broad as the ability you claim.

Aloud, John Yang presents LIMI mainly as a case for specialized models: instead of one model fine-tuned on 10,000 mixed trajectories, take copies of it, fine-tune one on 1,000 coding runs and another on 1,000 web runs, and route each request to the right one (≈1:07:24–1:08:13). The numbers are only an illustration. The slides do not describe LIMI this way: slide 56 shows a single set that mixes coding and research tasks.

## More is more: Orchard

Orchard (Peng et al., 2026) tests the opposite claim directly. The base model and the recipe stay the same. Only the number of trajectories and the way of choosing them change, in 18 training runs (slides 58–60, summarized at ≈1:09:50–1:11:23). Scores are the share of SWE-bench Verified tasks solved, in percent:

| Trajectories | Random | Diverse repositories | Concentrated repositories | Multi-file | Large diff | Composite |
| --- | --- | --- | --- | --- | --- | --- |
| 512 | 45.8 | 44.0 | 47.9 | 47.5 | 49.5 | 48.1 |
| 1,024 | 50.3 | 49.0 | 51.3 | 51.6 | 52.2 | 52.1 |
| 2,048 | 52.8 | 52.2 | 53.4 | 54.2 | 52.9 | 53.7 |

- **Any of these helps a lot.** The base model scores 22.0%, and the worst of the 18 runs doubles that.
- **Size beats selection.** Four times as much data adds 8.2 points for the weakest strategy. At 512 trajectories, the best and worst strategies are 5.5 points apart.
- **Selection matters most when data is scarce.** At 2,048 trajectories the gap between best and worst is only 2.0 points. (This is read from the table; the slide does not say it.)

![Slide 59 — Orchard: any good SFT helps](../raw/images/11-data-selection-and-quality/slide-59.png)

*Lecture 11, slide 59: The grey part is the level of the untrained model. Even the worst choice of data adds 22 points. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

John Yang's summary is that more data tends to be better as long as the quality is "not super polluted": if tasks are valid and reliable, scale is usually good (≈1:10:36–1:11:23).

## Variety

### SWE-smith: many repositories or one

Take 700 trajectories, and change only how many repositories they come from (slides 66–67). A 7B model solves 10.3% of tasks when they come from 5 repositories, and 15.1% when they come from 100. The gain is roughly logarithmic in the number of repositories. (Slide 66 says "4 to 100"; the chart starts at 5.)

![Slide 67 — SWE-smith: performance against repository count](../raw/images/11-data-selection-and-quality/slide-67.jpg)

*Lecture 11, slide 67: Left: specializing on SymPy. In each color, the lighter bar was trained on SymPy; it wins on SymPy tasks and loses slightly elsewhere. Right: with 700 trajectories, more repositories give a better score. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

The left chart shows when to do the opposite. Training on 700 SymPy trajectories raised the 32B model from 33.3% to 42.4% on SymPy tasks, and lowered it from 40.2% to 38.3% on the rest. If you need a model for one code base, a small targeted set is enough (≈1:11:23–1:12:10). How SWE-smith makes its tasks is on [building training environments](building-training-environments.md#breaking-working-code-swe-smith).

### AgentRefine: learn to recover from mistakes

(Slides only; skipped in the lecture for time, ≈1:11:23.) Models trained on earlier agent data did well on the kinds of task they were trained on, and poorly on new ones (slide 61). In new environments, most errors were wrong formats, illogical reasoning, and repeating the same action (slide 62).

![Slide 61 — AgentRefine: held-in versus held-out tasks](../raw/images/11-data-selection-and-quality/slide-61.jpg)

*Lecture 11, slide 61: Blue is a model trained on earlier agent data, orange AgentRefine. Blue wins on the task it was trained on (left of the dashed line), and orange on all four new ones. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

AgentRefine (Fu et al., ICLR 2025) has a model invent many different environments, and runs in which an agent makes mistakes and then corrects them. The model is trained on the correct steps and the corrections, while the mistakes are left out of the loss (slide 63). According to the slides, two things make it generalize: practice in correcting itself, and variety in environments and thoughts (slide 64).

![Slide 63 — AgentRefine: the data and tuning pipeline](../raw/images/11-data-selection-and-quality/slide-63.jpg)

*Lecture 11, slide 63: Left: scripts and trajectories are generated and checked; only runs with at least two corrected errors are kept. Right: the wrong step is left out of the loss. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

## Putting it together

(Slides only.) One last experiment, from The Verification Horizon, holds both answers (slide 68):

| Training set | Samples | Score |
| --- | --- | --- |
| Random choice | 9,139 | 21.61 |
| Filtered | 9,139 | 23.52 |
| Everything, unfiltered | 19,050 | 24.75 |

At the same size, filtering wins. But the full set, twice as large and unfiltered, beats both. The slide's reading is that filtering is most valuable when there are few candidates, and that this reconciles LIMI with Orchard.

The rule of thumb from the lecture (≈1:10:36–1:12:10):

- **Curate** if your compute budget is fixed and small, or if you need a specialist, such as a model that is extremely good at PyTorch. Then choose tasks that resemble that work.
- **Scale up** if you want a general model and can keep the tasks valid.
- **Keep the data varied** in either case. "Either way, diversity is what generalizes" (slide 52).

[CodeMidas](selecting-training-tasks.md#codemidas-checks-for-coding-tasks) is a useful third case. There, 5,000 filtered tasks beat 8,000 unfiltered ones, so filtering can also win against a somewhat larger set.
