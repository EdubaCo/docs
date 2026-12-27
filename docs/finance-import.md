---
id: finance-import
slug: /finance-import
title: Import accounts, suppliers and opening balances
sidebar_label: Import from a file
sidebar_position: 25
description: Bring your chart of accounts, your suppliers and your opening balances in from Excel or CSV.
---

# Import accounts, suppliers and opening balances

You can bring in your accounts, your suppliers and your opening balances from a file. Start with the accounts, then the suppliers, because the balances need both.

| To import | Open | Permission |
| --- | --- | --- |
| Accounts | **Finance → Chart of accounts**, then **Import** | **Manage accounts and finance rules** |
| Suppliers | **Finance → Purchases → Suppliers**, then **Import** | **Draft and submit finance documents** |
| Opening balances | **Finance → Vouchers**, then **Import** | **Post finance documents** |

The file is Excel (xlsx) or CSV, with up to 10 MB and 20,000 rows. An old Excel file (xls) has to be saved as xlsx first.

## Import a file

1. **File**: choose the file or drop it on the page. **Download the template** gives you an empty file with the right columns.
2. **Columns**: check which column of the file holds what. Eduba guesses from the headings. For opening balances, also check the date and whether the amounts are in rial or toman. Then select **Check the rows**.
3. **Check**: correct the rows under **Wrong**, or leave them out. Then select **Check again**.
4. Select **Add the accounts** or **Create opening voucher**. Nothing is saved before this, and it works only when no row is wrong.

To correct many rows, select **Download the wrong rows**. The file has the reason next to each row. Correct them in your own file and import that again.

## Accounts

A row needs a code and a name. The account goes under the one whose code its own starts with, in the file or in your chart: 1101 under 11, and 11 under 1. A group also needs its type.

An account that you already have with the same code and name stays as it is. If the name differs, the row is wrong: leave it out to keep your own. The import never changes an account.

## Suppliers {#suppliers}

Only the name is required. Without a code, a supplier gets the next free one. A name that is a supplier already stays as it is. A customer of that name becomes a supplier too, and empty fields are filled in from the file. Bank details from a file also wait for [a second person](./finance-purchases.md#bank-details).

## Opening balances

A row needs the code of a subsidiary account and an amount on one side. If the account asks for a detail, give its code too. Debit and credit of the whole file have to be equal.

For unpaid invoices and bills, give each one a row of its own on the account of the customer or supplier, with its number as the description and its **Due date**. Then you can settle them one by one, and the lists by age are right from the first day. A date can be Persian or Gregorian, such as 1405/10/04 or 2026-12-25.

**Create opening voucher** posts the voucher at once, not as a draft. A year takes opening balances from a file once. To import them again, reverse the first voucher. When opening balances are refused is explained in [Vouchers](./finance-vouchers.md#opening).

## Related

- [Accounts and details](./finance-accounts.md)
- [Vouchers](./finance-vouchers.md)
