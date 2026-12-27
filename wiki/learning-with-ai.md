# Learning with AI

**Covered in:** the [fireside chat with Andrew Ng](91-fireside-chat-andrew-ng.md), 20:14–28:06, 54:31–57:39 and 1:07:39–1:09:58, and [lecture 1](01-intro-to-agentic-systems.md#use-ai-to-learn-not-to-skip-learning), 5:27–7:03. Times are the fireside chat's unless marked.

Does AI help you learn, or does it only do your homework? The course returns to this several times. The short answer: used in the usual way it makes the work better and the learning worse, and the speakers differ on how easily that can be changed.

## The evidence shown in the course

| Study | Result | Source |
| --- | --- | --- |
| 26,811 pupils aged 12–18 in China | with AI, homework scores rose and exam scores fell | lecture 1, slide 14 |
| Anthropic's experiment on coding with AI help | quiz scores of approximately 50% with AI and 65% without; no significant difference in time | lecture 1, slide 15 |
| A study Ng attributes to UPenn | closed-book scores 17% lower for students who used a chatbot | said aloud only, ≈23:22 |

![Slide 14 — Homework scores versus exam scores for pupils using AI](../raw/images/01-intro-to-agentic-systems/slide-14.jpg)

*Lecture 1, slide 14: Homework scores rise for pupils using AI (top), while exam scores fall (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)*

## Why chatbots are poor teachers

Ng's claim is meant to sound controversial, and Ng says that a large and growing body of research supports it: "AI chatbots are terrible for learning" (≈22:35).

The reason is **cognitive offloading**, which means getting the chatbot to think for you. You then learn and remember much less (≈22:35–23:22). Chatbots were designed to help you get work done, and they are amazing at that, "but they were never designed to help you to learn" (≈25:43).

Can you not learn from them all the same? In theory, says Ng, as you can in theory learn math "by doomscrolling social media", since there are good math videos there. Most people do not use either that way (≈25:43–26:31).

Two things make Ng worry more. Most studies look at schools and universities, but Ng believes that the same loss happens to adults at work. And the loss compounds, over years of education and then years of working life (≈23:22–24:08).

## What could work better

**Learning as the goal of the design.** Ng is working on LearnVector, which tries to build AI for learning rather than for getting things done. Where Coursera teaches one-to-many, it aims at one-to-one: it meets you where you are and stays patiently until you have mastered the concept (≈26:31–27:20, ≈1:09:58). Ng gives no details or results yet, and has an interest in the project.

**Productive friction.** Yang asks for a kind of learning that keeps enough difficulty for people to gain the judgment they need to work with agents (≈21:46). In lecture 1 Yang puts it as a rule for the course: use AI "to learn how to learn". What the course allows is under [AI policy](course-logistics.md#ai-policy).

**New goals for AI.** So far the aim was to get things done. Yang would add others: helping people learn, understand what AI has produced, and oversee it (≈27:20–28:06).

## Where the two disagree

**Yang** has what Yang calls a "hot take": a student or worker who is motivated enough can use AI to reach a very high level in a subject. Becoming a good machine learning engineer used to need courses in statistics, probability, machine learning and deep learning. Now you can sit with a chatbot and have every term explained in your favorite language, with pictures, animations and stories. As evidence, Yang mentions high school students who created algorithms used in LLMs (≈54:31–56:52; the exact words are unclear in the captions).

**Ng** answers: "you're more optimistic than I am on that count." A motivated person could already learn from textbooks and the internet. AI makes it "one step easier", but it is still very difficult. Ng agrees that high school students applying to Stanford now have projects that were unimaginable two or three years ago, and leaves one question open: "is motivation alone enough?" (≈56:06–57:39)

## Children

Ng thinks that keeping young people away from AI is misguided, because they will never live without it. Bans in some US states are "a very crude hammer" for a real problem (≈1:09:09–1:09:58). With children of 5 and 7, Ng limits AI use for now and starts with typing, as a step toward teaching them to use AI responsibly (≈1:07:39–1:09:09).

## Related

- [Verifiable tasks and judgment tasks](judgment-and-verifiable-tasks.md): what is worth learning when AI does the rest.
- [Lecture 14](14-agent-safety.md#open-problems) lists skill atrophy among the open problems of safety: if agents do all the work, can we still check it?
