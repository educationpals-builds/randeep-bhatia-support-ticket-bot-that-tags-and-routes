# Support ticket bot that tags and routes issues

## Audit Charter

This audit examines a support ticket bot that tags and routes issues. The bot currently fails when customers use pronouns like "it" or reference previous tickets—it opens new tickets instead of finding existing ones.

---

## Specimen

**What tool is broken?**  
Support ticket bot that tags and routes issues

**What goes wrong if this never gets fixed?**  
Wrong person gets the ticket; the real bug waits another day

**How will you know it is fixed?**  
When someone says "it", the bot finds the earlier ticket about that same thing

---

## Real Inputs

**What the real inputs look like:**  
Busy support chat; short replies; lots of "it / that / again"

**Three real messages where it fails:**

```
it broke again after you fixed it yesterday
same error on the invoice page, still open from Tuesday
can you reopen #44821 — that one never cleared
```

**Where those sentences came from:**  
Live support tickets from this week

---

## Five-Check Ratings

| Check | Score |
|-------|-------|
| Unowned | 4 |
| Copies | 2 |
| Room | 2 |
| Stitch | 1 |
| Ablation | 1 |

---

## Deciding Check

**Which check decides:** unowned

The highest-scoring failure is the **unowned** check. No part of the routing path currently owns ticket-reference matching, so the bot defaults to creating a new ticket every time it encounters a pronoun or reference.

---

## Severity Story

*No severity story was provided for this audit.*

---

## Ship Call

**Hold.** Until Priya explicitly assigns one part of the routing path to own ticket-reference matching, this will keep defaulting to new-ticket-every-time. Re-test on all three pasted messages once ownership is assigned, before shipping to the live queue.

---

## Tripwire

Watch engineer double-work reports — cases where two people are assigned the same underlying bug because of a missed reopen. If this hits 2+ per week, Priya escalates, since it directly reflects the unassigned matching gap.

---

## Summary

This support ticket bot cannot ship until the unowned routing gap is addressed. Priya must assign ownership of ticket-reference matching. The danger line is 2+ engineer double-work reports per week. Once ownership is assigned, re-test against all three pasted messages before releasing to the live queue.