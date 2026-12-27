# Proactive agents: what they are, and what they cost

**Covered in:** [lecture 16](16-proactive-agents.md), 0:05–13:26 and 53:13–1:01:06. Slide numbers are lecture 16's. How such an agent runs is on [always-on agents](always-on-agents.md), how it learns about you on [learning the user](user-models.md), and how it decides to speak up on [when to interrupt](when-to-interrupt.md).

## Reactive against proactive

| Reactive | Proactive |
| --- | --- |
| waits for an explicit instruction | anticipates what you need, and acts before you ask |
| you must specify everything | fills in goals, context and preferences that you did not state |
| limited model of you | a model of you that evolves |

(Slide 6, ≈2:27–3:13.) The products on slide 4 differ in how proactive they are. Yang suggests asking of each one what it can notice and what it can do on its own (≈0:54).

Proactive does not mean that it acts without you. In the example on slide 7, the agent notices an email asking for a meeting and offers to put it on the calendar. The person still decides (≈3:13–4:01).

## Why now

Slide 5 gives five reasons (≈1:42):

- Models understand user intent better.
- Long tasks have become possible.
- Running a model in the background is much cheaper than a few years ago.
- Through tools and [MCP](tool-interfaces-and-mcp.md), agents can reach email, calendar and files.
- [Memory](agent-memory.md) carries context from one session to the next.

## What it is good for

**Less to ask for.** Today the user has to know which questions to ask and which context to give. Yang calls that a big burden, and a proactive agent takes some of it away (≈4:01).

**Work while you are not watching.** ChatGPT Pulse, for example, prepares a briefing and asks what you would like to see tomorrow (slide 8, ≈4:48).

**More gets done.** In a study by Chen et al. (2025), three variants of a proactive assistant were compared with a baseline agent on four tasks. Each variant completed more sub-tasks than the baseline in every task (slide 8, ≈4:01–4:48). The size varies. In task 3 the best variant reached about 56% against about 30%, while in task 2 one variant was hardly better than the baseline, about 27% against about 25%. (Values are read off the chart.)

![Slide 8 — Benefits of Proactive Agents](../raw/images/16-proactive-agents/slide-8.jpg)

*Lecture 16, slide 8: Compare the grey bar, the baseline, with the three colored ones in each task. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

## Old ideas that came back

**1970s: a model of the user.** The Good Regulator theorem says that any system that regulates another must contain a model of it. Researchers carried the idea over to software that helps people. If I explain something to you, what you already know should change how I do it (slide 9, ≈4:48–5:36).

**1980s: a model of how people work.** GOMS describes the methods by which a person reaches a goal, such as saving a document through a menu or with a keyboard shortcut. The Keystroke-Level Model predicts how long each sequence takes an experienced user (slide 10, ≈5:36–6:21).

![Slide 10 — 1980s: GOMS and KLM](../raw/images/16-proactive-agents/slide-10.jpg)

*Lecture 16, slide 10: One goal, two methods, each a sequence of small operations (left). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**1990s: an agent that watches.** Interface agents learned by observing a person use a calendar. Once confident enough, the agent suggested an answer to a meeting invitation, or gave it by itself (slide 11, ≈6:21–7:10). Yang finds this closely related to today's agents that record the screen.

![Slide 11 — 1990s: Interface Agents](../raw/images/16-proactive-agents/slide-11.jpg)

*Lecture 16, slide 11: A calendar agent from the early 1990s. On the right it predicts that the user will accept, and shows its confidence. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

**1999: mixed initiative.** Eric Horvitz worked out when a system should act on its own, given that it is unsure what the user wants. That rule is still in use, and is explained under [when to interrupt](when-to-interrupt.md#the-idea-from-1999). Slide 13 lists twelve design principles from this work:

1. Value-added automation
2. Uncertainty about user goals
3. The user's attention and timing
4. Costs, benefits and uncertainty decide the ideal action
5. Dialog to resolve key uncertainties
6. Direct invocation and termination
7. Minimize the cost of poor guesses
8. Scope precision to uncertainty
9. Refine results together
10. Socially appropriate behavior
11. Memory of recent interactions
12. Learn by observing

Yang points out how many of them are about uncertainty, and that the last few are about learning and social behavior (≈7:58–8:44). [Recommender systems](16-proactive-agents.md#questions-from-the-room) for films, music or friends also belong here, if you take a broad view of what an agent is (≈9:32).

## The parts of a proactive agent

The usual [diagram of an agent](agent-architecture.md#the-component-diagram) has a model, memory, tools, actions, planning and an environment. Slide 16 adds three parts (≈11:03–12:37):

- **Trigger:** an event or a schedule that wakes the agent.
- **Interrupt gate:** a separate decision on whether and when to show the user something.
- **Feedback:** what you accept or reject updates the memory for next time.

![Slide 16 — Key Components of Proactive Agents](../raw/images/16-proactive-agents/slide-16.png)

*Lecture 16, slide 16: The three orange rows are what a proactive agent adds. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

The familiar parts change too. The environment is observed all the time, the memory holds a model of the user across sessions, and actions are often started by the agent itself: suggestions, notifications, a daily brief. Yang calls the picture "a very simple conceptual visualization" (≈12:37).

## Privacy

The paradox is that the more an agent knows about you, the more useful it is, and the more of your life is exposed (≈54:02).

A framework that helps is **privacy as contextual integrity**, from Helen Nissenbaum. Whether information may flow depends on the context: something may be fine for your parents to know but not for your classmates (slide 52, ≈54:02–55:34). The [General User Model](user-models.md#how-it-works) uses this test on what it sees. A recipe on the screen may be used. A bank statement or a login page is flagged as a violation (slide 52).

![Slide 52 — Privacy vs. Proactive Agent](../raw/images/16-proactive-agents/slide-52.jpg)

*Lecture 16, slide 52: The audit step (right) stands between observing and writing anything down. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Slides 53–54 pair six issues with mitigations (≈55:34–57:53):

| Issue | What it means | Mitigation |
| --- | --- | --- |
| Contextual privacy | information should flow only where it fits | contextual integrity check |
| Always-on observation | screen, messages, calendar, location | capture little, and keep it on the device |
| Bystander data | your friends and colleagues are recorded too, and did not agree | remove third parties' data |
| Sensitive inference | the agent works out things about your health or money | let the user opt in to sensitive topics, or out |
| Unprompted disclosure | a wrong action, or the wrong audience | confirm before sharing |
| Prompt injection | [instructions hidden in what it reads](prompt-injection.md) | isolate untrusted content |

An example from a few days before the lecture was much debated online. Muse, a personal agent, sent someone an unasked message about a recent death in the family, on the evening before a holiday. It is "definitely not a great suggestion", says Yang, who also counts it as a case of the wrong audience or recipient (slide 53, ≈54:48–56:22).

Yang's conclusion is not that such agents are unusable. For each issue, ask what the mitigations are and where to draw the boundary (≈57:53). Lecture 14 has more on [leaks](agent-accidents.md#leaking-what-others-said-in-private) and [defenses](defending-agents.md), and [running the observer locally](always-on-agents.md#running-it-on-your-own-machine) is the mitigation that lecture 16 works out.
