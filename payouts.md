---
title: Payouts
---

A payout records that you paid a team member their commission. Recording a payout marks the chosen lines as
**Paid**. The team member can be emailed a summary.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

The module doesn't send money. Pay the team member the usual way, then record the payout here.

Go to **Commissions → Payouts**.

## Stats

Click the **Quick Stats** button to show or hide the stats panels. They show the total paid out **This Month**,
**Last Month**, **This Year** and **Last Year**, by payout date.

## The list

| Column | Shows |
|---|---|
| **Date** | The payout date. |
| **Team Member** | Who was paid. |
| **Lines** | The number of commission lines in the payout. |
| **Payment Method** | How they were paid, for example "Bank transfer". |
| **Reference / Transaction ID** | Your payment reference. |
| **Amount** | The payout total. |
| **Action** | **Payout Details**, **Edit** and **Delete**. |

**Search** finds payouts by reference, payment method or team member. Click **Filter** to filter by
**Period**, **Team Member** and **Payment Method**.

## Recording a payout

1. Click the **+** button at the top of the page. It opens the **Record Payout** form. Team members with the
   `Manage` level see this button.
2. Choose the **Team Member**. Only team members with unpaid lines are listed.
3. The team member's unpaid lines appear, all ticked, with the **Payout Total**. Untick any line you don't
   want to pay now. It stays unpaid and carries forward to the next payout.
4. Fill in the details:

| Field | Required | Notes |
|---|---|---|
| **Date** | Yes | The date you paid. |
| **Payment Method** | No | For example "Bank transfer". |
| **Reference / Transaction ID** | No | Your payment reference. |
| **Notes** | No | Shown in the payout details. |
| **Email the team member** | No | Ticked by default. Sends the payout summary email. See **[Emails](/emails)**. |

5. Click **Submit**.

The ticked lines become **Paid** and are linked to the payout. The payout amount is the total of the ticked
lines.

### The total can't be below zero

Clawbacks are negative lines, so they reduce the total. If the total would be less than zero, you'll see
"The payout total cannot be less than zero". Untick some clawback lines: they carry forward to the next
payout. A total of exactly zero is allowed, for example when clawbacks cancel out what is owed.

At least one line must be ticked.

## Payout details

Click **Payout Details** to see the payout: **Team Member**, **Date**, **Amount**, **Payment Method**,
**Reference / Transaction ID** and **Notes**, the lines in the payout, and the **Clawbacks deducted**.

Paid lines on the **[Commissions](/commissions)** page link to their payout in the same way.

## Editing a payout

Click **Edit**. The lines in the payout are ticked. The team member's other unpaid lines are listed unticked.

- Untick a line to take it out of the payout. It becomes **Unpaid** again.
- Tick an unpaid line to add it.
- Change the **Date**, **Payment Method**, **Reference / Transaction ID** or **Notes**.

The team member can't be changed. The same rules apply: at least one line, and the total can't be below zero.
No email is sent when a payout is edited.

## Deleting a payout

Team members with the `Admin` level can delete a payout. Click **Delete** and confirm. All the lines in the
payout become **Unpaid** again.

## Exporting

Click **Export Payouts**, tick the fields you want and click **Export**. The export includes the payouts that
match the current filters. The fields are **Date**, **Team Member**, **Amount**, **Lines**, **Payment Method**,
**Reference / Transaction ID** and **Notes**.
