# Verify: Support ticket bot that tags and routes issues

This verification confirms the audit tool surfaces the deciding-check finding and demands a numeric measurement for it.

## Stranger verification steps

A stranger with their own failing ticket-routing setup runs `/play` and provides:

1. **Their specimen** — the bot or workflow that tags and routes support tickets
2. **Three real failing messages** — messy customer inputs where the bot misbehaves (like the builder's examples: "it broke again after you fixed it yesterday", "same error on the invoice page, still open from Tuesday", "can you reopen #44821 — that one never cleared")
3. **What goes wrong** — who gets the wrong ticket, what waits

## What the tool must surface

The audit walks all five checks. For this builder's specimen, the deciding check is **unowned** — no part of the routing path owns ticket-reference matching.

The tool must:

- [ ] Surface the deciding-check finding for the stranger's setup
- [ ] Name the measurement that would confirm that finding
- [ ] Return a call (ship / ship-with-conditions / hold) with an owner on any condition
- [ ] Return an alarm with a number, a danger line, and a watcher

## Numeric measurement requirement

The tool must demand a specific number for the tripwire — not "keep an eye on it."

For this builder's audit, the measurement is:

> Watch engineer double-work reports — cases where two people are assigned the same underlying bug because of a missed reopen. If this hits 2+ per week, Priya escalates, since it directly reflects the unassigned matching gap.

A stranger's audit must produce an equivalent: a metric, a danger threshold, and a named watcher.

## Test cases from the builder's audit

Run these three messages through the stranger's setup to confirm the tool catches the same class of failure:

```
it broke again after you fixed it yesterday
same error on the invoice page, still open from Tuesday
can you reopen #44821 — that one never cleared
```

The tool should identify whether the stranger's bot finds the earlier ticket when someone says "it" — or defaults to opening a new one.

## Pass criteria

Verification passes when:

1. The tool walks all five checks for the stranger's specimen
2. The deciding-check finding names a measurement that would confirm it
3. The call includes an owner on any condition
4. The tripwire includes a number, a danger line, and a watcher
