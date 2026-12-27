# SWE-agent and the agent-computer interface

**Covered in:** [lecture 15](15-coding-agents.md), 42:56–59:16. Slide numbers are that lecture's. What came after is on [scaffolds for coding agents](coding-agent-scaffolds.md).

SWE-agent (Yang et al., 2024) put a language model in a terminal and pointed it at [SWE-bench](coding-benchmarks.md#swe-bench-real-repositories). Its argument is that how a model touches the environment decides much of how well it does, and that this layer can be designed. John Yang is one of its authors.

## One thing, four names

"Agent Computer Interface", "harness", "scaffold" and "agent" refer to the same thing in this lecture: "an interface facilitating how LMs interact with a terminal environment" (slide 57). The paper's own term is **agent-computer interface** (ACI). It covers the commands the model can use and the form in which results come back.

![Slide 56 — Agents: introducing SWE-agent and the Agent-Computer Interface](../raw/images/15-coding-agents/slide-56.jpg)

*Lecture 15, slide 56: Commands go from the model to the computer (blue), and feedback comes back (orange). Both pass through the interface, which is the part being designed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Before: retrieval, then one edit

SWE-bench's first baselines were not agents. A retriever (BM25) picked the files that best matched the issue, and the model edited them and produced a patch, with no chance to try again (slide 53, ≈46:05–46:51). In hindsight this was "very, very weak". GPT-4 Turbo resolved 1.31% of the issues that way.

[InterCode](coding-benchmarks.md#intercode-let-the-model-iterate) had already shown that models do better with a terminal and several turns. So why not put the two together? It did not simply work, because the problem had become much harder: the model now had to work through a whole code base, not one file (≈46:51–47:39).

## Why a plain terminal was not enough

People have editors such as VS Code. A model of 2024 differed from them in ways that matter for the interface (slide 55): it takes discrete steps, is sensitive to noisy input, and cannot rely on a graphical screen. Yet it could benefit from many of the same features.

**Silence was misread.** `rm -rf` prints nothing when it succeeds. The first version of the agent passed that empty output straight back. The models were trained to chat, so one of them took it as a user who did not answer. John Yang remembers a trace of a ChatGPT 3.5 model deciding that "the user must be upset at me", trying the same removal again, and ten turns later concluding that it had "done a terrible job". The remedy is one line in the harness: when there is no output, say so (≈47:39–49:13).

**Editing was hard.** With only Bash, you change a file with `sed`, a find-and-replace command that is fussy about spaces and escapes. Models were not good at it (≈49:13–49:59). SWE-agent went through two steps (slide 58, ≈49:59–52:15):

1. **An edit command.** Replace lines 1055 to 1058 with this text. Edits now succeeded more often, but models were unsure whether the last line was included, and broke files.
2. **An edit command with a linter.** After each edit a syntax check runs. If the edit would break the file, it is not applied, and the model is shown what went wrong.

The failure that the linter stops was a real one. In one trajectory the model kept adding closing braces, 17 in a row (≈52:15).

![Slide 58 — Agents: why bash alone fails at editing, and linting edits](../raw/images/15-coding-agents/slide-58.jpg)

*Lecture 15, slide 58: The same bug, handled with Bash alone (red), with an edit command (orange, leaving a stray brace on line 1061), and with an edit command that rejects broken edits (green). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**Searching was hard.** With Bash alone the model repeats `ls` and `cd`, or `grep` returns far too many results. A first search tool showed one result at a time, and the agent paged through every one. The second showed all matches in one short list, and asked for a narrower search when there were too many (slide 59; the lecture skipped it for time).

![Slide 59 — Agents: why bash alone fails at search, and summarized search](../raw/images/15-coding-agents/slide-59.jpg)

*Lecture 15, slide 59: Three ways to find a class: walking the folders, paging through 15 results one by one, or getting one short list. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**Mistakes stayed in view.** Models "often exhibit 'cascading' failures" (slide 60). Should a wrong action and its recovery stay in the [context](context-engineering.md)? Keeping it lets the model refer back to it. But the model may also learn from its own history that the way to work is to make a mistake first and then correct it. SWE-agent removes old formatting errors and collapses old outputs. John Yang adds that with today's models this is "certainly not an issue anymore" (≈52:15–53:04).

![Slide 60 — Agents: cascading failures and context management](../raw/images/15-coding-agents/slide-60.jpg)

*Lecture 15, slide 60: What the model sees: old outputs are collapsed, malformed actions removed, and empty output is announced. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Results

| Setup | SWE-bench | SWE-bench Lite |
| --- | --- | --- |
| Retrieval, GPT-4 Turbo | 1.31% | 2.67% |
| Retrieval, Claude 3 Opus | 3.79% | 4.33% |
| Shell only, GPT-4 Turbo | – | 11.00% |
| SWE-agent, GPT-4 Turbo | **12.47%** | **18.00%** |
| SWE-agent, Claude 3 Opus | 10.46% | 13.00% |

(Slide 61. The full set has 2,294 issues and Lite has 300, ≈53:51 and ≈57:45.)

The same model went from 1.31% to 12.47% (≈53:51). The Lite column separates two effects. Giving GPT-4 Turbo a plain shell instead of retrieval took it from 2.67% to 11.00%, and the designed interface took it on to 18.00%. It also cost more: \$1.59 per issue on the full set, against \$0.13 for retrieval.

## Which design choices mattered

An ablation changes one part at a time and measures the loss. On Lite, the complete SWE-agent scores 18.0 (slide 62):

| Part | In SWE-agent | Alternatives |
| --- | --- | --- |
| Editor | edit command with linting | without linting 15.0; no edit command 10.3 |
| Search | all matches in a summary | one by one 12.0; no search command 15.7 |
| File viewer | 100 lines at a time | 30 lines 14.3; the whole file 12.7 |
| Context | the last five observations | the full history 15.0; no example run 16.3 |

A bad tool can be worse than none: paging through search results scored below having no search command at all. And the file viewer had a "Goldilocks number". Too little of a file does not help, and a model that prints a file of 1,000 lines is going to "overwhelm itself" (≈54:38–55:25).

Today's models have taken over such habits. Look at the commands in a Codex trace, and the model checks how long a file is first, or prints only a part of it. What was once a decision in the harness has become behavior of the model, through training (≈55:25–56:11).

## Reading the trajectories

A trajectory is the full record of a run. Counting which action comes at which turn shows that the agent is not "shooting in the dark" (slide 63, ≈59:16–1:00:01). In the first turn it mostly does one of two things: it searches for the place the issue describes, or it creates a file. The second happens because some issues contain code that reproduces the problem, and the model copies that code into a new file and runs it. Editing dominates later.

![Slide 63 — Agents: analyzing trajectories (actions per turn and failure modes)](../raw/images/15-coding-agents/slide-63.jpg)

*Lecture 15, slide 63: Left: what the agent does at each turn, in runs it solved. Right: why unsolved runs failed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

Among the unsolved runs, about half failed with a wrong or overly specific implementation (39.9% and 12.1%), and 23.4% because the agent could not recover from its own edit. A language model assigned these labels.

John Yang recommends this kind of analysis to anyone who builds a benchmark: a good way to show that your task is interesting is "to really go deep and analyze the trajectory" (≈58:31). With two thousand files that is manageable. With millions of runs a day, as in training, monitoring them is an open problem, and it matters for [safety](defending-agents.md) as well (≈57:45–58:31).

## How to run such experiments

A student asked about the order of experiments in a paper, and how to know that a score is good enough (the question is partly unclear in the recording). John Yang's advice (≈56:11–57:45):

- Get the main results first. The ablations come after.
- For agents, run three to five times and report confidence bounds, so that people know how much a score varies. See [reporting repeated runs](reporting-repeated-runs.md).
- Ablations can use a part of the test set. SWE-agent used 300 tasks, because the full set was too expensive, and ran them five times to show that the gains were not chance.
