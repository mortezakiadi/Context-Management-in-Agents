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

The file on the left is the kind of list people kept: "Act like a top expert", "Go one small step at a time", "Relax and focus". Some of these did nudge the answers. The list on the right is what a real app has to do. It must answer from the company's documents, remember earlier conversations, and look things up with tools. No phrase gives the AI documents it was never sent or a memory it doesn't have. That is why the clever lines stopped mattering once people built something real.

![The problem was never one sentence](images/the-real-problem.png)

The trouble was all the stuff around the instruction. Things like what the AI could see, what it no longer knew, and what nobody handed it.

Your instruction sits in the middle, and four things surround it. What the AI can see on this call. What it no longer knows from before. What nobody handed it. What it needs this time to do the job. When an answer goes wrong, the cause is usually in one of those four boxes, not in the wording of the middle one. Fixing the boxes around the instruction is the job this series is about.

---

## The AI forgets everything

![The model forgets after every call](images/model-forgets.png)

An AI has no memory from one call to the next. Text goes in, an answer comes out, and then it's gone.

Think of the model as a machine with one slot in and one slot out. You push a block of text in, and one block of text comes back. The memory box next to it says "empty", and it stays empty after every call. The model keeps no notes and no diary. It can't recall what you said a moment ago unless that text is sent again. This one fact shapes everything else in the series.

![How an app seems to remember](images/fake-memory.png)

When a chat app seems to know your name, it's really the app adding your name to every message it sends.

Follow the three calls from left to right. Each one starts with "Name: Sam", because the app puts it there every time. Call 2 carries the earlier message plus the new one. Call 3 carries both earlier messages plus the new one. The model itself knows nothing new at call 3. The app simply sent it more. So "memory" in a chat app is really your own code re-sending old text, and that text takes up room on every call.

![If it's not in the window, it doesn't exist](images/only-what-is-in-the-window.png)

The text sent each time is called the **context window**. If something isn't in it, the AI can't see it.

The box in the middle is the window for this one call, and the model sees only what is inside. Your task, your data, and the history so far are inside, so the model can use them. Yesterday's chat, the company wiki, your files on disk, and what you really meant are outside. Outside means invisible. The model can't guess at them or go fetch them by itself. If it needs one of them, your app has to put it in the window.

---

## Two different jobs

![Prompt engineering vs. context engineering](images/polish-vs-build.png)

Prompt engineering fixes up one sentence. Context engineering builds the system that fills the window each time.

On the left, the work is one line: "Please answer clearly and...". You polish it and you're done. On the right, docs, memory, tools, and history all flow into the window, and something has to decide what goes in on every call. That something is a piece of software you build and maintain. One is a sentence you edit. The other is a system you design, test, and keep improving.

![Six things compete for room](images/six-things.png)

Six kinds of things share the window. You type one or two yourself, and your app's code adds the rest.

The six are:

- **System prompt:** the role, rules, and tone. You usually write this by hand.
- **Tool list:** a description of every tool the AI can call. Code adds it.
- **Looked-up facts:** pieces of documents found for this question. Code adds them.
- **Long-term memory:** saved facts about the user or the task. Code adds them.
- **Chat history:** the earlier messages. Code adds them.
- **New message:** what the user just typed.

Only the first and last are hand-written. The other four come from stores that live outside the window. Code has to fetch them and fit them in. That fetching and fitting is the part that grows hard as an app gets real.

---

## The window is a budget

![What is a token?](images/what-is-a-token.png)

AI measures text in small pieces called tokens. Most words are one or two tokens.

The sentence "Context engineering is fun!" splits into six pieces. "Engineering" breaks into two, and the exclamation mark counts as one on its own. A window of 8,000 tokens holds about 6,000 words, which is roughly 12 pages of text. That sounds like a lot. The next picture shows how fast it goes.

![Watch the window fill up](images/budget-fills-up.png)

Picture a homework helper app with room for 8,000 tokens. Instructions, tools, old messages, and help articles use it up fast.

Each row adds one thing and shows what's left:

- The instructions, rules, and examples take 900 tokens. 7,100 are left.
- Ten tools at about 150 tokens each take 1,500. 5,600 are left.
- The student's info and the last 20 messages take 2,500. 3,100 are left.
- Five help articles at about 350 tokens each take 1,750. Only 1,350 are left.

Notice that the tools are paid for before the student types a single word. Each tool's name, description, and inputs must be in the window, or the AI can't use it.

![The math](images/budget-math.png)

Before the student even asks a new question, 6,650 tokens are gone. That leaves just 1,350 for the answer.

The sum is 900 + 1,500 + 2,500 + 1,750 = 6,650. Take that away from 8,000 and you get 1,350. That small space has to hold the new question, the AI's thinking, and its reply. And this is a good day, with a short chat and well-behaved tools. Every token one part uses is a token no other part can have. That is what "the window is a budget" means.

![When the window overflows](images/overflow.png)

If the chat gets long, the window gets too full. Then the call fails, or worse, some of the text gets cut off without any warning.

Here the chat has grown to 60 turns, and the help docs no longer fit past the limit line. One of two things happens. The call can fail and return an error, which at least you will notice. Or some text gets cut off, and the AI answers from part of the story. Nobody is told that anything is missing. That second case is worse, because the answer still looks fine, so the problem can go unnoticed for a long time. One huge tool result, such as a giant block of data, can cause the same thing.

---

## Ask a better question

![Two ways to react](images/two-questions.png)

When you get a bad answer, don't just change the wording. Ask what the AI should see, since there's so little room.

Both people are looking at the same bad answer. The prompt engineer asks, "How can I say this better?" The context engineer asks, "I only have 8,000 tokens. What should the AI see, and how do I put it there?" The first question leads to rewording. The second leads to choices about tools, history, and documents. You can measure and test those choices.

![Choose less, but choose better](images/trim-the-window.png)

Send just the tools the task needs. Swap old messages for a short summary. Keep only the documents that have the answer.

The before and after columns use the homework helper's numbers:

- **Tools:** 10 tool descriptions cost 1,500 tokens. The 3 this task needs cost 450.
- **History:** 20 full messages cost 2,500. One short summary costs 250.
- **Docs:** 5 help articles cost 1,750. The 2 that hold the answer cost 700.

Together that frees more than 4,000 tokens. None of these changes is about wording. Each is a choice you can count and check.

---

## "Just use a bigger window"?

![Bigger window](images/bigger-window.png)

A huge window means you won't run out of space. But it causes two new problems.

The picture compares an 8K window with a 1M (one million token) window. Moving to the big one removes the hard limit, so the call no longer overflows. That feels like the end of the problem. The two boxes below show what it costs you. The first problem is cost and speed. The second is that the useful facts get lost.

![Cost per call](images/cost-per-call.png)

Every token costs money, every time. A stuffed window is slow and expensive.

The same question is sent twice. The first time it carries 6,650 carefully chosen tokens. The second time it carries 500,000 tokens because everything was stuffed in. That's about 75 times more text to pay for, and you pay it on every call, not once. Long inputs are also slower to process, and the extra work grows faster than the length does. A chat with many turns multiplies the gap again.

![Useful facts get buried](images/signal-in-noise.png)

The useful bits get lost in all the other stuff, and the AI loses focus.

The grid holds 34 pieces of text. Only 2 of them are "the answer". The rest are old chat turns, tools nobody will use, and documents that are near-copies of each other. The AI spreads its attention across all of it. It starts leaning on the junk instead of the two pieces that matter, and the answer drifts. People call this context distraction, and [Part 5](../05-when-context-goes-wrong/README.md) looks at it closely.

![Small and chosen beats big and stuffed](images/small-vs-stuffed.png)

A larger window only gives you more space to get this wrong. The real skill is sending less, but sending the right things.

Both sides use the same model. The small, chosen window gives a clear answer based on facts. The huge, stuffed window gives a fuzzy answer that goes off track. The only difference is what was sent. A bigger window doesn't take away the need to choose. It just makes the cost of choosing badly larger.

---

## Four ways to manage the window

![Four moves](images/four-moves.png)

Almost anything you do with the window fits one of these.

Once you treat the window as a budget, only a few things can be done to it. Two arrows cross the edge of the window. **Write down** moves things out to notes, files, or a memory store. **Pick** brings the right pieces back in. The other two change what stays inside. **Shorten** makes it smaller. **Keep apart** gives each job its own window. These four ways come back in every part of this series.

![Write context out](images/move-write.png)

**Write it down:** put things in a file or store, so they don't take up space now.

The window passes things out to three places: a scratchpad, a notes file, and a memory store. Anything saved there costs zero tokens until you need it again. In the example, the agent saves its plan in a file instead of keeping it in the chat. The plan is still safe, but it doesn't take up room on every call.

![Select context in](images/move-select.png)

**Pick:** bring back only the pieces that help right now.

Six saved documents sit next to the window. Only the 2 that answer the question move into it. Search tools, often called RAG (retrieval-augmented generation), do exactly this. They search the saved pile at the moment of the question and hand over the best matches. Picking 2 good pieces instead of 6 is what freed tokens in the earlier example.

![Compress context](images/move-compress.png)

**Shorten:** keep the meaning, but use fewer tokens.

Twenty messages that cost 2,500 tokens become one summary of about 250: "Sam needs help with fractions, prefers short steps." That is a tenth of the size. The AI still knows what matters about the student. The exact wording of old messages is gone, and most of the time nobody needs it.

![Isolate context](images/move-isolate.png)

**Keep jobs apart:** give each job its own window.

A main agent hands work to three helpers: research, writing code, and checking work. Each helper has its own window and fills it with its own mess, such as search results or test logs. Only short results come back to the main agent. So one job's clutter never spills into another's window.

![Every technique is one of the moves](images/techniques-are-moves.png)

Lots of methods with big names fit into one of these.

Here is where the popular methods land:

- **Write down:** scratchpads and long-term memory.
- **Pick:** looking up docs (RAG), embeddings, and picking tools.
- **Shorten:** rolling summaries and trimming tool output.
- **Keep apart:** sub-agents and multi-agent teams.

Tool servers (MCP) fit here too, because you pick which tools the AI gets to see. When you meet a new method, ask which of the four it does. That tells you what problem it solves and what it costs.

---

## What it means for you

![Where the work really is](images/ten-ninety.png)

Good wording still matters, but it's the small part. Most of the work is picking what goes into the window.

The bar splits about 10% for wording the prompt and 90% for choosing what goes into the window. The 90% is the four ways: write down, pick, shorten, keep apart. The split is a rough picture, not an exact measurement. The point is where your time should go when an app doesn't work well.

![Every hard question is a window question](images/design-questions.png)

Hard questions about your AI app are really about the window. Does it have the right facts? The right history? How much does it cost? Does it stay on track?

Each question maps to something you can check in the window:

- **Is it based on facts?** Are the right facts in the window?
- **Does it remember?** Is the right history in the window?
- **Is it cheap?** How many tokens does the window use?
- **Does it stay on track?** Does it still hold up after 200 turns?

When you treat the window as the thing you design, these stop being vague worries. Each one becomes a check you can run on what was sent.

![The window became a place to program](images/window-is-the-new-code.png)

We now tell computers what to do in plain words, so the window is where the programming happens. [Part 2](../02-three-ways-to-program/README.md) explains why.

On the left is the old way: code with an "if" rule that sends a refund question to a policy. On the right is the new way: instructions, examples, tools, facts, and memory add up to what the program does. The window is no longer just a text box. It is where you tell the computer how to behave. That change is the reason choosing the window's contents became such an important skill.

---

## Summary

- The AI forgets everything between calls. It only knows what's in the window.
- The window has limited space, measured in tokens.
- A bigger window doesn't fix things. Send less, but send the right things.
- The four ways: write it down, pick, shorten, and keep jobs apart.
- The prompt is the small part. Filling the window well is the big part.

---

**Next:** [Part 2: Three Ways to Program a Computer](../02-three-ways-to-program/README.md) · [All parts](../README.md)
