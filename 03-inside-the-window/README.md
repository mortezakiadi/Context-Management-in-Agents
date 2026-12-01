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

On the left are six separate boxes: rules, task style, tool list, looked-up facts, memory, and the chat so far. That's how your app keeps them, and that's how a chat screen makes them feel. The arrow marked "join" turns them into one strip. The model never sees the boxes or the labels. It reads the strip from start to end and uses it to write its answer. The separate boxes exist only in your app.

![Tape, not a filing cabinet](images/tape-not-cabinet.png)

So don't picture neat drawers. Picture a strip of tape of fixed length. Before every call, you choose what goes on it.

The drawers on the left are marked wrong. Drawers suggest each kind of thing has its own space that can't crowd the others. The tape on the right is marked right. It has one fixed length, and the six parts sit side by side on it. If one part gets longer, there's less tape for the rest. Everything else in this part follows from that picture.

![The limit is a wall](images/hard-limit.png)

The limit doesn't stretch. If the strip is too long, the call fails or part of it gets cut off.

The strip runs past the limit line, and the extra piece is marked "too much!". For example, a window that holds 200,000 tokens can't take 200,001. The model won't squeeze it in or read a little faster. The call is refused, or some text is quietly dropped. Something always has to be left out, so it's better if you choose what.

---

## The six parts

![The six parts](images/six-parts.png)

These are the six things that go on the tape. Most of this series is about handling each one well.

They appear on the tape roughly in this order:

1. **Rules:** who the agent is and how it should act. You write them once, and they're sent on every call.
2. **Task style:** tone, answer format, and a few examples. Often part of the rules, but it's a separate job.
3. **Tool list:** every tool the agent may use, with its name, inputs, and what it does.
4. **Looked-up facts:** pieces found by search for this question. This is where RAG puts its results.
5. **Memory:** things saved earlier about the person or task. They are fetched from storage, because the model keeps nothing.
6. **Chat so far:** every earlier message in this session, plus the new one.

![The AI can only use tools it can see](images/tools-must-be-listed.png)

Tools only work if their description is in the window. If the AI can't see a tool, it doesn't know the tool exists.

On the left, the tool "renew_book" is described in the window. The description says it renews a library book and needs a book ID and a student ID. The AI can use it. On the right, "place_hold" exists in your app but isn't described in the window. To the AI it doesn't exist. So every tool you offer costs tokens on every call, whether it gets used or not.

![One budget, shared by all six](images/one-budget.png)

All six share one budget. There's no separate room for any of them.

The six parts circle a single pile marked "1 budget of tokens". Rules, task style, tools, facts, memory, and chat all take from it. A longer rules section means less room for facts or chat. Every choice about one part is also a choice about the others.

---

## A tiny example

![A 1,000-token window](images/toy-budget.png)

Picture a school library helper with a tiny 1,000-token window. The rules, tools, facts, and memory use 750 tokens before anyone even says hello.

Small numbers make the problem easy to see:

- **Rules** about who it is and what it may do: 300 tokens.
- **4 tools** to search, check out, renew, and hold books: 200 tokens.
- **2 looked-up library rules:** 180 tokens.
- **Memory:** "grade 9, likes mystery books": 70 tokens.

That's 300 + 200 + 180 + 70 = 750 used before the chat starts. Only 250 are left for the conversation.

![The chat runs out of room fast](images/chat-hits-the-wall.png)

That leaves only 250 tokens for the actual chat. Four questions in, it's full.

Each question and its answer take about 70 tokens. After turn 1, 70 of the 250 are used. After turn 2, 140. After turn 3, 210. Turn 4 brings it to 280, which is past 250, so it's out of room. And the 250 has to hold both the student's questions and every reply the AI writes.

![The fixed parts are paid first](images/fixed-parts-first.png)

A real window is much bigger, but it works the same way. The fixed parts are always there, and the conversation gets whatever's left.

Rules, tools, facts, and memory are marked "always there, every call". The real conversation, where the actual work happens, gets the leftovers. A real window can be 200 times bigger, and it still looks like this. The fixed parts come off the top before anyone speaks. The chat keeps growing into what's left until something has to give.

---

## Fitting isn't enough

![Things in the middle get missed](images/middle-gets-missed.png)

AI notices the beginning and the ending most. An important rule stuck in the middle can still be missed.

The strip is marked "beginning", "key rule", and "ending", with the key rule in the middle. The model pays the most attention near the start and the end of a long strip and less to the middle. So the rule can be overlooked even though it technically fit. People call this being "lost in the middle". Where you put something matters, not just whether it fits.

![A big tool result pushes out old messages](images/big-result-pushes-out.png)

A big tool result can push older messages out to make room. The AI doesn't even know what it lost.

Before, the window holds the rules, 4 tools, 2 facts, memory, and chat turns 1 and 2. Then the search tool returns a 350-token book list. There isn't room, so the oldest messages get dropped. After, the window holds the same fixed parts plus the book list, and turns 1 and 2 are gone. Nothing failed, but the AI may now be missing exactly what the student told it earlier. A token that fits isn't the same as a token that helps.

---

## Count, don't guess

![Count the tokens in Python](images/count-tokens-in-python.png)

A few lines of Python tell you exactly how many tokens some text uses. A rough guide is about 4 letters per token, but count for real when it matters.

Every AI model comes with a tokenizer, the tool that splits text into tokens. The code in the picture loads one and counts the tokens in "Can I renew my book?", which comes to 6. The quick estimate on the right says about 4 letters make one token, so 100 tokens is about 75 words. That's fine for a rough idea. When a budget is tight, run the count on the real text. Knowing how many tokens something uses is the first skill of context engineering.

---

## Bigger isn't the answer

![Why a bigger window doesn't fix it](images/bigger-is-not-the-fix.png)

A bigger window costs more and is slower. Too much history can even make the answers worse. A small window with the right pieces usually wins.

Windows keep growing, and three problems stay:

- **Cost and speed:** you pay for every token in and out. More tokens means slower and pricier answers on every call.
- **It can get worse:** with too much history, the AI leans on it and drifts away from what it already knows.
- **The right stuff wins:** a small window with exactly the right pieces usually beats a huge one full of noise.

The limit is actually useful. It forces you to choose what really belongs.

![The one rule](images/the-one-rule.png)

Six parts, one budget. Every time you call the AI, you decide what earns a place in the window.

The picture is a seesaw. A long rules section sits on one side and pushes it down. The other side rises, marked "less room for chat". Feeding one part always starves another. The six parts aren't separate. They compete for the same space, and your job on every call is to decide between them.

![Four ways to manage it](images/four-ways-preview.png)

There are only four ways to deal with a full window. [Part 4](../04-four-ways-to-manage/README.md) explains them.

**Write it down** saves things outside the window. **Pick** brings back only what helps. **Shorten** keeps the same meaning with fewer tokens. **Keep apart** gives each job its own window. Every method for handling a full window is one of these four.

---

## Summary

- The AI sees one long strip of tokens, and it has a hard limit.
- Six parts share that strip: rules, task style, tools, looked-up facts, memory, and chat.
- The fixed parts use up space first. The chat gets what's left.
- Fitting in isn't the same as being noticed. The middle gets the least attention.
- Count tokens with code instead of guessing.

---

**Previous:** [Part 2: Three Ways to Program a Computer](../02-three-ways-to-program/README.md) · **Next:** [Part 4: Four Ways to Manage the Window](../04-four-ways-to-manage/README.md) · [All parts](../README.md)
