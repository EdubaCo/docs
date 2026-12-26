---
id: workflow-designer
slug: /workflow-designer
title: Workflow designer
sidebar_label: Workflow designer
sidebar_position: 6
description: Design, version, and publish the workflow definitions that runs are created from.
sourceFiles:
  - packages/blocks/src/human-decision.ts
  - packages/workflow-modeler/src/react/AssigneeField.tsx
  - packages/workflow-modeler/src/react/WaitTimerConfig.tsx
  - packages/workflow-modeler/src/react/PropertiesPanel.tsx
sourceHash: b7a4409c5c53a1a42ac18ee703a52fa753c9e84f74f1963c9f193c9a0b383a6f
---

# Workflow designer

Use the designer to turn a process into steps, people, and paths. You can build a workflow without editing code or BPMN files. You need the **designWorkflow** permission to open it and **publishDefinition** to publish.

If this is your first design, follow [Your first workflow](./workflow-first.md). For branch rules, see [Conditions with FEEL](./workflow-feel.md). For deciding who receives a step, see [Choosing an assignee](./workflow-assignees.md).

## Build and publish

1. Give the workflow a name that people will recognize when creating a task.
2. Add a **Start**, the work steps, and an **End**. Connect each step in the order work should happen.
3. Choose who receives each human step. If you choose **This task**, make sure the task's Responsible or Reviewer slot will be filled.
4. Where the path depends on a decision, add a **Branch**. Name its exits, enter conditions, and set a default exit. See [Conditions with FEEL](./workflow-feel.md).
5. **Validate** and resolve the reported errors. Check that every path reaches an End and that each human step has an assignee.
6. **Publish**. Create a task from the published workflow in **My Work** and follow its steps. A running task keeps the revision with which it started when you later publish another revision.

## Blocks you will use first

**Start** and **End** bound the path. **Decision** asks a person to choose an outcome; **Branch** routes using that outcome. **Parallel** and **Join** split and reunite work. **Assign team** fills a task's Responsible and Reviewer slots. **Notification** sends an alert, **Wait** pauses for a configured duration, and a **Subflow** reuses a published set of steps. AI advisory blocks can prepare information for a person to review.

For a reusable sequence, see the [Subflow library](./subflow-library.md). To start work from a published definition, see [Creating work](./creating-work.md).

## Let people pick several values in a form

In the form designer, **Checklist** prints every option. For a long list, such as people or skills, add **Multi-select (searchable)** instead: the person types to narrow the list, presses Enter to pick, and each pick appears as a chip that can be removed. Write the options yourself, or take them from people, roles, groups or the task's documents. A branch can test the answer with `list contains(field, "value")`.

## Stop outdated work before a decision

Add **Check input revisions** before a step that releases work. It checks whether the project inputs handed off to the work are still at their latest revision, and gives a status: `current` or `superseded`. Put a **Branch** after it, and send `superseded` work back to the person who must update it.

In a task's workflow it checks that task. In a project's workflow it checks every task of the project. It only sees inputs that were handed off to a task, and it changes nothing itself: use [Apply customer revision](./projects.md) to bring the work up to date. That restarts the task's workflow, and the status stays `superseded` until then. In a long workflow, send `superseded` work to a decision step instead, so that a responsible person can also accept it with a note.

## Ask for a list of rows in a form

To collect several items of the same kind, such as the parts of a request, add **Repeating rows** to the form and drop the columns into it. A list takes 1 to 8 columns: text, number, date, checkbox, or a select with options you write yourself. The person presses **Add a row** for each item, up to 50 rows, and a finished step shows the answer as a table. Turn on **Required** to ask for at least one row.

A branch can test how many rows were added, for example `count(request__parts) > 3`. In the condition builder, choose the entry that ends in "(number of rows)". A branch cannot read a single cell.

## Raise a change request while work continues {#change-request}

Publish the change request as its own workflow and add it under **Linked tasks** in the main workflow. People can then start it from a running task at any moment, and the two are linked. The main task is not paused unless the person who starts the change request chooses [**Pause this task until the new one is done**](./task-detail.md#pause-for-change-request). Where it must always wait, add an **Await linked tasks** step.

## Ask for a signature

Turn on **Ask for a signature** on a step that a person completes, for example a release or a hold point. The person draws a signature each time before the step can be finished, on a phone or a computer. On a step with decisions, **Only for these decisions** limits it to some of them, for example only to *approve*. A step that asks for one cannot be approved from a list.

**Allow signing without drawing** is on. Turn it off only where a drawing is truly needed, because a person who cannot draw then has to hand the step over to somebody else.

It is a mark drawn by hand, beside the name of the signed-in person and the time. It is not a certified electronic signature. If a contract or a regulation asks for one, use a signing service for that document. [Signing a step](./task-detail.md#sign) says who sees it.

## Ask for a file or set a time limit

To make a person attach a file, link a form to the step and add a required file field to it. To limit how long a step may take, set **Time allowed (hours)**. If your workspace has a [working calendar](./settings.md#working-calendar), only working time counts, and each 24 hours are one working day. **Try it** shows when the deadline of each step would fall if the workflow started now.

Older steps may still have **Require a file** or a fixed date under **Due by (SLA)**. Both are marked **Deprecated setting**. Published workflows keep working with them, but you must clear them before you publish a new revision:

- **Require a file**: if the step has no form and no text, number or yes/no fields of its own, press **Replace with a file field**. The designer creates the form and links it. Otherwise, or if the step asks for the file on some decisions only, follow the note under the setting.
- **Due by (SLA)**: clear the date and use **Time allowed (hours)** or the task's due date.

## See how a workflow performs {#performance}

In Pro view, open **Performance** from the menu. For one workflow, or one run of it, the page shows:

- the median time of each step, and the median wait for an approval
- how many times a step ran again because the work came back
- steps that passed their deadline
- the open steps and who holds each

With a [working calendar](./settings.md#working-calendar), these times count working time only, and a day is one working day. How long an open step has been open is always the full time.

You see your own steps and, if you head a unit, those of the people who report to you. A tenant administrator sees everyone's. A run you may open in full is shown in full.

## Move a late step to someone else

A late step stays with its own assignee, who gets a reminder. To hand it over instead, use **If late, move to**, which appears once **Time allowed (hours)** is set. Press **Add a person** and pick who gets the step, in order: you can choose a person, a role or a group, as you do for the assignee.

- The step moves to the first person when the time runs out, then to the next one each time the same number of hours passes. The last person keeps it.
- Each new person gets a notification. If someone had claimed the step, the claim is released.
- The due time does not change, so the step still shows as late.

This applies to task, decision and review steps, and takes effect in tasks started after you publish.

## Export and import workflows as a file {#export-and-import}

You can take workflows to another workspace, or keep a copy, as a file. You need **designWorkflow** to export and to import.

### Export

1. In the workflow list, select **Export** in a workflow's menu, or above the list to pick several.
2. Tick the workflows that belong in the file. What they use comes along: the subflows they call, their forms, and their roles. **Comes along** lists it.
3. Check **Left out**. A file never names a person, a group, a project, a document or a customer, so a step that points to one loses that setting. **Look at these before you share it** lists texts with a member's name or an address in them; those stay as they are.
4. Select **Download**.

The file holds the published version of each workflow, or the draft if it was never published. If you see **These stop the export**, a step holds something that a file cannot carry, such as a password or a formula. Change that step, publish, and export again.

If you may manage people, **With their permissions** adds what each role is allowed to do. It is off unless you export from the Roles page.

### Import

1. In the workflow list, select **Import** and choose the file. If the marketplace opens first, choose to upload a file.
2. Each item is one row. Choose what happens to it: create it, keep both, use the one you already have, or leave it out. An import never changes or deletes anything that is already in your workspace.
3. For each role, choose one of your own roles, or create it. Only somebody who may manage people can create roles. A new role starts without permissions: tick the ones to give.
4. Select **Import**. Everything arrives as a draft. Publish the items in the order that the result shows.

A step that lost its assignee in the export needs a new one before you can publish the workflow.

A file is not a pack. It is not signed, so the preview shows **Not certified**, and it gets no updates. Import only files from people you trust, and look at the workflows before you publish them. For packs, see [Pack management](./packs.md).

## Short glossary

The canvas stores a **BPMN** process behind the scenes. A *gateway* is the diagram name for a Branch, Parallel, or Join. A *sequence flow* is a connection between steps. You do not need to edit BPMN XML to build or publish a workflow.
