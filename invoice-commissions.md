---
title: Invoice commissions
---

Each invoice page has a **Commissions** panel. It lists the commissions earned on the invoice's payments and
shows who earns on it. From the panel you can set earners for that one invoice and add manual commissions.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

Team members with the `View` level or higher see the panel when they open an invoice in the CRM. It is not
shown in the invoice PDF, the invoice editor or to clients.

## The panel

Under the title, the panel shows who earns on the invoice:

- **Invoice Earners**: followed by the earners' names, when earners are set on this invoice; or
- **Default rule**: followed by the **Attribution Basis**, for example "Default rule (Invoice creator)".

| Column | Shows |
|---|---|
| **Payment** | The payment number the line belongs to, for example `#18`, or `---` for manual lines. |
| **Date** | The line date. |
| **Team Member** | Who earned the commission. |
| **Type** | **Earned**, **Manual**, **Adjustment** or **Clawback**. Clawbacks and adjustments show only their reason. |
| **Commission Rate** | The rate used. |
| **Amount** | The commission. |
| **Status** | **Unpaid**, **Paid** or **Void**. |
| **Action** | **Edit** and **Delete**, for unpaid and void lines. |

The last row shows the **Total**.

Team members with the `Manage` level see the **Set Earners** and **Add Commission** buttons and the
**Action** column. **Delete** needs the `Admin` level.

## Setting earners for one invoice

Use earners when the normal rule doesn't fit one invoice. For example, an invoice was raised by an
administrator but the sale was made by a sales rep.

1. Click **Set Earners**.
2. Choose a **Team Member**. Optionally, enter a **Rate % (optional)** for them. Without one, their own rate or
   the default rate is used.
3. Click **Add Earner** to add more team members. Click the delete icon to remove a row.
4. Click **Submit**.

The earners replace the **Attribution Basis** for **future** payments on this invoice. Commissions that
already exist are not changed. When there is more than one earner, the **Multiple Earners** setting applies.

To go back to the default rule, remove every earner and submit.

## Adding a commission to an invoice

Click **Add Commission**. The form is the same as on the **[Commissions](/commissions)** page, with the
invoice already filled in. The line is linked to the invoice, its client and its project.
