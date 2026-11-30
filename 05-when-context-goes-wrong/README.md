# When Context Goes Wrong

Four ways a context window can fail, shown with pictures.

![Cover](images/cover.png)

*Part 5 · [All parts](../README.md)*

---

## The big idea

AI agents often fail when there's still plenty of room in the window. The problem isn't space. Something bad got into the window. There are four kinds of bad, and each one has its own fix.

---

## It's not about space

![Failing with room left](images/fails-with-room-left.png)

One bad piece in the window is enough. The agent doesn't say "I don't know." It confidently goes the wrong way.

![Four ways a window goes bad](images/four-ways-it-fails.png)

These are the four problems. If you mix them up, you'll use the wrong fix.

![A bigger window won't save you](images/bigger-window-wont-help.png)

A bigger window doesn't help. It just gives the bad pieces more room to pile up.

---

## 1. Poisoning

![Poisoning](images/poisoning.png)

The agent makes up a function that doesn't exist. Then, turn after turn, it keeps building on it. The AI trusts its own earlier words.

![Fixing poisoning](images/poisoning-fix.png)

The wrong fact has to leave the window. Remove it, or start fresh in a new window.

---

## 2. Distraction

![Distraction](images/distraction.png)

Every fact is correct. But there's so much history that the AI copies its past tries instead of thinking.

![Short vs. long history](images/short-vs-long-history.png)

With little history, the AI uses what it knows. With lots of it, the AI gets stuck in a loop.

![Fixing distraction](images/distraction-fix.png)

Swap the long history for a short note, or hand the job to a helper with a clean window.

---

## 3. Confusion

![Confusion](images/confusion.png)

A tool that has nothing to do with the task is in the window anyway. Because it's there, the agent uses it.

![Fixing confusion](images/confusion-fix.png)

Extra stuff isn't harmless. Only include what this task actually needs.

---

## 4. Clash

![Clash](images/clash.png)

Two instructions in the window disagree. Both look valid, so the AI mixes them, switches back and forth, or ignores one.

![Fixing clash](images/clash-fix.png)

Sort out disagreements before they get into the window. Remove old rules, remove repeats, and decide which source wins.

---

## They usually come together

![One mistake can set off all four](images/one-mistake-causes-all-four.png)

In real agents, one made-up fact can lead to all four problems. Find the first bad piece and fix that. The rest often clear up on their own.

![The usual reactions don't work](images/bigger-or-smarter-wont-fix.png)

A bigger window or a smarter model won't fix it. Cleaning up the context will.

---

## Spot it, then fix it

![Match the sign to the fix](images/match-sign-to-fix.png)

You won't get a label telling you what went wrong. Look at the kind of mistake, and it points you to the problem and the fix.

![The four ways are four defenses](images/ways-are-defenses.png)

The four ways from Part 4 are really four defenses, one for each kind of failure.

---

## Summary

- **Poisoning:** a wrong fact gets reused. Remove it, or start fresh.
- **Distraction:** too much history. Shorten it, or use a helper.
- **Confusion:** extra stuff steers the answer. Pick only what's needed.
- **Clash:** two things disagree. Clean up old rules and set an order.
- Fix the first bad piece, and the others often go away.

---

**Previous:** [Part 4: Four Ways to Manage the Window](../04-four-ways-to-manage/README.md) · [All parts](../README.md)
