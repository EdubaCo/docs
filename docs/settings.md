---
id: settings
slug: /settings
title: Settings
sidebar_label: Settings
sidebar_position: 14
description: Personal preferences and workspace administration.
---

# Settings

**Settings** contains personal preferences and workspace administration. You see your personal preferences, the [org chart](./roles-org.md), and only the sections you have permission to change; which exist also depends on your plan and workspace configuration. Platform operators use a separate [back office](./app-admin.md).

## Your profile

**Settings → Profile** holds what colleagues see on your card: your picture, form of address, job title, and contact details. The **Profile** entry of the user menu opens the same page, and so does **Edit profile** on your own card. See [the card on a task](./task-detail.md).

- **Picture.** Choose **Upload picture** and pick a JPEG, PNG, or WebP image. Eduba keeps the middle square and shows it as a circle. The change applies at once. **Remove picture** brings back the pattern drawn from your account.
- **Form of address.** Choose Mr., Ms., Dr., Eng., or none. It appears on your card and on this page, not in lists.
- **Status.** Choose **Set status**, add an emoji, a note of up to 80 characters, or both, and choose when it clears: after 30 minutes, 1 hour, 4 hours, at the end of today, or never. It is saved at once and appears on your card. **Clear status** removes it. The **Set status** entry of the user menu opens the same dialog. To show colleagues that you are away, set an [Away & delegation](./delegations.md) period: your card then shows until when and who covers.
- **Phone** and **Location.** Type them, then choose **Save profile**.
- **Who can see what.** For each field, choose **Everyone in the workspace** or **Only you and admins**, or leave the workspace default. A hidden field is left off your card. Workspace admins always see every field, except your **Online status**: choose **Only you** there and nobody else sees whether you are online, admins included.

A field marked **Managed by your admin** cannot be changed here. Your display name and job title are always set by an admin, and your email is the one you sign in with.

## Personal preferences

- Under **Display**, choose the **look** of Eduba: Theta (the standard one) or Classic. It is saved on your account. You can also choose a theme, density, text size, accent color, and font for your view. In the Persian interface you can also choose Persian or Latin **digits**. Under **Language & region**, choose the interface language; its reading direction follows the language. You can also choose the **calendar** (Gregorian or Persian) and the **first day of the week** that dates and date pickers use. Your calendar, first day of the week and text size are saved on your account. Finance pages keep the company's calendar. On a computer you can also choose which tools are **pinned** above Settings in the sidebar: **Lessons** (pinned to start with), **Docs** and **Rira**. A tool your workspace does not have is not shown.
- Under **Notifications**, choose how each event reaches you: in the app, in the app and by email, or muted. See [Notifications](./notifications.md).
- Under **Away & delegation**, choose a colleague, the roles to delegate, and a start and end time. During that period the delegate receives the permissions granted by those roles. Revoke a delegation early if needed. See [Delegations](./delegations.md).
- Under **Privacy**, choose whether Eduba may use analytics, and download **a copy of your data**. See below.

### Download your data {#download-your-data}

Open **Settings → Privacy** and choose **Download** under **My data**. Type your password to confirm it is you; Eduba does not ask if you signed in within the last 10 minutes. If you have no password, choose **Sign in again**, and then **Download** once more. You get a ZIP file with a page you can open in any browser, the same data as a JSON file, and your profile picture.

It holds your profile, your settings, your sign-ins and passkey names, your chats with the assistant, and the reports you sent to Eduba with the answers. It leaves out your answers on tasks, your comments, and files, because they belong to the company: ask a workspace admin for them. Passwords and security keys are never in it.

You can download it five times an hour. After five tries of the password, wait five minutes. Keep the file somewhere safe, because anyone who opens it can read it. If you do not see **My data**, your workspace admin has turned it off. To have your account deleted, ask your workspace admin.

## Workspace administration

Administrators can update the workspace name and branding, invite and manage members, configure roles, groups and the org chart, and administer delegations. See [Roles and org chart](./roles-org.md), [User groups](./groups.md), and [Delegations](./delegations.md). Managing other people's delegations requires `manageDelegations`; self-service delegation is available for your own roles.

Under **Security**, authorized administrators can configure password and session policy, multi-factor authentication, and SSO; audit and security-event pages provide event lists and export. Check the SSO configuration and administrator fallback before enforcing SSO for everyone. See [Security and audit logs](./security.md).

Under **Storage & backups**, an authorized administrator can configure supported object storage. **Database connector** manages a supported external PostgreSQL connection and requires `manageDbConnector`. Availability depends on the plan and workspace configuration. Back up before changing databases; follow the on-screen connection validation and resolve any error before relying on a new connector. See [Storage and database connectors](./storage-and-connectors.md).

**Plan & usage** shows subscription limits and usage, and **Referral & credits** lets administrators share their workspace referral code and review earned credits; see [Plan, usage, and referral credits](./subscription-and-referrals.md). Eligible workspaces can configure an AI provider under **AI assistant**; see [AI assistant](./ai.md). Administrators with `manageArticles` can create and publish workspace knowledge articles in **Articles**; see [Workspace knowledge base articles](./workspace-articles.md). For inbound messages that could not be routed, **Email & inbox** provides retry and dismiss actions to authorized operators; see [Inbound email](./inbound-email.md).


## Set the working calendar {#working-calendar}

With a working calendar, the time allowed for a step counts only your working days and hours. Without one, every hour counts, nights and weekends too. The calendar only moves deadlines: anyone can still work on a day off.

1. Open **Settings → Working calendar** and switch on **Deadlines count working time only**.
2. Choose the time zone, the working days and the hours of each day.
3. Under **Holidays**, pick a date, give it a name if you like, and press **Add**. Date pickers use your own calendar, Gregorian or Persian.
4. Press **Save**.

How deadlines are counted:

- **Hours** are working hours. A step with 8 hours that opens two hours before closing time is due six working hours into the next working day.
- **Whole days** are working days. A step with 1 day that opens on Wednesday at 15:00 is due at 15:00 on the next working day, or at closing time if that day ends earlier.
- A step that opens at night or on a day off starts counting at the next opening time.
- A change to the calendar holds for steps that open after it. Deadlines that are already set stay as they are, and so does a deadline with a fixed date.

Hours must start and end on the same day, and a break in the day can't be entered. The colours that warn before a deadline, the times on the **Performance** page, **Arriving this week**, and a project's planned progress and delay use the same calendar.

## Export the workspace {#export-workspace}

A workspace administrator can download a copy of the workspace, also while it is read-only.

1. Open **Settings → General** and, under **Export the workspace**, select **Create an export**. A large workspace can take hours. You can leave the page and come back.
2. Select **Download files** or **Download database**. Both can be downloaded for 7 days. A new export replaces the one before it.

- **Files** is a ZIP file. Each project has its own folder, and each file name ends with the revision, for example `pump-drawing-rev2.pdf`.
- **Database** is a PostgreSQL dump for your IT team. They open it with `pg_restore` of the same PostgreSQL version as the platform or a newer one.

Passwords, sign-in sessions, saved secrets, and people's lesson practice and chats with the assistant are not included. A database or storage on your own servers is not included either, because you already have it. Keep the downloaded files safe: anyone who has them can read them.

## Delete the workspace {#delete-workspace}

A workspace administrator can ask to have the whole workspace deleted. **It cannot be undone.**

1. [Export the workspace](#export-workspace) if you want to keep a copy. If you have unused [AI credit](./ai.md#ai-credit), ask for a [refund](./subscription-and-referrals.md#refunds) first, because the credit is lost with the workspace.
2. Open **Settings → General** and select **Delete workspace…**.
3. Type the workspace name and select **Send request**.

The platform operator confirms each request. Until then nothing changes, and you can select **Withdraw the request**. After the confirmation everyone loses access, and all projects, documents and people are deleted, together with the reports your people sent to Eduba. An open refund request has to be settled first. If you connected your own database or storage, it is left as it is. Copies in the operator's backups go when those backups expire.

## Configure security

With permission to manage security settings, open **Settings → Security**. Set the password rules and session lifetime, and decide whether members must use multi-factor authentication. Under **Personal data**, choose whether people can download their own data; it is on unless you turn it off. Under **Phones**, choose whether people can [answer steps offline](./task-detail.md#offline); this is on too. To use single sign-on, select the configured protocol, enter the identity-provider details, and save. A saved client secret is preserved when its field is left blank. Verify sign-in and the administrator password fallback before enforcing SSO for all members; otherwise an incorrect provider configuration can prevent ordinary password sign-in.

Use **Audit logs** and **Security events** to filter and review recorded events or export the list as CSV. If a setting cannot be saved, check the highlighted fields and your permissions.

## Invite and manage members

1. With permission to manage users, open **Settings → Members** and choose **Invite member**.
2. Enter an email address, choose at least one role, and enter the optional name. You may set an initial password if the member needs immediate sign-in without email.
3. Submit the form. If an invitation link is displayed, copy it for the intended member. When email is unavailable, share the link directly; it expires at the time shown.
4. Use the member's actions to resend an invitation, deactivate or reactivate access. Deactivation ends active sessions. Confirm the target carefully before deactivating; permanent erasure of personal data is irreversible.

When you invite a member you may also choose a **Picture** for them. To change a member later, open the member's actions and choose **Edit profile**: set the display name, form of address, job title, phone, and location, then save. **Set picture** and **Remove picture** in that dialog apply at once, so you can take down an unsuitable picture immediately. If the member has a status, **Clear status** removes it; an admin cannot write a status for someone else.

Under **Settings → Profile fields**, choose which fields members may change themselves (picture, form of address, phone, location, status). For each field, also choose who sees it by default and whether members may change that. Email and phone start hidden from colleagues; the person and workspace admins always see every field, except a hidden online status, which only the person sees. To stop showing who is online for the whole workspace, untick **Show who is online** on the same page.

For multiple members, **Bulk import** accepts a CSV file or pasted CSV. Preview the rows, fix reported errors, and confirm the import. See [Roles and org chart](./roles-org.md) before choosing permissions.

## Publish a workspace article

With `manageArticles`, open **Settings → Articles** and select **New article**. Enter a title, a unique slug using lowercase Latin letters, numbers and single hyphens, and the Markdown content. Choose the language and optional tags. Set visibility to all members or select the intended roles and groups. Preview the article, choose **Draft** or **Published**, and save. For a Persian title, enter the Latin slug yourself. You can later edit, publish, return an article to draft, or delete it; deletion cannot be undone.

If a setting is missing or read-only, ask a workspace administrator to check your capability and plan. Save changes on each settings page and check for an error message if the save fails.
