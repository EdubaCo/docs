---
id: projects
slug: /projects
title: Projects and portfolio
sidebar_label: Projects
sidebar_position: 5
description: Create projects and track their tasks, runs, documents, and activity.
---

# Projects and portfolio

A project groups related tasks and product runs. Open **Projects** to search and filter the portfolio, see counts of open tasks and active runs, and open an individual project. A project can also be pinned for quicker access from the sidebar.

## Create a project

1. Open **Projects** and select **New project**.
2. Enter a project name. Everything else is optional and stands under **Advanced**. Add a type and customer if useful. If the customer is new, type its name: it is added to [Customers](./customers.md) with the project.
3. If available, choose a workflow and revision series. If you cannot start workflow runs, the project is created without a pinned workflow.
4. Select **Create project**. Open the resulting project to see its details.

Available fields and actions depend on your permissions and workspace configuration. If creation fails, check the entered details and ask a workspace administrator to check your access.

## The customer's logo

When a project's customer has a logo, the project page shows it in place of the project's initials. The projects list does the same; to see initials there instead, turn off **Show the customer's logo instead of the project's initials** in **Preferences → Display**. This choice applies only to you.

To change or clear a project's customer, select the pencil, **Edit project**, on the project page.

## Follow project work

On the project page, use **Tasks**, **Product runs**, **Documents**, and **History** to inspect related work. Filter the task list by priority, open a task for its details, and use the project description to record context. **History** shows who did what and when: tasks created, paused, resumed, handed over or cancelled, changed due dates, and changes to the project's target date, status, unit and customer, with the old and the new value. The documents tab shows project documents; see [Documents](./documents.md) for upload and sharing instructions.

You can pin or unpin a project from its card or project page. Pinning changes your navigation shortcut; it does not assign a task or change its workflow.

## What a project manager may do {#manager-rights}

The project manager and their deputies may do these on their own project, without a role that allows them:

- change the project's target date, with **Edit project**;
- add a task to the project;
- change a task's due date and planned start, and cancel a task;
- hand an open step over to somebody else, with a reason;
- change who holds a place in a task;
- [pause and resume](./task-detail.md#pause) the work.

They cannot decide, check or approve a step that belongs to somebody else, and cannot give such a step, or a place in a task, to themselves. On other projects they may do only what their roles allow. The history records that they acted as project manager, and a role that denies an action takes it away here too.

## The project's people {#people}

The **Team** tab lists who is on the project, with their part (manager, deputy, member or viewer), how many steps each holds now and how many of those are late. People who worked on its tasks without a part are listed below them. The project's header names the manager; **New project** has a **Manager** field, filled with you.

The manager, a deputy, or somebody whose role allows it can:

- **Add people** in one part, and change a part;
- remove somebody. If they hold open steps, Eduba asks who takes each one first;
- **Change the manager**, choosing what the old manager stays as and whether their open steps move to the new one. This needs the manager or a role that allows it.

On a task of the project, when somebody else holds the open step, the manager sees who holds it and when it is due, and can remind them, hand the step over, pause the work or cancel it.

## Assign and reopen work

Where available and permitted, select tasks and use the bulk assignment action to set a responsible person and/or reviewer. The workflow determines which later steps use those assignments; see [Creating work](./creating-work.md).

For workflows that support project rounds, eligible tasks can be selected for reopening. A reopened task retains its identity and documents and starts a new run in a new round. A task whose current round is still running cannot be reopened yet. If the action is unavailable or rejected, check the task state and your permissions with an administrator.

## Inquiry deadline and extension requests

When a project tracks an inquiry stage and deadline, the project page shows an **Inquiry deadline** card with the current stage and due date. Authorized participants can request a deadline extension by picking a requested date and submitting; an authorized reviewer can then **Grant requested date**, **Decline**, or **Grant other date** with an alternative deadline.

## Customer revision reset

When a customer issues a newer revision of a project input document, upload the new revision on the project's **Documents** tab first. Documents whose earlier revision is still used by tasks display a stale-input indicator.

To bring affected work onto the new input:

1. Open **Apply customer revision** from the project page or the updated document's row.
2. Select the changed project inputs. Eduba computes and pre-selects the tasks still working off an earlier revision of those inputs; you can add other project tasks or uncheck tasks that do not need rework.
3. Review the previewed effects before confirming:
   - Affected tasks receive the latest revision of each selected input.
   - Any in-flight work on those tasks is cancelled; already completed work stays in the project history.
   - **AFC** (Approved For Construction) locks on the affected tasks' documents are lifted so new revisions can be uploaded, while unaffected tasks remain locked.
   - Previously issued transmittals remain unchanged in history; revised deliverables go out on the next transmittal.
   - Depending on the project's workflow state, Eduba either starts a fresh delivery run (if the previous run finished) or reopens the tasks in the current round; projects without a workflow record the change without starting a run.
4. Enter a required **Reason** and select **Apply**. The reason is recorded in the project history and shown on each affected task's **Input superseded** notice.

## Related

- [My Work](./my-work.md) — find tasks assigned to you.
- [Task detail](./task-detail.md) — inspect a task and its progress.
- [Documents](./documents.md) — upload inputs, manage revisions, and review AFC locks.
- [Run inspector](./run-inspector.md) — inspect project runs and stalled rounds.
- [Getting started](./getting-started.md) — learn the main concepts.
