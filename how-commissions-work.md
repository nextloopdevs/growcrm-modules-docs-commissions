---
title: How commissions work
---

This page explains how a commission is created when a client pays an invoice: who earns it, at what rate, and
how the amount is worked out.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

## Which payments earn commission

A payment earns commission automatically when:

- it is linked to an invoice (one-time or recurring, the same rules apply);
- it is dated on or after the **Commissions Start Date**; and
- at least one team member earns on it.

Commission is earned on payments received, not on invoices raised. A partly paid invoice earns commission on
each payment as it comes in.

The commission line is created as soon as the payment is saved, and is dated with the payment date. If a
payment is ever missed (for example, one added straight to the database), the background check that runs every
5 minutes picks it up.

## Who earns it

1. **Invoice earners.** If team members are set as earners on the invoice, they earn, and the attribution
   basis is ignored. See **[Invoice commissions](/invoice-commissions)**.
2. **Otherwise, the Attribution Basis** set in **[Settings](/settings)**:

| Attribution basis | Who earns |
|---|---|
| **Client assignment** | The team members assigned to the client on the payment date. See **[Client assignments](/client-assignments)**. |
| **Project assignment** | The team members assigned to the invoice's project when the payment is received. Invoices with no project earn nothing. |
| **Invoice creator** | The team member who created the invoice. |

Only team members can earn commission. Deleted team members are skipped. If nobody earns on a payment, no
commission is created. You can add one by hand. See **[Commissions](/commissions)**.

Each line records how it was attributed, in the **Attribution** column: **Client assignment**,
**Project assignment**, **Invoice creator**, **Invoice earners** or **Manual**.

## The rate

Each earner's rate is the first of these that is set:

1. The rate given to them on the invoice's earners.
2. Their own rate in **Settings → Commissions → Commission Rates**.
3. The **Default Commission Rate**.

The rate is saved on the line. Changing a rate later does not change existing commissions.

## The amount

**1. The commission base.**

| Commission Based On | Base |
|---|---|
| **Payment amount, including tax** | The payment amount. |
| **Payment amount, excluding tax** | The payment's share of the invoice before tax. For example, a $110 payment on an invoice of $100 plus $10 tax has a base of $100. |

**2. The amount for each earner.**

| Multiple Earners | Amount |
|---|---|
| **Split the commission equally** | Base × rate ÷ the number of earners. |
| **Each earns their full rate** | Base × rate. |

Amounts are rounded to 2 decimals. An earner whose amount works out to zero gets no line.

### Example

A client pays $110 on an invoice of $100 plus $10 tax. Two team members are assigned to the client: Faith with
a rate of 12%, and Steven with no rate of his own (the default is 10%).

| Settings | Faith | Steven |
|---|---|---|
| Split equally, excluding tax (base $100) | $6.00 | $5.00 |
| Each full rate, including tax (base $110) | $13.20 | $11.00 |

## What does not change commissions

Commissions are a record of what was earned when the payment was received. These changes only affect future
payments:

- changing the invoice's client or project;
- adding, editing or ending client assignments, or changing project members;
- changing rates or settings.

Changes to the payment itself do update its commissions. See **[Refunds and clawbacks](/refunds-and-clawbacks)**.
