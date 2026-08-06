# The Five-Check Method

This file explains the audit framework used to evaluate whether a setup's checks actually split the work. The acronym **PRISM** captures the five principles.

---

## P — Partition the Space

Every incoming signal must land in exactly one bucket. If two checks can both claim the same input, you have overlap. If an input falls through with no check claiming it, you have a gap.

For a ticket bot handling messages like "it broke again," the space includes: new issues, reopens, follow-ups, and duplicates. Each must have one owner.

---

## R — Run in Parallel

Checks should be able to fire independently. If check B can only run after check A finishes, you've created a bottleneck. Parallel checks let you isolate failures and test each path on its own.

When routing support tickets, tagging and reference-matching should not block each other.

---

## I — Individuate the Pattern

Each check must recognize a distinct pattern. If two checks look for the same signal, one is redundant. If a check tries to catch everything, it catches nothing well.

A ticket bot needs separate patterns for: explicit ticket numbers (#44821), temporal references ("from Tuesday"), and pronoun references ("it," "that," "again").

---

## S — Stitch the Spectra

After checks fire, their outputs must combine into a single decision. If outputs conflict and there's no tiebreaker, the system stalls or defaults unpredictably.

When a message like "same error on the invoice page, still open from Tuesday" triggers both a topic match and a time reference, the stitching logic decides which ticket to surface.

---

## M — Map What Each Head Sees

You must be able to trace what each check actually saw and why it fired (or didn't). Without this map, debugging is guesswork.

For the ticket bot, this means logging: what the reference-matcher saw, what the tagger saw, and why the router picked "new ticket" over "reopen."

---

## The Anti-Pattern: Collapse to Monochrome

When all checks funnel into a single undifferentiated action — like always opening a new ticket regardless of context — you've collapsed to monochrome. The checks exist on paper but produce no split in practice.

This is exactly what happens when no part of the routing path owns ticket-reference matching: every message defaults to new-ticket-every-time, and the real bug waits another day.

---

*Use these five principles to audit any setup where checks are supposed to split work but might not be doing so.*
