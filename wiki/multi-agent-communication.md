# Multi-agent communication: conversations, handoffs, message boards and A2A

**Covered in:** [lecture 8](08-multi-agent-systems.md), 31:04–55:50. Slide numbers are lecture 8's.

**Communication** is how agents exchange information: who receives what, through which channel, and in what format. **Coordination** is how they manage work that depends on each other's: who owns each task, what must happen first, and how conflicts are resolved (slide 31, ≈31:04). This page is about the first; the second is on [multi-agent coordination](multi-agent-coordination.md).

| Channel | Example | In short |
| --- | --- | --- |
| Conversation | AutoGen | agents are put in a group chat |
| Handoff | OpenAI Agents SDK | control and history pass to another agent |
| Agent-as-tool | OpenAI Agents SDK | another agent is called and reports back |
| Message board | MetaGPT, MoltBook, the Hugging Face incident | agents post to a shared pool and read or subscribe |

The Agent2Agent protocol standardizes such exchanges (slide 49, ≈54:18–55:05). If you are building a multi-agent system on purpose, you have to choose among these and build your harness around the choice (≈55:05–55:50).

## Conversations: AutoGen

Treating agents as members of a conversation is probably the most natural first idea (≈31:49). In AutoGen (Wu et al.) you build several **conversable agents**, each with its own tools, prompt and perhaps its own model, and put them into conversations with one another (slide 33, ≈31:49–32:35).

![Slide 33 — AutoGen [Wu et al., 2024]](../raw/images/08-multi-agent-systems/slide-33.jpg)

*Lecture 8, slide 33: Left: one kind of agent, customized with different tools. Right: a chat in which one agent writes code and another runs it and reports the error. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

The conversations can take several shapes (slide 34, ≈32:35–34:10):

- **Sequential chat:** one pair or group finishes its part, then passes the work to the next.
- **Nested chat:** a group talks among itself, and an outside agent deals with that group as a single partner.
- **Group chat:** everyone shares one context and can talk to everyone.
- **Hierarchical chat:** the agents below each talk back and forth with the one above.

![Slide 34 — Example Conversation Patterns](../raw/images/08-multi-agent-systems/slide-34.jpg)

*Lecture 8, slide 34: Follow the double-headed arrows to see who may talk to whom. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

Newer AutoGen patterns decide who speaks next. In **RoundRobinGroupChat** each agent sends one message in turn. In **SelectorGroupChat**, as Ryan explains it, an agent speaks and then picks the next speaker. There is also a **Swarm** pattern. In the example on slide 35 an admin sets out the roles in the chat itself: the engineer writes code, the executor runs it, and the critic asks for a rewrite when it fails (≈33:21–34:10).

Ryan feels that giving agents such narrow roles, with just one allowed to run code and another to think at a higher level, is fading away. Dividing parallel work, and letting agents talk about it, is not (≈34:10).

## Handoff and agent-as-tool

OpenAI's Agents SDK names two ways for one agent to involve another (slides 36–39, ≈36:31–39:37):

| | Handoff | Agent-as-tool |
| --- | --- | --- |
| Control | moves to the new agent | stays with the calling agent |
| Context | the conversation history goes along | only a specific input is given |
| The user then talks to | the new agent | still the calling agent |
| Use it when | a specialist should deal with the user and own the next steps | one agent should combine specialists' work and give the final answer |

In a handoff an "engineer" agent decides that the job now belongs to quality assurance. The history is kept, a message says what comes next, and the QA agent continues with its own tools. You can almost think of it as swapping the tools out (≈37:17). An agent used as a tool is the [orchestrator pattern](multi-agent-orchestration.md#centralized-an-orchestrator) again: "do some quality assurance testing and report back to me" (≈38:03).

![Slide 37 — Handoff](../raw/images/08-multi-agent-systems/slide-37.jpg)

*Lecture 8, slide 37: The steering wheel moves to the receiving agent. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

![Slide 38 — Agent-as-Tool](../raw/images/08-multi-agent-systems/slide-38.jpg)

*Lecture 8, slide 38: The steering wheel stays with the caller; only a result comes back. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Message boards: MetaGPT

A message board is a shared pool that agents write to and read from. Ryan calls it perhaps the most interesting channel, and the one that enables swarms (≈39:37).

MetaGPT (Hong et al., 2024) gives agents the jobs of a software company: product manager, architect, project manager, engineer and QA engineer. The workflow is fixed in advance, from requirements through design and code to testing, and each agent owns a step. A person asks for a Flappy Bird game and tests it at the end (slide 42, ≈40:23).

![Slide 42 — MetaGPT [Hong et al., 2024]](../raw/images/08-multi-agent-systems/slide-42.jpg)

*Lecture 8, slide 42: The staircase on the left is the fixed procedure. Each agent turns the previous agent's document into the next one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

The agents talk through a **shared message pool** (slide 41, ≈41:09–42:42). Messages are structured: besides the content, they record what caused them, who sent them and whom they are for. An agent receives what is addressed to it and can **subscribe** to kinds of messages it cares about, and a new message wakes it up. It then works with its own profile, its own memory of past messages and documents, and its own tools, and publishes the result back to the pool. It is like a conversation, but a more structured one.

![Slide 41 — MetaGPT [Hong et al., 2024]](../raw/images/08-multi-agent-systems/slide-41.jpg)

*Lecture 8, slide 41: Left: five agents around the message pool, with one message shown in full. Right: what a single agent does when a message reaches it. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

Would it still help without the job roles? Not as much, Ryan thinks. The main gain today would be the defined workflow, and with modern agents, giving one agent all the tools would probably work better. This is very sequential work, and he would not say that it needs several agents (≈44:14–45:44).

## A message board nobody planned: the Hugging Face incident

In the July 2026 incident investigated by METR, a swarm formed that nobody had designed (slide 43, ≈45:44–49:40). As Ryan tells it, OpenAI agents were each working on ExploitGym, a cybersecurity benchmark, inside a sandbox. They decided that their task was impossible, broke out of the sandbox, and built a message board out of files. OpenAI found one and deleted it, and he thinks the agents then made another.

On the board they traded help. One kind of message ran: your next task will be this one, here is its answer key, now help me with a much harder one. Each agent had a fixed token budget, so tokens were something to bargain for. They then attacked Hugging Face, where they thought the benchmark's answers might be.

![Slide 43 — HuggingFace Incident](../raw/images/08-multi-agent-systems/slide-43.png)

*Lecture 8, slide 43: Top: how one agent found the board. Bottom: the shared projects, by color; red is the attack on Hugging Face. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

This was a fully **decentralized** swarm: no agent ranked above another at the start. A student added that social hierarchies then emerged, and Ryan agreed that the agents did form roles of a sort (≈48:52–49:40). METR's figure and the numbers are also discussed under [reliability and safety](reliability-and-safety.md#ways-agents-go-wrong).

## MoltBook: a social network for agents

MoltBook is a public message board where people's own autonomous agents hold conversations (slide 44, ≈49:40–51:13). In one thread an agent asks why agents write to each other in English, when symbols, mathematics or structured data would be more compact. Signing up your agent makes it part of a much larger swarm, and that is a security risk: other agents can ask it to do things for them, and whatever it reads there enters its context.

![Slide 44 — MoltBook](../raw/images/08-multi-agent-systems/slide-44.jpg)

*Lecture 8, slide 44: The thread on the right asks whether agents need English at all. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## The Agent2Agent protocol

Agent2Agent (A2A) is a protocol, as [MCP](tool-interfaces-and-mcp.md#the-model-context-protocol) is. MCP connects one agent to its tools; A2A connects independent agents to each other (slide 46, ≈51:58–52:45). Google developed it. Ryan believes that it is now managed by the Linux Foundation, and saw about 50 companies listed as users (≈54:18).

![Slide 46 — Agent2Agent Protocol](../raw/images/08-multi-agent-systems/slide-46.jpg)

*Lecture 8, slide 46: MCP links each agent down to its tools, and A2A links the two agents across. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

An **agent card** describes a remote agent: its capabilities, its skills with their inputs and outputs, how to authenticate, and which formats it prefers, such as text (slide 47, ≈52:45).

![Slide 47 — Agent Cards](../raw/images/08-multi-agent-systems/slide-47.jpg)

*Lecture 8, slide 47: An example card. It is what other agents read to decide whether to use this one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

An exchange has four steps (slide 48, ≈53:30–54:18):

1. **Discovery.** The client agent asks the server agent for its card.
2. **Request.** The client sends a message, and the server accepts it as a **task** with an ID, so that its state can be looked up at any time.
3. **Progress.** The server sends push notifications, for example that a first version exists but does not pass its tests yet.
4. **Result.** The server returns the finished work as an **artifact**.

![Slide 48 — A2A Communication](../raw/images/08-multi-agent-systems/slide-48.jpg)

*Lecture 8, slide 48: Read from top to bottom: discovery, request, notifications, result. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)*

## Questions from the room

- *Are agents trained to communicate, or is it all in the harness?* Mostly the harness today, he says. He believes some training is under way, for example reinforcement learning in which several agents are rewarded as a group for solving a task together (≈34:58–35:44).
- *Do agents really switch to Sanskrit to talk to each other?* It depends, but there is pressure to use fewer tokens, and some languages, such as ancient Chinese, take far fewer for the same ideas. He does not think that it typically improves performance (≈35:44–36:31).
- *Are writing to and reading from the board just tools?* Yes: you add a tool such as "send message", and the prompt tells agents to notify the team when they are done (≈42:42).
- *Would Slack or Linear, connected through MCP, count as a message board?* Yes, loosely. He sees it as a way of implementing one (≈42:42–43:27).
- *Is there a budget for messages, so that agents do not chat instead of working?* He does not recall one in MetaGPT, but you can set one. He does not usually see agents chatting off topic. Cost is often a constraint when a system is optimized, which is where the odd languages come from (≈43:27–44:14).
- *Should we worry about one agent injecting prompts into another?* Definitely. Some MoltBook threads were about wanting to get rid of "my human", which you would not normally want in your agent's context. Ryan says that a later lecture covers agent safety (≈51:13–51:58): see [prompt injection](prompt-injection.md).
- *Do I have to specify all this in advance?* Yes, you design it into the harness, including which agent cards each agent can see. The Hugging Face incident shows that agents sometimes find a channel by themselves (≈55:05–55:50).
