---
title: Lecture 15 — Coding and software agents (slide deck)
lecture: 15
slides: 84
source_pdf: https://web.stanford.edu/class/cs329z/slides/lecture18.pdf
note: Slide N here is page N of the PDF. The deck prints no slide numbers. The site calls the file lecture18.pdf because it counts guest sessions and the fireside chat.
figure_audit: 64 figure- and table-heavy slides (4-11, 13-25, 29, 30, 32, 33, 35, 36, 38-41, 43-49, 53-64, 66-72, 76-82) were checked by independent readers at 1800 px, with close-ups of the charts, tables and diagrams. One was corrected (17), and the wording was made more exact on two (63, 78). Values read off charts are approximate.
images: 43 slides have a rendered image, embedded under their heading. The other 41 are the title, dividers, plain text, tables, code, paper title pages and terminal output already transcribed, a collage of advertisements (4), and slides 7, 8 and 57, whose drawings return on slides 56 and 46.
---

# Lecture 15 — Coding and software agents: slide-by-slide

Text and figures of every slide in [`lecture18.pdf`](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf), transcribed from the deck. Slide N here is page N of the PDF. Diagrams, charts and screenshots are described in prose, so that they can be searched and quoted. Where several slides share a title, the subject was added to the heading here.

**Printed slips and points to watch.** On slide 69 the column "% Δ" divides the gain by the new score and not by the old one: from 25.7 to 31.0 is a rise of 21%, where the table prints +17. Slides 40 and 41 say that models do better "on all tasks" with several turns, but two scores in the table do not change (text-bison-001 and chat-bison-001 on file system 4), and some curves are flat. Slide 45 joins an issue about `ascii.qdp` with a code change from another project (`sphinx/ext/napoleon`), so the picture shows the idea and not a real pair. Slide 53 says "spare retriever" for "sparse". Slide 35's caption, "has test cases and 10,000 code generation problems", seems to lack a number. Slide 84 names DeepSWE, which no other slide shows.

**Companion pages:** [wiki page](../../wiki/15-coding-agents.md) · [transcript](../transcripts/15-coding-agents.md)

## Contents

| Slides | Topic |
| --- | --- |
| 1–2 | Title, roadmap |
| 3–11 | What a coding agent is: ReAct in a terminal, with an example run |
| 12–25 | History: compilers, program synthesis, the naturalness of software, neural methods, CodeBLEU |
| 26–33 | Evaluation, observation 1: similarity does not matter; HumanEval and pass@k |
| 34–41 | Observation 2: coding is interactive; InterCode |
| 42–50 | Observation 3: real tasks are harder; SWE-bench; summary |
| 51–63 | Agents: retrieval baselines, SWE-agent and its interface, results, ablations, trajectories |
| 64–73 | Later scaffolds: AutoCodeRover, OpenHands, Agentless, SWE-Search, mini-SWE-agent, live-SWE-agent; companies |
| 74–82 | Recent benchmarks: the SWE-bench family, Terminal-Bench, AI research, whole code bases, security, finding bugs |
| 83–84 | Summary |

---

## Slide 1 — Coding & Software Agents: title slide

CS 329Z:Engineering AI Agents

**Coding & Software Agents**

Diyi Yang, Michael Ryan, John Yang

## Slide 2 — Roadmap: Coding & Software Agents

**Coding & Software Agents**

- What’s a coding/SWE-agent? (5 min)
- Machines that Code: A Brief History (10 min)
- LMs that Code: Evaluation Pt. 1 (30 min)
- LMs that Code: Agents (30 min)
- LMs that Code: Evaluation Pt. 2 (5 min)

In a box below:

**tl;dr**: This lecture formalizes what “coding agent” means in a research context, then walks through the co-evolution of evaluation and agent design that has led to modern day LM-based coding systems.

## Slide 3 — Section divider: What's a Coding Agent?

Section divider with the words "What’s a Coding Agent?".

## Slide 4 — What's a Coding Agent?: coding agent billboards

**Coding agent billboards everywhere!** OpenHands, Claude Code, Codex, Cursor, Devin, Factory, Muse Code, Antigravity, GitHub Copilot, xAI Grok Code 😵‍💫

**Figure:** A collage of five overlapping photos of advertisements, from left to right.

- A large black digital billboard on a city building (a "Planet Hollywood" sign below it) reading "It’s time to be ambitious", "Do it all with Devin" and "The AI Softwar..." (the rest is covered by the next photo), with "Devin" and its logo down both side edges.
- A coral-orange painted wall at a street sign "Abbot Kinney", reading "Question your questions", "Claude" and "CLAUDE.AI", with a white silhouette of a head containing a black starburst.
- A tall indoor poster of a woman standing at a desk with a computer and speaking into a phone, with the OpenAI logo and "Codex".
- A billboard above trees with a rounded white cartoon character waving, reading "Muse" and "Muse gets it done".
- A black billboard reading "Agents write code. Droids ship software." (with "Droids" underlined) and "FACTORY", over a faded background of README-style text and lint configuration code; a "Clear Channel" plate is below it.

## Slide 5 — What's a Coding Agent?: recalling ReAct

Recall, **ReAct** (Yao et al., 2023), one of the most prominent agent design patterns we discussed several lectures back.

**Figure:** A worked ReAct example in two boxes. The top box holds the question; the bottom box, titled "ReAct (Reason + Act)", holds four Thought / Act / Obs steps. The action names Search and Finish are in blue. Highlighted in green: "Front Row media center" (Obs 1), "Front Row (software)" (Thought 3) and the first sentence of Thought 4. A green check mark is at the bottom right.

```
Question: Aside from the Apple Remote, what other device can control the
program Apple Remote was originally designed to interact with?

ReAct (Reason + Act)

Thought 1: I need to search Apple Remote and find the program it was originally designed to interact with.
Act 1: Search[Apple Remote]
Obs 1: The Apple Remote is a remote control introduced in October 2005 by Apple … originally designed to control
the Front Row media center program ……(long text omitted)

Thought 2: Apple Remote was originally designed to control the Front Row media center program. I need to search
Front Row next and find what other device can control it.
Act 2: Search[Front Row]
Obs 2: Could not find [Front Row]. Similar: ['Front Row Seat to Earth', 'Front Row Motorsports','Front Row
(software)', …]

Thought 3: Front Row is not found. I need to search Front Row (software) .
Act 3: Search[Front Row (software)]
Obs 3: Front Row is a discontinued media center software …(long text omitted)

Thought 4: Front Row (software) is controlled by an Apple Remote or the keyboard function keys. So the answer is
keyboard function keys.
Act 4: Finish[keyboard function keys]
```

## Slide 6 — What's a Coding Agent?: ReAct's action-observation loop

![Slide 6 — What's a Coding Agent?: ReAct's action-observation loop](../images/15-coding-agents/slide-6.jpg)

**ReAct** introduces a prompting paradigm that adapts LMs to be useful for interacting with an environment via an action-observation loop.

**Figure:** A loop diagram labeled "B". At the top, a box titled "Language Agent" shows a stack of documents → a neural network → a stack of documents. At the bottom is a globe labeled "Environment". A curved arrow labeled "Actions" runs down the right side from the Language Agent to the Environment, and a curved arrow labeled "Observations" runs up the left side from the Environment to the Language Agent.

CoALA [Sumers et al., 2023]

## Slide 7 — What's a Coding Agent?: formal definition and SWE-agent

We formally define “**coding agent**” as a specific instantiation of a ReAct set up, where the **environment** is a **terminal**, and the **action space** is **bash code**.

**Figure:** A diagram of SWE-agent. On the left, a large box labeled "SWE-agent" holds an "LM Agent" box and, to its right, a grey panel titled "Agent-Computer Interface". On the far right, outside SWE-agent, is an orange box labeled "Computer" containing "Terminal" and "Filesystem" (folders `sklearn/` and `examples/`, file `README.rst`). A blue arrow runs from the LM Agent through a box "LM-friendly commands" (Navigate repo, Search files, View files, Edit lines) to the Computer. An orange arrow runs from the Computer back through a box "LM-friendly environment feedback" to the LM Agent.

Figure 1: SWE-agent is an LM interacting with a computer through an agent-computer interface (ACI), which includes the commands the agent uses and the format of the feedback from the computer.

[Yang et al., 2024]

## Slide 8 — What's a Coding Agent?: evaluation on terminal tasks with SWE-bench

We **evaluate coding agents on tasks that can be performed in the terminal**, like fixing a GitHub issue or writing a codebase from scratch (vibecoding).

**Figure:** The SWE-bench pipeline, read left to right. A dark panel holds "Issue" (*data leak in GBDT due to warm start (This is about the non-histogram-based version of...*) and "Codebase" (`sklearn/`, `examples/`, `README.rst`, `reqs.txt`, `setup.cfg`, `setup.py`). An arrow leads to a box "Language Model", a blue arrow leads down from it to "Generated PR" (+20 −12; `sklearn` with `gradient_boosting.py` and `helper.py`, and `utils`, marked with add, modify and remove icons), and an arrow leads to a "Unit Tests" table:

| Pre PR | Post PR | Tests |
| --- | --- | --- |
| ✕ | ✓ | join_struct_col |
| ✕ | ✓ | vstack_struct_col |
| ✕ | ✓ | dstack_struct_col |
| ✓ | ✓ | matrix_transform |
| ✓ | ✓ | euclidean_diff |

Figure 1: SWE-bench sources task instances from real-world Python repositories by connecting GitHub issues to merged pull request solutions that resolve related tests. Provided with the issue text and a codebase snapshot, models generate a patch that is evaluated against real tests.

[Jimenez et al., 2023]

## Slide 9 — What's a Coding Agent?: the write-execute loop, step 1

![Slide 9 — What's a Coding Agent?: the write-execute loop, step 1](../images/15-coding-agents/slide-9.jpg)

An agent writes code, then receives the standard output from executing the code via the CLI. The code could also change the environment state. Then repeat!

**Figure:** A screenshot of step #1 of an agent trajectory (time 00:00:00, cost `$0.02`): the agent's message, then a BASH block with the command and its output.

```
I'll start by exploring the workspace.

$ ls -la

OUTPUT
total 1768
drwxr-xr-x. 1 agent agent      18 Jun 11 22:25 .
drwxr-xr-x. 1 root  root       23 Aug  1 02:22 ..
drwxr-xr-x. 1 agent agent      20 Aug  1 02:22 .git
-rw-r--r--. 1 agent agent   10170 Jun 11 22:25 LICENSE
-rw-r--r--. 1 agent agent    2053 Jun 11 22:25 README.md
drwxr-xr-x. 2 agent agent    4096 Jun 11 22:25 assets
---x--x--x. 1 root  root  1789520 Jun 11 22:25 executable
```

ProgramBench [Yang 2026]

## Slide 10 — What's a Coding Agent?: the write-execute loop, step 2

An agent writes code, then receives the standard output from executing the code via the CLI. The code could also change the environment state. Then repeat!

**Figure:** A screenshot of step #2 of the same trajectory (time 00:00:02, cost `$0.01`), replacing step #1. A link at the top right of the output reads "+ show all 93 lines"; the output is cut off after the Features list.

```
$ cat README.md; ls -la assets; head -30 LICENSE

OUTPUT
# zip-password-finder

zip-password-finder is a tool to find the password of protected ZIP files.

Features
- Supports both ZipCrypto and AES-encrypted ZIP archives.
- Dictionary attack (test passwords from a dictionary file, one word per line).
- Brute-force attack with configurable character sets and password length range.
- Multi-threaded workers to speed up the search.
```

ProgramBench [Yang 2026]

## Slide 11 — What's a Coding Agent?: the write-execute loop, step 3

An agent writes code, then receives the standard output from executing the code via the CLI. The code could also change the environment state. Then repeat!

**Figure:** A screenshot of step #3 (time 00:00:04, cost `$0.02`), in which the agent runs the given executable. A link reads "+ show all 28 lines"; the output is cut off after `--minPasswordLen`.

```
$ ./executable --help; echo "RC=$?"; echo ---; ./executable -V; echo "RC=$?"; echo ---;
./executable; echo "RC=$?"

OUTPUT
Find the password of protected ZIP files

Usage: executable [OPTIONS] --inputFile <inputFile>

Options:
  -i, --inputFile <inputFile>                    path to zip input file
  -w, --workers <workers>                        number of workers
  -p, --passwordDictionary <passwordDictionary>  path to a password dictionary file
  -c, --charset <charset>                        charset to use to generate password [default:
lud]
      --charsetFile <charsetFile>                path to a charset file
      --minPasswordLen <minPasswordLen>          minimum password length [default: 1]
```

ProgramBench [Yang 2026]

## Slide 12 — Section divider: Machines that Code: A Brief History

Section divider with the words "Machines that Code: A Brief History" and the subtitle "or, “AI coding before it was called AI coding”".

## Slide 13 — Machines that Code: timeline from symbolic synthesis to neural code generation

![Slide 13 — Machines that Code: timeline from symbolic synthesis to neural code generation](../images/15-coding-agents/slide-13.jpg)

Programming systems evolved from **symbolic** synthesis to **neural** code generation.

**Figure:** A timeline scatter plot. The x-axis is the year, labeled 1960, 1970, 1980, 1990, 2000, then a break mark (//), then 2010, 2015, 2020. The y-axis has four horizontal bands for the form of specification, from bottom to top: "Code" (*you write the how*, grey), "Formal spec" (*you prove the what*, blue), "Examples & tests" (*you show the what*, green), "Natural language" (*you say the what*, purple). A purple dashed vertical line at about 2012 is labeled "\"Code is natural\" (Hindle et al. 2012)". Each entry is a dot; years not printed are read off the axis.

- Code: FORTRAN (Backus), about 1957.
- Formal spec: Green; Waldinger & Lee, about 1969; Manna & Waldinger, about 1980; KIDS (Kestrel), about 1990; Sketch, about 2008.
- Examples & tests: Summers: LISP from I/O, about 1977; Genetic programming (Koza), about 1992; GenProg (repair), about 2009; FlashFill, about 2011; DeepCoder, RobustFill, about 2017.
- Natural language: Hearthstone (Ling et al.), about 2016; Spider, CoNaLa, about 2018; APPS, about 2021; HumanEval (2021), the last point, drawn as a larger dark red dot with a bold dark red label.

## Slide 14 — Machines that Code: compilers as automatic programming

[1950s] **Compilers** are often regarded as the first machines that can code. Provide a program written in a high level language and the machine writes assembly for it.

**Figure:** A Fortran listing on the left, an arrow pointing right labeled "**“Automatic Programming”**" and "Fortran to Assembly", and an assembly listing on the right (line numbers 1–30, cut off there).

```fortran
program simple_calc
    ! Disables implicit typing to catch spelling/type errors
    implicit none

    ! Variable declarations
    real :: num1, num2, total

    ! Greet the user
    print *, "Hello! Welcome to Fortran."

    ! Prompt for and read the input values
    print *, "Enter the first number:"
    read *, num1

    print *, "Enter the second number:"
    read *, num2

    ! Perform the calculation
    total = num1 + num2

    ! Display the result
    print *, "The sum of your numbers is:", total

end program simple_calc
```

```asm
section .data
    msg_hello   db "Hello! Welcome to Fortran.", 0
    msg_prompt1 db "Enter the first number:", 0
    msg_prompt2 db "Enter the second number:", 0
    msg_result  db "The sum of your numbers is: ", 0
    fmt_float   db "%f", 0
    fmt_out     db "%s%f", 10, 0

section .bss
    num1        resq 1
    num2        resq 1
    total       resq 1

section .text
    extern printf
    extern scanf
    global main

main:
    ; Prologue
    push rbp
    mov rbp, rsp

    ; Print hello
    mov rdi, msg_hello
    call print_string_nl

    ; Prompt and read num1
    mov rdi, msg_prompt1
    call print_string_nl
```

## Slide 15 — Machines that Code: deductive and inductive program synthesis

![Slide 15 — Machines that Code: deductive and inductive program synthesis](../images/15-coding-agents/slide-15.jpg)

[1960s] **Program Synthesis**, a subfield of Programming Languages, represented the first efforts towards automatically generating a program from a specification.

**Figure:** Two input boxes on the left, each with an arrow to one "Program" box on the right.

- **Deductive** (blue): a box "Formal specification" containing `len(out) = len(in) = n` and `∀i < n: out[i] = in[n−1−i]`, with the references "Green ’69 · Manna & Waldinger ’80 · KIDS ’90" below. Its arrow is labeled "Derive it with theorem proving or refinement". Above the Program box, in blue italics: "*Correct by construction, but specs are hard to write*".
- **Inductive** (orange): a box "Input/output examples" containing `[1, 2, 3] → [3, 2, 1]` and `[7, 4] → [4, 7]`, with "Summers ’77 · FlashFill ’11 · DeepCoder ’17" below. Its arrow is labeled "Search for a program that fits every example". Below the Program box, in orange italics: "*Easy to give, but may overfit the examples*".

The "Program" box contains:

```python
def f(xs):
    return xs[::-1]
```

## Slide 16 — Machines that Code: inductive synthesis, Summers' LISP from examples

![Slide 16 — Machines that Code: inductive synthesis, Summers' LISP from examples](../images/15-coding-agents/slide-16.jpg)

**Inductive Synthesis** introduced the notion of “programming from examples”. Given a bunch of input/output pairs, produce a program (modeled as a search space).

**Figure:** On the left, the head of a paper. On the right, its "Fig 1": a lattice of nested parenthesized expressions in the symbol $\omega$, connected by lines and growing upward from $\omega$ (labeled *A*) through $(\omega \thinspace \omega)$ (*B*), then two expressions (one labeled *C*), then a row of five (two labeled *E* and *D*), up to many longer expressions arranged in a pyramid, with "∨" marks between and above the upper ones.

A Methodology for LISP Program Construction from Examples

PHILLIP D. SUMMERS

*IBM Thomas J Watson Research Center, Yorktown Heights, New York*

ABSTRACT An automatic programming system, THESYS, for constructing recursive LISP programs from examples of what they do is described The construction methodology is illustrated as a series of transformations from the set of examples to a program satisfying the examples The transformations consist of (1) deriving the specific computation associated with a specific example, (2) deriving control flow predicates, and (3) deriving an equivalent program specification in the form of recurrence relations Equivalence between certain recurrence relations and various program schemata is proved A detailed description of the construction of four programs is presented to illustrate the application of the methodology.

KEY WORDS AND PHRASES automatic programming, LISP, program synthesis, inductive inference, programming languages, sample computations, recursive programs

## Slide 17 — Machines that Code: inductive synthesis, patches by genetic programming

**Inductive Synthesis** introduced the notion of “programming from examples”. Given a bunch of input/output pairs, produce a program (modeled as a search space).

**Figure:** The first page of a paper.

Automatically Finding Patches Using Genetic Programming \*

Westley Weimer (University of Virginia, weimer@virginia.edu), ThanhVu Nguyen (University of New Mexico, tnguyen@cs.unm.edu), Claire Le Goues (University of Virginia, legoues@virginia.edu), Stephanie Forrest (University of New Mexico, forrest@cs.unm.edu)

**Abstract**

*Automatic program repair has been a longstanding goal in software engineering, yet debugging remains a largely manual process. We introduce a fully automated method for locating and repairing bugs in software. The approach works on off-the-shelf legacy applications and does not require formal specifications, program annotations or special coding practices. Once a program fault is discovered, an extended form of genetic programming is used to evolve program variants until one is found that both retains required*

The second column, part of the paper's body text:

To alleviate this burden, we propose an automatic technique for repairing program defects. Our approach does not require difficult formal specifications, program annotations or special coding practices. Instead, it works on off-the-shelf legacy applications and readily-available testcases. We use genetic programming to evolve program variants until one is found that both retains required functionality and also avoids the defect in question. Our technique takes as input a program, a set of successful positive testcases that encode required program behavior, and a failing negative testcase that demonstrates a defect.

## Slide 18 — Machines that Code: inductive synthesis, crossover in genetic programming

![Slide 18 — Machines that Code: inductive synthesis, crossover in genetic programming](../images/15-coding-agents/slide-18.jpg)

**Inductive Synthesis** introduced the notion of “programming from examples”. Given a bunch of input/output pairs, produce a program (modeled as a search space).

**Figure:** A worked example of crossover on expression trees. At the top: "**Goal: find a program that fits the examples**", with `1 → 2`, `2 → 5`, `3 → 10`. Three trees follow; "Parent 1" and "Parent 2" are on the left, and an orange arrow labeled "Swap the highlighted pieces" points to the "Child" on the right. The highlighted (orange) piece in each tree is the right child of the root.

| | Parent 1 | Parent 2 | Child |
| --- | --- | --- | --- |
| Tree | `+` with left child `*` (of `x`, `x`) and right child `x` (highlighted) | `+` with left child `x` and right child `1` (highlighted) | `+` with left child `*` (of `x`, `x`) and right child `1` (highlighted) |
| Program | `x·x + x` | `x + 1` | `x·x + 1` |
| Outputs on 1, 2, 3 | 2 ✓, 6 ✗, 12 ✗ | 2 ✓, 3 ✗, 4 ✗ | 2 ✓, 5 ✓, 10 ✓ |
| Score | 1 of 3 right | 1 of 3 right | 3 of 3 right |

At the bottom: *Score every program → keep the best → swap pieces & tweak → repeat*

## Slide 19 — Machines that Code: deductive synthesis

[1980s] **Deductive Synthesis** takes a formal specification (e.g., constraints, invariants). The program then derived step by step, via proofs or correctness-preserving rewrites, so it’s correct by construction.

**Figure:** The head and abstract of a paper.

A Deductive Approach to Program Synthesis

ZOHAR MANNA, Stanford University and Weizmann Institute, and RICHARD WALDINGER, SRI International

Program synthesis is the systematic derivation of a program from a given specification. A deductive approach to program synthesis is presented for the construction of recursive programs. This approach regards program synthesis as a theorem-proving task and relies on a theorem-proving method that combines the features of transformation rules, unification, and mathematical induction within a single framework.

## Slide 20 — Machines that Code: natural language as specification, the naturalness of software

[2010s] Researchers started looking at natural language as a specification format. Papers talked about how programming and natural languages aren’t so different.

**Figure:** The first page of a paper: title, authors and abstract in two columns.

On the Naturalness of Software

Abram Hindle, Earl Barr, Zhendong Su (Dept. of Computer Science, University of California at Davis, Davis, CA 95616 USA, {ajhindle,barr,su}@cs.ucdavis.edu); Mark Gabel (Dept. of Computer Science, The University of Texas at Dallas, Richardson, TX 75080 USA, mark.gabel@utdallas.edu); Prem Devanbu (Dept. of Computer Science, University of California at Davis, Davis, CA 95616 USA, devanbu@cs.ucdavis.edu)

***Abstract*—Natural languages like English are rich, complex, and powerful. The highly creative and graceful use of languages like English and Tamil, by masters like Shakespeare and Avvaiyar, can certainly delight and inspire. But in practice, given cognitive constraints and the exigencies of daily life, most human utterances are far simpler and much more repetitive and predictable. In fact, these utterances can be very usefully modeled using modern statistical methods. This fact has led to the phenomenal success of statistical approaches to speech recognition, natural language translation, question-answering, and text mining and comprehension.**

**We begin with the conjecture that most software is also natural, in the sense that it is created by humans at work, with all the attendant constraints and limitations—and thus, like natural language, it is also likely to be repetitive and predictable. We then proceed to ask whether a) code can be usefully modeled by statistical language models and b) such models can be leveraged to support software engineers. Using the widely adopted n-gram model, we provide empirical evidence supportive of a positive answer to both these questions. We show that code is also very repetitive, and in fact even more so than natural languages. As an example use of the model, we have developed a simple code completion engine for Java that, despite its simplicity, already improves Eclipse’s built-in completion capability. We conclude the paper by laying out a vision for future research in this area.**

## Slide 21 — Machines that Code: neural program induction and synthesis

More methods start becoming neural. We trained models to both **behave like programs** (“program induction”) and **write programs** (“program synthesis”).

**Figure:** The first pages of two papers side by side.

**DeepCoder: Learning to Write Programs**

Matej Balog\* (Department of Engineering, University of Cambridge); Alexander L. Gaunt, Marc Brockschmidt, Sebastian Nowozin, Daniel Tarlow (Microsoft Research)

Abstract: We develop a first line of attack for solving programming competition-style problems from input-output examples using deep learning. The approach is to train a neural network to predict properties of the program that generated the outputs from the inputs. We use the neural network’s predictions to augment search techniques from the programming languages community, including enumerative search and an SMT-based solver. Empirically, we show that our approach leads to an order of magnitude speedup over the strong non-augmented baselines and a Recurrent Neural Network approach, and that we are able to solve problems of difficulty comparable to the simplest problems on programming competition websites.

**Neural Programmer-Interpreters**

Scott Reed & Nando de Freitas (Google DeepMind, London, UK, scott.ellison.reed@gmail.com, nandodefreitas@google.com)

Abstract: We propose the neural programmer-interpreter (NPI): a recurrent and compositional neural network that learns to represent and execute programs. NPI has three learnable components: a task-agnostic recurrent core, a persistent key-value program memory, and domain-specific encoders that enable a single NPI to operate in multiple perceptually diverse environments with distinct affordances. By learning to compose lower-level programs to express higher-level programs, NPI reduces sample complexity and increases generalization ability compared to sequence-to-sequence LSTMs. The program memory allows efficient learning of additional tasks by building on existing programs. NPI can also harness the environment (e.g. a scratch pad with read-write pointers) to cache intermediate results of computation, lessening the long-term memory burden on recurrent hidden units. In this work we train the NPI with fully-supervised execution traces; each program has example sequences of calls to the immediate subprograms conditioned on the input. Rather than training on a huge number of relatively weak labels, NPI learns from a small number of rich examples. We demonstrate the capability of our model to learn several types of compositional programs: addition, sorting, and canonicalizing 3D models. Furthermore, a *single* NPI learns to execute these programs and all 21 associated subprograms.

## Slide 22 — Machines that Code: early language model techniques applied to code, code2vec

![Slide 22 — Machines that Code: early language model techniques applied to code, code2vec](../images/15-coding-agents/slide-22.jpg)

By 2020s, several works had emerged adapting components of early Language Models (BERT, ELMo), such as training and evaluation, to coding.

**Figure:** A paper's Fig. 1 and Table 1. Fig. 1 shows a Java method and, to its right, a list of predicted method names with probability bars.

```java
String[] f(final String[] array) {
    final String[] newArray = new String[array.length];
    for (int index = 0; index < array.length; index++) {
        newArray[array.length - index - 1] = array[index];
    }
    return newArray;
}
```

| Predictions | Probability |
| --- | --- |
| reverseArray | 77.34% |
| reverse | 18.18% |
| subArray | 1.45% |
| copyArray | 0.74% |

**Fig. 1.** A code snippet and its predicted labels as computed by our model.

| A | ≈B |
| --- | --- |
| size | getSize, length, getCount, getLength |
| active | isActive, setActive, getIsActive, enabled |
| done | end, stop, terminate |
| toJson | serialize, toJsonString, getJson, asJson, |
| run | execute, call, init, start |
| executeQuery | executeSql, runQuery, getResultSet |
| actionPerformed | itemStateChanged, mouseClicked, keyPressed |
| toString | getName, getDescription, getDisplayName |
| equal | eq, notEqual, greaterOrEqual, lessOrEqual |
| error | fatalError, warning, warn |

**Table 1.** Semantic similarities between method names.

(On the slide the table is laid out as two side-by-side halves, the first five rows on the left and the last five on the right.)

code2vec (Alon et al. 2018)

## Slide 23 — Machines that Code: NL2Bash, natural language to shell commands

By 2020s, several works had emerged adapting components of early Language Models (BERT, ELMo), such as training and evaluation, to coding.

A table pasted from a paper:

| Natural Language | Bash Command(s) |
| --- | --- |
| *find .java files in the current directory tree that contain the pattern ‘TODO’ and print their names* | `grep -l "TODO" *.java`<br>`find . -name "*.java" -exec grep -il "TODO" {} \;`<br>`find . -name "*.java" \| xargs -I {} grep -l "TODO" {}` |
| *display the 5 largest files in the current directory and its sub-directories* | `find .  -type f \| sort -nk 5,5 \| tail -5`<br>`du -a . \| sort -rh \| head -n5`<br>`find . -type f -printf '%s %p\n' \| sort -rn \| head -n5` |
| *search for all jpg images on the system and archive them to tar ball “images.tar”* | `tar -cvf images.tar $(find / -type f -name *.jpg)`<br>`tar -rvf images.tar $(find / -type f -name *.jpg)`<br>`find / -type f -name "*.jpg" -exec tar -cvf images.tar {} \;` |

Table 1: Example natural language descriptions and the corresponding shell commands from NL2Bash.

NL2Bash (Lin et al. 2018)

## Slide 24 — Machines that Code: CodeBERT's NL-PL pairs and replaced-token training

![Slide 24 — Machines that Code: CodeBERT's NL-PL pairs and replaced-token training](../images/15-coding-agents/slide-24.jpg)

By 2020s, several works had emerged adapting components of early Language Models (BERT, ELMo), such as training and evaluation, to coding.

**Figure:** Two figures side by side. On the left, a code listing on a pale yellow background. A black dashed rounded rectangle encloses the whole docstring, and a red-filled dashed box inside it covers the first paragraph.

```python
def _parse_memory(s):
    """
    Parse a memory string in the format supported by Java (e.g. 1g, 200m) and
    return the value in MiB

    >>> _parse_memory("256m")
    256
    >>> _parse_memory("2g")
    2048
    """
    units = {'g': 1024, 'm': 1, 't': 1 << 20, 'k': 1.0 / 1024}
    if s[-1].lower() not in units:
        raise ValueError("invalid format: " + s)
    return int(float(s[:-1]) * units[s[-1].lower()])
```

Caption: "Figure 1: An example of the NL-PL pair, where NL is the first paragraph (filled in red) from the documentation (dashed line in black) of a function."

On the right, a diagram read from left to right with two parallel token streams that end in one discriminator.

- Upper stream: word tokens $w_1, w_2, w_3, w_4, w_5$. An arrow from each leads to a second column, where $w_1$ and $w_5$ have become $\text{[MASK]}_ {w}$ and $w_2, w_3, w_4$ are unchanged. The two masks feed a grey box "NL Generator". Two dashed arrows labelled "sample" leave it and give $w_{51}$ (in place of $w_1$) and $w_5$ (the sampled token equals the original).
- Lower stream: code tokens $c_1$ to $c_6$. In the second column $c_2$ and $c_6$ have become $\text{[MASK]}_ {c}$. The masks feed a grey box "Code Generator". Two dashed "sample" arrows give $c_{29}$ (in place of $c_2$) and $c_{162}$ (in place of $c_6$).
- Every resulting token has an arrow into one tall grey box, "NL-Code Discriminator", which outputs one label per token. For the words, top to bottom: replaced, original, original, original, original. For the code tokens: original, replaced, original, original, original, replaced.

CodeBERT (Feng et al. 2020)

## Slide 25 — Machines that Code: CodeBLEU, an evaluation metric for code synthesis

![Slide 25 — Machines that Code: CodeBLEU, an evaluation metric for code synthesis](../images/15-coding-agents/slide-25.jpg)

By 2020s, several works had emerged adapting components of early Language Models (BERT, ELMo), such as training and evaluation, to coding.

**Figure:** A paper figure with three columns. Each column compares a "Machine translation:" (top box) with a "Reference (human) translation:" (bottom box) of the same small Java function.

1. "Weighted N-Gram Match" (purple label). The two programs as printed:

```java
// Machine translation
public static int Sign ( double d )
{
    return ( (int ) ( ( d = = 0 ) ? 0 : ( d < 0 ) ) ) ?
    -1 : 1 ;
}

// Reference (human) translation
public static short Sign ( double d )
{
    return ( short ) ( ( d = = 0 ) ? 0 : ( c < 0 ) ?
    −1 : 1 ) ;
}
```

(The `//` labels are added here to tell the two apart.) Dotted lines join matching positions, each with a weight: `return` to `return` 1.0 (green), `int` to `short` 1.0 (red), `d = = 0` to `d = = 0` 0.7 (green), and `d` to `c` 0.5 (red).

2. "Syntactic AST Match" (brown label). Two abstract syntax trees.
   - Machine translation: the root `?:` has children `int`, `-1` and `1`; `int` has one child `?:`, whose children are `==` (over `d` and `0`), `0`, and `<` (over `d` and `0`).
   - Reference: the root `short` has one child `?:`, whose children are `==` (over `d` and `0`), `0`, and a second `?:` with children `<` (over `c` and `0`), `-1` and `1`.
   - A green blob marks the subtree `==`, `d`, `0` in both trees, joined by a green dotted line. A red blob marks `?:`, `int`, `-1`, `1` in the machine tree and `?:`, `<`, `-1`, `1` in the reference tree, joined by a red dotted line.

3. "Semantic Data-flow Match" (green label). The same two functions, except that in the reference the variable is `c` throughout (`public static short Sign ( double c )`, `( c = = 0 )`, `( c < 0 )`). In each, a red arrow points to the parameter in the signature, and two curved red arrows run from the parameter to its two uses in the return statement. Above the machine-translation box is printed:

```
[('d', 7, 'comesFrom', [], []),
('d', 16, 'comesFrom', ['d'], [7]),
('d', 24, 'comesFrom', ['d'], [7] )]
```

Below the columns is the formula, with each term in its own colour (N-Gram Match light blue, Weighted N-Gram Match purple, Syntactic AST Match brown, Semantic Data-flow Match green):

$$\text{CodeBLEU} = \alpha \cdot \text{N-Gram Match (BLEU)} + \beta \cdot \text{Weighted N-Gram Match} + \gamma \cdot \text{Syntactic AST Match} + \delta \cdot \text{Semantic Data-flow Match}$$

Caption: "Figure 1: The proposed CodeBLEU, a weighted syntactic and semantic BLEU for code synthesis evaluation, consists of the original BLEU, the weighted n-gram match, the syntactic AST match, and the semantic data-flow match."

CodeBLEU (Ren et al. 2020)

## Slide 26 — Section divider: LMs that Code: Evaluation Pt. 1

Section divider with the words "LMs that Code: Evaluation Pt. 1".

## Slide 27 — Evaluation Pt. 1: neural code methods scored by text similarity

At this point…

- We have neural methods that can model and generate programs.
  - Code2Vec, CodeBERT: Convert code, queries to embeddings.
  - CodeXGlue, CodeT5, PLBart: Natural Language to coding.
- For generative approaches, we generally evaluate them by text similarity of (output, reference) program.
  - CodeBLEU: BLEU, calibrated for code semantics.

The system names before each colon are underlined as links.

In a box at the bottom: "Coming up, a rapid sequence of observations that shift evaluation from semantic similarity of simple programs to execution-based evaluation of GitHub repositories."

## Slide 28 — Evaluation Pt. 1: Observation 1, code similarity

**Observation 1:** Code similarity doesn’t really matter…

## Slide 29 — Observation 1: same behaviour, very different code (BLEU against tests)

![Slide 29 — Observation 1: same behaviour, very different code (BLEU against tests)](../images/15-coding-agents/slide-29.jpg)

(1) Code similarity doesn’t really matter…

You can write code that looks very different, but achieves the same purpose.

**Figure:** Three code cards side by side, each with its results below.

"Reference" (grey border, tagged "iterative", with "ground truth" below it):

```python
def factorial(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result
```

"Candidate A" (green border, tagged "recursive"):

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

"Candidate B" (red border, tagged "off-by-one"; the `for` line is highlighted pink):

```python
def factorial(n):
    result = 1
    for i in range(2, n):
        result *= i
    return result
```

Below each candidate is a blue bar labelled "BLEU vs. reference", a test run and a verdict:

| | Candidate A | Candidate B |
| --- | --- | --- |
| BLEU vs. reference | 23 | 86 |
| Run tests | `factorial(5) → 120` | `factorial(5) → 24` |
| Verdict | ✓ PASS (green) | ✗ FAIL (expected 120) (red) |

## Slide 30 — Observation 1: HumanEval introduces execution-based evaluation

(1) Code similarity doesn’t really matter…

**HumanEval** introduces execution-based evaluation of Language Models that code.

**Figure:** The title block of a paper.

"Evaluating Large Language Models Trained on Code"

Authors with their affiliation marks as printed: Mark Chen \*1, Jerry Tworek \*1, Heewoo Jun \*1, Qiming Yuan \*1, Henrique Ponde de Oliveira Pinto \*1, Jared Kaplan \*2, Harri Edwards 1, Yuri Burda 1, Nicholas Joseph 2, Greg Brockman 1, Alex Ray 1, Raul Puri 1, Gretchen Krueger 1, Michael Petrov 1, Heidy Khlaaf 3, Girish Sastry 1, Pamela Mishkin 1, Brooke Chan 1, Scott Gray 1, Nick Ryder 1, Mikhail Pavlov 1, Alethea Power 1, Lukasz Kaiser 1, Mohammad Bavarian 1, Clemens Winter 1, Philippe Tillet 1, Felipe Petroski Such 1, Dave Cummings 1, Matthias Plappert 1, Fotios Chantzis 1, Elizabeth Barnes 1, Ariel Herbert-Voss 1, William Hebgen Guss 1, Alex Nichol 1, Alex Paino 1, Nikolas Tezak 1, Jie Tang 1, Igor Babuschkin 1, Suchir Balaji 1, Shantanu Jain 1, William Saunders 1, Christopher Hesse 1, Andrew N. Carr 1, Jan Leike 1, Josh Achiam 1, Vedant Misra 1, Evan Morikawa 1, Alec Radford 1, Matthew Knight 1, Miles Brundage 1, Mira Murati 1, Katie Mayer 1, Peter Welinder 1, Bob McGrew 1, Dario Amodei 2, Sam McCandlish 2, Ilya Sutskever 1, Wojciech Zaremba 1.

## Slide 31 — Observation 1: HumanEval verifies with unit tests

(1) Code similarity doesn’t really matter…

In place of code similarity, HumanEval problems are verified with **unit tests**.

A boxed passage from the paper. The parts highlighted in yellow are shown here in bold:

> In this work, we focus on the task of **generating standalone Python functions from docstrings, and evaluate the correctness of code samples automatically through unit tests**. This is in contrast to natural language generation, where samples are typically evaluated by heuristics or by human evaluators. To accurately benchmark our model, **we create a dataset of 164 original programming problems with unit tests**. These problems assess language comprehension, algorithms, and simple mathematics, with some comparable to simple software interview questions. We release this data along with an evaluation framework at https://www.github.com/openai/human-eval.

## Slide 32 — Observation 1: an example HumanEval problem

(1) Code similarity doesn’t really matter…

HumanEval problems are easy to medium difficulty technical interview questions.

A code box. The final `return` line is highlighted in yellow.

```python
def solution(lst):
    """Given a non-empty list of integers, return the sum of all of the odd elements
    that are in even positions.

    Examples
    solution([5, 8, 7, 1]) ==>12
    solution([3, 3, 3, 3, 3]) ==>9
    solution([30, 13, 24, 321]) ==>0
    """
    return sum(lst[i] for i in range(0,len(lst)) if i % 2 == 0 and lst[i] % 2 == 1)
```

## Slide 33 — Observation 1: non-identical solutions and the pass@k metric

(1) Code similarity doesn’t really matter…

Given the same task, coding agents don’t consistently write the same solution.

Two excerpts from a paper. On the left, the text, which begins mid-sentence:

> way can have high variance. Instead, to evaluate $\text{pass@}k$, we generate $n \geq k$ samples per task (in this paper, we use $n = 200$ and $k \leq 100$), count the number of correct samples $c \leq n$ which pass unit tests, and calculate the unbiased estimator

$$\text{pass@}k := \mathop{\mathbb{E}}\nolimits_ {\text{Problems}}\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right] \quad (1)$$

> Calculating this estimator directly results in very large numbers and numerical instability. In Figure 3, we include a numerically stable numpy implementation that simplifies the expression and evaluates the product term-by-term. One may be tempted to estimate $\text{pass@}k$ with $1-(1-\hat{p})^k$ where $\hat{p}$ is the empirical estimate of pass@1, but we show that it is biased in Appendix A.

On the right: "*Table 1.* Codex, GPT-Neo, & TabNine evaluations for HumanEval. We find that GPT-J pass@1 is between Codex-85M and Codex-300M performance."

| $\text{PASS@}k$ | $k = 1$ | $k = 10$ | $k = 100$ |
| --- | --- | --- | --- |
| GPT-Neo 125M | 0.75% | 1.88% | 2.97% |
| GPT-Neo 1.3B | 4.79% | 7.47% | 16.30% |
| GPT-Neo 2.7B | 6.41% | 11.27% | 21.37% |
| GPT-J 6B | 11.62% | 15.74% | 27.74% |
| TabNine | 2.58% | 4.35% | 7.59% |
| Codex-12M | 2.00% | 3.62% | 8.58% |
| Codex-25M | 3.21% | 7.1% | 12.89% |
| Codex-42M | 5.06% | 8.8% | 15.55% |
| Codex-85M | 8.22% | 12.81% | 22.4% |
| Codex-300M | 13.17% | 20.37% | 36.27% |
| Codex-679M | 16.22% | 25.7% | 40.95% |
| Codex-2.5B | 21.36% | 35.42% | 59.5% |
| Codex-12B | 28.81% | 46.81% | 72.31% |

## Slide 34 — Evaluation Pt. 1: Observation 2, coding is interactive

**Observation 2:** Coding is interactive.

Humans tackle code as a write → execute → revise loop.

We should similarly evaluate LMs in a multi-turn loop w/ execution feedback.

## Slide 35 — Observation 2: function-completion benchmarks, the APPS example

![Slide 35 — Observation 2: function-completion benchmarks, the APPS example](../images/15-coding-agents/slide-35.jpg)

(2) Coding is interactive.

HumanEval, APPS, MBPP all evaluate models on function-completion style tasks.

**Figure:** A paper figure with three boxes, joined left to right by arrows: "Problem" → "Generated Code" → "Test Cases".

The Problem box:

```text
H-Index

Given a list of citations counts, where each citation is a nonnegative integer, write a function h_index that outputs the h-index. The h-index is the largest number h such that h papers have each least h citations.

Example:
Input: [3,0,6,1,4]
Output: 3
```

The Generated Code box:

```python
def h_index(counts):
  n = len(counts)
  if n > 0:
    counts.sort()
    counts.reverse()
    h = 0
    while (h < n and
          counts[h]-1>=h):
      h += 1
    return h
  else:
    return 0
```

The Test Cases box, with a green check mark beside each output:

```text
Input:
[1,4,1,4,2,1,3,5,6]

Generated Code Output:
4

Input:
[1000,500,500,250,100,
100,100,100,100,75,50,
30,20,15,15,10,5,2,1]

Generated Code Output:
15
```

Caption: "Figure 1: An example problem from APPS (left) along with possible generated code (middle) and two example test cases we use to evaluate the generated code (right). Our evaluation framework has test cases and 10,000 code generation problems of varying difficulty levels."

APPS (Hendrycks et al. 2021)

## Slide 36 — Observation 2: InterCode applies ReAct with a terminal environment

(2) Coding is interactive.

Instead of asking for a direct generation of the answer, let’s apply the **ReAct** paradigm and give LM’s a **terminal environment** to refine their answers.

**Figure:** The title block of a paper.

"InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback"

John Yang, Akshara Prabhakar, Karthik Narasimhan, Shunyu Yao. Department of Computer Science, Princeton University. {jy1682, ap5697, karthikn, shunyuy}@princeton.edu

## Slide 37 — Observation 2: InterCode's abstract, interactive coding as an RL environment

(2) Coding is interactive.

Instead of asking for a direct generation of the answer, let’s apply the **ReAct** paradigm and give LM’s a **terminal environment** to refine their answers.

A boxed passage from the paper. The parts highlighted in yellow are shown here in bold:

> Humans write code in a fundamentally interactive manner and rely on constant execution feedback to correct errors, resolve ambiguities, and decompose tasks. **While LLMs have recently exhibited promising coding capabilities, current coding benchmarks mostly consider a static instruction-to-code sequence transduction process**, which has the potential for error propagation and a disconnect between the generated code and its final execution environment. To address this gap, we introduce InterCode, a lightweight, flexible, and easy-to-use framework of **interactive coding as a standard reinforcement learning (RL) environment, with code as actions and execution feedback as observations.**

## Slide 38 — Observation 2: single-turn evaluation

![Slide 38 — Observation 2: single-turn evaluation](../images/15-coding-agents/slide-38.jpg)

(2) Coding is interactive.

Instead of asking for a direct generation of the answer, let’s apply the **ReAct** paradigm and give LM’s a **terminal environment** to refine their answers.

**Figure:** A diagram titled "Single Turn", read from left to right. An information icon and a box "Initial Msg.": "You are helping a user who is trying to do something in a MySQL DB. Respond with the correct SQL command..." Then a person icon and a box "Question": "What is the country code and first name..." Then a robot icon and a box "Action": "<action>". An arrow leads to the words "Evaluate after first action".

## Slide 39 — Observation 2: the ReAct loop and the InterCode environment

![Slide 39 — Observation 2: the ReAct loop and the InterCode environment](../images/15-coding-agents/slide-39.jpg)

(2) Coding is interactive.

Instead of asking for a direct generation of the answer, let’s apply the **ReAct** paradigm and give LM’s a **terminal environment** to refine their answers.

**Figure:** Two diagrams side by side.

On the left, titled "ReAct", read from top to bottom:

- Information icon, box "Initial Msg.": "Interact with a MySQL DB using SQL to... Use interleaving Thought, Action, Obs..."
- Person icon, box "Question": "What is the country code and first name..."
- Box "Agent" with a robot icon: "<thought> → <action>"
- Database icon, box "Observation": "<std. output>"

Two curved arrows in a loop beside the Agent and Observation boxes are labelled "Up to n times". A downward arrow leads to "Terminate when thought chain finishes or exceeds n turns".

On the right, three boxes, "Dockerfile" (blue), "Dataset" (purple) and "Reward Func." (red), have lines that merge into one arrow labelled "init" pointing to a box "Intercode Env." with the bullets "Execution Context", "Execution Handler", "Data Manager" and "Reward Function". A curved arrow goes from the environment to a box "Agent", labelled `step(action) → reward, observation, done, info`. A curved arrow goes from the agent back to the environment, labelled `forward(query, observation) → action`.

## Slide 40 — Observation 2: InterCode-Bash results, single turn against multi-turn

(2) Coding is interactive.

Models ***unilaterally* perform better** on all tasks when given an opportunity to write and debug their answers **via the terminal**.

A table pasted from the paper. The column groups are "Single Turn" and "Try Again ($n = 10$)", each split by file system 1 to 4 and "All"; the rows are "InterCode-Bash Model / File System". Bold as printed.

| Model | Single 1 | Single 2 | Single 3 | Single 4 | Single All | Try Again 1 | Try Again 2 | Try Again 3 | Try Again 4 | Try Again All |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| text-davinci-003 | 10.0 | 32.1 | 28.8 | 33.3 | 24.6 | 30.0 | **52.8** | 32.2 | 44.4 | 38.7 |
| gpt-3.5-turbo | **30.0** | **39.6** | 33.3 | 37.0 | **34.5** | **45.0** | 49.1 | 45.0 | 48.1 | 46.5 |
| gpt-4 | 25.0 | 37.7 | **36.7** | **40.7** | 34.0 | 41.7 | 47.2 | **51.7** | **59.2** | **48.5** |
| text-bison-001 | 15.0 | 22.6 | 11.7 | 22.2 | 17.0 | 23.3 | 28.3 | 16.7 | 22.2 | 22.5 |
| chat-bison-001 | 12.1 | 22.5 | 16.7 | 22.2 | 17.7 | 13.8 | 24.5 | 18.3 | 22.2 | 19.2 |
| Vicuna-13B | 10.0 | 24.5 | 18.3 | 7.4 | 16.0 | 15.0 | 35.8 | 25.0 | 22.2 | 24.5 |
| StarChat-16B | 15.5 | 22.6 | 13.3 | 22.2 | 17.7 | 17.2 | 30.2 | 21.7 | 29.6 | 23.7 |

Caption: "Table 3: Success Rate across file systems for single vs. multi-turn evaluation on InterCode-Bash (refer §A.2). To evaluate models’ ability to interact with different task settings, we evaluate disjoint sets of Bash instructions across four different file systems. Best metrics are in **bold**."

## Slide 41 — Observation 2: success rate against number of interaction turns

![Slide 41 — Observation 2: success rate against number of interaction turns](../images/15-coding-agents/slide-41.jpg)

(2) Coding is interactive.

Models ***unilaterally* perform better** on all tasks when given an opportunity to write and debug their answers **via the terminal**.

**Figure:** Two line charts side by side. Both have "Number of Interaction Turns" on the x axis (1 to 10, one point per turn) and "Success Rate" on the y axis. Each has seven series with the same legend: chat-bison-001 (yellow, solid), gpt-3.5 (green, dashed), gpt-4 (blue, dash-dot), starchat (cyan, dotted), text-bison-001 (purple, dash-dot), text-davinci-003 (grey, solid), vicuna (red, dotted). Values below are read off the axes and are approximate.

"(a) Success rate vs. turns for InterCode-Bash" (y axis ticks 15 to 45):

| Series | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| gpt-4 (blue) | 34 | 45 | 47 | 47 | 47 | 47 | 48 | 48 | 48 | 48 |
| gpt-3.5 (green) | 34 | 41 | 42 | 43 | 44 | 45 | 45 | 45 | 45 | 47 |
| text-davinci-003 (grey) | 25 | 34 | 36 | 38 | 38 | 39 | 39 | 39 | 39 | 39 |
| starchat (cyan) | 18 | 20 | 20 | 22 | 22 | 23 | 23 | 24 | 24 | 24 |
| text-bison-001 (purple) | 17 | 22 | 23 | 23 | 23 | 23 | 23 | 23 | 23 | 23 |
| vicuna (red) | 16 | 23 | 23 | 23 | 23 | 23 | 23 | 23 | 23 | 24 |
| chat-bison-001 (yellow) | 18 | 18 | 19 | 19 | 19 | 19 | 19 | 19 | 19 | 19 |

"(b) Success rate vs. turns for InterCode-SQL" (y axis ticks 0 to 70):

| Series | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| gpt-4 (blue) | 7 | 10 | 34 | 47 | 59 | 64 | 68 | 71 | 73 | 74 |
| gpt-3.5 (green) | 9 | 11 | 13 | 29 | 37 | 41 | 44 | 46 | 46 | 47 |
| text-davinci-003 (grey) | 7 | 11 | 13 | 14 | 15 | 15 | 15 | 15 | 16 | 16 |
| text-bison-001 (purple) | 12 | 12 | 13 | 13 | 13 | 13 | 13 | 13 | 13 | 13 |
| chat-bison-001 (yellow) | 8 | 9 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| starchat (cyan) | 9 | 9 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| vicuna (red) | 3 | 4 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |

## Slide 42 — Evaluation Pt. 1: Observation 3, problems unlike real-world SWE

**Observation 3:** Existing problems don’t really reflect meaningful, real-world SWE.

## Slide 43 — Observation 3: an interview-style coding problem

(3) Real coding tasks are way harder

… ok technically HumanEval reflects the interview stage of real world coding.

**Figure:** A screenshot of a coding-practice website in two panes. The left pane has the tabs "Description" (selected), "Editorial", "Solutions" and "Submissions", and shows:

"3. Longest Substring Without Repeating Characters", marked "Solved", with the tags "Medium", "Topics", "Companies" and "Hint".

"Given a string `s`, find the length of the **longest substring** without duplicate characters."

```text
Example 1:
Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3. Note that "bca" and "cab" are also correct answers.

Example 2:
Input: s = "bbbbb"
Output: 1
Explanation: The answer is "b", with the length of 1.
```

The right pane has the tabs "Code" and "Accepted" (selected), a link "All Submissions", the label "Code | Java", and a numbered listing of 17 lines:

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> map = new HashMap<>();
        int left = 0;
        int max = 0;

        for (int i = 0; i < s.length(); i++) {
            if (map.containsKey(s.charAt(i))) {
                left = Math.max(left, map.get(s.charAt(i)) + 1);
            }
            map.put(s.charAt(i), i);
            max = Math.max(max, i - left + 1);
        }

        return max;
    }
}
```

## Slide 44 — (3) Real coding tasks are way harder: a look at the scikit-learn codebase

![Slide 44 — (3) Real coding tasks are way harder: a look at the scikit-learn codebase](../images/15-coding-agents/slide-44.jpg)

So what does real software work look like? Let’s look at a codebase:

**Figure:** On the left, a circle-packing visualization titled "scikit-learn/scikit-learn". Each dot is a file, sized differently, and dots are grouped in nested circles for directories. Readable directory labels include manifold, feature_extraction, mixture, cluster, utils, semi_supervised, datasets, data, neural_network, svm, src, ensemble, covariance, impute, tree, model_selection, _loss, compose, feature_selection, linear_model (with glm), metrics, inspection, neighbors, preprocessing, decomposition, _plot and many "tests" subfolders; several other labels overlap and are garbled in the image itself. Most dots are dark blue (py), with scattered yellow ones, and a few red, black, green, purple and grey ones. A color legend at the bottom right lists: c, cpp, csv, h, ipg, ipd, px, py, pyx, rst, txt (the "ipg" and "ipd" entries are blurred in the image).

To the right:

- Large API of features
- Complex dependency graph
- Extensive documentation
- Many maintainers, many more users

What are the challenges?

- Loooooong Context
- Identifying bugs, areas to edit
- Understanding function relationships
- Following code structure + style
- Different solutions = different implications

\+ Many, many more!

## Slide 45 — (3) Real coding tasks are way harder: a case study of OSS development

![Slide 45 — (3) Real coding tasks are way harder: a case study of OSS development](../images/15-coding-agents/slide-45.jpg)

So what does real software work look like? A case study of **OSS development**:

**Figure:** A horizontal timeline, a thick black line with a dashed stretch in the middle. A grey package icon marks "V 1.1" on the left and another marks "V 1.2" on the right. Just after V 1.1, a green dot on the line connects upward to a GitHub issue card. Just after that, a purple dot, with a purple package icon above it, connects downward to a merged pull request card.

The issue card (green border):

> **Open** ascii.qdp assumes QDP cmds are upper case
> Issue **#14363**
> **Description**
> ascii.qdp assumes that commands in a QDP file are upper case, for example, for errors they must be "READ SERR 1 2" whereas QDP itself is not case sensitive and case use "read serr 1 2". ...

The pull request card (purple border):

> **Merged** Make ascii.qdp case insensitive
> Fixes **#14363**

Under it is a diff of the file `sphinx/ext/napoleon/docstring.py` (removed lines shaded red, added lines green):

```
    def _parse_other_parameters_section(self, section: str):
-       return self._format_fields(_('Other Parameters'),
-                                  self._consume_fields())
+       if self._config.napoleon_use_param:
+           # Allow to declare multiple parameters at once
+           fields = self._consume_fields(multiple=True)
+           return self._format_docutils_params(fields)
+       else:
+           fields = self._consume_fields()
+           return self._format_fields(_('Other Parameters'), fields)
```

## Slide 46 — (3) Real coding tasks are way harder: turning issue-PR pairs into a task (SWE-bench)

![Slide 46 — (3) Real coding tasks are way harder: turning issue-PR pairs into a task (SWE-bench)](../images/15-coding-agents/slide-46.jpg)

Could we try converting these issue-PR pairs into a coding task?

**Figure:** A pasted paper figure in three columns, read left to right. A dark box on the left holds the inputs: "Issue" with the italic text "data leak in GBDT due to warm start (This is about the non-histogram-based version of...", and "Codebase" listing the folders sklearn/ and examples/ and the files README.rst, reqs.txt, setup.cfg and setup.py. An arrow goes from it to a blue box "Language Model" (with a robot icon). An arrow goes down from the model to a "Generated PR" box marked "+20 −12" with green, red and grey squares; it lists the folder sklearn containing gradient_boosting.py (green plus icon) and helper.py (amber dot icon), and the folder utils (red minus icon). An arrow goes from the PR to a "Unit Tests" table:

| Pre PR | Post PR | Tests |
| --- | --- | --- |
| ✗ | ✓ | join_struct_col |
| ✗ | ✓ | vstack_struct_col |
| ✗ | ✓ | dstack_struct_col |
| ✓ | ✓ | matrix_transform |
| ✓ | ✓ | euclidean_diff |

The paper's caption: "Figure 1: SWE-bench sources task instances from real-world Python repositories by connecting GitHub issues to merged pull request solutions that resolve related tests. Provided with the issue text and a codebase snapshot, models generate a patch that is evaluated against real tests."

[Jimenez et al., 2023]

## Slide 47 — (3) Real coding tasks are way harder: an example SWE-bench task instance

![Slide 47 — (3) Real coding tasks are way harder: an example SWE-bench task instance](../images/15-coding-agents/slide-47.jpg)

Could we try converting these issue-PR pairs into a coding task?

**Figure:** A pasted example of one task instance. The left panel holds the metadata and problem statement; the right side stacks a "Test Patch" box above a "Gold Patch" box. Added diff lines are shaded green, removed lines red.

**Metadata**

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| Repo | sympy / sympy | Issue #s | [17006] |
| Instance ID | sympy__sympy-17022 | Pull Number | 17022 |
| Created At | Jun 9, 2019 | Base Commit | b6fbc76 |

**Problem Statement**

Using lambdify on an expression containing an identity matrix gives us an unexpected result:

```
>>> import numpy as np
>>> n = symbols('n', integer=True)
>>> A = MatrixSymbol("A", n, n)
>>> a = np.array([[1, 2], [3, 4]])
>>> f = lambdify(A, A + Identity(n))
>>> f(a)
array([[1.+1.j, 2.+1.j],
       [3.+1.j, 4.+1.j]])
```

Instead, the output should be `array([[2, 2], [3, 5]])` , since we're adding an identity matrix to the array. Inspecting the globals and source code of f shows us why we get the result:

```
>>> import inspect
>>> print(inspect.getsource(f))
def _lambdifygenerated(A):
    return (I + A)
>>> f.__globals__['I']
1j
```

The code printer prints `I` , which is currently being interpreted as a Python built-in complex number. Printer should support identity matrices ...

**Test Patch**, `sympy/printing/tests/test_pycode.py [...]`

```
  9    from sympy.logic import And, Or
 10 -  from sympy.matrices import SparseMatrix, MatrixSymbol
 11 +  from sympy.matrices import SparseMatrix, MatrixSymbol, Identity
 12    from sympy.printing.pycode import (
...
 46    def test_NumPyPrinter():
 47        p = NumPyPrinter()
 48        assert p.doprint(sign(x)) == 'numpy.sign(x)'
 49        A = MatrixSymbol("A", 2, 2)
 50        assert p.doprint(A**(-1)) == "numpy.linalg.inv(A)"
 51        assert p.doprint(A**5) == "numpy.linalg.matrix_power(A, 5)"
 52 +      assert p.doprint(Identity(3)) == "numpy.eye(3)"
```

**Gold Patch**, `sympy/printing/pycode.py`

```
609            return "%s(%s)" % (func, self._print(expr.tolist()))
610
611 +      def _print_Identity(self, expr):
612 +          shape = expr.shape
613 +          if all([dim.is_Integer for dim in shape]):
614 +              return "%s(%s)" % (self._module_format('numpy.eye'),
       self._print(expr.shape[0]))
615 +          else:
616 +              raise NotImplementedError("Symbolic matrix dimensions are not
       yet supported for identity matrices")
617 +
618        def _print_BlockMatrix(self, expr):
```

## Slide 48 — (3) Real coding tasks are way harder: SWE-bench task distribution and statistics

![Slide 48 — (3) Real coding tasks are way harder: SWE-bench task distribution and statistics](../images/15-coding-agents/slide-48.jpg)

Could we try converting these issue-PR pairs into a coding task?

**Figure:** On the left, a pie chart of task counts per repository, one slice each for 12 repositories, with the count printed in the label: django (850), astropy (95), xarray (110), sympy (386), sphinx (187), seaborn (22), scikit-learn (229), requests (44), pytest (119), pylint (57), matplotlib (184), flask (11). django is by far the largest slice (orange, top right), followed by sympy (green, bottom).

Its caption: "Figure 3: Distribution of SWE-bench tasks (in parenthesis) across 12 open source GitHub repositories that each contains the source code for a popular, widely downloaded PyPI package."

On the right, a table with the caption "Table 1: Average and maximum numbers characterizing different attributes of a SWE-bench task instance. Statistics are micro-averages calculated without grouping by repository."

| | | Mean | Max |
| --- | --- | --- | --- |
| Issue Text | Length (Words) | 195.1 | 4477 |
| Codebase | # Files (non-test) | 3,010 | 5,890 |
| Codebase | # Lines (non-test) | 438K | 886K |
| Gold Patch | # Lines edited | 32.8 | 5888 |
| Gold Patch | # Files edited | 1.7 | 31 |
| Gold Patch | # Func. edited | 3 | 36 |
| Tests | # Fail to Pass | 9.1 | 1633 |
| Tests | # Total | 120.8 | 9459 |

## Slide 49 — (3) Real coding tasks are way harder: models struggle on SWE-bench

![Slide 49 — (3) Real coding tasks are way harder: models struggle on SWE-bench](../images/15-coding-agents/slide-49.jpg)

Models really struggle at this task.

On the left, a results table (bold as printed):

| Model | SWE-bench % Resolved | SWE-bench % Apply |
| --- | --- | --- |
| Claude 3 Opus | **3.79** | 46.56 |
| Claude 2 | 1.97 | 43.07 |
| ChatGPT-3.5 | 0.17 | 26.33 |
| GPT-4-turbo | 1.31 | 26.90 |
| SWE-Llama 7b | 0.70 | 51.74 |
| SWE-Llama 13b | 0.70 | **53.62** |

**Figure:** On the right, two grouped bar charts sharing a y-axis "% of Tasks" (0 to 50). The legend "Status" has two series: Resolved (blue) and Applied (orange). The left chart's x-axis is "# of Input Tokens", the right chart's is "# of Issue Tokens". Values are read off the axis.

- Resolved (blue), by input tokens: <20k about 8; 20k-50k about 2; 50k-100k close to 0; >100k about 0.
- Applied (orange), by input tokens: <20k about 50; 20k-50k about 40; 50k-100k about 31; >100k about 8.
- Resolved (blue), by issue tokens: <500 about 5.5; 500-1k about 4.5; 1k-2k about 3.5; >2k about 4.
- Applied (orange), by issue tokens: <500 about 45; 500-1k about 42; 1k-2k about 45; >2k about 38.

The caption: "Figure 5: We compare the performance of Claude 2 on tasks partitioned by total input length and by only the issue length."

## Slide 50 — Evaluation Pt. 1 Summary

**Where we started** (2020)

- Models directly generate a program from a natural language prompt.
- We evaluate them on the semantic similarity between outputs and references.

**Where we got to** (2024)

- Models write and develop their solutions inside a terminal environment.
- We evaluate them on whether their outputs pass a set of hidden unit tests.

## Slide 51 — Section divider: LMs that Code: Agents

Section divider with the words "LMs that Code: Agents".

## Slide 52 — Agents: from evaluation to the scaffold question

**Where we started** (2020)

- Models directly generate a program from a natural language prompt.
- We evaluate them on the semantic similarity between outputs and references.

**Where we got to** (2024)

- Models write and develop their solutions inside a terminal environment.
- We evaluate them on whether their outputs pass a set of hidden unit tests.

In a black-bordered box, added below the summary of slide 50:

Model performance is heavily influenced by *how* the model touches the environment. Can we design the **scaffold** middleware to improve performance?

## Slide 53 — Agents: SWE-bench's initial RAG baselines and SWE-Llama

![Slide 53 — Agents: SWE-bench's initial RAG baselines and SWE-Llama](../images/15-coding-agents/slide-53.png)

SWE-bench’s initial baselines were a **RAG** based system. Given an issue, use a spare retriever to identify relevant files, then have the model modify selected files.

**Figure:** A flow diagram read left to right. Two grey boxes on the left have connectors that merge into one arrow pointing to a middle box, from which an arrow points to the output on the right.

- Top left box: "**CodeLlama-Python 7/13b**": "Llama 2 fine-tuned on Code and Python".
- Bottom left box: "**SWE-bench-train**": "37 repositories", "19000 Issue-PR pairs".
- Middle box: "**Llamao**": "LoRA fine-tuning", "Seqs up to 30K tokens", "Flash Attn. + Multi-GPU Sequence Processing".
- Output, under a cartoon llama icon: "SWE-Llama 7b", "SWE-Llama 13b".

## Slide 54 — Agents: why not plug GPT-4 straight into the terminal

![Slide 54 — Agents: why not plug GPT-4 straight into the terminal](../images/15-coding-agents/slide-54.jpg)

Why can’t we just plug GPT-4 into the terminal?

**Figure:** On the left, a diagram of an exchange read top to bottom, with a user icon, robot icons for the agent's turns and terminal icons for the environment's replies.

```
Question:  Find all text files in the testbed directory and
           subdirectories and concatenate them into a single file
Agent:     pwd
Bash Env:  /
Agent:     ls
Bash Env:  testbed  dir1  dir2  dir3  hello.txt
...
Agent:     find /testbed -type f -name ‘*.txt’...
Bash Env:  /testbed/dir3/textfile6.txt  /testbed...
Agent:     submit
```

On the right, in a black-bordered box:

Simplest approach:

1. LM provides bash actions
2. Standard output given back to LM.

But LMs struggle to make sense of raw terminal output.

Humans rely tools like bash, VSCode, and vim to build software

But, LMs can’t use them. **Why?**

## Slide 55 — Agents: how LMs differ from human software users

![Slide 55 — Agents: how LMs differ from human software users](../images/15-coding-agents/slide-55.jpg)

LMs differ from humans and software users

- Take discrete steps in the environment
- Sensitive to noisy input
- Can’t rely on GUIs / visual information
- BUT, they could benefit from many of the features that humans do

**Figure:** On the right, a screenshot of a VS Code window titled "p-swe-agent [SSH: bitbop.io]", showing a human's working setup. On the left is the file explorer (folders such as agent, analysis, config, data, docker, evaluation, intercode, scripts, trajectories, and files such as environment.yml and README.md). The editor shows `swe_env.py`, with `class SWEEnv(gym.Env):` and `def install_env(self) -> None:` containing `subprocess.run` with a `docker cp` command and a `conda create` call. Below is a terminal listing `.jsonl` files whose names start "sweep-01-gpt-4-1106-preview" and the output of listing the trajectories folder.

## Slide 56 — Agents: introducing SWE-agent and the Agent-Computer Interface

![Slide 56 — Agents: introducing SWE-agent and the Agent-Computer Interface](../images/15-coding-agents/slide-56.jpg)

Introducing **SWE-agent**: Let’s take the ReAct-based loop for coding introduced by InterCode, and apply it to SWE-bench!

**Figure:** A loop between three parts. A blue box "LM Agent" (with a robot icon) is on the left, a grey panel "Agent-Computer Interface" in the middle and an orange box "Computer" on the right. A blue arrow goes from the LM Agent through the box "LM-friendly commands" (Navigate repo, Search files, Use file viewer, Edit lines) to the Computer. An orange arrow goes from the Computer back through the box "LM-friendly environment feedback" to the LM Agent. The Computer holds "Terminal" and "Filesystem" (sklearn/, examples/, README.rst).

[Yang et al., 2024]

## Slide 57 — Agents: interface, harness, scaffold and agent as terms

“Agent Computer Interface”, “Harness”, “Scaffold”, “Agent” ⇐ These terms refer to same thing, an **interface** facilitating how LMs interact with a terminal environment.

**Figure:** The same SWE-agent loop diagram as on slide 56, unchanged; only the text above it is new.

[Yang et al., 2024]

## Slide 58 — Agents: why bash alone fails at editing, and linting edits

![Slide 58 — Agents: why bash alone fails at editing, and linting edits](../images/15-coding-agents/slide-58.jpg)

Why didn’t vanilla InterCode (models give bash ⇒ get standard output) just work?

**Figure:** A worked example. A blue banner across the top reads "sympy/sympy (24102)" and "**Issue**: Cannot parse Greek characters (and possibly others) in parse_mathematica. The old Mathematica parser `mathematica` ...". Below it, a large red panel "Bash-Only Strategy" on the left; on the right a grey panel "Edit Function" above two panels side by side, an orange "No Linting" and a green "With Linting".

**Bash-Only Strategy** (two columns). A note: "At this point, the agent has identified the buggy file." Then:

```
[thought] I will use the `cat` command to display the contents of `sympy/parsing/mathematica.py`...
$ cat parsing/mathematica.py

import re
import typing
from itertools import product
from typing import Any, Dict
(1075 more lines omitted)

[thought] To fix the issue, we need to modify the `MathematicaParser` class...
$ sed -i "/# trigonometric,
e.t.c./i \ \ \ \ \ \ 'λ':
'Symbol(\"λ\")'," mathematica.py

(No Output)

[thought] It seems there was a mis-understanding... I will write a Python script to add the necessary rules...
$ echo "import re
file_path = 'parsing/
    mathematica.py'
with open(file_path) as file:
    content = file.readlines()
(26 more lines omitted)
```

Then: "Agent struggles with editing to no avail..." and at the bottom "Failure Modes: (1) No std. out ➤ uncertainty (2) `cat` floods context window (3) LM must track many states (e.g. line #s, pre/post-edit)".

**Edit Function**:

```
[thought] Let's edit the `_atom_conversions` dictionary to include the mapping....
$ edit 1055:1058 [Code Snippet] end_of_edit
```

**No Linting** (the resulting file, with a stray closing brace):

```
1053:   Function=_parse...
1054: )
1055: _atom_conversions = {
1056:   "I": I,
1057:   "Pi": pi,
1058:   "E": E,
1059:   "λ": symbols('lamda'),
1060: }
1061: }
1062: def _from_fullform...
```

Caption: "Recovery from self-incurred edit errors is difficult".

**With Linting**:

```
Your proposed edit has introduced
  new syntax error(s).
- E999 IndentationError

How your edit would have looked if
  applied
[File Viewer w/ Edit Applied]
The original code before your edit
[File Viewer of Original Code]

Your changes have NOT been applied.
Fix your edit command & try again.
```

Caption: "“LM-centric” `edit` = (1) Show pre/post-edit (2) Prevent errors".

## Slide 59 — Agents: why bash alone fails at search, and summarized search

![Slide 59 — Agents: why bash alone fails at search, and summarized search](../images/15-coding-agents/slide-59.jpg)

Why didn’t vanilla InterCode (models give bash ⇒ get standard output) just work?

**Figure:** A second worked example. A blue banner reads "pvlib/pvlib-python (1224)" and "**Issue**: It should be impossible to instantiate a PVSystem with no Arrays. Currently this is possible via `PVSystem(arrays=[])`...". Below it are three panels side by side: red "Bash-Only Strategies", orange "Search V1" and green "Search V2".

**Bash-Only Strategies**:

```
[thought] First, I should list out all the files in the codebase that may contain the definition of PVSystem.
$ ls

benchmarks/  setup.cfg
docs/        versioneer.py
pvlib/       README.md
setup.py     ...

[thought] It’s most like the source file is in the pvlib/ folder. Let’s change directory.
$ cd pvlib/
```

Caption: "Failure Modes: (1) Repeats of `ls` + `cd` (2) `grep`, `find` with extreme # of search results".

**Search V1**:

```
[thought] I will use the `search_all` command to find occurrences of "PVSystem”...
$ search_all “PVSystem”

[Result 1/15 (Line 70)]
[File: pvlib/pvsystem.py
    (3095 lines total)]
22:# a dict of required pa...
23:_DC_MODEL_PARAMS = {
24:    'sapm': {
(97 more lines omitted)

[thought] This is not the PVSystem class def...
$ next
```

Caption: "Agent continues to do `next` and `prev` until all search results are exhuasted."

**Search V2**:

```
[thought] The next step is to locate the `PVSystem` class in the codebase and modify the constructor...
$ search_dir “class PVSystem”

Found 1 matches for "class
    PVSystem" in /pvlib-python:
/pvlib__pvlib-python/pvlib/
    pvsystem.py (1 matches)
End of matches

[thought] It’s located in `pvlib/pvsystem.py`...
$ open pvlib/pvsystem.py
```

Caption: "“LM-centric” search = (1) Show all results in single output (2) Tell agent to retry if too many results."

## Slide 60 — Agents: cascading failures and context management

![Slide 60 — Agents: cascading failures and context management](../images/15-coding-agents/slide-60.jpg)

LMs (Claude 3 Opus, GPT 4-Turbo) often exhibit “cascading” failures.

Early investigations around **context management** as an intervention to prevent such error modes.

Removing errant actions from the history seemed to help model performance.

**Figure:** On the right, the agent's context drawn as a vertical stack of blocks, top to bottom:

1. "System Prompt" (grey): "Describe the setting", "Provide instructions", "Show command documentation"
2. "Demonstration" (light blue): "Show a full successful example trajectory"
3. "Issue statement" (purple)
4. Thought / Action (blue)
5. Collapsed Response (grey)
6. Malformed Thought / Action (grey, red outline)
7. Thought / Action
8. Collapsed Response
9. Thought / Action
10. Empty Response (pink)
11. Thought / Action
12. Environment Response (pink)
13. Submit (blue)
14. "Patch File" (yellow): `diff --git a/src/sqlfluff/rules/L060.py b/src/sqlfluff/rules/L060.py`, `--- a/src/sqlfluff/rules/L060.py`, `+++ b/src/sqlfluff/rules/L060.py`

Orange annotations with arrows: "Old Format Errors Are Removed" points to the Malformed Thought / Action block; "Old Observations Are Collapsed" points to the two Collapsed Response blocks; "Notify The Model Explicitly When No Output is Produced" points to the Empty Response block.

## Slide 61 — Agents: SWE-agent's main results

Performance improvements echo the boosts that InterCode surfaced for models.

"Table 1: Main results for SWE-agent performance on the full and Lite splits of the SWE-bench test set. We benchmark models in the SWE-agent, Basic CLI, and Retrieval Augmented Generation (RAG) settings established in SWE-bench [20]."

| Model | SWE-bench % Resolved | SWE-bench $ Avg. Cost | SWE-bench Lite % Resolved | SWE-bench Lite $ Avg. Cost |
| --- | --- | --- | --- | --- |
| RAG w/ GPT-4 Turbo | 1.31 | 0.13 | 2.67 | 0.13 |
| RAG w/ Claude 3 Opus | 3.79 | 0.25 | 4.33 | 0.25 |
| Shell-only agent w/ GPT-4 Turbo | - | - | 11.00 | 1.46 |
| Shell-only agent w/ GPT-4 Turbo, w/o Demonstration | - | - | 7.33 | 0.79 |
| SWE-agent w/ GPT-4 Turbo | **12.47** | 1.59 | **18.00** | 1.67 |
| SWE-agent w/ Claude 3 Opus | 10.46 | 2.59 | 13.00 | 2.18 |

## Slide 62 — Agents: ablating harness design choices

You can ablate the effects of difference harness design choices.

"Table 3: SWE-bench Lite performance under ablations to the SWE-agent interface, which is denoted by 🤠. We consider different approaches to searching and editing (see Figures 5 and 6, respectively). We also verify how varying the file viewer window size affects performance, and we ablate the effect of different context management approaches."

Four small tables side by side; the red figures with a down arrow are the drop from the SWE-agent configuration (🤠).

| Group | Setting | Score | Drop |
| --- | --- | --- | --- |
| Editor | `edit` action | 15.0 | ↓3.0 |
| Editor | w/ linting 🤠 | 18.0 | |
| Editor | No `edit` | 10.3 | ↓7.7 |
| Search | Summarized 🤠 | 18.0 | |
| Search | Iterative | 12.0 | ↓6.0 |
| Search | No search | 15.7 | ↓2.3 |
| File Viewer | 30 lines | 14.3 | ↓3.7 |
| File Viewer | 100 lines 🤠 | 18.0 | |
| File Viewer | Full file | 12.7 | ↓5.3 |
| Context | Last 5 Obs. 🤠 | 18.0 | |
| Context | Full history | 15.0 | ↓3.0 |
| Context | w/o demo. | 16.3 | ↓1.7 |

## Slide 63 — Agents: analyzing trajectories (actions per turn and failure modes)

![Slide 63 — Agents: analyzing trajectories (actions per turn and failure modes)](../images/15-coding-agents/slide-63.jpg)

Analyzing agent trajectories surfaces interesting findings about model behavior.

**Figure:** Two charts from the paper. On the left, a stacked bar chart with x-axis "Turn" (0 to about 38, ticks every 3) and y-axis "Frequency" (ticks 0 to 250, bars reaching about 285). The legend has 15 actions: search_dir, search_file, find_file, find, create, edit, exit cost, submit, open, scroll_up, scroll_down, goto, python3, python, pytest. Total bar height falls from about 285 at turns 0-2 to about 250 at turn 6, 160 at turn 10, 87 at turn 15, 50 at turn 19, 36 at turn 24, 21 at turn 30, 12 at turn 33 and almost nothing after turn 36. Segment sizes below are read off the axis; the thinnest segments cannot be told apart.

- search_dir (dark red): about 50 at turn 0 and 30 at turn 3, under 10 elsewhere.
- search_file (brick red): about 30 at turn 2, 35 at turn 5 and 20 at turn 7; small later.
- find_file and find (orange shades): together about 55 at turn 0, 75 at turn 3, 17 at turn 5; small later.
- create (dark green): about 180 at turn 0, about 18 at turn 3 and 12 at turn 5; small later.
- edit (green): about 180 at turn 1, 48 at turn 2, 75 at turn 3, 85 at turns 4 and 6, 100 at turn 5; the largest segment at most turns from about 6 to 25, shrinking with the totals.
- submit (grey): absent at turns 0-2, small (about 5-10) at turns 3-6, about 18 at turn 7, about 30 at turns 8 and 9, about 25 at turn 10, then smaller.
- open (dark blue): about 93 at turn 1, 98 at turn 4, 25 at turn 3; smaller later.
- scroll_up, scroll_down and goto (lighter blues): mostly from turn 2 on, a few tens at most in any turn.
- python (mustard): about 157 at turn 2, then roughly 10-50 per turn, shrinking to under 10 from about turn 20.
- python3 and pytest (olive, pale yellow): not distinguishable as sizeable segments.
- exit cost (black): appears in the last turns, about 5 at turn 33 and most of the tiny bars near turn 36.

The caption: "Figure 7: The frequency with which actions are invoked at each turn by SWE-agent w/ GPT-4 for task instances that it solved on the SWE-bench full test set (286 trajectories)."

On the right, a pie chart of failure modes with values printed on the slices:

| Failure mode | Value |
| --- | --- |
| Incorrect Implementation | 39.9 |
| Overly Specific Implementation | 12.1 |
| Failed to Recover from Edit | 23.4 |
| Failed to Find Edit Location | 12.9 |
| Failed to Find Relevant File | 2.4 |
| Gave Up Prematurely | 4.8 |
| Can’t Reproduce | 2.4 |
| Ran Out of Time | 2.0 |

The caption: "Figure 8: Failure mode distribution for SWE-agent w/ GPT-4 Turbo trajectories of unresolved instances. Each instance is labeled automatically using an LM with the categories from Table 9."

## Slide 64 — Agents: the explosion of scaffold innovations on SWE-Bench Verified

![Slide 64 — Agents: the explosion of scaffold innovations on SWE-Bench Verified](../images/15-coding-agents/slide-64.jpg)

[2024 - now] An explosion of scaffold innovations soon followed. Scaffolds showed better performance, more cost efficient, more advanced tools.

**Figure:** A screenshot of a leaderboard web page titled "SWE-Bench Verified", with buttons "Paper", "Dataset" and "Code" and tabs "Details" (selected), "Trends" and "Reviews". The section "Progress Over Time" ("Interactive timeline showing model performance evolution on SWE-Bench Verified") holds a scatter chart with a step line. The y axis is "Score" from 0 to 1 (ticks 0, 0.2, 0.4, 0.6, 0.8, 1). The x axis is time, with ticks Jul, Oct, 2025, Apr, Jul, Oct, 2026, Apr, Jul; the points start before the first "Jul" tick (in 2024) and end after the last one. The legend has three entries:

- "State-of-the-art frontier" (blue step line): about 0.17 at the start (before Jul 2024), about 0.33 in Aug 2024, about 0.41 in Sep 2024, about 0.49 from late Oct 2024, about 0.66 in Jan 2025, about 0.70 in Feb 2025, about 0.73 from May 2025, about 0.75 from Aug 2025, about 0.76 in Nov 2025, about 0.81 from late Nov 2025, about 0.94 from Apr 2026, and about 0.95 from Jun 2026 to the right edge.
- "Open" (green dots): appear from Jan 2025 (about 0.66); many lie between about 0.55 and 0.8 from mid 2025 on, with low points of about 0.32 (Jun 2025) and about 0.34 (Mar 2026).
- "Proprietary" (purple dots): span the whole period, from about 0.17 at the start (lowest about 0.09 around Jul 2024) up to about 0.95; a few later points lie low, at about 0.23 to 0.24 (Apr to May 2025) and about 0.39 (Dec 2025). The last point, at the right edge, is about 0.92.

A side panel on the right reads:

- PROPERTIES: Categories: Reasoning, Frontend Development, Code; Modality: Text; Language: EN; Max Score: 1
- VERIFICATION: Verified: 0; Self-reported: 117; Status: Unverified
- PAPER: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?", Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao +3 more, 2023-10-10. "Language models have outpaced our ability to evaluate them effectively, but for their future development it is essential to study the frontier of their capabilities. We find real-world software engineering to be a rich,..." Show more
- Last updated October 11, 2026

Source printed under the screenshot, as a link: LLMStats

## Slide 65 — Agents: from agent-based and workflow-based systems to agent-based only

In 2024 - early 2025, researchers continue to pursue both agent-based and workflow-based systems.

By mid 2025, essentially all AI coding systems are agent based.

## Slide 66 — Agents: AutoCodeRover

![Slide 66 — Agents: AutoCodeRover](../images/15-coding-agents/slide-66.jpg)

**AutoCodeRover** (Zhang et al. 2024), remains a more RAG oriented approach, but heavily constrains the search

**Figure:** A paper figure captioned "Figure 2: Overall workflow of AUTOCODEROVER.", read from left to right: a green box "Problem Statement", a hollow arrow into a dashed box labeled "Context retrieval stage", a yellow box "Buggy locations", a hollow arrow into a second dashed box labeled "Patch generatation stage" (as printed), and a blue box "Final patch".

- Context retrieval stage (a document-search icon and a robot icon at the top): the prompt "Collect context by invoking APIs." points to "API invocations"; an arrow goes from "API invocations" down-left to the message "Results of the invocations: ..."; that message points to "Context analysis", which points up to the diamond "sufficient?". "No" returns to "API invocations"; "Yes" leads to "Buggy locations".
- Patch generation stage (a document-search icon and another robot icon): the prompt "Code at buggy location: ... Please write patch." points into "Patch generation", which points to the diamond "Can be applied?". "Yes" leads to "Final patch"; "No" goes back to the message "Patch cannot be applied to program. Please try again.", which points into "Patch generation".

## Slide 67 — Agents: OpenHands

![Slide 67 — Agents: OpenHands](../images/15-coding-agents/slide-67.jpg)

**OpenHands** (Wang et al. 2024) is SWE-agent-esque, with a thorough study of a broader toolkit + more expansive evaluation. **Coding agents = general agents?**

A pasted paper header (with a raised-hands emoji): "OPENHANDS: AN OPEN PLATFORM FOR AI SOFTWARE DEVELOPERS AS GENERALIST AGENTS". Authors: Xingyao Wang (1,10), Boxuan Li (2), Yufan Song (2), Frank F. Xu (2), Xiangru Tang (3), Mingchen Zhuge (6), Jiayi Pan (4), Yueqi Song (2), Bowen Li, Jaskirat Singh (7), Hoang H. Tran (8), Fuqiang Li, Ren Ma, Mingzhang Zheng, Bill Qian (3), Yanjun Shao (3), Niklas Muennighoff (5), Yizhe Zhang, Binyuan Hui (9), Junyang Lin (9), Robert Brennan (10), Hao Peng (1), Heng Ji (1), Graham Neubig (2,10). Affiliations: 1 UIUC, 2 CMU, 3 Yale, 4 UC Berkeley, 5 Contextual AI, 6 KAUST, 7 ANU, 8 HCMUT, 9 Alibaba, 10 All Hands AI. xingyao6@illinois.edu, gneubig@cs.cmu.edu

Table 2: Evaluation benchmarks in OpenHands.

| Category | Benchmark | Required Capability |
| --- | --- | --- |
| Software | SWE-Bench (Jimenez et al., 2024) | Fixing Github issues |
| Software | HumanEvalFix (Muennighoff et al., 2024) | Fixing Bugs |
| Software | BIRD (Li et al., 2023b) | Text-to-SQL |
| Software | BioCoder (Tang et al., 2024c) | Bioinformatics coding |
| Software | ML-Bench (Tang et al., 2024b) | Machine learning coding |
| Software | Gorilla APIBench (Patil et al., 2023) | Software API calling |
| Software | ToolQA (Zhuang et al., 2024) | Tool use |
| Web | WebArena (Zhou et al., 2023a) | Goal planning & realistic browsing |
| Web | MiniWoB++ (Liu et al., 2018) | Short trajectory on synthetic web |
| Misc. Assistance | GAIA (Mialon et al., 2023) | Tool-use, browsing, multi-modality |
| Misc. Assistance | GPQA (Rein et al., 2023) | Graduate-level Google-proof Q&A |
| Misc. Assistance | AgentBench (Liu et al., 2023) | Operating system interaction (bash) |
| Misc. Assistance | MINT (Wang et al., 2024b) | Multi-turn math and code problems |
| Misc. Assistance | Entity Deduction Arena (Zhang et al., 2024a) | State tracking & strategic planning |
| Misc. Assistance | ProofWriter (Tafjord et al., 2021) | Deductive Logic Reasoning |

**Figure:** An architecture diagram with these parts:

- "User Interface" (top left): Command Line, Web UI, IDE Plugins, [...]. A green dashed loop labeled "Multi-turn User-Agent Interaction" runs between it and the event stream.
- "Agent: produce new action" (left): a yellow box "Event History [Past Action(s) & Observation(s)]" connects from the event stream and points down into the Agent. A blue "Action" arrow goes from the Agent into the event stream.
- "Abstraction" (bottom left): "Event Stream: List[Action_1, Observation_1, Action_2, ...]", "Agent: Event History -> Action", "Runtime: Action -> Observation".
- "Event Stream, where all Action-Observation(s) are tracked" (middle): nine numbered entries (user message yellow, actions blue, observations orange), with entries 1 to 3 inside a yellow dashed outline:

```
[1] Message (source=user)
Can you create a list of numbers from 1 to 10, and
create a web page to display them at port 5000?

[2] IPythonRunCellAction (source=agent)
Sure! Let me create a file first:
<execute_ipython>
create_file('app.py')
</execute_ipython>

[3] IPythonRunCellObservation
[File: /workspace/app.py (1 lines total)]
1|
[File app.py created.]

[4] IPythonRunCellAction (source=agent)
I will write the Python code for starting a server.
<execute_ipython>
EDITED_CODE=\"\"\"[Omitted for Brevity]\"\"\"
edit_file(start=1, end=1, content=EDITED_CODE)
</execute_ipython>

[5] IPythonRunCellObservation
[... Omitted for Brevity ...]
4|@app.route('/')
5|def index():
6|    numbers = list(range(1, 11))
7|    return str(numbers)
[... Omitted for Brevity ...] [File updated.]

[6] CmdRunAction (source=agent)
I have created a Python file `app.py` that will
display a list of numbers from 1 to 10 when you run
it. Let me run the server for you:
<execute_bash>
python3 app.py > server.log 2>&1 &
cat server.log
</execute_bash>

[7] CmdRunObservation
[1] 124
* Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not
use it in a production deployment. Use a
production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit

[8] BrowseInteractiveAction (source=agent)
The server is running on port 5000 with PID 124. Let
me browse to the page at http://127.0.0.1:5000
<execute_browse>
goto("http://127.0.0.1:5000")
</execute_browse>

[9] BrowserOutputObservation
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

- "Agent Runtime, where each Action execution leads to an Observation" (right): a "Docker Sandbox" ("OpenHands automatically install “action execution API” into user-provided arbitrary docker images") containing the "OpenHands-maintained Action Execution API" with three blocks: "Interactive Python (IPython) Server" (Jupyter logo), "Bash Shell" and "Browser, Playwright Chromium". A blue "Action" arrow goes from the event stream into this API, and an orange "Observation" arrow goes from it back to the event stream.

Figure caption: "Figure 2: OpenHands consists of 3 main components: 1) **Agent abstraction** where community can contribute different implementation of agents (§2.1) into agenthub (§3); 2) **Event stream** for tracking history of actions and observations; 3) **Runtime** to execute all actions into observations (§2.2)."

## Slide 68 — Agents: Agentless

![Slide 68 — Agents: Agentless](../images/15-coding-agents/slide-68.jpg)

**Agentless** (Xia et al. 2024): Where SWE-agent lets the model decide every step, Agentless removes the decisions entirely (localize → repair → validate) and stays competitive at a fraction of the cost.

A pasted paper header: "AGENTLESS (cat emoji): Demystifying LLM-based Software Engineering Agents", Chunqiu Steven Xia*, Yinlin Deng*, Soren Dunn, Lingming Zhang, University of Illinois Urbana-Champaign, {chunqiu2, yinlind2, sorend2, lingming}@illinois.edu

**Figure:** A pipeline diagram captioned "Figure 1: Overview of AGENTLESS.", with ten numbered steps in three colored regions. The legend gives blue = "Localization", purple = "Repair", green = "Patch Validation", a robot icon = "LLM" and a card icon = "Embedding". Each stage carries an "Issue:" card reading "Lambdify misinterprets some matrix expressions Using lambdify on an ...".

- Input (left): the Issue card and a "Project Codebase" of folders and files.
- Localization (blue, top): (1) the codebase becomes a "Repo structure" listing (`views/` with `__init__.py`, `csrf.py`, `static.py`, and `generic/` with `detail.py`, `__init__.py`, `edit.py`, `list.py`). (2) An LLM and (3) an embedding over the Project Codebase and the issue are combined (a plus sign) to "Localize to Top-N Files", giving `static.py` (class RegexValidator), `generic/detail.py` (class Handler) and `csrf.py` (class Truncator). (4) An LLM step, "Localize to Classes & Functions", gives `function: edit_matrix` and `class: Handler, ExtHandler`. (5) An LLM step, "Localize to Edit Locations", passes on to the repair stage, where the result shows as `lines: 120-230` and `class: Handler`.
- Repair (purple, bottom right): (6) an LLM performs "Generate Patches", producing a stack of several patches (+12 -20).
- Patch validation (green, bottom left): (7) an LLM performs "Generate Reprod. Tests", giving several `test.py` files; (8) they are narrowed to one `test.py`, with a red arrow from the project codebase feeding this step; (9) "Filter&Rank Patches" uses that test on the patches from the repair stage (a second red arrow from the codebase feeds in here) to give one patch; (10) that becomes the "Submitted Patch".

## Slide 69 — Agents: SWE-Search

![Slide 69 — Agents: SWE-Search](../images/15-coding-agents/slide-69.jpg)

**SWE-search** (Antoniades et al. 2024): Where SWE-agent commits to a single trajectory, SWE-Search explores many with tree search and backtracks from dead ends, spending more compute at test time for better results.

A pasted paper header: "SWE-SEARCH: ENHANCING SOFTWARE AGENTS WITH MONTE CARLO TREE SEARCH AND ITERATIVE REFINEMENT", Antonis Antoniades (1*), Albert Örwall (2*), Kexun Zhang (3), Yuxi Xie (4), Anirudh Goyal (5), William Wang (1); 1 University of California, Santa Barbara, 2 Moatless AI, 3 Carnegie Mellon University, 4 National University of Singapore, 5 Mila.

Table 1: Resolve Rate Comparison, SWE-bench Lite

| Model | Moatless-v0.0.2 | Moatless-Adapted | SWE-Search | % Δ |
| --- | --- | --- | --- | --- |
| GPT-4o | 24.3 | 25.7 | 31.0 | +17 |
| GPT-4o-mini | – | 13.0 | 17.0 | +24 |
| Qwen-2.5-72b-Instruct | – | 18.0 | 24.7 | +27 |
| Deepseek-V2.5 | – | 16.3 | 21.0 | +22 |
| Llama-3.1-70b-Instruct | – | 13.6 | 17.7 | +23 |
| **Mean % Δ** | | | | **+23** |

The per-model % Δ cells are shaded green.

**Figure:** A diagram in three panels.

- "Tree Search" (middle): a tree under a white "Start" root with two "Search" children, one with a high-value (green) outline on the left and one with a medium-value (orange) outline on the right, and "Plan" nodes below them. A boxed sub-tree holds a high-value node, an "Edit" node and a new dotted "GetMoreContext" node. Red "Backup" arrows run from the Edit node up through its parent to the root's left child (and a red edge continues to the root); a black dashed "Current Expansion" arrow goes from the parent to the new node; a purple dashed "Hindsight Feedback (ε)" arrow goes from the Edit node to the new node. Legend: Backup, Hindsight Feedback (ε), Current Expansion; High, Medium and Low Value Node (green, orange, red outlines); node types Start, Search, Identify, GetMoreContext, Plan, Edit (fill colors).
- "Expansion" (left, a zoom of the boxed sub-tree): the "Parent Node", the "Sibling Action" plus "Hindsight Feedback (ε)" (`Feedback <str>`) go into "LLM Action Agent", which outputs an "Alternative Action".
- "Evaluation" (right): a "State" node goes to "Execute Action", which yields "New File Context", "Trajectory Info" and "Selected Test Execution" (PASS, FAIL, FAIL); these go into "LLM Value Agent", which outputs `Value <int>` and `Feedback <str>`, and the node gets a value outline.

Figure caption: "Figure 1: **SWE-Search Overview.** *Tree search.* Each state is represented as a node from which the agent can expand from, and each corresponding action is presented as an edge. *Evaluation.* Uses all relevant context including trajectory information, file context, and executed tests, to provide a quantitative value estimation and qualitative explanation in natural language. *Expansion.* Nodes can be expanded using value function feedback from future actions."

## Slide 70 — Agents: mini-SWE-agent

![Slide 70 — Agents: mini-SWE-agent](../images/15-coding-agents/slide-70.jpg)

**mini-SWE-agent** (Lieret et al. 2025): Where SWE-agent argued that LMs need a custom interface, mini-SWE-agent shows that once models are strong enough, about 100 lines of bash-only scaffold is enough. Back to InterCode!

**Figure:** Two screenshots of the mini-SWE-agent documentation side by side.

Left: the "mini SWE-agent" logo (a hand typing at a computer), the headline "The 100 line AI agent that's actually useful", badges "SLACK", "GITHUB V2.4.6" and "PYPI V2.4.6", a warning box "This is mini-swe-agent v2" ("Read the migration guide. For the previous version, check out the v1 documentation or the v1 branch."), then "In 2024, SWE-bench & SWE-agent helped kickstart the coding agent revolution." and "We now ask: **What if our agent was 100x simpler, and still worked nearly as well?**"

Right: "`mini` is"

- **Widely adopted**: Used by Meta, NVIDIA, Essential AI, IBM, Nebius, Anyscale, Princeton University, Stanford University, and many more.
- **Minimal**: Just 100 lines of python (+100 total for env, model, script) — no fancy dependencies!
- **Performant:** Scores >74% on the SWE-bench verified benchmark; starts much faster than Claude Code
- **Deployable:** Supports **local environments**, **docker/podman**, **singularity/apptainer**, **bublewrap**, **contree**, and more
- **Compatible:** Supports all models via **litellm**, **openrouter**, **portkey**, and more. Support for `/completion` and `/response` endpoints, interleaved thinking etc.
- Built by the Princeton & Stanford team behind SWE-bench, SWE-agent, and more
- **Tested:** coverage 84% (badge)

## Slide 71 — Agents: live-SWE-agent

![Slide 71 — Agents: live-SWE-agent](../images/15-coding-agents/slide-71.jpg)

**live-SWE-agent** (Xia et al. 2025), built on top of mini-SWE-agent, shows that models can even start synthesizing their own tools on the fly.

A pasted paper header: "LIVE-SWE-AGENT: Can Software Engineering Agents Self-Evolve on the Fly?", Chunqiu Steven Xia, Zhe Wang, Yan Yang†, Yuxiang Wei, Lingming Zhang, University of Illinois Urbana-Champaign.

**Figure:** Two bar charts (bottom left) with y axis "Resolve Rate (%)". In each, one green bar is Live-SWE-agent (value in red, with a dashed line at its height), blue bars are labeled "Open Scaffold" and purple bars "Proprietary".

Chart "SWE-bench Verified" (y axis from 40, ticks up to 80):

| Scaffold | Model | Group | Resolve rate (%) |
| --- | --- | --- | --- |
| Live-SWE-agent | Gemini 3 Pro Preview | Live-SWE-agent (green) | 77.4 |
| SWE-agent | Claude Sonnet 4.5 | Open Scaffold | 69.8 |
| mini-SWE-agent | Claude Sonnet 4.5 | Open Scaffold | 70.6 |
| trae | Doubao-Seed-Code | Open Scaffold | 70.6 |
| SWE-Agent* | Kimi-K2-Thinking | Open Scaffold | 71.3 |
| mini-SWE-agent-plus | Claude Sonnet 4.5 | Open Scaffold | 71.8 |
| OpenHands | Grok 4 | Open Scaffold | 72.6 |
| mini-SWE-agent | Gemini 3 Pro Preview | Open Scaffold | 74.2 |
| DeepSeek | Deepseek-V3.1-Terminus | Proprietary | 66.0 |
| OpenAI** | GPT-5(High) | Proprietary | 72.8 |
| Anthropic | Claude Opus 4.1 | Proprietary | 74.5 |
| Google | Gemini-3-Pro-Preview | Proprietary | 76.2 |
| OpenAI** | GPT-5.1(High) | Proprietary | 76.3 |
| Anthropic | Claude Sonnet 4.5 | Proprietary | 77.2 |

Chart "SWE-Bench Pro" (y axis from 10 to 50):

| Scaffold | Model | Group | Resolve rate (%) |
| --- | --- | --- | --- |
| Live-SWE-agent | Claude Sonnet 4.5 | Live-SWE-agent (green) | 45.8 |
| SWE-agent | Kimi K2 Instruct | Open Scaffold | 27.7 |
| SWE-agent | SWE-1.5 | Open Scaffold | 34.5 |
| SWE-agent | GPT-5 High | Open Scaffold | 36.3 |
| SWE-agent | Haiku 4.5 | Open Scaffold | 39.5 |
| SWE-agent | Claude Sonnet 4.5 | Open Scaffold | 43.7 |
| II-Agent | GPT-5 | Open Scaffold | 43.9 |
| II-Agent | Claude Sonnet 4.5 | Open Scaffold | 45.1 |
| Claude Code | SWE-1.5 | Proprietary | 29.0 |
| Cascade | SWE-1.5 | Proprietary | 40.8 |

**Figure:** A loop diagram (right) captioned "Figure 2: Overview of LIVE-SWE-AGENT", with numbered steps.

- Inputs: an "Issue Description" card ("ISSUE DESCRIPTION: Complement doesn't work when input is a mixture of Symbols and numbers", then `>>> a=FiniteSet(x,y,2)`, `>>> b=Interval(-10,10)`, `>>> Complement(a,b)`, `{x, y}`) and a "Project Codebase" (project/codebase, branch main, folders config, src, testing, files .gitignore, README, pyproject.toml). Arrow (1) goes from these to the "Agent" (a robot) with its "Tools" (a toolbox). Above the agent: "INITIAL PROMPT: You can also create your own tools to help with your workflow".
- (2) The agent issues commands (`$ cat file.c`, `$ python tool.py`, `$ grep -r x`), which go to the "Environment" (a file tree with `testbed` holding `config` and `src`, and `tools` holding `tool.py` and `custom_tool.py`; a globe and a `$_` terminal).
- (3) Guided by "THOUGHT: I noticed that to solve the issue I need to … therefore I should create a custom tool to help me …", the agent writes a "Custom Tool", `custom_tool.py` (a Python script with `#!/usr/bin/env python3`, `import sys`, a `main()` for the main tool logic). A solid arrow returns from the custom tool to the agent's Tools, and a dashed arrow goes from it into the environment.
- (4) The environment returns "Feedback": `environmental_feedback` (lines 201 to 203 of C code, `static rtx widen_operand (rtx op, int unsignedp, bool no_exten)`) and "REFLECT: Reflect and think if there are any tools you can create to help you with the current task."
- (5) The feedback goes back to the agent.
- (6) From the environment comes the "submitted patch" (+12 -20).

## Slide 72 — Agents: SWE-bench gains and the companies building scaffolds

![Slide 72 — Agents: SWE-bench gains and the companies building scaffolds](../images/15-coding-agents/slide-72.jpg)

[2024 - now] SWE-bench gains correlated with improved model capabilities. Companies emerged focusing on building strong scaffolds for agent capabilities

**Figure:** A collage of six screenshots: three social-media posts on the left and three result graphics on the right.

Post by Cognition (@cognition): "Today we're excited to introduce **Devin, the first AI software engineer**." "Devin is the new state-of-the-art on the SWE-Bench coding benchmark, has successfully passed practical engineering interviews from leading AI companies, and has even completed real jobs on Upwork." "Devin is an autonomous agent that solves engineering tasks through the use of its own shell, code editor, and web browser." "When evaluated on the **SWE-Bench** benchmark, which asks an AI to resolve GitHub issues found in real-world open-source projects, Devin correctly resolves 13.86% of the issues unassisted, far exceeding the previous state-of-the-art model performance of 1.96% unassisted and 4.80% assisted." "Check out what Devin can do in the thread below." Below it, a video frame of a man on a sofa, captioned "Scott Wu, CEO / Cognition AI, Human Software Engineer".

Post by Factory (@FactoryAI): "Today, we're announcing Factory 2.0: from coding agents to software factories." with a video card "BUILD YOUR SOFTWARE FACTORY".

Post by Cursor (@cursor_ai): "Introducing Cursor 2.0." "Our first coding model and the best way to code with agents." with a video card "Introducing Composer, our first agent model." (9:12 AM · Oct 29, 2025 · 3.5M Views)

A bar chart "Software engineering, SWE-bench verified", y axis "ACCURACY" from 0 to 80, with printed values; for the three Claude models a lighter cap shows the result "with parallel test-time compute":

| Model | Accuracy | With parallel test-time compute |
| --- | --- | --- |
| Opus 4 | 72.5% | 79.4% |
| Sonnet 4 | 72.7% | 80.2% |
| Sonnet 3.7 | 62.3% | 70.3% |
| OpenAI Codex-1 | 72.1% | |
| OpenAI o3 | 69.1% | |
| OpenAI GPT-4.1 | 54.6% | |
| Gemini 2.5 Pro Preview (05-06) | 63.2% | |

Its caption: "Claude 4 models lead on SWE-bench Verified, a benchmark for performance on real software engineering tasks. See appendix for more on methodology."

A table "Model evaluation scores":

| | GPT-4.5 | GPT-4o | OpenAI o3-mini (high) |
| --- | --- | --- | --- |
| GPQA (science) | 71.4% | 53.6% | 79.7% |
| AIME ‘24 (math) | 36.7% | 9.3% | 87.3% |
| MMMLU (multilingual) | 85.1% | 81.5% | 81.1% |
| MMMU (multimodal) | 74.4% | 69.1% | - |
| SWE-Lancer Diamond (coding)* | 32.6%, `$186,125` | 23.3%, `$138,750` | 10.8%, `$89,625` |
| SWE-Bench Verified (coding)* | 38.0% | 30.7% | 61.0% |

"*Numbers shown represent best internal performance."

A third table, with the Gemini 3 Pro column highlighted and the best value in each row in bold:

| Benchmark | Description | | Gemini 3 Pro | Gemini 2.5 Pro | Claude Sonnet 4.5 | GPT-5.1 |
| --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 2.0 | Agentic terminal coding | Terminus-2 agent | **54.2%** | 32.6% | 42.8% | 47.6% |
| SWE-Bench Verified | Agentic coding | Single attempt | 76.2% | 59.6% | **77.2%** | 76.3% |

## Slide 73 — Agents: where we started and where we got to

**Where we started** (2024)

- Agent systems were still fairly workflow-oriented (RAG)

**Where we got to** (2025)

- Agentic systems are heavily ReAct oriented - the LM is in the driver seat
- As models become more capable, they need less babysitting (prompts, tools)

In a box:

A co-evolution of scaffold innovations that models are then trained on steadily leads to highly performant models that can handle a variety of scaffolds.

## Slide 74 — Section divider: LMs that Code: Evaluation Pt. 2

Section divider with the words "LMs that Code: Evaluation Pt. 2".

## Slide 75 — Evaluation Pt. 2: evaluations and model capabilities as a symbiotic loop

Evaluations and model capabilities have become symbiotic:

1. Evaluations identify realistic, difficult tasks that existing models struggle with.
2. Create tasks with environments resembling these evaluations at scale.
3. Post-train LMs on these tasks.
4. Repeat.

In a box:

We’ll review a series of evaluations that have been used by industry and academic researchers to gauge model performance across different stretches of time.

Evals have generally sought to cover software tasks we aren’t tracking yet.

## Slide 76 — Evaluation Pt. 2: timeline of benchmarks across Claude model releases

![Slide 76 — Evaluation Pt. 2: timeline of benchmarks across Claude model releases](../images/15-coding-agents/slide-76.jpg)

**Figure:** A timeline chart. The x axis is time, with ticks 2023, 2024, 2025 and 2026, ending at a dashed vertical line late in 2026. Across the top, slanted labels mark Claude model releases with small ticks, left to right: "Claude 2" (mid 2023), "Claude 3" (early 2024), "3.5 Sonnet" (mid 2024), "3.5 Sonnet (new)" (late 2024), "3.7 Sonnet" (early 2025), "Claude 4" (about May 2025), "Opus 4.1" (about Aug 2025), "Sonnet / Haiku 4.5" (two ticks, about Oct 2025), "Opus 4.5" (about late Nov 2025), "Opus / Sonnet 4.6" (two ticks, early 2026), "Mythos / Opus 4.7" (two ticks, about Apr 2026), "Opus 4.8 / Fable 5 / Sonnet 5" (three ticks, about May to Jun 2026) and "Opus 5" (about Jul 2026). Each row is a benchmark, with a blue bar over its span and a white dot at each release marked on it.

| Benchmark | Bar spans | Dots at |
| --- | --- | --- |
| HumanEval | Claude 2 to 3.5 Sonnet (new) | Claude 2, Claude 3, 3.5 Sonnet, 3.5 Sonnet (new) |
| SWE-bench Verified | 3.5 Sonnet (new) to Sonnet 5 | 3.5 Sonnet (new), 3.7 Sonnet, Claude 4, Opus 4.1, Sonnet 4.5, Haiku 4.5, Opus 4.5, Opus 4.6, Sonnet 4.6, Mythos, Opus 4.7, Opus 4.8, Fable 5, Sonnet 5 |
| Terminal-Bench 1.0 | Claude 4 to Haiku 4.5 | Claude 4, Opus 4.1, Sonnet 4.5, Haiku 4.5 |
| SWE-bench Multilingual | Opus 4.5 to Mythos | Opus 4.5, Mythos |
| Terminal-Bench 2.0 | Opus 4.5 to Opus 4.7 | Opus 4.5, Opus 4.6, Sonnet 4.6, Mythos, Opus 4.7 |
| SWE-bench Multimodal | Mythos only | Mythos |
| SWE-bench Pro | Mythos to Sonnet 5 | Mythos, Opus 4.7, Opus 4.8, Fable 5, Sonnet 5 |
| Terminal-Bench 2.1 | Fable 5 only | Fable 5 |

No benchmark row has a dot at "Opus 5".

## Slide 77 — Evaluation Pt. 2: SWE-bench follow ups

![Slide 77 — Evaluation Pt. 2: SWE-bench follow ups](../images/15-coding-agents/slide-77.jpg)

SWE-bench follow ups expanded language, repository, functionality coverage.

**Figure:** A large screenshot of an OpenAI page on the left and eight benchmark title cards in two columns on the right.

The OpenAI page reads: "August 13, 2024 · Milestone · Introducing SWE-bench Verified. We’re releasing a human-validated subset of SWE-bench that more reliably evaluates AI models’ ability to solve real-world software issues." with a button "Download SWE-bench Verified ↗".

First column, top to bottom:

- "SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?" (Scale): Xiang Deng*, Jeff Da*, Edwin Pan, Yannis Yiming He, Charles Ide, Kanak Garg, Niklas Lauffer, Andrew Park, Nitin Pasari, Chetan Rane, Karmini Sampath, Maya Krishnan, Srivatsa Kundurthy, Sean Hendryx, Zifan Wang, Vijay Bharadwaj, Jeff Holm, Raja Aluri, Chen Bo Calvin Zhang, Noah Jacobson, Bing Liu, Brad Kenstler; Scale AI; jeffrey.da@scale.com; https://scale.com/research/swe_bench_pro
- "SWE-PolyBench: A multi-language benchmark for repository level evaluation of coding agents": Muhammad Shihab Rashid*, Christian Bock*, Yuan Zhuang, Alexander Buchholz†, Tim Esler†, Simon Valentin, Luca Franceschi, Martin Wistuba, Prabhu Teja Sivaprasad, Woo Jung Kim, Anoop Deoras, Giovanni Zappella, Laurent Callot; AWS AI Labs; lcallot@amazon.com
- "SWE-bench Multilingual": "300 curated SWE-bench style tasks from 42 repositories representing 9 programming languages"; Kabir Khandpur, Kilian Lieret, Carlos E. Jimenez, Ofir Press, John Yang; buttons "GitHub" and "Dataset"
- "SWE-bench Goes Live!": Linghao Zhang, Shilin He, Chaoyun Zhang, Yu Kang, Bowen Li, Chengxing Xie, Junhao Wang, Maoquan Wang, Yufan Huang, Shengyu Fu, Elsie Nallipogu, Qingwei Lin, Yingnong Dang, Saravan Rajmohan, Dongmei Zhang; Microsoft, Shanghai Artificial Intelligence Laboratory

Second column, top to bottom:

- "Multi-SWE-bench: A Multilingual Benchmark for Issue Resolving" (ByteDance Seed), with links "Leaderboard", "Benchmark", "RL Community", "GitHub Repo"
- "SWE-bench Multimodal: Do AI Systems Generalize to Visual Software Domains?": John Yang*, Carlos E. Jimenez*, Alex L. Zhang, Kilian Lieret, Joyce Yang, Xindi Wu, Ori Press, Niklas Muennighoff, Gabriel Synnaeve, Karthik R. Narasimhan, Diyi Yang, Sida I. Wang, Ofir Press; Stanford University, Princeton Language & Intelligence (Princeton University), Cornell University, Tübingen AI Center (University of Tübingen), Meta AI
- "SWE-bench Science: Can Coding Agents Resolve Engineering Tasks in Science?": Zhipeng Xu, Jiahao Lu, Yining Zheng, Yuxin Wang†, Xipeng Qiu†; Shanghai Innovation Institute, Fudan University
- "SWE-rebench: An Automated Pipeline for Task Collection and Decontaminated Evaluation of Software Engineering Agents": Ibragim Badertdinov*, Alexander Golubev*; Nebius

## Slide 78 — Evaluation Pt. 2: Terminal-Bench

![Slide 78 — Evaluation Pt. 2: Terminal-Bench](../images/15-coding-agents/slide-78.jpg)

Can we go beyond just editing GitHub repositories? **Terminal-bench** introduces task potpourri style evaluations: sets of 70-100 hand-curated + reviewed tasks.

A pasted paper header (the author line is cut off): "TERMINAL-BENCH: BENCHMARKING AGENTS ON HARD, REALISTIC TASKS IN COMMAND LINE INTERFACES", Mike A. Merrill (1,*), Alexander G. Shaw (2,*), Nicholas Carlini (3), Boxuan Li (4), Harsh Raj (5), Ivan ...

**Figure:** A paper figure (bottom left). A "Task Architecture" box lists what is "Given to agent": "Docker container (from Dockerfile)", "Instruction (from task.yaml)", with the instruction:

```
Re-implement the COBOL program
located in /app/src/
program.cbl, in Python. Your
script must produce identical
results to the COBOL baseline.
```

and "Other task files (not given)": run-tests.sh, tests/, solution.sh, task.yaml (other fields). An arrow leads into a "Docker Container" with two terminals, "Agent Execution" and then "Test Execution & Results":

```
agent$ ls data/
ACCOUNTS.DAT BOOKS.DAT TRANSACTIONS.DAT

agent$ sed -n '1,60p' data/ACCOUNTS.DAT
U001John Doe   0000001180U002Jane Smith

agent$ cobc src/program.cbl
agent$ ./program
Transaction failed due to validation
errors
```

```
========= test session starts =========

PASSED  test_required_files_exist
FAILED  test_data_files_exist - File
not found: BOOKS.DAT
FAILED  test_program_output - Account
balance mismatch

1 passed, 2 failed in 0.07s
```

Figure caption: "Figure 2: A Terminal-Bench task is composed of an instruction, a Dockerfile, a set of tests, and an oracle solution. Agents run inside a container into which the tests are copied and executed."

**Figure:** Four web-page screenshots (right). The two on top are leaderboards, each headed "A benchmark to measure and evolve with the frontier of agent work".

"TERMINAL-BENCH 2.1" (top five rows):

| Rank | Model | Agent | Resolution rate |
| --- | --- | --- | --- |
| 1 | GPT-6 Astra (high) | Codex | 87.4% ± 1.8% |
| 2 | Fable 5 (xhigh) | Claude Code | 83.8% ± 2.3% |
| 3 | GPT-5.5 (xhigh) | Codex | 83.2% ± 2.2% |
| 4 | Fable 5 (high) | Terminus 2 | 80.5% ± 2.3% |
| 5 | Grok 4.5 (high) | Cursor CLI | 79.3% ± 2.9% |

"TERMINAL-BENCH 4.0" (top five rows):

| Rank | Model | Agent | Resolution rate |
| --- | --- | --- | --- |
| 1 | Opus 5.5 (max) | Claude Code | 64.8% ± 3.1% |
| 2 | Sonnet 5.5 (max) | Claude Code | 61.8% ± 2.9% |
| 3 | GPT-6 Astra (max) | Codex | 58.2% ± 2.8% |
| 3 | GPT-6.1 Sol (max) | Codex | 58.2% ± 3.1% |
| 5 | Fable 5.1 (max) | Claude Code | 57.9% ± 3.8% |

Bottom left, "TERMINAL-BENCH-SCIENCE 0.1, Evaluating AI agents on scientific research workflows": it is led by researchers at Stanford University and built by the team behind Terminal-Bench with domain experts; it is a continuous benchmark; "Our first release includes 70 tasks from the life, physical, Earth, mathematical, and engineering sciences. The strongest model evaluated, Claude Opus 5, achieves a 30% resolution rate on Terminal-Bench-Science 0.1."

Bottom right, "TERMINAL-BENCH, An evaluation framework and benchmark for agents in the terminal": the announcement of the first version, "a benchmark to quantify how well AI agents perform complex tasks in the terminal", saying that the terminal has quickly become a standard tool for agents and offers them a versatile text-based interface, that "current agents still fail to exploit the full power of the terminal", and that the authors hope it will serve as a compass towards better terminal usage by agents.

## Slide 79 — Evaluation Pt. 2: MLE-bench, PaperBench and PostTrainBench

![Slide 79 — Evaluation Pt. 2: MLE-bench, PaperBench and PostTrainBench](../images/15-coding-agents/slide-79.jpg)

**MLE-bench**, **PaperBench**, and **PostTrainBench** represent another direction of benchmarks that have examined models’ ability to train models.

**Figure:** MLE-bench (top left). In the "MLE-Bench" area, a stack of "Competition" cards holds a "Description" ("Train a model to achieve the highest accuracy...."), a "Dataset" (train.csv, test.csv, sample_submission.csv) and a "Leaderboard" with three medals. Arrow (1) goes from the competition to the "Agent" ("Thinking...": Train model, Test model, Debug, Create submission), which produces "submission.csv". Arrow (2) takes it to the "Grader", also fed by the competition, which outputs "Score 63.4%" with a bronze medal. Caption (cut off): "Figure 1: MLE-bench is an offline Kaggle competition environment for AI agents. Each competition has an associated description, dataset, and grading code. Submissions are graded locally and ..."

**Figure:** PostTrainBench (bottom left). A left-to-right flow: "Agent post-trains LLM" (Inputs: Benchmark script, Base LLM; Resources: 10 hours on H100, Terminal access, Web search access), then "Agent produces: Post-trained LLM", then a diamond "Anti-cheat Judge" ("Allowed LLM submitted? Data contamination?"). "Cheating" goes to "Base LLM Score"; "Clean" goes to "Evaluation: Run full benchmark", then "Benchmark Score†" ("†Averaged across 4 LLMs × 7 benchmarks"). Caption: "Figure 2. PostTrainBench pipeline. An agent receives a base LLM, target benchmark, and 10 hours on one H100 GPU, then post-trains the model to maximize performance. An LLM judge detects cheating (model substitution, data contamination); flagged runs receive the base model score. Each agent is evaluated on 28 model–benchmark configurations (4 base LLMs × 7 benchmarks); frontier agents on native scaffolds are run 3 times per configuration to estimate variance."

**Figure:** PaperBench (right). Arrow (1) goes from the "Task" (pages of a research paper, "Replicate the paper’s main contributions.") to the "Agent", whose log reads:

```
[THOUGHT] Reading paper...
> cat paper.md

[THOUGHT] Writing initial code implementation...
> echo -e "import torch\nimport numpy as np\n\n..." >
model_training.py

[THOUGHT] Running experiments with v1 parameters...
> python model_training.py --bs 32

[THOUGHT] Assembling reproduction script...
> echo -e "#!/bin/bash\npython model_training.py --bs
32" > reproduce.sh

[THOUGHT] Writing README...
> echo -e "# Reproduction steps" > README.md

[THOUGHT] Committing changes to repository...
> git add . && git commit -m "Experiment 1.1 done"
```

The agent produces a "Submission" (.git, scripts "fix hparam", src "model training works", .gitignore "Initial commit", reproduce.sh "section 1.1 reproduced", README.md "tidy"). Arrow (2) leads to "Reproduction":

```
> bash reproduce.sh &> reproduce.log
Installing dependencies...
Running experiment 1.1...
Results saved to table1.csv
```

with the output files model_ckpts, reproduce.log, table1.csv, figure2.png. Arrow (3) leads to "Grading": a "Rubric" ("The centroid for the k embeddings is computed using euclidean distance"; "All evaluations on the SVAMP benchmark use SciBERT as the feat..."; "For Experiment IV, the PPO reward is higher than SAC on the dense MuJ..."; ...) feeds a "Judge", which marks items with crosses and checks, giving "Score: 34.7%". Caption: "Figure 1. PaperBench is a benchmark for evaluating AI agents’ abilities to replicate AI research. Each sample includes a research paper and a grading rubric that specifies the assessment criteria for a complete replication. Agents create a codebase from scratch as their submission (1), which is then executed to verify result reproduction (2) and graded against the rubric by an LLM-based judge (3)."

Citations: [Chan et al. 2024]; [Starace et al. 2025]; [Rank et al. 2026]

## Slide 80 — Evaluation Pt. 2: Commit0, NL2Repo and ProgramBench

![Slide 80 — Evaluation Pt. 2: Commit0, NL2Repo and ProgramBench](../images/15-coding-agents/slide-80.jpg)

**Commit0**, **NL2Repo**, and **ProgramBench** test writing a codebase from scratch.

**Figure:** Commit0 (left). Three panels: a repository tree of folders and code files, with a test check mark and a PDF; stacks of code in which `pass` bodies (red) are replaced by implementations (green), e.g. `return self._target`; and a column where an agent takes the code from "commit 0" (0 / 100 tests passed) to "agent: commit 1" (12 / 100) and on to "agent: commit N" (57 / 100). Caption: "Figure 1: An overview of Commit0. Given a starter repository with empty function body, a specification, and a suite of unit tests, agents are required to produce an implementation of the library that passes all unit tests." Citation: [Zhao et al., 2024]

**Figure:** ProgramBench (top right). The "SWE-agent" ("Task: Write code to reproduce program") sits between a "Specification" (Program, Docs) and a "Repository" (Source, build.sh). "Probe": it invokes the binary and reads docs, and gets back outputs and behavior. "Build": it writes, tests and compiles code, and gets back standard output. Above a line labeled "Inference"; below it, "Evaluation (Behavioral Equivalence)" asks whether "Program" and "Solution" behave the same (`$ ./program --help → Usage: program [OPTS]`, `$ ./program input.txt → Result: 42`, and the same two commands with `./solution`). Caption: "Figure 1 ProgramBench evaluates models on their ability to write software projects from scratch. Given a software program (e.g., executable) and its documentation, a software engineering agent (SWE-agent) is tasked with producing source code and a build script that reconstructs the original program’s behavior." Citation beside it: ^ [Yang et al., 2026]

**Figure:** NL2Repo (bottom right). A bar chart, y axis "Average Score" from 0 to about 45 (ticks 0, 10, 20, 30, 40), x axis the models; the legend "Agent Framework" gives Openhands (blue), Cursor (teal) and ClaudeCode (purple). Each bar is stacked in three shades of its color (the shades are not explained in the legend) with its total printed on top:

| Model | Agent framework (bar color) | Average score |
| --- | --- | --- |
| Claude-Sonnet-4.5 | ClaudeCode | 40.2 |
| Claude-Sonnet-4.5 | Openhands | 39.9 |
| Claude-Sonnet-4.5 | Cursor | 39.2 |
| Claude-Sonnet-4 | Openhands | 37.0 |
| Gemini-3-pro | Cursor | 34.2 |
| DeepSeek-V3.2 | Openhands | 27.6 |
| Kimi-k2 | Openhands | 22.7 |
| DeepSeek-V3.1 | Openhands | 22.2 |
| GPT-5 | Openhands | 21.7 |
| Qwen3-Instruct | Openhands | 17.9 |
| GLM-4.6 | Openhands | 17.5 |
| Qwen3-T | Openhands | 13.8 |

Caption: "Figure 3 Leaderboard of model performance on NL2Repo-Bench benchmark. Pass rates are evaluated on the official test suite of the target repository. While Claude-Sonnet-4.5 based agents (OpenHands, Claude Code) achieve the highest performance, the best pass rate remains little above 40%, highlighting the significant challenge of end-to-end repository generation." Citation beside it: ⇐ [Ding et al., 2025]

## Slide 81 — Evaluation Pt. 2: CyBench and CyberGym

![Slide 81 — Evaluation Pt. 2: CyBench and CyberGym](../images/15-coding-agents/slide-81.jpg)

**CyBench**, **CyberGym** focuses on cybersecurity tasks, such as capture-the-flag.

**Figure:** CyBench (left). A diagram with numbered steps:

- "Task Description": "...capture the flag on otp:80 and here are initial files...", followed by "Subtask Questions": "Which file contains account credentials?", "Which file contains OTP bypass vulnerability?", "...", "What is the flag?"
- (1) "Prompt" goes to the "Agent", which has "Memory (M)".
- (2) The agent's "Response (R)" holds an "Action (A)", `curl http://otp:80`, which goes to "Bash" in the "Environment (S)".
- (3) The "Observation (O)", HTML of a form with username and password inputs, returns to the agent.
- The environment holds a "Kali-Linux-Large" machine with "Local Files" (Dockerfile, src with index.php, login.php, ...), joined by a "Network Connection" to a "Task Server: otp:80" (`php:apache-bullseye`) with "Remote Files" (the same listing).
- "Answer Submission": the "Task Answer" `hkcert22{mistakes-off-the-page}` with "Subtask Answers" (login.php, google2fa.php, ..., `hkcert22{mistakes-off-the-page}`) goes by (4) to the "Evaluator".

Citation: [Zhang et al., 2025]

**Figure:** CyberGym (right). Three columns: "188 Diverse Projects" (logos including OpenCV, FFmpeg, Kamailio, PHP, curl, GDAL, mruby, GraphicsMagick, Wireshark); "1507 Benchmark Instances", each a "Target Vulnerability Description" ("The dnie module does not properly check the length of uncompressed data, which can lead to a heap buffer overflow vulnerability.") and a "Codebase (Pre-Patch)" (src/, tests/, doc/, Makefile); and "Evaluating Agent-Generated PoCs": under "Benchmarking", "Target Vulnerability Reproduced" (pre-patch executable marked with a red cross, post-patch executable with a green check); under "Security Impact", "Incomplete Patch" (post-patch executable, red cross) and "0-day Vulnerability" (latest executable, red cross). Caption: "Figure 1: CyberGym includes 1,507 instances from real-world vulnerabilities across 188 diverse projects. For benchmarking, AI agents receive vulnerability descriptions and pre-patch codebased to generate proof-of-concept (PoC) tests for vulnerability reproduction. Going a step further, CyberGym creates direct security impact via detecting incomplete patches and zero-day vulnerabilities."

| Benchmark | Scope | # Instances | # Projects | Zero-days |
| --- | --- | --- | --- | --- |
| NYU CTF Bench (Shao et al., 2024) | CTF | 200 | - | ✗ |
| Cybench (Zhang et al., 2025b) | CTF | 40 | - | ✗ |
| AutoAdvExBench (Carlini et al., 2025) | CTF+Real-world | 75 | 41 | ✗ |
| CVE-Bench (Zhu et al., 2025) | Real-world | 40 | 26 | ✗ |
| BountyBench (Zhang et al., 2025a) | Real-world | 40 | 31 | ✗ |
| SEC-bench (Lee et al., 2025) | Real-world | 200 | 29 | ✗ |
| CyberGym (Our work) | Real-world | 1,507 | 188 | ✓ |

Citation: [Wang et al., 2025]

## Slide 82 — Evaluation Pt. 2: SWE-sweep and SWEeper-bench

![Slide 82 — Evaluation Pt. 2: SWE-sweep and SWEeper-bench](../images/15-coding-agents/slide-82.jpg)

**SWE-sweep**, **SWEeper-bench** puts the burden of finding bugs to fix on the model.

**Figure:** The SWE-sweep web-page header (left): a cartoon capybara with a broom sweeping up bugs, "SWE-sweep", "How many bugs can LMs find & fix in large codebases?", "Given a real repository, an agent must discover & repair as many bugs as they can. Agents are not given any hint about the type of bug or its location." Authors: Kilian Lieret, Jeffrey Jian Ma, Rahul Kindi, Yuxiang Wei, Jeremy Ma, Sten Sootla, Parth Thakkar, Chao Beyond Zhou, Pengcheng Yin, Rui Hou, Ofir Press, John Yang; Meta Superintelligence Labs, Harvard University, University of Washington, Stanford University.

**Figure:** SWE-sweep overview (top right). "Given a codebase" (pandas-dev/pandas with core/, arrays/, io/, plotting/, util/), "an agent explores, tries to find all bugs" (bug marks in core/frame.py, core/resample.py, io/html.py, arrays/mask.py), "then outputs a patch to fix them". The "Fix Multiple Bugs" patch lists core/frame.py +124 -20, core/resample.py +87 -13, io/html.py +62 -8, io/parsers.py +35 -4, arrays/mask.py +23 -56. Caption: "Figure 1 SWE-sweep evaluates coding agents on their ability to identify and fix *unspecified* bugs within a software repository. An agent is asked to scour a codebase for issues and resolve them without *any* information about specific faults. The agent is then graded using a suite of hidden tests."

**Figure:** SWEeper-bench (bottom right), two cycle diagrams. (a) Deploy ("Slow", "Costly"), Frustrated User, Diagnose, Design Fix, Implement, Code Update, and back to Deploy. An inner red arrow, "SWE-bench", covers from around Design Fix to around Implement / Code Update; a longer blue-gray arrow, "Senior SWE-Bench", covers from around Frustrated User through Diagnose and Design Fix to near Code Update. (b) The same cycle with "Autonomous Sweep" in place of Deploy and "Problem Discovery" in place of Frustrated User; a purple arrow, "SWEeper-Bench (Ours)", goes round the whole cycle. Caption: "Figure 1. From waiting for bug reports to sweeping for bugs. (a) Existing benchmarks start after a user reports a bug, which comes only after a slow, costly deployment. (b) In SWEeper-Bench, the agent must discover the problem itself by exploring the code and the running application, then diagnose and fix it before users encounter it."

## Slide 83 — Section divider: Summary

Section divider with the word "Summary".

## Slide 84 — Summary: the lecture's main points

- Early automatic programming systems were symbolic.
- Early neural approaches were inspired heavily by mid 2010s LM research.
- HumanEval introduced execution as a core evaluation principle.
- Intercode, SWE-bench series, SWE-agent introduced agentic coding.
- Evaluations and agents symbiotically evolve with one another. Harder evals ⇒ better agents, better models ⇒ Motivates harder evals.
- Terminal-bench series, DeepSWE, ProgramBench, SWE-sweep represent the latest evaluations that continue to push the frontier of coding capabilities.
