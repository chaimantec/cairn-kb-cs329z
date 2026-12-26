---
title: Lecture 5 — Frameworks & Orchestration (slide deck)
lecture: 5
slides: 132
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture05.pdf
note: The deck prints no slide numbers. Slide N here is page N of the PDF.
figure_audit: 26 figure-, table- and code-heavy slides (14, 16, 27, 28, 32, 39, 44, 49, 50, 56, 58, 69, 70, 80, 86-88, 92, 98, 101, 102, 106, 111, 114, 121, 126) were checked against the PDF by an independent reader. All agreed. The other 11 slides with a rendered image (12, 17, 34, 47, 54, 55, 64, 74, 117, 119, 120) and five more (41, 61, 68, 71, 125) were checked later by an independent reader at 200 dpi with close-ups. All agreed. Values read off charts are approximate.
images: 27 slides have a rendered image, embedded under their heading. The other 105 are titles, dividers, logos, build steps, code already transcribed exactly, and calendar screenshots given as tables.
---

# Lecture 5 — Frameworks & Orchestration: slide-by-slide

Text, code and figures of every slide in [`lecture05.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf), transcribed from the deck. The deck prints no slide numbers, so slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted.

**Backup slides.** Slides 24–48, 60–75 and 100–117 are screenshots of the lecture notebook, prepared in case the live demo failed. The demo ran the same DSPy and LangGraph code, so these slides are the place to look up what was typed. The Temporal program was run and its web interface shown, but its code (101–115) was not walked through in class for lack of time. Code that runs off the edge of a screenshot is marked as cut off. The full notebook is at [cs329z/lecture5-frameworks](https://github.com/cs329z/lecture5-frameworks) (slide 8).

**Slides that build up.** 10–12, 14–16, 53–57 and 95–98 add one element at a time; the last of each group is complete, except that the captions on 54 and 55 are not repeated on 56 and 57. Slides 20, 79 and 91 are the landscape of slide 14 with a "you are here" marker.

**Printed slips.** Slide 50 credits its RLM figure to the ReAct paper's URL, the same one as slide 49. The timestamp on slide 41 ("before") is later than those on slides 40 and 43, because the cells were re-run.

**Companion pages:** [wiki page](../../wiki/05-frameworks-and-orchestration.md) · [transcript](../transcripts/05-frameworks-and-orchestration.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–8 | Announcements, what a framework abstracts, objectives |
| 9–18 | The three pillars, the framework landscape |
| 19–23 | DSPy: signatures, modules, optimizers |
| 24–28 | DSPy code: signatures |
| 29–34 | DSPy code: modules |
| 35–44 | DSPy code: data, metric, GEPA |
| 45–51 | DSPy code: ReAct and RLM agents; summary |
| 52–58 | LangGraph: state, nodes, edges |
| 59–77 | LangGraph code: graph, conditional edges, agent; recap |
| 78–89 | Agent harnesses: Mini SWE-Agent, OpenHands, Pi, OpenClaw, Meta-Harness |
| 90–98 | Orchestration: why, and the Temporal model |
| 99–117 | Temporal code: durable workflow, retries, timers |
| 118–122 | Observability: MLflow, LangSmith, Langfuse |
| 123–132 | Best practices, limits of frameworks, summary |

---

## Slide 1 — Frameworks & Orchestration

CS329Z: Engineering AI Agents

**Frameworks & Orchestration**

Diyi Yang, Michael Ryan, John Yang

Title slide with the Stanford logo (red block S with a green tree) at top right.

## Slide 2 — Announcements

- Project Proposal is due **Friday 10/9 at 11:59pm** on Gradescope!
  - Submit as a group, please do not submit the same proposal individually!
- Apply for Google Credits by this Friday! Enrolled students should have received an email from John.
  - You should already have access to OpenRouter credits courtesy of Laude!
- Homework 1 was released, due on **Friday October 30th at 11:59pm**.
  - Start early! It’s a new homework and it’s pretty long!

## Slide 3 — Quick Poll

Who in this room has used PyTorch?

"PyTorch" is shown as the PyTorch logo (an orange-red flame-like ring with a dot, followed by the word).

## Slide 4 — Abstractions in Frameworks

Two code screenshots side by side, each in a dark editor window.

Left, headed "Writing Backprop by hand":

```python
# Forward pass
pred = w * x + b
loss = np.mean((pred - y) ** 2)

# Backpropagation
d_pred = 2 * (pred - y) / y.size
d_w, d_b = np.sum(d_pred * x), np.sum(d_pred)

# Update
w, b = w - lr * d_w, b - lr * d_b
```

Right, headed "Writing Backprop with PyTorch":

```python
optimizer = torch.optim.SGD([w, b], lr=0.1)
optimizer.zero_grad()

# Forward pass
pred = w * x + b
loss = ((pred - y) ** 2).mean()

# Backpropagation
loss.backward()

# Update
optimizer.step()
```

## Slide 5 — (Abstractions versus system details)

Frameworks abstract away some of the underlying system details.

In the rest of the course you must implement/understand the **system details**.

The goal for today is to learn the **abstractions**.

"system details" and "abstractions" are in bold dark red.

## Slide 6 — Learning Objectives

- **Identify** common frameworks used in agentic system engineering.
- **Relate** the abstractions introduced by these frameworks back to the underlying system designs we have discussed in the course.
- **Assess** the usefulness of different tools for agent orchestration and reliability.

## Slide 7 — Lecture Overview

- What does it mean to “Engineer” Agents? (10 mins)
- Frameworks for Workflows and Programs (25 mins)
- Open Source Agent Harnesses (15 mins)
- Orchestration and Telemetry (15 mins)
- Best Practices and Challenges (15 mins)

## Slide 8 — Want to follow along with code today?

Code screenshot of terminal commands:

```bash
git clone https://github.com/cs329z/lecture5-frameworks.git
cd lecture5-frameworks
./setup.sh
```

This lecture notebook will use about \$1 or less of OpenRouter credits.

## Slide 9 — What does it mean to “Engineer” Agents?

Section divider. A progress bar along the bottom has five segments: “Engineer” Agents? (highlighted in dark red), Workflows, Agent Harnesses, Orchestration, Best Practices.

## Slide 10 — Three Pillars of AI Systems

Figure: three rounded boxes side by side, blue, green and red, each with a heading and a bulleted list.

| Data (blue) | System or Model (green) | Evaluation + Metric (red) |
| --- | --- | --- |
| Training Data | Language Model | Pass Rate |
| Rollouts | Compound AI System / Workflow | Exact Match |
| Demonstrations | Agentic System | LLM Judge |
| Human Feedback | … | Cost/Latency |
| … | | … |

## Slide 11 — Three Pillars of AI Systems (AI System)

Build step on slide 10: the Data and Evaluation + Metric boxes are faded out, leaving only the green "System or Model" box at full strength, and a dark red caption is added at the bottom: **AI System**.

## Slide 12 — Three Pillars of AI Systems (AI System Engineering)

![Slide 12 — Three Pillars of AI Systems (AI System Engineering)](../images/05-frameworks-and-orchestration/slide-12.png)

All three boxes are at full strength again, and the dark red caption at the bottom now reads **AI System Engineering**.

## Slide 13 — This Course

A two-column table of lecture topics, each cell coloured by pillar. Legend at right: green = System or Model, blue = Data, salmon = Evaluation + Metric, pink = Emerging Topics.

| Left column | Right column |
| --- | --- |
| Introduction — What Are Agentic Systems? (green) | LLMs for Builders (green) |
| Retrieval-Augmented Generation (RAG) (green) | Tool Use & Function Calling (green) |
| Frameworks & Orchestration (green) | Agent Design Patterns & Scaffolds (green) |
| Agent Memory Architectures (green) | Multi-Agent Systems (green) |
| Optimization (green) | What Data Do Agents Need? (blue) |
| Data Selection & Quality (blue) | Evaluation Fundamentals & Benchmark Design (salmon) |
| LLM-as-Judge & Evaluation Infrastructure (salmon) | Agent Safety & Guardrails (pink) |
| Coding & Software Agents (pink) | Proactive Agents (pink) |
| Frontiers & Open Problems (pink) | (empty) |

## Slide 14 — Framework Landscape

Figure: a long arrow pointing right, labelled "Spectrum of Control Flow (Agency)". Below it, a line with three dots, each with a description above and a name and example logos below.

| Position | Description above the dot | Name | Examples shown (with logos) |
| --- | --- | --- | --- |
| Left | Small part of a larger system | **Model** | OpenAI API, Anthropic API, LiteLLM, … |
| Middle | Logic and Orchestration Lies in the Program | **Workflow or Compound AI System** | DSPy, LangGraph, … |
| Right | Control flow is role of the AI Model | **Agent** | SWE-agent, OpenHands, … |

## Slide 15 — Framework Landscape (reliability and observability)

Build step on slide 14: the spectrum arrow and its label are replaced by a top row naming two cross-cutting concerns, with logos:

- **Reliability:** Temporal, …
- **Observability:** Langfuse, MLflow, …

A hand-drawn red rounded rectangle encloses the whole model–workflow–agent spectrum below that row, which sits outside the rectangle.

## Slide 16 — Framework Landscape (the lecture's three parts)

![Slide 16 — Framework Landscape (the lecture's three parts)](../images/05-frameworks-and-orchestration/slide-16.jpg)

Build step on slide 15: red hand-drawn boxes mark the parts of the lecture.

- **Part 1**: the middle column, Workflow or Compound AI System (DSPy, LangGraph).
- **Part 2**: the right column, Agent (SWE-agent, OpenHands).
- **Part 3**: the top row, Reliability and Observability (Temporal, Langfuse, MLflow).

The large rectangle from slide 15 around the whole spectrum, including the Model column, remains; the Model column has no part label.

## Slide 17 — Are these frameworks actually used?

![Slide 17 — Are these frameworks actually used?](../images/05-frameworks-and-orchestration/slide-17.jpg)

Screenshots. On the left, three GitHub repository headers, each marked "Public" with a "Starred" button and a star count:

| Repository | Stars |
| --- | --- |
| dspy (Stanford NLP avatar) | 38.5k |
| langgraph | 42.8k |
| temporal | 23.5k |

On the right, two dark-mode search results:

- URL `https://agentic-engineering-jobs.com/jobs/dspy/sa…` (truncated on the slide). Title "DSPy Developer Jobs in San Francisco". Text: "Build AI agents and RAG pipelines with DSPy at companies hiring in San Francisco. across 1,135 listings. a job →(1136 active listings) Turing \$260K - \$320K/ …". Buttons: Visit, Share, Save, Remove result, Feedback.
- Indeed, `https://www.indeed.com › q-langgraph-jobs`. Title "Now Hiring: 2000 Langgraph Jobs". Text: "**Browse 2610 Langgraph jobs**. New jobs posted today. build multi-agent conversational systems leveraging LangGraph, AutoGen, CrewAI, ADK, or similar frameworks." Footer: "Missing: ~~listings~~ | Show results with: listings".

## Slide 18 — Recap

- Engineering AI Systems requires three core components: Data, System, Evals.
- Agency spectrum for ai systems ranges from models ➡️ workflows ➡️ agents.
- There are frameworks for each level of the spectrum.
- Some frameworks are dedicated to improving the reliability and observability of agents.

## Slide 19 — Frameworks for Workflows and Programs

Section divider. Progress bar at the bottom with Workflows highlighted (segments: “Engineer” Agents?, Workflows, Agent Harnesses, Orchestration, Best Practices).

## Slide 20 — Framework Landscape (you are here: workflows)

The landscape diagram of slide 15 without the large rectangle: a red box now surrounds only the middle column (Workflow or Compound AI System: DSPy, LangGraph), with a red map pin labelled "YOU ARE HERE" beside it.

## Slide 21 — DSPy

The DSPy logo (four red interlocking puzzle pieces forming a square, followed by "DSPy"), filling the slide. No other text.

## Slide 22 — (DSPy's three abstractions)

Three stacked rounded boxes:

- **Signatures** *(What)*: Strictly define Inputs/Outputs to the Language Model.
- **Modules** *(How)*: Compose signatures and program logic into callable functions.
- **Optimizers**: Improve the prompts or weights of the program to maximize metrics.

"What" and "How" are in orange-red italics.

## Slide 23 — Live Programming Demo

A large red dot (like a recording light) followed by the words "Live Programming Demo".

## Slide 24 — Signatures

Section title slide: **Signatures**.

*Backup slide for the live demo.*

## Slide 25 — Signatures (string signature)

Notebook screenshot with the code and its output.

```python
# The simplest signatures are string signatures

signature = "message -> response"
chat = dspy.Predict(signature)

print(chat(message="Hello, how are you?").response)
```

Output:

```text
Hello! I’m doing well—thanks for asking. How are you today?
```

*Backup slide for the live demo.*

## Slide 26 — Signatures (sentiment classifier)

```python
# Signatures are great for structured input and output

sentiment_signature = "message -> sentiment"
sentiment_classifier = dspy.Predict(sentiment_signature)

print(sentiment_classifier(message="I am very happy today!").sentiment)
print(sentiment_classifier(message="I am very angry today!").sentiment)
print(sentiment_classifier(message="I am very confused today!").sentiment)
```

Output:

```text
positive
Negative
negative
```

Red annotation beside the output: "Not good that these are not following same format…"

*Backup slide for the live demo.*

## Slide 27 — Signatures (typed signature)

```python
# We can apply types
typed_signature = "message: str -> sentiment: " \
    "Literal['positive','negative','neutral'], confidence: float"
typed_sentiment_classifier = dspy.Predict(typed_signature)

print(typed_sentiment_classifier(message="I am very happy today!"))
print(typed_sentiment_classifier(message="I am very angry today!"))
print(typed_sentiment_classifier(message="I am very confused today!"))
```

The cell is marked as run in 0.1s. Output:

```text
Prediction(
    sentiment='positive',
    confidence=0.98
)
Prediction(
    sentiment='negative',
    confidence=0.9
)
Prediction(
    sentiment='negative',
    confidence=0.86
)
```

*Backup slide for the live demo.*

## Slide 28 — Signatures (Signature class)

Line 11 runs off the right edge of the screenshot, so its `desc` string is cut off after "duration of the event".

```python
# When your signature gets more complicated
#     you may want to use a Signature class
import datetime as dt

class ExtractEvent(dspy.Signature):
    """Extract event details from an email."""
    email: str = dspy.InputField()
    event_name: str | None = dspy.OutputField()
    date: dt.date | None = dspy.OutputField()
    start: dt.time | None = dspy.OutputField(desc="24-hour clock")
    duration_minutes: int | None = dspy.OutputField(desc="duration of the event

extract = dspy.Predict(ExtractEvent)
extract(email="We have a meeting scheduled for this Friday," \
                  " October 9th at 10 AM PST.")
```

The cell is marked as run in 0.8s. Output:

```text
Prediction(
    event_name='meeting',
    date=datetime.date(2026, 10, 9),
    start=datetime.time(10, 0),
    duration_minutes=None
)
```

*Backup slide for the live demo.*

## Slide 29 — Modules

Section title slide: **Modules**.

*Backup slide for the live demo.*

## Slide 30 — Modules (ChainOfThought)

```python
# Sometimes you may want a different inference
#      strategy than the default "Predict"

extract_cot = dspy.ChainOfThought(ExtractEvent)
extract_cot(email="We have a meeting scheduled for this Friday," \
                  " October 9th at 10 AM PST.")
```

Output (the `reasoning` line runs off the right edge of the screenshot):

```text
Prediction(
    reasoning='The email states there is a meeting “this Friday, October 9th at 10 AM PST.” So the event name is “
    event_name='meeting',
    date=datetime.date(2026, 10, 9),
    start=datetime.time(10, 0),
    duration_minutes=None
)
```

*Backup slide for the live demo.*

## Slide 31 — Modules (a second LLM call: PickEmoji)

```python
# A second, tiny LLM call we can compose with the first one

class PickEmoji(dspy.Signature):
    """Pick one emoji that best represents a calendar event."""
    event_name: str = dspy.InputField()
    emoji: str = dspy.OutputField(desc="exactly one emoji character")

pick_emoji = dspy.ChainOfThought(PickEmoji)
pick_emoji(event_name="Dentist")
```

The cell is marked as run in 0.8s. Output:

```text
Prediction(
    reasoning='A dentist appointment is a healthcare-related calendar event, so a dental-themed emoji fits best.',
    emoji='🦷'
)
```

*Backup slide for the live demo.*

## Slide 32 — Modules (composing a module with Python logic)

```python
# Modules are composable and can include python logic

class UpdateCalendarFromEmail(dspy.Module):
    def __init__(self):
        self.extract = dspy.ChainOfThought(ExtractEvent)   # LLM call 1
        self.pick_emoji = dspy.ChainOfThought(PickEmoji)   # LLM call 2

    def forward(self, email: str):
        details = self.extract(email=email)

        # Plain Python control flow: not every email contains an event.
        if details.event_name is None or details.date is None or details.start is None:
            return dspy.Prediction(event=None, status="no event found in email")

        emoji = self.pick_emoji(event_name=details.event_name).emoji
        event = tinycal.add_event(
            title=details.event_name,
            date=details.date,
            start=details.start,
            duration_minutes=details.duration_minutes,  # tinycal assumes 1 hour if None
            emoji=emoji,
        )
        return dspy.Prediction(event=event, status="added to calendar")
```

*Backup slide for the live demo.*

## Slide 33 — Modules (running the module)

```python
update_calendar = UpdateCalendarFromEmail()
print(update_calendar(email="We have a meeting scheduled for this Friday, October 9th at 10 AM PST."))
print(update_calendar(email="Thanks for sending the slides, they look great!"))
```

The cell is marked as run in 2.2s. Output (the `event` line runs off the right edge of the screenshot; 📅 is a calendar emoji):

```text
Prediction(
    event={'id': 'c5d03fe2', 'notes': '', 'emoji': '📅', 'title': 'meeting', 'date': '2026-10-09', 'start': '10:00'
    status='added to calendar'
)
Prediction(
    event=None,
    status='no event found in email'
)
```

*Backup slide for the live demo.*

## Slide 34 — Modules (the event in tinycal)

![Slide 34 — Modules (the event in tinycal)](../images/05-frameworks-and-orchestration/slide-34.png)

Screenshot of a week-view calendar app called **tinycal**: header with previous, Today and next buttons, the range "Oct 4 – Oct 10, 2026", a "live" indicator and a red "Clear" button. Seven day columns, Sun 4 to Sat 10. Every day reads "no events" except Fri 9, which holds one event card with a blue left edge: "10:00am – 11:00am", a calendar emoji and **Meeting**, with a × to remove it.

*Backup slide for the live demo.*

## Slide 35 — Optimizers

Section title slide: **Optimizers**.

*Backup slide for the live demo.*

## Slide 36 — Optimizers (the three pillars)

The three-pillar figure of slide 10 repeated under the title "Optimizers", all three boxes at full strength:

| Data (blue) | System or Model (green) | Evaluation + Metric (red) |
| --- | --- | --- |
| Training Data | Language Model | Pass Rate |
| Rollouts | Compound AI System / Workflow | Exact Match |
| Demonstrations | Agentic System | LLM Judge |
| Human Feedback | … | Cost/Latency |
| … | | … |

*Backup slide for the live demo.*

## Slide 37 — Optimizers: The Data

```python
# 1. The data: 50 realistic emails with gold labels (see data/emails.json)
import json, random

rows = json.load(open("data/emails.json"))
print(rows[0]["email"])
print("GOLD:", {k: v for k, v in rows[0].items() if k != "email"})
```

The cell is marked as run in 0.0s. Output (the first line reaches the right edge of the screenshot):

```text
Appointment reminder: haircut with Jesse on Wednesday, October 28, 2026 at 2:45pm. It will run for one hour.

The Cut Shop
GOLD: {'event_name': 'haircut', 'date': '2026-10-28', 'start': '14:45', 'duration_minutes': 60}
```

*Backup slide for the live demo.*

## Slide 38 — Optimizers: The Data (train and test split)

```python
# Turn them into dspy.Examples. Input: email. Labels: everything else.
examples = [dspy.Example(**row).with_inputs("email") for row in rows]
random.Random(0).shuffle(examples)
trainset, testset = examples[:30], examples[30:]
print(len(trainset), "train /", len(testset), "test")
```

The cell is marked as run in 0.0s. Output:

```text
30 train / 20 test
```

*Backup slide for the live demo.*

## Slide 39 — Optimizers: The Metric

Line 11 runs off the right edge of the screenshot and is cut off after `checks.items()`. The word "this" in the line 3 comment is highlighted by the editor.

```python
# 2. The metric: 1 if the date, start time, and duration ALL exactly match the gold label, else 0.
#    (event_name is free-form text, so we don't grade it.)
#    It also returns feedback text: GEPA shows this to the reflection model.
def event_metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    checks = {
        "date": str(pred.date) == gold.date,
        "start": str(pred.start)[:5] == gold.start,
        "duration_minutes": pred.duration_minutes == gold.duration_minutes,
    }
    score = float(all(checks.values()))
    wrong = [f"{k}: expected {getattr(gold, k)!r}, got {getattr(pred, k)!r}" for k, ok in checks.items()
    feedback = "All fields correct." if not wrong else "Wrong -> " + "; ".join(wrong)
    return dspy.Prediction(score=score, feedback=feedback)

evaluate = dspy.Evaluate(devset=testset, metric=event_metric, num_threads=8, display_progress=True)
```

The cell is marked as run in 0.0s.

*Backup slide for the live demo.*

## Slide 40 — Optimizers (sanity check with the big model)

```python
# Sanity check: our big model (gpt-5.4-nano) should ace this
extract_big = dspy.Predict(ExtractEvent)   # uses dspy_llm (gpt-5.4-nano), the default LM
evaluate(extract_big)
```

The cell is marked as run in 0.7s. Output:

```text
Average Metric: 20.00 / 20 (100.0%): 100%|██████████| 20/20 [00:00<00:00, 30.63it/s]
2026/10/03 22:30:20 INFO dspy.evaluate.evaluate: Average Metric: 20.0 / 20 (100.0%)

EvaluationResult(score=100.0, results=<list of 20 results>)
```

*Backup slide for the live demo.*

## Slide 41 — Optimizers (the small model before optimization)

Line 2 runs off the right edge of the screenshot, cut off at the value of `temperature` (only "0." shows). The editor highlights the name `extract_small` in lines 4, 5 and 8.

```python
# 3. The small model: Gemma 3 12B.
small_lm = dspy.LM("openrouter/google/gemma-3-12b-it", api_key=OPENROUTER_API_KEY, max_tokens=1024, temperature=0.

extract_small = dspy.Predict(ExtractEvent)   # same signature...
extract_small.set_lm(small_lm)               # ...but this predictor uses the small model

# 4. Score the small model BEFORE optimization
before = evaluate(extract_small)
```

The cell is marked as run in 0.1s. Output:

```text
Average Metric: 11.00 / 20 (55.0%): 100%|██████████| 20/20 [00:00<00:00, 328.14it/s]
2026/10/03 22:45:14 INFO dspy.evaluate.evaluate: Average Metric: 11.0 / 20 (55.0%)
```

*Backup slide for the live demo.*

## Slide 42 — Optimizers (optimizing with GEPA)

```python
# 5. Optimize with GEPA on a small budget (100 metric calls, ~3 minutes).
#    The big model (dspy_llm) reflects on the small model's mistakes; the small model is what gets tuned.
gepa = dspy.GEPA(metric=event_metric, max_metric_calls=100, reflection_lm=dspy_llm, num_threads=8)
extract_optimized = gepa.compile(extract_small, trainset=trainset)
```

The cell is marked as run in 1.5s. No output is shown.

*Backup slide for the live demo.*

## Slide 43 — Optimizers (the small model after optimization)

```python
# 6. Score the small model AFTER optimization
after = evaluate(extract_optimized)
print(f"small model before: {before.score:.1f}%   after: {after.score:.1f}%")
```

The cell is marked as run in 0.2s. Output:

```text
Average Metric: 20.00 / 20 (100.0%): 100%|██████████| 20/20 [00:00<00:00, 103.08it/s]
2026/10/03 22:30:22 INFO dspy.evaluate.evaluate: Average Metric: 20.0 / 20 (100.0%)

small model before: 55.0%   after: 100.0%
```

*Backup slide for the live demo.*

## Slide 44 — Optimizers (the instructions GEPA wrote)

```python
# The only thing GEPA changed is the instructions text:
print(extract_optimized.signature.instructions)
```

The cell is marked as run in 0.0s. Output, the optimized prompt. Several lines run off the right edge of the screenshot (marked here with "[cut off]"), and the text continues below the bottom of the screenshot.

```text
You are given an email (plain text). Your job is to extract a single calendar event from the email and output structured [cut off]

Input format:
- A single message body as text (may include greetings, signatures, multiple sentences, and sometimes an “appointment rem [cut off]
- The event details may appear as:
  - Event name/description (e.g., “Phone Interview”, “Q3 budget review”, “haircut with Jesse”)
  - Date in natural language (e.g., “5 November 2026”, “Nov 3, 2026”, “Wednesday, October 28, 2026”)
  - Start time in natural language (e.g., “10:00 AM”, “11:00”, “2:45pm”, sometimes without timezone)
  - Duration (e.g., “45 minutes”, “about 30 minutes”, “run for one hour”)
  - Sometimes timezone is not mentioned; if absent, use UTC (+00:00) for outputs that include a timezone.

Output format (always produce these fields):
- event_name: short event title/summary extracted from the email (prefer the main activity/meeting type, not the sender n [cut off]
- date: ISO date in YYYY-MM-DD
- start: ISO time in HH:MM:SS with timezone if available/assumed:
  - If no timezone is mentioned, output start as HH:MM:SS+00:00 (i.e., UTC)
  - If the email includes a timezone, reflect it if present in the original text; otherwise follow the UTC rule
- duration_minutes: integer number of minutes if the email specifies it; otherwise output null/None (but only when truly [cut off]

Extraction rules and pitfalls (must follow):
```

*Backup slide for the live demo.*

## Slide 45 — Agents

Section title slide: **Agents**.

*Backup slide for the live demo.*

## Slide 46 — Agents (a ReAct agent in DSPy)

```python
# An agent in one line.  Specify the inputs/outputs and the tools it can use.
agent = dspy.ReAct("request -> summary", tools=tinycal.TOOLS)

result = agent(request="Schedule a 30-minute coffee with John on Oct 7, 2026 in the afternoon after my lectures, "
                       "and put a book emoji on every one of my lectures for that same week.")
print(result.summary)
```

The cell is marked as run in 8.3s. Output:

```text
- Added 📚 to lectures:
  - CS329Z Lecture — Oct 5, 2026, 13:30–14:50
  - CS329Z Lecture — Oct 7, 2026, 13:30–14:50
- Scheduled:
  - Coffee with John — Oct 7, 2026, 15:00–15:30 (☕)
```

*Backup slide for the live demo.*

## Slide 47 — Agents (the agent's changes in tinycal)

![Slide 47 — Agents (the agent's changes in tinycal)](../images/05-frameworks-and-orchestration/slide-47.jpg)

Screenshot of the **tinycal** week view, "Oct 4 – Oct 10, 2026". Sun 4 is highlighted in blue and has no events. Events:

- Mon 5: "1:30pm – 2:50pm", 📚 **CS329Z Lecture**
- Wed 7: "1:30pm – 2:50pm", 📚 **CS329Z Lecture**; and "3:00pm – 3:30pm", ☕ **Coffee with John**
- Fri 9: "10:00am – 11:00am", 📅 **meeting**

Tue 6, Thu 8 and Sat 10 have no events.

*Backup slide for the live demo.*

## Slide 48 — Agents (a recursive language model in DSPy)

```python
# RLMs are able to handle long context prompts
rows = json.load(open("data/emails.json"))
inbox = "\n\n=====\n\n".join(row["email"] for row in rows)

rlm = dspy.RLM("inbox, question -> event_names: list[str], dates: list[str]", max_iters=8)
result = rlm(inbox=inbox, question="Which events are held in the Gates building, and on what dates?")
print(result.event_names)
print(result.dates)
```

The cell is marked as run in 9.1s. Output:

```text
['The thesis defense for Wei Zhang']
['Monday, December 7, 2026']
```

*Backup slide for the live demo.*

## Slide 49 — React

![Slide 49 — React](../images/05-frameworks-and-orchestration/slide-49.jpg)

Figure: an example trace in a box titled "(1d) ReAct (Reason + Act)", with a green check mark at bottom right. Action names (Search, Finish) are in blue bold; green highlighting marks the facts carried from one step into the next.

> **Thought 1:** I need to search Apple Remote and find the program it was originally designed to interact with.
> **Act 1:** Search[Apple Remote]
> **Obs 1:** The Apple Remote is a remote control introduced in October 2005 by Apple … originally designed to control the Front Row media center program …
>
> **Thought 2:** Apple Remote was originally designed to control the Front Row media center program. I need to search Front Row next and find what other device can control it.
> **Act 2:** Search[Front Row]
> **Obs 2:** Could not find [Front Row]. Similar: ['Front Row Seat to Earth', 'Front Row Motorsports',' Front Row (software)', …]
>
> **Thought 3:** Front Row is not found. I need to search Front Row (software).
> **Act 3:** Search[Front Row (software)]
> **Obs 3:** Front Row is a discontinued media center software …
>
> **Thought 4:** Front Row (software) is controlled by an Apple Remote or the keyboard function keys. So the answer is keyboard function keys.
> **Act 4:** Finish[keyboard function keys]

Highlighted in green: "Front Row media center" (Obs 1), "Front Row" (Thought 2), "Front Row (software)" (Obs 2, Thought 3, Act 3), the first sentence of Thought 4, and "keyboard function keys" (Act 4).

Image Credit: https://arxiv.org/pdf/2210.03629

## Slide 50 — RLM

![Slide 50 — RLM](../images/05-frameworks-and-orchestration/slide-50.jpg)

Figure: diagram of a recursive language model.

- A large orange box, **RLM (root / depth=0)**, holds a **Language Model (LM)** box at the top and a green box below it, **Environment** $\mathcal{E}$ (with the Python logo).
- Inside the environment, a **Prompt** card reads "You are reading an extremely long book. Can you list out all which items that were made before the Great…". A downward arrow, "prompt loaded as **variable**", leads into a dark code panel. A dashed red arrow from the prompt up to the LM is crossed out with a red X: the prompt is not fed to the model directly.
- Two solid arrows link the LM and the code panel, one down (LM to panel) and one up (panel to LM).
- The code panel shows notebook cells:

```text
In[1]:  print(prompt[:100])
Out[1]: You are reading an extremely long book. Can you list out all items that
        were made before the Great Catastrophe?\n\n**Chapter 1**.\n Bob found
        solace in walking through the forest. It was a strange time, rife with...
In[2]:  part1, part2 = prompt.split("Chapter 2")
        pre_cata = llm_query(f"In Chapter 1, find... {part1}. ")
        post_cata = llm_query(f"Look for the... {part2}.")
        ⋮
In[N]:  print(FINAL_ANSWER)
Out[N]: From chapter 1, Bob was the only character that was noted to be alive
        and carrying a flask before the Great Catastrophe. In chapter 3, Alice
        uncovers a ring belonging to the fallen King Herod, and later...
```

- To the right are two smaller orange boxes, each **RLM (depth=1)** with a Prompt card and an arrow down to its own Language Model (LM). Arrows run both ways between the code panel and each box: the call goes out and a **Sub-Response** comes back.
  - Upper: prompt "In Chapter 1, find all items that are listed to belong to people with…"; sub-response "The silver flask…".
  - Lower: prompt "Look for the items in these sections that explicitly say they were found…"; sub-response "Herod’s ring…".
- An arrow leads from the bottom of the root box to a pink **Final Response** card: "From chapter 1, Bob was the only character that was noted to be alive and carrying a flask before the Great Catastrophe. In chapter 3, Alice uncovers a ring belonging to the fallen King Herod, and later in chapter 5, Alice finds…"

Image Credit: https://arxiv.org/pdf/2210.03629 (the same URL as printed on slide 49).

## Slide 51 — DSPy Summary

- Signatures define input/output contracts
- Modules compose and specify how the signature contract should be fulfilled
  - dspy.Predict, dspy.ChainOfThought, dspy.BestOfN, …
- Optimizers can improve the prompts/weights of a program given data and a metric.
- DSPy has built in modules to enable agents to fulfill the signature.
  - dspy.ReAct, dspy.RLM

## Slide 52 — LangGraph

The LangGraph logo (a dark green pill holding a green parrot and a small graph of four connected nodes, above the word "LangGraph"), filling the slide. No other text.

## Slide 53 — Outline of a LangGraph Workflow (State)

A blue box at the top: "The **State** is a shared workspace for the graph. You can think of it as an object that the graph will modify." A two-headed arrow joins it to a large empty rounded rectangle below, which stands for the graph.

## Slide 54 — Outline of a LangGraph Workflow (Start and End)

![Slide 54 — Outline of a LangGraph Workflow (Start and End)](../images/05-frameworks-and-orchestration/slide-54.png)

Build step on slide 53: two black circular nodes are added inside the graph, **Start** at the left and **End** at the right, with the text "Every Graph needs a Start and End Node".

## Slide 55 — Outline of a LangGraph Workflow (Nodes)

![Slide 55 — Outline of a LangGraph Workflow (Nodes)](../images/05-frameworks-and-orchestration/slide-55.png)

Build step: three red circular nodes appear between Start and End (two on the left, one above the other, and one upper right). A red two-headed arrow joins each of them to the State box. Caption in red: "Nodes are functions that read and write to/from the shared state".

## Slide 56 — Outline of a LangGraph Workflow (Edges)

![Slide 56 — Outline of a LangGraph Workflow (Edges)](../images/05-frameworks-and-orchestration/slide-56.png)

Build step: the arrows from the nodes to the State are gone and edges between the nodes are drawn, without arrowheads. Captions: "Edges Define Control Flow" and "Some Edges are Conditional" (the word "Conditional" has a dashed underline, matching the dashed edges).

- Solid edges: Start to the upper-left node; Start to the lower-left node; upper-left to upper-right node; upper-right node to End.
- Dashed (conditional) edges: lower-left node to upper-right node; lower-left node to End.

## Slide 57 — Outline of a LangGraph Workflow (complete graph)

The finished graph of slide 56 without the captions: State box, Start, three nodes, End, four solid and two dashed edges.

## Slide 58 — Outline of a LangGraph Agent

![Slide 58 — Outline of a LangGraph Agent](../images/05-frameworks-and-orchestration/slide-58.png)

The blue box now reads "The **State** (can be message history)", joined by a two-headed arrow to the graph. Inside the graph:

- A solid edge (no arrowhead) from **Start** to a red **LLM** node.
- A curved dashed arrow from **LLM** down to a red **Tools** node, and a curved dashed arrow from **Tools** back up to **LLM**, forming a loop.
- A dashed arrow from **LLM** to **End**.

## Slide 59 — Live Programming Demo

A large red dot followed by the words "Live Programming Demo".

## Slide 60 — Building the Graph

Section title slide: **Building the Graph**.

*Backup slide for the live demo.*

## Slide 61 — Structured I/O

Line 7 runs off the right edge of the screenshot, so its `description` string is cut off after "'Meeting'.".

```python
# Structured Output is Possible in LangGraph too.

from pydantic import BaseModel, Field

class ExtractEvent(BaseModel):
    """Extract event details from an email."""
    event_name: str | None = Field(description="short title for the event, e.g. 'Dentist' or 'Meeting'.
    date: dt.date | None
    start: dt.time | None = Field(description="24-hour clock")
    duration_minutes: int | None = Field(description="duration of the event in minutes, if known")

extract_llm = langchain_llm.with_structured_output(ExtractEvent)
```

The cell is marked as run in 0.0s.

*Backup slide for the live demo.*

## Slide 62 — State

The word `None` in line 6 is highlighted by the editor.

```python
# First we define the state
from typing import TypedDict

class State(TypedDict):
    email: str
    details: ExtractEvent | None
```

The cell is marked as run in 0.0s.

*Backup slide for the live demo.*

## Slide 63 — Node

```python
# Next: a node that reads the state, performs some computation,
#       and returns the part you changed
def extract(state: State):
    return {"details": extract_llm.invoke(state["email"])}
```

The cell is marked as run in 0.0s.

*Backup slide for the live demo.*

## Slide 64 — Graph (building and compiling)

![Slide 64 — Graph (building and compiling)](../images/05-frameworks-and-orchestration/slide-64.jpg)

```python
from langgraph.graph import StateGraph, START, END

# Build the Graph
builder = StateGraph(State)
builder.add_node("extract", extract)
builder.add_edge(START, "extract")
builder.add_edge("extract", END)
graph = builder.compile()
```

The cell is marked as run in 0.1s.

Figure beside the code: a vertical graph with three nodes and downward arrows, `__start__` (rounded, white) to `extract` (rectangle, pale lilac) to `__end__` (rounded, darker lilac).

*Backup slide for the live demo.*

## Slide 65 — Graph (invoking it)

```python
# Invoke the graph
graph.invoke({"email": "We have a meeting scheduled for this Friday, October 9th at 10 AM PST."})
```

The cell is marked as run in 0.0s. Output (the `details` line runs off the right edge of the screenshot):

```text
{'email': 'We have a meeting scheduled for this Friday, October 9th at 10 AM PST.',
 'details': ExtractEvent(event_name='Meeting', date=datetime.date(2026, 10, 9), start=datetime.time(10, 0, tzinfo=TzInfo(0)),
```

*Backup slide for the live demo.*

## Slide 66 — Conditional Edges and Workflows

Section title slide: **Conditional Edges and Workflows**.

*Backup slide for the live demo.*

## Slide 67 — State

*Backup slide for the live demo.*

Screenshot of a notebook code cell (green check, 0.0s):

```python
# Define the State
class CalendarState(State):
    emoji: str
    status: str
```

## Slide 68 — Nodes

*Backup slide for the live demo.*

```python
# Create Nodes
def pick_emoji(state: CalendarState):
    reply = langchain_llm.invoke(f"Reply with exactly one emoji character, nothing else, for a calendar event ca
    return {"emoji": reply.text.strip()}

def add_to_calendar(state: CalendarState):
    d = state["details"]
    tinycal.add_event(d.event_name, d.date, d.start, duration_minutes=d.duration_minutes, emoji=state["emoji"])
    return {"status": "added to calendar"}
```

Line 3 is cut off at the right edge of the screenshot after "for a calendar event ca"; the rest of the prompt string is not on the slide.

## Slide 69 — Conditional Edge

*Backup slide for the live demo.*

```python
# Create a Conditional Edge
from typing import Literal

def route(state: CalendarState) -> Literal["pick_emoji", "__end__"]:   # plain Python decides where to go next
    d = state["details"]
    return "pick_emoji" if d.event_name and d.date and d.start else END
```

The cell shows a green check, 0.0s. The comment on the `def route` line reaches the right edge of the screenshot; "next" is the last visible word.

## Slide 70 — Graph

![Slide 70 — Graph](../images/05-frameworks-and-orchestration/slide-70.jpg)

*Backup slide for the live demo.*

```python
# Build the graph
builder = StateGraph(CalendarState)
builder.add_node("extract", extract)
builder.add_node("pick_emoji", pick_emoji)
builder.add_node("add_to_calendar", add_to_calendar)

builder.add_edge(START, "extract")
builder.add_conditional_edges("extract", route)
builder.add_edge("pick_emoji", "add_to_calendar")
builder.add_edge("add_to_calendar", END)

update_calendar = builder.compile()
```

The cell shows a green check, 0.0s.

Diagram at the right of the compiled graph, top to bottom. Nodes: `__start__` (white pill), `extract`, `pick_emoji`, `add_to_calendar` (lavender boxes), `__end__` (darker purple pill). A solid arrow goes from `__start__` to `extract`. Two dotted arrows leave `extract`: one to `pick_emoji`, and one that bypasses the other nodes and goes straight to `__end__`. Solid arrows go from `pick_emoji` to `add_to_calendar` and from `add_to_calendar` to `__end__`.

## Slide 71 — Graph

*Backup slide for the live demo.*

Two notebook cells with their printed output.

First call (green check, 1.7s):

```python
update_calendar.invoke({"email":"Dentist Appointment Confirmed, Wedndesday October 7th at 11am."})
```

```text
{'email': 'Dentist Appointment Confirmed, Wedndesday October 7th at 11am.',
 'details': ExtractEvent(event_name='Dentist Appointment', date=datetime.date(2026, 10, 7), start=datetime.time(11,
 'emoji': '🦷',
 'status': 'added to calendar'}
```

The `'details'` line is cut off at the right edge after `datetime.time(11,`. "Wedndesday" is spelled that way on the slide.

Second call (green check, 0.0s):

```python
update_calendar.invoke({"email":"CS329Z Open Router Credits have arrived!  Please check your inbox."})
```

```text
{'email': 'CS329Z Open Router Credits have arrived!  Please check your inbox.',
 'details': ExtractEvent(event_name=None, date=None, start=None, duration_minutes=None)}
```

The second output has no `emoji` or `status` key.

## Slide 72 — Graph

*Backup slide for the live demo.*

Screenshot of the "tinycal" web calendar: a header with the name, previous, "Today" and next buttons, the range "Oct 4 – Oct 10, 2026", a "live" label and a red "Clear" button. Seven day columns follow; Sun 4 is highlighted in blue.

| Day | Events |
| --- | --- |
| Sun 4 | no events |
| Mon 5 | 1:30pm – 2:50pm, 📚 CS329Z Lecture |
| Tue 6 | no events |
| Wed 7 | 11:00am – 12:00pm, 🦷 Dentist Appointment; 1:30pm – 2:50pm, 📚 CS329Z Lecture; 3:00pm – 3:30pm, ☕ Coffee with John |
| Thu 8 | no events |
| Fri 9 | 10:00am – 11:00am, 📅 meeting |
| Sat 10 | no events |

## Slide 73 — Agents

*Backup slide for the live demo.*

Section divider titled "Agents".

## Slide 74 — Agents

![Slide 74 — Agents](../images/05-frameworks-and-orchestration/slide-74.jpg)

*Backup slide for the live demo.*

```python
# Similar to DSPy we can make an agent in two lines
from langchain.agents import create_agent
langchain_cal_agent = create_agent(langchain_llm, tools=tinycal.TOOLS)
```

The cell shows a green check, 0.1s.

Diagram at the right of the agent's graph. Nodes: `__start__` (white pill), `model` and `tools` (lavender boxes), `__end__` (darker purple pill). A solid arrow goes from `__start__` to `model`. Dotted arrows go from `model` to `__end__`, from `model` to `tools`, and from `tools` back to `model`, which forms a loop between `model` and `tools`.

## Slide 75 — Agents

*Backup slide for the live demo.*

```python
langchain_cal_agent.invoke({"messages": [("user", "Please move my coffee with John on Oct 7th to be 30 minutes later")]})
```

The cell shows a green check, 2.7s. No printed output is shown.

Below it, the tinycal week view for Oct 4 – Oct 10, 2026, as on slide 72 with one change: "☕ Coffee with John" on Wed 7 is now at 3:30pm – 4:00pm (it was 3:00pm – 3:30pm).

## Slide 76 — LangGraph Summary

- LangGraph operates on shared state over a Graph
- Nodes read and write to the state
- Edges define the control flow between the nodes
- Some edges can be conditional (to enable branching workflows)
- LangGraph has built-in tooling to create agents `create_agent`

## Slide 77 — Recap

- **Workflows compose model calls, tools, and program logic** into a larger AI system.
- **Frameworks expose different abstractions**: DSPy uses signatures and modules; LangGraph uses state, nodes, and edges.
- **We design the control flow** and choose where the model makes decisions.
- **Improvement requires data and evaluation**. DSPy makes this explicit through optimizers.

Column of framework logos at the right, top to bottom: DSPy (red jigsaw-puzzle square), LangGraph (dark green pill with a green parrot and a small node graph), LlamaIndex (pastel gradient llama), CrewAI (white and red script lettering on dark brown), followed by "…".

## Slide 78 — Open Source Agent Harnesses

Section divider. A progress bar along the bottom has five segments: “Engineer” Agents?, Workflows, Agent Harnesses (highlighted in dark red), Orchestration, Best Practices.

## Slide 79 — Framework Landscape

**Reliability:** Temporal, …

**Observability:** Langfuse, mlflow, …

Figure: a horizontal line with three points, each with a note above it and a name and example logos below it.

| Position | Note above | Name | Examples below |
| --- | --- | --- | --- |
| Left | Small part of a larger system | Model | OpenAI API, Anthropic API, LiteLLM, … |
| Middle | Logic and Orchestration Lies in the Program | Workflow or Compound AI System | DSPy, LangGraph, … |
| Right | Control flow is role of the AI Model | Agent | SWE-agent, OpenHands, … |

The right-hand (Agent) column is enclosed in a hand-drawn dashed red box, and a red map pin reading "YOU ARE HERE" sits just left of it.

## Slide 80 — What is an Agent Harness?

![Slide 80 — What is an Agent Harness?](../images/05-frameworks-and-orchestration/slide-80.jpg)

Block diagram. A hand-drawn red outline encloses everything on the agent side:

- **Planning & Reasoning** (blue) and **Memory** (green), each with an arrow down into **LLM Core**.
- **LLM Core** (peach), with an arrow down to **Tools**.
- **Tools** (light blue): *Retrieval, Calculator, Code, Search, Read/Write Memory…*, with an arrow down to the actions box.
- **Agent actions:** *tool call, interaction, response to users* (purple).

Outside the outline, on the right, is a pink box **Environment (external world)**: *Desktop OS, Web browser, Mobile apps, Games, Databases, etc*. An arrow labelled "observe" points from the environment into the outlined agent, and an arrow labelled "act" points from the outlined agent to the environment.

**Image Credit**: CS329Z Lecture 1 Introduction — What Are Agentic Systems?

## Slide 81 — What differentiates Agent Harnesses?

- **Building an agent involves design choices**: tools, memory, context management, and execution.
- **Different harnesses make different tradeoffs** to suit their tasks and operating environments.
- **A good harness balances task success, cost, latency, and user control**. The right balance depends on the use case.

## Slide 82 — Mini SWE-Agent

Logo: "mini SWE-agent", a hand reaching out of a monitor to type on a keyboard.

- **Does not have any tools other than bash**
- **Has a completely linear history** — every step of the agent just appends to the messages and that's it.
- **Executes actions with subprocess.run** — every action is completely independent (as opposed to keeping a stateful shell session running)

## Slide 83 — Open Hands

Logo: OpenHands, two raised yellow hands.

- **Stores every step as an event** — one JSON file per event on disk, and the messages sent to the model are rebuilt from them each step.
- **Keeps a persistent terminal** — a tmux session, so cd, environment variables and virtualenvs carry over between commands
- **Stops itself when it is stuck** — a detector ends the run after 4 repeats of the same action and result.

## Slide 84 — Pi Agent

Logo: a blocky white "Pi" mark on a black rounded square.

- **Has only four tools** — read, write, edit, and bash, with a system prompt under 1,000 tokens.
- **No permission system** — it runs with whatever permissions you launched with.
- **Stores history as a tree, not a list** — you can go back to an earlier message and branch from there
- **Deliberately Simple** — there is no plan mode and no sub-agent tool

## Slide 85 — Open Claw

Logo: OpenClaw, a round red creature with antennae and claws.

- **Wakes itself up every 30 minutes** — a heartbeat turn runs on a schedule, and the agent replies NO_REPLY to stay silent.
- **Runs as one long-lived Gateway** — a single process owns all the chat channels.
- **Builds its identity from Markdown files** — AGENTS.md, SOUL.md, IDENTITY.md, USER.md and MEMORY.md are injected into the system prompt
- **Stores memories every night** — at 3 AM a background job reads through the day's notes and moves the parts worth keeping into MEMORY.md

## Slide 86 — The Harness can make a big difference

![Slide 86 — The Harness can make a big difference](../images/05-frameworks-and-orchestration/slide-86.jpg)

Chart titled **Terminal-Bench 2 — Impact of harnesses on the same model**. Horizontal bar charts in two panels: "Cost per rollout (\$)", axis \$0 to \$1.6, and "Success rate (%)", axis 0% to 100%. Four model groups, each with three harness bars: Pi (grey), Codex (purple) and Claude Code (orange). Every bar has an error bar. The values are printed on the bars. A green outline marks the best harness in each group and panel (lowest cost, highest success rate); it is marked "(best)" below.

| Model | Harness | Cost per rollout | Success rate |
| --- | --- | --- | --- |
| Claude Fable 5 | Pi | \$1.08 | 71.1% |
| Claude Fable 5 | Codex | \$0.98 (best) | 72.2% |
| Claude Fable 5 | Claude Code | \$1.55 | 75.6% (best) |
| Claude Opus 4.8 | Pi | \$0.76 (best) | 72.2% (best) |
| Claude Opus 4.8 | Codex | \$0.85 | 72.2% (best) |
| Claude Opus 4.8 | Claude Code | \$0.90 | 68.9% |
| Claude Sonnet 4.6 | Pi | \$0.61 | 65.6% (best) |
| Claude Sonnet 4.6 | Codex | \$0.55 (best) | 63.3% |
| Claude Sonnet 4.6 | Claude Code | \$0.67 | 62.2% |
| Claude Haiku 4.5 | Pi | \$0.25 | 47.8% (best) |
| Claude Haiku 4.5 | Codex | \$0.21 (best) | 31.1% |
| Claude Haiku 4.5 | Claude Code | \$0.25 | 41.1% |

**Image Credit**: https://arena.ai/blog/coding-agents-harness-tax

## Slide 87 — Meta-Harness

![Slide 87 — Meta-Harness](../images/05-frameworks-and-orchestration/slide-87.jpg)

Diagram of a loop in three numbered steps:

1. A "Filesystem w/ All Experience" (a root folder `/` with subfolders 1, 2, … and a newest one) has an arrow to an empty "Harness" frame, labelled "Propose Harness Code". An orange agent icon on the arrow thinks "Maximize" beside a score gauge.
2. A "Harness+LLM" (the same frame holding a neural network with a snowflake) and a "Tasks" database join in an arrow labelled "Evaluate" that points down to a new folder. The folder holds "Proposed Code", "Reasoning Traces" and "Eval Score".
3. An arrow runs from that folder back to the newest subfolder of the filesystem, labelled "Store *all* Logs to Filesystem".

Caption: "Figure 2: **Meta-Harness search loop.** **(1)** An agent reads a filesystem containing all prior candidates' source code, execution traces, and scores, and proposes a new harness. **(2)** We evaluate the proposed harness on evaluation tasks. **(3)** All logs (proposed code, reasoning traces, evaluation scores) are stored in the filesystem in a new directory, and the loop repeats."

**Image Credit**: https://arxiv.org/pdf/2603.28052

## Slide 88 — Meta-Harness

![Slide 88 — Meta-Harness](../images/05-frameworks-and-orchestration/slide-88.jpg)

Two charts.

**Left: "Harness Optimizer Search Progress"**, a step-like line chart. x-axis "Harness Evaluations", 0 to 40; y-axis "Best Performance (%)", ticks 30 to 55. All three lines start at about 33% at 0. Values below are approximate.

- Meta-Harness (thick red-orange): about 55 at 10 and 20, about 57 at 30 and at its end (just before 40). It jumps to about 49.5 at 5, reaches 55 at 8 and steps to about 57 at 26.
- TTT-Discover (cyan): about 41.5 at 10, 45.5 at 20, 30 and 40.
- OpenEvolve (dark blue): about 40 at 10, 40.5 at 20, 42 at 30, 43.5 at 40.
- Dashed horizontal reference lines: ACE about 41, Few-shot about 36, Zero-shot about 33.

**Right: "TerminalBench-2 Harness Performance"**, a bar chart. y-axis "Pass Rate (%)", starting at 20, ticks to 40. Legend: dark blue "Human-written", red-orange "Model-optimized (ours)".

| Harness | Pass rate (%) | Type |
| --- | --- | --- |
| Meta-Harness (ours) | 37.6 | Model-optimized |
| Goose | 35.5 | Human-written |
| Terminus-KIRA | 33.7 | Human-written |
| Mini-SWE-Agent | 29.8 | Human-written |
| Terminus-2 | 28.3 | Human-written |
| Claude Code | 27.5 | Human-written |

Caption: "Figure 1: **(Left)** On text classification, Meta-Harness outperforms the best prior hand-designed harnesses (ACE) and existing text optimizers (TTT-Discover, OpenEvolve), matching the next-best method's final accuracy after just 4 evaluations. **(Right)** On TerminalBench-2, Meta-Harness outperforms all reported `Claude Haiku 4.5` harnesses."

**Image Credit**: https://arxiv.org/pdf/2603.28052

## Slide 89 — Bringing it together

- **There is no one way to build an agent.**
- In this course you will be experimenting with all of these design decisions.
- Perhaps you can build the next popular agent harness :D

## Slide 90 — Orchestration and Telemetry

Section divider. The bottom progress bar (“Engineer” Agents?, Workflows, Agent Harnesses, Orchestration, Best Practices) has Orchestration highlighted in dark red.

## Slide 91 — Framework Landscape

The same figure as slide 79 with the emphasis moved: the hand-drawn dashed red outline now encircles the top row (**Reliability:** Temporal, … and **Observability:** Langfuse, mlflow, …) instead of the Agent column, and the "YOU ARE HERE" pin has moved to the top right, above that row.

## Slide 92 — Why is orchestration/telemetry needed?

![Slide 92 — Why is orchestration/telemetry needed?](../images/05-frameworks-and-orchestration/slide-92.jpg)

Screenshot of a METR chart titled "Length of software tasks that different LLMs can complete 50% of the time". x-axis: "LLM release date", ticks 2020 to 2026. y-axis (log scale): "Task duration (for humans) where logistic regression of our data predicts the AI has a 50% chance of succeeding", ticks 4 sec, 36 sec, 6 min, 1 hour, 4 hours, 16 hours. Example tasks are marked along the axis, from bottom to top: Answer question, Count words in passage, Find fact on web, Train classifier, Train adversarially robust image model, Optimally reduce the size of a language model. A hatched band above 16 hours reads "Measurements above 16 hrs are unreliable with our current task suite". Controls under the chart show "Time Horizon 1.1 (Current)", "Log Scale" (selected) and "50% Success" (selected).

One series of green points with error bars (some points faded and unlabelled) and a dashed green trend line that rises steadily on the log scale. Labelled points, with values read off the chart (approximate):

| Model | Release date (approx.) | Task duration (approx.) |
| --- | --- | --- |
| GPT-2 | early 2019 | 3 sec |
| GPT-3 | mid 2020 | 9 sec |
| GPT-3.5 | early 2022 | 36 sec |
| GPT-4 | early 2023 | 4 min |
| GPT-4o | mid 2024 | 7 min |
| o1-preview | late 2024 | 20 min |
| o1 | late 2024 | 40 min |
| o3 | early 2025 | 2 hours |
| Claude Opus 4.6 | early 2026 | 12 hours |
| Claude Mythos Preview (early), grey point | early 2026 | just over 16 hours, inside the unreliable band |

**Image Credit**: https://metr.org/time-horizons/

## Slide 93 — Why is orchestration/telemetry needed?

- Agents run for long periods of time (although previous slides was “human-time”), and the infra supporting them must be reliable.
- It is useful to have logs and observability tools for debugging.
- These are hard taught lessons from good software engineering practices that transfer over to agents.

## Slide 94 — Temporal

The Temporal logo (two interlocking ellipses) above the word "Temporal".

## Slide 95 — Temporal Execution Model

First step of a diagram built over slides 95–98. A vertical black line splits the slide. The left side is headed **Your Code (Client)** and holds a rounded box containing four separate red circles.

Caption in red: "Activities are functional units that can fail."

## Slide 96 — Temporal Execution Model

Build step of slide 95: teal-green lines now join the four red circles in a chain, left to right. Caption added in the same teal: "Workflows link activities together."

## Slide 97 — Temporal Execution Model

Build step of slide 96: below the captions, a box labelled **Workers** holds two stacks of cards, red **Activity Workers** and teal **Workflow Workers**. The right side of the slide gains the heading **Server**.

## Slide 98 — Temporal Execution Model

![Slide 98 — Temporal Execution Model](../images/05-frameworks-and-orchestration/slide-98.png)

The finished diagram.

- **Your Code (Client)**, left of the vertical line:
  - A box with four red circles (activities) joined in a chain by teal lines (the workflow).
  - "Activities are functional units that can fail." (red) and "Workflows link activities together." (teal).
  - A **Workers** box with **Activity Workers** (red) and **Workflow Workers** (teal).
- **Server**, right of the line:
  - A **Task Queue** box holding a red **Activity Queue** and a teal **Workflow Queue**.
  - Below it, a box **Execution History & State**, joined to a disk stack labelled **Storage** by two arrows, one in each direction.

No arrows are drawn between the client side and the server side.

## Slide 99 — Live Programming Demo

A red dot followed by "Live Programming Demo".

## Slide 100 — Durable Workflows

*Backup slide for the live demo.*

Section divider titled "Durable Workflows".

## Slide 101 — Making a Durable Workflow: Activities

*Backup slide for the live demo.*

```python
# Activities are functional units that can fail
#       They are orchestrated by the workflow
#       Here we reuse our DSPy extraction and emoji selection modules
emoji_cot = dspy.ChainOfThought(PickEmoji)
@activity.defn
def extract_event(email: str) -> dict | None:
    d = extract_cot(email=email)
    if d.event_name is None or d.date is None or d.start is None:
        return None
    return {"title": d.event_name,
            "date": str(d.date),
            "start": str(d.start)[:5],
            "duration_minutes": d.duration_minutes}

@activity.defn
def select_emoji(title: str) -> str:
    return emoji_cot(event_name=title).emoji

@activity.defn
def add_to_calendar(details: dict, emoji: str) -> str:
    tinycal.add_event(**details, emoji=emoji)
    return "added to calendar"
```

## Slide 102 — Making a Durable Workflow: Workflow

*Backup slide for the live demo.*

```python
# The workflow: UpdateCalendarFromEmail.forward, with execute_activity around every call that can fail.
# It must be deterministic (no LLM calls, no I/O of its own), because Temporal re-runs it from the record.
from datetime import timedelta
from temporalio.common import RetryPolicy

RETRY = RetryPolicy(initial_interval=timedelta(seconds=1), maximum_attempts=5)

@workflow.defn(sandboxed=False)
class CalendarWorkflow:
    @workflow.run
    async def run(self, email: str) -> str:
        details = await workflow.execute_activity(extract_event, email,
                                                  start_to_close_timeout=timedelta(minutes=1), retry_policy=RETRY)
        if details is None:
            return "no event found in email"
        emoji = await workflow.execute_activity(select_emoji, details["title"],
                                                  start_to_close_timeout=timedelta(minutes=1), retry_policy=RETRY)
        return await workflow.execute_activity(add_to_calendar, args=[details, emoji],
                                                 start_to_close_timeout=timedelta(minutes=1), retry_policy=RETRY)
```

## Slide 103 — Making a Durable Workflow: Worker

*Backup slide for the live demo.*

```python
# A worker is the process that actually runs workflows and activities.
import asyncio
from concurrent.futures import ThreadPoolExecutor

worker = Worker(client, task_queue="calendar",
                workflows=[CalendarWorkflow],
                activities=[extract_event, select_emoji, add_to_calendar],
                activity_executor=ThreadPoolExecutor(4))
worker_task = asyncio.create_task(worker.run())
```

## Slide 104 — Making a Durable Workflow: Run it

*Backup slide for the live demo.*

```python
# Run it. Every step is recorded: open http://localhost:8233 and click on calendar-1.
print(await client.execute_workflow(CalendarWorkflow.run,
                                    "Office hours are Thursday October 8th at 3pm",
                                    id="calendar-1",
                                    task_queue="calendar")
                                )
print(await client.execute_workflow(CalendarWorkflow.run,
                                    "Thanks for sending the slides, they look great!",
                                    id="calendar-2",
                                    task_queue="calendar")
                                )
```

Both occurrences of `client` are shaded in the editor. Printed output:

```text
added to calendar
no event found in email
```

## Slide 105 — Making a Durable Workflow

*Backup slide for the live demo.*

Screenshot of the tinycal week view, Oct 4 – Oct 10, 2026.

| Day | Events |
| --- | --- |
| Sun 4 | no events |
| Mon 5 | 1:30pm – 2:50pm, 📚 CS329Z Lecture |
| Tue 6 | no events |
| Wed 7 | 11:00am – 12:00pm, 🦷 Dentist Appointment; 1:30pm – 2:50pm, 📚 CS329Z Lecture; 3:30pm – 4:00pm, ☕ Coffee with John |
| Thu 8 | 3:00pm – 4:00pm, 🕒 Office hours (the new event) |
| Fri 9 | 10:00am – 11:00am, 📅 meeting |
| Sat 10 | no events |

## Slide 106 — Making a Durable Workflow

![Slide 106 — Making a Durable Workflow](../images/05-frameworks-and-orchestration/slide-106.png)

*Backup slide for the live demo.*

Screenshot of the Temporal web UI "Timeline" panel (buttons: Descending, Show idle time, Filter, Auto Refresh Off, Download), running from 10/4/26, 4:06:56.32 AM PDT to 4:06:56.36 AM PDT, with tick labels in milliseconds from 10ms to 34ms and breaks in the axis where idle time is collapsed. A green bar for the whole workflow runs across the top. Below it three green activity bars form a staircase, one after another without overlap: `extract_event` first (about 10ms to 19ms), then `select_emoji` (about 23ms to 28ms), then `add_to_calendar` (about 33ms to 34ms).

## Slide 107 — Retries

*Backup slide for the live demo.*

Section divider titled "Retries".

## Slide 108 — Retrying Flaky Activities

*Backup slide for the live demo.*

```python
# This activity simulates a flaky service that fails twice before succeeding.

@activity.defn(name="select_emoji") # activities are matched by name
def flaky_select_emoji(title: str) -> str:
    print("select_emoji attempt", activity.info().attempt)
    if activity.info().attempt < 3:
        raise RuntimeError("503 Service Unavailable")
    return emoji_cot(event_name=title).emoji
```

The cell shows a green check, 0.0s.

## Slide 109 — Retrying Flaky Activities

*Backup slide for the live demo.*

```python
# Activities fail: rate limits, timeouts, flaky networks.
#       The server retries the activity for you, according to the `RetryPolicy`.

worker = Worker(client, task_queue="retries",
                workflows=[CalendarWorkflow],
                activities=[extract_event, flaky_select_emoji, add_to_calendar],
                activity_executor=ThreadPoolExecutor(4))
retry_worker_task = asyncio.create_task(worker.run())

await client.execute_workflow(CalendarWorkflow.run,
                              "Go for a walk on Tuesday, October 6, 2026 at 9am," \
                              " should take 30 minutes.", id="retry-1", task_queue="retries")
```

The cell shows a green check, 4.1s. Printed output:

```text
select_emoji attempt 1
select_emoji attempt 2
select_emoji attempt 3

'added to calendar'
```

## Slide 110 — Retrying Flaky Activities

*Backup slide for the live demo.*

The tinycal week view, as on slide 105 with these differences: Tue 6 now has "9:00am – 9:30am, 🚶 Go for a walk", and the Wed 7 "Coffee with John" entry (3:30pm – 4:00pm) also shows the note "After lectures".

## Slide 111 — Retrying Flaky Activities

![Slide 111 — Retrying Flaky Activities](../images/05-frameworks-and-orchestration/slide-111.png)

*Backup slide for the live demo.*

Temporal "Timeline" panel from 10/4/26, 4:15:17.41 AM PDT to 4:15:20.50 AM PDT, tick labels from 135ms to 2s 955ms. A green workflow bar spans the whole width. `extract_event` is a marker at the very start. `select_emoji`, labelled with a retry icon and "3 • select_emoji", has a bar spanning almost the whole run that shades from dark red at the left to green at the right. `add_to_calendar` is a marker at the very end.

## Slide 112 — Server Based Orchestration

*Backup slide for the live demo.*

Section divider titled "Server Based Orchestration".

## Slide 113 — Server Based Timing

*Backup slide for the live demo.*

```python
# Add the event now, then sleep until it's time for a reminder.
#       A workflow can sleep for a months or even years in one line.
@workflow.defn(sandboxed=False)
class ReminderWorkflow:
    @workflow.run
    async def run(self, email: str, seconds: int) -> str:
        status = await workflow.execute_child_workflow(CalendarWorkflow.run,
                                  email, id="reminder-1-calendar")
        await workflow.sleep(seconds)
        return f"Reminder! ({email})"

worker = Worker(client, task_queue="reminders",
                workflows=[ReminderWorkflow, CalendarWorkflow],
                activities=[extract_event, select_emoji, add_to_calendar],
                activity_executor=ThreadPoolExecutor(4))
reminder_worker_task = asyncio.create_task(worker.run())
```

The cell shows a green check, 0.0s. "for a months" is printed that way on the slide.

## Slide 114 — Server Based Timing

*Backup slide for the live demo.*

```python
# Start it, let the calendar steps finish, then kill the worker in the middle of the sleep.
handle = await client.start_workflow(ReminderWorkflow.run,
                      args=["Lab meeting on Thursday, October 8th, 2026 at 11am for 60 minutes.", 20],
                      id="reminder-1",
                      task_queue="reminders"
                )
await asyncio.sleep(10)
reminder_worker_task.cancel()
print("workflow status:", (await handle.describe()).status.name)      # still RUNNING, with no worker alive
```

The cell shows a green check, 10.0s. Printed output:

```text
workflow status: RUNNING
```

## Slide 115 — Server Based Timing

*Backup slide for the live demo.*

```python
# Bring a worker back. The timer fires and the workflow finishes.
#       The LLM steps are not re-run: their results were already recorded.
worker = Worker(client, task_queue="reminders",
                workflows=[ReminderWorkflow, CalendarWorkflow],
                activities=[extract_event, select_emoji, add_to_calendar],
                activity_executor=ThreadPoolExecutor(4)
            )
reminder_worker_task = asyncio.create_task(worker.run())

print(await handle.result())
print([e["title"] for e in tinycal.list_events("2026-10-08")])       # one Lab meeting, not two
```

The cell shows a green check, 10.0s. Printed output:

```text
Reminder! (Lab meeting on Thursday, October 8th, 2026 at 11am for 60 minutes.)
['Lab meeting', 'Office hours']
```

## Slide 116 — Server Based Timing

*Backup slide for the live demo.*

The tinycal week view, as on slide 110 with these differences: Thu 8 now has "11:00am – 12:00pm, 🗓️ Lab meeting" above "3:00pm – 4:00pm, 🕒 Office hours", and the Wed 7 "Coffee with John" entry (3:30pm – 4:00pm) appears with no emoji and no "After lectures" note.

## Slide 117 — Server Based Timing

![Slide 117 — Server Based Timing](../images/05-frameworks-and-orchestration/slide-117.png)

*Backup slide for the live demo.*

Temporal "Timeline" panel from 10/4/26, 4:23:18.25 AM PDT to 4:23:38.33 AM PDT, tick labels from 881ms to 19s 200ms. A green workflow bar spans the whole width. An orange timer bar labelled "1 (20s)" also spans the whole width. The child `CalendarWorkflow` is a marker at the very start.

## Slide 118 — Additional Observability Frameworks

Section divider titled "Additional Observability Frameworks".

## Slide 119 — MLFlow

![Slide 119 — MLFlow](../images/05-frameworks-and-orchestration/slide-119.jpg)

Screenshot of a browser window with an "MLflow" tab showing the mlflow web UI (version shown as 2.18, partly hidden). Behind a side panel is the "Experiments" list with "Default" and a checked experiment "dspy-paper-sum..." (cut off). The open panel is titled "LM.\_\_call\_\_":

- Left column "Task name": one selected entry, `LM.__call__`, 0.01s; a "Show timeline" button at the bottom.
- Right column, tab "Inputs / Outputs" selected (other tabs "Attributes", "Events"). Under Inputs, `prompt` is "Please tell me what MLflow is for." and `messages` is `null`. Under Outputs, a list whose visible string begins "MLflow is an open-source platform used to manage the end-to-end machin..." with a "See more" link.

Image Credit: https://notebooks.databricks.com/devrel/mlflow/2024-11-27-dspy.html

## Slide 120 — LangSmith

![Slide 120 — LangSmith](../images/05-frameworks-and-orchestration/slide-120.jpg)

Screenshot of a LangSmith project page, "ProductionTraces" (tag "Project"):

- Summary: Total runs 578; Total tokens 23,010; Latency "P99 1.20s" (green) and "P50 3.20s" (orange); Feedback chips "helpfulness: 1.00", "coherence: 1.00", "relevan..." (cut off).
- Tabs "Runs" (selected) and "Setup".

| Name | Input | Latency | Feedback (first chip) |
| --- | --- | --- | --- |
| LLMChain | taylor swift annual tick... | 3.20s (blue dot) | coherence 1.00 |
| LLMChain | superbowl points 2022 | 1.20s (green dot) | conciseness 1.00 |
| LLMChain | favorite parrot phrase | 2.50s (green dot) | relevance 1.00 |
| LLMChain | best neighbourhood in SF.. | 7.60s (orange dot) | relevance 1.00 |

An overlaid "Filters" panel has a full-text search box and these checkboxes with counts:

- Feedback (all checked): Conciseness 24; Correctness==1 24; Relevance 1; Harmfulness==0 24.
- Feedback Source: App 24.
- Name: LLM Chain 156.
- Run Type: Chain 99.
- Status: Success 155; Pending 1.
- Other: Latency >= 10s; Tokens >= 1,000.

Image Credit: https://www.langchain.com/blog/announcing-langsmith

## Slide 121 — LangFuse

![Slide 121 — LangFuse](../images/05-frameworks-and-orchestration/slide-121.jpg)

Screenshot of the Langfuse "Home" dashboard (button "Request chart"), six panels. All line charts have an x axis labelled Mar 14, Mar 20, Mar 26, Apr 1, Apr 13. Values read off the curves are approximate.

**Model latencies** (tab "50th Percentile"; also "75th Percentile", "90th Percentile"; "10 Selected"). y axis 0.00s to 3.60s.

- gpt-4.1 (teal): rises from 0 to about 2.2s, mostly 2.0s to 2.9s, with peaks of about 3.6s just before Mar 20 and just before Mar 26, and about 3.0s shortly before Apr 13; ends about 2.5s.
- FallbackAdapter (blue): mostly 1.3s to 1.9s, drops to 0 before Mar 26, spikes to about 2.3s around Mar 26, drops to 0 again, dips to about 0.7s before Apr 1, peaks about 2.2s after Apr 1; ends about 1.8s.
- The legend also lists gpt-4.1-2025-04-14 (grey) and gpt-4.1-mini (purple); no separate curve is visible for them above the zero line.

**Model usage** (tab "Cost by model"; also "Cost by type", "Usage by model"; "12 Selected"). y axis \$0.00 to \$8.00. Legend: gpt-5-2025-08-07 (blue), FallbackAdapter (teal), gpt-4.1 (grey), gpt-4.1-202 (purple, cut off).

- gpt-5-2025-08-07 (blue): oscillates between about \$0.20 and \$3, with the highest peak about \$5.40 shortly after Mar 20 and another about \$3.70 after Apr 1; ends about \$3.20.
- A purple line stays at zero; no other curve is visible.

**Observations by type.** y axis 0 to 1K.

- Default (blue): swings between about 50 and 1,000; highest peaks about 980 shortly after Mar 20 and about 900 after Apr 1; ends about 480.
- Debug (teal): spiky, mostly under 250, with peaks of about 390 after Mar 14 and near Apr 13.
- Error (grey): close to zero throughout.

**Model costs:** \$57.44 total costs.

| Model | Tokens | USD |
| --- | --- | --- |
| gpt-5-2025-08-07 | 42.11M | \$54.51 |
| gpt-image-1 | 51.87K | \$1.989636 |
| gpt-4.1 (faded) | 18.42M | \$22.14 |

**Traces:** 4.78K total traces tracked. Horizontal bars: QA-chatbot 1,116; Execute evalu... 1,044; System actions 536; User interactions (faded) 812.

**Scores:** 12.32K total scores tracked.

| Name | # | Avg | 0 | 1 |
| --- | --- | --- | --- | --- |
| # answer-fit (eval) | 2.78K | 075 | 592 | 1.97K |
| # politeness (eval) | 1.12K | 0.84 | 106 | 841 |
| # correctness (eval) (faded) | 1.56K | 0.81 | 210 | 1.35K |

The first average is printed as "075", with no decimal point.

Image Credit: https://langfuse.com/

## Slide 122 — Recap

- **Orchestration keeps agents reliable**
- **Observability enables debugging and monitoring**
- Pulling best practices and tools from software engineering will carry over into agent engineering as well.
- Setting up evals, monitoring, durable execution, etc. is what separates building agents from engineering agents.

## Slide 123 — Best Practices and Challenges

Section divider titled "Best Practices and Challenges", with the lecture's progress bar: "Engineer" Agents?, Workflows, Agent Harnesses, Orchestration, Best Practices (the last highlighted in red).

## Slide 124 — Keep it Simple

A horizontal line with three points, left to right:

| Point | Label above | 
| --- | --- |
| Model (left end) | Small part of a larger system |
| Workflow or Compound AI System (middle) | Logic and Orchestration Lies in the Program |
| Agent (right end) | Control flow is role of the AI Model |

- You might not always need to build an agent. Sometimes a workflow is right for the task.
- When you do build an agent think carefully about what tools you should include.
- If you have a lot of data you may even be able to optimize a model end to end.

## Slide 125 — Make Failures Observable and Recoverable

- Trace model calls, tool calls, state changes, and errors.
- Set timeouts, retry limits, and execution budgets.
- Log outputs and diagnose failures.
- Monitor the state of your system.

To the right, the logos of Temporal, mlflow and Langfuse, followed by "…".

Below, a terminal screenshot of a blocked tool call (lines cut off at the right edge in the screenshot; the local file paths are shortened to "…" here):

```text
● Bash(sleep 30; grep -E "STATS|MASKED|CHAIN|Traceback|Error" …)
  ⎿  Error: Blocked: sleep 30 followed by: grep -E "STATS|MASKED|CHAIN|Traceback|Error"
     …/chain2.log. To wait for a condition, use
     Monitor with an until-loop (e.g. `until <check>; do sleep 2; done`). To wait for a command you started, use run_in_backgro
true. Do not chain shorter sleeps to work around
     this block.
```

Caption: "You can raise the error to the agent to try again."

## Slide 126 — Example: Shepherd

![Slide 126 — Example: Shepherd](../images/05-frameworks-and-orchestration/slide-126.jpg)

A figure from a paper, with its caption: "Figure 1: SHEPHERD meta-agents. *Top:* A meta-agent optimizes an agent's execution trace. *Bottom:* Results from three meta-agents: (A) runtime intervention; (B) meta-optimization; (C) Tree-GRPO."

**Top left (diagram).** A teal "Meta-agent" timeline runs left to right through five circles. Downward arrows from three of them, "Create" (first), "Observe" (second) and "Intercept" (fourth), point into a purple trace below. "Create" points to the "Agent"; "Observe" points to an "LLM-call"; "Intercept" points to the "edit (buggy)" step, marked with a bug icon. The trace runs Agent, LLM-call, tool-call, edit (buggy), then a greyed dashed LLM-call ending in a red "× fail". A curved "Revert" arrow goes from edit (buggy) back to tool-call. A "Fork" arrow goes down from tool-call to a new branch: edit (patched), LLM-call, then a green "✓ pass".

**Top right (code).**

```python
from shepherd import agent, observe, revert, fork

# agent
@agent(LLM="haiku")
def implement(repo, feature):
    "Implement feature in repo"

# meta-agent
@agent(LLM="opus", tool=[observe, revert, fork])
def oversee(agent_run):
    "If tests break, revert the agent and retry"

# meta-agent manages the agent
agent_run = implement(repo, "login")
implemented = oversee(agent_run)
```

**(a) Multi-Agent Runtime Intervention**, CooperBench (Pair Coding), bar chart of Pass Rate (%), 0 to 60:

| Condition | Pass rate (%) |
| --- | --- |
| w/o meta-agent (grey) | 28.8 |
| w/ meta-agent, Sonnet 4.6 (lighter teal) | 45.3 |
| w/ meta-agent, Opus 4.7 (dark teal) | 54.7 |

**(b) Counterfactual Optimization**, LiveCodeBench, scatter plot of Pass Rate (%), 20 to 50 and above, against Optimization wall-clock (min), 0 to 200 and above. Minutes are read off the plot and approximate.

| Method | Pass rate (%) | Wall-clock (min) |
| --- | --- | --- |
| Unoptimized (grey) | 30.7 | 0 |
| GEPA (grey) | 48.7 | about 70 |
| CRO (teal, with the Shepherd sheep icon) | 51.0 | about 120 |
| MetaHarness (grey) | 40.0 | about 220 |

**(c) Meta-Agent-Guided Tree RL**, TerminalBench-2, grouped bar chart of Pass Rate (%). Series: Base (light grey), FlatGRPO (dark grey), Tree-GRPO + Shepherd (teal).

| Model | Base | FlatGRPO | Tree-GRPO + Shepherd |
| --- | --- | --- | --- |
| Qwen3.5 35B-A3B | 26.1 | 34.2 | 39.4 |
| Nemotron-3-Super 120B-A12B | 30.3 | 33.8 | 37.2 |

Image Credit: https://arxiv.org/pdf/2605.10913

## Slide 127 — Run Evaluations

- The best way to make design decisions is to ground them in evals.
- Evaluations enable optimization
- Building a proper eval is one of the most important steps when making an AI system.
- Choose your metrics wisely (accuracy, cost, latency, etc.)
- Test representative tasks, edge cases, and failure scenarios.

To the right, a drawing of a balance scale.

## Slide 128 — Run Evaluations

Two halves divided by a vertical line. Left: the logos of Terminal-Bench, SWE-bench and DeepSWE under a large red X. Right: "Your Custom Domain Eval!" under a large green check mark.

"... Unless you are building a general coding agent harness or testing a general agent system improvement, the standard coding benchmarks are NOT what you should climb on."

## Slide 129 — Challenges / Limitations

- Abstractions lift you further from the underlying system details, so ensure you **know what is going on under the hood**.
- When building a complex AI system it can be challenging to identify where the failures come from. **Make sure to look at the traces**!
- Building on top of frameworks adds dependencies and reliance on external libraries to be maintained.

To the right, the meme of Batman slapping Robin. Robin's bubble: "Our library allows you to get the best output from your LLMs. pip install llm-magic." Batman's bubble: "SHOW ME THE PROMPT".

Image Credit: https://hamel.dev/blog/posts/prompt/

## Slide 130 — Recap

- Engineer Agents by **Building -> Running -> Evaluating -> Improving**. The engineering process is a cycle!
- Start simple and justify added complexity.
- Design for failure and recovery.
- Use evidence and evaluation to assess quality, cost, and latency.
- Fully understand how your system works.

## Slide 131 — Summary

Section divider titled "Summary", with the progress bar ("Engineer" Agents?, Workflows, Agent Harnesses, Orchestration, Best Practices), none highlighted in red.

## Slide 132 — Summary

A checklist, every item ticked with a red check box:

- What does it mean to "Engineer" Agents?
- Frameworks for Workflows and Programs (DSPy, LangGraph)
- Open Source Agent Harnesses
- Orchestration and Telemetry (Temporal)
- Best Practices and Challenges
