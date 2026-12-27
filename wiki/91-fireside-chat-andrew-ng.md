# Fireside chat with Andrew Ng

**Speakers:** Andrew Ng, interviewed by Diyi Yang · Mon Nov 9, 2026, between lectures 12 and 13 ·
[video](https://www.youtube.com/watch?v=aDHf1r6ZZRA) · no slides ·
[transcript](../raw/transcripts/91-fireside-chat-andrew-ng.md)

Andrew Ng is the founder of DeepLearning.AI, a co-founder of Coursera, the founding lead of Google Brain and an adjunct professor at Stanford. Yang asks how to build agents well, what people are still better at, how AI changes learning, whether anyone should still write or review code, and what universities can do with far fewer resources than the frontier labs. The two disagree openly on code review and on how much AI already helps people learn.

This is a conversation, so what follows are the speakers' opinions and experience, not results from papers. The session had no slides, and all times refer to the recording. The captions do not mark who is speaking; the names here follow the sense of the exchange.

## Building agents

Ng's view of agents has not changed dramatically in recent months. What separates teams that build agentic workflows well from teams that do not is still "a disciplined error analysis, evals kind of process" (≈0:51). The harder lesson is that the right way of working depends on the stage of the project: quick and dirty prototypes early, rigorous evals and regression tests late, and a gradual change from one to the other (≈2:23–4:40).

You cannot reason your way to where an agent will fail. AI systems are trained on data, so nobody quite knows in advance what they will do. Ng's advice is to build something simple, in a safe sandbox, and look at where it breaks (≈5:26–8:33).

[Developing an agent](developing-agents.md) explains this in full, with error analysis step by step.

## Is there an elegant way?

Yang finds the design space of agents scattered: there are many components to configure and no clear recipe, while machine learning had clear objectives and elegant solutions (≈8:33–10:07). Ng is surprised to hear machine learning called elegant. In practice it was running things, analyzing errors, adjusting features and cleaning data. Before deep learning took off, senior professors told Ng not to work on it, because it was only fiddling with network layers, "all like just an empirical mess". "And they were right", Ng says, but intuitions improved with time, and "maybe we dress it up to be more elegant" (≈10:07–10:53).

Yang's answer is that machine learning was at least predictable: change the objective, and you can say roughly what will happen, sometimes with a proof. Ng agrees that agents are more uncertain than supervised learning. One way to limit the uncertainty is to automate things that people can already do, because then you can compare each step with what a person would have done (≈11:40–13:15).

## What people are still better at

Ng divides tasks into *verifiable* ones, with an answer that can be checked, and *judgment* tasks, with several good answers and several bad ones. AI is far better at the first kind, and Ng thinks the gap is "bigger than most people appreciate" (≈16:21). There is therefore a large role left for people. The reasons, the examples and the advice to students are on [verifiable tasks and judgment tasks](judgment-and-verifiable-tasks.md).

## Learning

"AI chatbots are terrible for learning", says Ng, because they were designed to get work done and not to teach (≈22:35, ≈25:43). Yang is more hopeful: a motivated person can now use AI to reach real expertise in a subject (≈54:31). The evidence and both arguments are on [learning with AI](learning-with-ai.md).

## Should people still write and review code?

Ng has almost stopped writing code by hand, and has given up reviewing it by eye. Trust comes from tests, guardrails and sandboxes instead (≈28:56–31:13). Yang still reviews code, and worries that a code base written and reviewed only by agents may one day collapse (≈32:44–35:04). They agree that a small amount of code with high stakes should be read by a person (≈40:27). See [writing and reviewing code with AI](reviewing-ai-code.md).

## Research with fewer resources

Yang asks what is left for universities when the frontier labs have so many more resources, now that even studying teams of agents is expensive (≈43:35–44:21).

Ng calls Stanford relatively well-resourced, though not as well as a frontier lab. Elsewhere it is worse: Ng has seen professors ask PhD students whether they can spend their own money on GPUs (≈45:08). Two things keep Ng optimistic. People in academia have never felt that they had enough resources, and no machine learning engineer Ng has met ever felt that they had enough compute. And the leading conferences are still full of excellent work done with much less than the labs have (≈45:08–45:54). The real worry is cuts to research funding in the US and many other countries, which could damage academic research so much that it becomes hard to recover (≈46:47).

## Questions from the room

- *Do open-source and open-weight models have enough backing to survive?* Ng is confident that they will. The biggest risk is "stifling regulations". Ng says that AI safety is "super important", and also that it has been used "as a weapon against open-weight models" for reasons that have more to do with regulatory capture, meaning companies trying to shut out competition. There is room for both kinds of model, because intelligence is used for everything from checking grammar to hard mathematics, and easy, medium and hard tasks call for different models (≈47:37–49:09).
- *How will AI-native ways of working reach the wider workforce, and will the gap to early adopters last?* (Asked online.) Knowledge of a technology spreads quickly, and Ng thinks the present gap is hyped. Three years ago people predicted highly paid prompt engineers; the skill spread, models stopped needing special phrases, and the job went away. What will take about a decade is practical know-how: using AI to improve how a bank, a health system or a factory runs (≈49:54–52:59). Reorganizing teams is also slow, because "a collection of AI-native individuals does not make a team AI-native": it also depends on how the team works together (≈53:45).
- Yang adds that companies should think about how to retrain their workers. AI expertise is less sought after than a few years ago, and years of solving problems in one field are the basis of judgment. Learning to use AI on your own tasks, with your own team, may work better than a bootcamp for everyone (≈55:19–56:06).
- *If people move to judgment tasks, do they not produce the very data that lets AI replace them faster?* Ng does not answer this directly. The bigger risk, Ng says, is that people give up out of fear of being replaced, "when, in reality, it cannot" (≈57:39–59:14). [More on this](judgment-and-verifiable-tasks.md#the-risk-of-giving-up).
- *What advice for young scientists in fields such as physics and chemistry?* General courses on AI are valuable, but every discipline has its own best practices, and those go deep. Learn them, and combine them with judgment (≈1:00:00–1:00:45).
- *With code shipped without a person in the loop, and nobody using Stack Overflow anymore, AI both tells us what is right and produces what must be checked. Is that a risk?* Ng expects that almost no one will write code by hand in the future, and is optimistic, because code has outside signals of whether it works (≈1:01:32–1:03:51). [More on this](reviewing-ai-code.md#will-people-stop-writing-code). Yang sees a wider problem: communities such as Wikipedia and Stack Overflow, where people checked and improved content together, are shrinking under AI-generated content (≈1:04:36–1:05:22).
- *What works in education, and what do you believe that others do not?* (From a parent of two.) Ng thinks young people will never live without AI, so keeping them from using it seems "misguided", and state bans are "a very crude hammer" for a real problem. Ng's children are 5 and 7 and use AI very little so far. To teach one of them to type, Ng built a game that unlocks cat costumes, after free typing apps proved too boring (≈1:07:39–1:09:58).

## One tip: check your AI-written work

Team members often hand Ng text written by a model that looks great to them, and that Ng can see at once is AI-generated because "the thinking is not clear". Sensitivity to this differs between people, so ask yourself how the text will look to someone more experienced, and not only whether it looks good to you (≈1:05:22–1:06:54).

## What the recording leaves unclear

- **What late-stage projects need.** One word is inaudible at ≈3:09. The video's own description gives it as "golden-set and regression testing".
- **The "UPenn study".** Ng cites it for scores 17% lower among students who used a chatbot (≈23:22). It is not named further, and the start of the sentence is garbled. It appears to be a different study from the one on [lecture 1's slide 14](01-intro-to-agentic-systems.md#use-ai-to-learn-not-to-skip-learning), which covers Chinese secondary schools.
- **Which model came close to Mythos.** Ng says that Anthropic reported another model with a decent fraction of Mythos's cyber abilities, as an example of a lead that was hyped (≈50:39). The captions lose that model's name.
- **Unnamed work.** Ng says several times that details cannot be shared yet, for example about LearnVector (≈26:31) and about a public API with rate limits below the published ones (≈7:47).
