---
title: Emails
---

The Commissions module sends one email: the payout email, to the team member. This page covers when it is
sent, how to edit it and the variables you can use.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

## The payout email

| Sent to | Default subject | When it is sent |
|---|---|---|
| The team member who was paid | Commission payout {payout_reference} | A payout is recorded with **Email the team member** ticked. See **[Payouts](/payouts)**. |

The default email says that a commission payout has been recorded, with the amount, date, method and
reference, a table of the commissions in the payout, and the clawbacks deducted, with a short explanation of
what a clawback is.

The email is not sent when a payout is edited, or when the team member has no email address.

## Editing the email

Go to **Settings → Commissions → Email Template**. You can change:

- **Subject**
- **Email body**, in an HTML editor

The editor lists the **Template Variables** and the CRM's **General Variables** (such as
`{our_company_name}`, `{email_signature}` and `{email_footer}`). Click **Save Changes** to save. Both the
subject and the body are required.

## Variables

| Variable | Value |
|---|---|
| `{first_name}` | The team member's first name. |
| `{last_name}` | The team member's last name. |
| `{payout_amount}` | The payout total, for example `$250.00`. |
| `{payout_date}` | The payout date. |
| `{payout_method}` | The **Payment Method**. |
| `{payout_reference}` | The **Reference / Transaction ID**. |
| `{payout_notes}` | The payout **Notes**. |
| `{payout_lines}` | A table of the lines in the payout, with **Date**, **Invoice**, **Client**, **Type** and **Amount**. |
| `{clawback_total}` | The total of the clawbacks deducted in this payout. |

All emails are sent through the CRM's normal email settings and email queue.
