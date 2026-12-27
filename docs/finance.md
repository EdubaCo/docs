---
id: finance
slug: /finance
title: Finance
sidebar_label: Finance
sidebar_position: 21
description: Start finance, decide who may do what, and set up your company, its years and its numbering.
---

# Finance

Finance keeps your company's books: bills, invoices, receipts and payments, cheques, bank statements, the vouchers made from them, the chart of accounts and the reports.

:::note
Finance is not generally available yet. It is switched on for each workspace separately. If **Finance** isn't in your menu, your workspace doesn't have it, or you don't have the permission to see it.
:::

## What is not there yet

You can't run all of your accounting here yet. These parts are missing:

- closing a year
- the balance sheet, the income statement and other statements
- expense claims and petty cash
- the VAT return, tax withheld on payments, and sending invoices to the tax service
- documents in another currency than the one of the books

## Who can do what {#rights}

An administrator grants these permissions in **Settings → Roles**. By default only the `tenant_admin` role has them.

| Permission | What it allows |
| --- | --- |
| **View finance** | See vouchers with their files, accounts and reports, and get them in Excel or on paper. |
| **Draft and submit finance documents** | Enter, change and delete drafts of vouchers, bills, invoices, receipts and payments, add files, and keep suppliers. |
| **Post finance documents** | Post and take back documents, correct and reverse vouchers, match receipts and payments, check bank details, and import opening balances. |
| **Make vouchers final, close and reopen periods** | Make vouchers final, and lock and reopen months. |
| **Manage accounts and finance rules** | Start finance, and change the company, numbering, accounts, details, tax codes and rules. |

When you give a role one of the other permissions, it gets **View finance** too, unless you had set that one already. To post a draft or correct a voucher, a person needs both **Draft and submit finance documents** and **Post finance documents**.

A person can also be limited to some companies and branches, or kept from accounts marked sensitive: **Settings → Limits and duties**, **Who sees only a part**. Approving a voucher needs none of these permissions, see [Approvals and workflows](./finance-approvals.md#approve).

## Start finance {#start}

You need **Manage accounts and finance rules**, and a plan that includes accounting.

1. Open **Settings → Company**.
2. In **Company**, enter the name. **National ID** and **Economic code** are optional.
3. In **Country and year**, choose the country, the currency, the calendar and the month your fiscal year starts in. In **First day of the books**, pick a day in the first year you want to keep here.
4. In **Accounts**, choose the chart to start with, or **Start empty** to add every account yourself. A ready-made chart exists for Iran only.
5. In **Check and start**, look everything over and select **Start finance**. Nothing is saved before that.

:::warning
An accountant has not checked the Iranian chart yet. Have yours look at it before you post the first voucher.
:::

### What can't be changed later

- The country, the calendar and the month the year starts in.
- The first fiscal year. You can open later years, but not an earlier one.
- The currency, once the first voucher is posted.
- The chart you started with can't be swapped for another. You can add, rename and switch off its accounts.

A company can't be deleted.

## Company settings

**Settings → Company** holds the company's name and IDs, and:

- **Fiscal year**: select **Open** with the next year, such as **Open 1406**, before you date vouchers in it. An opened year can't be removed.
- **Money**: **Shown in reports as** and **Shown on documents as** set the unit people see first, such as millions or toman. The books always keep the full amount in their own currency.
- **Branches**: add them if you keep separate offices or plants. With two or more, a voucher can name its branch. An archived branch keeps its vouchers and takes no new ones.

Select **Save** when you are done. If your plan allows several companies, **Add a company** starts another one with books of its own.

## Set up buying and selling {#trade-settings}

An Iranian company starts with all of this filled in. Look it over before the first bill or invoice:

- **Settings → Categories**: what you buy and sell, such as electricity or repairs. On a bill you choose a category instead of an account.
- **Settings → Posting rules**: which account each category, the VAT and the debts go to. A rule can have exceptions for one party, project or cost centre. **Try a document** shows which rules a bill or an invoice used.
- **Settings → Payment terms**: when an invoice falls due, in one part or several.
- **Settings → Bank accounts and cash**: where money comes in and goes out. **Only for some people** limits who may enter payments with an account.
- **Finance → Tax → Tax codes**: the VAT rates, each with its dates and the official text it comes from.

A new rule or rate counts from its own date on. What was posted before keeps the old one.

:::warning
An accountant has not confirmed the VAT rates and the rules yet. Have yours check them.
:::

## Numbering

A document gets its number when it is posted. In **Settings → Numbering**, set what comes **Before the number**, how many digits it has at least, and whether it **Starts again** each year or never. Numbers already given don't change.

## Related

- [Accounts and details](./finance-accounts.md)
- [Suppliers and bills](./finance-purchases.md)
- [Invoices and receivables](./finance-sales.md)
- [Receipts and payments](./finance-payments.md)
- [Vouchers](./finance-vouchers.md)
- [Finance reports](./finance-reports.md)
- [Import from a file](./finance-import.md)
- [Approvals and workflows](./finance-approvals.md)
- [Roles and org chart](./roles-org.md)
