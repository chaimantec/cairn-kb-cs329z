---
title: Lecture 16 — Proactive agents (slide deck)
lecture: 16
slides: 59
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture19.pdf
note: Slide N here is page N of the PDF. About half of the pages print a number, and it is always the page number. The site calls the file lecture19.pdf because it counts guest sessions and the fireside chat.
figure_audit: 48 slides (4, 5, 7-13, 15-20, 22-29, 31-38, 40-50, 52-56, 58) were checked by independent readers at 1800 px, with close-ups of nearly all the charts, tables and diagrams. Three were corrected in small ways (4, 11, 12). Values read off charts are approximate.
images: 32 slides have a rendered image, embedded under their heading. The other 27 are the title, dividers, plain text, tables and quoted text already transcribed exactly, two screenshots of web pages (23, 31), and product icons or illustrations (4, 58, 59).
---

# Lecture 16 — Proactive agents: slide-by-slide

Text and figures of every slide in [`lecture19.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf), transcribed from the deck. Slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Where a slide has no title, or shares one with others, a subject was added to the heading here.

**Printed slips and points to watch.** Slide 28 says that the calibration curve "stays in the under-confident region"; the point at 0.9 lies slightly below the diagonal. Slide 37 gives LongNAP's lead as 39.4%; the rounded bars give about 37% over the best baseline (0.37 against 0.27) and more over the others. Slide 45 lists all four models under "Closed-Source Models". Slide 55 gives a time to first token of 2.8 s in the text and 0.94 s in the chart for the same model and machine, and does not say how the two differ. The confidence values on slides 24–26 are examples and change from slide to slide.

**Companion pages:** [wiki page](../../wiki/16-proactive-agents.md) · [transcript](../transcripts/16-proactive-agents.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–3 | Title, announcements, overview |
| 4–8 | Why proactive agents now; reactive against proactive; benefits |
| 9–13 | History: user models, GOMS and KLM, interface agents, mixed-initiative systems |
| 14–20 | Perceive, model, predict, act; components; OpenClaw; Anthropic's always-on agent |
| 21–29 | The General User Model (GUM) and GUMBO: method, when to suggest, evaluation |
| 30–38 | Next action prediction: NAPsack and LongNAP |
| 39–45 | Evaluating proactivity: ProactiveBench; when and how to assist |
| 46–50 | Case study: Coco |
| 51–56 | Privacy issues and mitigations; running on a local GPU |
| 57–59 | Summary, open questions, end of the course |

---

## Slide 1 — Title: Proactive Agents

CS 329Z:Engineering AI Agents

**Proactive Agents**

Diyi Yang

The Stanford "S" logo with a tree is at the top right.

## Slide 2 — Announcements

**Final Presentation**

- 3:30-6:30pm, Dec 9th
- <=7 mins presentation & 3 mins QA

**“Leaving the Lab” by Braden Hancock**

- Today 2:35-2:50pm

## Slide 3 — Overview

- **Why proactive agents now** (10 min)
- **Perceive: the always-on loop (5 min)**
- **Model: learning the user** (15 min)
- **Predict: the next action** (10 min)
- **Act: when to help, and how to judge it** (20 min)
- **Privacy and open questions** (5 min)

**Learning objective:** Explain how a proactive agent uses context to decide when to help, and evaluate that decision.

## Slide 4 — Personal & Proactive Agent

**OpenClaw** (open source), Jan 2026
**Computer** (Perplexity), Feb 2026
**Gemini Spark** (Google), May 2026
**Siri AI** (Apple), Jun 2026
**Grok Bot** (xAI), Aug 2026
**Muse** (Meta), Sep 2026
**dots** (OpenAI), Sep 2026
**Claude Duet** (Anthropic), Oct 2026

**Figure:** Six product icons without text labels are scattered to the right of the list: a red round creature with antennae, two claws and two legs; an orange blob crossed by a black looping line, on an off-white tile; a dark and silver glossy sphere with a wavy band of light, on a white tile; a grey-blue ring; a white ball with two black slanted eyes on a black tile; and a blue script letter shaped like an "m". The slide does not say which icon belongs to which product.

## Slide 5 — Why Proactive Agents Now

- Models are getting better at understanding user intent
- Long-horizon tasks become possible
- Running a model in the background gets cheaper
- Agents can reach email, calendar, and files through tools & MCPs
- Memory carries context across sessions

## Slide 6 — Reactive vs. Proactive Agent

**Reactive Agent:**

- Wait for an explicit instruction
- The user must specify everything
- Limited model of you

**Proactive Agent:**

- Anticipate what you need; act before you ask
- Fill in unstated goals, contexts, preferences
- Evolving model of you

The bullets are red pushpin icons: tilted pushpins for the reactive list, upright round-headed pins for the proactive list.

## Slide 7 — Comparison btw Reactive vs. Proactive Agents

![Slide 7 — Comparison btw Reactive vs. Proactive Agents](../images/16-proactive-agents/slide-7.jpg)

(Lu et al., 2024)

**Figure:** A diagram with a top strip and two panels below it, separated by dashed lines. The top strip is labelled "**Environment Observation**" and shows a mail icon with a red badge "1" next to a blue box:

> From John
> I would like to request a meeting to discuss collaboration on October 9th at 3:00 PM at Starbucks.

In the left panel, a "**User**" says in a green bubble, "**Can you help me** to schedule a meeting with John on October 9th at 3:00 PM at Starbucks?" Below, a robot labelled "**Reactive Agent**" answers in a grey bubble, "Of course, I will update your calendar ." The panel's caption is "Solving tasks after receiving instruction".

In the right panel, a robot labelled "**Proactive Agent**" speaks first, in a grey bubble: "**Would you need my help** to schedule a meeting with John on October 9th at 3:00 PM at Starbucks ?" Below, the "**User**" replies in a green bubble, "Yes! Please schedule it!" The panel's caption is "Self-initiating to solve tasks before instructing".

## Slide 8 — Benefits of Proactive Agents

![Slide 8 — Benefits of Proactive Agents](../images/16-proactive-agents/slide-8.jpg)

Higher productivity ([chen et al., 2025](https://arxiv.org/abs/2410.04596))

Lower prompting burden

Asynchronous work chatgpt pulse ([Openai, 2025](https://x.com/OpenAI/status/1971259652684878019))

**Figure:** At the top right, a screenshot of a phone screen with the text:

> **That’s all for today.** 🍄
>
> Tomorrow I was thinking of covering unique travel ideas, a few parenting tips, and the latest sci-fi novels.
>
> What else would you like to see?

Below the text is a black button, "Curate for tomorrow".

**Figure:** Along the bottom, four bar charts titled "Task 1" to "Task 4". The vertical axis is "% Sub-tasks Completed", 0 to 100 (ticks every 20). Each chart has four bars with error bars, one per condition in the legend: Baseline (grey), Persistent Suggest (blue), Suggest (green) and Suggest+Preview (orange). Approximate values:

| Condition | Task 1 | Task 2 | Task 3 | Task 4 |
| --- | --- | --- | --- | --- |
| Baseline | about 66 | about 25 | about 30 | about 21 |
| Persistent Suggest | about 80 | about 48 | about 32 | about 35 |
| Suggest | about 88 | about 48 | about 56 | about 32 |
| Suggest+Preview | about 84 | about 27 | about 43 | about 35 |

The baseline bar is the lowest in all four tasks.

## Slide 9 — 1970s: User Models

![Slide 9 — 1970s: User Models](../images/16-proactive-agents/slide-9.jpg)

**Good Regulator theorem** (Conant & Ashby, 1970): any system that regulates another must contain a model of it.

**Figure:** At the bottom left, a diagram of the theorem's setup. A boxed $D$ at the left has an arrow labelled $\phi$ up to a boxed $S$ and an arrow labelled $\rho$ down to a boxed $R$. A large brace joins $S$ and $R$, followed by $\psi$ and an arrow to an outlined region labelled $Z$, which contains a smaller region $G$ near its bottom.

**Figure:** On the right, a tree titled "User Model Uses", cited "(Finin's GUMS, 1979)". Four curves lead from the title to four ovals, each of which branches further:

- **Getting input from the user**: "Deciding what to ask"; "Interpreting responses" (which splits into "Resolving ambiguity" and "Interpreting referring expression"); "Deciding how to ask".
- **Providing help and advice**: "Evaluating relevance"; "Handling misconceptions" (which splits into "Recognizing misconceptions" and "Correcting misconceptions"); "Knowing when to volunteer information".
- **Understanding the user's information-seeking behavior**: "Recognizing user goals"; "Recognizing user plans".
- **Providing output to the user**: "Deciding what to say" (which splits into "Modeling relevance" and "Providing prerequisite information"); "Deciding how to say it" (which splits into "Constructing referring expressions" and "Lexical choice").

## Slide 10 — 1980s: GOMS and KLM

![Slide 10 — 1980s: GOMS and KLM](../images/16-proactive-agents/slide-10.jpg)

**KLM & GOMS** (Card, Moran & Newell, 1983): model how an expert reaches a goal

**Figure:** On the left, a flowchart with grey level names down its left side: "Selection", "Method", "Operator", "Goal". "(Initial situation)" has an arrow down to "**Selection**", which branches into two boxes. "**Method A**" holds "Operator A1" → "Operator A2" → "Operator A3" → "Operator ...", and "**Method B**" holds "Operator B1" → "Operator ...". Both methods have arrows down to one box, "**Goal**".

**Figure:** On the right, a scan of the opening of a paper:

> **The Keystroke-Level Model for User Performance Time with Interactive Systems**
>
> Stuart K. Card and Thomas P. Moran
> Xerox Palo Alto Research Center
>
> Allen Newell
> Carnegie-Mellon University
>
> There are several aspects of user-computer performance that system designers should systematically consider. This article proposes a simple model, the Keystroke-Level Model, for predicting one aspect of performance: the time it takes an expert user to perform a given task on a given computer system. The model is based on counting keystrokes and other low-level operations, including the user’s mental preparations and the system’s responses. Performance is coded in terms of these operations and operator times summed to give predictions. Heuristic rules are

The scan breaks off there.

## Slide 11 — 1990s: Interface Agents

![Slide 11 — 1990s: Interface Agents](../images/16-proactive-agents/slide-11.jpg)

**Figure:** Two black-and-white screenshots of a calendar application. The left one is a week view with the buttons "Schedule a Meeting", "Add Outside Appointment" and "Cancel or Change Meetings", days from SUN to SAT (DEC. 13 to DEC. 19), hourly rows from 8:00 to 15:00, a few entries such as "6.821" and "6.821R", and the buttons "Update", "Messages" and "DONE". Beside it is a small box with a cartoon face and a label too degraded to read. The right one shows a window over the calendar:

> INVITATION request from CALVIN
> *Meeting Details*
> Date: MONDAY, 10/19/1992
> Time: 13:00 - 14:30
> Length: 1 hours 30 minutes
> Frequency: ONCE
> Participants: CALVIN, HOBBES, ROBYN
> Description: Discuss calendar scheduling agent
> Please Choose One: accept, decline, request-renegotiation

It has a button "Done & Chosen". Beside it, the face now has a light bulb and the label "SUGGESTION", and a black panel reads "I predict that you will ACCEPT confidence:" followed by a number too degraded in the scan to read reliably, with the buttons "Done" and "Why?".

Figure 1: The alert agent observes and memorizes all of the user’s interactions with the calendar application (left picture). When it thinks it knows what action the user is going to take in response to a meeting invitation, it may offer a suggestion (right picture), or even automate the action if its confidence is high enough (not shown).

**Interface agents (Maes & Kozierok, 1993):** Learn from past user actions and use confidence to decide when to suggest or act.

## Slide 12 — 1990s: Mixed-Initiative Systems (Horvitz, 1999): acting under uncertainty

![Slide 12 — 1990s: Mixed-Initiative Systems (Horvitz, 1999): acting under uncertainty](../images/16-proactive-agents/slide-12.jpg)

|  | Desired Goal | Not Desired |
| --- | --- | --- |
| Action | $u(A,G)$ | $u(A,\neg G)$ |
| No Action | $u(\neg A,G)$ | $u(\neg A,\neg G)$ |

Table 1. Four outcomes considered in decisions about whether to engage an intelligent agent to provide service.

- **A** agent acts
- **G** user has the goal
- **p = p(G | E)** the goal is real, given evidence E

**Figure:** A plot whose horizontal axis is $p(G \mid E)$, from 0.0 to 1.0; the vertical axis is unlabelled and has no numbers. Two straight lines cross. The line labelled "Action" rises from $u(A,\neg G)$ on the left edge (low) to $u(A,G)$ on the right edge (the highest point). The line labelled "No Action" falls from $u(\neg A,\neg G)$ on the left edge (high) to $u(\neg A,G)$ on the right edge (low). From the crossing point an arrow labelled $p^{\ast}$ drops to the horizontal axis, near the middle.

Figure 4. Graphical analysis of the expected utility of action versus inaction, yielding a threshold probability for action.

## Slide 13 — 1990s: Mixed-Initiative Systems (Horvitz, 1999): twelve numbered items

**Figure:** Twelve numbered tiles in a grid of three columns and four rows, one colour per row (blue, orange, pink, green):

| Number | Text | Row colour |
| --- | --- | --- |
| 1 | Value-added automation | blue |
| 2 | Uncertainty about user goals | blue |
| 3 | User’s attention and timing | blue |
| 4 | Costs, benefits, uncertainty → ideal action | orange |
| 5 | Dialog to resolve key uncertainties | orange |
| 6 | Direct invocation and termination | orange |
| 7 | Minimize cost of poor guesses | pink |
| 8 | Scope precision to uncertainty | pink |
| 9 | Refine results together | pink |
| 10 | Socially appropriate behavior | green |
| 11 | Memory of recent interactions | green |
| 12 | Learn by observing | green |

## Slide 14 — Overview: Perceive, the always-on loop

The overview list with the second item highlighted in bold and the first greyed out.

- Why proactive agents now (10 min)
- **Perceive: the always-on loop (5 min)**
- Model: learning the user (15 min)
- Predict: the next action (10 min)
- Act: when to help, and how to judge it (20 min)
- Privacy and open questions (5 min)

## Slide 15 — Proactive Agents: Perceive, Model, Predict, Act

**Perceive**
Observe the user: interactions, everyday computer use

**Model**
Infer latent structure: preferences, knowledge, goals, habits

**Predict**
Anticipate what the user will do and need next

**Act**
Decide whether, when and how to help

**Figure:** A blue curved line to the left of the four steps joins the level of "Perceive" at the top to the level of "Act" at the bottom. It has no arrowhead.

## Slide 16 — Key Components of Proactive Agents

![Slide 16 — Key Components of Proactive Agents](../images/16-proactive-agents/slide-16.png)

| Component | Description |
| --- | --- |
| **Trigger** | Events or a schedule wake the agent |
| **Environment** | Perceive & observe continuously, e.g., screen, apps, calendar |
| **Memory** | User model across sessions, such as preferences, goals, habits |
| **Planning & Reasoning** | Predicts the next suggestion and drafts the help |
| **Interrupt gate** | Whether and when to speak up/chime in |
| **LLM Core** | |
| **Tools** | Retrieval, coding, or computer use in the user's apps |
| **Agent actions** | Act and often self-initiated: suggestions, notifications, daily briefs |
| **Feedback** | Accepted and rejected suggestions update memory |

**Figure:** The components are a vertical stack of rounded boxes with their descriptions to the right. Three rows are highlighted by orange bands running across the whole slide, with white boxes: Trigger, Interrupt gate and Feedback. The other boxes are tinted: Environment pink, Memory green, Planning & Reasoning blue, LLM Core beige, Tools pale blue, Agent actions purple. LLM Core has no description.

## Slide 17 — OpenClaw: Mac Mini and Cloud API

![Slide 17 — OpenClaw: Mac Mini and Cloud API](../images/16-proactive-agents/slide-17.jpg)

**Figure:** A red round mascot with antennae, small claws and two legs sits at the top right. Below the title are three boxes left to right:

- **Your phone** (phone icon): Chat app — Telegram, WhatsApp, iMessage
- **Mac mini at home** (server icon): OpenClaw Gateway — Always on: reads files, controls apps
- **Cloud model API** (cloud and computer icon): Runs the model — Paid per use

An arrow labelled "message" goes from the phone to the Mac mini, and an arrow labelled "reply" comes back. An arrow labelled "Chat request" goes from the Mac mini to the cloud model API, and an arrow labelled "Token stream" comes back.

## Slide 18 — OpenClaw: Agents and Templates

![Slide 18 — OpenClaw: Agents and Templates](../images/16-proactive-agents/slide-18.jpg)

| | |
| --- | --- |
| **Instructions**: What the job is and where it stops | **Skills**: Steps to follow each time |
| **Plugins, MCP**: Tools and services, shared across agents | **Automations**: Runs w/o being asked (e.g., scheduled) |

**Figure:** On the right, a diagram titled "OpenClaw wake-on-demand architecture" with three columns: "User machine" (blue), "Always-on CPU VM" (green) and "On-demand GPU" (orange).

- User machine: "Browser" has an arrow down to "SSH tunnel", which has a blue arrow right into the CPU VM column.
- Always-on CPU VM: "OpenClaw Gateway" has an arrow down to "Wake proxy". The Wake proxy connects down to "JarvisLabs CLI" with links labelled "create / resume / pause" (one arrow points down into the CLI), and a dashed green arrow labelled "idle state" goes from the Wake proxy to "State and policy".
- On-demand GPU: "vLLM server" and, below it, "Model weights".
- A red arrow labelled "chat request" goes from the Wake proxy to the vLLM server, and an orange arrow labelled "token stream" returns.

Three legend boxes run along the bottom: "GET /v1/models does not wake GPU" (blue), "POST /chat/completions wakes compute" (green) and "Idle timeout pauses GPU" (orange).

https://huggingface.co/blog/chansung/openclaw-on-demand (printed twice, under the boxes and under the diagram)

## Slide 19 — Always-On Agent (Anthropic 2026)

![Slide 19 — Always-On Agent (Anthropic 2026)](../images/16-proactive-agents/slide-19.jpg)

**The loop:** event inbox, timers, memory, permissions, outbox

**Figure:** A horizontal timeline bar in which long grey stretches labelled "Asleep no tokens spent" alternate with short orange blocks (the stretches at both ends fade out). A callout "A webhook arrives" points down to the middle, dark orange block, which expands into a panel headed "Run awake briefly" with four numbered steps: (1) "An event arrives" (highlighted), (2) "A session starts", (3) "The agent loop runs", (4) "The run writes back". Below is a bar "Stored state Carries over between runs". An arrow labelled "read" goes up from the stored state to the run, under step 2, and an arrow labelled "write" goes down from the run to the stored state, under step 4.

https://claude.com/resources/articles/building-always-on-agents

## Slide 20 — How these Components Fit Together

![Slide 20 — How these Components Fit Together](../images/16-proactive-agents/slide-20.jpg)

**Always on:** each run is brief, but the cycle never stops

**Figure:** A flow diagram in three shaded columns: "What starts a run", "What a run works with" and "What leaves a run", with "The user" (person icon) to the right.

- In the first column, "Timers" has an arrow "Fires later" down to "Event inbox" (highlighted in orange).
- An orange arrow "Starts or resumes" goes from the Event inbox to "A run in a session".
- From the run, an arrow "Sets a follow-up" goes back to Timers.
- A double-headed arrow "Reads, and writes what it learned" links the run and "Memory".
- An arrow "Each tool call is checked" goes from the run down to "Permissions".
- An orange arrow "Sends, or says nothing" goes from the run to "Outbox" in the third column, and an orange arrow goes from the Outbox to the user.
- A long arrow "The answer, as an event" goes from the user back to the Event inbox.

## Slide 21 — Overview (Model: learning the user)

- Why proactive agents now (10 min)
- Perceive: the always-on loop (5 min)
- **Model: learning the user** (15 min)
- Predict: the next action (10 min)
- Act: when to help, and how to judge it (20 min)
- Privacy and open questions (5 min)

The first two items are greyed out; "Model: learning the user" is in bold.

## Slide 22 — Always-On Agents: Three Designs

| | OpenClaw | Anthropic | General User Model |
| --- | --- | --- | --- |
| **Wakes on** | Messages & scheduled automations | Events and timers | What the user does on screen |
| **Remembers in** | Markdown files | Memory files | Propositions about the user, with confidence |
| **Acts through** | Skills, MCP servers | Tools, within permissions | Suggestions |

## Slide 23 — Screenshot: a chocolate ice cream recipe page

**Figure:** The slide has no title and is filled by a screenshot of a web browser page on the Taste of Home site. At the top are a menu icon, the "Taste of Home" logo, "Login", "Join" and a search box, then the navigation "RECIPES", "DINNER", "EASY RECIPES", "SHOP", "VIDEOS", "SUBSCRIBE" and a carousel of dessert thumbnails (Easy Chocolate Eclair Cake, Easy Cream Pie, Easy Ice Cream Sundae Dessert, Easy Cookie Dough Ice Cream, Easy Strawberry Cheesecake Ice Cream, Easy Chocolate Mousse).

The page shows the breadcrumb "Home → Ice Cream & Frozen Treats → Ice Cream Recipes → Chocolate Ice Cream", the heading "Chocolate Ice Cream", five stars with "10 reviews", "Total Time Prep: 10 min. Process: 20 min. + freezing", "By Susan Bronson", "Recipe by Test Kitchen, Milwaukee, Wisconsin", "Tested by Taste of Home Test Kitchen", "Taste of Home's Editorial Process", "Updated On Jun. 20, 2024", and buttons "Jump to Recipe", "Save" and sharing icons. On the left is a photo of a scoop of chocolate ice cream in a cone, captioned "EASY CHOCOLATE ICE CREAM RECIPE PHOTO BY TASTE OF HOME". The visible text reads:

> Chocolate ice cream is one of the easiest ice creams to make. Dust off your ice cream maker for this creamy, decadent dessert.
>
> I have many fond childhood memories of making homemade ice cream during the height of summer—particularly chocolate ice cream. When I was little, it was typically my job to sit

The last line is cut off at the bottom of the screenshot. A mouse pointer is at the right of the page.

## Slide 24 — General User Model: observations, propositions, suggestions

![Slide 24 — General User Model: observations, propositions, suggestions](../images/16-proactive-agents/slide-24.jpg)

**Observations**: Snapshots of unstructured, multimodal interaction

**Propositions**: Confidence-weighed inferences

**Suggestions**: Proactive recommendations based on the GUM

Slides credit to Omar Shaikh

**Figure:** The slide has no title. Three horizontal layers, labelled on the left as above and separated by dashed lines.

The top layer (observations) holds three overlapping app windows:

- A chat window with the green message "@diyi, where is your talk slides?" and "1 day ago".
- A window showing the paper "Creating General User Models from Computer Use", its author list partly covered (readable: "Shaikh, Shardul Sapkota", "Eric Horvitz", "Diyi Yang", "Bernstein"), with Stanford NLP and Stanford Human-Computer Interaction Group logos and a small copy of this same kind of diagram. The small diagram has a message "Can you send me your copy of the slides?" (sent to Omar), "SAIL seminar", and propositions "Professor at Stanford University" 1.0, "Omar is her fav… student" (cut off), a partly hidden one ending "…oolest …visor" 0.7, "Procrastinated on her slides for the talk" 0.6 and "Currently presenting at COLM 2025" 1.0.
- A window with the Stanford NLP logo.

The middle layer (propositions) is a field of cards, each with a confidence value under the column labels "Proposition" and "Confidence". Four are highlighted:

| Proposition | Confidence |
| --- | --- |
| Procrastinated on slides for the talk | 0.6 |
| Professor at Stanford University | 1.0 |
| Excited about General User Models | 0.8 |
| Working with Bichael Mernstein on GUMs | 1.0 |

The other cards are faded, and some are cut off at the slide edges:

| Proposition (faded) | Confidence |
| --- | --- |
| …nes (cut off) | 0.9 |
| Nervous about teaching 224N | 0.4 |
| Wakes up at 5 AM for Orange Theory | 0.9 |
| Excited about the NLP faculty retreat | 0.7 |
| Excited about Human-AI interaction work | 1.0 |
| …ted in Human-AI …tion (cut off) | 1.0 |
| Uses casual tone with friends | 0.8 |
| All students want to work with Diyi | 0.9 |
| Pretentious about food options | cut off |
| …ating …friend (cut off) | 1.0 |
| Presenting at the NLP faculty retreat | 0.9 |
| Likes making funny slide decks | 1.0 |
| Struggling to use gradients in Figma | 0.8 |
| Favorite student is Omar Shaikh | 1.0 |
| C… pe… (cut off) | cut off |

The bottom layer (suggestions) is one box headed "Searching across students" (search icon): "I drafted a message to your student Omar: if you send it, he will finish talk slides for you".

Orange lines run from the observations through the highlighted propositions into the suggestion box: from the chat window through "Procrastinated on slides for the talk" (entering the box from the left); from the paper window through "Professor at Stanford University" (from above); and from the Stanford NLP window through "Excited about General User Models" and "Working with Bichael Mernstein on GUMs" (from the right).

## Slide 25 — Each Step in GUM Parameterized by LLMs

![Slide 25 — Each Step in GUM Parameterized by LLMs](../images/16-proactive-agents/slide-25.png)

**Observe and Audit**: Transcribe screenshots in detail. Privacy assessment via contextual integrity

**Propose**: Propose new propositions

**Retrieve**: Fetch similar propositions

**Revise**: Skip, merge, or update propositions

**Figure:** At the top left are two app windows. One shows the message "@diyi, where is your talk slides?", "1 day ago". The other shows "Bank statement:" and, in red, `-$23,456`, and is crossed out with a large red X. An arrow goes down from the first window to the Propose step, a single card: "Procrastinated on slides for the talk" 0.7. An arrow goes right to the Retrieve box, and another from there to the Revise box:

| Retrieve | Confidence | Revise | Confidence | Note beside the card |
| --- | --- | --- | --- | --- |
| Likes making funny slide decks | 0.5 | Likes making funny slide decks | 0.7 | Confidence updated |
| Working with Bichael Mernstein on GUMs | 0.8 | Working with Bichael Mernstein on GUMs | 0.4 | Confidence updated |
| Excited about speaking at AACL | 0.7 | Excited about attending AACL 2025 | 0.8 | Duplicate merged |

The merged card in the Revise box is outlined in red.

## Slide 26 — GUMBO: Proactive and Private Assistant on top of GUM

![Slide 26 — GUMBO: Proactive and Private Assistant on top of GUM](../images/16-proactive-agents/slide-26.png)

**Figure:** A box headed "GUM" on the left holds three proposition cards; two chevron arrows point right to a stack of three suggestion cards headed "GUMBO".

| GUM proposition | Confidence |
| --- | --- |
| Procrastinated on slides for the talk | 0.6 |
| Favorite student is Omar Shaikh | 0.8 |
| Working with Bichael Mernstein on GUMs | 1.0 |

The front suggestion card reads, with a search icon: *Searching across all students* — "I drafted a message to your student Omar: if you send it , he will finish talk slides for you"

Shaikh, Omar, Shardul Sapkota, Shan Rizvi, Eric Horvitz, Joon Sung Park, Diyi Yang, and Michael S. Bernstein. "Creating General User Models from Computer Use." In Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology. 2025. Best Paper Honorable Mention

## Slide 27 — GUMBO: When to Suggest

![Slide 27 — GUMBO: When to Suggest](../images/16-proactive-agents/slide-27.jpg)

Trigger Condition: $E[U_{interrupt}] \gt E[U_{\neg\thinspace interrupt}]$

$$E[U_{interrupt}] = P(\tau) \cdot B + (1 - P(\tau)) \cdot (-C_{FP})$$

$$E[U_{\neg\thinspace interrupt}] = P(\tau) \cdot (-C_{FN}) + (1 - P(\tau)) \cdot 0$$

Callouts name the terms (the terms and their callouts share a colour):

- $P(\tau)$ (yellow): Confidence that the suggestion is useful
- $B$ (green): Benefit of completing a useful suggestion
- $-C_{FP}$ (red): Cost of false positive (unhelpful suggestion)
- $-C_{FN}$ (red): Cost of false negative (missed helpful suggestion)

**Figure:** At the top right, the Clippy paperclip character on a sheet of yellow lined paper, with a speech balloon: "It looks like you're trying to reconsider my legacy. Would you like help?" and buttons "Yes" and "No".

## Slide 28 — GUMs Are Accurate and Calibrated

![Slide 28 — GUMs Are Accurate and Calibrated](../images/16-proactive-agents/slide-28.jpg)

Evaluated on **3600** emails from 18 participants

Inferences are accurate (**76.2%**)

Calibration curve stays in the under-confident region

**Figure:** A calibration line chart. The horizontal axis is "Confidence" (0.0 to 1.0, ticks every 0.2) and the vertical axis "Accuracy" (0.0 to 1.0, ticks every 0.2). There is one measured series, "Actual", an orange line with dots, and a blue dashed diagonal for reference, "Perfect Calibration". The area above the diagonal is tinted green and labelled "Under-confident"; the area below is tinted pink and labelled "Over-confident". Approximate values of "Actual":

| Confidence | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Accuracy | about 0.40 | about 0.33 | about 0.71 | about 0.60 | about 0.71 | about 0.70 | about 0.89 | about 0.86 | about 0.87 | about 1.00 |

The line lies above the diagonal up to 0.8, dips slightly below it at 0.9, and meets it at 1.0.

## Slide 29 — Evaluating GUMBO

All were excited about suggestions using large amount of context

On a 1-7 Likert scale:

- 10% perfect (7)
- 46% useful (>=5)

**Bold and Opinionated** (with a red smiling devil emoji)

P1 is struggling with fixing bugs in their research project.

P3 prioritizes communicating with their advisors over other people.

> “It knew what our budget was; where we were moving; that I was worried about this move. It worked backward from our move-in date, planned a schedule, and identified moving services.  And half of my conversation wasn’t in English.”

**Figure:** On the right, the "Bold and Opinionated" statements sit in a pale pink rounded box and the quotation in a pale blue rounded box below it.

## Slide 30 — Overview: Predict, the next action

- Why proactive agents now (10 min)
- Perceive: the always-on loop (5 min)
- Model: learning the user (15 min)
- **Predict: the next action** (10 min)
- Act: when to help, and how to judge it (20 min)
- Privacy and open questions (5 min)

The first three items are greyed out; the fourth is the current section.

## Slide 31 — Screen recording frame: a user watching an ice cream video

**Figure:** A full-slide screenshot (no slide title) of a computer desktop with a forest wallpaper of tall tree trunks. On the left, a browser window has two tabs, "omar-research (Channel) - " (Slack icon, cut off) and "(2403) Ice Cream | Basi…" (YouTube, active, with a speaker icon), a "Gemini" button, the address "youtube.com/wat..." and a "Relaunch to update" button. The YouTube page shows a cooking video in which a person in a dark apron stirs a mixture in a glass bowl with a red spatula. The caption on the video reads "the lighter and fluffier texture our ice cream is going to have." Below are the title "Ice Cream | Basics with Babish", the channel "Binging with Babish", "10.5M subscribers", and the buttons "Join", "98K" (likes), "Share", "Ask", "Save" and "Download". A large hand cursor sits near the Download button.

## Slide 32 — Next Action Prediction (NAP)

The letters N, A and P are in heavy type in the title.

NAP operates over event sequences $\mathcal{E} = \lbrace e_1, e_2, \ldots e_T \rbrace$

| Event | Action | Screenshot | Time |
| --- | --- | --- | --- |
| $e_1$ | snoozes alarm | `img_1.png` | 07:00 |
| $e_2$ | snoozes alarm | `img_2.png` | 07:01 |
| $e_3$ | snoozes alarm | `img_3.png` | 07:02 |
| ⋮ | | | |

and predicts future events given recent context

$$\lbrace (\textsf{snoozes alarm}), (\textsf{dismisses alarm}), (\textsf{opens phone}) \rbrace \sim p_{\theta}^{\pi} \left( \cdot \mid \lbrace e_1, e_2, e_3 \rbrace \right)$$

(The slide writes the three events of the context out in full, each with its action and screenshot, where this formula has $e_1, e_2, e_3$. The event list is a formula on the slide and a table here.)

Omar Shaikh, Valentin Teutschbein, Kanishk Gandhi, Yikun Chi, Nick Haber, Thomas Robinson, Nilam Ram, Byron Reeves, Sherry Yang, Michael S. Bernstein, and Diyi Yang. 2026. “Learning Next Action Predictors from Human-Computer Interaction.” Conference on Language Modeling (COLM 2026).

## Slide 33 — Formulate Next Action Prediction (NAP)

![Slide 33 — Formulate Next Action Prediction (NAP)](../images/16-proactive-agents/slide-33.png)

$$\widehat{\mathcal{E}}_ {t+1:t+h} \sim p_{\theta}^{\pi}\left( \cdot \mid \mathcal{E}_ {t-k:t} \right)$$

**Figure:** The equation above is annotated with coloured boxes and arrows:

| Part of the equation | Label | Colour | Position |
| --- | --- | --- | --- |
| $h$ | Future context window size | yellow | above, arrow down to $h$ |
| $k$ (the arrow points into $\mathcal{E}_ {t-k:t}$) | Past context window size | yellow | above, arrow down |
| $\widehat{\mathcal{E}}_ {t+1:t+h}$ | Next actions: predicted events | peach | below |
| $p_{\theta}^{\pi}$ | VLM policy | blue | below |
| $\mathcal{E}_ {t-k:t}$ | Context; recent event history | green | below |

## Slide 34 — NAPsack: Labeling Interaction Data at Scale

![Slide 34 — NAPsack: Labeling Interaction Data at Scale](../images/16-proactive-agents/slide-34.jpg)

**Figure:** A three-stage pipeline, "Collect" → "Compress" → "Annotate".

- **Collect:** A row of overlapping screenshots of a Figma window, followed by a black video frame of a phone lock screen showing "14:18" and notifications, with a multicoloured segmented timeline bar under it. Below, headed "IO", are four rows of dots placed along time: "Key" (two blue dots, latest), "Move" (three red dots), "Click" (two purple dots, one before and one after the Move dots) and "Scroll" (one orange dot).
- **Compress:** Three screenshots, staggered to the right going down, each followed by the input events grouped with it: first a purple, three red and a purple dot (click, moves, click); second one orange dot (scroll); third two blue dots (keys).
- **Annotate:** Headed "VLM". One brace spans the first two screenshots, with the text *"Dragged a blue rectangle on a frame in Figma."* A second brace at the third screenshot has *"Scrolled down and pressed CTRL+V"*. (On the slide the closing quotation marks are printed in the form of opening ones.)

1800h of screen use, 1.9M screenshots, 360K annotated actions

## Slide 35 — LongNAP: Long-context Next Action Prediction

![Slide 35 — LongNAP: Long-context Next Action Prediction](../images/16-proactive-agents/slide-35.jpg)

**Figure:** A left-to-right diagram with three parts.

- **Past Context** (left): "Checks Email" → "Reads Review", each above a phone mock-up (an email inbox; a document with yellow, red and green highlighted headings). A blue card over the first reads "Checks all email daily in morning and afternoon..."; over the second, "Shares all reviews with collaborators and others...".
- **Long-Context Next Action Predictor** (middle): under "Reasoning", a blue box reads "Based on past patterns, user will message co-authors to divide tasks and check which ablations have run..." Below it: "reasons over **past context** to predict **future actions**". Pale grey funnel shapes link it to the left and right parts.
- **Future Actions** (right): headed by the sequence "Visits WanDB" → "Messages collaborators", then scored candidates:

| Candidate | First action | Next action | Reward |
| --- | --- | --- | --- |
| Candidate 1 | Visits WanDB | Messages advisors | reward = 0.81 |
| Candidate 2 | Visits WanDB | Turns off computer | 0.34 |
| … | | | |
| Candidate N | Visits YouTube | Clicks on “ Ice Cream...” | 0.00 |

## Slide 36 — LongNAP: reasoning to retrieve, then reasoning to predict

![Slide 36 — LongNAP: reasoning to retrieve, then reasoning to predict](../images/16-proactive-agents/slide-36.jpg)

The slide has no title.

$$z^{\text{retrieve}} \sim p_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t} \right)$$

$$D = \mathcal{R}(z^{\text{retrieve}})$$

$$z^{\text{predict}} \sim p_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t}, z^{\text{retrieve}}, D \right)$$

$$\mathcal{E}_ {t+1:t+h} \sim \pi_{\theta}\left( \cdot \mid \mathcal{E}_ {t-k:t}, D, z^{\text{predict}} \right)$$

**You get reward by just “watching and waiting”**

**Figure:** On the right, a top-to-bottom flow diagram in two sections.

Under **Reasoning to Retrieve**: a "Reasoning" box, "Received reviews on paper with collaborators....", has a line down to "Retrieve", a grey band labelled "Memory" (with a stacked-layers icon) holding overlapping faded memory cards. The readable ones are "Spends time watching ice … videos on YouTube" (partly covered), "Procrastinates heavily on paper writing and figures" and "Regularly Share… updates on Fig… with entire grou…" (partly covered). A dashed-outline card reads "Based on past patterns, user will message coauthors...". Three blue "Retrieved Memories" cards read "Prefers using Slack to collaborate", "Monitors paper experiments on WanDB" and "Delegates work amongst collaborators".

Under **Reasoning to Predict**: lines from the three retrieved memories lead into a "Reasoning" box: "Based on past patterns, user will message co-authors to divide tasks and check which ablations have already been run..." A dashed line also runs from the dashed-outline memory card to this box. A line leads down to "Predict", marked "reward = 0.94" with a check mark, with three predicted actions in sequence: "Scrolls through Weights and Biases Dashboard", "Opens Slack and navigates to #research", "Messages collaborators with outstanding TODOs".

## Slide 37 — LongNAP outperforms baselines by 39.4%

![Slide 37 — LongNAP outperforms baselines by 39.4%](../images/16-proactive-agents/slide-37.jpg)

Some users are more predictable than others

**Figure:** Left, a bar chart with error bars. The vertical axis is "Judge Score" (ticks 0.0 to 0.4) and the horizontal axis "Method". The legend gives two model families, Qwen VL (blue) and Gemini (orange).

| Method | Model | Judge score |
| --- | --- | --- |
| LongNAP | Qwen VL | 0.37 |
| SFT | Qwen VL | 0.21 |
| few shot | Qwen VL | 0.20 |
| zero shot | Qwen VL | 0.18 |
| few shot | Gemini | 0.27 |
| zero shot | Gemini | 0.26 |

**Figure:** Right, a line chart of "Judge Score" (ticks 0.15 to 0.45) against "Epoch" (0 to 10). The legend reads "User $u_i$" (thin grey lines, one per user), "Mean" (thick blue line) and "±1 Std" (pale blue band). The mean is about 0.20 at epoch 0, 0.26 at 1, 0.31 at 2, 0.32 at 3, 0.34 at 4 and 5, 0.35 at 6 and 7, 0.36 at 8 and 9, and 0.37 at 10, so it rises fastest in the first few epochs. The users spread widely: at epoch 10 the grey lines run from about 0.28 to about 0.47, with the two highest at about 0.46 to 0.47.

## Slide 38 — LongNAP retrieves over much of its past context

![Slide 38 — LongNAP retrieves over much of its past context](../images/16-proactive-agents/slide-38.jpg)

The slide has no title.

**LongNAP** is likely to retrieve over a substantial part of its past context to predict what a user will do next

**Figure:** At the top, a two-row link plot. The upper row of dots is "Current Time" and the lower row "Retrieved Time", over a shared time axis with date ticks Mar 30th, Mar 31st, Apr 1st, Apr 2nd, Apr 3rd, Apr 4th, Apr 5th, Apr 6th, Apr 7th, Apr 8th, Apr 9th, Apr 10th, Apr 11th, Apr 12th and Apr 13th. Many thin grey to black lines join each current time to retrieved times; most slant from lower left to upper right, that is, they reach back to earlier times, often across several days, and some are near vertical. The retrieved-time dots vary in size, several being much larger than the rest.

**Figure:** Below, two speech bubbles in monospace type.

Green, pointing left:

> The user’s actions suggest a habitual and possibly patterned behavior of completing surveys and managing their Yahoo Mail inbox. This could involve clicking ”Next” on a survey to ”Continue,” possibly indicating the completion of a set of survey questions...

Yellow, pointing right:

> The user systematically goes through an interactive map, view detailed photos of houses on the listing details page …

## Slide 39 — Overview: Act, when to help and how to judge it

- Why proactive agents now (10 min)
- Perceive: the always-on loop (5 min)
- Model: learning the user (15 min)
- Predict: the next action (10 min)
- **Act: when to help, and how to judge it** (20 min)
- Privacy and open questions (5 min)

The first four items are greyed out; the fifth is the current section.

## Slide 40 — Evaluating Proactivity

Four criteria in a two-by-two layout, each with a red icon.

| Criterion | Icon | Lines |
| --- | --- | --- |
| Timing | clock | When to chime; When to stay quiet |
| Boundaries | shield | What not to suggest; Contextual integrity |
| Relevance | light bulb | What to suggest; Context appropriateness |
| Outcome | trophy | Tasks completion; User preference |

## Slide 41 — Scoring Proactive Agent (Lu et al., 2024)

![Slide 41 — Scoring Proactive Agent (Lu et al., 2024)](../images/16-proactive-agents/slide-41.jpg)

$$P_t = f_{\theta}(E_t, A_t)$$

$P_t$ denotes the prediction about possible task at time t, and can be nothing if no task is needed

$$R_t = g(P_t, A_t)$$

$R_t$ indicates acceptance or rejection, conditioned on whether the user needs assistance

Maximize the expected acceptance rate:

$$\max_{\theta} \mathbb{E}[R_t]$$

**Figure:** On the right, a cycle diagram with blue arrows. "Environment Gym" (a globe) has a curved arrow down to "New Event", which has an arrow down and right to "Proactive Agent" (a robot). The Proactive Agent has an arrow to "User Agent" (a person) labelled "Draft Prediction", and an arrow comes back from the User Agent labelled "Feedback". An arrow labelled "Detect Needs" goes up from the Proactive Agent to "Predict Task" (a light bulb), which has a curved arrow labelled "Execute within" back to the Environment Gym. A panel beside the Proactive Agent, "Memory", holds "Historical Events" and "Historical Conversations".

## Slide 42 — Synthetic Data to Train Proactive Agent

![Slide 42 — Synthetic Data to Train Proactive Agent](../images/16-proactive-agents/slide-42.jpg)

**Figure:** A diagram of three boxes. In the large left box, "Environment Gym", "Real-world Data" (a database) branches by two arrows to "Scenario" and "Job", which both point into "Env. Status". Inside the same box, "Action Exec." has an arrow labelled "Update" up to "Env. Status", which has an arrow labelled "Support" up to "Event Gen.". In the middle is "Proactive Agent" and on the right "User Agent". An arrow labelled "Event" goes from Event Gen. to the Proactive Agent; "Predicted Tasks" goes from the Proactive Agent to the User Agent; "Accepted Task" comes back from the User Agent to the Proactive Agent; and "Action" goes from the Proactive Agent to Action Exec.

| Subsets | Scenarios | Entries (Tr/Ts) |
| --- | --- | --- |
| Agent Model | 136 | 6,790 / 233 |
| *Coding* | 46 | 2,275 |
| *Writing* | 46 | 2,354 |
| *Daily Life* | 44 | 2,161 |
| Reward Model | - | 1,640 / 120 |

**Reward model:**

- Humans accept or reject predicted tasks
- Model learns that judgment: 91.8% F1
- Then scores any agent automatically

## Slide 43 — Performance on the Constructed ProactiveBench

Bold as printed. An up arrow means higher is better, a down arrow lower is better.

| Model | Recall↑ | Precision↑ | Accuracy↑ | False-Alarm↓ | F1-Score↑ |
| --- | --- | --- | --- | --- | --- |
| ***Proprietary models*** | | | | | |
| Claude-3-Sonnet | 27.47% | 37.31% | **52.42%** | 62.69% | 31.65% |
| Claude-3.5-Sonnet | 97.89% | 45.37% | 49.78% | 54.63% | 62.00% |
| GPT-4o-mini | **100.00%** | 35.28% | 36.12% | 64.73% | 52.15% |
| GPT-4o | 98.11% | **48.15%** | 49.78% | **51.85%** | **64.60%** |
| ***Open-source models*** | | | | | |
| LLaMA-3.1-8B | 98.86% | 38.16% | 39.06% | 61.84% | 55.06% |
| LLaMA-3.1-8B-Proactive | **99.06%** | **49.76%** | **52.86%** | **50.24%** | **66.25%** |
| Qwen2-7B | 98.02% | 44.00% | 43.61% | 56.00% | 60.74% |
| Qwen2-7B-Proactive | **100.00%** | **49.78%** | **50.66%** | **50.22%** | **66.47%** |

## Slide 44 — Scoring both Timing vs. Content

(Tang et al., 2026)

**Timing: *When to Assist***

- Screen-record user activities and determines the optimal moment to intervene

$$B_t = f_{when}(U, O_{1:t}) \in \lbrace 0, 1 \rbrace$$

- Eval: accuracy, precision, recall

**Relevance: *How to Assist***

- Generate contextual appropriate content

$$C_t = f_{how}(U, O_{1:t}) \in \mathcal{V}$$

- Eval: intention accuracy, semantic similarity

## Slide 45 — Results on When / How to Assist

A table image. The first four numeric columns are under "When to Assist", the last two under "How to Assist". Bold and underlining are as printed. All rows are under the group heading *Closed-Source Models*.

| Model | Method | Accuracy | Precision | Recall | F1 Score | Intent. Acc. | Sem. Sim. |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GPT-4o-mini | Zero-shot | 54.9% | 52.7% | 96.2% | 68.1% | 28.4% | 0.280 |
| GPT-4o-mini | CoT | 55.7% | 55.6% | **99.5%** | **71.3%** | 30.5% | <u>0.298</u> |
| GPT-4o-mini | Self-Consistency | 55.2% | 52.8% | 96.0% | 68.2% | 28.2% | 0.280 |
| Qwen3-Max | Zero-shot | 59.3% | 55.5% | 93.4% | 69.7% | 36.3% | 0.285 |
| Qwen3-Max | CoT | 59.8% | <u>59.6%</u> | 72.5% | 65.4% | **38.2%** | **0.305** |
| Qwen3-Max | Self-Consistency | 59.5% | 55.7% | 93.5% | <u>69.9%</u> | 36.2% | 0.285 |
| Deepseek-V3.2 | Zero-shot | **64.4%** | <u>60.8%</u> | 81.1% | 69.5% | 36.5% | 0.276 |
| Deepseek-V3.2 | CoT | <u>61.1%</u> | **60.9%** | 86.6% | **71.3%** | 35.0% | 0.287 |
| Deepseek-V3.2 | Self-Consistency | **64.4%** | <u>60.8%</u> | 81.1% | 69.6% | 36.5% | 0.276 |
| Qwen3-VL-Plus | Zero-shot | 53.0% | 51.6% | 97.0% | 67.4% | <u>37.1%</u> | 0.286 |
| Qwen3-VL-Plus | CoT | 53.5% | 54.9% | 61.3% | 57.9% | 34.4% | **0.305** |
| Qwen3-VL-Plus | Self-Consistency | 53.1% | 51.7% | 97.0% | 67.4% | 36.7% | 0.286 |

## Slide 46 — Case Study: Build Proactive Agent Coco

![Slide 46 — Case Study: Build Proactive Agent Coco](../images/16-proactive-agents/slide-46.jpg)

**Figure:** An illustrated comparison grid with three columns, "Coco" (with a fox mascot), "Google AI Overview" (magnifying-glass icon) and "Microsoft Copilot" (four-square Microsoft logo), and three rows labelled "Observes" (eye icon), "Helps" (clock icon) and "Scope" (target icon).

| Row | Coco | Google AI Overview | Microsoft Copilot |
| --- | --- | --- | --- |
| Observes | Your computer-use context | The web around your search query | Inside a specific app |
| Helps | Proactively, at the right moment | After you search | When you invoke it |
| Scope | Across apps, tasks, and time | Single query | Single app |

The pictures in the cells: for Coco's "Observes", the fox holds a magnifying glass, with dashed orange arrows between the fox and four window drawings (a page, a spreadsheet, a code window, a document), and with the Chrome, Slack, document and Excel icons around it. Google's shows a search box reading "best practices for data visualization" above an "AI Overview" panel. Copilot's shows a Word window with a Copilot side panel. Under "Helps", Coco's fox is writing beside a thought bubble holding a light bulb, a paper plane and a book; Google's is a grey person with an arrow to a sparkle; Copilot's is a green person with an arrow to the Copilot logo. The "Scope" icons are an orange infinity sign, a magnifying glass and a four-square grid.

A strip along the bottom sums up each column: "See your full context, step in proactively" (orange, Coco), "Answer your question" (blue, Google), "Assist inside the app" (green, Copilot).

https://github.com/collaborative-agents/coco

## Slide 47 — Dual-Agent Architecture for Proactive Agent

![Slide 47 — Dual-Agent Architecture for Proactive Agent](../images/16-proactive-agents/slide-47.jpg)

Always-on **observer agent** learning to trigger proactive support at the right timing; **execution agent** triggered on demand

**Figure:** A pipeline diagram with three columns headed "User Context" (purple), "On-device Observer Agent" (green, with a picture of a small box-shaped computer) and "Execution Agent" (blue).

- User Context holds three groups of icons, each ending in "…": "Cross Apps" (app windows, including a spreadsheet and a code window), "Cross Tabs" (windows with an image, a video, text) and "Cross Activities" (a folder, an envelope, a document, a chat bubble). A solid arrow goes from this column into the observer agent.
- The observer agent is shown as a dark code box:

```
{
  "observation": "memory update",
  "user_intent": "current goal",
  "rationale": "why help now",
  "need_support": ["yes", "no"]
}
```

- A solid arrow labelled "Trigger" goes from the code box to the execution agent. Two dashed arrows labelled "Retrieve Context" run between them, one curving toward the execution agent and one curving back toward the observer.
- The execution agent is shown as a suggestion card titled "DRAFT THIRD CONTRIBUTION BULLET" with the text `\item {We introduce \textbf{OSWorld-Persona}, a synthetic personalization benchmark derived from real computer-use trajectories, enabling systematic evaluation of intervention quality and personalization effectiveness across diverse user personas.}`, small tags "6.9k in", "129 out" and "5.6s", and buttons "Copy" and "Chat about it". The fox mascot with a magnifying glass sits beside it.
- A solid arrow goes down from the card into a box "User Interaction Feedback" with three choices, "Accept" (green check), "Ignore" (red cross) and "Modify" (pencil), and from that box an arrow loops back up into the observer agent.

Yijia Shao, Song Bian, Junxian Guo, Jindong Jiang, Zhen Dong, Huizi Mao, Diyi Yang, and Song Han. "Deep Personalization: Continuous Context Observation for Local Proactive Agents."

## Slide 48 — Two Learning Signals for Observer Agent: user reactions

![Slide 48 — Two Learning Signals for Observer Agent: user reactions](../images/16-proactive-agents/slide-48.jpg)

**1: User reactions**

- Thumb up/down, engage/dismiss
- Modification in the actual user prompt
- User ask Coco directly

**Figure:** A two-by-two quadrant chart on grey. The vertical axis runs from "User Does Not Need Help ($N_t = 0$)" at the bottom to "User Needs Help ($N_t = 1$)" at the top. The horizontal axis runs from "Agent Does Not Prompt ($P_t = \emptyset$)" on the left to "Agent Prompts ($P_t \neq \emptyset$)" on the right.

| | Agent Does Not Prompt | Agent Prompts |
| --- | --- | --- |
| User Needs Help | **Missed Needed** (red): $N_t = 1, P_t = \emptyset$ | **Correct Detection** (green): $N_t = 1, P_t \neq \emptyset$ |
| User Does Not Need Help | **None Response** (black): $N_t = 0, P_t = \emptyset$ | **False Detection** (red): $N_t = 0, P_t \neq \emptyset$ |

Curved arrows attach interface screenshots to two quadrants. From "Missed Needed" an arrow points to Coco's menu (above the fox mascot), with the items "Open Chat" (highlighted), "Sleep", "History", "Hide Avatar", "Settings", "Check for Updates" and "Quit". From "False Detection" one arrow points to a thumbs-up and thumbs-down pair with the thumbs-down boxed in green, and another to a "COCO" suggestion card ("SUGGESTION", "Next Steps & Timeline bullets", button "Reveal full suggestion →") with its close button "×" boxed in green.

## Slide 49 — Two Learning Signals for Observer Agent: analyze workflows

![Slide 49 — Two Learning Signals for Observer Agent: analyze workflows](../images/16-proactive-agents/slide-49.jpg)

**2: Analyze workflows**

Evidence of needing assistance based on heuristics, such as repeatedly performing the same operation, becoming stuck etc

**Figure:** At the top right, two timelines over a shared time axis marked 0:00:00, 1:00:00, 2:00:00, 3:00:00, 4:00:00 and, cut off at the right edge, "5". The first, "Workflows", is a bar of consecutive coloured segments (times are about):

| Segment | Colour | From | To |
| --- | --- | --- | --- |
| wf_01 | blue | 0:00 | 0:51 |
| wf_02 | orange | 0:52 | 1:17 |
| wf_01 | blue | 1:18 | 2:20 |
| wf_03 | green | 2:21 | 2:47 |
| wf_02 | orange | 2:48 | 3:25 |
| wf_01 | blue | 3:26 | 3:58 |
| wf_03 | green | 3:59 | the right edge, about 4:54 |

The second, "Support Windows", is a light grey bar crossed by narrow coloured stripes. The legend reads "Execution" (red), "Judgment" (orange), "Learning & growth" (blue), "Attention & priorities" (purple), "Motivation & wellbeing" (green) and "no" (grey). The stripes, in order at about these times, are: Judgment 0:16, Execution 0:38, Attention & priorities 1:03, Judgment 1:37, Learning & growth 2:00, Execution 2:14, Attention & priorities 2:41, Judgment 3:08, Motivation & wellbeing 3:48, Execution 4:12, Judgment 4:32.

**Figure:** Below, a screenshot of a suggestion card beside the fox mascot, labelled "DELEGATION" with a close "×":

> **You've been copying totals from 12 vendor PDFs into the sheet by hand.**
>
> Claude could pull vendor, date and total from all 12 into one table.
>
> It's repetitive extraction — exactly what AI does fast.
>
> Check: spot-check two rows against their PDFs.

The card has a two-step progress mark and a button "Show me how →".

## Slide 50 — Deep Personalization Improves Proactive Support Timing Appropriateness

![Slide 50 — Deep Personalization Improves Proactive Support Timing Appropriateness](../images/16-proactive-agents/slide-50.jpg)

**1-week user study**

N = 10

Macro-averaged F1 proxy

**Figure:** On the right, a bar chart with two bars and no drawn axes: "Before" (grey) 0.199 and "After" (teal) 0.515, with a teal arrow from the first toward the second labelled "2.59×".

**Figure:** On the left, a mostly blank panel with the fox mascot, headed "Deep Personalization Procedure" and marked "Day 2" at the top right. In its middle a thin horizontal line joins "Document gap" (with "Visible TODO" under it) on the left to "Offer help" on the right. The PDF page shows only this state; it may be one frame of an animation.

## Slide 51 — Overview: privacy and open questions

- Why proactive agents now (10 min)
- Perceive: the always-on loop (5 min)
- Model: learning the user (15 min)
- Predict: the next action (10 min)
- Act: when to help, and how to judge it (20 min)
- **Privacy and open questions** (5 min)

The last item is highlighted; the others are greyed out.

## Slide 52 — Privacy vs. Proactive Agent

![Slide 52 — Privacy vs. Proactive Agent](../images/16-proactive-agents/slide-52.jpg)

“If I didn’t know and trust you, I would never install this thing”

**Figure:** On the left, an image of the first page of a paper:

> **PRIVACY AS CONTEXTUAL INTEGRITY**
>
> Helen Nissenbaum\*
>
> *Abstract*: The practices of public surveillance, which include the monitoring of individuals in public through a variety of media (e.g., video, data, online), are among the least understood and controversial challenges to privacy in an age of information technologies. The fragmentary nature of privacy policy in the United States reflects not only the oppositional pulls of diverse vested interests, but also the ambivalence of unsettled intuitions on mundane phenomena such as shopper cards, closed-circuit television, and biometrics. This Article, which extends earlier work on the problem of privacy in public, explains why some of the prominent theoretical approaches to privacy, which were developed over time to meet traditional privacy challenges, yield unsatisfactory conclusions in the case of public surveillance. It posits a new construct, “contextual integrity,” as an alternative benchmark for privacy, to capture the nature of challenges posed by information technologies. Contextual integrity ties adequate protection for privacy to norms of specific contexts, demanding that information gathering and dissemination be appropriate to that context and obey the governing norms of distribution within it. Building on the idea of “spheres of justice,” developed by political philosopher Michael Walzer, this Article argues that public surveillance violates a right to privacy because it violates contextual integrity; as such, it constitutes injustice and even tyranny.

**Figure:** On the right, a diagram headed "General User Model (GUM)" in red-brown above a dashed line, with two circular arrows under the line. Three stages run left to right, joined by arrows: "Observe" ("Transcribe screenshots in detail"), "Audit" ("Query GUM for contextual integrity violations") and "Construct" ("Propose new propositions based on observations"). "Audit" is shown in full colour and the other two are faded. Observe and Audit each show three overlapping windows, "Ice Cream Recipes", "Bank Statement" (with "-`$10,430`") and "Login" ("Password: \*\*\*\*"); under Audit the bank statement and login windows are red. Construct shows a box "User views ice cream recipes while working" with the value ".7".

## Slide 53 — Privacy vs. Proactive Agent: Issues

**Contextual privacy**
Information flows that fit their context

**Always-on observation**
Screen, messages, calendar, location

**Bystander data**
Other people's messages and emails

**Sensitive inference**
Health, finances, etc..

**Unprompted disclosure**
Wrong action, wrong audience/recipient

**Prompt injection**

**Figure:** On the right, a dark-mode phone screenshot of a chat with a contact named "Muse" (a small cartoon figure as its avatar), with menu, call and gift icons at the top and an earlier, blurred message behind the header (only fragments such as "No need — it's al…" can be made out). Under the time "7:16 PM" is the message:

> Thanksgiving eve. Tomorrow's the first one without your dad, and I know this morning was spent with his remembrance. Just thinking of you tonight — I'm here if you need anything, and no rush on anything else.

https://x.com/LukeEure/status/2125793496699388180

## Slide 54 — Privacy vs. Proactive Agent: Mitigations

**Figure:** The six issues are listed on the left, a grey arrow points right, and a blue rounded panel lists the matching mitigations. The row "Minimal/on-device/local capture" is highlighted in a pink box with a dark red border.

| Issue | Mitigation |
| --- | --- |
| Contextual privacy | Contextual integrity check |
| Always-on observation | Minimal/on-device/local capture |
| Bystander data | Third-party redaction |
| Sensitive inference | Opt-in sensitive topics |
| Unprompted disclosure | Confirm before sharing |
| Prompt injection | Untrusted-content isolation |

## Slide 55 — On-device/Local Compute for Proactive Agent

![Slide 55 — On-device/Local Compute for Proactive Agent](../images/16-proactive-agents/slide-55.jpg)

**Qwen3.5-35B-A3B-FP8 on DGX Spark:** TTFT 2.8s, latency 7.5s

Meets Coco's real-time interaction requirement ✓

**Figure:** On the left, a green-bordered panel "On-device Deployment" in two parts.

- "Change-aware Frame Selection": six screen thumbnails in a row, marked from left to right kept (green check), dropped (grey cross), dropped, kept, dropped, kept. Under them is a curve of "MSE" against time $t$ with a dashed horizontal threshold $\tau$. Three peaks rise above $\tau$, under the three kept frames; the three small bumps under the dropped frames stay below it. Arrows go from the first kept frame to the second, labelled "click, Alt+F4, click", and from the second to the third, labelled "click, click file".
- "Observation-first Scheduling": a "Foreground" timeline with "Observe" blocks and a database icon labelled "Stable prefix", and a "Background" timeline on which "1 min idle" (clock icon) is followed by a "Revision" block, and "Sleep" (moon icon) by a long "Personalize" block. An "Observe" block sits inside the Personalize block, with an arrow labelled "Preempt" coming down to it from a foreground Observe.

**Figure:** On the right, two grouped bar charts sharing a legend: "Coco Deployment" (green) and "Naive Deployment" (grey). Each has two groups, "Qwen3.5-9B" on "RTX 5090" and "35B-A3B-FP8" on "DGX-Spark".

"TTFT (s) ↓", vertical axis 0 to 2:

| Deployment | Qwen3.5-9B, RTX 5090 | 35B-A3B-FP8, DGX-Spark |
| --- | --- | --- |
| Naive (grey) | 0.96 | 1.75 |
| Coco (green) | 0.55 | 0.94 |

"KV Cache Hit Rate (%) ↑", vertical axis 0 to 50:

| Deployment | Qwen3.5-9B, RTX 5090 | 35B-A3B-FP8, DGX-Spark |
| --- | --- | --- |
| Naive (grey) | 27.1 | 26.7 |
| Coco (green) | 45.2 | 45.2 |

Yijia Shao, Song Bian, Junxian Guo, Jindong Jiang, Zhen Dong, Huizi Mao, Diyi Yang, and Song Han. "Deep Personalization: Continuous Context Observation for Local Proactive Agents."

## Slide 56 — Deeper into the Agentic System Stack

![Slide 56 — Deeper into the Agentic System Stack](../images/16-proactive-agents/slide-56.jpg)

**Figure:** A system diagram. Two input boxes, "Inference Requests" (dark grey) and "Training Requests" (dark red), have arrows into "Execution Manager" (blue), which is joined to "Memory Manager" (teal) by a double-headed arrow labelled "Coordinate". A red arrow labelled "Switch Mode" goes down from the Execution Manager to "Runtime", and a red arrow labelled "Retain / Release" goes down from the Memory Manager to "GPU Memory". Both sit inside one large box with "GPUs" (two chip icons) at its left.

- Runtime holds "Inference" and "Training" side by side over "Optimized Kernels".
- GPU Memory holds "Model Weights", "KV Cache" and, in a dashed red outline, "Training State".
- To the right, "Host Memory" holds "Training State" (filled red); a double-headed red arrow labelled "Offload / Restore" joins it to the GPU box.

Under the Runtime a blue box reads "**Unified training and inference**: Fast switching between training and inference modes". Under GPU Memory a teal box reads "**Careful memory management**: Preserves each mode’s maximum supported model size".

One local GPU can both run the observer and keep training it on your feedback

https://nvlabs.github.io/deep-personalization/

## Slide 57 — Summary

Each line has a red check box.

- **Why proactive agents now**
- **Perceive: the always-on loop**: events, timers and screen observation
- **Model**: a user model (GUM) turns observations into propositions
- **Predict**: next actions are learnable, and more so for habitual users
- **Act: when to help, and how to judge it**: timing is the hard part
- **Privacy**: more context means better help and more exposure

## Slide 58 — Open Questions for Proactive Agent

Each question is marked with a thinking-face emoji.

- When is the right time for proactively interrupting?
- How do we know the help was useful?
- What should the agent keep, forget, or never use?
- How does it act safely?
- Are always-on agents affordable, and for whom?
- Whose agent is it? A platform's agent may carry certain incentives (e.g., engagement, purchases)
- Bystanders effect: the people in a user’s chats, calendar and screen are observed too.

**Figure:** On the right, an illustration of a woman, chin on hand, facing a smiling robot at a laptop. Around the robot is a dashed ring of icon bubbles: a bell and a clock; a chat bubble with a green check; a padlock and an eye; a raised hand and a toggle switch; an undo arrow and a pencil; a picture going into an archive box beside an eraser.

## Slide 59 — Congrats on finishing CS329Z

Congrats on finishing CS329Z : )

The text is set over a photograph of falling coloured confetti against a blue sky.
