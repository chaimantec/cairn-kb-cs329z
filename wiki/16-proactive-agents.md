# Lecture 16 — Proactive agents

**Lecturer:** Diyi Yang · Wed Dec 2, 2026 ·
[video](https://www.youtube.com/watch?v=qGPH0rxoBwE) ·
[slides (PDF)](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf) ·
[slide text](../raw/slides/16-proactive-agents.md) ·
[transcript](../raw/transcripts/16-proactive-agents.md)

A proactive agent starts helping before you ask. To do that it has to watch what you do, learn who you are, guess what you will do next, and decide whether this is a moment to speak up. This last lecture of the course takes those steps in turn, and ends with what they cost in privacy. Its aim is that you can explain how a proactive agent uses context to decide when to help, and evaluate that decision (slide 3, ≈0:05).

The site's file for this lecture is `lecture19.pdf`, because the site counts guest sessions and the fireside chat. Slide N here is page N of that PDF.

## Reactive and proactive

A **reactive** agent waits for an instruction, and you must supply the command and the context. A **proactive** agent anticipates what you need and fills in goals and preferences that you never stated. The key difference, Yang says, is whether it has a good model of you and knows when to chime in (slide 6, ≈2:27–3:13).

![Slide 7 — Comparison between reactive and proactive agents](../raw/images/16-proactive-agents/slide-7.jpg)

*Lecture 16, slide 7: The same email. On the left the user asks for help; on the right the agent offers it, and the user still decides. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Slide 4 lists eight such products from 2026, from OpenClaw in January to Claude Duet in October. [Proactive agents](proactive-agents.md) explains why they appear now, what they are good for, and where the ideas come from: many of today's questions were asked in the 1990s.

## Four steps: perceive, model, predict, act

Yang arranges the lecture around four steps (slide 15, ≈9:32–11:03). It may not be the best framework, Yang says, but it is "a very clean one".

| Step | What the agent does | Page |
| --- | --- | --- |
| Perceive | observes the user: interactions, everyday computer use | [Always-on agents](always-on-agents.md) |
| Model | infers preferences, knowledge, goals, habits | [Learning the user](user-models.md) |
| Predict | anticipates what the user will do and need next | [Learning the user](user-models.md#next-action-prediction) |
| Act | decides whether, when and how to help | [When to interrupt](when-to-interrupt.md) |

The third step is optional. An agent can perceive, model and act without an explicit prediction (≈11:03, ≈29:43).

## Perceive: the always-on loop

An always-on agent is asleep most of the time. An event or a timer wakes it, it works briefly, writes down what the next run needs to know, and goes back to sleep (slides 19–20, ≈15:48–17:19). OpenClaw and Anthropic's design both work this way. Yang gives special attention to two parts, permissions and the outbox, because they settle what the agent may do when nobody is watching and how its work gets back to you (≈15:48–16:33).

![Slide 20 — How these Components Fit Together](../raw/images/16-proactive-agents/slide-20.jpg)

*Lecture 16, slide 20: Follow the orange arrows: the inbox starts a run, the run sends something or nothing, and your answer comes back as the next event. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

## Model: learning the user

The General User Model (GUM) wakes on something else: whatever you do on your screen. It turns screenshots into statements about you, each with a confidence, such as "Procrastinated on slides for the talk", 0.6 (slides 22 and 24, ≈18:06–20:22). In Yang's own example, a message asking for the slides of a talk triggers a suggestion. The agent does not offer to make the slides. It has drafted a message to Yang's student Omar, since students make many of these slides (≈20:22–21:10).

![Slide 24 — General User Model](../raw/images/16-proactive-agents/slide-24.jpg)

*Lecture 16, slide 24: From what is on the screen (top) to statements about the user (middle) to one suggestion (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

## Predict: the next action

Can a model predict what you will do in the next few minutes? LongNAP first recalls relevant past behavior of this user, then reasons about what comes next. Its training needs no human labels: wait, and you see what the user really did (slides 35–36, ≈35:12–36:45). It scores 0.37 where the best baseline scores 0.27, and some people turn out to be much easier to predict than others (slide 37, ≈36:45–37:30).

## Act: when to help, and how to judge it

"Timing is the hard part" (slide 57). The agent weighs the benefit of a useful suggestion against the cost of a useless one and of staying silent when it could have helped (slide 27, ≈22:42–24:16). Measurements show how hard this is. After training for the purpose, about half of what the best small models offered was still a false alarm (slide 43, ≈48:26). On *what* to suggest, the best model matched the user's intention 38.2% of the time (slide 45, ≈50:05).

The case study is **Coco**, a small always-on observer on your own machine that learns from your reactions and calls a stronger agent when it sees a reason to help (slides 46–50, ≈50:50–53:13).

![Slide 47 — Dual-Agent Architecture for Proactive Agent](../raw/images/16-proactive-agents/slide-47.jpg)

*Lecture 16, slide 47: The observer (green) decides when; the execution agent (blue) does the work; what you accept, ignore or change teaches the observer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

## Privacy

One participant told the researchers: "If I didn't know and trust you, I would never install this thing" (slide 52, ≈54:02). More context makes the agent more useful and exposes more of your life. Yang pairs six problems with mitigations, from checking whether an information flow fits its context to keeping the data on your own device. See [privacy of proactive agents](proactive-agents.md#privacy).

## Open questions

Slide 58 ends the course with these (≈1:00:20–1:01:06):

- When is the right time to interrupt?
- How do we know that the help was useful?
- What should the agent keep, forget, or never use?
- How does it act safely?
- Are always-on agents affordable, and for whom? The lecture did not go into memory, battery and hardware.
- Whose agent is it? One from a platform may have the platform's incentives, such as engagement or purchases.
- What about bystanders? The people in your chats, calendar and screen are observed too.

## Questions from the room

- *What happens when statements about the user are out of date, or conflict?* (Partly inaudible.) Yang calls this a core challenge, the same one as for [memory](memory-architectures.md) in general. So far the system only remembers about the last two or three weeks, keeps updating, and stores conflicting statements with their confidence and context (≈28:12–29:43). [More on this](user-models.md#people-change).
- *How was the data for the prediction study collected?* It is a sample of about 20 users from Screenomics, a Stanford project that tracked the screens of more than 1,000 people for over a month (≈39:01).
- *Isn't it unpleasant to have a model describe what you do?* (Partly unclear.) Yang agrees that describing everything in a way that annoys the user is not what anyone wants. The descriptions stay in the background, ideally in a model on your own machine. The agent's bottleneck today is that it does not know you well, so there is a trade-off between usefulness and privacy. Some participants also said that they learned something about themselves (≈39:49–41:23).
- *How does this relate to recommender systems?* Yang sees them as an earlier stage of user models. A recommender has one context, one model and one application, such as your viewing history. A proactive agent can combine many contexts (≈41:23–42:57).
- *Could better user models give better user simulators?* Yang thinks so: the simulator would be more like a digital twin, because you know how this person really works (≈42:57–43:44). Simulated users in training are under [building training environments](building-training-environments.md).

## Where slides and speech differ

- **Slide 8.** Yang speaks of the "green baseline" (≈4:48). In the chart the baseline is grey, and green is one of the proactive variants.
- **Slide 28.** The slide says that the calibration curve stays on the under-confident side. At a confidence of 0.9 it lies slightly below the diagonal.
- **Slide 37.** The headline says that LongNAP beats the baselines by 39.4%. From the rounded bars its lead over the best one is about 37%.
- **Screen data.** Yang speaks of several hundred users at first (≈33:39), and of more than 1,000 with about 20 sampled when asked (≈39:01).
- **Slide 55.** The text gives 2.8 seconds to the first token, the chart 0.94 for the same model and machine. Neither slide nor lecture explains the difference.
- **Passed over quickly:** running Coco on a local GPU (slides 55–56, about two minutes). That part of [always-on agents](always-on-agents.md#running-it-on-your-own-machine) rests more on the slides.
