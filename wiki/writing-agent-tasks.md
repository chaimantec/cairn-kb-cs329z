# Writing agent tasks: instruction, environment, verifier, and upkeep

**Covered in:** the [Terminal-Bench guest lecture](90-guest-terminal-bench.md), 28:09–43:46 and 46:50–54:33. Slide numbers are that lecture's. For the terms and the kinds of grader, see [evaluating agents](agent-evaluation.md). For producing tasks by the thousand, see [building training environments](building-training-environments.md).

A task has to settle two questions: what exactly are you measuring, and are you measuring it correctly? Marten says that this sounds extremely simple, but that companies are paid thousands or tens of thousands of dollars to get a single task right (slide 44, ≈29:44). Three things are hard:

1. making the instruction and the verifier agree;
2. preventing reward hacking;
3. making the task realistic, fair and interesting.

## The parts of a task

![Slide 43 — Task](../raw/images/90-guest-terminal-bench/slide-43.png)

*Guest lecture (Terminal-Bench), slide 43: A task in Harbor's format is one folder. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

In Harbor's format a task is a small folder (slide 43, ≈28:09–28:57):

- `instruction.md`: the prompt.
- `task.toml`: metadata, and how the task should be run.
- `environment/`: where the agent works, often a Dockerfile that describes a virtual computer.
- `solution/`: a reference solution, to check that the task can be solved as written.
- `tests/`: the verifier.

The folder says nothing about the agent, so any agent can be tried on it, and each task stands alone (≈28:09).

## The instruction

It should be **fully specified**, so that there is no doubt about the expected outcome; **as concise as possible**, because extra detail makes it easier for the text and the verifier to disagree; and **as natural as possible**, like what people really type into Claude Code, which is not a ten-page document (slide 45, ≈30:32–31:20). This is advice for Terminal-Bench. If you want to see how agents cope with vague or broken conditions, you may choose otherwise (≈30:32).

![Slide 46 — (An instruction before and after feedback)](../raw/images/90-guest-terminal-bench/slide-46.jpg)

*Guest lecture (Terminal-Bench), slide 46: The same task before review (left) and after (bottom right), with Marten's comment (top right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

In the example, the first version repeats itself, lists the full dimensions twice, uses headings and bold type, and tells the agent the software version. The review asks for the minimum that is still fully specified. Anything the agent can find in the environment goes, and so does anything that hands it part of the answer (≈31:20–32:06).

## The environment

The environment stands for the real situation in which you expect the agent to work (slide 47, ≈32:06–32:51). It can hold documents, code, or even running processes. Four pieces of advice:

- **Use real software rather than imitations** of it, so that the test matches the world.
- **Weigh internet access.** An open environment is more realistic. But the internet changes between runs, the answers may be on it, and an agent let loose on it raises safety questions (≈32:51–33:40).
- **Reduce flakiness.** Decide what is downloaded at run time and what is built into the image beforehand (≈33:40).
- **Add realistic clutter.** In one task the agent rebuilds an editable poster from a flat image and a folder of graphics. At first the folder held only the seven graphics needed. The reviewed version adds seven that do not belong, as a company's real folder would (slide 48, ≈33:40–35:12).

![Slide 48 — (An environment before and after feedback)](../raw/images/90-guest-terminal-bench/slide-48.jpg)

*Guest lecture (Terminal-Bench), slide 48: The target poster, the original seven files, and the fourteen after review, half of them distractors. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

## The verifier

Marten calls this probably the hardest part and also the most valuable (≈36:46). Think of a verifier as a **classifier** that sorts the state the agent leaves behind into pass and fail (slide 49, ≈36:46–38:18). In Terminal-Bench the reward is binary, though it could be continuous. Like any classifier, it makes two kinds of error:

- **False positive:** a wrong solution passes, for instance because the tests do not cover everything the instruction asks for.
- **False negative:** a correct solution fails, for instance because the tests expect something the instruction never said.

Guard against both by mapping requirements one to one: everything the verifier checks is in the instruction, and everything the instruction requires is checked. An agent that follows the instruction exactly should get full reward (≈37:31).

This is also where people matter most. If thousands of trials run against one verifier, a little human work on it has a large effect. Marten's advice is to spend your effort on where it draws the line between right and wrong (≈1:10:18–1:11:05).

Lecture 13 adds a tip for tests that are too rigid, and a comparison of code, human and model graders: see [choosing a grader](grader-types.md).

## Reward hacking

Reward hacking is when an agent is rewarded for an outcome that is not the one the task meant (≈39:05). Preventing it is, in Marten's words, a game that is "probably never ending", because agents keep getting more capable. At some point you can expect them to find unknown exploits in the infrastructure itself, and there is only so much a task writer can do (≈39:52).

**What the infrastructure can do.** Harbor can run a task with a separate verifier. The agent works in one container. What it produces, the **artifact**, is collected, and the agent's container is destroyed. A fresh container then receives the artifact and runs the tests, so nothing the agent left running can interfere (slide 51, ≈40:38). If the artifact is code, the verifier must also protect itself from running it (≈41:24).

![Slide 51 — Reward hacking](../raw/images/90-guest-terminal-bench/slide-51.png)

*Guest lecture (Terminal-Bench), slide 51: Only the artifact crosses from the agent's environment to the verifier's, and the tests exist only on the verifier's side. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

**What only the task writer can do.** Some hacks belong to one task. Lean is a proof checker, and its kernel has bugs. In tasks that required a Lean proof, agents could get past the check by exploiting them (≈41:24). The post on slide 52 describes one attempt in Terminal-Bench-Science: Meta's Muse Spark 1.3 searched online for known kernel bugs, found one, and built a proof around it to pass the grader.

Lecture 12 covers [benchmark design](benchmark-design.md) as a whole, including shortcuts and contamination. Lecture 1 shows other cases, such as a model that rewrites its own reward, on [reliability and safety](reliability-and-safety.md#ways-agents-go-wrong). Lecture 10 explains what happens when a model is *trained* on tasks with loopholes: see [what agent data teaches by accident](what-agent-data-teaches.md#reward-hacking).

## The solution

Not every benchmark needs a reference solution, but it is a useful way to find bugs in your verifier and environment (slide 53, ≈41:24). It should not just write out the right answer. It should work in the environment, much as an agent would, so that it tests both.

The example is a music task: complete a four-part harmonization in the style of a Bach chorale, following rules that a program can check (slide 54, ≈42:11). The solution is not a list of notes. It is a backtracking program that tries combinations from the beginning and steps back whenever a rule is broken (≈42:59).

## Checking tasks before release

Tasks are complex pieces of software, so expect bugs (≈46:50–47:36). Before release, each Terminal-Bench task goes through several checks (slide 59, ≈47:36–48:23):

![Slide 59 — Task QA](../raw/images/90-guest-terminal-bench/slide-59.png)

*Guest lecture (Terminal-Bench), slide 59: Checks from simple to elaborate. The agent judge reads the trajectories of the frontier and cheat agents. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

- **Static checks** are ordinary programs that look for misconfiguration.
- **An agent judge** handles what needs intelligence, above all whether every requirement in the instruction maps to the verifier.
- **The oracle agent** runs the reference solution.
- **Frontier agents** try the task for real.
- **Cheat agents** try to break it.
- **An agent judge on the trajectories** reads those runs for signs that the task is broken.

Lecture 11 shows similar checks run automatically on tens of thousands of training tasks: see [checking without people](selecting-training-tasks.md#checking-without-people).

## Fixing tasks after release

Use turns up problems that checks miss: flaky tasks, infrastructure noise, and new behavior from new models (slide 60, ≈50:40–52:12). Two of these grow as models improve. They find new reward hacks, and they reach correct solutions that the verifier does not accept, where earlier models had failed long before that point.

![Slide 60 — CI/CD](../raw/images/90-guest-terminal-bench/slide-60.png)

*Guest lecture (Terminal-Bench), slide 60: Tasks go from GitHub into a Harbor release and onto the leaderboard, and issues found there go back to GitHub. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

A fix raises the question of which old results still count. Running agents is the expensive part, so Harbor's version numbers say how much has to be repeated (slide 61, ≈52:12–52:58):

| Change to version (x, y, z) | What changed | Old trials | Examples |
| --- | --- | --- | --- |
| (x+1, y, z) | anything the agent sees | **rerun** | an underspecified prompt, new data or tools |
| (x, y+1, z) | the verifier | **regrade** the saved results | an overly strict test, a patched reward hack |
| (x, y, z+1) | metadata | **reuse** as they are | documentation, a flaky oracle solution, a typo in the prompt |

![Slide 61 — Versioning](../raw/images/90-guest-terminal-bench/slide-61.png)

*Guest lecture (Terminal-Bench), slide 61: The full list of changes that call for a rerun, a regrade, or neither. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf)*

## Questions from the room

- *Is the oracle given access to the solution?* The oracle is the solution. It is an agent with no model in it, and it just executes the solution script. Marten adds a related idea: give a real agent a hint and look for the smallest one with which it succeeds, which tells you where the difficulty lies (≈48:23–49:08).
- *What do you do with the results of these checks?* The first two return failures or warnings, and you fix the task. Running agents shows more. It may turn up a package version that does not work in the environment, and often the task turns out to be hard for a different reason than the author thought (≈49:08–50:40).
- *If the benchmark keeps changing, how can results reported weeks apart be compared?* Being able to compare is an explicit goal. Updates come at intervals, not daily. The leaderboard keeps the historical results, and model releases usually print the scores of other models beside their own (≈53:43–54:33).
