---
title: Commissions
---

The **Commissions** page lists every commission line, for all team members. From here you can filter and
search the lines, add manual commissions and deductions, edit or delete unpaid lines, and export to Excel.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

Go to **Commissions → Commissions**. Team members see their own lines in **My Commissions** instead. See
**[My commissions](/my-commissions)**.

## Stats

Click the **Quick Stats** button to show or hide the stats panels:

| Panel | Shows |
|---|---|
| **This Month**, **Last Month**, **This Year**, **Last Year** | The commission earned in that period, by line date. Clawbacks are subtracted and void lines are left out. |
| **Unpaid Balance** | The total of all unpaid lines, clawbacks included. |

## The list

| Column | Shows |
|---|---|
| **Date** | The payment date for earned lines, or the date the line was added. |
| **Team Member** | Who earned the commission. |
| **Invoice** | The invoice, as a link. Manual lines without an invoice show `---`. |
| **Client** | The invoice's client. |
| **Project** | The invoice's project, if any. |
| **Attribution** | How the line was attributed. See **[How commissions work](/how-commissions-work)**. |
| **Commission Rate** | The rate used. Blank for manual lines. |
| **Amount** | The commission. Clawbacks and deductions are negative. |
| **Status** | **Unpaid**, **Paid** or **Void**. Void lines show the reason. See **[Statuses](/statuses)**. |
| **Payout** | For paid lines, a link to the payout's details. |
| **Action** | **Edit** and **Delete**, for unpaid and void lines. |

Clawback, adjustment and manual lines show their type, and the reason where there is one, under the amount.

**Search** finds lines by client, team member, project or payout reference.

### Filters

Click **Filter** to filter by:

- **Period**: **This Month**, **Last Month**, **This Year**, **Last Year**, or a **Custom Range** with
  **Start** and **End** dates;
- **Team Member** and **Client**;
- **Status**: **Unpaid**, **Paid** or **Void**;
- **Type**: **Earned**, **Manual**, **Adjustment** or **Clawback**;
- **Attribution**.

Click **Apply Filter** to apply, or **Reset** to clear.

## Adding a manual commission

Use a manual commission for anything the module didn't create: a payment made before the
**Commissions Start Date**, a bonus, or a deduction.

1. Click the **+** button at the top of the page. It opens the **Add Commission** form. Team members with the
   `Manage` level see this button.
2. Fill in the form:

| Field | Required | Notes |
|---|---|---|
| **Invoice ID** | No | The invoice's ID, for example `289` for invoice INV-000289. The line is then linked to the invoice and its client and project. |
| **Team Member** | Yes | Who the commission is for. |
| **Date** | Yes | The line date. |
| **Commission Amount** | Yes | The amount. Use a negative amount for a deduction. It can't be zero. |
| **Notes** | No | Shown in the export. |

3. Click **Submit**. The line is added as **Unpaid**, with the type **Manual**.

You can also add a manual commission from an invoice's page. See
**[Invoice commissions](/invoice-commissions)**.

## Editing a commission

Click **Edit** on an unpaid or void line. You can change the **Team Member**, **Date**,
**Commission Amount**, **Status** (**Unpaid** or **Void**) and **Notes**.

If you change the amount of an automatic line, it is not recalculated again when its payment amount is
edited. It is still reversed if the payment is refunded or deleted. See
**[Refunds and clawbacks](/refunds-and-clawbacks)**.

**Paid lines can't be edited or deleted.** Edit their payout and untick the line first. It then becomes
**Unpaid**. See **[Payouts](/payouts)**.

## Deleting a commission

Team members with the `Admin` level can delete unpaid and void lines. Click **Delete** and confirm.

Deleting an automatic line does not bring it back later. The module remembers that the payment was already
handled. To stop a commission being paid but keep a record of it, set it to **Void** instead.

## Exporting

Click **Export Commissions**, tick the fields you want and click **Export**. The export includes the lines
that match the current filters. It is an Excel file.

The fields are **Date**, **Team Member**, **Type**, **Status**, **Invoice**, **Client**, **Project**,
**Attribution**, **Payment Amount**, **Commission Base**, **Commission Rate**, **Commission Amount**,
**Reference / Transaction ID** (the payout's reference), **Reason** and **Notes**.
