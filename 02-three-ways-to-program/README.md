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

The picture is a chain of three steps. You can tell a computer what to do in English. So your prompt is your code. So it needs the same care as code. Most people stop at the first step and treat a prompt as a quick note. If you accept the whole chain, a prompt deserves planning, testing, and fixing like any program. This series calls that care context engineering.

![One task, three ways](images/one-task.png)

We'll do one small job three ways: is this email spam or not?

The email comes from "prize-center@win.biz" and says "You WON a FREE phone!!! Click here to claim now". The computer has to answer one of two things: spam or not spam. The job is small on purpose. When the same job is done three ways, you can see exactly what changes from one way to the next.

---

## Software 1.0: code

![Software 1.0](images/software-1.png)

A person types every rule. You can read them all, and when one is wrong, you can find it and fix it.

The code keeps a short list of bad words: "free", "winner", "click here", and "$$$". It counts how many of them show up in the email. If two or more appear, the email is spam. Every rule is right there on the screen. When the filter makes a mistake, you can point to the line that caused it and change it. Most software today still works like this. The program is the code a person typed.

![Rules miss things](images/rules-miss-things.png)

But rules don't understand meaning. They flag a friend's lunch invite and miss spam with odd spelling.

On the left, a friend writes "Hey, free for lunch? Click here for the menu." It hits two of the rule words, "free" and "click here", so it gets marked as spam. On the right, real spam writes "Y0u w0n a fr33 ph0ne" with numbers in place of letters. It matches none of the words and slips through. You could keep adding rules, but people write in endless ways. Rules match letters, not meaning.

---

## Software 2.0: learning from examples

![Software 2.0](images/software-2.png)

You give the computer thousands of sorted examples, and training turns them into millions of numbers. Nobody can read the numbers, but they catch things the rules missed.

Here you don't write any rules. You collect 10,000 emails that people have already labelled as spam or not spam. Training takes hours, and it produces the grid of numbers in the picture, only far larger. Those numbers are the program now. You can't point to a line and say "this is the bad rule". But the model learns patterns from the examples, like strange spellings, that the word list never caught. To change what it does, you change the examples and train again.

---

## Software 3.0: plain English

![Software 3.0](images/software-3.png)

You use a model someone else already trained, and tell it what to do in plain English. No examples to collect, and no training.

The prompt says: "You are an email filter. Reply with one word: 'spam' or 'not spam'." Then it adds the email. The trained model stays the same. Someone else built it once, and it is itself a huge 2.0 model. You program it at the moment you use it, just by describing the job. There is no data to gather and nothing to build.

![Changing it is just editing text](images/change-it-in-words.png)

Want a different format, a different job, or another language? Change the words, and it works right away.

The same model gets three different endings:

- "...answer in JSON" gives back a short data label, like a spam label in JSON.
- "...sort by urgency" gives back "Urgency: low".
- "...answer in Spanish" gives back "es spam".

Each change takes a few seconds and works on the very next call. In 1.0 each one would mean new code. In 2.0 each one would mean new examples and new training.

---

## What really changed

![What you write](images/what-you-write.png)

The big change isn't a smarter computer. It's what a person has to write: first code, then examples, now context.

Look at what the person writes in each column. In 1.0 it's source code, and you write the logic yourself. In 2.0 it's examples, and training turns them into a model. In 3.0 it's the context, meaning words and facts for a model someone else trained. The computer didn't get smarter at each step. The thing you are responsible for writing changed, and in 3.0 that thing is what goes into the window.

![Adding a new category](images/add-a-category.png)

Adding a "promotions" category shows the difference. 1.0 takes minutes, 2.0 takes hours or days, and 3.0 works right away.

Now emails must be sorted into spam, not spam, or promotions:

- **1.0:** edit the code. It takes minutes, and you know just what you changed.
- **2.0:** collect new examples and train again. That takes hours to days and a lot of computer time. Then you have to check that the old categories still work.
- **3.0:** edit one line of the prompt to say "spam, not spam, or promotions". It works on the next call with no training at all.

That speed is the main reason 3.0 spread so fast.

![Where the behavior lives](images/where-knowledge-lives.png)

In 3.0 the model itself never changes. You only change the text you give it.

To change what a program does, you have to change the place where its know-how is kept. In 1.0 the know-how is in the code. In 2.0 it is in the trained numbers. In 3.0 it is in the context window. That's why changing a 3.0 program is fast. You never touch the model, only the text it reads.

![The program became an input](images/program-became-input.png)

Each request carries its own instructions. The program is now just data you send.

Three requests go to three copies of the same model. Each one carries instructions, data, and history together. Because the instructions are sent fresh every time, they aren't a fixed program sitting on a server. They are part of the input, just like the email. That means your program can be different on every call, and it also means it has to be built correctly on every call.

---

## The catch: English is fuzzy

![English is fuzzy](images/fuzzy-english.png)

Code means one exact thing. English can be read in different ways, and the same prompt can give different answers.

On the left, the code says "return hits >= 2". It has only one possible meaning, and the same input always gives the same output. On the right, the instruction says "Be concise." Two people will read that two ways, and so can the model. The same prompt can even give different answers on two runs. The thing that makes 3.0 easy to change also makes it less exact.

![Loud bugs and silent bugs](images/loud-vs-silent.png)

When code breaks, you see an error. When a prompt goes wrong, you often just get wrong answers with no warning.

A 1.0 bug is loud. The test fails, and the error message points to the line that broke. A 3.0 bug is quiet. Everything looks fine, and there is no error at all. Some answers are just wrong, and nothing tells you which ones. You find out only if you go looking.

![A perfect demo can hide failures](images/demo-vs-reality.png)

Ten test emails can look perfect. Out of 100 real ones, 8 might come back in the wrong format.

In the demo, ten emails all come back right, and it looks ready to ship. In real use, 100 emails give 92 right answers and 8 in the wrong format. No error showed up for any of the 8. That's an 8% failure rate hiding behind a demo that looked perfect. A model doesn't follow an instruction like a switch. It follows it most of the time.

![A tiny difference breaks things](images/trailing-period.png)

Even "Spam." with a period can trick code that's looking for exactly "spam".

The code that runs after the AI checks whether the reply is exactly "spam". The AI usually sends back "spam". Sometimes it sends "Spam." with a capital letter and a period. Sometimes it sends a whole sentence, "This looks like spam to me." The last two never reach the spam folder. Nothing crashes, so nobody notices. This is the quiet bug from the picture above, in real life.

![Test many inputs](images/test-many-inputs.png)

So reading a prompt isn't enough. Try it on many examples and count how often it gets them right.

To check 1.0 code, you read it. To check a 3.0 prompt, you run it many times and count the results, like the 92% right and 8% wrong in the example. A prompt can read perfectly and still fail some of the time. That's the same way people test trained models in 2.0. You judge it by results across many inputs, not by how it looks.

---

## The window is where your program runs

![The window is where the program runs](images/window-is-where-it-runs.png)

If your prompt is your code, the window is the space it runs in. Instructions, examples, tools, facts, and memory all fight for that small space.

The window in the picture has five things in it: instructions, examples, tools, facts, and memory. There isn't much room, and every one of them wants more. Writing a good 3.0 program isn't only about one clever sentence. It means building the whole setup that decides what goes into that space on every call. [Part 3](../03-inside-the-window/README.md) opens the window and looks at each part.

![The context decides the result](images/right-vs-wrong-context.png)

With good context, an AI can do helpful things nobody planned for. With bad context, even the best AI will sound sure while answering the wrong question.

Both sides use the same model. The only difference is what was put in front of it. Good context lets it do useful work that its makers never planned for. Bad context makes even the best model give a confident answer to the wrong question. In 3.0, what the program can do is decided by what you fit into the window, at the right time and in the right shape.

---

## All three work together

![The three kinds stack together](images/layers-stack.png)

3.0 doesn't replace the others. Real AI apps use plain code for the exact parts, a trained model to make sense of things, and context to guide it.

The stack has three layers:

- **Plain code (1.0)** at the bottom handles the exact parts: loops, tools, and wiring.
- **The trained model (2.0)** in the middle makes sense of messy words and data.
- **Context (3.0)** on top guides the AI with instructions, facts, tools, and memory.

Most AI agents today are built this way. The code runs the loop and calls the tools. The model does the thinking. The context tells it what to think about.

![Pick the right kind for each job](images/pick-the-layer.png)

Use plain code for exact steps, like tax math. Use trained models for messy data. Use context for instructions that change.

Knowing which kind fits a problem is a key skill:

- **1.0** is for exact steps that never change, like tax math or checking who can log in. Don't ask an AI to be a calculator.
- **2.0** is for making sense of messy data, like speech to text or spotting spam patterns. Learn it from examples.
- **3.0** is for instructions that change every time, like guiding an AI with facts. Shape it with the context.

Many problems in AI apps come from putting a job in the wrong layer.

![Prompt writing is the shallow end](images/shallow-end.png)

A good prompt is only the shallow end. The deep end is building everything in the window, and that's what the rest of this series covers.

The shallow end is wording one prompt. The deep end is building everything in the window: what to put in, when, in what shape, and what to leave out. Once you see the prompt as a program, it's clear that the wording is only where the work starts. The rest of this series is about the deep end, done on purpose.

---

## Summary

- 1.0 is code you write, 2.0 is a model trained on examples, and 3.0 is plain English instructions.
- In 3.0 the model stays the same. You change what it does by changing the context.
- English is fuzzy, so test prompts on lots of examples.
- Real apps use all three kinds together.
- In 3.0, the window is where your program runs.

---

**Previous:** [Part 1: Beyond the Prompt](../01-beyond-the-prompt/README.md) · **Next:** [Part 3: Inside the Context Window](../03-inside-the-window/README.md) · [All parts](../README.md)
