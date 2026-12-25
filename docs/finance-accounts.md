---
id: finance-accounts
slug: /finance-accounts
title: Accounts and details
sidebar_label: Accounts and details
sidebar_position: 22
description: Add and change accounts, ask for a customer, project or cost centre on them, and mark sensitive ones.
---

# Accounts and details

Open **Finance → Chart of accounts** to see the accounts with their balances. To change them you need **Manage accounts and finance rules**.

## Accounts

Accounts have three levels: **Group**, **General** and **Subsidiary**. Vouchers are posted to subsidiary accounts only. The code of an account starts with the code of the one above it: 1101 is under 11, and 11 under 1.

### Add an account

1. Select **New account**, or open the account above it and select **Add below it**.
2. In **Under**, choose where it goes.
3. Check the code Eduba suggests, and enter the name.
4. Choose the **Side** its balance is usually on. A new group also asks for its **Type**, such as **Asset** or **Expense**.
5. Select **Save**.

To add many at once, see [Import from a file](./finance-import.md).

### Change, switch off or delete

Select an account to change it. Once vouchers are posted to it, its level, type and side stay as they are. Name and code can still change, and a new code changes the codes below it too.

- Turn off **Active** when you no longer use an account. It isn't offered on new vouchers, and neither are the accounts below it. Its history stays.
- **Delete account** appears only when nothing is posted to it and no accounts are below it.

## Details {#details}

A detail says who or what a line is about, such as a customer or a cost centre. You don't need an account for each customer: one receivables account with a detail per customer is enough.

**Finance → Detail accounts** lists the details by kind: **Party**, **Cost centre**, **Project**, **Person**, **Contract** and **Bank account**. Add kinds of your own with **New kind**.

- **Party** holds your customers and **Project** your projects. Add and rename them in [Customers](./customers.md) and [Projects](./projects.md). Give them a code here, so that you can type it on a voucher or use it in a file.
- Details of the other kinds are added here.
- A detail that a voucher names can't be deleted. Turn off **Active** instead.

:::note Suppliers
There is no list of suppliers yet. For now, enter a supplier in [Customers](./customers.md). It then appears under **Party**.
:::

### Which details an account asks for

Open a subsidiary account. Under **Detail**, set each kind:

| Setting | On a voucher line |
| --- | --- |
| **Required** | The voucher can't be posted without this detail. |
| **Optional** | The detail can be left out. |
| **Off** | The account doesn't take this kind. |

A new account shows these after its first save. A change holds for vouchers posted from then on.

## Sensitive accounts {#sensitive}

Turn on **Sensitive** for an account whose balance not everyone should see, such as salaries. The accounts below it become sensitive too.

:::warning The mark hides nothing yet
There is no screen yet to choose who may see sensitive accounts. For now, everyone with **View finance** sees them.
:::

A person without access will see dots instead of the balance, and reports without the account and without totals. They won't be able to use the account on a voucher, or to open the files of a voucher that uses it.

## Related

- [Vouchers](./finance-vouchers.md)
- [Finance reports](./finance-reports.md)
