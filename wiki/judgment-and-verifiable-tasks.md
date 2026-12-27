# Verifiable tasks and judgment tasks: what people are still better at

**Covered in:** the [fireside chat with Andrew Ng](91-fireside-chat-andrew-ng.md), 14:02–20:14, 24:55, 57:39–1:00:45 and 1:03:51–1:07:39. All times are that session's unless marked.

Diyi Yang asks what advantage people have left, on behalf of students who worry about their careers. Andrew Ng takes the anxiety seriously: many recent graduates are struggling to find work, and not only in computer science. But Ng also thinks that people are much better than agents at a very large set of tasks, "and will be for a long time" (≈14:47–15:35).

## The distinction

AI is *jagged*: very good at some things and bad at others that seem just as easy. Ng explains much of this with one distinction (≈15:35–17:56).

| | Verifiable tasks | Judgment tasks |
| --- | --- | --- |
| The answer | objectively right or wrong, and often checked automatically | several good answers and several bad ones |
| Examples | write code that works, prove a theorem | which system architecture? which feature first? which slogan, and which country to start in? hire a VP of sales now or in six months? |
| Training a model | build a gym or simulation, let it try millions of times, and grade automatically | hire experts to label data, license related data, build reward functions that are never quite right |
| Progress | fast | real, but slow and painful |

A good answer to a judgment task is worth much more than a bad one, even though no answer is the correct one (≈17:07).

## Why the gap is larger than it looks

**Training.** With automatic grading, reinforcement learning can run at scale, and labels for supervised fine-tuning are easier to get too (≈16:21). For judgment, for example a medical diagnosis, a company has to pay many experts, and perhaps add related data in pre-training, mid-training or post-training. It can build a gym as well, but the reward is only approximately right, so the model may exploit it (≈17:56–18:42). The course calls this [reward hacking](what-agent-data-teaches.md#reward-hacking), and [RL with verifiable rewards](llm-training-pipeline.md#post-training) is the method that works so well on the other side.

**Benchmarks.** Verifiable tasks are also much easier to benchmark, so those are mostly what gets benchmarked (≈18:42). Lecture 13 is about the other kind: [language models as judges](llm-as-a-judge.md) grade work that has no single right answer.

**Overgeneralizing.** After every breakthrough people assume that the system must be good at everything. IBM Watson won *Jeopardy!*, Deep Blue beat Garry Kasparov at chess, AlphaGo won at Go, and none of it carried over as far as people expected (≈19:27). Ng sees the same now: "amazing progress" on verifiable tasks, some on judgment, and many who are too optimistic about the second because of the first (≈19:27–20:14).

You can notice it yourself. Ask AI about a subject you know well, and its decisions look terrible. Ask about one you know nothing of, and it sounds great. Ng takes this as a sign of how much worse AI is at many judgment tasks than people think (≈1:06:54–1:07:39).

## The advantage of context

People also know things that never reach the model. A year ago a customer made a funny face when you described a feature, and today that tells you not to build it. People can, sometimes, pull the right memory from months ago at the right moment. Retrieval of this kind is improving, but Ng expects people to keep an advantage in context and in judgment "for quite a long time" (≈1:03:51–1:04:36).

## Where judgment comes from

Yang points out that judgment is itself learned. You write code for years, and then you know what good code is. If agents now do the homework, where will the next generation's judgment come from (≈20:14–21:46)? This is the subject of [learning with AI](learning-with-ai.md). Ng adds that education in science and engineering has long taught the right answer, which is what AI is becoming remarkably good at, and will have to teach more judgment (≈24:55–25:43).

## The risk of giving up

A student in the room asks whether people who do judgment tasks are only producing the data that will replace them. Ng does not address the mechanism, but thinks replacement is not the main danger: "AI just doesn't work that well". The danger is that people stop trying because they believe it does (≈58:28).

Ng tells of a high school student who was learning to write and felt that ChatGPT would always write better, so why bother? Ng was saddened by that, and does not like AI's writing much: it does not think clearly, it lacks context, and it says wrong things with confidence. Young people should use AI, recognize the many judgment tasks that it is bad at, and work hard to do those well (≈59:14–1:00:00).

For people in a specific field, whether chemistry, marketing or law, Ng adds one more thing: learn how AI is best used in that field, since general courses do not go that deep (≈1:00:00–1:00:45).

## Elsewhere in the course

- [Lecture 13](13-llm-as-judge.md#why-verification-needs-care) places tasks on a line from what code can check to what needs judgment.
- [Weight optimization](weight-optimization.md) says of training agents that success must above all be verifiable.
- John Yang ends [lecture 15](15-coding-agents.md#benchmarks-part-2-what-now) on the same question, with a list of what is left to do.
