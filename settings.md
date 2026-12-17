---
title: Settings
---

The Commissions settings decide who earns commission on a payment, how much they earn, and what happens when a
payment is refunded. Only team members with the `Admin` level can change them.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

Go to **Settings → Commissions**. There are three pages: **General**, **Commission Rates** and **Email
Template**.

Settings only affect payments received after you save them. Commissions that already exist are never
recalculated when you change a setting.

## General

### Attribution

| Setting | Options | Default | What it does |
|---|---|---|---|
| **Attribution Basis** | **Client assignment**, **Project assignment**, **Invoice creator** | **Invoice creator** | Which team members earn commission when an invoice payment is received. See **[How commissions work](/how-commissions-work)**. |
| **Multiple Earners** | **Split the commission equally**, **Each earns their full rate** | **Split the commission equally** | What happens when more than one team member earns on the same payment. |

**Invoice creator** works without any set-up. **Client assignment** needs team members assigned to your
clients in **[Client assignments](/client-assignments)**. **Project assignment** uses the team members
assigned to the invoice's project.

### Amounts

| Setting | Options | Default | What it does |
|---|---|---|---|
| **Default Commission Rate** | A percentage from 0 to 100 | `10` | Used for team members who have no commission rate of their own. |
| **Commission Based On** | **Payment amount, excluding tax**, **Payment amount, including tax** | **Payment amount, excluding tax** | The part of each payment that commission is worked out on. |

### Refunds and Start Date

| Setting | Options | Default | What it does |
|---|---|---|---|
| **Clawback** | **Enabled**, **Disabled** | **Enabled** | When a payment is refunded or deleted after its commission was paid out, deduct the amount from the team member's next payout. See **[Refunds and clawbacks](/refunds-and-clawbacks)**. |
| **Commissions Start Date** | A date | The date the module was installed | Only payments made on or after this date earn commission automatically. |

The module does not create commissions for payments made before the start date. To pay commission on an older
payment, add a manual commission. See **[Commissions](/commissions)**.

Click **Save Changes** to save.

## Commission Rates

This page lists every active team member with a **Commission Rate** field. Enter a percentage from 0 to 100,
or leave the field blank to use the **Default Commission Rate**, which is shown at the top of the page.

Click **Save Changes** to save. A rate set on a single invoice comes first. See
**[Invoice commissions](/invoice-commissions)**.

## Email Template

The email sent to a team member when a payout is recorded. See **[Emails](/emails)**.
