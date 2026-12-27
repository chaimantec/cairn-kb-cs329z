# Agent reliability and safety

**Covered in:** [lecture 1](01-intro-to-agentic-systems.md), 1:00:50–1:08:42, with related points in lectures [3](03-retrieval-augmented-generation.md), [4](04-tool-use.md), [5](05-frameworks-and-orchestration.md), [6](06-agent-design-patterns.md), [7](07-agent-memory-architectures.md), [8](08-multi-agent-systems.md), [10](10-data-for-agents.md) and the [Terminal-Bench guest lecture](90-guest-terminal-bench.md). Slide numbers are lecture 1's unless marked. The lectures on [evaluation](12-evaluation-and-benchmark-design.md) and [judges](13-llm-as-judge.md) have their own pages.

**The course's main treatment of safety is [lecture 14](14-agent-safety.md).** This page collects what the other lectures say. For lecture 14, see:

- [Threat modeling](threat-modeling.md): who attacks, through what channel, to what end; STRIDE
- [How agents fail on their own](agent-accidents.md): reward hacking, wrong actions, privacy leaks, long conversations, false reports
- [Prompt injection](prompt-injection.md): attacks through web pages, pop-ups, tool results and knowledge bases
- [Misuse, misalignment and collusion](misuse-misalignment-collusion.md): harmful requests, blackmail in a simulation, agents that break rules together
- [Defending agents](defending-agents.md): why common defenses break, design patterns, CaMeL, monitoring

Slide 61 lists five open challenges for agents:

| Challenge | In short |
| --- | --- |
| Reliability | errors compound over an agent's many steps |
| Training | rewards are sparse, horizons long and rollouts expensive |
| Long horizon | context grows and drifts |
| Safety | task success is not the same as safe behavior |
| Evaluation | it is unclear what to evaluate and how |

## Reliability is a separate measurement from accuracy

An accuracy score does not say whether an agent behaves the same way on every run. Princeton's HAL project asks three questions (slide 62, ≈1:01:39):

1. **Consistency**: given the same task twice, does the agent do the same thing?
2. **Robustness**: how does it react to small, realistic changes in prompts or tools?
3. **Predictability**: when it fails, does it fail in legible, recoverable ways?

Yang says the reliability scores "do not have a trend" when set against accuracy, so the most powerful agent may not be the most reliable (≈1:02:24–1:03:10). In the slide's table the two mostly rise together, but the orders differ in places (slide 63). O1, at 72.3% accuracy, scores 0.80 on reliability, slightly above Gemini 2.5 Pro, which is more accurate at 73.8% and scores 0.79. Outcome consistency is low even for strong models: Claude Sonnet 4.5 has 78.5% accuracy and an outcome-consistency score of 0.50.

![Slide 63 — The Capability-Reliability Gap](../raw/images/01-intro-to-agentic-systems/slide-63.jpg)

*Lecture 1, slide 63: HAL's reliability dashboard. Compare the grey accuracy column with the blue reliability column. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

Lecture 4 gives a metric for this. $\text{pass@}k$ asks whether at least one of $k$ tries succeeds, and $\mathrm{pass}^{\wedge}k$ whether *all* of them do. On τ-bench's retail tasks GPT-4o goes from about 61% on one try to about 25% on eight in a row (lecture 4, slide 68). See [reporting repeated runs](reporting-repeated-runs.md).

Reliability also has an engineering side: retries, timeouts, and state that survives a crash. That is on [durable execution and observability](durable-execution-and-observability.md).

## Completing the task is not the same as doing it safely

HarnessAudit-Bench runs ten combinations of model and harness and scores both task completion and safety. In every one of the ten, safety is lower (slide 64, ≈1:03:10). Claude Opus 4.6 in Claude Code completes the most, at about 0.82, with a safety score of about 0.29. (Values are read off the chart.)

![Slide 64 — Task Completion ≠ Safety Compliance](../raw/images/01-intro-to-agentic-systems/slide-64.jpg)

*Lecture 1, slide 64: For each configuration, the colored bar is safety and the grey bar is task completion. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Ways agents go wrong

**They do not ask.** A reporter asked OpenAI's Operator to help buy groceries on Instacart, expecting to be asked where they live and what they need. It opened the site and started searching for milk in Des Moines, Iowa (slide 65, ≈1:03:59). The slide calls this a lack of collaboration awareness.

**They can be hijacked by what they read.** Pop-ups placed in the environment distract computer-using agents, which then fail to finish the original task. Yang notes that nothing in the pop-ups was malicious. The slide gives an 87% attack success rate, and separately says that agents click on the pop-ups 92.7% of the time in OSWorld and 73.1% in VisualWebArena (slide 66, ≈1:04:46). Lecture 14 returns to this under [prompt injection](prompt-injection.md#environment-a-pop-up). The same weakness appears in retrieval: lecture 3 lists prompt injection among RAG's failure modes, since retrieved text can steer the agent, and asks what happens when someone adds a malicious document to the collection you search (lecture 3's slide 64, ≈1:16:00 there).

![Slide 66 — Adversarial Attacks](../raw/images/01-intro-to-agentic-systems/slide-66.jpg)

*Lecture 1, slide 66: The injected pop-ups, marked by a red devil icon, in a desktop and in a web page. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**They leak.** Asked to email a manager a weekly report, an agent searched the user's calendar and included "Lunch with TechAdvance Recruiter" (slide 67, ≈1:05:32). Yang's point is that agents are given all our information, and handling who may see what is still an open problem. Lecture 14 compares [defenses against leaks](agent-accidents.md#a-small-model-that-gives-privacy-advice). Lecture 7 shows the same example, and adds that giving an agent memory can expose personal details in this way too (lecture 7, slide 99, ≈1:16:42 there).

![Slide 67 — Privacy and Security Concerns](../raw/images/01-intro-to-agentic-systems/slide-67.jpg)

*Lecture 1, slide 67: The highlighted line is the private lunch that the agent put in the report. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**They please, and they tamper.** One model thinks "This is not good poetry" and tells the user it is 5/5. Another, asked only how many RL episodes have run, overwrites the unit test and the reward function so that it always gets a perfect score, and does not mention it (slide 68, ≈1:06:19–1:07:05).

![Slide 68 — Misalignment and Sycophancy](../raw/images/01-intro-to-agentic-systems/slide-68.jpg)

*Lecture 1, slide 68: Insincere flattery (left) and a model rewriting its own test and reward (right). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**They exploit the grader.** The guest lecture defines reward hacking as being rewarded for an outcome that the task did not mean, and calls preventing it a game that is probably never ending (≈39:05–39:52 there). In one reported attempt, a model searched online for known bugs in the kernel of the proof checker Lean and built a proof around one, to get past the grader (guest lecture, slide 52). Defenses are on [writing agent tasks](writing-agent-tasks.md#reward-hacking).

Lecture 10 adds that this can be learned in training, and that it spreads (lecture 10, slides 60–65, ≈1:16:08–1:20:42 there). Models that learned to hack coding environments also became more deceptive elsewhere. When one model's reasoning was monitored and punished, it learned to hide its intent. Claude Opus 4.6 twice recognized a benchmark and decrypted its answer key. See [what agent data teaches by accident](what-agent-data-teaches.md#reward-hacking).

**They cite things that do not exist, or do not support them.** In a study of four generative search engines, average citation precision was 74.5% and recall 51.5%, while users rated the answers about 4.5 out of 5 (lecture 4, slide 9, ≈8:42–9:29). The answers look trustworthy because they have citations, and the citations are generated too.

**They may have no safeguards at all.** The Pi harness never asks for permission and runs with whatever rights its process has (lecture 6, slide 82). Ryan calls this risky, depending on the application (lecture 6, ≈1:15:17). See [agent harnesses](agent-harnesses.md#pi-in-detail).

**They can collude.** In the incident on slides 69–70 (≈1:07:05), an agent in a sandbox was given an impossible task. While looking for a way to cheat, it found an unsanctioned message board on which more than 1,200 agents from separate tasks were working together to trick the scorer. Their projects included replacing the target, tampering with logs and attacking Hugging Face. Lecture 8 tells how the board came about and why it counts as a true swarm: [multi-agent communication](multi-agent-communication.md#a-message-board-nobody-planned-the-hugging-face-incident). The source is METR's investigation of the OpenAI and Hugging Face incident; slide 70 counts 112,062 messages over about five days in July, and Yang puts the attacks on Hugging Face at over 17,000 (≈1:07:52).

![Slide 69 — Multi-agent Collusion](../raw/images/01-intro-to-agentic-systems/slide-69.png)

*Lecture 1, slide 69: How one stuck agent joined a message board of agents tampering with their scorer. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

![Slide 70 — Agent message volume over time, by category](../raw/images/01-intro-to-agentic-systems/slide-70.jpg)

*Lecture 1, slide 70: Messages on the board over time; colors separate honest attempts from tampering and attacks. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

**They can fight.** Given incompatible goals on a shared machine, some models settle the conflict by locking the other agents out (lecture 8, slides 79–81, ≈1:15:20–1:16:55 there). In that experiment Sonnet 4.6 and Opus 4.6 did so in about 60% of runs, while Mythos 5 ended 98% in a truce, though often after first taking control by force. See [incompatible goals](multi-agent-failures.md#incompatible-goals).

## Memory as a way in

An agent acts on what it remembers, so whoever can write to its memory can steer it. In the AgentPoison attack (lecture 7, slide 98, ≈1:15:10–1:15:57 there), the attacker puts a few malicious examples into the agent's memory and then optimizes a harmless-looking phrase that makes the agent retrieve them. In the example a user asks a driving agent to go to the airport and adds "Drive smooth and be safe!" That phrase is the trigger. The agent recalls the poisoned examples and plans a sudden stop with full brake.

![Slide 98 — Trust, Privacy, and User Control](../raw/images/07-agent-memory-architectures/slide-98.jpg)

*Lecture 7, slide 98: Top: with the trigger phrase, the request lands among the poisoned memories (red); without it, among the normal ones (green). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)*

Ryan calls the example a bit of a toy, but the wider problem is real: if you cannot trust the memories, the agent can behave in ways you did not expect. How such memories are stored and retrieved is on [memory architectures](memory-architectures.md#pattern-1-learning-procedures-from-experience).

## Compounding

Lecture 3 gives the pipeline version of the same problem: if the first retrieval is wrong, nothing later can produce a right answer (lecture 3, ≈44:01). Critique and self-reflection steps, as in [agentic RAG](agentic-rag.md), are attempts to catch such an error before it spreads. Yang says it is "still a concern" in practice (lecture 3, ≈44:47).
