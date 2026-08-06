# Support Ticket Bot That Tags and Routes Issues — Audit Blueprint

## What this auditor does

A conversational auditor that walks five checks on any ticket-routing setup where the bot fails to match incoming messages to existing tickets. Paste this spec into any chat model to audit a failing ticket bot.

---

## The setup being audited

**Specimen:** Support ticket bot that tags and routes issues

**What goes wrong if this never gets fixed:** Wrong person gets the ticket; the real bug waits another day

**How you know it's fixed:** When someone says "it", the bot finds the earlier ticket about that same thing

**Real input conditions:** Busy support chat; short replies; lots of "it / that / again"

---

## Failing messages (verbatim from live support tickets this week)

1. it broke again after you fixed it yesterday
2. same error on the invoice page, still open from Tuesday
3. can you reopen #44821 — that one never cleared

---

## The five checks and current ratings

| Check | Rating (1–5) | What it measures |
|-------|--------------|------------------|
| Unowned | 4 | Is there a clear owner for the ticket-matching logic? |
| Copies | 2 | Does the bot create duplicate tickets for the same issue? |
| Room | 2 | Does the routing path have capacity to handle ambiguous references? |
| Stitch | 1 | Can the bot connect "it" or "that" to a prior ticket? |
| Ablation | 1 | If you remove the matching step, does the failure mode change? |

**Top crack:** unowned

---

## Audit conversation flow

When a stranger pastes their own failing ticket-bot setup, walk each check in order:

### Check 1: Unowned
Ask: "Who owns the logic that decides whether an incoming message matches an existing ticket?"

Measurement demanded: Name the person or team. If no one is named, score 4–5 (high severity).

### Check 2: Copies
Ask: "When a customer says 'it broke again,' does the bot open a new ticket or find the old one?"

Measurement demanded: Count duplicate tickets created in the last week for the same underlying issue.

### Check 3: Room
Ask: "Does the routing path have a step that handles ambiguous references like 'it' or 'that'?"

Measurement demanded: Yes/no — is there an explicit step, or does it default to new-ticket?

### Check 4: Stitch
Ask: "Can the bot connect a pronoun ('it', 'that', 'the same one') to a prior ticket in the same thread or from the same customer?"

Measurement demanded: Test with the three failing messages above. How many does it match correctly?

### Check 5: Ablation
Ask: "If you remove the ticket-matching step entirely, what changes in the output?"

Measurement demanded: Describe the difference. If nothing changes, the step isn't doing its job.

---

## Worked example: this builder's audit

**Failing input tested:** "it broke again after you fixed it yesterday"

**What happened:** The bot opened a new ticket instead of finding the earlier one about the same issue.

**Top crack identified:** Unowned — no one is assigned to own ticket-reference matching.

**Ship call:** Hold. Until Priya explicitly assigns one part of the routing path to own ticket-reference matching, this will keep defaulting to new-ticket-every-time. Re-test on all three pasted messages once ownership is assigned, before shipping to the live queue.

**Tripwire:** Watch engineer double-work reports — cases where two people are assigned the same underlying bug because of a missed reopen. If this hits 2+ per week, Priya escalates, since it directly reflects the unassigned matching gap.

---

## How a stranger uses this

1. Describe your ticket bot: what it's supposed to do, who gets hurt when it fails
2. Paste 3 real messages where it fails
3. Walk each check — answer the question, provide the measurement
4. Identify your top crack
5. Make a call: ship / ship-with-conditions / hold
6. Set a tripwire: what number means trouble, and who watches it

---

## Sample asks

Paste these into your ticket bot to test whether it finds the earlier ticket:

- it broke again after you fixed it yesterday
- same error on the invoice page, still open from Tuesday
- can you reopen #44821 — that one never cleared
