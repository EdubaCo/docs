---
id: finance-bank
slug: /finance-bank
title: Bank and cash
sidebar_label: Bank and cash
sidebar_position: 31
description: See how much money there is, move it between your accounts, and prove that the bank and the ledger agree.
---

# Bank and cash

**Finance → Treasury → Cash and banks** shows every bank account and cash box with its balance, the cheques in hand and in collection, and what falls due next. **Against the bank** says how each account stands: whether it agrees, and how many lines of the bank are still open.

Select an account to see its movements. If you work in some branches only, you see the accounts but not what is in them, because an account belongs to the whole company.

## Move money between your accounts {#transfer}

You need **Post finance documents**.

1. In **Cash and banks**, select **Transfer**.
2. Choose the two accounts, the amount and the day it leaves.
3. If it arrives on a later day, enter that day too. Until then the money is in transit, and two vouchers are posted.
4. Post it.

A transfer can be taken back with a reason. As with payments, Eduba only records it: you make the transfer at your bank.

## Set off what both sides owe {#set-off}

If a party is both your customer and your supplier, you can settle one debt with the other instead of paying both.

1. Open the supplier, or the party in **Receivables** or **Payables**, and select **Set-off**.
2. Eduba fills in what can be set off, oldest first. Change the amounts if you agreed on something else. Both sides have to come to the same.
3. Under **Agreed in**, enter the letter or the contract.
4. Post it. One voucher is made, and what was set off is settled on both sides.

Disputed bills, and parties whose payments are on hold, can't be set off. To undo it, open its voucher and select **Undo the set-off**.

If a second person has to post vouchers in your company, or vouchers need an approval, enter a transfer or a set-off as a [voucher](./finance-vouchers.md) instead.

## Import a bank statement {#statement}

Eduba reads statements as Excel, CSV, MT940 and CAMT.053. You need **Draft and submit finance documents**.

1. Download the statement from your bank.
2. Open **Finance → Treasury → Reconciliation**, choose the bank account and select **Import statement**.
3. Choose the file. For Excel and CSV, check **What each column holds**. Eduba guesses it and remembers your choice for the next file of this account.
4. Look at **Does it add up**. The opening balance and all lines together must give the closing balance.
5. Select **Import and match**.

Rows that can't be read are listed with the reason. Lines you imported before are left out, so files may overlap. If days are missing between two statements, the page says so and imports nothing.

An older statement can't be added before the first one. Start with the day your books begin.

## Reconcile {#reconcile}

Reconciling shows why the bank and the ledger have different balances. You need **Post finance documents**.

On one side are the lines of the bank, on the other the entries in the ledger. **Up to** says which day you look at.

1. Eduba suggests what belongs together and says why, for example **same amount** and **same cheque number**. Select **Match**, or **Not these**.
2. Match the rest yourself: pick lines on both sides. You can match them when the two sums are equal.
3. If the bank took a charge that isn't in the ledger, select **Post** next to the line and choose the account. The voucher is posted and matched at once.
4. The bar at the bottom explains the difference: payments the bank hasn't seen yet, deposits on their way, and what is **Unexplained**.
5. When every line of the bank has its place and nothing is unexplained, select **Finish**.

If a second person has to post vouchers, or they need an approval, a charge can't be posted from its line. Enter it as a [voucher](./finance-vouchers.md) and match it afterwards.

### After you finish {#agreed}

The account is then closed up to that day: nothing can be posted to it, corrected or matched in those days. To change something, open the reconciliation again with **Open again** and give a reason. This needs **Make vouchers final, close and reopen periods**.

## Related

- [Cheques](./finance-cheques.md)
- [Payment runs](./finance-payment-runs.md)
- [Receipts and payments](./finance-payments.md)
- [Vouchers](./finance-vouchers.md)
