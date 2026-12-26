# DSPy: signatures, modules and optimizers

**Covered in:** [lecture 5](05-frameworks-and-orchestration.md), 8:38–42:00, with signatures introduced in [lecture 2](02-llms-for-builders.md). The methods behind its optimizers are lecture 9's subject: see [prompt and context optimization](prompt-optimization.md). Slide numbers are lecture 5's. The full notebook is at [cs329z/lecture5-frameworks](https://github.com/cs329z/lecture5-frameworks).

DSPy is a Python library for programming with language models instead of writing prompts by hand. You declare *what* a call takes and returns (a signature), choose *how* it is carried out (a module), and let the library improve the prompt against a metric (an optimizer) (slide 22, ≈9:25).

## Signatures: what goes in and out

The shortest signature is a string (slide 25, ≈10:59):

```python
chat = dspy.Predict("message -> response")
print(chat(message="Hello, how are you?").response)
```

The names carry meaning. With `"message -> sentiment"` the model works out by itself what "sentiment" is. Without types, though, the answers came back as "positive", "Negative" and "negative", in mixed case (slide 26, ≈11:47–13:18). Types fix this (slide 27, ≈14:03):

```python
typed_signature = "message: str -> sentiment: " \
    "Literal['positive','negative','neutral'], confidence: float"
```

For anything larger, use a class (slide 28, ≈15:36–16:23):

```python
class ExtractEvent(dspy.Signature):
    """Extract event details from an email."""
    email: str = dspy.InputField()
    event_name: str | None = dspy.OutputField()
    date: dt.date | None = dspy.OutputField()
    start: dt.time | None = dspy.OutputField(desc="24-hour clock")
    duration_minutes: int | None = dspy.OutputField(...)
```

(The last field's description is cut off on the slide.) The docstring acts as the system prompt, so general instructions, such as taking the first date when there are several, go there (≈17:56). Each field is explained to the model by its name, its type and an optional `desc`. `| None` lets the model say that something was not in the email.

**How it is enforced** (≈12:32–15:36, 19:27). An *adapter* turns the signature into a prompt, deterministically and without an LLM. DSPy then parses the reply back into typed fields. If the chat format fails it falls back to a JSON adapter, and if nothing works it raises an error. For the alternative of constraining the tokens themselves, see [structured output](structured-output.md).

## Modules: how the call is made

`dspy.Predict` simply asks. `dspy.ChainOfThought(ExtractEvent)` uses the same signature and adds a `reasoning` output *before* the others, so that the model reasons before it commits to an answer (slide 30, ≈20:14). Slide 51 also lists `dspy.BestOfN`, which was not demonstrated (≈41:14).

Modules combine with plain Python in a class whose `forward` method is inspired by PyTorch's forward pass (slide 32, shortened here, ≈23:21–25:38):

```python
class UpdateCalendarFromEmail(dspy.Module):
    def __init__(self):
        self.extract = dspy.ChainOfThought(ExtractEvent)   # LLM call 1
        self.pick_emoji = dspy.ChainOfThought(PickEmoji)   # LLM call 2

    def forward(self, email: str):
        details = self.extract(email=email)
        if details.event_name is None or details.date is None or details.start is None:
            return dspy.Prediction(event=None, status="no event found in email")
        emoji = self.pick_emoji(event_name=details.event_name).emoji
        event = tinycal.add_event(title=details.event_name, date=details.date,
                                  start=details.start, emoji=emoji,
                                  duration_minutes=details.duration_minutes)
        return dspy.Prediction(event=event, status="added to calendar")
```

This is a [workflow](workflows-vs-agents.md): the `if` is ordinary code, and the model never decides what happens next. (`tinycal` is a small calendar app made for the lecture.)

## Optimizers: improve the prompt from data

An optimizer needs the other two pillars, data and a metric (slides 36–44, ≈26:23–31:57).

**Data.** 50 synthetic emails with correct labels, split into 30 for training and 20 for testing.

**Metric.** A function of the label and the prediction. Here it gives 1 only if the date, start time and duration all match exactly. The event name is not graded, since it is free text. The metric can also return *feedback*, such as "start: expected '14:45', got …", which is optional but helps the optimizer a great deal (≈29:33).

**Optimize.**

```python
gepa = dspy.GEPA(metric=event_metric, max_metric_calls=100, reflection_lm=dspy_llm, num_threads=8)
extract_optimized = gepa.compile(extract_small, trainset=trainset)
```

GEPA runs the program many times, has a second model (here GPT-5.4 nano) reflect on the mistakes, and rewrites the instruction (slide 42, ≈31:10). How it works inside, and what came before it, is on [prompt and context optimization](prompt-optimization.md#gepa-evolve-prompts-on-the-pareto-frontier) (lecture 9).

| System | Correct on 20 test emails |
| --- | --- |
| GPT-5.4 nano | 100% |
| Gemma 3 12B, before | 55% |
| Gemma 3 12B, after GEPA | 100% |

The one-line instruction "Extract event details from an email." became a page of input formats, output formats and pitfalls (slide 44). You could have written it by hand; here it was found from data (≈31:57).

## Agents in DSPy

`dspy.ReAct` turns a signature and a list of tools, which are plain Python functions, into a [ReAct](reasoning-in-agents.md) agent in one line (slide 46, ≈35:48–37:22):

```python
agent = dspy.ReAct("request -> summary", tools=tinycal.TOOLS)
```

Asked to schedule a coffee after the lectures and to put a book emoji on every lecture that week, it did both.

`dspy.RLM` builds a [recursive language model](context-engineering.md#a-different-philosophy-recursive-language-models) for long inputs (slides 48 and 50, ≈38:09). In the demo, 50 emails are joined into one string and the question is which events are in the Gates building. The model does not read all the emails itself. It gets a variable called `inbox` in a code environment and works on it with code; Ryan guesses that here it searched for the word "Gates" (≈38:55–39:41).

![Slide 50 — RLM](../raw/images/05-frameworks-and-orchestration/slide-50.jpg)

*Lecture 5, slide 50: The prompt is loaded as a variable, and the model writes code to read parts of it and to call other models on them. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## Questions from the room

- *Is the name of the field all the model has to go on? What if an email has two dates?* The name, the type and any description. If something matters and is not in the signature, the model cannot tell you (≈17:10).
- *How detailed should the docstring be?* Ryan thinks it depends on the task. Put in everything essential to the task, and let an optimizer work out the small details (≈18:42).
- *Why is the system prompt a docstring and not another variable?* There is one per module, and setting it apart makes the code easy to read. Ryan worked on the optimizers and had little say in this choice. A student adds that a docstring rules out mistakes such as two system prompts or one of the wrong type. To the objection that it turns documentation into executable code, Ryan answers that this is a fair point (≈21:01–23:21).
- *How many tokens does optimizing take?* Ryan does not know the figure for this run. In general an optimizer runs the program a couple of hundred times, so perhaps on the order of a million tokens, depending on the budget. It is a one-time cost (≈31:57–32:45).
- *Does it overfit?* It can. The usual train, dev and test split applies, and the 100% above is on test emails the optimizer did not see (≈32:45–33:30).
- *Is the result reproducible?* Only through DSPy's cache, which returns the saved output for an identical call. Without it you would get a different prompt (≈33:30).
- *Can the optimized prompt be nonsense?* About two years ago an optimizer produced a prompt casting the model as a Starfleet captain, and it did make the model better at math. Ryan does not see this as much now, but it can still happen. The lesson is to make sure the metric and data measure what you care about (≈34:16–35:02).
- *Can I write my own prompt?* Yes, in the docstring. An optimizer then starts from it (≈39:41–40:27).
- *Which model does the optimizing?* You choose it; the lecture used GPT-5.4 nano (≈42:00).
