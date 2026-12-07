---
id: release-notes
slug: /
title: Release notes
sidebar_label: Release notes
description: What changed in each Eduba release, newest first.
---

# Release notes

What changed in each release, newest first. The user menu shows the version you are running, for example **Version 0.1.0+7e687a2b**: the number is the release, and the part after the plus sign identifies the exact build.

## 0.2.0 {#v0-2-0}

*7 December 2026.*

### New

- **Easy and Pro.** Choose how Eduba looks from the avatar menu or **Settings → Display**. Easy is for getting your work done: it opens on **Home** and puts the design and administration tools away. Pro keeps everything, and nothing about what you are allowed to do changes between the two.
- **Home in Easy.** Small panels show your steps, what is due soon, what waits on others, your pinned projects, notifications and quick start. Add and arrange them from the **Gadget library**.
- **One card per task in Easy.** The task shows the step you are on, one main action and a "step N of M" counter.
- **Project progress.** The projects list, your pinned projects and the project page show how far each project is, and the project page compares it with the plan.
- **All steps.** Open the full list of a task's steps and filter it to yours, the ones still to go or the finished ones.
- **Search for a person.** Wherever you choose a person, search by name or e-mail.
- **Send a new revision from a step.** When a step asks for a file, add it as a new document or as a new revision of one the task already has.
- **A step without a decision.** Workflow designers can use the new **Task** block for a step that only collects values or a file.
- **File views.** See a task's files as a list, with details or as icons, each marked with its file type.

### Improved

- Notes and other text you type when you complete a step now appear in the task's comments and activity and in the run timeline, where others who can open the task or run can read them.
- Everyone on a run's project, its assignees and the task's creator and reviewer can see the name, order and status of every step, including the ones still to come.
- A long workflow shows the current step and its neighbours, and the task page, My Work and the run page count steps the same way.
- The task page puts what you need to act on first, and decision choices sit in one row with icons.
- My Work names the project and the role a step was sent to.
- The activity feed and run timeline show the exact date and time.
- Opening a notification marks it as read.
- New projects can have a description.
- Documents and page headers fit a phone screen, messages appear at the top of the screen, and the sidebar button sits on the sidebar's edge.

### Fixed

- The action card no longer carries a comment or note over from an earlier step, or reports that the form could not be loaded after you submit.
- The heading of a step's form follows your language.
- The People panel no longer appears empty while it loads.

### For administrators

- Set the default display mode for new users in your workspace settings.
- Changes to a task's due date, priority or owner unit are written to the audit log.
- Two subflows can no longer share a name.

## 0.1.0 {#v0-1-0}

*6 December 2026. The first numbered release.*

### New

- **Choose a person when you create a task.** A workflow can ask for people on its start form, for example the responsible engineer. The steps assigned to that field go to the person you pick, and you can change the person later from the task page.
- **Install Eduba as an app.** The web app can be installed from your browser's install prompt or menu and opens with its own icon.
- **A failed integration step becomes a task.** When a step that talks to another system fails, a person gets a task to retry it or give it up.
- **Delivery e-mail carries the documents.** Documents you deliver by e-mail are attached to the message.
- **Push notifications.** Turn them on for a phone or computer in **Settings → Notifications** and get tasks assigned to you, due-soon warnings and failed runs even when Eduba is closed. You choose which events push, per device. On iPhone and iPad, add Eduba to the Home Screen first. An administrator has to enable them for the installation.
- **Version and release notes.** The user menu shows the version, and **What's new** opens this page.

### Improved

- The **View in Eduba** button in notification e-mails opens the task or run it is about.
- Setting a password now follows your workspace's password policy.
- The inbox can show the tasks you created or are responsible for, and clicking a row opens the task.
- The task page updates its steps as they happen. The New task dialog tells you when the first step goes to a role or group instead of a person.
- People who are invited, suspended or retired appear disabled in assignee pickers.
- Formulas, names and text you type keep their own direction on right-to-left screens.
- The workflow designer fits the window and lays out diagrams that have no layout yet.

### For administrators

- The API now lives under `/api/v1`.
- Push notifications stay off until you set `WEB_PUSH_ENABLED=true` for the API and the worker; the [notifications page](/docs/notifications) lists what else to check.
- The back-office lists the outgoing e-mail the platform sent.
