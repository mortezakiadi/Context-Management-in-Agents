# Inside the Context Window

What goes into the window, and why it fills up so fast, shown with pictures.

![Cover](images/cover.png)

*Part 3 · [All parts](../README.md)*

---

## The big idea

The context window has a fixed size. Six kinds of things have to share it. Any extra room you give one of them comes out of the others.

---

## One long strip

![It looks tidy, but the AI gets one strip](images/looks-tidy-is-one-strip.png)

In your app, the rules, tools, and chat all live in different places. Before each call, they get joined into one long line of tokens. That line is all the AI sees.

![Tape, not a filing cabinet](images/tape-not-cabinet.png)

So don't picture neat drawers. Picture a strip of tape of fixed length. Before every call, you choose what goes on it.

![The limit is a wall](images/hard-limit.png)

The limit doesn't stretch. If the strip is too long, the call fails or part of it gets cut off.

---

## The six parts

![The six parts](images/six-parts.png)

These are the six things that go on the tape. Most of this series is about handling each one well.

![The AI can only use tools it can see](images/tools-must-be-listed.png)

Tools only work if their description is in the window. If the AI can't see a tool, it doesn't know the tool exists.

![One budget, shared by all six](images/one-budget.png)

All six share one budget. There's no separate room for any of them.

---

## A tiny example

![A 1,000-token window](images/toy-budget.png)

Picture a school library helper with a tiny 1,000-token window. The rules, tools, facts, and memory use 750 tokens before anyone even says hello.

![The chat runs out of room fast](images/chat-hits-the-wall.png)

That leaves only 250 tokens for the actual chat. Four questions in, it's full.

![The fixed parts are paid first](images/fixed-parts-first.png)

A real window is much bigger, but it works the same way. The fixed parts are always there, and the conversation gets whatever's left.

---

## Fitting isn't enough

![Things in the middle get missed](images/middle-gets-missed.png)

AI notices the beginning and the ending most. An important rule stuck in the middle can still be missed.

![A big tool result pushes out old messages](images/big-result-pushes-out.png)

A big tool result can push older messages out to make room. The AI doesn't even know what it lost.

---

## Count, don't guess

![Count the tokens in Python](images/count-tokens-in-python.png)

A few lines of Python tell you exactly how many tokens some text uses. A rough guide is about 4 letters per token, but count for real when it matters.

---

## Bigger isn't the answer

![Why a bigger window doesn't fix it](images/bigger-is-not-the-fix.png)

A bigger window costs more and is slower. Too much history can even make the answers worse. A small window with the right pieces usually wins.

![The one rule](images/the-one-rule.png)

Six parts, one budget. Every time you call the AI, you decide what earns a place in the window.

![Four ways to manage it](images/four-ways-preview.png)

There are only four ways to deal with a full window. [Part 4](../04-four-ways-to-manage/README.md) explains them.

---

## Summary

- The AI sees one long strip of tokens, and it has a hard limit.
- Six parts share that strip: rules, task style, tools, looked-up facts, memory, and chat.
- The fixed parts use up space first. The chat gets what's left.
- Fitting in isn't the same as being noticed. The middle gets the least attention.
- Count tokens with code instead of guessing.

---

**Previous:** [Part 2: Three Ways to Program a Computer](../02-three-ways-to-program/README.md) · **Next:** [Part 4: Four Ways to Manage the Window](../04-four-ways-to-manage/README.md) · [All parts](../README.md)
