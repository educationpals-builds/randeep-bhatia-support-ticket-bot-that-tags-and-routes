# Support ticket bot that tags and routes issues

## The problem

Your ticket bot tags the wrong issue when a customer says "it broke again". The bot opens a new ticket instead of finding the old one.

**What breaks when this stays broken:** Wrong person gets the ticket; the real bug waits another day.

---

## Verdict: Hold

Hold. Until Priya explicitly assigns one part of the routing path to own ticket-reference matching, this will keep defaulting to new-ticket-every-time. Re-test on all three pasted messages once ownership is assigned, before shipping to the live queue.

---

## Tripwire

Watch engineer double-work reports — cases where two people are assigned the same underlying bug because of a missed reopen. If this hits 2+ per week, Priya escalates, since it directly reflects the unassigned matching gap.

---

## What "fixed" looks like

When someone says "it", the bot finds the earlier ticket about that same thing.

---

## One-paste rebuild

To run the full audit or apply this discipline to another failing setup:

```
See charter.md for the complete audit:
- The specimen and standard
- Three real failing messages from live support tickets
- All five check ratings
- The deciding check (unowned)
- The call and tripwire with owner

See METHOD.md for the five-check framework.
See VERIFY.md to confirm the tool catches the deciding check.
```

---

## How this works for a stranger

A stranger describes their own failing ticket bot (or similar routing setup), pastes a few real messages where it misfires, and this auditor walks five checks conversationally. Each finding names the measurement that would confirm it. The result: a scored audit with a call, an owner on any condition, and an alarm with a number, a danger line, and a watcher.

The builder's own audit — this support ticket bot — is the worked example, so a stranger gets the same discipline applied to their own failing setup.

<!-- educationpals-build-verified -->
