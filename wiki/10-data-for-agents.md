# Lecture 10 — What data do agents need?

**Lecturer:** John Yang · Wed Oct 28, 2026 ·
[video](https://www.youtube.com/watch?v=HbgZFwWj4vY) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) ·
[slide text](../raw/slides/10-data-for-agents.md) ·
[transcript](../raw/transcripts/10-data-for-agents.md)

The first half of the course treated the language model as fixed and improved the system around it. This lecture turns to the model itself, with data as the main lever. It explains what "agent data" is, goes through more than a dozen projects that produce it at scale, and ends with what such data can teach a model by accident. [Lecture 11](11-data-selection-and-quality.md) is about choosing which data to train on.

The site's file for this lecture is `lecture11.pdf`, because the site counts guest sessions. Slide N here is page N of that PDF. "John Yang" is written out on these pages, since lectures 1, 3 and 4 are by Diyi Yang.

## Why data

The lecture's summary is that models have become dramatically better at agent tasks in two years, "nearly entirely thanks to the massive influx of creating 'agentic' data at scale" (slide 3). In 2023, on SWE-bench, models could barely write bash commands; now they do very hard tasks on Terminal-Bench. Better scaffolds helped, but John Yang gives most of the credit to the models underneath (≈2:25).

![Slide 5 — Motivation: optimizing the LM itself](../raw/images/10-data-for-agents/slide-5.jpg)

*Lecture 10, slide 5: Before, the model was fixed and its surroundings were tuned (left). Now data changes the weights (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Three signs that data matters most (slides 6–7, ≈4:00–5:33):

- **A thought experiment.** Take a model from three years ago and train it on today's data, or take today's best architecture and train it on data from three years ago. John Yang thinks most people agree that the data makes the bigger difference, and that architecture has improved in smaller steps (≈4:45).
- **Labs publish weights, not data.** The Llama 3 report describes its architecture, but says little about its data. Kimi, MiniMax and DeepSeek do not release theirs either (≈5:33).
- **Labs pay a great deal for it.** Companies that sell data and environments have grown fast. One of them, Mechanize, builds elaborate environments and went to Google in a deal reported at more than \$1.5 billion (slide 7, ≈5:33–6:21).

![Slide 7 — Motivation: frontier LM companies pay for data](../raw/images/10-data-for-agents/slide-7.jpg)

*Lecture 10, slide 7: Left: quarterly payouts of the data marketplace Mercor (purple) against Airbnb and Uber at the same age. Right: news about companies that sell data and training environments. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Agent data is also more complex than the web text that data companies used to sell. It consists of trajectories and environments, not loose documents (≈6:21).

**Even with the same base model and the same budget, the choice of data matters.** In the OpenThoughts-Agent paper, models are trained on up to 100,000 trajectories from different sources (slide 10, ≈11:04–11:49). At 100,000, the paper's own mix brings Qwen3-32B to about 45% on the average of seven benchmarks, against about 41% for another large collection, Nemotron-Terminal-Corpus (read off the chart).

![Slide 10 — Motivation: post-training data makes a big difference](../raw/images/10-data-for-agents/slide-10.jpg)

*Lecture 10, slide 10: Accuracy against the number of training trajectories. Red is the paper's mix for the 32B model, blue another collection, purple SERA. In the right panel, the average over all benchmarks, red is highest. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## Two kinds of agent data

- A **trajectory** is a recording of an agent solving a task. The model is trained to imitate it, by supervised fine-tuning (SFT).
- An **environment** is a task, a place to work on it, and a way to check the result. The model practices in it, by reinforcement learning (RL).

Reading and doing are different. John Yang compares the internet to a chemistry textbook, and an environment to the lab in which you carry out the titration (≈9:30). From GitHub a model can learn what code looks like. It cannot run that code, see the output and try again (≈10:15).

[Trajectories and environments](trajectories-and-environments.md) explains both: what they look like, which parts of a trajectory the model learns from, where rewards come from, and how much data goes into each stage of training.

## Where agent data comes from

Slide 20 lists five strategies. John Yang warns against treating the list as complete, and suggests asking of each one what it costs, how realistic it is and how far it scales (≈24:59–26:32).

| Strategy | Examples in the lecture | Explained on |
| --- | --- | --- |
| People do the task and are recorded | Mind2Web, OpenCUA | [collecting trajectories](collecting-agent-trajectories.md#people-do-the-task) |
| Convert what is already online | SWE-rebench; AgentTrek, VideoAgentTrek | [building environments](building-training-environments.md#mining-github-swe-rebench); [collecting trajectories](collecting-agent-trajectories.md#convert-tutorials-and-videos) |
| A model writes the trajectories | Synatra, OS-Genesis, NNetNav | [collecting trajectories](collecting-agent-trajectories.md#synatra-skip-the-environment) |
| Build tasks and environments automatically | SWE-smith, R2E-Gym, AgentScaler | [building environments](building-training-environments.md#breaking-working-code-swe-smith) |
| Simulate the user or the environment | τ-bench, APIGen-MT, DreamGym | [building environments](building-training-environments.md#simulated-users) |

One pattern returns throughout (≈53:31–54:18). Start from a large source, such as the web, all of GitHub or YouTube. Filter it for what you need. Turn each item into a trajectory or an environment. Then check the quality and decide what to train on. Methods also spread: a strategy that works for one of web, code or computer use usually turns up in the others (≈58:56–59:49).

A second pattern is about cost. When some part of a task is hard to find on the web, stop searching for it and have a model make that part (≈1:10:46–1:11:32).

## What agent data teaches by accident

Every paper says that its data is good, so why not train on all of it (≈1:15:23)? Slide 59 gives three reasons for care:

- **Reward hacking:** the environment rewards a loophole, and the model learns the loophole.
- **Overfitting to the harness:** if all trajectories come from one scaffold, the model learns that scaffold's habits along with the skill.
- **Training trends:** both SFT and RL can go too far.

[What agent data teaches by accident](what-agent-data-teaches.md) covers all three, with examples from SWE-bench, Anthropic and OpenAI. John Yang was short of time here, so parts of that page rest on the slides alone, and it says where.

## Questions from the room

Questions about recording and checking trajectories are on [collecting trajectories](collecting-agent-trajectories.md#questions-from-the-room), and one about SWE-smith's motivation on [building environments](building-training-environments.md#why-fifty-thousand).

- *On slide 10, why is the purple line above the red one on SWE-bench?* It is SERA, a data set from the University of Washington that is built almost entirely around resolving GitHub issues, so it is well suited to that benchmark. Someone building a general model wants good results on many benchmarks. If repairing GitHub issues were your only goal, this would be a reason to weight your mix toward such data (≈11:49–13:23).
- *A question about harnesses and trajectories, mostly lost in the captions.* The answer: a harness is baked into every trajectory. A model trained only on Codex's traces cannot tell which habits belong to Codex and which are the skill. The usual remedy is to train on many harnesses (≈13:23–14:11). See [overfitting to the harness](what-agent-data-teaches.md#overfitting-to-the-harness).
- *An inaudible question before the section on sources.* The answer is about narrow training. If you fine-tune a good model only on coding traces, it gets very good at repairing GitHub issues and can lose other abilities. John Yang compares this to mode collapse in reinforcement learning, and to overfitting in classical machine learning (≈23:27–24:13).
- *Is this research hard to do in academia, since it needs so much data and compute?* John Yang calls that a fair reading. SFT has been somewhat easier, and RL takes a lot of compute. Recent academic work has leaned toward evaluations and harnesses, though some groups do manage RL (≈24:13–24:59).

## Takeaways

The last slide gives six (slide 75): agents need tasks, environments and trajectories, not only text; human demonstrations are realistic but costly; mined traces are cheap; synthesis scales cheaply; simulators give endless practice, but their errors are learned too; and data teaches by accident. John Yang's closing words make the same point: making a million data points does not finish the job. The environments must be good, and the amount of training right (≈1:23:50).
