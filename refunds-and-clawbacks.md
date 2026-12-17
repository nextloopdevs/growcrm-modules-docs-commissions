---
title: Refunds and clawbacks
---

When a payment that earned commission is refunded, edited or deleted, its commissions are updated
automatically. This page explains what happens in each case.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

## Refunded or deleted payments

This applies when a payment is marked as refunded, deleted, or removed because its invoice or client was
deleted. It also applies when an invoice is cancelled with its payments refunded.

| The commission line was | What happens |
|---|---|
| **Unpaid** | The line becomes **Void**, with the reason (for example "payment refunded"). |
| **Paid** (in a payout) | With **Clawback** enabled, a negative **Clawback** line is added for the same amount, marked **Unpaid**. It is deducted from the team member's next payout. With **Clawback** disabled, nothing happens and the team member keeps the commission. |

A line is only reversed once. Manual commissions are never changed automatically.

The reasons shown are: "payment refunded", "payment deleted" and "invoice deleted".

## Refund removed

When a refunded payment is set back to paid:

- lines that were made **Void** by the refund become **Unpaid** again;
- clawback lines that have not been paid out yet become **Void**;
- clawback lines that were already deducted in a payout get a positive **Adjustment** line, so the team
  member gets the amount back. The reason is "refund removed".

## Payment amount changed

When the amount of a payment is edited:

| The commission line was | What happens |
|---|---|
| **Unpaid** | The amount is recalculated for the new payment amount. |
| **Paid** | An **Adjustment** line is added for the difference, with the reason "payment amount changed". A negative adjustment (the payment went down) is only added when **Clawback** is enabled. |

A line whose amount you changed by hand is never recalculated. It is still reversed if its payment is refunded
or deleted.

## Clawbacks and payouts

Clawback and adjustment lines are dated the day they were created. They appear in the team member's unpaid
lines and are ticked by default when you record their next payout. A payout total can't be less than zero. If
the clawbacks are larger than what is owed, untick some of them: they stay unpaid and carry forward to the
following payout. See **[Payouts](/payouts)**.

## Credit notes

Credit notes don't change commissions. A credit note reduces what the client still owes, so it reduces future
payments, and so future commissions.
