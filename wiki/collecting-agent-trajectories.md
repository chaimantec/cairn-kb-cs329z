# Collecting agent trajectories: people, tutorials, videos and exploration

**Covered in:** [lecture 10](10-data-for-agents.md), 24:59–37:18 and 41:09–1:04:29. Slide numbers are lecture 10's. What a trajectory is, and how a model learns from one, is on [trajectories and environments](trajectories-and-environments.md). Methods that produce environments are on [building environments](building-training-environments.md).

Most examples here are about web agents and **computer-use agents** (CUA), which work with mouse, keyboard and screen. The methods can be told apart by who supplies the **reasoning**, who supplies the **actions**, and whether anything is really executed:

| Method | Starts from | Actions come from | Executed? | Scale and cost |
| --- | --- | --- | --- | --- |
| Mind2Web | tasks on real websites | people | yes | 2,350 tasks |
| OpenCUA | tasks on people's own computers | people; reasoning added by a model | yes | 22.6K tasks |
| AgentTrek | written tutorials | a model that follows the tutorial | yes | \$0.55 per trajectory |
| VideoAgentTrek | screen recordings | a model that recognizes actions in video | already done in the video | 39K videos, 1.52M steps |
| Synatra | tutorials and web pages | a model that writes them | **no** | 100K, at \$0.031 each |
| OS-Genesis | an app, with no task | a model that explores; the task is written afterwards | yes | not stated on the slides |
| NNetNav | a website and a persona | a model that explores; the task is written afterwards | yes | not stated on the slides |

## People do the task

A person gets a task and a place to do it, perhaps through Amazon Mechanical Turk or a company such as Mercor. Software records each step, failed or noisy runs are dropped, and the rest becomes pairs of screen and action (slide 22, ≈26:32–27:18).

![Slide 22 — Human Demonstrations: the collection pipeline](../raw/images/10-data-for-agents/slide-22.png)

*Lecture 10, slide 22: Five steps from a written goal to a stored trajectory. The bottom line shows the result: a task followed by pairs of screen and action. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### Mind2Web: real websites

Before Mind2Web (Deng et al., 2023), most research on web agents used simplified toy sites, such as World of Bits and WebShop (≈28:04). Mind2Web moved to real ones, with 2,350 tasks on 137 websites in 31 domains. As John Yang tells it, a model of the GPT-3.5 period was good enough to *suggest* sensible tasks for a website but not to complete them, so people carried them out (≈28:50–29:37).

![Slide 24 — Human Demonstrations: Mind2Web domains](../raw/images/10-data-for-agents/slide-24.jpg)

*Lecture 10, slide 24: The domains of Mind2Web by share of tasks. Travel is the largest group. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Each click is stored as an element of the page plus an operation: type "auto repair" into the search box, click the Search button (slide 25, ≈29:37–30:22). The next page is the observation.

![Slide 25 — Human Demonstrations: a Mind2Web data instance](../raw/images/10-data-for-agents/slide-25.jpg)

*Lecture 10, slide 25: One task as a list of target elements and operations, with the pages they were recorded on. Red marks actions that lead to a new page. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Models fine-tuned on these trajectories improved on the web benchmarks of the time (≈31:08).

### OpenCUA: the whole desktop

OpenCUA (Wang et al.) records everything on the annotator's own computer: screen video, mouse and keyboard, on Windows, macOS and Ubuntu (slide 26, ≈33:25–34:13). Tasks can now cross applications, for instance have ChatGPT make an image, download it and put it into Figma.

![Slide 26 — Human Demonstrations: OpenCUA](../raw/images/10-data-for-agents/slide-26.jpg)

*Lecture 10, slide 26: Annotators' own computers feed one recording tool, which stores trajectories, video and metadata. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Raw recordings are far too fine-grained to learn from. People move the mouse and press single keys, and no one wants a model to generate that letter by letter. The recording has to be mapped to a small set of actions such as `click(x, y, button)`, `write(text)` and `hotkey(key1, key2)` (slide 27, ≈34:58–35:45). John Yang calls this one of the constant challenges in this work.

| | Mind2Web (slide 28) | OpenCUA |
| --- | --- | --- |
| Who records | crowdworkers in a recording tool | annotators on their own computers |
| Where | web only: 137 sites | desktop: 3 operating systems, more than 200 apps and sites |
| What is recorded | actions, and a snapshot of the page at each step | video, inputs, accessibility tree |
| Tasks | 2,350 | 22.6K |
| Reasoning | none | synthetic, added for each step |

In 2023, 2,350 trajectories was a lot. Post-training today uses far more (≈36:33). And people are expensive: they must be paid, they must understand the instructions, and their work must be checked (≈37:18).

## Convert tutorials and videos

The web is full of records of people doing things. The idea is to turn them into something a model can practice on or imitate, rather than just text to read (slide 30, ≈37:18–38:05). A model pretrained on a tutorial may have memorized it. That is not the same as having carried it out on a real website.

![Slide 30 — Mined from the web + world: converting online artifacts into trajectories](../raw/images/10-data-for-agents/slide-30.png)

*Lecture 10, slide 30: Three raw sources and the steps that convert them: extract the task, recover the actions, replay and verify. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

### AgentTrek: a model follows the tutorial

A wikiHow article is already close to a list of actions. What is missing is that nobody has played it out in an environment (≈41:55). AgentTrek (Xu et al., 2025) works in three parts (slide 33, ≈41:55–44:15):

1. Filter a snapshot of the web for tutorials, and tidy each into a task, its prerequisites and its steps.
2. Have a model carry out the steps in a real browser. A second model judges whether the run succeeded.
3. Train a model on the result.

![Slide 33 — Mined from the web + world: AgentTrek (pipeline)](../raw/images/10-data-for-agents/slide-33.jpg)

*Lecture 10, slide 33: Tutorials are filtered from the web (left), replayed in a real browser and judged (middle), and used for training (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

The tutorial supplies the reasoning, and the model fills in the actions (slide 35, ≈49:41). Human work is replaced by model calls, at \$0.55 per trajectory.

![Slide 35 — Mined from the web + world: AgentTrek (guided replay example)](../raw/images/10-data-for-agents/slide-35.jpg)

*Lecture 10, slide 35: A replayed tutorial on the Under Armour site. Each line pairs a thought (blue) with an action (black). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

With 10,398 trajectories, AgentTrek is about four times as large as the next data set in the paper's comparison, and it gives both a high-level goal and the low-level steps (slide 34, ≈44:15–45:01). John Yang also praises its website coverage. By the table, its 127 websites are fewer than WebLINX's 155 and MM-Mind2Web's 137.

### VideoAgentTrek: read the actions off the screen

YouTube has tutorials too. The difficulty is getting actions out of a video (≈50:26–51:12). VideoAgentTrek (Lu et al., 2025) trains an **inverse dynamics model**, which looks at frames and works out which click or keystroke happened between them. Applied to 39K videos, it gave 1.52 million steps (slide 36).

![Slide 36 — Mined from the web + world: VideoAgentTrek (overview)](../raw/images/10-data-for-agents/slide-36.jpg)

*Lecture 10, slide 36: Videos are collected and filtered (top), turned into steps with reasoning and actions (bottom), and used for training. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

Finding the videos is a pipeline of its own. It starts from keywords, follows related videos, and takes in whole channels when at least 80% of a sample is good (slide 37). In the lecture this part was only touched on (≈53:31).

## Synatra: skip the environment

Synatra (Ou et al., 2024) starts from tutorials as AgentTrek does, but never executes anything (slides 40 and 42, ≈56:38–58:56). A model reads the article and writes the whole trajectory, including what the page would have looked like. No browsers have to be run, so a sample costs \$0.031, which the slide puts at 3% of the human cost, and the authors made 100K of them.

![Slide 40 — Mined from the web + world: Synatra (from indirect knowledge to trajectory)](../raw/images/10-data-for-agents/slide-40.jpg)

*Lecture 10, slide 40: A tutorial on canceling a PayPal payment (left) becomes a task, a history of actions, an invented page and the next action (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

John Yang finds one result exciting. A model fine-tuned on these invented runs still performed well on benchmarks with *real* websites. That raises the question of whether the environment is needed at all (≈58:56). The bet is that models are now good enough to write plausible actions without having them checked (≈58:10).

| | Synatra (slide 42) | AgentTrek |
| --- | --- | --- |
| Source | wikiHow articles and random web pages | tutorials from the RedPajama web crawl |
| Steps | written offline, never executed | replayed live; a judge keeps the successes |
| Observations | invented page text, no screenshots | real screenshots and accessibility trees |
| Cost per sample | \$0.031 | \$0.55 |
| Model trained | CodeLlama-7B, text only | Qwen2-VL (vision) and Qwen2.5 (text) |

## Explore first, name the task afterwards

The methods so far start from an instruction. Suppose you have a website but no good tasks for it. Then let the model wander, look at what it did, and work out which task it would have been (slide 39, ≈55:04–56:38). Among 50 or 100 random steps, one stretch may amount to searching for evening flights from New York to San Francisco under \$300, and another to canceling a ticket.

![Slide 39 — Synthesized trajectories: instruction first and interaction first](../raw/images/10-data-for-agents/slide-39.png)

*Lecture 10, slide 39: Two routes to a trajectory: from an instruction to steps (top), or from free exploration to an instruction found in hindsight (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**OS-Genesis** (Sun et al., 2025) does this for apps (slide 43, ≈59:49–1:01:21). A model tries every button it can and the exploration is logged. Another model describes each step as a low-level instruction, and then finds a high-level instruction that the steps would fulfill. John Yang's image is starting at the end of the maze and working backwards.

![Slide 43 — Synthesized trajectories: OS-Genesis (explore, then write instructions)](../raw/images/10-data-for-agents/slide-43.jpg)

*Lecture 10, slide 43: Exploration is recorded as a graph of screens (top right). Single actions become low-level instructions, and these become a high-level task (bottom right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

A reward model then grades each run from 1 to 5. An incomplete run can still be worth keeping: the slide's example gets 3 out of 5 as "Task Incomplete, But Trajectory Valuable" (slide 44). The slide says that the method nearly doubles success on AndroidWorld.

![Slide 44 — Synthesized trajectories: OS-Genesis (grading runs with a reward model)](../raw/images/10-data-for-agents/slide-44.jpg)

*Lecture 10, slide 44: Two graded runs. The completed one gets 5 out of 5. The unfinished one still gets 3. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

**NNetNav** (Murty et al., 2024) does it for websites and adds a **persona** (slide 45, ≈1:02:08–1:04:29). Clicking the second, third and fifth post of a forum is a meaningless task. If the visitor is an investor who follows r/wallstreetbets and wants to know why a stock is crashing, the same clicks make sense. Another model labels the run in hindsight, and runs that cannot be labeled are pruned early.

![Slide 45 — Synthesized trajectories: NNetNav](../raw/images/10-data-for-agents/slide-45.jpg)

*Lecture 10, slide 45: The policy explores as an investor (panel 1). At several points a second model writes the instruction that the steps so far would satisfy, and the red cross marks a run that is pruned. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)*

## Questions from the room

- *What do you store: the page's HTML, screenshots, mouse movements?* All are good choices, and it is a trade-off. A snapshot of the whole machine is faithful, but takes gigabytes and is hard to move or replay. HTML alone is light, and early work like Mind2Web stayed on that side. You could even drop most of the page, if all you care about is the action. It depends on what the agent should learn to do (≈31:08–33:25).
- *Why not have a language model write more tutorials?* Today's models could do that quite well. When AgentTrek was written there was a larger gap between models and people, and a wikiHow article had the advantage of a human author. With invented tutorials you also have to ask whether they are realistic, and whether an environment for them exists (≈45:47–46:34).
- *How do you check trajectories at scale?* You do not want to train on runs that did the task wrong. For recordings of people, look at the final state: if the task was to buy a ticket, was it bought? For tutorials, John Yang thinks, but is not sure, that there is little filtering, since the tutorial counts as the truth (≈48:08–49:41). Slides 33 and 42 say that AgentTrek does judge its runs and keeps only the successes. For how code tasks are checked, see [SWE-rebench](building-training-environments.md#mining-github-swe-rebench).
- *A video shows only actions. Where does the reasoning come from?* Some papers use the captions. Otherwise, extract the actions and have a language model fill in the reasoning that would have led to each. This mirrors the tutorials, where the reasoning was given and the actions were missing (≈52:00–53:31).
