# Support Ticket Bot Audit — Five-Check Prompt Pack

Five standalone prompts for auditing a support ticket bot that tags and routes issues. Each prompt walks one check and ends with the measurement it demands. Use any chat model.

---

## Check 1: Unowned

**Prompt:**

I'm auditing a support ticket bot that tags and routes issues. The bot is supposed to find earlier tickets when a customer references something with pronouns like "it" or "that" or "again."

Here are three real failing messages from this week's live support tickets:

1. "it broke again after you fixed it yesterday"
2. "same error on the invoice page, still open from Tuesday"
3. "can you reopen #44821 — that one never cleared"

**Check: Unowned**
Is there a named owner responsible for the ticket-reference matching logic? Or does this piece of the routing path have no one explicitly assigned to maintain it?

Walk through each of the three messages above. For each one, identify:
- What reference the customer is making (pronoun, ticket number, time reference)
- Who in the current setup is responsible for ensuring the bot resolves that reference to an existing ticket
- If no one is assigned, note that explicitly

**Measurement demanded:** Name the person or role currently assigned to own ticket-reference matching, or confirm that no one is assigned. If unassigned, state "unowned" with the specific gap (e.g., "no owner for pronoun resolution" or "no owner for ticket-number lookup").

---

## Check 2: Copies

**Prompt:**

I'm auditing a support ticket bot that tags and routes issues. The bot should find earlier tickets when a customer says "it" or references a previous issue, but it keeps opening new tickets instead.

Here are three real failing messages from this week's live support tickets:

1. "it broke again after you fixed it yesterday"
2. "same error on the invoice page, still open from Tuesday"
3. "can you reopen #44821 — that one never cleared"

**Check: Copies**
Does the bot create duplicate tickets when it should be linking to or reopening an existing one?

For each of the three messages:
- Identify what existing ticket the customer is referencing
- Determine whether the bot would create a new ticket or find the old one
- If it creates a new ticket, that's a copy — note it

**Measurement demanded:** Count how many of these three messages would result in a duplicate ticket being created instead of the existing ticket being found or reopened. Report as X/3 copies created.

---

## Check 3: Room

**Prompt:**

I'm auditing a support ticket bot that tags and routes issues. The environment is a busy support chat with short replies and lots of "it / that / again" language.

Here are three real failing messages from this week's live support tickets:

1. "it broke again after you fixed it yesterday"
2. "same error on the invoice page, still open from Tuesday"
3. "can you reopen #44821 — that one never cleared"

**Check: Room**
Does the bot have enough context to resolve these references? Is there room in the current setup for the bot to look up prior tickets, or is it operating without access to ticket history?

For each message:
- What context would the bot need to resolve the reference correctly?
- Does the current setup provide that context (ticket history, conversation history, ticket numbers)?
- If not, what's missing?

**Measurement demanded:** List the specific context sources the bot would need access to (e.g., "last 7 days of tickets for this customer," "ticket #44821 lookup," "conversation history from yesterday"). For each, state whether the bot currently has access: yes/no.

---

## Check 4: Stitch

**Prompt:**

I'm auditing a support ticket bot that tags and routes issues. The standard for success is: when someone says "it", the bot finds the earlier ticket about that same thing.

Here are three real failing messages from this week's live support tickets:

1. "it broke again after you fixed it yesterday"
2. "same error on the invoice page, still open from Tuesday"
3. "can you reopen #44821 — that one never cleared"

**Check: Stitch**
Does the bot connect the current message to the prior ticket, or does each message get treated as isolated?

For each message:
- What "stitch" would need to happen (linking "it" to a prior ticket, recognizing "still open from Tuesday," parsing "#44821")?
- Does the bot attempt this stitch?
- If it fails, where does the stitch break?

**Measurement demanded:** For each of the three messages, state whether the bot attempts to stitch to a prior ticket (yes/no) and whether that stitch succeeds (yes/no). Report as: Message 1: attempted [yes/no], succeeded [yes/no]. Repeat for all three.

---

## Check 5: Ablation

**Prompt:**

I'm auditing a support ticket bot that tags and routes issues. The bot is failing to find earlier tickets when customers use references like "it," "that," or ticket numbers.

Here are three real failing messages from this week's live support tickets:

1. "it broke again after you fixed it yesterday"
2. "same error on the invoice page, still open from Tuesday"
3. "can you reopen #44821 — that one never cleared"

**Check: Ablation**
If we removed the ticket-reference matching entirely, would the bot's behavior change? Or is it already behaving as if that feature doesn't exist?

For each message:
- What would the bot do with ticket-reference matching working correctly?
- What does the bot actually do now?
- Is there any difference, or is the feature effectively ablated already?

**Measurement demanded:** For each of the three messages, state the expected behavior vs. actual behavior. Then answer: Is the ticket-reference matching feature functionally present or functionally absent? Report as "present" or "ablated" for each message type (pronoun reference, date reference, ticket number reference).

---

## Sample asks

Paste these real failing messages to test any ticket bot audit:

- it broke again after you fixed it yesterday
- same error on the invoice page, still open from Tuesday
- can you reopen #44821 — that one never cleared

---

## Worked example: Audit findings

**Setup audited:** Support ticket bot that tags and routes issues

**Check ratings:**
- Unowned: 4 (critical gap)
- Copies: 2
- Room: 2
- Stitch: 1
- Ablation: 1

**Top crack:** Unowned

**Ship call:** Hold. Until Priya explicitly assigns one part of the routing path to own ticket-reference matching, this will keep defaulting to new-ticket-every-time. Re-test on all three pasted messages once ownership is assigned, before shipping to the live queue.

**Tripwire:** Watch engineer double-work reports — cases where two people are assigned the same underlying bug because of a missed reopen. If this hits 2+ per week, Priya escalates, since it directly reflects the unassigned matching gap.
