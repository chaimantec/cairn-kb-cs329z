# Actions as code, and planning before acting: CodeAct, ReWOO, LLMCompiler

**Covered in:** [lecture 6](06-agent-design-patterns.md), 45:10–55:12. Slide numbers are lecture 6's.

A plain [ReAct](reasoning-in-agents.md) agent thinks, makes one tool call, reads the result and thinks again. These patterns reduce the number of times it has to stop.

## CodeAct: write a program, not a call

The example task is to find the cheapest of four countries in which to buy a phone, given functions for exchange rates, prices, taxes and shipping (slides 44–45, ≈45:10–47:27).

With **JSON or text actions**, every lookup is its own step: the rate for Germany, the price in Germany, the tax, the shipping, and then all of it again for each country.

![Slide 44 — JSON Actions](../raw/images/06-agent-design-patterns/slide-44.jpg)

*Lecture 6, slide 44: One call per step, as text or JSON. The slide leaves out most of the steps to fit. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

With **code actions**, the tools are functions and the agent writes a program that loops over the countries and takes the minimum:

```python
for country in countries:
    exchange_rate, tax_rate = lookup_rates(country)
    local_price = lookup_phone_price("CodeAct 1", country)
    converted_price = convert_and_tax(local_price, exchange_rate, tax_rate)
    shipping_cost = estimate_shipping_cost(country)
    final_price = estimate_final_price(converted_price, shipping_cost)
    final_prices[country] = final_price

most_cost_effective_country = min(final_prices, key=final_prices.get)
```

![Slide 45 — Code Actions](../raw/images/06-agent-design-patterns/slide-45.jpg)

*Lecture 6, slide 45: The whole task in one action. The callouts mark the loop and the reused min function. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

Code brings loops, variables and existing libraries for free. It is still a ReAct-style agent: if the result is not enough, it writes more code (≈47:27).

Across the eight models tested, code has the highest success rate for every one, and takes fewer turns than JSON or text for all but one of them (slide 46, ≈47:27–48:14). For GPT-4 (1106) the success rate is about 74.5% with code against about 53% with the others. The exception on turns is text-davinci-003, where JSON takes slightly fewer. (Values are read off the chart.)

![Slide 46 — CodeAct: More Accurate and More Efficient](../raw/images/06-agent-design-patterns/slide-46.png)

*Lecture 6, slide 46: Success rate on the left, where longer is better, and number of turns on the right, where shorter is better. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

[Pi](agent-harnesses.md#pi-in-detail) uses JSON tool calls, but Ryan points out that its bash tool allows something similar, because one bash call can hold a whole script (≈1:13:00).

## ReWOO: plan everything, then run it

ReWOO, "Reasoning WithOut Observation", writes the whole plan before running anything (slide 48, ≈49:01–51:22). Later steps refer to results that do not exist yet by name:

```text
#E1 = Wikipedia[The Hennchata]
#E2 = LLM[What is the main ingredient of The Hennchata? Given context: #E1]
#E3 = Wikipedia[#E2]
#E4 = LLM[What is the name of the cognac house that makes the main ingredient #E2? Given context: #E3]
```

A *worker* runs the steps and fills in the names, and a *solver* writes the answer from the plan and the evidence. The agent's actions have become a workflow, which needs no model to decide what comes next.

![Slide 48 — ReWOO: Reasoning WithOut Observation (2023)](../raw/images/06-agent-design-patterns/slide-48.jpg)

*Lecture 6, slide 48: Planner, worker and solver. The planner never sees a result. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

On the slide's two groups of benchmarks ReWOO is more accurate than ReAct with fewer tokens: roughly 1,300 against 3,600 tokens on the public ones, and 1,050 against 1,850 on the curated ones (slide 49, ≈51:22–52:08, values read off the chart).

![Slide 49 — ReWOO (accuracy against token consumption)](../raw/images/06-agent-design-patterns/slide-49.jpg)

*Lecture 6, slide 49: Up and to the left is better. Arrows go from ReAct to ReWOO. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

## LLMCompiler: run the plan in parallel

LLMCompiler also plans first, but as a graph of dependencies, so that independent steps run at the same time (slides 50–51, ≈52:08–53:38). To compare two companies' market values, both searches run together and the arithmetic waits for them. If an external check finds that the task failed, it makes a new plan (≈53:38).

![Slide 50 — LLMCompiler (2024)](../raw/images/06-agent-design-patterns/slide-50.jpg)

*Lecture 6, slide 50: The planner writes a graph of tasks; the fetching unit releases each one when its inputs are ready. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

![Slide 51 — LLMCompiler (compared with ReAct)](../raw/images/06-agent-design-patterns/slide-51.jpg)

*Lecture 6, slide 51: The same question with ReAct, step by step, and with two parallel searches. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)*

With GPT models, accuracy on HotpotQA stays at about 62% while latency falls from 7.12 s to 3.95 s, a speedup of $1.80\times$. On movie recommendation the speedup is $3.74\times$ (slide 52). One pair of numbers in that table does not fit together. For ParallelQA with LLaMA-2 70B, LLMCompiler's printed latency (26.20 s) is *higher* than ReAct's (15.47 s), next to a printed speedup of $2.27\times$. The slide does not explain it, so avoid quoting that row.

## Where this stands today

Ryan's view is that these plan graphs have in many ways been superseded by code generation: instead of a special plan format, the model writes the program it wants to run, which is more flexible (≈52:53–53:38). Modern agents also have parallel tool calling. Planning is still important, and workflows are sometimes still generated for sub-agents to follow (slide 54, ≈54:25–55:12).
