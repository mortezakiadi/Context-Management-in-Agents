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

The bar shows a window that is far from full. Part of it is used, and a lot of it is empty space. One small piece in the used part is marked "bad", and that is enough to break the run. The failure often comes on a task the agent handled fine a few turns earlier. The agent heads the wrong way, sounds sure, and won't turn back. The trouble is never the empty space. It's what is sitting in the used space.

![Four ways a window goes bad](images/four-ways-it-fails.png)

These are the four problems. If you mix them up, you'll use the wrong fix.

The four are:

1. **Poisoning:** a wrong fact that keeps getting reused.
2. **Distraction:** too much history, so the AI stops thinking.
3. **Confusion:** things that don't belong steer the answer.
4. **Clash:** two parts of the window disagree.

They aren't four versions of one problem. Each has its own cause, its own warning sign, and its own fix. The rest of this part follows a coding agent working on a small web app, one problem at a time.

![A bigger window won't save you](images/bigger-window-wont-help.png)

A bigger window doesn't help. It just gives the bad pieces more room to pile up.

All four problems can happen in a window that's only half full. Moving from the small window to the bigger one adds room, and that extra room fills with more pieces the AI reads again on every turn. So a bigger window often makes these problems worse. A useful way to see it: what matters isn't how big the desk is, but what's lying on it.

---

## 1. Poisoning

![Poisoning](images/poisoning.png)

The agent makes up a function that doesn't exist. Then, turn after turn, it keeps building on it. The AI trusts its own earlier words.

Follow the turns:

- **Turn 3:** the agent says "I'll call cart.applyCouponNow()". That function doesn't exist.
- **Turn 4:** it writes a test for that function.
- **Turn 5:** it changes an import to match it.
- **Turn 6:** it explains why that function is the right choice.

The real function is cart.addDiscount(). But the made-up name is in the window now, and to the model anything in the window looks as true as its own rules. Models make small mistakes all the time. Poisoning is when a mistake becomes something the agent builds on. Each turn adds another reference to it, so the mistake gets harder to undo.

![Fixing poisoning](images/poisoning-fix.png)

The wrong fact has to leave the window. Remove it, or start fresh in a new window.

- **Sign:** a confident answer built on something false. It argues back when you correct it.
- **Fix:** remove the bad piece from the context, or start the retry in a fresh window.
- **Prevent:** save checked facts in a file or store and pick them back in. They're harder to poison than a running chat, where every mistake stays in view.

Your correction is just one more line in the window. The wrong fact, repeated four times, can still outvote it. That's why a smarter model won't help on its own. The bad piece has to go.

---

## 2. Distraction

![Distraction](images/distraction.png)

Every fact is correct. But there's so much history that the AI copies its past tries instead of thinking.

The log reads "Turn 1: tried a small change... still broken", and the same line repeats through turn 9 and for 30 more turns. Nothing in it is false. By the end, the window is full of a record of trying and failing. The model reads all of it, and the most likely next step, given that history, is "Let me try another small change...". It's stuck in a groove. The history pulls it away from what it knows instead of letting it step back and think about the bug fresh.

![Short vs. long history](images/short-vs-long-history.png)

With little history, the AI uses what it knows. With lots of it, the AI gets stuck in a loop.

Both sides use the same AI. With a short history, it thinks fresh and tries a new idea. With a long history, it loops on the same failed idea. Distraction is a problem of amount, not of wrong facts. The signs are repeating itself, going in circles, and answers that each look like a copy of the last.

![Fixing distraction](images/distraction-fix.png)

Swap the long history for a short note, or hand the job to a helper with a clean window.

The 40 turns of failed tries get replaced by one short note: "Already ruled out: the cache, the timeout, and the login check." Or the job goes to a helper agent that starts with a clean window. Either way, you're not adding facts. You're taking away the pile that was pulling the AI off course. These are the shorten and keep apart ways from [Part 4](../04-four-ways-to-manage/README.md).

---

## 3. Confusion

![Confusion](images/confusion.png)

A tool that has nothing to do with the task is in the window anyway. Because it's there, the agent uses it.

The task is "rename the variables in utils.py". The window also holds a tool called post_to_team_chat, with an inviting description: "Share updates with your whole team!" The task doesn't need it. The agent renames the variables, and then it posts a message to the team. Nobody asked for that. The tool wasn't wrong, and it didn't fill the window. Just being there was enough to push the AI off track.

![Fixing confusion](images/confusion-fix.png)

Extra stuff isn't harmless. Only include what this task actually needs.

On the left, 30 tools are sent. On the right, only the 2 the task needs.

- **Sign:** the AI does extra things nobody asked for, or picks a wrong tool that looks likely.
- **Fix:** pick carefully. Send only the tools, rules, and search results this task needs.

Picking isn't only about finding the right things. It's also about keeping out everything else.

---

## 4. Clash

![Clash](images/clash.png)

Two instructions in the window disagree. Both look valid, so the AI mixes them, switches back and forth, or ignores one.

On turn 2 you said "Use double quotes for strings." On turn 9, a piece of the style guide arrived that says "Always use single quotes." Both lines are now in the window, and to the model they carry the same weight. So it does something unsatisfying. Half the file uses each style, or the agent switches between turns, or one rule is quietly ignored. There's no made-up fact to catch here. Both lines look perfectly valid, which makes clash hard to spot.

![Fixing clash](images/clash-fix.png)

Sort out disagreements before they get into the window. Remove old rules, remove repeats, and decide which source wins.

The fix happens before the window is built:

1. **Remove old rules:** when a rule changes, delete the old version.
2. **Remove repeats:** don't send the same search result twice.
3. **Set an order:** decide which source wins when two disagree.

The example order is system rules first, then the style guide and docs, then the chat. With an order in place, the model has a way to settle the conflict. Without one, a window that disagrees with itself gives answers that disagree with themselves.

---

## They usually come together

![One mistake can set off all four](images/one-mistake-causes-all-four.png)

In real agents, one made-up fact can lead to all four problems. Find the first bad piece and fix that. The rest often clear up on their own.

The timeline shows one run going wrong step by step:

- **Turn 3, poisoning:** the agent makes up cart.applyCouponNow().
- **Turns 4 to 12, distraction:** it spends many turns building around the made-up function, and the window fills with that work.
- **Turn 14, confusion:** a search pulls in a chat tool nobody needs.
- **Turn 18, clash:** the style guide disagrees with your quote rule.

So when you see several problems at once, don't treat them as several bugs. Go back to the earliest one, often a single wrong or out-of-date piece, and fix that.

![The usual reactions don't work](images/bigger-or-smarter-wont-fix.png)

A bigger window or a smarter model won't fix it. Cleaning up the context will.

The two usual reactions are "Get a bigger window" and "Get a smarter model". A bigger window just gives the mess more room to grow. A smarter model still reads the bad piece, and it still trusts it. Both leave the bad piece in the window. What works is cleaning up the context at the right place.

---

## Spot it, then fix it

![Match the sign to the fix](images/match-sign-to-fix.png)

You won't get a label telling you what went wrong. Look at the kind of mistake, and it points you to the problem and the fix.

Read each row from what you see to what to do:

- **A false idea it won't let go of** is poisoning. Use a fresh window, or save checked facts.
- **Loops and repeats itself** is distraction. Shorten the history, or use a helper.
- **Does an extra thing nobody asked for** is confusion. Pick only what's needed.
- **Contradicts itself** is clash. Remove old rules and set an order.

In a real run you see a bad answer and a fairly full window. You work backwards from the shape of the mistake.

![The four ways are four defenses](images/ways-are-defenses.png)

The four ways from Part 4 are really four defenses, one for each kind of failure.

Each way protects against a specific failure:

- **Write it down + keep apart** stop poisoning from spreading.
- **Shorten + keep apart** hold off distraction.
- **Pick** fights confusion.
- **Cleaning up old rules** prevents clash.

If the window never went bad, you could put everything into it. It goes bad in these four ways, so the next step is to measure what's in your own window. Then you can spot trouble early, before the answers bend.

---

## Summary

- **Poisoning:** a wrong fact gets reused. Remove it, or start fresh.
- **Distraction:** too much history. Shorten it, or use a helper.
- **Confusion:** extra stuff steers the answer. Pick only what's needed.
- **Clash:** two things disagree. Clean up old rules and set an order.
- Fix the first bad piece, and the others often go away.

---

**Previous:** [Part 4: Four Ways to Manage the Window](../04-four-ways-to-manage/README.md) · [All parts](../README.md)
