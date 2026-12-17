---
title: Getting started
---

The Commissions module tracks and pays sales commissions for your team. When a client pays an invoice, the
team member who earned the sale gets a commission automatically. You choose who earns it: the team member
assigned to the client, the members of the invoice's project, or the person who created the invoice. You can
also add commissions and deductions by hand, record payouts, email each team member a payout summary, and
see reports on team performance.

## Requirements

- **The CRM's scheduled tasks (cron job) must be running.** Commissions are created as soon as a payment is
  saved. A background check also runs every 5 minutes to catch any payment change that was missed, and payout
  emails are sent through the CRM's email queue.
- **Email** set up in the CRM, to email payout summaries.

## Where to find it

| Who | Where | What |
|---|---|---|
| Team members | **Commissions → Commissions** (main menu) | Every commission line, with stats, filters, manual commissions and export. See **[Commissions](/commissions)**. |
| Team members | **Commissions → Payouts** | Payouts to team members. See **[Payouts](/payouts)**. |
| Team members | **Commissions → Client Assignments** | Which team members are assigned to which clients. See **[Client assignments](/client-assignments)**. |
| Team members | **Commissions → Reports** | Team performance, monthly trend, by client and by project. See **[Reports](/reports)**. |
| Team members | An invoice's page | The invoice's commissions and its earners. See **[Invoice commissions](/invoice-commissions)**. |
| Team members | A client's page → **Financial → Commission Assignments** | The client's assigned team members. |
| Any team member with commissions | **Commissions → My Commissions** and **My Payouts** | Their own commissions and payouts, read only. See **[My commissions](/my-commissions)**. |
| Administrators | **Settings → Commissions** | **General**, **Commission Rates** and **Email Template**. See **[Settings](/settings)**. |

## How it works

1. **Set up.** Choose the **Attribution Basis** (who earns), the **Default Commission Rate** and the other
   rules in **[Settings](/settings)**. Optionally give team members their own rates.
2. **Payments.** When a client pays an invoice, each team member who earned the sale gets an **Earned**
   commission line, marked **Unpaid**. See **[How commissions work](/how-commissions-work)**.
3. **Changes.** If the payment is refunded, edited or deleted, its commissions are adjusted automatically.
   See **[Refunds and clawbacks](/refunds-and-clawbacks)**.
4. **Payouts.** When you pay a team member, record a payout. Their unpaid lines are marked **Paid**, and they
   can be emailed a summary. See **[Payouts](/payouts)**.

## Key concepts

| Term | Meaning |
|---|---|
| **Commission line** | One amount owed to one team member. A payment shared by two team members creates two lines. |
| **Attribution basis** | The rule that decides who earns commission on a payment: client assignment, project assignment or invoice creator. |
| **Invoice earners** | Team members chosen on a single invoice. They replace the attribution basis for that invoice. |
| **Commission base** | The part of the payment that commission is worked out on: the payment excluding or including tax. |
| **Clawback** | A negative line that takes back a commission that was already paid out, when its payment is refunded or deleted. |
| **Payout** | A record that you paid a team member. It marks their lines as paid. |
| **Unpaid balance** | The total of a team member's unpaid lines, clawbacks included. |

## Permissions

Access for team members is set per role in **Settings → User Roles**, under the role's module
permissions. The Commissions module has four levels:

| Level | What the team member can do |
|---|---|
| `None` | No access to the team pages. They still see **My Commissions** and **My Payouts** if they have commissions of their own. |
| `View` | See all commissions, payouts, client assignments, reports and the invoice commissions panel, and export. |
| `Manage` | Everything in `View`, plus add and edit commissions, invoice earners, client assignments and payouts. |
| `Admin` | Everything in `Manage`, plus delete commissions, payouts and client assignments, and **Settings → Commissions**. |

Any team member who has at least one commission line sees **My Commissions** and **My Payouts**, whatever
their role's level. Clients never see commissions.

## Uninstalling

Uninstalling the module deletes all commissions, payouts, client assignments, invoice earners, rates and
module settings, and any payout emails still waiting to be sent.

Invoices and payments are not changed in any way.

## What is not included

The module does not pay team members: a payout is a record of a payment you made outside the CRM.
Commissions are not created for invoices raised, only for payments received. Payments made before the
**Commissions Start Date** do not earn commission automatically. There are no tiered or target-based rates.

## Next steps

- **[Settings](/settings)**: who earns, rates, tax and clawbacks.
- **[How commissions work](/how-commissions-work)**: how each commission is worked out.
- **[Commissions](/commissions)**: the commissions list and manual commissions.
- **[Payouts](/payouts)**: paying team members.
