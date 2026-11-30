# Beyond the Prompt

Why everything the AI reads matters more than one clever line, shown with pictures.

![Cover](images/cover.png)

*Part 1 · [All parts](../README.md)*

---

## The big idea

Prompt engineering means writing one good instruction. Context engineering means choosing **everything** the AI reads each time you use it. For real apps, the second one matters much more.

---

## Magic words were never enough

![The old idea: magic words](images/magic-phrases.png)

People used to save clever lines to get better answers from AI. A few helped a bit. But a real app needs a lot more than nice words.

![The problem was never one sentence](images/the-real-problem.png)

The trouble was all the stuff around the instruction. Things like what the AI could see, what it no longer knew, and what nobody handed it.

---

## The AI forgets everything

![The model forgets after every call](images/model-forgets.png)

An AI has no memory from one call to the next. Text goes in, an answer comes out, and then it's gone.

![How an app seems to remember](images/fake-memory.png)

When a chat app seems to know your name, it's really the app adding your name to every message it sends.

![If it's not in the window, it doesn't exist](images/only-what-is-in-the-window.png)

The text sent each time is called the **context window**. If something isn't in it, the AI can't see it.

---

## Two different jobs

![Prompt engineering vs. context engineering](images/polish-vs-build.png)

Prompt engineering fixes up one sentence. Context engineering builds the system that fills the window each time.

![Six things compete for room](images/six-things.png)

Six kinds of things share the window. You type one or two yourself, and your app's code adds the rest.

---

## The window is a budget

![What is a token?](images/what-is-a-token.png)

AI measures text in small pieces called tokens. Most words are one or two tokens.

![Watch the window fill up](images/budget-fills-up.png)

Picture a homework helper app with room for 8,000 tokens. Instructions, tools, old messages, and help articles use it up fast.

![The math](images/budget-math.png)

Before the student even asks a new question, 6,650 tokens are gone. That leaves just 1,350 for the answer.

![When the window overflows](images/overflow.png)

If the chat gets long, the window gets too full. Then the call fails, or worse, some of the text gets cut off without any warning.

---

## Ask a better question

![Two ways to react](images/two-questions.png)

When you get a bad answer, don't just change the wording. Ask what the AI should see, since there's so little room.

![Choose less, but choose better](images/trim-the-window.png)

Send just the tools the task needs. Swap old messages for a short summary. Keep only the documents that have the answer.

---

## "Just use a bigger window"?

![Bigger window](images/bigger-window.png)

A huge window means you won't run out of space. But it causes two new problems.

![Cost per call](images/cost-per-call.png)

Every token costs money, every time. A stuffed window is slow and expensive.

![Useful facts get buried](images/signal-in-noise.png)

The useful bits get lost in all the other stuff, and the AI loses focus.

![Small and chosen beats big and stuffed](images/small-vs-stuffed.png)

A larger window only gives you more space to get this wrong. The real skill is sending less, but sending the right things.

---

## Four ways to manage the window

![Four moves](images/four-moves.png)

Almost anything you do with the window fits one of these.

![Write context out](images/move-write.png)

**Write it down:** put things in a file or store, so they don't take up space now.

![Select context in](images/move-select.png)

**Pick:** bring back only the pieces that help right now.

![Compress context](images/move-compress.png)

**Shorten:** keep the meaning, but use fewer tokens.

![Isolate context](images/move-isolate.png)

**Keep jobs apart:** give each job its own window.

![Every technique is one of the moves](images/techniques-are-moves.png)

Lots of methods with big names fit into one of these.

---

## What it means for you

![Where the work really is](images/ten-ninety.png)

Good wording still matters, but it's the small part. Most of the work is picking what goes into the window.

![Every hard question is a window question](images/design-questions.png)

Hard questions about your AI app are really about the window. Does it have the right facts? The right history? How much does it cost? Does it stay on track?

![The window became a place to program](images/window-is-the-new-code.png)

We now tell computers what to do in plain words, so the window is where the programming happens. [Part 2](../02-three-ways-to-program/README.md) explains why.

---

## Summary

- The AI forgets everything between calls. It only knows what's in the window.
- The window has limited space, measured in tokens.
- A bigger window doesn't fix things. Send less, but send the right things.
- The four ways: write it down, pick, shorten, and keep jobs apart.
- The prompt is the small part. Filling the window well is the big part.

---

**Next:** [Part 2: Three Ways to Program a Computer](../02-three-ways-to-program/README.md) · [All parts](../README.md)
