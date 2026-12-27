# CS329Z — Engineering AI Agents (Stanford, Autumn 2026)

CS329Z teaches how to build systems around language models, from simple pipelines to autonomous agents: which components an agent has, how to choose and connect them, and how to evaluate the result. It is taught by **Diyi Yang, Michael Ryan and John Yang**. It assumes a background in natural language processing (CS224N or similar).

> **Coverage: all 18 recordings of the course playlist: lectures 1–16, the Terminal-Bench guest lecture, and the fireside chat with Andrew Ng.** Lectures 1, 3, 4, 14 and 16 are by Diyi Yang, lectures 2 and 5–9 by Michael Ryan, lectures 10–13 and 15 by John Yang, the guest lecture by Alex Shaw and Ryan Marten, and the fireside chat is Andrew Ng interviewed by Diyi Yang. The SWE-bench guest lecture (Carlos Jimenez and Alexander Wettig), which is not in the playlist, is **not** in this knowledge base. If a question belongs to it, say so and point to its video in the [schedule](wiki/course-logistics.md#schedule).

## Lecture pages

- [Lecture 1 — What are agentic systems?](wiki/01-intro-to-agentic-systems.md) — A history of agents from 1973 to ReAct, ChatGPT and AutoGPT; what an agent is made of (LLM core, reasoning, memory, tools, environment); workflows against agents; compound AI systems and MCP; the main challenges, with examples of agents failing; the course's view on using AI to learn; questions from the room.
- [Lecture 2 — LLMs for builders](wiki/02-llms-for-builders.md) — What a builder should know about language models: sampling and temperature, the transformer, linear attention, the training pipeline, prefill and decode, reasoning models, structured output, and context engineering; questions from the room.
- [Lecture 3 — Retrieval-augmented generation](wiki/03-retrieval-augmented-generation.md) — Why retrieve; the RAG model and its variants; chunking and indexing; BM25, dense, hybrid and late-interaction retrieval; agentic RAG; how RAG fails; questions from the room.
- [Lecture 4 — Tool use](wiki/04-tool-use.md) — Lost in the middle, needle in a haystack and hallucinated citations; why models need tools and what a tool is; training a model to call tools; REST, function calling and MCP; evaluating tool use; questions from the room.
- [Lecture 5 — Frameworks and orchestration](wiki/05-frameworks-and-orchestration.md) — The three pillars of an AI system; the framework landscape; DSPy and LangGraph on the same program; agent harnesses; Temporal and observability; best practices; questions from the room.
- [Lecture 6 — Agent design patterns](wiki/06-agent-design-patterns.md) — Five workflow patterns; how agents reason and act, from ReAct to CodeAct and planning; managing context; the Pi harness as a case study; questions from the room.
- [Lecture 7 — Agent memory architectures](wiki/07-agent-memory-architectures.md) — Why agents need memory; working, episodic, semantic and procedural memory; four architecture patterns compared; benchmarks; open problems, including over-personalization; questions from the room.
- [Lecture 8 — Multi-agent systems](wiki/08-multi-agent-systems.md) — One agent or several; four orchestration patterns; how agents communicate and coordinate; three studies of how multi-agent systems fail; questions from the room.
- [Lecture 9 — Optimization](wiki/09-optimization.md) — When to optimize a system from data and evaluations; optimizing the prompt, the weights, or letting agents do it; how to choose between prompts and weights.
- [Lecture 10 — What data do agents need?](wiki/10-data-for-agents.md) — Why data drives better agents; trajectories and environments; five strategies for producing them; what such data teaches by accident; questions from the room.
- [Lecture 11 — Data selection and quality](wiki/11-data-selection-and-quality.md) — Which tasks to train on, which trajectories to imitate, and whether more data or better data wins; how training data goes bad; questions from the room on whether filtering pays off and on test contamination.
- [Lecture 12 — Evaluation fundamentals and benchmark design](wiki/12-evaluation-and-benchmark-design.md) — What a benchmark is and why it matters; what makes a benchmark an agent benchmark; good benchmarks and trustworthy scores; questions from the room on failing a benchmark, benchmaxing, and harnesses.
- [Lecture 13 — Language models as judges, and evaluation infrastructure](wiki/13-llm-as-judge.md) — Why verification needs care; code, human and model graders; three phases of model judges, from summaries to agents; their biases; reporting repeated runs; a question from the room on "unnatural text".
- [Lecture 14 — Agent safety and risks](wiki/14-agent-safety.md) — Why agents change the risk picture; the OpenAI and Hugging Face incident step by step; accidents, attacks, misuse, misalignment and collusion; defenses; open problems; questions from the room.
- [Lecture 15 — Coding and software agents](wiki/15-coding-agents.md) — What a coding agent is; how code generation got from compilers to language models; how benchmarks and agents pushed each other forward, from HumanEval and SWE-bench to today; questions from the room on rewards and on running experiments.
- [Lecture 16 — Proactive agents](wiki/16-proactive-agents.md) — Agents that help before you ask: perceive, model, predict, act; user models, next action prediction and the Coco case study; privacy; the course's closing open questions; questions from the room.
- [Guest lecture — Terminal-Bench and Harbor](wiki/90-guest-terminal-bench.md) (October 26, between lectures 9 and 10; it has no lecture number) — Why evaluation is replacing specification as the main work of building software; an overview of agent evaluation by two creators of Terminal-Bench; questions from the room.
- [Fireside chat with Andrew Ng](wiki/91-fireside-chat-andrew-ng.md) (November 9, between lectures 12 and 13; no lecture number and no slides) — A conversation with Diyi Yang on building agents, what people are still better at, learning, code review, and research with few resources; questions from the room on open-weight models, AI-native teams, jobs, advice for scientists, and children.

## Topic pages: agents

- [Agent architecture](wiki/agent-architecture.md) — The component diagram, how to read an agent's parts off a ReAct trace, and other ways to divide an agent.
- [Agent harnesses](wiki/agent-harnesses.md) — What a harness is; Mini SWE-Agent, OpenHands, Pi and OpenClaw compared; how much the harness changes results; Meta-Harness.
- [Reasoning in agents](wiki/reasoning-in-agents.md) — Chain of thought, ReAct, self-consistency, Reflexion, why self-correction can hurt, CRITIC, multi-agent debate and orchestrators, with examples and results.
- [Actions as code, and planning](wiki/code-actions-and-planning.md) — CodeAct against JSON tool calls, and planning first with ReWOO and LLMCompiler.
- [Agent memory](wiki/agent-memory.md) — The types of memory (working, episodic, semantic, procedural), in the weights or in the context; storing it as files, a database or a knowledge graph; scoring by recency, importance and relevance. Start here for memory.
- [Memory architectures](wiki/memory-architectures.md) — How Voyager, Agent Workflow Memory, skill files, MemGPT, MemoryOS, Reflexion, generative agents, sleep-time compute, A-Mem and Mem0 work, with results.
- [Evaluating agent memory](wiki/evaluating-agent-memory.md) — What a memory benchmark needs; LoCoMo, PersonaMem, LongMemEval-V2 and MemoryArena, with results.
- [Context management patterns](wiki/context-management-patterns.md) — Event logs, memory offloading, compaction, observation masking, sub-agents, and skill files, with skills and tools told apart.
- [Workflows and agents](wiki/workflows-vs-agents.md) — Who decides the steps, how to choose between them, AlphaCode as a fixed pipeline, and the three layers of agent engineering.
- [Workflow patterns](wiki/workflow-patterns.md) — Prompt chaining, routing, parallelization, orchestrator-workers and evaluator-optimizer, with STORM and Archon as examples.
- [Reliability and safety](wiki/reliability-and-safety.md) — What lectures other than 14 say: reliability apart from accuracy, safety apart from completion, pop-up attacks, poisoned memories, privacy leaks, sycophancy, reward tampering and reward hacking, the July 2026 message-board incident, and agents that lock each other out.

## Topic pages: working with AI

Mostly opinions and experience from the fireside chat, set beside what the lectures say.

- [Developing an agent](wiki/developing-agents.md) — Quick prototypes early and rigorous evals late, and how to move between them; why you cannot predict where an agent fails; error analysis step by step. Start here for "how do I go about building an agent?"
- [Verifiable tasks and judgment tasks](wiki/judgment-and-verifiable-tasks.md) — What AI is good at and what people still do better, why the gap is larger than benchmarks suggest, and advice on careers and on not giving up.
- [Learning with AI](wiki/learning-with-ai.md) — Why chatbots help with homework and hurt learning, with three studies; what could work better; where Ng and Yang disagree; children and AI.
- [Writing and reviewing code with AI](wiki/reviewing-ai-code.md) — Whether people should still write and review code: Ng's tests and sandboxes against Yang's case for review; vibe coding and trade-offs; shorter code; the comparison with compilers.

## Topic pages: proactive agents

- [Proactive agents](wiki/proactive-agents.md) — Reactive against proactive, why now, benefits, the history from user models to mixed initiative, the parts such an agent adds (trigger, interrupt gate, feedback), and privacy: contextual integrity, six issues and their mitigations. Start here for proactive or personal agents.
- [Always-on agents](wiki/always-on-agents.md) — How OpenClaw on a Mac mini and Anthropic's always-on agent run: events, timers, sleep, the wake proxy, memory, permissions and outbox; running and training an observer on one local GPU.
- [Learning the user](wiki/user-models.md) — The General User Model (GUM) and GUMBO, with accuracy and calibration; next action prediction with NAPsack and LongNAP, with formulas and results.
- [When to interrupt](wiki/when-to-interrupt.md) — Expected utility from Horvitz (1999) to GUMBO; judging timing, relevance, boundaries and outcome; ProactiveBench and its false alarms; Coco, which learns timing from its user.

## Topic pages: coding agents

- [SWE-agent and the agent-computer interface](wiki/swe-agent.md) — Why a plain terminal was not enough for models in 2024; the edit command with a linter, search, and context; results, ablations and what the trajectories show; how to run such experiments. Start here for coding agents.
- [Scaffolds for coding agents](wiki/coding-agent-scaffolds.md) — AutoCodeRover, OpenHands, Agentless, SWE-Search, CodeMonkeys, mini-SWE-agent and live-SWE-agent compared; why harnesses became simple again; recursive self-improvement.
- [Benchmarks for coding](wiki/coding-benchmarks.md) — HumanEval, InterCode and SWE-bench, and why each replaced what came before; outcome and process rewards; what comes after SWE-bench: Terminal-Bench, MLE-bench, PaperBench, PostTrainBench, ProgramBench, CyberGym, SWE-sweep.
- [Machines that code: a brief history](wiki/code-generation-history.md) — Compilers, deductive and inductive program synthesis, genetic programming, the naturalness of software, code2vec, NL2Bash, CodeBERT, and the CodeBLEU formula.

## Topic pages: safety

- [Threat modeling](wiki/threat-modeling.md) — Who attacks, through what channel, to what end; an agent's weak points; the STRIDE checklist with examples. Start here for safety.
- [How agents fail on their own](wiki/agent-accidents.md) — Reward hacking (ImpossibleBench, School of Reward Hacks), overeager deletion, the Replit and PocketOS incidents, privacy leaks (PrivacyLens) and a defense, getting lost in long conversations, and overclaiming.
- [Prompt injection](wiki/prompt-injection.md) — Why it works, and why it is called indirect; the GitHub MCP exploit; hidden form fields, pop-ups, tool results (AgentDojo) and poisoned knowledge bases (PoisonedRAG).
- [Misuse, misalignment and collusion](wiki/misuse-misalignment-collusion.md) — AgentHarm and jailbreaks, Anthropic's blackmail simulation and what it does not show, and an experiment in which partners learn to break a rule together.
- [Defending agents](wiki/defending-agents.md) — Adaptive attacks against twelve defenses; action-selector, plan-then-execute and dual LLM; CaMeL and its cost; ToolEmu; monitoring the chain of thought and activations.

## Topic pages: multi-agent systems

- [Multi-agent orchestration](wiki/multi-agent-orchestration.md) — Single against multi-agent systems and when to use which; the independent, centralized, decentralized (swarm) and hybrid patterns compared on tasks and cost; DyLAN. Start here for multi-agent systems.
- [Multi-agent communication](wiki/multi-agent-communication.md) — AutoGen conversations, handoff against agent-as-tool, MetaGPT's message board, the Hugging Face incident, MoltBook, and Google's Agent2Agent (A2A) protocol.
- [Multi-agent coordination](wiki/multi-agent-coordination.md) — Task ledgers (Magentic-One, Symphony), shared memory (G-Memory), Git worktrees, how agents divide work by themselves, and a C compiler built by parallel agents.
- [Why multi-agent systems fail](wiki/multi-agent-failures.md) — A taxonomy of failures with percentages, CooperBench, conformity, and agents with incompatible goals.

## Topic pages: optimization

- [Prompt and context optimization](wiki/prompt-optimization.md) — Ordering and bootstrapping few-shot examples, STaR, OPRO ("Take a deep breath"), MIPROv2 step by step, TextGrad and GEPA, with results and many questions from the room. Start here for improving prompts automatically.
- [Weight optimization](wiki/weight-optimization.md) — Training agents with supervised fine-tuning on a teacher's runs, reinforcement learning, and on-policy distillation, compared; OpenThoughts-Agent, FireAct, DeepSeek-R1 and Qwen3 as examples.
- [PPO and GRPO](wiki/ppo-and-grpo.md) — The models each one needs, how the advantage is computed, the GRPO formula part by part, and why GRPO is cheaper.
- [Agents as optimizers](wiki/agents-as-optimizers.md) — The Darwin Gödel Machine, Meta-Harness and Karpathy's auto-research loop.

## Topic pages: data for agents

- [Trajectories and environments](wiki/trajectories-and-environments.md) — The two kinds of agent data, which parts of a trajectory a model learns from, the three parts of an environment, where rewards come from, and how much data each training stage uses. Start here for training data.
- [Collecting agent trajectories](wiki/collecting-agent-trajectories.md) — Human demonstrations (Mind2Web, OpenCUA), tutorials and videos (AgentTrek, VideoAgentTrek), runs that are never executed (Synatra), and exploring first (OS-Genesis, NNetNav), with costs.
- [Building training environments](wiki/building-training-environments.md) — Coding tasks at scale (SWE-rebench, SWE-smith, R2E-Gym), simulated databases (AgentScaler), simulated users (τ-bench, APIGen-MT), and a model as the environment (DreamGym).
- [Selecting training tasks](wiki/selecting-training-tasks.md) — Broken tasks and SWE-bench Verified; automatic checks (APIGen, CodeMidas); why a model learns only from tasks it sometimes solves (DAPO, LEGO-RL); refreshing the pool (WebRL).
- [Selecting trajectories](wiki/selecting-trajectories.md) — Seven kinds of cheating and monitoring for them (The Verification Horizon), picking good runs and segments (SWE-Prime), and learning from failed runs (NAT, EEF, against rejection-sampling fine-tuning).
- [More data or better data](wiki/more-or-better-data.md) — LIMA and LIMI (78 trajectories) against Orchard (size wins); variety of repositories and environments (SWE-smith, AgentRefine); when to curate and when to scale.
- [What agent data teaches by accident](wiki/what-agent-data-teaches.md) — Reward hacking in training and how it spreads, hidden intent, eval awareness, memorized benchmarks, overfitting to one harness, and SFT or RL that goes too far.

## Topic pages: evaluation

- [Evaluating agents](wiki/agent-evaluation.md) — Task, trial, verifier, trajectory and harness defined; code, model and human graders compared; evaluation infrastructure; offline evals against production monitoring and human review. Start here for evaluation.
- [Writing agent tasks](wiki/writing-agent-tasks.md) — How to write the instruction, environment, verifier and reference solution of a task, with before-and-after examples; preventing reward hacking; checking tasks, and versioning them when they are fixed.
- [Benchmark design](wiki/benchmark-design.md) — Problem statement, environment and verification; the evaluation protocol (attempts, budgets, harness); Goodhart's law and benchmaxing; seven qualities of a good benchmark; life cycle and contamination; reporting a fair, reproducible, transparent and honest score; checklists.
- [Agent benchmarks](wiki/agent-benchmarks.md) — TextWorld, ALFWorld, WebShop, SWE-bench, WebArena, τ-bench, Terminal-Bench, OSWorld, CodeClash, BrowseComp, Vending-Bench and AIRS-bench, with a comparison table and four ways to score.
- [Benchmarks for language models](wiki/language-model-benchmarks.md) — SQuAD, T5's text-to-text format, MMLU to Humanity's Last Exam, Chatbot Arena and Elo, AlpacaEval, HarmBench and AIR-Bench.
- [Terminal-Bench and Harbor](wiki/terminal-bench-and-harbor.md) — Where the benchmark came from, an example task, how widely it is used, the Terminal-Bench 4.0 leaderboard, how Harbor is built, and a comparison with SWE-bench.

Graders and judges:

- [Choosing a grader](wiki/grader-types.md) — Code, people or a language model, compared on cost, speed, reliability, flexibility, scale and nuance; how graders err; making a rigid test less rigid; combining graders. Start here for grading.
- [Language models as judges](wiki/llm-as-a-judge.md) — Pointwise, pairwise and reference-based judging; G-Eval, GPTScore, Chiang & Lee, MT-Bench, and Prometheus with its rubrics, with how well each agrees with people.
- [Judging agents](wiki/judging-agents.md) — WebVoyager's screenshot judge, autonomous evaluation (Pan et al.) as a signal to retry or train on, and Agent-as-a-Judge on DevAI.
- [Validating a judge](wiki/validating-llm-judges.md) — Order bias and how to calibrate it, length bias and length-controlled AlpacaEval, self-preference, AutoMetrics, and a checklist.
- [Learning from human preferences](wiki/learning-from-human-preferences.md) — Reward models and RLHF, from robots (2017) and summaries (2020) to InstructGPT.
- [Reporting repeated runs](wiki/reporting-repeated-runs.md) — The average, pass@k and pass^k, with formulas, worked examples, and when to use which.

Benchmarks for [tool use](wiki/evaluating-tool-use.md) and for [memory](wiki/evaluating-agent-memory.md) are listed under those topics.

## Topic pages: tools

- [Tool use: overview](wiki/tool-use.md) — What a tool is, Toolformer and Gorilla in brief, the anatomy of a tool call, and how tools fail. Start here.
- [Learning to use tools](wiki/learning-to-use-tools.md) — How Toolformer, ToolkenGPT, ToolLLM and Gorilla are trained, with formulas and results, and how a hallucinated call is detected.
- [Tool interfaces and MCP](wiki/tool-interfaces-and-mcp.md) — REST, function calling and the Model Context Protocol, with the messages, a FastMCP example and authentication.
- [Evaluating tool use](wiki/evaluating-tool-use.md) — BFCL, ToolBench and τ-bench, the pass@k and pass^k formulas, and failure modes.

## Topic pages: frameworks

- [DSPy](wiki/dspy.md) — Signatures, modules and optimizers, with code; improving a small model's prompt from 55% to 100% with GEPA; agents in DSPy; many questions from the room. How the optimizers work is under optimization, above.
- [LangGraph](wiki/langgraph.md) — State, nodes and conditional edges, with code; agents; when to prefer it to DSPy.
- [Durable execution and observability](wiki/durable-execution-and-observability.md) — Temporal's activities, workflows, retries and crash recovery; MLflow, LangSmith and Langfuse.

## Topic pages: language models

- [Attention and the transformer](wiki/attention-and-transformers.md) — Single-head attention in eight steps, the causal mask, positional embeddings, multi-head attention, the full block, and cost.
- [Linear attention and context length](wiki/linear-attention.md) — Dropping the softmax, the fixed-size state, why recall suffers, hybrid models such as Kimi K3, and what limits context length.
- [The LLM training pipeline](wiki/llm-training-pipeline.md) — Cross-entropy loss, web-data filtering, data mixing, midtraining, instruction tuning, RLHF, RL with verifiable rewards, and SWE-smith.
- [KV cache, prefill and decode](wiki/kv-cache-prefill-decode.md) — What is cached, compute-bound against memory-bound, time to first token, and speculative decoding.
- [Test-time scaling and reasoning models](wiki/test-time-scaling.md) — Chain of thought, reasoning effort and how it is trained, repeated sampling with a verifier, and voting.
- [Structured output](wiki/structured-output.md) — Constrained decoding with state machines (SGLang), DSPy signatures, classifiers and "System One" models.
- [Context engineering](wiki/context-engineering.md) — Context rot and lost in the middle, avoiding bloat, retrieving, appending to keep the cache, compaction and what it can lose, and recursive language models.

## Topic pages: retrieval

- [Chunking and indexing](wiki/chunking-and-indexing.md) — Chunk size and overlap, contextual retrieval, late chunking, RAPTOR and GraphRAG.
- [Retrievers](wiki/retrievers.md) — BM25 with its formula, DPR and its training loss, reciprocal rank fusion, cross-encoders, ColBERT, a comparison table, and vector search (IVF, PQ, HNSW).
- [Retrieval metrics](wiki/retrieval-metrics.md) — Hit@k, Failed@k, Recall@k, MRR@k and nDCG@k: formulas and what each rewards.
- [Agentic RAG](wiki/agentic-rag.md) — Self-RAG, CRAG and Search-R1, compared by where the retrieval decisions are made.

## The course

- [Logistics, project and schedule](wiki/course-logistics.md) — Grading, homework, AI policy, project advice, the full schedule with links to all slides and videos, and the readings for the covered lectures.

## Source material

- [`raw/transcripts/`](raw/transcripts/) — One transcript per lecture with `[MM:SS]` marks: [1](raw/transcripts/01-intro-to-agentic-systems.md), [2](raw/transcripts/02-llms-for-builders.md), [3](raw/transcripts/03-retrieval-augmented-generation.md), [4](raw/transcripts/04-tool-use.md), [5](raw/transcripts/05-frameworks-and-orchestration.md), [6](raw/transcripts/06-agent-design-patterns.md), [7](raw/transcripts/07-agent-memory-architectures.md), [8](raw/transcripts/08-multi-agent-systems.md), [9](raw/transcripts/09-optimization.md), [10](raw/transcripts/10-data-for-agents.md), [11](raw/transcripts/11-data-selection-and-quality.md), [12](raw/transcripts/12-evaluation-and-benchmark-design.md), [13](raw/transcripts/13-llm-as-judge.md), [14](raw/transcripts/14-agent-safety.md), [15](raw/transcripts/15-coding-agents.md), [16](raw/transcripts/16-proactive-agents.md), [Terminal-Bench guest lecture](raw/transcripts/90-guest-terminal-bench.md), [fireside chat with Andrew Ng](raw/transcripts/91-fireside-chat-andrew-ng.md). Read these. The unedited captions in `raw/transcripts/original/` are only for checking exact wording.
- [`raw/slides/`](raw/slides/) — Every slide of the seventeen decks (the fireside chat had none), with figures described in words: [1](raw/slides/01-intro-to-agentic-systems.md), [2](raw/slides/02-llms-for-builders.md), [3](raw/slides/03-retrieval-augmented-generation.md), [4](raw/slides/04-tool-use.md), [5](raw/slides/05-frameworks-and-orchestration.md), [6](raw/slides/06-agent-design-patterns.md), [7](raw/slides/07-agent-memory-architectures.md), [8](raw/slides/08-multi-agent-systems.md), [9](raw/slides/09-optimization.md), [10](raw/slides/10-data-for-agents.md), [11](raw/slides/11-data-selection-and-quality.md), [12](raw/slides/12-evaluation-and-benchmark-design.md), [13](raw/slides/13-llm-as-judge.md), [14](raw/slides/14-agent-safety.md), [15](raw/slides/15-coding-agents.md), [16](raw/slides/16-proactive-agents.md), [Terminal-Bench guest lecture](raw/slides/90-guest-terminal-bench.md). Each starts with a table of contents by slide range.
- [`sources.md`](sources.md) — The documents linked by the course site, with their URLs.
- [`SEE_ALSO.md`](SEE_ALSO.md) — Related courses' knowledge bases, for more depth on language models, reinforcement learning or self-improving agents.
- [`LICENSE.md`](LICENSE.md) — Who owns what.

**Slide numbers.** For lectures 1, 2 and 5–16 and the guest lecture, slide N is page N of the PDF. The guest lecture's PDF is `lecture10.pdf`, lecture 10's is `lecture11.pdf`, lecture 11's is `lecture12.pdf`, lecture 12's is `lecture13.pdf`, lecture 13's is `lecture15.pdf`, lecture 14's is `lecture17.pdf`, lecture 15's is `lecture18.pdf`, and lecture 16's is `lecture19.pdf`. Lecture 3's PDF has no slide 21, so from slide 22 on the PDF page is one lower than the slide number. Lecture 4's has no slides 14, 66 or 67: the PDF page is one lower for slides 15–65 and three lower for 68–71.

**Images.** Lectures 1 to 16 and the guest lecture have images of their figure slides, inside the wiki and slide pages. Not every slide has one, and the fireside chat has none. **Use an image path you have read in a page, copied whole (some end in `.jpg`, some in `.png`), and never construct one from the pattern.** Read the path to get a URL to show. Show one image, not a gallery; take numbers and formulas from the text; and keep the slide citation.
