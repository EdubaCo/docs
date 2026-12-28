---
id: finance-approvals
slug: /finance-approvals
title: Approvals and workflows
sidebar_label: Approvals and workflows
sidebar_position: 24
description: Decide who approves which vouchers, bills and payments, send and approve them, start workflows from finance, and enter vouchers from a workflow.
---

# Approvals and workflows

A voucher, a bill, an invoice or a payment can go through a workflow before it is posted. This page says *voucher* for all of them. You decide which need that, up to which amount, and who approves them. A workflow can also enter a voucher itself, and something that happens in finance can start a workflow.

## Set up approval {#set-up}

### 1. Get a workflow

The pack **Finance workflows** has five ready-made ones: **Voucher approval**, **Bill approval**, **Payment approval**, **Payment run approval** and **Expense claim approval**. In all of them the finance manager approves, and above their limit the finance director does too. For an expense claim the person's unit head is asked first. The finance manager can take that step too, as not everybody has a unit head. [Install the pack](./packs.md#import-and-activate) and choose who holds its two roles.

To draw your own, see [Your own approval workflow](#own-workflow).

### 2. Set the limits {#limits}

You need **Manage accounts and finance rules**. In **Settings → Limits and duties**, set for each role the amount its holders may approve. Under **Other limit than the role**, one person can have a limit of their own, which then counts instead. Each kind of document has its own limit: one for vouchers doesn't count for bills or payments.

Someone without a limit may approve no amount alone: the workflow asks the second person every time.

The same page warns you when one person can both enter vouchers and make them final. It is a warning only.

### 3. Add a route {#routes}

1. Open **Settings → Approval routes** and select **New route**.
2. Choose the kind of document, and enter the amounts it is for. **Over** is not part of the route, **Up to** is. Leave **Up to** empty for any higher amount.
3. If it is for one project or one cost centre only, choose it. Such a route goes before one for all.
4. Choose the workflow and select **Add**.

Two routes for the same place can't have the same amounts. **Try it** shows which way a voucher would go, and **Without a route** lists the amounts that need no approval.

**Without a route** also has the switch **A second person must post these**. With it, nobody posts a voucher they entered themselves. Payments have [a switch of their own](./finance-payments.md#second-person), which is on from the start.

## Send a voucher for approval {#send}

When a route applies to the voucher, the page shows **Send for approval** instead of **Post**. You need **Draft and submit finance documents**.

While it waits, nobody can change it. The voucher shows the steps, and who has it now. If you see a mistake, select **Take back**: this cancels the approval, and the voucher is a draft again.

You get a notification when a voucher comes back to you, with the reason. Change it and send it again. It then starts from the first step.

### Correct a voucher that was approved {#correct}

Where vouchers need approval, a posted voucher can't be corrected directly. Select **Reverse**, which makes a draft with the two sides changed over, and send that. Then enter the right voucher as a new one.

## Approve a voucher {#approve}

Vouchers to approve are in **My Work**, under **Money**, each with its amount. Open one to see its lines, its files, your limit, and whether its month is still open. Then approve it, or send it back with a comment that says why. This also works on a phone.

You need no permission in finance for this: whoever holds the step may see that one voucher. These rules always apply:

- Nobody approves a voucher that they entered or sent.
- If a line is on a sensitive account that you may not see, the page says so, and you can only send the voucher back.
- **Approve several** in My Work leaves vouchers out.

After the last approval the workflow posts the voucher. If the books refuse it, for example because the month was locked meanwhile, it goes back to its sender with the reason.

## Start a workflow from finance {#starts}

In **Settings → Automatic starts**, choose what has to happen and the workflow to start:

- a voucher is posted, reversed or sent back
- a bill, a receipt or a payment is posted, or an invoice is issued
- an invoice is overdue: checked every night, once for each due date
- a cheque bounces, or falls due the next day: received cheques and your own are separate events
- a payment run is released
- a supplier's bank details are entered or changed
- a period is locked
- vouchers are made final
- the nightly check finds a difference

With **Add a condition** it starts only for some of them, for example over an amount. **Try it** counts how often it would have started for the latest events. A task starts about a minute after the event.

The workflow has to be published. It can't be one that posts or gives back a voucher, and its start form can't ask for a person.

## Enter a voucher from a workflow {#from-workflow}

This way an approved form becomes a voucher.

1. In the form, add a **Number** field and turn on **An amount of money**. An account, a cost centre or another detail can be a field too: add a list to choose from, and take its choices from **Finance**.
2. In the [workflow designer](./workflow-designer.md), add **Enter a voucher** from **Finance** after the step with that form.
3. Choose the company. Give each line an account and an amount from the form. At least one line has to be a debit and one a credit.
4. Select **Add a path for each result**.

The voucher is posted if the person who did the last step may post it themselves. Otherwise it stays a **draft** for someone in finance. If the books refuse it, nothing is entered. To publish such a workflow, you need **Post finance documents** in that company.

For a list with an amount in each row, choose the total of the column. In a condition, write for example `total(request__items.cost) > 50000000`.

## Your own approval workflow {#own-workflow}

A workflow can be chosen for a route when it is published, has a review or decision step, and reaches one of these two steps whichever way it goes:

- **Post the document**: puts the voucher into the books. Its result can be **Refused**, so give the voucher back on that path.
- **Give the document back**: returns it to its sender as a draft.

**Check the approval limit** says whether the person who has just approved it may approve that amount. **Check the period** says whether its month is open. They only answer: select **Add a path for each result** to say what follows.

## Related

- [Vouchers](./finance-vouchers.md)
- [Suppliers and bills](./finance-purchases.md)
- [Receipts and payments](./finance-payments.md)
- [Who can do what](./finance.md#rights)
- [Workflow designer](./workflow-designer.md)
- [Packs](./packs.md)
