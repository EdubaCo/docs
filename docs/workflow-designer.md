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
sourceHash: 0a6998c5c982be00dede3244ac38e9abe2e169bab765cdfde0e216fbb7078988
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

## Work on the canvas

On a wide screen, the **Blocks** panel stands open beside the canvas. Press the pin to close it to a strip of icons; the designer remembers your choice on this device.

- **Find the right block**: point at the **i** beside a block, or tap it. It says what the block does and how it differs from similar ones.
- **Name a step**: place a step and type its name. Enter saves it, and Escape keeps the name it came with. Double-click a step to rename it later. Its names in English and Persian are in the step's panel, under **Advanced**.
- **Choose who does it**: press the person or role shown on the step.
- **Add and connect**: select a step to see its tools. You can add the next step, connect it to another step, or delete it. **More** adds a branch, parallel paths, a wait, an end or a note, and changes a **Branch** into a **Parallel** or back.
- **Weigh a step**: progress counts a step by the hours it is allowed. If its real share is different, type it under **Advanced** in **Progress weight (hours)**. It applies to tasks started from the version you publish next.

**Undo** takes back one change at a time. A published version cannot be changed. On a phone you can view the workflow, but not edit it.

## Blocks you will use first

**Start** and **End** bound the path. **Decision** asks a person to choose an outcome; **Branch** routes using that outcome. **Parallel** and **Join** split and reunite work. **Assign team** fills a task's Responsible and Reviewer slots. **Notification** sends an alert, **Wait** pauses for a configured duration, and a **Subflow** reuses a published set of steps. AI advisory blocks can prepare information for a person to review.

You can draw the path before a subflow exists. In the blocks panel, under **Subflows**, add an **Empty subflow**, then name and connect it like any step. Select it when you are ready, and use **Choose a subflow** or **Create a new one**. A new one opens as a draft, and becomes usable once you publish it. The step keeps its name, place and connections, and one **Undo** takes the link back. You can save a draft with an empty subflow in it, but you cannot publish it.

For a reusable sequence, see the [Subflow library](./subflow-library.md). To start work from a published definition, see [Creating work](./creating-work.md).

## Let people pick several values in a form

In the form designer, **Checklist** prints every option. For a long list, such as people or skills, add **Multi-select (searchable)** instead: the person types to narrow the list, presses Enter to pick, and each pick appears as a chip that can be removed. Write the options yourself, or take them from people, roles, groups or the task's documents. A branch can test the answer with `list contains(field, "value")`.

## Stop outdated work before a decision

Add **Check input revisions** before a step that releases work. It checks whether the project inputs handed off to the work are still at their latest revision, and gives a status: `current` or `superseded`. Put a **Branch** after it, and send `superseded` work back to the person who must update it.

In a task's workflow it checks that task. In a project's workflow it checks every task of the project. It only sees inputs that were handed off to a task, and it changes nothing itself: use [Apply customer revision](./projects.md) to bring the work up to date. That restarts the task's workflow, and the status stays `superseded` until then. In a long workflow, send `superseded` work to a decision step instead, so that a responsible person can also accept it with a note.

## Ask for a list of rows in a form {#form-rows}

To collect several items of the same kind, such as the parts of a request, add **Repeating rows** to the form and drop the columns into it. A list takes 1 to 8 columns: text, number, date, checkbox, a select with options you write yourself, or a person. The person presses **Add a row** for each item, up to 50 rows, and a finished step shows the answer as a table. Turn on **Required** to ask for at least one row.

A branch can test how many rows were added, for example `count(request__parts) > 3`. In the condition builder, choose the entry that ends in "(number of rows)". A branch cannot read a single cell.

## Repeat a step for each row or person {#repeat}

When the number of parts or people changes from order to order, draw the step once and repeat it. Select a **Task**, **Decision** or **Review** step, or a subflow, and choose under **Repeat**:

- **For each row of a list**: one copy for each row that was filled in. The list comes from a form earlier in the workflow, see [Ask for a list of rows in a form](#form-rows). **Name of each copy** chooses the column that is shown after the step name, as in "Inspect the part: Housing". Whoever holds a copy sees its row above the form.
- **For each person**: one copy for each person you add. For a role or a group, everyone in it at that moment gets a copy, and only they can do it.

All copies open at once, and work goes on when the last one is done. There can be 50 at most: with more, none opens and the step becomes a task that says why. An empty list is passed over. A row or a person added later gets no copy.

To give each row to somebody else, add a **Person** column to the list. Then choose that column as the step's assignee, under **From a field**. A row with no person opens a step that nobody holds: the task says so, and someone who manages people can name somebody.

To ask everyone for approval, choose **Outcome** under **Approval** and tick what counts as approved. A **Branch** after the step can then ask **All approved**. Turn on **Stop at the first rejection** to close the open copies as soon as someone rejects. The people who held them are told.

A repeated subflow needs to know which row or person it is for. Press **Edit inputs** and set an input to **From the row**. A repeated step cannot have another repeated step in it, and work cannot be sent back into one.

## Send documents by email {#email-deliver}

**Send documents by email**, under **More**, emails the documents of the task to one address, for example a finished report to your customer. In the step you write the address, the subject and the message, and choose which documents to attach. A document that was formally issued goes at its issued revision, any other at its latest upload.

The address is written in the step itself. No answer in a form can change it, so nobody who fills in the work can send your files elsewhere. For several people, use a mailing list address.

**Needs an approval first** is on: a **Decision** step must come before this one on every path, or the workflow does not publish. The check cannot know which answer means yes, so put a **Branch** after the Decision and draw this step on the approved line. A repeated Decision does not count.

The documents are read as the person who last completed a step, so that person must be allowed to open them. If the email cannot go, for example because the documents are too large or the server refuses the address, a task opens with the reason. **Retry** sends again, and **Abandon** ends the work. A sent step means that the mail server took the email, not that it was read.

## Use the same fields in several forms

When several forms ask for the same fields, such as a supplier's details, keep them once as a **reusable group**.

To make one, open **Forms**, choose **Reusable groups**, and press **New group**. You can also start from a form: select a group in it and press **Save as reusable group**. If the group cannot be reused as it is, the message names the field and the reason. For example, a field of the group cannot depend on a field outside it.

To use one, open a form and choose the **Reusable groups** tab beside **Fields**. Drag the group into the form, or press it. Only published groups are listed.

Inside the form, the group's fields are locked. You can change the group's title, place, width, condition, and the keys of its fields. If you use a group twice in one form, the keys of the second copy get a number, such as `phone_2`.

To change the fields themselves, open the group, edit it, and publish it. This does not change the forms that already have it: each form keeps the version it was given. The publish window lists those forms.

When a newer version is out, the group says so inside each form. Open the form, select the group, check what would be added, changed and removed, and press **Update**. The form keeps the keys its fields have. Then publish the form. An archived group offers no updates, and the forms keep its fields.

To give one form fields of its own, select the group and press **Unlink from the reusable group**.

A page of a form can hold a reusable group, but a reusable group has no pages of its own.

## Split a long form into pages {#form-pages}

Press **Add page** under the form. What the form has becomes page 1, and page 2 is empty. Give each page a title, in both languages if you use both, and drag fields from one page to another. The row of titles above the form takes you to a page.

Select a page to change it on the right:

- **Condition**: with **Show if**, the page appears only when an earlier answer asks for it. The answers on a hidden page are not sent.
- **Order**: **Move up** and **Move down**.

**Delete** removes a page with its fields. When only one page is left, its fields go back to the form. **Undo** takes back either.

A form can have 2 to 20 pages. You can publish it once every page has a title and at least one field or text. **Preview** shows the pages one at a time, as people see them. [A form with several pages](./task-detail.md#form-pages) says how it is filled in.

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

## Test a workflow {#tests}

In **Try it**, go through the workflow once, step by step. Then type a name and press **Save as a test**. The test keeps the answers you gave and the steps that followed.

After you change the workflow, press **Run tests**. A test that goes another way names the step where it happened, and says so when a step, a field or an answer is no longer there. The tests run again when you publish. A failed test is a warning: you can still publish.

Tests start no task and send nothing. They are saved in the workflow, so a copy or a pack made from it has them too. Use made-up answers, not the data of a real customer.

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
