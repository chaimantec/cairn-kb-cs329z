# Agent benchmarks: from text games to desktops

**Covered in:** [lecture 12](12-evaluation-and-benchmark-design.md), 39:06–45:23 and 51:35–1:10:13. Slide numbers are that lecture's. How to design a benchmark is on [benchmark design](benchmark-design.md); benchmarks without actions are on [benchmarks for language models](language-model-benchmarks.md); and [benchmarks for coding](coding-benchmarks.md) (lecture 15) follows that field from HumanEval to the newest.

The lecture tours twelve benchmarks, each described by its problem statement, its environment and its verification. The papers' introductions all promise something more comprehensive, more realistic and more challenging. John Yang's advice is to check how each one justifies those words (≈57:01–57:46).

## All twelve at a glance

| Benchmark | The agent has to | Where | Scored by |
| --- | --- | --- | --- |
| [TextWorld](#textworld-and-alfworld-text-games) (2018) | finish quests in text adventures | generated text game | game score |
| [ALFWorld](#textworld-and-alfworld-text-games) (2020) | do household tasks | text game that mirrors a 3D simulator | not stated on the slide |
| [WebShop](#webshop-a-simplified-store) (2022) | buy the product a user describes | simulated store | match of the product's attributes |
| [SWE-bench](#swe-bench-github-issues) (2023) | resolve GitHub issues | Docker container with a repository | the repository's unit tests |
| [WebArena](#webarena-copies-of-real-sites) (2023) | do everyday web tasks | self-hosted copies of real sites | the outcome |
| [τ-bench](#τ-bench-a-user-and-a-database) (2024) | serve a customer within a policy | database tools and a simulated user | the final state of the database |
| [OSWorld](#osworld-the-whole-computer) (2024) | do desktop tasks across applications | full operating system in a virtual machine | the final state of the system |
| [CodeClash](#codeclash-code-bases-that-compete) (2025) | improve a code base to beat an opponent | code arenas | wins and losses, turned into Elo |
| [BrowseComp](#browsecomp-obscure-facts) (2025) | find obscure facts | web browsing | match with the answer |
| [Vending-Bench](#vending-bench-and-airs-bench) (2025) | run a vending-machine business | simulation over many days | net worth |
| [Terminal-Bench](#terminal-bench-beyond-github) (2026) | do 89 hard tasks from real workflows | terminal in Docker | tests |
| [AIRS-bench](#vending-bench-and-airs-bench) (2026) | do 20 machine learning research tasks | from idea to experiments, no starting code | score relative to the human state of the art |

(Slides 34–36 and 39–50. Years are those of the citations on the slides.)

Two trends run through the list. Early benchmarks simplified the world so that weak models could take part, and there is "less and less of this handicapping and babysitting" as models improve (≈56:14). And benchmarks move from simulated places towards real ones:

![Slide 35 — Task Formulation: the environment](../raw/images/12-evaluation-and-benchmark-design/slide-35.jpg)

*Lecture 12, slide 35: Environments from abstract (left) to real (right), with what the agent is given at the start. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

## TextWorld and ALFWorld: text games

Many early attempts at evaluating language models as agents came from text games, which are played entirely by typing. They were popular because the model did not need to understand images (≈51:35–52:23).

**TextWorld** (Côté et al., 2018) generates such games. The model reads "You're in a kitchen. There's a closed fridge and a counter", and types `open fridge` (slide 39). Even a small game is agentic, because it takes at least a minimal sequence of actions to finish (≈53:10).

**ALFWorld** (Shridhar et al., 2020) pairs text games with a 3D household simulator, for tasks such as "put a clean mug in the coffee machine" (slide 40). It was made for embodied agents and not for language models. The original system joined a vision model to a text model, and the [ReAct](reasoning-in-agents.md) paper later used it (≈53:57–54:42).

![Slide 40 — ALFWorld](../raw/images/12-evaluation-and-benchmark-design/slide-40.jpg)

*Lecture 12, slide 40: Left: the same kitchen as text and as a 3D scene. Bottom right: a pepper-shaker task that fails when the model only acts, and succeeds when it also reasons (ReAct). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

## WebShop: a simplified store

WebShop (Yao et al., 2022) is by the author of ReAct. Before it there was World of Bits, whose sites were toys: effectively a single page with buttons to click in the right order (≈54:42–55:29). WebShop gives an instruction such as "i want a gluten-free snack pack, price lower than 30.00 dollars" (slide 34), and the agent searches and buys in a store modeled on Amazon.

The real Amazon was out of reach, since the HTML of its pages would only confuse the models of the time. So the authors built a copy with the extra tags stripped away, and the models they evaluated worked on plain text, not on screenshots (≈55:29–56:14).

![Slide 41 — WebShop](../raw/images/12-evaluation-and-benchmark-design/slide-41.jpg)

*Lecture 12, slide 41: Right: a purchase as a person sees it (A) and as the simplified text the model gets (B). Bottom left: scores of a rule, two trained models and human experts. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

In the paper's table the best trained model scores 62.4 overall and human experts 82.1 (slide 41). Aloud, John Yang says that a purchase meeting the constraints "gets a score of 1" (≈39:55). Slide 36 lists WebShop under partial credit: a product that matches only some attributes gets part of the points.

## SWE-bench: GitHub issues

SWE-bench (Jimenez et al., 2023) gives the model a real GitHub issue and the code base. The tests of the fix that was actually merged decide whether the model's patch works (slide 42). The issue says what is wrong, not what to change or where (≈39:55).

![Slide 42 — SWE-bench](../raw/images/12-evaluation-and-benchmark-design/slide-42.jpg)

*Lecture 12, slide 42: The issue and the code go in, a patch comes out. Tests that failed before must now pass, and tests that passed must still pass. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

**It did not start as an agent benchmark.** In the original paper, a retriever (BM25) picked files that matched the issue, and the model edited them: a fixed [workflow](workflows-vs-agents.md). Soon after, SWE-agent, Devin and OpenHands put the model in a terminal and let it decide what to do, and the same tasks became an agent benchmark (≈36:48–38:20). [SWE-agent](swe-agent.md) has its own page.

**It was slow to catch on.** For the first four or five months few people used it, because running the tests of 500 instances was so inconvenient (≈1:16:27). That is the lecture's main example of why a benchmark must be [easy to run](benchmark-design.md#easy-to-run).

Other lectures cover its [broken tasks](selecting-training-tasks.md#broken-tasks-swe-bench-verified), [how models memorized it](what-agent-data-teaches.md#remembering-the-answers) and [training tasks made in the same way](building-training-environments.md). **SWE-fficiency** keeps the format and changes the question: make this code run faster, scored by how close the speedup comes to a human expert's (≈43:02–44:38).

## WebArena: copies of real sites

WebArena (Zhou et al., 2023) went from one store to many sites: shopping, a forum, GitLab, maps and Wikipedia, each running as a self-hosted copy. An example task is to plan the shortest tour of Pittsburgh's art museums from Schenley Park and write it into a GitLab repository, which takes three sites (slide 43).

![Slide 43 — WebArena](../raw/images/12-evaluation-and-benchmark-design/slide-43.jpg)

*Lecture 12, slide 43: Top left: one task that runs across Wikipedia, a map and GitLab. Right: the actions available to the agent. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

John Yang sees its contribution in working out what it takes to build web environments. A store needs databases of products, with the right item and distractors. A map is hard to express as text for a model such as GPT-3.5 (≈57:46–58:34). It also gives sites simulated user profiles, with their own roles and histories. But no user talks to the agent during a task. That is convenient for whoever runs the benchmark, and perhaps less realistic, since people do step in when an agent works for them (≈58:34–59:21).

## τ-bench: a user and a database

τ-bench (Yao et al., 2024), from the company Sierra, adds the user. The agent handles customer service, such as changing a flight, under a written policy, while a language model plays the customer (slide 44, ≈1:00:07).

What is new is the grading. The checker does not look at an answer or at the page where the agent ended up. It compares the final state of the database with the expected one (≈1:00:55–1:01:40).

John Yang sums up the web benchmarks in one line of development. The tasks remain text and look much alike. From WebShop to WebArena the environments become more diverse; from there to τ-bench a user is added, and with the user comes a different way to verify (≈1:01:40). Lecture 4 gives its [results and the pass^k metric](evaluating-tool-use.md#τ-bench-a-tool-an-agent-and-a-user).

![Slide 44 — Tau-bench](../raw/images/12-evaluation-and-benchmark-design/slide-44.jpg)

*Lecture 12, slide 44: (b) shows one conversation, with the agent reading and then writing the database. Right: a database entry, two tools, the policy, and the simulated user's instructions. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

## Terminal-Bench: beyond GitHub

SWE-bench came first, and Terminal-Bench's authors generalized it: keep the terminal, drop the tie to repositories and issues. Its tests can check any state or action, not just whether code runs (≈1:02:27–1:03:13). Slide 45 describes 89 hard tasks (Merrill et al., 2026), each with its own container and tests.

The two also led to different ways of making tasks (≈1:03:59–1:04:44). SWE-bench tasks can be collected from GitHub in large numbers. Terminal-Bench tasks are written by hand, so the first training tasks in its style were written by paid experts. That is expensive, and limited by how many people you have. It pushed researchers to look for [ways to scale](building-training-environments.md), such as starting from existing Docker images.

The guest lecture covers its origin, design and scores: see [Terminal-Bench and Harbor](terminal-bench-and-harbor.md).

## OSWorld: the whole computer

OSWorld (Xie et al., 2024) argues that using a computer includes both coding and browsing, so the agent should get a whole desktop (≈1:04:44–1:05:30). It works from screenshots in a virtual machine, and scripts check the final state of the system (slide 46).

![Slide 46 — OSWorld](../raw/images/12-evaluation-and-benchmark-design/slide-46.jpg)

*Lecture 12, slide 46: Left: three tasks, each with its own checking script. Bottom right: the agent sees the screen and sends mouse and keyboard actions. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

There is a lesson here for benchmark authors: **the tasks must need the environment**. A SWE-bench task would run in OSWorld, but the agent would open a terminal and never touch the rest. So OSWorld's tasks are written by people to cross applications. John Yang's example is to push results to GitHub from the terminal, check in the browser that the repository exists, and share it with another account (≈1:05:30–1:06:16).

## CodeClash: code bases that compete

CodeClash (Yang et al., 2025) is John Yang's own work, introduced as "self-promotion". The question behind it is whether a benchmark can be built that is not so easy to saturate (≈1:06:16–1:07:04).

Two models each maintain a code base, for example a poker bot. The code bases compete, both models read the logs, edit their code, and compete again, for 15 rounds (slide 47). There are no unit tests to satisfy. In round 1 you may see that the opponent plays loosely, and in round 2 change your bot to take advantage of it (≈1:07:50–1:08:35).

![Slide 47 — CodeClash](../raw/images/12-evaluation-and-benchmark-design/slide-47.jpg)

*Lecture 12, slide 47: Left: edit, compete, read the logs, repeat. Top right: Elo ratings in six arenas. The best model overall (Claude Sonnet 4.5) is not the best in every arena. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

John Yang also names its weakness: the arenas are all programming games. "Why do I care that my model can code up a better BattleSnake than this other model?" (≈1:14:07). In the terms of the lecture, it is hard to saturate but not very [natural](benchmark-design.md#natural).

## BrowseComp: obscure facts

BrowseComp (Wei et al., 2025) asks questions whose answers are hard to find and easy to check. One on slide 48 asks for a soccer match from the early 1990s with a Brazilian referee and four yellow cards, plus several more conditions. The answer is Ireland v Romania. A question may need many web pages to answer.

This suits [multi-agent systems](multi-agent-orchestration.md), which John Yang links to tasks that take hours, tens of thousands of steps and millions of tokens (≈1:08:35–1:09:24).

## Vending-Bench and AIRS-bench

These two were only mentioned for lack of time (≈1:09:24–1:10:13), so the details come from the slides.

**Vending-Bench** (Backlund et al., 2025) has the agent run a simulated vending-machine business: stock, prices and suppliers, over many days. The score is the final net worth. Claude 3.5 Sonnet has the best average, \$2,217.93 against \$844.05 for the human, but its worst run ended with \$476.00 (slide 49).

**AIRS-bench** (Lupidi et al., 2026) gives the agent 20 machine learning research tasks taken from recent papers. Each names a problem, a dataset and a metric. The agent gets no starting code, and its score is compared with the best human result. The best average normalized score on slide 50 is 0.40. John Yang's comment on "AI that can do AI" is that in practice it asks whether AI can do what AI researchers do. Related benchmarks named aloud are PaperBench and MLE-bench (≈1:10:13); lecture 15 [describes them](coding-benchmarks.md#what-comes-after-swe-bench).

## Four ways to score

Slide 36 sorts the benchmarks by two questions (≈43:02–45:23). Is the score pass or fail, or graded? And is it measured against a fixed reference, or against other agents or people?

| | Static: a fixed reference | Relative: other agents or humans |
| --- | --- | --- |
| **Binary** | answer match (BrowseComp); unit tests (SWE-bench, Terminal-Bench); state checks (WebArena, OSWorld, τ-bench) | win or loss (CodeClash) |
| **Continuous** | partial credit (WebShop); points or value (TextWorld, Vending-Bench) | compared with a baseline (AIRS-bench) |

![Slide 36 — Task Formulation: verification](../raw/images/12-evaluation-and-benchmark-design/slide-36.jpg)

*Lecture 12, slide 36: Right: a pass-or-fail leaderboard (Terminal-Bench 4.0) above a graded one (SWE-fficiency, where the human expert counts as 1.000 and the best model shown gets 0.225). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf)*

Binary or continuous is a choice. If the expert made the code 50 times faster and the model 20 times, you can call that a failure, or give it 20/50 = 0.4 so that the score carries more information (≈43:48–44:38). Most benchmarks John Yang has seen are static, which keeps up the demand for new and harder ones. If it becomes very hard for people to invent tasks that models fail, competition may become the usual way to rate them; the lecture raises this as an open question (≈44:38–45:23).
