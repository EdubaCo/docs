---
id: finance-mail
slug: /finance-mail
title: Documents by email and reminders
sidebar_label: Email and reminders
sidebar_position: 35
description: Send invoices, receipts and statements as a PDF, and remind customers of what is overdue.
---

# Documents by email and reminders

Eduba sends invoices, credit notes, receipts, proofs of payment and statements of account as a PDF. They go through the mail server of your workspace, with your company's name as the sender.

:::note
Whoever runs Eduba for you has to set up the mail server and the service that makes PDFs. Until then you can print the documents.
:::

## Send a document {#send}

1. Open a posted document and select **Send**.
2. Check the address, the language and the text.
3. Select **Send**.

Under **Sent before** you see to whom it went, when, and the PDF itself. The PDF of an issued document never changes.

**Unclear** means that the connection broke while the email was being sent. It may have arrived. Ask the customer before you send it again.

You can enter an address for documents and a language for each customer and supplier, on their page.

## Who owes what {#receivables}

**Finance → Sales → Receivables** shows the next step for each customer: which reminder is due, who promised to pay, and who has to be called.

- **Remind:** choose one or several customers, check them and send.
- **Promise:** enter the day a customer promised to pay. Automatic reminders wait until then.

A reminder names every overdue invoice, except those in dispute.

## Automatic reminders {#automatic}

In **Settings → Reminders** you set three levels: how many days after the due date, and the text of each. You can also have them sent automatically. This is off at first. Before you switch it on, you see who would get one today.

A customer gets at most one a day, on working days only. **Eduba leaves out anybody who may have paid:**

- a payment of theirs isn't matched yet, or a cheque for the amount is in hand;
- money came to the bank that could be theirs, and nobody has matched it yet;
- the last bank statement is too old. Then no reminders go out at all.

It also leaves out customers in dispute, those who promised a later day, and those you have excluded. The list shows the reason for each.

Import your [bank statements](./finance-bank.md) regularly, so that nobody is reminded of an invoice they have paid.
