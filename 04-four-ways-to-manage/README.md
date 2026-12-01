# Four Ways to Manage the Window

Write it down, pick, shorten, and keep apart, shown with pictures.

![Cover](images/cover.png)

*Part 4 · [All parts](../README.md)*

---

## The big idea

When the window gets crowded, there are only four things you can do. Almost every technique in this series is one of them.

---

## A small workbench

![The window as a workbench](images/workbench.png)

Think of the window as a small workbench. Some things belong on it now. Others can wait on the shelf.

The bench is the window, and the shelf is everything outside it. Two arrows connect them: "move off" and "bring back". At any moment, some things should be close to the model and some should be put away. You can move things on and off, make them smaller, or use more than one bench. That short list is the whole toolkit.

![Four ways in two pairs](images/four-ways-two-pairs.png)

Two ways move things on and off the bench. The other two deal with size.

The **moving pair** is write it down (move out) and pick (bring back in). They move things across the window's edge, off the bench and then back on. The **size pair** is shorten (make smaller) and keep apart (split it up). They fight the size problem by shrinking what's inside or by not piling it all into one window. Other guides may use the words write, select, compress, and isolate for these. They mean the same four things.

![Why only four](images/why-only-four.png)

The window has one edge and one problem, which is space. That's why there are only four moves.

Across the edge there are only two directions: out and in. Against the space problem there are only two answers: shrink what's inside, or use another window. Two plus two makes four. A box of fixed size doesn't allow a fifth move. That's why the list is short and why it doesn't keep changing as new tools appear.

---

## The moving pair

![Carrying something you rarely need](images/carrying-a-big-page.png)

Say a homework agent reads a long web page but only needs one date from it later. If the whole page stays in the window, you pay for it on every turn.

The page is 1,500 tokens. Each row is one turn, from turn 1 to turn 6. On every row the whole page sits in the window next to the other work, even though it isn't being used. The agent needs one date from it, and only once. Do the same with every page and every tool result, and the window fills with things nobody is reading.

![Write it down](images/write-it-down.png)

**Write it down:** put the page in a file and leave just a short note in the window.

The page goes to a file called notes/page1.txt, where all 1,500 tokens are stored safely. The window keeps one line: "page saved to notes/page1.txt", which is about 10 tokens. That frees up about 1,490 tokens, and nothing is lost. The agent knows where the page is if it needs it.

![Pick only what you need](images/pick-it-back.png)

**Pick:** when the date is needed, bring back just that sentence. Search tools and memory both work this way.

When the agent needs the date, it doesn't load the whole page back. It brings back "The bridge opened in 1937." That's about 20 tokens. Picking means bringing back the part that matters, not everything that was saved. Search tools (RAG) do this with documents. Memory does the same with things the agent saved about earlier work.

![Pay a little, only when you need it](images/pay-once-not-always.png)

Together, these two turn a big cost on every turn into a tiny one.

The top row carries the whole page on all six turns: 6 × 1,500 = 9,000 tokens. The bottom row writes the page down and picks back only the date: about 80 tokens in total. Writing it down lets you delay the cost. Picking lets you pay it in small pieces, only when it's useful. That's more than a hundred times less for the same answer.

---

## The size pair

![Shorten what you must keep](images/shorten-the-chat.png)

**Shorten:** a long chat holds only a few things that really matter. Swap it for a short summary and keep the last couple of messages.

The chat has grown to 6,000 tokens. What really matters fits in a summary of about 500: "Goal: essay on bridges. Sources found: 3. Decided: focus on the 1930s. Still to do: conclusion." The last 2 messages stay word for word, so the current back-and-forth isn't lost. The same works for tools. Keep the 3 useful fields from a result, not 2,500 tokens of raw data.

![Shortening can lose details](images/shortening-can-lose-things.png)

Be careful. A summary always leaves something out. Make sure it's not the part that matters.

The full chat says "use any source you like, but NOT Wikipedia, the teacher said so". The bad summary says only "Use any source." The warning is gone, so the agent uses Wikipedia, and it does so with confidence. Shortening always trades detail for space. Only cut what you can live without, and check that warnings and limits survive.

![Keep jobs apart](images/keep-jobs-apart.png)

**Keep apart:** don't build one giant window. Give each job its own clean window, and send back only the results.

The main agent hands out two jobs: finding sources and checking the facts. Each one runs in its own window. The source finder fills its window with search results, and the fact checker fills its own with whatever it checks. Neither sees the other's mess. When they finish, only short results come back to the main agent, not everything they read on the way.

![Shorten or split?](images/shorten-or-split.png)

If there's too much in one window, shorten it. If two jobs don't belong together, keep them apart.

People often mix these two up, so the picture gives a simple test. If the problem sounds like "There's too much stuff in here", shorten. Same job, fewer tokens. If it sounds like "These two jobs don't belong together", keep them apart. Different jobs, separate windows. Shortening works inside one window, and keeping apart works across windows.

---

## Choosing the right way

![Which one should you use?](images/which-way-to-use.png)

Start with the problem you see, and the right way follows from it.

Each problem points to one way:

- **Not needed now, but needed later:** write it down.
- **You saved it and need a piece back:** pick.
- **You must keep it, just not all of it:** shorten.
- **Two jobs are messing up each other's window:** keep apart.

The four problems don't overlap, and between them they cover almost every messy window. So when something goes wrong, name the problem first. The choice of way follows.

![Real agents mix all four together](images/all-four-together.png)

Real agents mix all four together. In this example, the window goes from about 108,000 tokens to about 17,000, and nothing useful is lost.

A coding agent is 12 turns in, with a 128,000-token window. Doing nothing, it holds 70k of tool results, 30k of chat, and a little more, for 108,000 tokens. Then all four ways work at once:

- **Keep apart:** the test run gets its own window, so 20k of logs becomes a 400-token result.
- **Write it down + pick:** old tool results go to files, and only the 2 files needed now come back, about 5k.
- **Shorten:** 30k of chat becomes a 2.5k summary plus the last 2 messages.

The result is about 17,000 tokens, six times smaller, with the same useful facts. The four ways aren't a menu where you pick one. They are four controls you turn together.

![A map for what comes next](images/map-of-the-series.png)

Most of the later topics in this series are just one of these four ways, applied to one part of the window.

The topics fall into three groups:

- **Write it down + pick:** search (RAG), embeddings, and long-term memory.
- **Shorten:** summaries, trimming old messages, and cutting tool output.
- **Keep apart:** helper agents, teams of agents, and separate windows.

Tools and tool servers touch all of them. Tool results get written down, picked, and shortened. Before using any of these ways, it helps to know what a broken window looks like. [Part 5](../05-when-context-goes-wrong/README.md) covers that.

---

## Summary

- **Write it down:** put it in a file or store until you need it.
- **Pick:** bring back only the part you need now.
- **Shorten:** keep the meaning, but use fewer tokens. Watch out for lost details.
- **Keep apart:** separate jobs get separate windows.
- Name the problem first, then choose the way.

---

**Previous:** [Part 3: Inside the Context Window](../03-inside-the-window/README.md) · **Next:** [Part 5: When Context Goes Wrong](../05-when-context-goes-wrong/README.md) · [All parts](../README.md)
