# Structured output and constrained decoding

**Covered in:** [lecture 2](02-llms-for-builders.md), 1:04:41–1:10:00, with DSPy's side of it in [lecture 5](05-frameworks-and-orchestration.md), 10:59–20:14. Slide numbers are lecture 2's.

When a model is one part of a larger program, its output is read by code and not by a person. The parts need "a shared contract" for how they communicate (slide 152, ≈1:05:27). The lecture shows three ways to enforce one.

![Slide 152 — Motivating Structured I/O](../raw/images/02-llms-for-builders/slide-152.jpg)

*Lecture 2, slide 152: From one large model (left) to a compound system whose parts must exchange data (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Constrained decoding: forbid invalid tokens

The output format can be compiled into a finite-state machine (FSM) that knows which characters may come next (slide 153, ≈1:05:27). Where the format allows a few options, the model's choice is limited to those. Where it allows only one, there is nothing to ask the model. SGLang uses this to save work. If the output must begin with `{"summary": "`, an ordinary FSM decodes it in four model calls, while a compressed FSM emits the whole string and calls the model once, for the content.

![Slide 153 — Constrained Decoding](../raw/images/02-llms-for-builders/slide-153.jpg)

*Lecture 2, slide 153: A compressed state machine emits forced text in one step and calls the model only for real choices. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

So a guarantee about format also makes generation faster (≈1:06:12). On eleven workloads SGLang has the highest throughput, although two of them are close to ties with vLLM, and the slide says that other optimizations contribute as well (slide 154).

![Slide 154 — Constrained Decoding](../raw/images/02-llms-for-builders/slide-154.jpg)

*Lecture 2, slide 154: Throughput on eleven workloads, normalized to SGLang (orange). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## DSPy signatures: declare types, generate the prompt

A DSPy signature declares typed inputs and outputs as a Python class (slide 155, ≈1:06:57). The example takes a `message` and returns a `name`, an optional `email` and an `intent` that must be `meeting`, `intro` or `follow-up`. Given "I'm Sarah(sarah@acme.co). Meet Thursday?" it returns those three fields.

Slide 156 shows what is behind it: a generated system prompt that lists the fields, their types and the exact markers to write between them. It can work together with libraries such as SGLang, which enforce the format (≈1:07:42). Lecture 5 covers DSPy properly, including what happens when the model does not follow the format: see [DSPy](dspy.md#signatures-what-goes-in-and-out). LangGraph programs use a Pydantic class for the same purpose: see [LangGraph](langgraph.md#a-workflow).

## Classifiers: do not generate at all

If the answer is one of a few options, score the options directly.

- **A classifier head.** Take the model's embedding of the input and train a small layer on top. In slide 157, DistilBERT's vector for "a visually stunning rumination on love" goes to a logistic regression that says 85% positive (≈1:07:42).
- **"System One" models.** These are roughly classifiers whose options can change (slide 158, ≈1:08:29). One encoder embeds the state, another embeds each possible action, and dot products give the scores. With a Super Mario screenshot as the state, "jump" gets 80% against 5% for "left" and 15% for "right run". Ryan calls the term very popular at the moment. He says the company behind it is secretive about its method, so the public example shown may or may not be similar.

![Slide 157 — Constrain the Model: Classifiers](../raw/images/02-llms-for-builders/slide-157.jpg)

*Lecture 2, slide 157: A small classifier reads the model's embedding and returns one of two labels. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 158 — Constrain the Model: System One Models](../raw/images/02-llms-for-builders/slide-158.jpg)

*Lecture 2, slide 158: State and action are embedded separately; the action closest to the state gets the highest score. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Tool calls are the main case

A [tool call](tool-use.md) is structured output that has to be parsed before anything can happen. If the program cannot parse it, the calculator or the search engine is never called (≈1:09:15–1:10:00).
