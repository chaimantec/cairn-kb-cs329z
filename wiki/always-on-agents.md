# Always-on agents: how they run

**Covered in:** [lecture 16](16-proactive-agents.md), 12:37–18:51 and 58:41–59:30. Slide numbers are lecture 16's. For what makes an agent proactive, see [proactive agents](proactive-agents.md).

"Always on" does not mean that a model is running all the time. Each run is brief, but the cycle never stops (slide 20). The question is what wakes the agent, and what it keeps between runs.

## OpenClaw: a small computer and a cloud model

A setup that many people ran a few months before the lecture has three parts (slide 17, ≈12:37–13:26):

1. **Your phone.** You write to the agent in a chat app such as Telegram, WhatsApp or iMessage.
2. **A Mac mini at home.** The OpenClaw Gateway receives the message and does the work. It is always on, reads your files and controls your apps. It does not run the model.
3. **A model in the cloud,** paid per use. It streams the answer back.

![Slide 17 — OpenClaw: Mac Mini and Cloud API](../raw/images/16-proactive-agents/slide-17.jpg)

*Lecture 16, slide 17: The gateway in the middle is always on; the model on the right is called only when needed. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

People choose the Mac mini because the agent can read local files and control apps there. "But this is also where the risk is" (≈13:26).

An agent is described by four things (slide 18, ≈14:14): **instructions** (what the job is, and where it stops), **skills** (steps to follow each time), **plugins and MCP** (tools shared between agents), and **automations** (runs without being asked, for example on a schedule). The last one matters most for a proactive agent. [Agent harnesses](agent-harnesses.md) compares OpenClaw with other harnesses.

### The wake proxy

The model can also run on a GPU of its own, which should sleep when nobody needs it. In the setup on slide 18 the gateway stays on a CPU machine that is always on, and a **wake proxy** sits between it and the GPU (≈14:14–15:02). A status check does not wake the GPU. A real chat request does. After some idle time the GPU is paused again.

![Slide 18 — OpenClaw: Agents and Templates](../raw/images/16-proactive-agents/slide-18.jpg)

*Lecture 16, slide 18: The wake proxy (middle column) answers status checks itself and wakes the GPU (right) only for real requests. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

## Anthropic's always-on agent

Most of the timeline is sleep, when no tokens are spent. When an event arrives, such as a webhook, a session starts, the agent loop runs, and the run writes back what the next one needs. Then it sleeps again (slide 19, ≈15:48).

![Slide 19 — Always-On Agent (Anthropic 2026)](../raw/images/16-proactive-agents/slide-19.jpg)

*Lecture 16, slide 19: One short run between long stretches of sleep. It reads the stored state at the start and writes to it at the end. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Slide 20 follows one event through the parts (≈16:33–17:19):

- **Event inbox and timers** start a run. A run can set a timer for later.
- **Memory** is read at the start, and updated with what was learned.
- **Permissions** are checked at every tool call. An always-on agent without proper permission control is a serious risk (≈16:33).
- **Outbox.** The run sends you something, or decides to say nothing. Your reply is an event, and may start the next run.

## Three designs compared

| | OpenClaw | Anthropic | [General User Model](user-models.md) |
| --- | --- | --- | --- |
| Wakes on | messages and scheduled automations | events and timers | what the user does on screen |
| Remembers in | Markdown files | memory files | statements about the user, with confidence |
| Acts through | skills, MCP servers | tools, within permissions | suggestions |

(Slide 22, ≈18:06.) The third is different in kind. Its perception is there all the time, and does not wait for a message or a timer.

## Running it on your own machine

An observer that sees your whole screen is easier to accept if nothing leaves the computer. In [Coco](when-to-interrupt.md#coco-learning-when-to-help), only the observer has to be local. The agent that does the work can still be a strong model behind an API (≈58:41). Yang covered this part in about two minutes, so the details below come mostly from slides 55–56.

Two ideas make a local observer fast enough (slide 55):

- **Look only when something changed.** The system compares screen frames and keeps those that differ by more than a threshold.
- **Observing comes first.** Revising runs in the background after a minute of idleness, and personalizing, that is training on your feedback, while the computer sleeps. A new observation interrupts it.

The first token then comes sooner, and the model can reuse more of its earlier calculations (≈58:41). See [KV cache](kv-cache-prefill-decode.md#what-the-kv-cache-is) for the second measure.

| | Model and machine | Naive | Coco |
| --- | --- | --- | --- |
| Time to first token | Qwen3.5-9B, RTX 5090 | 0.96 s | 0.55 s |
| | Qwen3.5-35B-A3B-FP8, DGX Spark | 1.75 s | 0.94 s |
| KV cache hit rate | Qwen3.5-9B, RTX 5090 | 27.1% | 45.2% |
| | Qwen3.5-35B-A3B-FP8, DGX Spark | 26.7% | 45.2% |

For the larger model the same slide also gives 2.8 seconds to the first token and 7.5 seconds in all, and says that this meets Coco's needs for real-time interaction. It does not explain how the 2.8 seconds relate to the 0.94 in the chart.

![Slide 55 — On-device/Local Compute for Proactive Agent](../raw/images/16-proactive-agents/slide-55.jpg)

*Lecture 16, slide 55: Which frames are kept (top left), what runs when (bottom left), and the gain over a naive setup (right, green against grey). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

One GPU can both run the observer and keep training it. An execution manager switches between the two. While the model is answering, a memory manager moves the training state to the computer's main memory, and brings it back when training resumes (slide 56, ≈59:30).

![Slide 56 — Deeper into the Agentic System Stack](../raw/images/16-proactive-agents/slide-56.jpg)

*Lecture 16, slide 56: Inference and training share one GPU; the training state (dashed) moves out to host memory and back. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)*

Whether always-on agents are affordable, and for whom, is one of the lecture's [open questions](16-proactive-agents.md#open-questions).
