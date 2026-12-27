# Context engineering

**Covered in:** [lecture 2](02-llms-for-builders.md), 1:10:00–1:16:55, with further evidence in [lecture 4](04-tool-use.md), 3:15–16:28. Slide numbers are lecture 2's unless marked. Lecture 6's catalogue of techniques, such as event logs, observation masking and sub-agents, is on [context management patterns](context-management-patterns.md).

Prompt engineering asks how to word one request. Context engineering asks what should be in the model's window at every step of a task, given far more candidates than room (slide 161, ≈1:10:00). For an agent the candidates are the system prompt, message history, saved memories, tool results and attached files (slide 162).

![Slide 161 — Prompt engineering vs. context engineering](../raw/images/02-llms-for-builders/slide-161.jpg)

*Lecture 2, slide 161: Prompt engineering words one request; context engineering selects from many candidates at every step. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Why not put everything in?

It costs more, since attention is quadratic in context length. But the lecture's main reason is that it works *worse* (≈1:11:33). This is **context rot**.

The OOLONG benchmark asks questions that need the whole input, for example whether more economy articles appeared in September or in August (slide 163). As the input grows, the models that do well on short inputs all decline (slide 164, ≈1:11:33–1:12:20). Gemini 2.5 Pro falls from about 0.88 at 8K tokens to about 0.13 at 256K, which is below the random baseline of about 0.21. (Values are read off a chart.)

![Slide 163 — Why not just put everything? Context Rot](../raw/images/02-llms-for-builders/slide-163.jpg)

*Lecture 2, slide 163: Two OOLONG questions. Each needs the model to go through the whole input and count. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

![Slide 164 — Why not just put everything? Context Rot](../raw/images/02-llms-for-builders/slide-164.jpg)

*Lecture 2, slide 164: Scores on the OOLONG benchmark fall as the context grows. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

Lecture 4 adds two older tests. In *lost in the middle*, many models use the document with the answer well when it comes first or last, and worse when it sits between others (lecture 4, slide 6, ≈4:48). In *needle in a haystack*, one planted fact is retrieved reliably from short contexts, and less and less reliably as they grow (lecture 4, slides 11–12, ≈11:02–14:10).

![Slide 6 — LM’s can’t pay attention to the entire context (Liu+ 2023)](../raw/images/04-tool-use/slide-6.jpg)

*Lecture 4, slide 6: Accuracy against the position of the answer document, for 10, 20 and 30 documents. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

There is "no one way to build the context" (slide 165), and homework 1 asks you to work it out. The lecture gives considerations instead of a recipe.

## Avoid bloat

Sometimes a few tools are all you need. The Pi harness has only read, write, edit and bash. HarnessTax compared it with Codex and Claude Code on [Terminal-Bench](terminal-bench-and-harbor.md) 2, using the same four models in each (slide 166, ≈1:12:20–1:13:05):

| Model | Pi | Codex | Claude Code |
| --- | --- | --- | --- |
| Claude Fable 5 | 71.1% | 72.2% | **75.6%** |
| Claude Opus 4.8 | **72.2%** | **72.2%** | 68.9% |
| Claude Sonnet 4.6 | **65.6%** | 63.3% | 62.2% |
| Claude Haiku 4.5 | **47.8%** | 31.1% | 41.1% |

![Slide 166 — Avoid bloat](../raw/images/02-llms-for-builders/slide-166.jpg)

*Lecture 2, slide 166: Three harnesses on the same models: cost per rollout (left) and success rate (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

The minimal harness has the best success rate, or ties for it, on three of the four, and Ryan notes Fable as the exception. On cost the picture is different: Codex is the cheapest for three of the four models.

## Retrieve what is relevant

Rather than loading every memory or file, search for the ones that matter and add only those (slide 167, ≈1:13:05). This is where [retrieval](03-retrieval-augmented-generation.md) enters an agent's design.

![Slide 167 — Avoid bloat](../raw/images/02-llms-for-builders/slide-167.jpg)

*Lecture 2, slide 167: Retrieval sits between the prompt and the model, and passes on only what is relevant. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Add sequentially

Suppose the user attaches a document halfway through a conversation. Putting it at the front of the context seems natural, but it shifts every later token to a new position. The [KV cache](kv-cache-prefill-decode.md) was computed with the old positions, so all of it is lost (slides 168–169, ≈1:13:52). Append instead.

![Slide 169 — Add sequentially](../raw/images/02-llms-for-builders/slide-169.png)

*Lecture 2, slide 169: Inserting a token at the front moves all the others, so the cached keys and values are no longer valid. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Evaluate empirically

Should the context be Markdown or YAML? Set up a benchmark and test it (≈1:14:37). Slide 170 gives a simple example of such an experiment: Toolformer with its tools on and off.

![Slide 170 — Evaluate context choices empirically](../raw/images/02-llms-for-builders/slide-170.jpg)

*Lecture 2, slide 170: Each plot compares Toolformer with its tools (blue) and without them (salmon), at five model sizes. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

## Compaction

When the context gets too long, a harness summarizes it and continues. By then it is already very long, and the decision is what to keep. Keep too much and you will compact again soon; drop too much and you lose something the task needs (slide 171).

The example is a real one. A user told an agent to suggest emails for deletion but not to act without confirmation. The inbox was too large, compaction ran, the instruction was dropped, and the agent began deleting emails (≈1:15:23). Lectures 1 and 7 tell the same story from the side of [memory design](agent-memory.md#what-to-remember-is-a-design-decision).

## A different philosophy: recursive language models

Recursive language models (RLMs) are a recent idea that may avoid compaction (slide 172, ≈1:15:23–1:16:08). The long prompt is not put into the model's context. It is stored as a *variable* in a code environment, and the model writes code to look at the first hundred characters, split it into chapters, and call another copy of itself on each part. Only the results come back.

![Slide 172 — Different Philosophy: Recursive LMs (RLMs)](../raw/images/02-llms-for-builders/slide-172.jpg)

*Lecture 2, slide 172: The prompt is loaded as a variable, and the model queries parts of it by calling itself. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*

On OOLONG with 263k tokens of context, GPT-5-mini scores 23.2% on its own and 51.1% as an RLM, more than plain GPT-5 at 34.2% (slide 173, ≈1:16:55).

![Slide 173 — Recursive LMs (RLMs)](../raw/images/02-llms-for-builders/slide-173.jpg)

*Lecture 2, slide 173: On a 263k-token task, GPT-5-mini as an RLM (teal) beats plain GPT-5 (red). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)*
