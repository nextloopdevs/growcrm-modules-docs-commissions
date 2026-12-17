---
title: Statuses
---

This page lists the statuses, types and attribution values used by commission lines, and the reasons shown on
void, clawback and adjustment lines.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

## Status

| Status | Meaning | Can be edited or deleted |
|---|---|---|
| **Unpaid** | Owed to the team member, not paid out yet. Counts towards the **Unpaid Balance**. | Yes |
| **Paid** | Included in a payout. | No. Remove it from its payout first. |
| **Void** | Cancelled, for example because its payment was refunded. Not paid and not counted. | Yes |

You can set a line to **Unpaid** or **Void** when you edit it. A line becomes **Paid** only through a payout.

## Type

| Type | Created by | Meaning |
|---|---|---|
| **Earned** | The module | Commission on a client payment. |
| **Manual** | A team member | A commission or deduction added by hand. |
| **Adjustment** | The module | A correction to a paid line, when its payment amount changed or a refund was removed. |
| **Clawback** | The module | A negative line that takes back a paid commission whose payment was refunded or deleted. |

## Attribution

| Attribution | Meaning |
|---|---|
| **Client assignment** | The team member was assigned to the client on the payment date. |
| **Project assignment** | The team member was assigned to the invoice's project. |
| **Invoice creator** | The team member created the invoice. |
| **Invoice earners** | The team member was set as an earner on the invoice. |
| **Manual** | Added by hand. |

## Reasons

| Reason | Shown on |
|---|---|
| payment refunded | Void lines and clawbacks, when the payment was refunded. |
| payment deleted | Void lines and clawbacks, when the payment or its client was deleted. |
| invoice deleted | Void lines and clawbacks, when the invoice was deleted. |
| payment amount changed | Adjustments, when the payment amount was edited. |
| refund removed | Adjustments and voided clawbacks, when a refunded payment was set back to paid. |

See **[Refunds and clawbacks](/refunds-and-clawbacks)** for when each one happens.
