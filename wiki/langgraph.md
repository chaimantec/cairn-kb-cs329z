# LangGraph: workflows and agents as graphs

**Covered in:** [lecture 5](05-frameworks-and-orchestration.md), 42:00–54:19. Slide numbers are lecture 5's. The full notebook is at [cs329z/lecture5-frameworks](https://github.com/cs329z/lecture5-frameworks).

LangGraph describes a program as a graph with three kinds of parts (slides 53–57, ≈42:00–42:46):

- The **state** is a workspace shared by the whole graph, for example a set of named variables.
- **Nodes** are functions that read the state and return what they changed. What happens inside is free-form code, so different nodes can use different models (≈53:33).
- **Edges** define the control flow. Every graph has a start and an end, and some edges are *conditional*.

![Slide 56 — Outline of a LangGraph Workflow (Edges)](../raw/images/05-frameworks-and-orchestration/slide-56.png)

*Lecture 5, slide 56: The state box is shared by the whole graph. Dashed edges are conditional. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

## A workflow

The example is the program from the [DSPy](dspy.md) page: read an email, extract the event, pick an emoji and add it to a calendar. The state and one node (slides 61–63, ≈43:33–45:06):

```python
class State(TypedDict):
    email: str
    details: ExtractEvent | None

def extract(state: State):
    return {"details": extract_llm.invoke(state["email"])}
```

`extract_llm` is a model bound to a Pydantic class with `with_structured_output`, so it returns typed fields. The node returns only the part it changed, and LangGraph updates that field.

A conditional edge is a function that takes the state and returns the name of the next node (slide 69, ≈48:11–48:58):

```python
def route(state: CalendarState) -> Literal["pick_emoji", "__end__"]:
    d = state["details"]
    return "pick_emoji" if d.event_name and d.date and d.start else END
```

`CalendarState` is `State` with two more fields, `emoji` and `status`. The graph is then assembled and compiled (slide 70, ≈48:58):

```python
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

![Slide 70 — Graph](../raw/images/05-frameworks-and-orchestration/slide-70.jpg)

*Lecture 5, slide 70: The compiled graph: dotted arrows are the two outcomes of the conditional edge. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

An email confirming a dentist appointment goes through every node and lands on the calendar. An email about course credits stops after `extract` (slide 71, ≈49:43–51:15).

## An agent

An agent is a graph with a loop (slides 58 and 74, ≈43:33 and 51:15). The model node either calls the tools node, whose result comes back to it, or goes to the end. The state can simply be the message history.

![Slide 58 — Outline of a LangGraph Agent](../raw/images/05-frameworks-and-orchestration/slide-58.png)

*Lecture 5, slide 58: The LLM and Tools nodes form a loop that runs until the model chooses to end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf)*

```python
from langchain.agents import create_agent
langchain_cal_agent = create_agent(langchain_llm, tools=tinycal.TOOLS)
```

Ryan believes this does something like [ReAct](reasoning-in-agents.md) underneath (≈51:15). Asked to move a coffee 30 minutes later, the agent did so (slide 75, ≈52:01).

## When to use it

The strengths Ryan names are retrying a node, easier observability, being "somewhat robust", running nodes on different machines, and state machines being a nice way to think about a problem (≈46:38). Compared with DSPy, he thinks LangGraph is more about orchestrating graphs, and DSPy more about regular Python control flow and optimizing prompts. DSPy calls can be a node in a LangGraph graph (≈49:43–50:29).

## Questions from the room

Ryan says before taking questions that he knows DSPy much better than LangGraph (≈45:51), and he hedges some of these answers.

- *Does LangGraph build the graph for me?* No, the developer defines it. A person using the finished system never sees it (≈46:38–47:25).
- *Does it have optimizers?* "To my knowledge, it does not", without great confidence (≈50:29).
- *Can you use chain-of-thought in it?* Yes, there is a way, but Ryan does not remember offhand how (≈53:33).
- *Can the ready-made agent be more than a model and tools loop?* He thinks so, and points to a package called something like "deep agents" (≈53:33–54:19).
