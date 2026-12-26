---
id: finance-vouchers
slug: /finance-vouchers
title: Vouchers
sidebar_label: Vouchers
sidebar_position: 23
description: Enter vouchers by keyboard, post, correct and reverse them, enter opening balances, and make a period final.
---

# Vouchers

**Finance → Vouchers** lists the vouchers by month. Narrow the list by state, by number or description, or with **Filter** by period, account and person.

## Enter a voucher {#enter}

1. Select **New voucher**.
2. Check the **Date** and the **Type**. Most vouchers are **General**.
3. In each line, type the code or part of the name of the account. Then fill in the detail it asks for, a description, and an amount on one side.
4. When **Difference** is zero, select **Post**. If vouchers like this one need approval, you see [**Send for approval**](./finance-approvals.md#send) instead.

The draft saves itself while you type, and you can finish it later. If something is wrong when you post, the lines concerned are marked and say why.

Amounts are typed in the unit chosen under **Show amounts in**. With **Toman** chosen, 1,250 is kept as 12,500 rial.

For corrections at the end of the year, choose the type **Adjusting** and tick **In the year-end adjustment period**. Reports can then show the year with or without them.

### Keys

| Key | What it does |
| --- | --- |
| `Enter` | Goes to the next cell. After a debit it skips the credit, and at the end of the last line it adds a new one with the same description. |
| `Shift` + `Enter` | Goes back one cell. |
| `↑` `↓` | Moves in the open list of accounts or details. With no list open, goes to the line above or below. |
| `Enter` or `Tab` in a list | Takes the marked account or detail and goes on. |
| `Alt` + `↓` | Opens the whole list without typing. |
| `Esc` | Closes the list without choosing. |
| `=` in **Debit** or **Credit** | Puts the missing amount in this line, on the side where it is missing. |
| `Ctrl` + `S` | Saves the draft. |
| `Ctrl` + `Enter` | Posts the voucher. |

On a Mac, use `⌘` instead of `Ctrl`.

### Paste lines from a spreadsheet

Copy the rows and paste them into a line. The columns have to be in this order: account code, detail code, description, debit, credit. You can leave out the detail, or the detail and the description. Eduba tells you when a code or an amount couldn't be read.

## Draft, posted and final {#states}

| State | What it means | What you can still do |
| --- | --- | --- |
| **Draft** | It has no number and is in no report. | Change or delete it. |
| **Waiting** | It was [sent for approval](./finance-approvals.md#send). It has no number and is in no report. | **Take back**. |
| **Posted** | It has a number and counts in the reports. | **Correct** or **Reverse** it. |
| **Final** | It also has a final number, in the order of the dates. | **Reverse** it. |
| **Reversed** | Another voucher has undone it. Both stay in the books. | Nothing. |

## Correct a posted voucher {#correct}

1. Open the voucher and select **Correct**.
2. Change what is wrong and select **Save correction**.
3. Enter the reason.

The voucher keeps its number. The earlier version stays under **History** with its lines, the reason, and who corrected it. The new date has to be in the same fiscal year. The type and the branch can't be corrected: reverse the voucher and enter it again.

Where vouchers need approval, there is no **Correct**. See [Correct a voucher that was approved](./finance-approvals.md#correct).

## Reverse a voucher {#reverse}

Open the voucher, select **Reverse**, and choose a date. It can't be before the date of the voucher itself, and it has to be in a period that is still open. Eduba posts a new voucher with debit and credit changed over.

A reversal can't be corrected or reversed. If it was a mistake, enter the first voucher again.

## Opening balances {#opening}

If you kept your books elsewhere before, bring in the balances with one voucher:

- enter it yourself, with the type **Opening balances** and the first day of your books as its date, or
- [import it from a file](./finance-import.md).

Reports show these amounts as **Opening**, not as turnover.

Opening balances belong to your first year only. Balances then carry over to the next year by themselves. That is why Eduba refuses:

- opening balances in a year when an earlier year already has vouchers. The draft isn't saved then, and the page says why.
- any voucher in a year before the one with the opening balances.

If they are in the wrong year, reverse the opening voucher and enter it again.

## Files {#files}

Add the invoice or receipt behind a voucher under **Files**, with **Add files** or by dropping it there. On a new voucher, **Files** appears after the first save. A file can be up to 100 MB.

You can add files at any time, also when the voucher is final. You can delete a file only while the voucher is a draft.

## Make vouchers final {#final}

You need **Make vouchers final, close and reopen periods**.

1. In **Vouchers**, select **Finalize and lock**.
2. In **Up to and including**, choose the day. You see how many vouchers become final, and which drafts are in the way. Post or delete those first, and wait for the vouchers that are being approved.
3. Select **Make final** and confirm.

:::warning
This can't be undone. Nothing more can be posted up to that day, and a final voucher can only be reversed, with a later date.
:::

## Lock a period {#lock}

In the same panel, under **Period locks**, select **Lock** next to a month. Nothing can then be posted, corrected or reversed in it. To open it again, select **Reopen** and give the reason, which is kept.

A lock doesn't make vouchers final, and reopening a month doesn't open days that are already final.

## Related

- [Approvals and workflows](./finance-approvals.md)
- [Accounts and details](./finance-accounts.md)
- [Finance reports](./finance-reports.md)
- [Who can do what](./finance.md#rights)
