---
id: finance-bank
slug: /finance-bank
title: Bank and cash
sidebar_label: Bank and cash
sidebar_position: 31
description: See how much money there is, move it between your accounts, and prove that the bank and the ledger agree.
---

# Bank and cash

@@CASH@@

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
