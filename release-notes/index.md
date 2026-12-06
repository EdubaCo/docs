---
id: release-notes
slug: /
title: Release notes
sidebar_label: Release notes
description: What changed in each Eduba release, newest first.
---

# Release notes

What changed in each release, newest first. The user menu shows the version you are running, for example **Version 0.1.0+7e687a2b**: the number is the release, and the part after the plus sign identifies the exact build.

## 0.1.0 {#v0-1-0}

*6 December 2026. The first numbered release.*

### New

- **Choose a person when you create a task.** A workflow can ask for people on its start form, for example the responsible engineer. The steps assigned to that field go to the person you pick, and you can change the person later from the task page.
- **Install Eduba as an app.** The web app can be installed from your browser's install prompt or menu and opens with its own icon.
- **A failed integration step becomes a task.** When a step that talks to another system fails, a person gets a task to retry it or give it up.
- **Delivery e-mail carries the documents.** Documents you deliver by e-mail are attached to the message.
- **Version and release notes.** The user menu shows the version, and **What's new** opens this page.

### Improved

- The inbox can show the tasks you created or are responsible for, and clicking a row opens the task.
- The task page updates its steps as they happen. The New task dialog tells you when the first step goes to a role or group instead of a person.
- People who are invited, suspended or retired appear disabled in assignee pickers.
- Formulas, names and text you type keep their own direction on right-to-left screens.
- The workflow designer fits the window and lays out diagrams that have no layout yet.

### For administrators

- The API now lives under `/api/v1`.
- The back-office lists the outgoing e-mail the platform sent.
