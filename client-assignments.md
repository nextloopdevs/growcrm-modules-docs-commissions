---
title: Client assignments
---

Client assignments link team members to clients, from a start date and optionally until an end date. When
the **Attribution Basis** is **Client assignment**, the team members assigned to a client on the payment date
earn the commission.

> New to Commissions? Start with **[Getting started](/getting-started)** (what the module does, where to find
> it, permissions). Those concepts apply to everything below and are not repeated here.

Assignments are only used to work out commissions. They don't give the team member access to the client.

## Where to manage them

- **Commissions → Client Assignments**: every assignment, for all clients.
- A client's page → **Financial → Commission Assignments**: that client's assignments, in a pop-up.

Both work the same way.

## The list

| Column | Shows |
|---|---|
| **Client** | The client. |
| **Team Member** | The assigned team member. |
| **Start Date** | The first day the assignment counts. |
| **End Date** | The last day it counts, or `---` for an open-ended assignment. |
| **Status** | **Active**, or **Ended** once the end date has passed. |
| **Action** | **Edit**, **End Assignment** and **Delete**. |

Click **Filter** to filter by **Team Member**, **Client** and **Status** (**All**, **Active** or **Ended**).
**Search** finds assignments by client or team member.

## Adding an assignment

1. Click **Assign Team Member** in the client's pop-up, or the **+** button on the **Client Assignments** page.
   Team members with the `Manage` level see these buttons.
2. Choose the **Client** (already filled in on the client's page) and the **Team Member**.
3. Choose the **Start Date**. Leave the **End Date** empty for an open-ended assignment.
4. Click **Submit**.

A team member can't have two assignments to the same client with overlapping dates. You'll see the message
"This team member is already assigned to this client for part of these dates".

A client can have more than one team member assigned at the same time. They all earn, following the
**Multiple Earners** setting.

## Ending an assignment

Click **End Assignment** and confirm. The end date is set to today (or to the start date, for an assignment
that hasn't started yet). The team member earns on payments up to and including that day.

Ending an assignment, rather than deleting it, keeps a record of who looked after the client and when.

## Editing and deleting

Click **Edit** to change the team member or the dates. The client can't be changed.

Team members with the `Admin` level can **Delete** an assignment.

Changes only affect payments received from then on. Existing commissions are not changed.

## When clients or team members are deleted

- **Client deleted**: the client's assignments are deleted.
- **Team member deleted**: their open assignments are ended, and their rate and invoice earner entries are
  removed. Their commission lines and payouts are kept.
