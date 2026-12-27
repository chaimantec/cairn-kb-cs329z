# Course logistics, project and schedule

**Sources:** the course site's [home](https://cs329z.stanford.edu/), [logistics](https://web.stanford.edu/class/cs329z/logistics.html) and [project](https://web.stanford.edu/class/cs329z/project.html) pages as fetched on December 26, 2026, [lecture 1](01-intro-to-agentic-systems.md) (0:05–5:27), [lecture 3](03-retrieval-augmented-generation.md) (0:05–5:32), and the announcement slides of lectures 4–8, 11 and 16. The site says that dates may change, so check it for anything current.

CS329Z, *Engineering AI Agents*, is a 3-unit Stanford course, taught in Autumn 2026 by Diyi Yang, Michael Ryan and John Yang, with teaching assistants Owen Queen, Anusheh Chaudry, Shreyas Sharma and Houjun Liu. It met Mondays and Wednesdays, 1:30–2:50 p.m. The prerequisite is any of CS224N, CS224U, CS224V or CS336, or an equivalent background in natural language processing.

The description is worth quoting for what the course is about: students learn "how to engineer agentic systems: the full spectrum from simple LLM pipelines to compound AI systems to autonomous agents." They first build the components from scratch, then learn how frameworks such as DSPy abstract them.

## Grading

| Part | Weight |
| --- | --- |
| Project (proposal 5, midway report 5, midpoint demo 5, final submission 15, final demo 10) | 40% |
| Peer review (paper videos, midway demos, HW2 evaluations, final demos; 5 each) | 20% |
| Homework (two, 7.5 each) | 15% |
| Quizzes on the homework (two, 7.5 each) | 15% |
| Paper video, 10–15 minutes | 10% |

## Homework

- **HW1, Build an Agentic Harness** ([code](https://github.com/cs329z/assignment1-harness), released October 5, due October 30). Build a company's internal AI assistant with no agent framework: a chat-completion call and your own code. It starts with pipelines that retrieve and reason over an email archive and grows into a harness with tools, a terminal, memory and a human in the loop. Lecture 2's [context engineering](context-engineering.md), lecture 3's retrieval material, and lecture 5's comparison of [agent harnesses](agent-harnesses.md) lead into it.
- **HW2, Evaluate an Agent** ([code](https://github.com/cs329z/assignment2-harness), released November 1; lecture 11's slide 2 gives November 23 for the task and December 2 for the peer reviews). Design an evaluation suite for a given agent, with code-based graders, at least one LLM judge, tasks described by request, environment, stopping criteria and scorer, and an error analysis. The [Terminal-Bench guest lecture](90-guest-terminal-bench.md) was meant to lead into it, and it builds on parts of [Harbor](terminal-bench-and-harbor.md#harbor).

Each homework is followed by a closed-book quiz on your own design decisions. This knowledge base does not contain the assignments or solutions to them.

## AI policy

AI-generated code is allowed in homework and the project, provided you can validate and explain all of it, which oral examinations check. AI may not write the project reports, though it may help with brainstorming and feedback. Submitting work you do not understand is an Honor Code violation. Lecture 1 gives the reasoning: [use AI to learn, not to skip learning](01-intro-to-agentic-systems.md#use-ai-to-learn-not-to-skip-learning). [Learning with AI](learning-with-ai.md) adds Andrew Ng's view.

## The project

Teams of one to three design, build and evaluate an agentic system on a topic of their choice; the site says teams of three have led to the best outcomes. Reports use the ICLR format and need an AI-use disclosure at every stage.

Lecture 3 opens with advice on it (≈0:05–5:32, that lecture's slides 4–8):

- Choose a topic you are excited about, and ask what task the agent does, what research question drives it, what data or API it needs, which framework you will use, and how you will evaluate it.
- **Evaluate rigorously.** "A demo that works once" will not score highly. Say where the tasks come from, what counts as success, what the baselines are, and where the agent fails.
- Check that data, frameworks, compute and evaluation are all available. Missing one of them can sink a project (≈4:44).
- Get your data first, work every week, and aim for results that "teach us something" (≈4:44).

Suggested ideas include a syllabus reader that fills your calendar, a course-schedule optimizer, a research-paper agent, a campus-event recommender, a coding agent for one codebase, and a careful evaluation of an existing agent.

The proposal was due October 9, the midpoint demo and midway report November 6 (lecture 6's slide 2 gives November 4 for the demo and November 6 for the report), the demo day was December 9 (3:30–6:30 p.m., with at most 7 minutes to present and 3 for questions, says lecture 16's slide 2) and the final report was due December 11.

## Schedule

Lectures 1–16, the Terminal-Bench guest lecture and the fireside chat are covered in this knowledge base. The SWE-bench guest lecture is not, and is listed so that you can find its video. Two numbering systems are in use: the site's slide files count guest sessions, and the video titles do not, so from the first guest lecture on they differ: `lecture10.pdf` is the guest lecture, and the video called "Lecture 10" goes with `lecture11.pdf`.

| Date | Topic | Slides | Video |
| --- | --- | --- | --- |
| Sep 23 | [Introduction: what are agentic systems?](01-intro-to-agentic-systems.md) | [01](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf) | [video](https://youtu.be/DGI4vucR71w) |
| Sep 28 | [LLMs for builders](02-llms-for-builders.md) | [02](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf) | [video](https://youtu.be/Vr1NzH8bT44) |
| Sep 30 | [Retrieval-augmented generation](03-retrieval-augmented-generation.md) | [03](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf) | [video](https://youtu.be/psLc-46GqY0) |
| Oct 5 | [Tool use and function calling](04-tool-use.md) | [04](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf) | [video](https://youtu.be/s0S38lz6O7M) |
| Oct 7 | [Frameworks and orchestration](05-frameworks-and-orchestration.md) | [05](https://web.stanford.edu/class/cs329z/slides/lecture05.pdf) | [video](https://youtu.be/q0Q-Hy8TTps) |
| Oct 12 | [Agent design patterns and scaffolds](06-agent-design-patterns.md) | [06](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf) | [video](https://youtu.be/JC_pLC5EX_w) |
| Oct 14 | [Agent memory architectures](07-agent-memory-architectures.md) | [07](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf) | [video](https://youtu.be/qh5tP6PBZ6U) |
| Oct 19 | [Multi-agent systems](08-multi-agent-systems.md) | [08](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf) | [video](https://youtu.be/TlX_ft_PQIM) |
| Oct 21 | [Optimization](09-optimization.md) | [09](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf) | [video](https://youtu.be/e_m99aR7_3Q) |
| Oct 26 | [Guest: Ryan Marten and Alex Shaw on Terminal-Bench](90-guest-terminal-bench.md) | [10](https://web.stanford.edu/class/cs329z/slides/lecture10.pdf) | [video](https://youtu.be/7GW-9ug2nvw) |
| Oct 28 | [What data do agents need?](10-data-for-agents.md) | [11](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) | [video](https://youtu.be/HbgZFwWj4vY) |
| Nov 2 | [Data selection and quality](11-data-selection-and-quality.md) | [12](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf) | [video](https://youtu.be/y2cwbmOy12U) |
| Nov 4 | [Evaluation fundamentals and benchmark design](12-evaluation-and-benchmark-design.md) | [13](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) | [video](https://youtu.be/_iVIugwpiUI) |
| Nov 9 | [Fireside chat with Andrew Ng](91-fireside-chat-andrew-ng.md) | – | [video](https://youtu.be/aDHf1r6ZZRA) |
| Nov 11 | [LLM-as-judge and evaluation infrastructure](13-llm-as-judge.md) | [15](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) | [video](https://youtu.be/J61-q-mk9y0) |
| Nov 16 | Guest: Carlos Jimenez and Alexander Wettig on SWE-bench | – | [video](https://youtu.be/heiGKFgvJvk) |
| Nov 18 | [Agent safety and guardrails](14-agent-safety.md) | [17](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) | [video](https://youtu.be/svGRZtwuUs4) |
| Nov 30 | [Coding and software agents](15-coding-agents.md) | [18](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) | [video](https://youtu.be/kx6314HoVPI) |
| Dec 2 | [Proactive agents](16-proactive-agents.md) | [19](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf) | [video](https://youtu.be/qGPH0rxoBwE) |

## Readings for the covered lectures

- **Lecture 1:** Zaharia et al., [The Shift from Models to Compound AI Systems](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/); Weng, [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/); Kapoor et al., [AI Agents That Matter](https://arxiv.org/abs/2407.01502).
- **Lecture 2:** Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762); Katharopoulos et al., [Transformers are RNNs](https://arxiv.org/abs/2006.16236); Anthropic, [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
- **Lecture 3:** Lewis et al., [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401); Karpukhin et al., [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906); Khattab and Zaharia, [ColBERT](https://arxiv.org/abs/2004.12832).
- **Lecture 4:** Schick et al., [Toolformer](https://arxiv.org/abs/2302.04761); Patil et al., [Gorilla](https://arxiv.org/abs/2305.15334); [Model Context Protocol specification](https://modelcontextprotocol.io/specification/2025-06-18), revision 2025-06-18.
- **Lecture 5:** Khattab et al., [DSPy](https://arxiv.org/abs/2310.03714); LangChain, [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview); Arena.ai, [HarnessTax](https://arena.ai/blog/coding-agents-harness-tax). Code: [lecture5-frameworks](https://github.com/cs329z/lecture5-frameworks).
- **Lecture 6:** Yao et al., [ReAct](https://arxiv.org/abs/2210.03629); Schluntz and Zhang, [Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents); LangChain, [Context Engineering](https://www.langchain.com/blog/context-engineering-for-agents). Additional: Shinn et al., [Reflexion](https://arxiv.org/abs/2303.11366); Wang et al., [Executable Code Actions Elicit Better LLM Agents](https://arxiv.org/abs/2402.01030).
- **Lecture 7:** Sumers et al., [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427); Packer et al., [MemGPT](https://arxiv.org/abs/2310.08560); Park et al., [Generative Agents](https://arxiv.org/abs/2304.03442).
- **Lecture 8:** Wu et al., [AutoGen](https://arxiv.org/abs/2308.08155); Cemri et al., [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657); Kim et al., [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296).
- **Lecture 9:** Agrawal et al., [GEPA](https://arxiv.org/abs/2507.19457); Opsahl-Ong et al., [Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695) (MIPRO); Shao et al., [DeepSeekMath](https://arxiv.org/abs/2402.03300) (GRPO).
- **Lecture 10:** Shankar, [Data Flywheels for LLM Applications](https://www.sh-reya.com/blog/ai-engineering-flywheel/). Additional: Tan et al., [Large Language Models for Data Annotation and Synthesis: A Survey](https://aclanthology.org/2024.emnlp-main.54/).
- **Lecture 11:** Yang et al., [SWE-smith](https://arxiv.org/abs/2504.21798); Shankar et al., [Who Validates the Validators?](https://arxiv.org/abs/2404.12272) Additional: Zhou et al., [LIMA](https://arxiv.org/abs/2305.11206).
- **Lecture 12:** Zhu et al., [Establishing Best Practices for Building Rigorous Agentic Benchmarks](https://arxiv.org/abs/2507.02825). Additional: Press, [How to Build Good Language Modeling Benchmarks](https://ofir.io/How-to-Build-Good-Language-Modeling-Benchmarks/); Polo et al., [tinyBenchmarks](https://arxiv.org/abs/2402.14992).
- **Lecture 13:** Grace et al., [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents); Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685); Ryan et al., [AutoMetrics](https://arxiv.org/abs/2512.17267). Additional: Zhu et al., [AutoLibra](https://openreview.net/forum?id=4BjGVZ7Bxn).
- **Lecture 14:** Shao et al., [PrivacyLens](https://arxiv.org/abs/2409.00138); Zhang and Yang, [Searching for Privacy Risks in LLM Agents via Simulation](https://arxiv.org/abs/2508.10880); Li, [Agentic LLMs as Powerful Deanonymizers](https://arxiv.org/abs/2601.05918). Additional: Wen et al., [Contextualized Privacy Defense for LLM Agents](https://arxiv.org/abs/2603.02983); OpenAI, [Understanding Prompt Injections](https://openai.com/index/prompt-injections/); Anthropic, [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy).
- **Lecture 15:** Yang et al., [SWE-agent](https://arxiv.org/abs/2405.15793); Wang et al., [OpenHands](https://arxiv.org/abs/2407.16741). Additional: Anthropic, [Claude Code: Best Practices for Agentic Coding](https://www.anthropic.com/engineering/claude-code-best-practices); Young, [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).
- **Lecture 16:** Shaikh et al., [Creating General User Models from Computer Use](https://arxiv.org/abs/2505.10831). Additional: Shaikh et al., [Learning Next Action Predictors from Human-Computer Interaction](https://arxiv.org/abs/2603.05923); Steinberger, [OpenClaw](https://github.com/openclaw/openclaw).
- **Terminal-Bench guest lecture:** the [Terminal-Bench project site](https://www.tbench.ai/); Merrill et al., [Terminal-Bench](https://arxiv.org/abs/2601.11868).
