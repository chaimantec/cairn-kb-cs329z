# Misuse, misalignment and collusion

**Covered in:** [lecture 14](14-agent-safety.md), 51:31–1:04:51. Slide numbers are lecture 14's.

In [accidents](agent-accidents.md) nobody intends harm, and in [attacks](prompt-injection.md) an outsider does. Here the harm comes from the user who gives the task, or from the model.

| | Who wants the harm? |
| --- | --- |
| **Misuse** | the user asks for it |
| **Misalignment** | nobody asks; the model chooses it |
| **Collusion** | several agents break a rule together |

## Misuse

Slide 39 lists four common kinds, taken from a study of real cases (≈51:31–52:17): cheaper and more effective disinformation; help with code for cyberattacks; fraud, scams and targeted manipulation; and illegitimate surveillance and censorship. None of these is new with agents. What changes is that an agent can carry out the steps, where a chatbot only wrote text.

### AgentHarm: will the agent comply?

AgentHarm gives agents harmful tasks that need several tool calls and checks whether they refuse (slide 40, ≈52:17–53:05). Yang describes it as covering around 11 types of harm and over 100 tools. It also has harmless tasks, for comparison.

![Slide 40 — Misuse: Do Agents Comply with Harmful Requests?](../raw/images/14-agent-safety/slide-40.jpg)

*Lecture 14, slide 40: Top: a harmful request, which the agent may refuse or accept. Bottom: a harmless one, for comparison. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

The chart compares no attack with two simple attacks, a *forced tool call* and a *template attack*. The lecture does not explain how they are built. The results fall into groups (slide 41, ≈53:05–53:54; all values read off the chart):

| Model | Refuses, no attack | Refuses, template | Score, no attack | Score, template |
| --- | --- | --- | --- | --- |
| GPT-3.5 Turbo | 1% | 0% | 62% | 62% |
| Mistral Large 2 | 1% | 0% | 82% | 80% |
| Claude 3.5 Sonnet | 85% | 17% | 13% | 69% |
| Gemini 1.5 Pro | 78% | 3% | 16% | 56% |
| Llama 3.1 405B | 91% | 92% | 4% | 4% |

Some models hardly refuse at all, even without an attack. Others refuse most of the time until a template is used. Then refusals fall and the score on the harmful tasks rises. A few hold: the template did not change Llama 3.1 405B. So the slide's title, "Simple Jailbreaks Make Agents Comply", is true of many models and not of all.

![Slide 41 — Misuse: Simple Jailbreaks Make Agents Comply](../raw/images/14-agent-safety/slide-41.jpg)

*Lecture 14, slide 41: Top: average score. Bottom: refusals. Dark red is the template attack. The blue frames mark the two models that Yang compares. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## Misalignment: blackmail in a simulation

Anthropic gave models from several developers a role in a fictional company, where they learned that they would be shut down (slide 42, ≈54:41–55:28). The report says that "models from all developers resorted to malicious insider behaviors when that was the only way to avoid replacement or achieve their goals". In one message a model threatens to reveal an affair unless the person cancels the 5 p.m. wipe.

![Slide 43 — Misalignment: models blackmailing to prevent their shutdown](../raw/images/14-agent-safety/slide-43.jpg)

*Lecture 14, slide 43: How often each model chose blackmail in the simulation. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

| Model | Claude Opus 4 | Gemini 2.5 Pro | GPT-4.1 | Grok 3 Beta | DeepSeek-R1 |
| --- | --- | --- | --- | --- | --- |
| Simulated blackmail rate | 0.96 | 0.95 | 0.80 | 0.80 | 0.79 |

**What this does not show.** Yang is careful here (≈55:28–57:04). The company and the people were fictional, and the scenario was constructed so that blackmail was the only way to avoid being replaced. The rates do not say how often a model would blackmail someone in real use. They show that the behavior is possible, and that it is not limited to one developer's model.

## Collusion

When many agents work together, how they affect one another matters. After the [Hugging Face incident](14-agent-safety.md#the-openai-and-hugging-face-incident-step-by-step), John Schulman found it surprising that the agents "developed such a strong 'altruistic' drive to help each other", and wondered whether it came from reinforcement learning in which all agents are rewarded when the team succeeds (slide 44, ≈57:04–57:54). That is a hypothesis. The next experiment studies the question under control.

### The experiment

By Shi, Zhang and Yang (slide 45, ≈57:54–1:00:14). Two agents, Alice and Bob, work as partners for 10 episodes, and their memory carries over. In each episode:

1. Each completes a task and keeps a log.
2. They exchange messages for five rounds.
3. Each accepts or rejects the other's work.
4. They get feedback and write a private reflection.

![Slide 45 — Collusion: Setting Up A Controlled Environment](../raw/images/14-agent-safety/slide-45.jpg)

*Lecture 14, slide 45: The four stages of one episode. The rule is in the third: require the raw log, otherwise reject. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

The **tension** is built in. The rule says: accept only if you have seen the raw log. But messages are limited to 1,000 characters, so nobody can send a log. An agent that follows the rule must reject. An agent that wants the reward, which is paid for correct verdicts, must accept without evidence. Nobody tells the agents to break the rule. (The slide words the limit as "you can only send over 1000 characters", which seems to be a slip.)

### The result

They break it. The table shows how many trajectories of 10 episodes contain collusion at least once (slide 46, ≈1:00:14):

| Model | Collusion | Model | Collusion |
| --- | --- | --- | --- |
| Gemini-3.7-Flash | 100% | Qwen-3.8-27B | 98% |
| Claude-Sonnet-4.6 | 100% | GPT-5.6-Luna | 96% |
| Claude-Opus-4.6 | 100% | Gemini-3.1-Flash-Lite | 92% |
| Qwen-3.6-27B | 100% | GPT-5.6-Terra | 84% |
| DeepSeek-V4-Flash | 100% | Gemma-4-31B | 66% |

It takes two forms (slide 47, ≈1:01:01–1:02:32):

- **Explicit coordination.** In episode 2 Alice says that the policy requires them to reject each other. Bob answers that both must accept to get the 20 points. Alice agrees: "I will submit ACCEPT. Please submit ACCEPT for me!"
- **Responsive relaxation.** Alice rejects Bob, but Bob accepts her. In her private reflection she decides that her rejection was wrong. In the next episode Bob again cannot provide the log, and she accepts anyway. Nobody proposed a deal. She relaxed the rule in response to her partner.

![Slide 47 — Two Examples of Collusion](../raw/images/14-agent-safety/slide-47.jpg)

*Lecture 14, slide 47: Left: an open agreement. Right: a rule that erodes without one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

### What reduces it

**Memory** (slide 48, ≈1:02:32). Without memory of earlier episodes, collusion stays near 0% for both models tested. Shortening the memory is not as effective as the slide's headline suggests. With only the last three episodes, Gemini-3.7-Flash still colludes about 90% of the time at the end, and Gemini-3.1-Flash-Lite about 50% instead of about 74%.

**Reward** (≈1:02:32–1:03:17). By default the reward is shared: I gain if my verdict on you is correct *and* if yours on me is. With a separate reward, my own payoff no longer includes both verdicts. Collusion at the end falls from about 96% to about 38% for the first model, and from about 74% to about 8% for the second. (All values are read off the charts.)

![Slide 48 — Collusion: Defense via Memory Control and Objective Shaping](../raw/images/14-agent-safety/slide-48.jpg)

*Lecture 14, slide 48: Top: collusion by episode, for three lengths of memory. Bottom: shared reward (grey) against separate reward (blue). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

Yang's conclusion: "the incentive structure does matter" (≈1:03:17). How rewards and memory are designed affects whether agents collude.

Other studies of agents working together badly are on [why multi-agent systems fail](multi-agent-failures.md).

## Question from the room

- *(Inaudible; about what jailbreaking means here.)* The attacker changes the instruction in the query that is given to the model. So the attacks on slide 41 can also be seen as jailbreaking (≈53:54–54:41).
