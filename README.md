# Repairing a Buggy Program with an Evolutionary Algorithm (and Proving the Repair Correct)

**DCS 340 Evolutionary Computing · Project III (Choose Your Own Adventure) · Liz Tsalaja**

In this project, we use a **genetic algorithm (GA)** to automatically fix a bug in a small Python program. Then we ask a question that turned out to be much more interesting than we expected. **If the repaired program passes all of its tests, is it actually correct?** To answer it, we use **Z3**, an SMT solver that I used in my summer research, which can *prove* whether a program is correct for every possible input. In the end, we combine the two. The GA searches for a program that passes the tests, and Z3 checks it and finds an input where it goes wrong, which becomes a new test, until the repair is proven correct.

---

## What's in this repo

| File | What it is |
|---|---|
| [`Program_Repair_GA.ipynb`](Program_Repair_GA.ipynb) | **The project notebook.** Everything happens here step by step, from the buggy program and the GA to the experiments, the Z3 verification and the counterexample loop. It is a very conversational notebook (something like a Substack post) |
| [`slides/`](slides/) | The slides from the show-and-tell on Dec 3. |
| [`figures/`](figures/) | The plots used in this README, exported from the notebook. |
| [`requirements.txt`](requirements.txt) | The Python packages the notebook needs (`z3-solver`, `numpy`, `matplotlib`). |

To run the same experiments, open the notebook in your editor of choice and click *Runtime → Run all*. The first code cell installs Z3, and the whole notebook runs in well under a minute.

> [!NOTE]
> The notebook uses fixed random seeds, but Z3 can return a different counterexample when there are several possible ones. Because of that, a fresh run of the counterexample loop (section 9) might need a different number of rounds than the numbers below.
---

## Why this project

More and more code is written by AI tools, and that code can contain subtle bugs. The idea for this project comes from the UCL PhD project *Specification- and Verification-First Human-in-the-Loop Software Factories with Agentic AI* (Petke & Sarro), which I found while looking for grad schools in the UK. It combines three areas that we explore here.
- **Genetic Improvement and Automated Program Repair** use evolutionary algorithms to change a program until it behaves correctly.
- **Testing** is the usual way to tell whether a program "behaves correctly."
- **Formal verification** *proves* that a program is correct for **all** inputs, not just the tested ones.

This project also connects to my summer research. As part of IPAM's research program, I worked on a team of four with the industry sponsor IncQuery on **formal verification of survey logic**. Companies design surveys to study consumer behavior, and as surveys grow, the number of possible answer paths grows exponentially. That makes questions like *can this question ever be reached?*, *does the survey always end?* or *can a quota actually be filled?* very hard to check by hand. We built a pipeline that translates surveys written in IncQuery's domain-specific language (DSL) into SMT constraints and uses a solver to answer these questions. To do that, the DSL operations are parsed into **abstract syntax trees (ASTs)**, and the trees are traversed to build the constraints. The final architecture handles all 42 DSL operations, and on a real survey with 25 distinct operations it verified a termination query and a quota query within 45 seconds.

That experience shaped this project in a few ways.
- **The core idea is the same.** In both projects, a "program" (a survey there, a Python function here) is translated into logical constraints, and the SMT solver is asked whether a problem can happen. If the answer is *sat*, we get a concrete example of the problem, and if it is *unsat*, we know the problem can never happen.
- **What's new for me is the search.** In my summer research, the solver only *checked* surveys. In this project, the solver works together with an evolutionary algorithm that *searches* for a fix, and the solver's counterexamples guide that search.
- **The natural next step is ASTs.** Parsing code into ASTs and building constraints from them is exactly how this project could be generalized beyond one hand-written example (more on this in *Next steps*).

So this project is a small version of the PhD project's idea, with a program small enough that we can see every step. The main question I wanted to explore and get hands-on experience with is: **how can we combine genetic algorithms and formal verification to repair a buggy program?**

---

## The problem

A cinema charges ticket prices by age. Specifically, **children under 12 pay $5, seniors 65 and over pay $7, and everyone else pays $10.** The correct program plays the role of the **specification**. Now let's imagine we asked a generative AI tool to write this program, and it hallucinated the senior rule as `age > 75` instead of `age >= 65`. Because of that, people aged 65 to 75 get overcharged.

```python
def ticket_price_buggy(age):
    if age < 12:
        return 5
    elif age > 75:    # BUG, should be age >= 65
        return 7
    else:
        return 10
```

## The genetic algorithm

To keep things simple, the structure of the program stays fixed, and evolution can only change four parts, the two comparison operators and the two threshold numbers.

```
if   age  <op1>  <c1> : return 5
elif age  <op2>  <c2> : return 7
else                  : return 10
```

Each part becomes one gene, so a chromosome is a list of 4 integers. Our buggy program, for example, is `[0, 12, 2, 75]`, where `0` stands for `<` and `2` for `>`. This gives 367,236 possible programs, and the notebook explains the representation in more detail.

| EC component | What we used |
|---|---|
| **Representation** | a candidate repair is a list of 4 integers (the "chromosome"), with two operator genes and two threshold genes |
| **Fitness** | how many test cases the repaired program passes |
| **Initialization** | random programs, with the buggy program placed in the starting population |
| **Parent selection** | tournament selection, where we pick two random programs and the fitter one becomes a parent |
| **Crossover** | combining two parents by cutting both at the same random point and swapping the ends, so each child gets part of its program from each parent |
| **Mutation** | changing each gene with a small probability, where an operator is replaced by a random one and a number is moved up or down by a small random amount |
| **Survivor selection** | each new generation is made of the best program from the previous generation (elitism) plus new children |
| **Termination** | we stop as soon as a program passes every test, or after 100 generations |

![Fitness over generations](figures/1_fitness_over_generations.png)

*On the left, the buggy program is in the population and there are only 5 basic tests, so the GA finishes almost immediately. On the right, the GA starts from random programs and has to pass the harder boundary tests, so we can see the best fitness climb step by step until it reaches all 9 tests.*

---

## Finding 1. Passing the tests is not the same as being correct

We compared two test suites.
- The **basic tests** use 5 "typical" ages (5, 30, 45, 70, 80). They catch the bug, but they never test the ages where the price changes.
- The **boundary tests** are the basic tests plus the ages right at each edge (11, 12, 64, 65).

With the basic tests, the GA found a program that passes all 5 tests in **every one of 30 runs**, but **none** of them was actually correct. For example, it found this program.

```python
if age < 26: return 5
elif age > 46: return 7
else: return 10
```

It passes all 5 tests, but it charges the wrong price for **32 different ages**, so for example a 20-year-old pays the child price. With the boundary tests, on the other hand, every run was correct.

![Passing vs correct](figures/2_passing_vs_correct.png)

What this shows is that the GA optimizes exactly what we measure (passing these 5 tests), and not what we actually want (a correct program). In program-repair research, these repairs are called **plausible but incorrect patches**.

We also wondered whether this only happens because the GA starts next to the bug, so we ran everything again from a **completely random** population. Interestingly, the result was the same, with 0/30 correct using the basic tests and 30/30 using the boundary tests. **So the problem is not where the GA starts, it is the tests.**

![Buggy start vs random start](figures/3_buggy_start_vs_random_start.png)

## Finding 2. The GA beats random search

To make the comparison fair, every method could check at most 5,000 programs per run, and all of them used the boundary tests.

| Method | Runs that found a correct program | Average work when successful |
|---|---|---|
| Random search | 1 / 30 | 1,074 evaluations (only one lucky run) |
| GA, random start | 30 / 30 | 1,148 evaluations (about 23 generations) |
| GA, starting with the buggy program | 30 / 30 | 792 evaluations (about 16 generations) |

What's interesting about this is that starting with the buggy program made the GA about 30% faster, because it starts close to the answer.

---

## Finding 3. Z3 can prove the repair is correct, and write the missing tests

The boundary tests only worked because **we already knew** where the price changes. In a bigger program, we can not know every case that matters. So we used **Z3** to reason about **all** ages at once. We turn the evolved program and the specification into logic formulas and ask Z3 *"Is there any age ≥ 0 where they give different prices?"*
- If Z3 returns **sat**, it found such an age, which is a **counterexample**. For the repair above, Z3 found age 64, where the program says $7 but the specification says $10.
- If Z3 retunrns **unsat**, no such age exists, which is a **proof** that the program is correct for every age and not just the tested ones.

Then we put Z3 **inside** the evolution, in a loop. To do that, we used the following steps: 
1. **Evolve.** Run the GA until a program passes all the current tests.
2. **Verify.** Ask Z3 whether that program is correct.
3. **Learn from the mistake.** If Z3 finds a counterexample, add it as a new test and go back to step 1. If not, stop, because the program is proven correct.

A counterexample is really just a test case we forgot to write! Starting from only the 5 weak basic tests, **all 30 runs ended with a proven-correct program**, after 3 to 9 rounds (6.5 on average). Along the way, Z3 found the boundary ages around 12 and 64/65 by itself, which are the same ones we had to think of by hand.

![Counterexample loop](figures/4_counterexample_loop_rounds.png)

> [!IMPORTANT]
> A proof is only as trustworthy as the translation into logic, which is sometimes called the **faithfulness problem**. Z3 only proves that the program matches *our* specification formula, so if we had written the specification wrong, it would "prove" wrong programs correct. In the notebook, we also check that the Z3 formula and the Python program really describe the same program.

---

## Limitations of this project
- Z3 proves that the program matches the specification we wrote. If the specification is wrong, so is the proof.
- Ages are whole numbers. With decimal ages, `age > 64` and `age >= 65` would not mean the same thing.
- The program is tiny (4 genes and no loops), so brute force would also work here. Real programs have far too many possible changes, and turning real code into formulas is much harder.
- The representation is a template we wrote by hand for this one program, and evolution can never change the structure of the code.

## Next steps
The next step we would want to implement is making the representation **general** using **abstract syntax trees (ASTs)**. Python's `ast` module can turn any function into a tree that describes its structure. So instead of designing the chromosome by hand, the GA could walk through the tree of *any* small buggy function and turn every comparison, `and`/`or` and number in a condition into a gene. The same tree could also be translated into a Z3 formula automatically. This is the same approach my summer research pipeline used for survey operations, just applied to Python code, and it would let us test whether our findings hold for other programs and bugs too.

## Reflection
I knew that a fitness function could only measure what we asked it to measure, but I was still surprised by how easily the GA found programs with perfect fitness that were not actually correct. It made me think differently about what it means to design a good fitness function. If I use an EA for another problem, I want to spend more time asking whether a high score really represents what I care about, rather than immediately focusing on how to make the algorithm find that score faster.

I was also surprised by how poorly random search performed, even with so many attempts. The comparison reminded me of what selection adds to an EA. Specifically, it adds the idea that instead of starting over with every new guess, the algorithm can build on candidates that are already doing something right, which is something that I find fascinations about evolutionary computing as a whole.

My favorite part, though, of working on this project was putting the GA and Z3 together. The GA could propose repairs, while Z3 could check them against the specification and show us exactly where they failed. What I found fascinating was that a counterexample did not have to be the end of the process. Specifically, it was great to see that we could use it to make the next search better. From my summer research, I was already familiar with expressing program behavior as constraints and interpreting solver results, but it was news to me that formal verification is used with evolutionary computing together. I am so glad I got to explore how we can use verification to guide an evolutionary search, rather than only to check something after it's done. It made me even more interested in the intersection of evolutionary computing and formal methods, and in how these ideas might work together on more complicated programs.

---

## References
**Course material**
- DCS 340 *8 Queens* GA notebook and *Introduction to Evolutionary Algorithms* (parabola) notebook.
- DCS 340 Module 2 slides, *Genetic Algorithms* (Eiben & Smith components).

**Motivation**
- UCL PhD project *Specification- and Verification-First Human-in-the-Loop Software Factories with Agentic AI* (J. Petke & F. Sarro).

**Tools**
- [Z3 Python API (`z3-solver`)](https://pypi.org/project/z3-solver/), Python `random` and `operator`, NumPy, Matplotlib.
