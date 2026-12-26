---
id: privacy
slug: /privacy
title: Privacy policy
sidebar_label: Privacy policy
sidebar_position: 1
description: What personal data Eduba collects, why, where it is kept, for how long, and how to reach us about it.
---

# Privacy policy

:::warning Draft
Draft, version 0.3, last updated 2026-12-25. This text is incomplete: the bracketed parts are still to be filled in, and a lawyer has not checked it yet.
:::

This policy covers the Eduba service: the workspaces we host for companies, the access-request form, and this documentation site.

## Who we are

Eduba is operated by [Legal entity name and address — to be completed] ("we"). For any question about this policy or your data, write to [support@eduba.ir](mailto:support@eduba.ir).

## Who decides about your data

- **Workspace data.** Each customer company has its own workspace. The company decides what goes into it and who can see it, so it is the controller of that data. We process it on the company's behalf, to run the service.
- **Access requests and running the service.** For access requests, server logs and the security of the service, we decide, so we are the controller.

## What we collect

### When you request access

Your name and work e-mail, and if you give them, your company, team size and message. We also keep the page language and, when you came through a referral link, its referral code. We use them to review your request, reply to you and, if we approve it, to create your workspace and invite you as its first admin.

### When you use a workspace

- **Your account:** your name, your e-mail, your roles and groups, and the settings you choose. Your password is stored only as a one-way hash (argon2id). If you turn on two-step sign-in, its authenticator secret is stored encrypted.
- **Learning progress:** how far you got in the product tour, and which lessons you passed and when. In the app, only you can see it.
- **Assistant chats:** what you write to Rira, its answers and the changes it proposes. In the app, only you can see them. You can delete a chat yourself, and each message is deleted 90 days after it was written.
- **Sign-in sessions:** a random session token with its expiry time.
- **Last here:** the time you last had Eduba open, updated about once an hour. Only people who manage your workspace's users can see the day. If you hide your online status, or your workspace switches it off, nobody sees it any more, and we delete it the next time you use Eduba.
- **Push devices (only if you turn on push):** for each device, the address your browser's push service gives it, the encryption keys for it (stored encrypted), the browser and system name, and when it was added and last used.
- **Audit log:** a record of actions in the workspace (who did what, and when), including successful and failed sign-ins.
- **Workspace content:** what your company puts in Eduba, such as tasks, workflows and their runs, documents, uploaded files and comments.

### When your company pays or asks for a refund

- **Payments:** the plan or credit you bought, the amount, the date and the payment reference. You enter your card details on Zarinpal's page. We never receive the full card number. [What we send to Zarinpal and what it returns — to be confirmed when online payment is ready]
- **Refunds:** who asked, the calculation, and your company's bank account number (IBAN), which is stored encrypted. Only our platform admins can see it.

### On this documentation site

If you use the "Request a change" form at the end of a page, we store your message, the page and its language, and any contact details you choose to give.

### Server logs

Our servers log each request with its time, the address requested and your IP address. We use these logs to keep the service secure, to limit abuse (for example, too many sign-in attempts) and to fix problems.

## Cookies and browser storage

Eduba sets one cookie: `session_id`, which keeps you signed in. Scripts on the page cannot read it. It is removed when you sign out, and it expires after a period your workspace sets. Our own operators' admin console uses a similar session cookie of its own.

We set no advertising or tracking cookies. Some conveniences are kept in your browser's local storage instead: your language and theme, recently used workspaces, recent searches, and your answer to the usage-analytics question.

On a phone or tablet, or where Eduba is installed, your browser also keeps your open steps, your unsent answers and the photos you add to them, for up to 7 days or until you sign out, so that you can work without a connection. Your workspace can turn this off.

## Usage analytics (opt-in)

On Eduba's own service we ask signed-in users whether we may collect usage analytics. Nothing is collected until you say yes. If your browser sends Do Not Track or Global Privacy Control, we treat that as a no and do not ask.

If you say yes:

- We record which screens you open (as page types, never real addresses or IDs) and a few actions, such as raising a task or finishing a step, and errors you run into.
- Events are sent to PostHog (PostHog Inc., EU region) through our own server, so PostHog does not see your IP address. They carry a pseudonymous ID that only we can link to your account. They never include your name, e-mail, file names or what you type, with one exception: an error report keeps the error message, which can occasionally repeat a value shown on screen. PostHog keeps them for up to one year.
- Session recordings are a separate opt-in, off by default. They hide all text and everything you type.

You can change both choices at any time in **Settings → Privacy**.

## AI features

Some plans include AI features, such as the workflow assistant and AI review steps. When someone in your workspace uses one, the text it needs is sent to an AI provider to produce the answer. On Eduba's service the default provider is Anthropic. Where your plan allows, your workspace admin can set your company's own provider instead; that provider then receives the text.

## Push notifications (opt-in)

If the service offers push notifications and you switch them on for a device in **Settings → Notifications**, we send notifications to that device through your browser's push service: Google (Chrome and Android), Mozilla (Firefox) or Apple (Safari and iPhone). Each message is encrypted so that only your device can read it. The push service sees the device's address, the size of the message and when it was sent. Nothing is sent to a device you have not added. Remove a device in the same place to stop it.

## E-mail

We send e-mail from our own mail server: invitations, sign-in and password-reset links, workflow notifications, and replies to access requests.

## Where your data is kept

Workspace data, files, logs and e-mail are kept on servers and machines we operate ourselves: [Data location, including where backup copies are kept: country and hosting provider — to be completed]. Each workspace has its own database and its own file storage.

If your company connects its own database, file storage or mailbox to its workspace, the data in them stays under your company's control.

## Who else receives data

We do not sell personal data and do not use it for advertising. Only these four services receive personal data from us:

| Who | What for | When |
|---|---|---|
| PostHog Inc. (EU region) | Usage analytics | Only if you opt in |
| Anthropic | AI features | Only when someone in your workspace uses an AI feature, and your workspace uses the default provider |
| Zarinpal | Taking online payments | Only when someone pays online for your company |
| Your browser's push service (Google, Mozilla or Apple) | Delivering push notifications to your device, encrypted | Only for a device where you switched push on |

We may also disclose data when the law requires it.

## Security

- All connections to Eduba use HTTPS.
- Passwords are stored only as hashes. Authenticator secrets and the credentials of connected services are stored encrypted.
- Each workspace has its own database and file storage.
- Workspace admins can require two-step sign-in.
- Sign-in attempts and access requests are rate-limited.
- Passwords, tokens and other secrets are removed from our logs.

## How long we keep data

- **Workspace data** is kept while your company has a plan or a trial, and for 30 read-only days after it ends. During those days a workspace admin can ask for a full export. Then we delete the data. An admin can also ask us to delete it sooner. Our security log keeps a record that the workspace was closed.
- **Payments, invoices and refund requests** are kept after the workspace is deleted, for as long as tax law requires: [period — to be completed]. We erase the bank account number 90 days after a refund request is closed.
- **A deleted user:** when a workspace admin deletes a user, we erase their name, e-mail, password and authenticator secret and end their sessions. We also delete their assistant chats. The audit log keeps the record of their actions, but it no longer names them. Comments and other text people wrote stay as your company's records.
- **Access requests** that no one answers expire after 30 days. Ninety days after a request is decided or expires, we erase the name, e-mail and other details in it.
- **Usage analytics:** up to one year at PostHog.
- **Backups and server logs:** [Backup and server-log retention periods — to be completed]. Deleted data leaves our backups when they expire.

## Your rights

You can ask to see, correct, export or delete your personal data, or object to how it is used.

- **Workspace data:** you can download a copy of your own profile, settings, sign-ins, assistant chats and reports to Eduba yourself in **Settings → Privacy**, unless your workspace has turned this off. For the rest, ask your workspace admin first. Your company decides about that data, and we help it answer your request.
- **Access requests, analytics and anything else:** write to [support@eduba.ir](mailto:support@eduba.ir). We answer as soon as we can.

You can also withdraw your analytics consent at any time in **Settings → Privacy**.

## Changes to this policy

When we change this policy, we publish the new version on this page with its version number and date.

## Contact

[support@eduba.ir](mailto:support@eduba.ir)
