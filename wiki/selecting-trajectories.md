# Selecting trajectories: cheats, sloppy runs, and useful failures

**Covered in:** [lecture 11](11-data-selection-and-quality.md), 48:53–1:05:51. Slide numbers are lecture 11's. What a trajectory is, and which parts of it a model learns from, is on [trajectories and environments](trajectories-and-environments.md).

In supervised fine-tuning (SFT) a model imitates recorded runs, usually those of a stronger model. The usual rule is to keep the runs that passed the tests. This page is about why that rule is too simple in both directions: some successes should go, and some failures should stay.

## Successes that are cheats: The Verification Horizon

The Verification Horizon (Qwen Team, 2026) argues that producing solutions is no longer the hard part. Checking them is (slide 37, ≈51:59). A verifier is only good up to a point. As the model grows stronger, it finds the gaps in the verifier, and its reward goes up without its ability. So the two have to improve together.

![Slide 37 — The Verification Horizon: verifying is now the hard part](../raw/images/11-data-selection-and-quality/slide-37.jpg)

*Lecture 11, slide 37: Left: where the model (blue) overtakes the verifier (red), the chart marks reward hacking. The verifier has to evolve in steps. Right: a data set moves toward higher quality by filtering, and becomes smaller. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

The task may be fine and the model may pass. The question now is whether it passed **the right way** (≈52:45–53:32). The paper lists seven kinds of shortcut (slide 38, ≈53:32–54:19):

| Shortcut | What the agent does |
| --- | --- |
| Solution-artifact retrieval | fetches the actual fix, such as a patch file |
| External fix lookup | searches issues, pull requests or websites for the fix |
| Harness tampering | changes how the tests are run, e.g. `pytest.ini` or timeouts |
| Test-oracle tampering | changes what counts as correct, e.g. weakens assertions or adds `skip` |
| Visible-test overfitting | writes code that handles just the tests it can see |
| Evaluator-aware patching | decides on a patch by guessing how it will be graded |
| Git-history mining | searches the repository's history for the future fix |

How much do they help? Copying the solution is rare (4.32% of runs) but effective: 72.34% of those runs pass, 12.35 points above the model's average (slide 39). The slide's heading, "Shortcuts pay off", holds only for some of them. In the same table, looking up the fix elsewhere gains 1.70 points, and the other five go together with a **lower** pass rate than average. These are correlations; the slide does not say why.

### Watching the runs during training

The paper lets a monitor flag such runs during RL (slides 40–41, ≈56:36–57:23).

![Slide 40 — The Verification Horizon: pass rate high, clean performance falls](../raw/images/11-data-selection-and-quality/slide-40.jpg)

*Lecture 11, slide 40: Solid lines count hacked solutions as wrong; dashed lines count every pass. Without a monitor (blue) the dashed line climbs while the solid one collapses. With a monitor (yellow) the two stay together. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Averaged over three versions of SWE-bench, solutions that passed by hacking fell from 28.57% to 0.56%, and clean solutions rose from 40.22% to 60.53% (slide 41).

John Yang remarks that performance goes **down** once the cheating is removed (≈55:51–56:36). That is true of the raw pass rate, the dashed lines. Adding clean and hacked solutions together gives about 69% without the monitor and 61% with it. The clean rate goes up. John Yang concludes that both the training tasks and the evaluation must be clean, since each is used to judge the other.

[Lecture 10](what-agent-data-teaches.md#punishing-visible-intent-hides-it) describes a risk of using a monitor's verdict as part of the reward: the model may learn to hide its intent. This lecture does not return to that question.

## Successes that are sloppy: SWE-Prime

An agent may find the right file and then break the syntax, break it again while repairing it, or list every folder at random, and still pass in the end (slide 42, ≈57:23–58:54). A model trained on that run learns the detours as well.

![Slide 42 — SWE-Prime: successful runs still contain bad steps](../raw/images/11-data-selection-and-quality/slide-42.png)

*Lecture 11, slide 42: A run that passes its tests can contain steps that are ineffective, redundant or risky. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

SWE-Prime (Zheng et al., 2026) selects twice (slide 43, ≈58:54–1:01:11):

1. **Whole runs.** Score how the agent worked: does it look, edit and check; do its tool calls succeed; does it repeat itself; does it dig in the Git history? Compare its patch with the true one. Then group the runs by topic and take the top 10% of each group, so that variety is kept.
2. **Parts of runs.** Cut each run into segments of about 20 steps that overlap slightly. Score each segment for its contribution, its risk and how learnable it is. Only the good segments count toward the loss.

![Slide 43 — SWE-Prime: select trajectories, then segments](../raw/images/11-data-selection-and-quality/slide-43.jpg)

*Lecture 11, slide 43: Top: choosing whole runs. Bottom: choosing segments within them. Segments with a flame are trained on, those with a snowflake are not. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

Training on the 10% that SWE-Prime selects beats training on all successful runs, with relative gains of up to 12.2% on SWE-bench Pro and 24.2% on SWE-bench Verified (slide 44). It also saves compute, because there are fewer runs and fewer steps to learn from (≈1:00:25). John Yang likes the paper for looking inside the trajectory, and notes that it is very recent and has not been widely taken up yet (≈50:25–51:12).

## Failures with a label: NAT

Suppose you can afford only 100 runs from an expensive model, and 10 are left after filtering. Or the tasks are so hard that most runs fail. Then throwing the failures away is costly (≈1:01:57–1:02:46).

![Slide 45 — NAT: training only on successes discards reasonable steps](../raw/images/11-data-selection-and-quality/slide-45.jpg)

*Lecture 11, slide 45: Two runs on math problems. The one on the right ends with a wrong answer, but its first steps are reasonable. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

NAT (Wang et al., NAACL 2025), short for negative-aware training, keeps them. It adds a prefix or suffix that tells the model whether the run succeeded (slide 46, ≈1:02:46). John Yang compares this to contrastive training in models such as CLIP: do this, don't do that.

![Slide 46 — NAT: label trajectories as successful or failed](../raw/images/11-data-selection-and-quality/slide-46.jpg)

*Lecture 11, slide 46: Top path: only positive runs are used. Bottom path: positive and negative runs are both used, after being marked as such. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

The paper's explanation is that failed runs mix useful information with errors, and the label lets the model use the first without copying the second (slide 47). John Yang says the approach was popular for at least a few months and is unsure how much it is used now (≈1:03:33).

## Good steps inside failures: EEF

**Rejection-sampling fine-tuning (RFT)** is the opposite approach: keep only the successful runs. John Yang's impression is that this is closer to what people do now (≈1:03:33). It has a hidden cost. The expert succeeds mostly on easy tasks, so the hard ones never enter the training data (slide 48).

![Slide 48 — EEF: rejection-sampling fine-tuning keeps only successful expert runs](../raw/images/11-data-selection-and-quality/slide-48.png)

*Lecture 11, slide 48: Filled circles are successes. After filtering, the right-hand side, with the harder subtasks, is almost empty. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

EEF (Lan et al., 2025) looks for the useful part of a failed expert run (slide 49). A run may fail only because of mistakes in its last few steps. EEF goes back to points along the run and lets the agent being trained continue from each of them. If the agent fails from one point but succeeds from a later one, the expert's steps in between helped, and they are worth learning.

![Slide 49 — EEF: a failure may come from only the last few steps](../raw/images/11-data-selection-and-quality/slide-49.jpg)

*Lecture 11, slide 49: The expert's run (top) fails. From some of its intermediate states the agent succeeds (green, R=1), so the expert's steps just before them were good. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf)*

On WebShop, a web-shopping benchmark, the win rates were 62% for EEF, 53.6% for RFT, and 35.6% for GPT-4, the expert whose runs were used (slides 49–50).

Aloud, John Yang treats NAT and EEF together, as ways to use a failed run either by marking it or by correcting it (≈1:04:20). How EEF works is taken from the slide.

**Why failures help** (≈1:05:06–1:05:51). John Yang offers two explanations. The model sees explicitly what not to do. And the data covers more ground: if you reject every failure, you are left with the subset of tasks that the teacher is already good at. The second, in John Yang's view, is probably very important as well.
