---
id: finance-purchases
slug: /finance-purchases
title: Suppliers and bills
sidebar_label: Suppliers and bills
sidebar_position: 26
description: Keep your suppliers and their bank details, enter their bills beside the scan, and see what you owe.
---

# Suppliers and bills

A bill is what a supplier asks you to pay. You enter it as it stands on the paper, and Eduba makes the voucher.

## Suppliers {#suppliers}

Open **Finance → Purchases → Suppliers** and select **New supplier**. Only the name is required. If a customer already has this name, select **Use this one**: the business stays one record that both buys and sells. To add many at once, [import them from a file](./finance-import.md#suppliers).

- **We pay within** decides when a bill falls due.
- **Usual category** fills in the lines of a new bill.
- **On hold** stops all payments to this supplier.

### Bank details {#bank-details}

A transfer goes only to bank details that somebody has checked.

1. On the supplier's page, select **Add bank account** and enter the IBAN.
2. A second person with **Post finance documents** opens the supplier and calls them, on a number you already had. Then they select **Confirm** or **Reject**.

If a supplier writes that their account has changed, select **Change** instead of adding another one. Until the new number is checked, no transfer goes to either of the two.

:::warning
Letters and emails about a new bank account are a common fraud. Never call the number in the letter itself.
:::

Whoever entered the details can't confirm them, unless payments may be made without a second person. See [The second person](./finance-payments.md#second-person).

## Enter a bill {#bill}

You need **Draft and submit finance documents**.

1. Open **Finance → Purchases → Bills** and select **New bill**.
2. Add the scan. It stays beside the form while you type.
3. Choose the supplier, and enter the supplier's number and the date.
4. For each line, choose a category and enter the quantity and the price. The category decides the account and the VAT. **Cost centre, project, discount, account** opens the rest.
5. Look at **Voucher it posts**, then select **Post**, or **Send for approval** if a [route](./finance-approvals.md#routes) applies.

The draft saves itself. If something is missing, the page says so at its place. When a bill looks like one you already have, it shows both, so that nothing is paid twice.

If no VAT rate covers the date, the bill can't be posted. Add the rate in **Finance → Tax → Tax codes**, with the text of the law it comes from.

## Correct a bill {#correct}

- **Take back**: undoes a posted bill that nothing is matched with. A reversing voucher is posted, and the supplier's number is free again.
- **Supplier credit**: for goods you send back, or a price that was corrected. It takes from what you owe.
- **Dispute**: marks a bill you don't agree with. It stays in the books, and is left out when a payment is matched by itself.

## What you owe {#payables}

**Finance → Purchases → Payables** shows it by supplier and by how late it is. Choose an earlier day under **At** to see how it stood then. Select a supplier to see the open bills, to **Pay**, or to open the [statement of account](./finance-sales.md#statement).

## Compare a supplier's statement {#statement}

When a supplier sends their statement of account, compare it with your books. Most differences are a bill that never arrived.

1. On the supplier's page, select **Compare their statement** and choose the file, Excel or CSV.
2. Check which column holds what, and select **Compare**.
3. Go through **Different**. Each line says what is wrong and offers what to do, for example **Enter the bill** or **Open our bill**.

The bar at the bottom leads from your balance to theirs, reason by reason. If nothing agrees, debit and credit may stand the other way round in the file: switch on **Swap debit and credit**.

With **Excel** you get the differences as a file to send to the supplier. Eduba doesn't store the comparison.

## Related

- [Receipts and payments](./finance-payments.md)
- [Approvals and workflows](./finance-approvals.md)
- [Set up buying and selling](./finance.md#trade-settings)
