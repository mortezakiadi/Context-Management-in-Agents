# Beyond the Prompt

Why the whole context matters more than one clever sentence, explained with pictures.

![Cover](images/cover.png)

*Part 1 · [All parts](../README.md)*

---

## The big idea

Prompt engineering is about writing one good instruction. Context engineering is about choosing **everything** the AI model reads on each call. For real apps, the second matters much more.

---

## Magic words were never enough

![The old idea: magic words](images/magic-phrases.png)

People used to collect clever phrases to make AI behave better. Some helped a little. In a real app, though, the AI needs much more than nice wording.

![The problem was never one sentence](images/the-real-problem.png)

The real problem was everything around the instruction. That means what the model could see, what it had forgotten, and what nobody gave it.

---

## The model forgets everything

![The model forgets after every call](images/model-forgets.png)

An AI model has no memory between calls. Text goes in, text comes out, and then it forgets.

![How an app seems to remember](images/fake-memory.png)

When a chat app "remembers" your name, it's really the app's code sending your name again with every message.

![If it's not in the window, it doesn't exist](images/only-what-is-in-the-window.png)

The text sent on each call is called the **context window**. Anything that isn't in it, the model simply can't see.

---

## Two different jobs

![Prompt engineering vs. context engineering](images/polish-vs-build.png)

Prompt engineering is polishing one sentence. Context engineering is building the system that fills the window every time.

![Six things compete for room](images/six-things.png)

Six kinds of things share the window. You write one or two of them yourself. Code you build pulls in the rest.

---

## The window is a budget

![What is a token?](images/what-is-a-token.png)

Models measure text in tokens. A token is about three quarters of a word.

![Watch the window fill up](images/budget-fills-up.png)

Imagine a homework-help assistant with an 8,000-token window. Instructions, tools, chat history, and help articles fill it fast.

![The math](images/budget-math.png)

Before the student asks anything new, 6,650 tokens are already used. Only 1,350 are left for the answer.

![When the window overflows](images/overflow.png)

If the chat gets long, the window overflows. The call can fail, or worse, part of the context gets quietly cut off.

---

## Ask a better question

![Two ways to react](images/two-questions.png)

When you get a bad answer, don't just reword the prompt. Ask what the model should see, given how little room there is.

![Choose less, but choose better](images/trim-the-window.png)

Send only the tools that fit the task, summarize old messages, and keep only the documents that really answer the question.

---

## "Just use a bigger window"?

![Bigger window](images/bigger-window.png)

A huge window stops you from running out of room. It brings two new problems, though.

![Cost per call](images/cost-per-call.png)

You pay for every token on every call. Stuffing the window is slow and expensive.

![Useful facts get buried](images/signal-in-noise.png)

The useful parts get lost in the clutter, and the model gets distracted.

![Small and chosen beats big and stuffed](images/small-vs-stuffed.png)

A bigger window just gives you more room to make this mistake. The real skill is choosing less, but choosing better.

---

## The four moves

![Four moves](images/four-moves.png)

Almost everything you can do to the context window fits into four moves.

![Write context out](images/move-write.png)

**Write:** save things outside the window for later.

![Select context in](images/move-select.png)

**Select:** bring back only the pieces you need right now.

![Compress context](images/move-compress.png)

**Compress:** keep the meaning, but use fewer tokens.

![Isolate context](images/move-isolate.png)

**Isolate:** give separate jobs their own windows.

![Every technique is one of the moves](images/techniques-are-moves.png)

Lots of popular techniques with fancy names are really just one of these four moves.

---

## What it means for you

![Where the work really is](images/ten-ninety.png)

Wording the prompt still matters, but it's the small part. Most of the work is choosing what goes in the window.

![Every hard question is a window question](images/design-questions.png)

Questions about your AI app are really questions about the window. Is the right information in it? Is the right history in it? How much does it cost? Does it stay on track?

![The window became a place to program](images/window-is-the-new-code.png)

Now that we tell computers what to do in plain language, the context window is where the programming happens. [Part 2](../02-three-ways-to-program/README.md) explains why.

---

## Summary

- The model forgets everything between calls. All it knows is what's in the window.
- The window is a limited budget, measured in tokens.
- A bigger window doesn't fix the problem. Choose less, but choose better.
- The four moves are write, select, compress, and isolate.
- The prompt is the small part of the job. Building the window is the big part.

---

**Next:** [Part 2: Three Ways to Program a Computer](../02-three-ways-to-program/README.md) · [All parts](../README.md)
