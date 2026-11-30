# Three Ways to Program a Computer

Code, training, and plain English, shown with pictures.

![Cover](images/cover.png)

*Part 2 · [All parts](../README.md)*

---

## The big idea

Today there are three ways to tell a computer what to do. You can write code, train a model with examples, or give instructions in plain English. With the newest way, you program by filling the context window. AI researcher Andrej Karpathy gave these the names Software 1.0, 2.0 and 3.0.

---

## You can now program in English

![English became a programming language](images/english-is-code.png)

If you can tell a computer what to do in English, then your prompt is your code. It needs the same care as code.

![One task, three ways](images/one-task.png)

We'll do one small job three ways: is this email spam or not?

---

## Software 1.0: code

![Software 1.0](images/software-1.png)

A person types every rule. You can read them all, and when one is wrong, you can find it and fix it.

![Rules miss things](images/rules-miss-things.png)

But rules don't understand meaning. They flag a friend's lunch invite and miss spam with odd spelling.

---

## Software 2.0: learning from examples

![Software 2.0](images/software-2.png)

You give the computer thousands of sorted examples, and training turns them into millions of numbers. Nobody can read the numbers, but they catch things the rules missed.

---

## Software 3.0: plain English

![Software 3.0](images/software-3.png)

You use a model someone else already trained, and tell it what to do in plain English. No examples to collect, and no training.

![Changing it is just editing text](images/change-it-in-words.png)

Want a different format, a different job, or another language? Change the words, and it works right away.

---

## What really changed

![What you write](images/what-you-write.png)

The big change isn't a smarter computer. It's what a person has to write: first code, then examples, now context.

![Adding a new category](images/add-a-category.png)

Adding a "promotions" category shows the difference. 1.0 takes minutes, 2.0 takes hours or days, and 3.0 works right away.

![Where the behavior lives](images/where-knowledge-lives.png)

In 3.0 the model itself never changes. You only change the text you give it.

![The program became an input](images/program-became-input.png)

Each request carries its own instructions. The program is now just data you send.

---

## The catch: English is fuzzy

![English is fuzzy](images/fuzzy-english.png)

Code means one exact thing. English can be read in different ways, and the same prompt can give different answers.

![Loud bugs and silent bugs](images/loud-vs-silent.png)

When code breaks, you see an error. When a prompt goes wrong, you often just get wrong answers with no warning.

![A perfect demo can hide failures](images/demo-vs-reality.png)

Ten test emails can look perfect. Out of 100 real ones, 8 might come back in the wrong format.

![A tiny difference breaks things](images/trailing-period.png)

Even "Spam." with a period can trick code that's looking for exactly "spam".

![Test many inputs](images/test-many-inputs.png)

So reading a prompt isn't enough. Try it on many examples and count how often it gets them right.

---

## The window is where your program runs

![The window is where the program runs](images/window-is-where-it-runs.png)

If your prompt is your code, the window is the space it runs in. Instructions, examples, tools, facts, and memory all fight for that small space.

![The context decides the result](images/right-vs-wrong-context.png)

With good context, an AI can do helpful things nobody planned for. With bad context, even the best AI will sound sure while answering the wrong question.

---

## All three work together

![The three kinds stack together](images/layers-stack.png)

3.0 doesn't replace the others. Real AI apps use plain code for the exact parts, a trained model to make sense of things, and context to guide it.

![Pick the right kind for each job](images/pick-the-layer.png)

Use plain code for exact steps, like tax math. Use trained models for messy data. Use context for instructions that change.

![Prompt writing is the shallow end](images/shallow-end.png)

A good prompt is only the shallow end. The deep end is building everything in the window, and that's what the rest of this series covers.

---

## Summary

- 1.0 is code you write, 2.0 is a model trained on examples, and 3.0 is plain English instructions.
- In 3.0 the model stays the same. You change what it does by changing the context.
- English is fuzzy, so test prompts on lots of examples.
- Real apps use all three kinds together.
- In 3.0, the window is where your program runs.

---

**Previous:** [Part 1: Beyond the Prompt](../01-beyond-the-prompt/README.md) · **Next:** [Part 3: Inside the Context Window](../03-inside-the-window/README.md) · [All parts](../README.md)
