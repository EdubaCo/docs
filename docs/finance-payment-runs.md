---
id: finance-payment-runs
slug: /finance-payment-runs
title: Payment runs
sidebar_label: Payment runs
sidebar_position: 30
description: Pay many suppliers at once, have it approved, and give the bank one file.
---

# Payment runs

A payment run pays many suppliers at once. One person prepares it, another one releases it, and your bank gets one file. Find them in **Finance → Treasury → Payment runs**.

## Prepare a run {#prepare}

You need **Draft and submit finance documents**.

1. Select **New run**. Enter up to which day bills should be paid, and the day you pay.
2. Eduba lists the suppliers with bills that fall due. Everything that can be paid is ticked.
3. Take out what you don't want to pay now. To pay a part of a bill, open the supplier and change the amount.
4. For each supplier, choose a transfer or a cheque from one of your chequebooks. Under **Banks** you see what is left in each account.
5. Select **Save draft**.

**Has to wait** shows what can't be paid, and why: a disputed bill, a supplier on hold, or [bank details that nobody has checked](./finance-purchases.md#bank-details).

## Approve and release {#release}

If an [approval route](./finance-approvals.md#routes) applies, select **Send for approval**. The approver sees every supplier with the amount. Approving doesn't pay anything yet.

Then somebody with **Post finance documents** selects **Release**. This can't be the person who prepared the run, unless your company lets [one person make payments](./finance-payments.md#second-person).

Releasing checks everything again and posts one payment for each supplier. If something has changed, for example a supplier's bank details, the page names the supplier and nothing is posted. Select **Change it** to take them out. The run then has to be approved again.

## Give the file to the bank {#file}

After the release, download the file under **Bank files** and upload it at your bank.

Every bank wants other columns. Set them once for each account:

1. Open **Settings → Bank accounts and cash**, choose the account, and open its bank file.
2. Add the columns in the order your bank wants, with the headings it wants. Choose Excel or CSV, and rial or toman.
3. Select **Try it** and compare the file with your bank's template.

This needs **Manage accounts and finance rules**.

:::tip
Give the file to the bank as it is. If you open a CSV file in Excel and save it, long numbers can change.
:::

## After the bank has paid {#paid}

Select **All paid** when the bank is done. If it refused a single transfer, select **Bank refused it** next to that supplier: only this payment is taken back, and its bills are open again.

When you [reconcile the account](./finance-bank.md#reconcile), the run shows which payments are on the bank's statement.

## Related

- [Suppliers and bills](./finance-purchases.md)
- [Cheques](./finance-cheques.md)
- [Bank and cash](./finance-bank.md)
- [Approvals and workflows](./finance-approvals.md)
