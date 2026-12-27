# Writing and reviewing code with AI

**Covered in:** the [fireside chat with Andrew Ng](91-fireside-chat-andrew-ng.md), 28:06–43:35 and 1:00:45–1:04:36. All times are that session's unless marked.

Should people still write code? Should they still review it? Diyi Yang puts both questions to Andrew Ng, and they do not agree.

| | Andrew Ng | Diyi Yang |
| --- | --- | --- |
| Writes code by hand? | almost never now | not asked; agents can be left to write it |
| Reviews AI-written code? | not by eye, except for small pieces with high stakes | yes, and thinks it is needed in the short term |
| What gives trust | tests, guardrails, sandboxes | a rigorous review, until there is a proof or guarantee |
| Main worry | review becomes the bottleneck | errors that show only after deployment, and a code base that collapses |

(≈28:56–35:04, ≈40:27–41:13.)

## Trust without reading

Ng has "pretty much stopped writing code by hand" and does not miss it. Python syntax is slowly fading from memory (≈28:56). Reviewing by eye went too, because the agents write so much that reading even a small part would make Ng "a massive bottleneck" (≈29:41).

How do you then know that the code is correct, or that it has no back door? Ng has worked with AI for a long time and is used to not fully understand what it does. Trust comes from elsewhere: rigorous testing, sometimes with statistical guarantees, and guardrails and sandboxes enforced by code (≈29:41–30:27).

An example. For an experiment Ng built a new coding agent whose tools could access one working directory and nothing else. Ng had little confidence that the model would behave, but knew that it could do no damage, because the limit was in ordinary, deterministic code (≈30:27–31:13). Lecture 14 recommends the same principle: [constrain the system by design](defending-agents.md#constrain-the-system-by-design).

People ship bugs as well. Even with excellent engineers, Ng's teams have shipped buggy code and broken production, and they manage because there are protections around the code (≈31:59). Nor is Ng sure to be a better reviewer than an agent (≈36:37).

## The case for review

Yang has "very opposite affinity" on this (≈32:44). Today one agent often writes the code and another reviews it. That seems to work, but past some threshold the whole code base might collapse: it still functions, while other aspects have become uncontrollable (≈33:32).

With a colleague you have a kind of mental contract. You know how good they are and that they are trying their best, so you can estimate the risk. With an agent, however powerful, that is hard. Yang's example is a sign-up page written by a coding agent, which told a new user, John, that his password was the same as that of another user, Rick. Such errors come to light only after deployment (≈33:32–35:04).

Yang would skip the review if a formal method or something similar showed that the code can be trusted in, say, 99.8% of cases (≈35:04).

Ng does not claim that agents are safe. They have permanently deleted data in Ng's projects, and one left a back door, added for testing, in an important production website (≈35:50). [How agents fail on their own](agent-accidents.md#overeager-agents) has more cases of this kind.

## Where they meet: risk and size

Asked whether a human review is still needed, Ng says: "For some things." If the code is for a space shuttle and has 500 lines, a person should read it. If AI writes 10,000 lines for an ordinary production system, and people review 10 or 100 times more slowly than it writes, then reading everything becomes the bottleneck (≈40:27–41:13).

## Knowing the fundamentals still matters

On Ng's team, "vibe coding" is almost always followed by the words "without understanding". That is fine for a quick prototype. Beyond that, people who do not know how computers, networks, security and machine learning work run into more security holes and strange architectures than engineers do (≈37:24).

The reason is **trade-offs**. Software engineering balances security, latency, maintainability and cost. If you do not know that a choice exists, you do not tell the model what it needs to know, and it "will just pick some arbitrary design point". Someone who has never heard that there are different kinds of database will not notice that one was chosen, or why it is the wrong one (≈38:10–38:56).

Experience also teaches you how far to trust the tool. After seeing coding agents fail many times, mostly before the code reached production, Ng has a feel for how much to trust, for example, a sub-agent asked for a security review: "not completely", but it helps (≈39:41).

## Code that people can review

Experts usually write short patches, and agents often write many times more for the same task. So Yang asks whether agents should be optimized to write code that is clear and easy to review (≈41:13–42:01). "I 2/3 agree with you", says Ng, who has seen an agent produce masses of CSS for an empty web page. Shorter code would also be easier for *agents* to review, and Yang adds that it would save tokens (≈42:01–42:48).

Ng points to an incentive here. A number of AI companies, Ng says, have an incentive to get people to use more tokens, and with some coding harnesses the token use seems higher than it needs to be. The advice appears to be to use a harness from someone other than your model provider, though the captions are garbled at that point (≈42:48–43:35). [Agent harnesses](agent-harnesses.md#how-much-the-harness-matters) compares success and cost for the same model in different harnesses.

## Will people stop writing code?

A student worries that AI now both produces code and tells us what is right, so that nothing checks it. Ng expects that almost no one will write code by hand in the future, and that the share of code reviewed by people will fall, and thinks this is good (≈1:01:32–1:02:18).

- **The comparison with compilers.** Nobody worries about how C++ becomes assembly. An expert could still beat the compiler on a given piece of code, as an expert can probably still write better code than a model, but for most code it does not matter. And much of what people write in large companies is "not that good" either (≈1:02:18–1:03:06).
- **Code has a reality check.** It works or it does not, it has bugs or it does not, and users react. So models that train on their own output still get an outside signal (≈1:03:06–1:03:51).
- **People still steer.** Knowing the fundamentals makes you much better at directing agents, and people hold [context](judgment-and-verifiable-tasks.md#the-advantage-of-context) that the agent lacks (≈1:03:51–1:04:36).

## Elsewhere in the course

- Alex Shaw argues that generated software should be [tested as a black box](90-guest-terminal-bench.md#from-writing-rules-to-checking-outputs), because there will be too much of it to read.
- Lecture 14 counts scalable oversight, meaning reviewing agents' work without only rubber-stamping it, among the [open problems](14-agent-safety.md#open-problems).
- Lecture 15 asks how much [readable, human-like code](coding-benchmarks.md#humaneval-run-the-code) is worth compared with code that solves the task.
