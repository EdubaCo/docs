---
id: notifications
slug: /notifications
title: Notifications
sidebar_label: Notifications
sidebar_position: 11.5
description: Track real-time in-app alerts, review the notification feed, and choose per-event in-app, email and push delivery.
---

# Notifications

Eduba notifies you as work moves through your workspace — when a step lands in
your inbox, a deadline is near or has passed, a run fails, a referenced standard
updates, or a customer revision resets a task. Notifications appear in real time
in the top-bar bell and can also reach you by email or as push notifications on
your phone or computer, according to your preferences.

## The notification bell and feed

- Select the **bell icon** in the top bar to see your latest notifications and
  your unread count.
- Select **View all** to open the full **Notifications** screen.
- Switch between **All** and **Unread** to narrow the feed.
- Select a notification to jump straight to the related task, run, project, or
  library item, or mark individual items or **Mark all read**.

## Events that generate notifications

| Event | When you receive it |
| --- | --- |
| **Task assigned** | A task or workflow step is assigned to you or one of your roles or groups. |
| **Task due soon / Task is late** | A step you hold is close to its deadline, or has passed it. You get each once per deadline, and neither while the work is paused. |
| **The due date of your task changed** | Someone changed the due date of a task in which you hold an open step. |
| **Review requested** | A step requests your review or decision. |
| **Workflow completed / failed** | A workflow run you participate in finishes or fails. |
| **Work was paused / goes on** | Someone paused or resumed work in which you hold an open step, or it went on after a linked task ended. See [Pausing the work](./task-detail.md#pause). |
| **Standard new version** | A newer version is detected for a procedure or standard you watch or reference. |
| **Step has no assignee** | A workflow step cannot be routed to any active user and needs administrator attention. |
| **Workflow step failed / escalated** | A step fails automatically, or a blocked participant escalates a failed step to administrators. |
| **Customer revision applied** | A project's customer revision reset supersedes an input used by your task. |
| **Eduba answered your request** | There is an answer to a question or problem you sent. See [Help and support](./help-and-support.md). |

## Delivery preferences

Open **Settings → Notifications** to choose how each event type reaches you:

- **In-app only** — shows in the bell and notifications feed without sending an
  email.
- **In-app and email** — shows in the app and also sends an email (when
  workspace email delivery is configured).
- **Muted** — suppresses notifications for that event type.

The email has a **View in Eduba** button that opens the task or run the
notification is about. Each change saves automatically. If emails do not arrive even when **In-app
and email** is selected, ask a workspace administrator to verify outbound email
(SMTP) configuration.

## Push notifications

Push notifications reach your phone or computer even when Eduba is closed. They
show the same title and text as the email, in your language. If you do not see
a **Push notifications** card under **Settings → Notifications**, your
workspace does not offer push yet; ask your administrator.

### Turn push on for a device

1. Open **Settings → Notifications** on the device. On an iPhone or iPad, first
   add Eduba to your Home Screen (**Share → Add to Home Screen**) and open it
   from there; iOS delivers push only to an installed app.
2. Switch on **Get push notifications on this device** and allow notifications
   when your browser asks. Eduba asks only when you switch it on.
3. In the **Push** column, choose which events notify you. Events that need you to act
   (task assigned, task due soon, review requested, workflow failed, a step
   without an assignee, failed or escalated) push by default; the others are
   off. An event set to **Muted** never pushes, and its box stays locked.

### What you get

- Tapping a notification opens the exact task or run and marks it read. If Eduba
  is already open, it comes to the front.
- A newer push about the same step replaces the earlier one on your device.
- While you are looking at Eduba, no push is shown; the bell already tells you.

### Quiet time

Under **Quiet time**, choose when push should leave you alone:

- **Nothing between** sets a daily period, such as 19:00 to 07:30. Set both
  times; the cross clears them.
- **Days off** are quiet all day. You can choose up to six.
- **Time zone** is the one these times are read in. It starts as your browser's.

A push that falls in quiet time waits and arrives when the time ends, unless
you have read the notification by then. The bell and email work as usual.

### Remove a device or fix a block

Under **Your devices**, select **Remove** next to a device to stop push there.
If this browser shows that notifications are blocked, allow them for the Eduba
site in the browser's site settings, then switch the device on again.

Push travels through your browser's own service (Google for Chrome and Android,
Mozilla for Firefox, Apple for Safari and iPhone). The message is encrypted, so
that service sees only that a message was sent to your device. See the
[privacy policy](/legal/privacy).

### For administrators of a self-hosted install

Push is off until you set `WEB_PUSH_ENABLED=true` for both the API and the worker. Then:

- The worker must reach `fcm.googleapis.com`, `updates.push.services.mozilla.com`
  and `web.push.apple.com` over HTTPS; behind a filtered network, set
  `WEB_PUSH_PROXY` for the worker.
- The platform creates its push key pair the first time it is needed and keeps it
  encrypted in the platform database. `WEB_PUSH_VAPID_PUBLIC_KEY` and
  `WEB_PUSH_VAPID_PRIVATE_KEY` supply your own. `WEB_PUSH_SUBJECT` is the contact
  address sent to the browser services (default: `EMAIL_FROM`).
- Replacing the key pair makes every device subscribe again; people's devices do
  this quietly the next time they open Eduba.
- Leave `WEB_PUSH_ENABLED` blank to turn push off again.

## Related

- [My Work](./my-work.md) — acting on tasks assigned to you.
- [Run inspector](./run-inspector.md) — investigating failed, unassignable, or escalated steps.
- [Settings](./settings.md) — managing other personal preferences.
