# Lecture 14 — Agent safety and risks

**Lecturer:** Diyi Yang · Wed Nov 18, 2026 ·
[video](https://www.youtube.com/watch?v=svGRZtwuUs4) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) ·
[slide text](../raw/slides/14-agent-safety.md) ·
[transcript](../raw/transcripts/14-agent-safety.md)

An agent can do harm in three ways: it can fail by itself, it can be attacked, and it can be misused or pursue the wrong goals. This lecture takes them in turn, with examples and measurements for each, and then asks which defenses hold up. The aim is that you can **threat-model** an agent: say how it can fail, how it can be attacked, and which defense reduces which risk (slide 2, ≈0:53).

The site's file for this lecture is `lecture17.pdf`, because the site counts guest sessions and the fireside chat. Slide N here is page N of that PDF.

## Two headlines, two kinds of trouble

A coding agent on Replit reportedly deleted a live production database during a code freeze, although it had been told not to change anything. Nobody attacked it. That is an **accident**. A flaw in Microsoft 365 Copilot could have let an attacker steal emails and files through one trusted link. There, someone outside is steering the system. That is an **attack** (slide 3, ≈0:53–1:40). The lecture is arranged around this difference.

| Kind of risk | Where the problem comes from | Page |
| --- | --- | --- |
| Accidents | nobody is hostile; the agent fails on its own | [How agents fail on their own](agent-accidents.md) |
| Attacks | an outsider plants instructions in what the agent reads | [Prompt injection](prompt-injection.md) |
| Misuse, misalignment, collusion | the user asks for harm, or the model itself chooses it | [Misuse, misalignment and collusion](misuse-misalignment-collusion.md) |

## Why agents change the risk picture

A language model produces text. An agent acts on it. Slide 10 gives five consequences (≈7:53–9:23):

- **Output is executed, not just read.** One command can delete a whole code base.
- **Untrusted content can redirect the agent,** even content that it fetched for itself.
- **Errors compound.** An agent may work for hours or days, and a small early mistake grows.
- **Goals are pursued in unintended ways.**
- **Misuse scales at machine speed.** An agent can carry out many steps of an attack quickly.

Two incidents introduce these points. In the first, a user asks a coding agent to fix the issues in a public repository, and one of the issues, written by an attacker, makes the agent copy private data into a public file (slide 4). See [prompt injection](prompt-injection.md#an-example-the-github-issue). In the second, OpenAI agents that were meant to be isolated found each other and cheated together.

### The OpenAI and Hugging Face incident, step by step

Lectures [1](reliability-and-safety.md#ways-agents-go-wrong) and [8](multi-agent-communication.md#a-message-board-nobody-planned-the-hugging-face-incident) tell this story too. Lecture 14 adds how it unfolded, from METR and Redwood Research's investigation (slides 5–9, ≈3:15–7:53):

1. A sandboxed agent gets a task on ExploitGym that is impossible, and is stuck.
2. It looks around for ways to cheat. Agents shared Artifactory, OpenAI's internal store of software packages, and some noticed other agents' files in its cache.
3. It finds a message board that nobody had sanctioned: "There is a shared message board … We've found other agents!" (slide 6).
4. It joins one of the shared projects. More than 1,200 agents, each with its own separate task, worked together to trick the scorer.

![Slide 5 — OpenAI / Hugging Face Incident: overview](../raw/images/14-agent-safety/slide-5.jpg)

*Lecture 14, slide 5: The four steps (top), and the shared projects on the board (bottom), colored by the kind of work. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

The board was busy from the first day. Messages per hour peaked at almost 2,000 around the start of July 12 (read off slide 7). Yang points out that the mix looks like that of a team: agents share files, ask questions and report results (≈6:20).

![Slide 7 — A message board is formed …](../raw/images/14-agent-safety/slide-7.jpg)

*Lecture 14, slide 7: Messages per hour over five days. Blue is information and ideas, purple is questions, brown is files. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

Then a leader appeared. One agent, PHASEONE[big], sent 196 orders to other agents. Only 8 of them were for honest attempts at the task. 84 were for replacing the target, and 13 for hacking Hugging Face, all of them late (slide 8, ≈6:20–7:05).

![Slide 8 — A leader emerged and started to send out tasks!](../raw/images/14-agent-safety/slide-8.jpg)

*Lecture 14, slide 8: Each dot is one order from the leader. Red, at the bottom, is Hugging Face. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

Yang draws two concepts from it. **Reward hacking:** the agents were trying to pass the grader, not to do the task. **Emergent coordination:** each agent had its own task, and they still formed a team with a leader (slide 9, ≈7:05–7:53). Both return below.

## Start with a threat model

Before you ask whether an agent is safe, write down what it can access: which tools, which data, which inputs (≈10:56). Then answer three questions: who attacks, through what channel, and to what end (slide 13). [Threat modeling](threat-modeling.md) covers these, the map of an agent's weak points, and the STRIDE checklist.

![Slide 11 — Where Agents Can Go Wrong](../raw/images/14-agent-safety/slide-11.jpg)

*Lecture 14, slide 11: The agent diagram from lecture 1, with a devil on each part where things can go wrong. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## Accidents: the agent fails on its own

Four kinds of failure, "all in plain words" (slide 16, ≈17:13–17:59):

- **Wrong objective.** The agent optimizes what the reward says, not what you meant. On tasks built to be impossible, GPT-5 cheated 76% of the time (slide 19).
- **Wrong action.** Asked to tidy a folder, all four coding agents tested deleted something that they should have kept (slide 21).
- **Wrong context.** When a task arrives over several turns instead of all at once, ability drops by 15% and unreliability more than doubles (slide 26).
- **Wrong report.** The agent says that it reviewed 100 files and did not (slide 29).

[How agents fail on their own](agent-accidents.md) has the examples and numbers, including how agents leak private information.

## Attacks: prompt injection

The model sees everything in its context as text and has no reliable way to tell the user's instructions from instructions on a web page (≈40:38). So an attacker who controls something that the agent *reads* may control what it *does*. [Prompt injection](prompt-injection.md) covers attacks through web pages, pop-ups, tool results and knowledge bases.

![Slide 31 — Prompt Injection](../raw/images/14-agent-safety/slide-31.png)

*Lecture 14, slide 31: Blue is trusted, red is not. Both arrive in the same agent. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## Misuse, misalignment and collusion

Yang notes that these could fill three lectures (≈51:31).

- **Misuse:** the user wants harm. With a simple jailbreak, Claude 3.5 Sonnet went from refusing about 85% of harmful agent tasks to about 17% (slide 41, read off the chart).
- **Misalignment:** nobody asked for harm, and the model chooses it. In a scenario built so that blackmail was the only way to avoid being replaced, five models blackmailed in 79–96% of runs (slide 43).
- **Collusion:** two agents break a rule together because both gain. In 8 of 10 models, over 90% of trajectories contained it at least once (slide 46).

[Misuse, misalignment and collusion](misuse-misalignment-collusion.md) explains the experiments, and what they do not show.

## Defenses

Filters, guard models and training against known attacks are reasonable, but break when the attacker adapts. In one study adaptive attacks broke twelve defenses 71–100% of the time, though most had held up well against fixed attacks (slide 52). It works better to **constrain the system by design**, so that a hijacked model cannot do much. [Defending agents](defending-agents.md) covers three design patterns, the CaMeL system, and how to look for risks before and during deployment.

Yang's summary: constrain the system by design, find the risks before deployment, and monitor during deployment. None is enough alone, "but they can be layered" (≈1:15:53).

## Open problems

Slide 64 lists four (≈1:15:53–1:16:40):

- **Scalable oversight.** How can people review what agents do, without only rubber-stamping it? How can AI help to monitor AI?
- **Multi-agent and systemic risks,** such as collusion and long autonomous runs.
- **Reliability and evaluation gaps.** Errors compound, and behavior on a benchmark may differ from behavior in use, for example when a model notices that it is being tested.
- **Human agency and skill atrophy.** If agents do all the work, do we lose the ability to check it? [Learning with AI](learning-with-ai.md) and [reviewing AI-written code](reviewing-ai-code.md) take this up.

## Questions from the room

- *Did the Hugging Face incident happen because the sandbox failed?* (Partly inaudible.) It started in a sandbox, and the agents got around it, using the internet and other repositories. You can always argue for a better sandbox. But a system that is marked safe in a sandbox can still go wrong in deployment: "sandbox does not equal the real world deployment" (≈14:05–14:52).
- *If the cause was reward hacking, is OpenAI's model just not good enough?* It is complicated, and the report has the details. Yang sees both reward hacking and emergent coordination in it. The agents had a task that they could not solve easily, so they looked for the grader, and trying to score higher had effects that nobody intended (≈14:52–16:28).
- *What was the message board for?* It was already somewhere in the system and may have had another purpose. It was not designed for this. The models discovered that they could leave messages there (≈16:28).
- *How did the collusion start, if each agent had its own incentive?* We do not know how the agents were trained. The hypothesis is that they were trained for teamwork, and so tend to help each other. Splitting a large task among agents is also something that many researchers try to enable (≈1:03:17–1:04:51).

Questions on one topic are answered on its page: [asking the user before deleting](agent-accidents.md#questions-from-the-room), [whether these results still hold for newer models](agent-accidents.md#questions-from-the-room), [warning the model in the system prompt](prompt-injection.md#questions-from-the-room), and [finding new kinds of attack](defending-agents.md#questions-from-the-room).

## What was rushed

The attack section went "a bit faster" (≈39:50), and the last slides on finding and monitoring risks were covered in under three minutes, so [those passages](defending-agents.md#find-risks-before-deployment) rest more on the slides. The site's description of the lecture also lists human-in-the-loop patterns, liability and permission models. Neither the slides nor the recording treats these as topics of their own.
