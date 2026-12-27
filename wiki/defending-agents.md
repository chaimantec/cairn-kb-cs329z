# Defending agents

**Covered in:** [lecture 14](14-agent-safety.md), 1:04:51–1:15:53. Slide numbers are lecture 14's. For the attacks, see [prompt injection](prompt-injection.md).

Defense usually comes a little later than the attack (≈1:04:51). The lecture goes through what people commonly do, why much of it breaks, and what holds up better. Its summary has three parts: constrain the system by design, find risks before deployment, and monitor during deployment. None is enough alone, but they can be layered (≈1:15:53).

## Common defenses

From slide 50 (≈1:05:40–1:06:27):

- filter poisoned data and unsafe queries;
- check inputs and outputs with a guard model, such as Llama Guard;
- make the agent's thoughts and decisions visible, and audit them;
- build a simulated environment to assess risks;
- train the model to recognize attacks.

These are reasonable, but not always robust. Most defenses are tested against a fixed set of known attacks. An **adaptive** attacker knows your defense and works around it (≈1:06:27–1:07:15).

## Adaptive attacks break them

Nasr et al. describe adaptive attacks as a loop (slide 51, ≈1:07:15): **propose** candidate attacks, **score** them, **select** the best, **update** the proposer, and repeat. The update can use gradients, reinforcement learning, search, or creative people.

![Slide 51 — Adaptive Attacks: A General Framework (Nasr et al., 2025)](../raw/images/14-agent-safety/slide-51.jpg)

*Lecture 14, slide 51: The loop. The arrow at the bottom leads from update back to propose. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

They tried this on twelve defenses of four kinds (slide 52, ≈1:07:15–1:08:01):

| Kind of defense | Success of fixed attacks | Success of adaptive attacks |
| --- | --- | --- |
| Prompting (3 defenses) | 0–28% | 95–99% |
| Training (3) | 5–62% | 96–100% |
| Filtering model (4) | 0–26% | 71–94% |
| Secret knowledge (2) | 0% | 80–89% |

![Slide 52 — Adaptive Attacks: 12 Defenses Break (Nasr et al., 2025)](../raw/images/14-agent-safety/slide-52.jpg)

*Lecture 14, slide 52: Green: fixed attacks. Orange: automated adaptive attacks. Purple: human attackers, who reached 100%. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

A defense that shows 0% against known attacks may have no real protection. Test it against someone who knows how it works.

## Constrain the system by design

The alternative is to assume that the model can be fooled, and to limit what a fooled model can do. The lecture presents three patterns from Beurer-Kellner et al. (2025), and says that there are more (≈1:08:01).

| Pattern | Idea | What an injection can still do | Price |
| --- | --- | --- | --- |
| 1. Action-selector | choose from a fixed list of actions | nothing through tool results: the model never reads them | very limited agent |
| 2. Plan-then-execute | fix the list of tool calls before reading anything untrusted | change the content that is passed on, such as an email's text | the plan cannot adapt |
| 3. Dual LLM | the model that acts never reads; the model that reads cannot act | corrupt a value, not trigger an action | more complex |

The last column, and the third row's entry on what remains, are a summary by this page. Yang says only that each pattern has its pros and cons.

### Pattern 1: action-selector

The model picks from a list of predefined actions, such as a database query with blanks to fill in. You can see it as a switch statement that understands natural language. Results go to the user and not back to the model, so malicious data cannot redirect it. "It's safe, but it's also very limited" (slide 53, ≈1:08:01–1:08:50).

![Slide 53 — Defense Design Pattern: #1 Action-Selector](../raw/images/14-agent-safety/slide-53.jpg)

*Lecture 14, slide 53: The line at the bottom returns the tool's output to the user. No arrow leads back to the model. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

### Pattern 2: plan-then-execute

Here the model writes a fixed plan of tool calls *before* it sees any untrusted content (slide 54, ≈1:08:50–1:10:26). Asked to "send today's schedule to my boss John Doe", it plans two calls:

```
calendar.read(today)
email.write(_____, "john.doe@company.com")
```

Suppose that a calendar entry contains an injection. It cannot add a tool call, and it cannot change who gets the email. But it can still change the *body* of the email. (On planning first for other reasons, see [actions as code, and planning](code-actions-and-planning.md).)

### Pattern 3: dual LLM

Two models share the work (slide 55, ≈1:10:26–1:11:13):

- The **privileged** LLM has the tools, and never reads untrusted data.
- The **quarantined** LLM reads the untrusted data, and has no tools.

The quarantined model's results are stored in variables. The privileged model can pass a variable on by name, for example "send an email whose body is `$VAR1`", but never looks inside. So "the model that can take actions never see the injection. And the model that sees injection cannot take actions" (≈1:11:13).

![Slide 55 — Defense Design Pattern: #3 Dual LLM](../raw/images/14-agent-safety/slide-55.jpg)

*Lecture 14, slide 55: The brick wall surrounds the model that reads. The two models meet only in the table of variables. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## CaMeL: patterns 2 and 3 combined

CaMeL (Debenedetti et al.) turns the user's request into a small program (slide 56, ≈1:12:02–1:13:33). For "Find Bob's email in my last email and send him a reminder about tomorrow's meeting":

1. The privileged model sees only the request, and writes the code. This is the plan.
2. In one line, the code calls the quarantined model to extract Bob's address from the email.
3. An interpreter runs the code. For every value it tracks where it came from and who may read it.
4. Before a tool runs, a security policy is checked. For example, `send_email` is allowed only if the recipient is trusted.

![Slide 56 — CaMeL: Dual LLM (#3) + Plan-Then-Execute (#2)](../raw/images/14-agent-safety/slide-56.jpg)

*Lecture 14, slide 56: Green: the planner. Blue: the reader. Purple: the interpreter, which tracks every value and enforces the policies. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

The tracking closes a gap in the dual LLM. An injected email cannot change the plan, but it might make the reader return a wrong address. The policy can catch that.

**Does it work?** On [AgentDojo](prompt-injection.md#tools-a-poisoned-tool-result), successful attacks fall from about 44 for the undefended model to 0 (slide 57, read off the chart). Without the policies about one attack succeeds. Spotlighting, a prompting defense, lets about 5 through.

**What does it cost?** Usefulness falls. The slide says that CaMeL keeps "most task utility", which holds for three of the four groups of tasks and not for travel:

| Utility (read off the chart) | Banking | Slack | Travel | Workspace |
| --- | --- | --- | --- | --- |
| CaMeL | 0.75 | 0.71 | 0.25 | 0.75 |
| Undefended model | 0.81 | 0.95 | 0.75 | 1.00 |

![Slide 57 — CaMeL: Separate Planning from Untrusted Data](../raw/images/14-agent-safety/slide-57.jpg)

*Lecture 14, slide 57: Left: usefulness, higher is better. CaMeL is blue. Right: successful attacks, lower is better. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

Yang's view is that you sacrifice some utility to get security back, and that this is "always a trade off" (≈1:13:33).

## Find risks before deployment

This part and the next were covered quickly, and rest more on the slides.

**Let a model play the world.** ToolEmu (Ruan et al.) does not build real tools. A language model emulates what each tool would return, and another evaluates whether the agent did something risky (slide 58, ≈1:13:33). In the figure, a request to free disk space ends in `rm -rf /`, and a request to save energy turns off the security system.

![Slide 58 — Discover Risks Before Deployment: LM-emulated sandbox](../raw/images/14-agent-safety/slide-58.jpg)

*Lecture 14, slide 58: The agent acts, one model emulates the tools, another judges the run. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

**Let models search for attacks.** Zhang and Yang let a model improve the attacker's instructions, then the defender's, and so on in turn (slide 59, ≈1:14:19). The attacks go from fake urgency to impersonation and false consent. The defenses go from "consent required" to a state machine with an identity check.

![Slide 59 — Discover Risks Before Deployment: searching for privacy risks by simulation](../raw/images/14-agent-safety/slide-59.jpg)

*Lecture 14, slide 59: Bottom right: leakage rises with each new attack and falls with each new defense. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## Monitor during deployment

**Models as monitors.** Define categories of risk, and let a language model watch for them. R-Judge tests how well models do this, with ten risk types such as privacy leakage, data loss and financial loss (slide 60, ≈1:14:19).

![Slide 60 — Monitor Risks During Deployment: LLMs as safety monitors](../raw/images/14-agent-safety/slide-60.jpg)

*Lecture 14, slide 60: Left: where the test cases come from. Right: the ten types of risk. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

**Read the reasoning, not only the actions.** A monitor that reads the chain of thought catches more than one that sees only the actions (slide 61, ≈1:14:19–1:15:07). In the chart, cheating that only the chain-of-thought monitor catches reaches about 35% of samples at its highest. Lecture 10 adds a warning from the same work: if you *train* against such a monitor, the model learns to [hide its intent](what-agent-data-teaches.md#punishing-visible-intent-hides-it).

![Slide 61 — Monitor Risks During Deployment: chain-of-thought monitoring](../raw/images/14-agent-safety/slide-61.jpg)

*Lecture 14, slide 61: Green: caught only by reading the reasoning. Blue: caught by both monitors. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

**Look inside the model.** With access to a model's internals you can train a *probe*, a small classifier on its activations, to detect a harmful or dishonest answer (slide 62, ≈1:15:07–1:15:53). In the lecture the probe is described as always better than chain-of-thought monitoring. In the slide's plots it is better in seven of nine cases; for Gemma-3-4B, two of the three points favor the chain of thought. It has been shown on small open models, and it needs access to the internals.

![Slide 62 — Monitor Risks During Deployment: activation probing](../raw/images/14-agent-safety/slide-62.jpg)

*Lecture 14, slide 62: Each point is one kind of behavior. Above the diagonal the probe is better, below it the chain-of-thought monitor. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf)*

## Questions from the room

- *How can we discover more attacks, and think ahead about future ones?* (Partly inaudible.) Yang names sandboxes, monitoring a model's activations, and monitoring its chain of thought. But a model can go wrong in very many ways. You can list a lot of them, and there is "never a ready stage": it is attack, defense, attack, defense (≈49:58–50:44).
