# Machines that code: a brief history

**Covered in:** [lecture 15](15-coding-agents.md), 7:01–20:18. Slide numbers are that lecture's.

Getting a machine to write programs is not a new wish. It goes back "basically, since we've had programming languages" (≈7:51). What changed is how you tell the machine what you want, and how it finds the program. Over about 70 years the methods went from **symbolic**, with rules and search, to **neural**, with a trained network that writes the code (slide 13, ≈8:38). John Yang tells this history because much of what language models for code do was inspired by it (≈7:01).

![Slide 13 — Machines that Code: timeline from symbolic synthesis to neural code generation](../raw/images/15-coding-agents/slide-13.jpg)

*Lecture 15, slide 13: The rows are ways of saying what you want, from code (bottom) to natural language (top). Over the decades the points move up. HumanEval (2021), in red, is the last one. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

## Compilers: the first machines that code

In the 1950s, turning a high-level language into assembly was called "automatic programming" (slide 14). You write Fortran, which is easier for people to read and change, and the machine writes the instructions that the processor runs (≈8:38–9:24). In what John Yang calls a "very rough, overly generalized way", each programming language is an abstraction over the layer below it (≈9:24). The next question follows naturally: could you describe only the problem, and have the implementation derived for you (≈10:09)?

## Program synthesis: from a specification to a program

**Program synthesis**, a part of programming-language research, tries to generate a program from a specification. It has two branches, which differ in what the specification is (slide 15, ≈10:09–10:57).

| | Deductive synthesis | Inductive synthesis |
| --- | --- | --- |
| You give | a formal specification: constraints the program must satisfy | examples of inputs and outputs |
| The method | derives the program step by step, by proof | searches for a program that fits every example |
| Strength | "Correct by construction" | "Easy to give" |
| Weakness | "specs are hard to write" | "may overfit the examples" |
| Examples on the slide | Green (1969), Manna & Waldinger (1980), KIDS (1990) | Summers (1977), FlashFill (2011), DeepCoder (2017) |

![Slide 15 — Machines that Code: deductive and inductive program synthesis](../raw/images/15-coding-agents/slide-15.jpg)

*Lecture 15, slide 15: The same small program, one that reverses a list, reached from a formal statement (top) and from two examples (bottom). [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**Inductive synthesis** is close to an early LeetCode problem: here are input and output pairs, write a program that satisfies them (≈10:57). The space of possible programs is modeled as a graph or a tree, and the method walks through it. You can go one pair at a time: find a program for the first pair, change it to account for the second, and repeat until all are covered (≈11:48–12:33).

Genetic programming is one way to search (slides 17–18). Score every program on the examples, keep the best, swap pieces between them, and repeat. On slide 18 two parents, $x \cdot x + x$ and $x + 1$, each get one of three examples right. Swapping one piece gives $x \cdot x + 1$, which gets all three.

![Slide 18 — Machines that Code: inductive synthesis, crossover in genetic programming](../raw/images/15-coding-agents/slide-18.jpg)

*Lecture 15, slide 18: Two programs drawn as trees exchange the orange pieces, and the child fits all the examples. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

**Deductive synthesis** is still used where examples are not enough. If you are sending a satellite to the moon, a handful of input and output pairs cannot cover everything that may happen, and you want the program to be provably correct (≈12:33–13:18). That belongs to the field of formal methods, which the lecture does not go into.

## Is code like natural language?

In 2012 Hindle and others published "On the Naturalness of Software" (slide 20). They argued that most software, since people write it, is repetitive and predictable, as everyday language is, so statistical language models should work on it. With n-gram models they found code to be repetitive, "in fact even more so than natural languages".

John Yang calls it "a pretty fun idea" for its time, before language models and when neural methods were taking off mainly in computer vision (≈13:18). His reading adds a second thread. For fifty years programming languages had been moving away from the machine and towards people, with Python and JavaScript designed for readability. So perhaps natural language is not far off as a specification, and the last step, which a software engineer does by hand, can be closed (≈14:04–14:53).

## Neural methods arrive

Work in the 2010s asked why neural networks could not replace hand-made rules (≈14:53). The first models were narrow: classify which language a piece of code is in, or predict whether the next element is a type or a variable name (≈15:39). Slide 21 names two directions, with a paper for each. In **program induction** a network behaves like a program (Neural Programmer-Interpreters). In **program synthesis** it writes one, or helps to: DeepCoder predicts properties of the wanted program, and uses them to speed up a search.

Then methods from language research were carried over almost one by one (slides 22–25):

| From language | To code | What it does |
| --- | --- | --- |
| word2vec | **code2vec** (2018) | turns a piece of code into a vector; on slide 22 it names a method `reverseArray` with 77% probability |
| translation from one text to another | **NL2Bash** (2018) | turns a request in English into a Bash command |
| BERT and ELMo | **CodeBERT** (2020) | trains on pairs of documentation and code, and learns to spot replaced tokens |
| BLEU | **CodeBLEU** (2020) | scores generated code by its similarity to a reference |

(The BERT row follows the slide's text; that code2vec takes after word2vec is said at ≈16:25.)

**Encoders** such as CodeBERT turn code into vectors. The papers of this time generally show that searching for code by comparing vectors works better than comparing text (≈17:59–18:44). **Decoders** generate code. One idea here is **fill-in-the-middle**, from a paper by Daniel Fried at Meta. Ordinary language models predict the next token. Here the model sees the code before and after a gap, and fills the gap. Code turned out to be "a really good space" to show that this training objective works (≈18:44–19:31).

**NL2Bash** looks like a forerunner of [Terminal-Bench](terminal-bench-and-harbor.md), and John Yang says he first asked how the two differed. The answer is that nothing here is agentic. The model gets a request, writes one command, and is graded by fuzzy text matching against commands that the authors wrote. It never runs anything (≈17:10–17:59).

## CodeBLEU: the last metric of this era

BLEU compares a translation with a reference by the word sequences they share. CodeBLEU adapts it to code with a weighted sum of four parts (slide 25):

$$\text{CodeBLEU} = \alpha \cdot \text{N-Gram Match} + \beta \cdot \text{Weighted N-Gram Match} + \gamma \cdot \text{Syntactic AST Match} + \delta \cdot \text{Semantic Data-flow Match}$$

The first two compare tokens, the second one with different weights for different tokens. The third compares the syntax trees of the two programs (AST stands for abstract syntax tree), and the fourth how values flow from variable to variable. The Greek letters are the weights of the parts.

![Slide 25 — Machines that Code: CodeBLEU, an evaluation metric for code synthesis](../raw/images/15-coding-agents/slide-25.jpg)

*Lecture 15, slide 25: One generated function against a human one, compared by weighted tokens, by syntax tree, and by data flow. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf)*

To justify such a metric, you show that it scores high on pairs that are meant to match, according to people or to running the code, and low on pairs that are not (≈20:18).

What none of this does is run the code. [Benchmarks for coding](coding-benchmarks.md) begins where that changes.
