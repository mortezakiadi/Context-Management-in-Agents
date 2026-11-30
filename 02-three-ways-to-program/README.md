# Three Ways to Program a Computer

Software 1.0, 2.0, and 3.0, explained with pictures.

![Cover](images/cover.png)

*Part 2 · [All parts](../README.md)*

---

## The big idea

There are now three ways to tell a computer what to do. You can write code, train a model on examples, or write instructions in plain English. In the newest way, the context window is where the programming happens. The AI researcher Andrej Karpathy called these Software 1.0, 2.0, and 3.0.

---

## English is now a programming language

![English became a programming language](images/english-is-code.png)

If English works as a programming language, then a prompt is a program. Programs need real engineering.

![One task, three ways](images/one-task.png)

We'll solve one small task three different ways: is this email spam or not?

---

## Software 1.0: code

![Software 1.0](images/software-1.png)

A person writes every rule by hand. You can read each line, and you can fix the exact line that's wrong.

![Rules miss things](images/rules-miss-things.png)

But simple rules don't understand meaning. They catch a friend's lunch invite and miss spam with odd spelling.

---

## Software 2.0: weights

![Software 2.0](images/software-2.png)

You give the computer thousands of labelled examples, and training turns them into millions of numbers. Nobody can read those numbers, but they catch patterns the rules missed.

---

## Software 3.0: a prompt

![Software 3.0](images/software-3.png)

You take a model that's already trained and tell it what to do in plain English. There's no dataset and no training.

![Changing it is just editing text](images/change-it-in-words.png)

Want JSON, a different task, or another language? Change the words, and it works on the very next call.

---

## What really changed

![What you write](images/what-you-write.png)

The computer didn't just get smarter. What changed is the thing a person writes: code, then data, then context.

![Adding a new category](images/add-a-category.png)

Adding a "promotions" category shows the difference. 1.0 takes minutes, 2.0 takes hours or days, and 3.0 works on the next call.

![Where the behavior lives](images/where-knowledge-lives.png)

In 3.0 the model itself never changes. You change it by changing what it reads.

![The program became an input](images/program-became-input.png)

Each request brings its own instructions. The program has become data you send.

---

## The catch: English is fuzzy

![English is fuzzy](images/fuzzy-english.png)

Code means exactly one thing. English can be read in different ways, and the same prompt can give different answers.

![Loud bugs and silent bugs](images/loud-vs-silent.png)

When code breaks, you get an error. When a prompt goes wrong, it often just gives quietly wrong answers.

![A perfect demo can hide failures](images/demo-vs-reality.png)

Ten test emails can look perfect. Across 100 real ones, 8 might come back in the wrong format.

![A tiny difference breaks things](images/trailing-period.png)

Something as small as "Spam." with a period can slip past code that expects exactly "spam".

![Test many inputs](images/test-many-inputs.png)

So don't check a prompt by reading it. Run it on many examples and count how often it's right.

---

## The window is where the program runs

![The window is where the program runs](images/window-is-where-it-runs.png)

If the prompt is the program, the context window is where it runs. Instructions, examples, tools, facts, and memory all compete for the same limited space.

![The context decides the result](images/right-vs-wrong-context.png)

With the right context, a model can do things its makers never planned for. With the wrong context, even the smartest model confidently answers the wrong question.

---

## All three work together

![The three kinds stack together](images/layers-stack.png)

3.0 doesn't replace the others. Real AI apps use plain code for the plumbing, a trained model for understanding, and context for steering.

![Pick the right kind for each job](images/pick-the-layer.png)

Use plain code for exact logic, like tax math. Use trained models for messy data. Use context for flexible instructions.

![Prompt writing is the shallow end](images/shallow-end.png)

Writing a good prompt is just the shallow end. The deep end is building the whole context, and that's what the rest of this series is about.

---

## Summary

- 1.0 is code you write, 2.0 is weights learned from data, and 3.0 is instructions in plain English.
- In 3.0 the model stays the same. You change its behavior by changing the context.
- English is fuzzy, so test prompts on many examples instead of just reading them.
- Real apps use all three kinds together.
- The context window is where 3.0 programs run.

---

**Previous:** [Part 1: Beyond the Prompt](../01-beyond-the-prompt/README.md) · [All parts](../README.md)
