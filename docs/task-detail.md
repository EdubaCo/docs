---
id: task-detail
slug: /task-detail
title: Task detail — working a task
sidebar_label: Task detail
sidebar_position: 3.5
description: The screen where you actually work a task — the workflow stepper, the Overview / Activity / Files / Comments tabs, and how to fill in and submit your step.
---

# Task detail — working a task

**Task detail** is the screen you land on when you open a task from
[My Work](./my-work.md), a [project](./projects.md), or a notification. My Work
tells you *what* is waiting for you; this screen is where you actually *do* it.
Everything you need for one step of a workflow — the history, the files, the
conversation, and the form you submit — lives here.

## The header

The top of the screen tells you which task you are on and where it sits:

| Element | Meaning |
| --- | --- |
| **Breadcrumb** | The trail back to My Work or the task's project. |
| **Task name** | What the step is asking for. |
| **Workflow** | The workflow this task's run follows. |
| **Status** | Whether the task is still active or already finished. |
| **Due / SLA** | When the step is due; overdue and at-risk tasks are flagged. |
| **Assignment** | Who the task is assigned to right now. |

You can copy a direct link to the task, or open the underlying run, from the
header's actions. As everywhere in Eduba, **you only see the actions your
permissions allow** ([policy rules](./policy.md)).

## The workflow stepper

Below the header, a compact stepper shows the whole run at a glance: which steps
are done, which one is waiting, and how far along the run is. Expand it to see a
vertical, per-step view with the actor and outcome where available —
useful when you need to know why the task reached you in its current shape, and
which step is *your turn*.

When a workflow has phases, their names stand above the steps, with the current one marked.

## The tabs

The body of the screen has four tabs:

- **Overview** — your turn, the last thing that happened, the task description,
  its details, and its documents. This is where you act.
- **Activity** — one interleaved feed of the whole task: step completions,
  system events, comments, and file changes, newest first. Filter it by
  *Steps*, *Comments*, or *Files* when the feed gets long.
- **Files** — every document on the task with its full version history:
  who uploaded each revision and when, plus in-browser preview for supported
  file types. Documents handed off from the project carry a lineage badge,
  documents revised during the run are marked as modified, and AFC-locked
  documents display an **AFC** lock indicator.
- **Comments** — the discussion thread for this task.

If you may edit the task, the task's details also hold its **Progress weight
(hours)** and **Planned start**. The weight sets how much the task counts in the
project's progress; without one, the time allowed for its steps counts. The plan
starts on the planned start, or when the work started if you set none.

The details also show the **Task due date**. If you may edit the task, select
**Change**, pick the new date and give a reason. The people who hold its open
steps are told, and the change stays in the task's history. You cannot change the
date of a finished or cancelled task.

## The decision record and the discussion

Two kinds of text sit on a task, and they behave differently.

- **The record.** The note someone sends with a decision, and the reason a step
  was sent back or taken back, belong to the step they were written on. They are
  part of the task's history, so nobody can delete them, not even the author or
  an administrator. When a step went back and was done again, the newest attempt
  is shown and the earlier ones fold under **Earlier attempts**, each with its
  own note, files and answers.
- **The discussion.** Under the steps, **Discussion** is a thread for what people
  say about the task. Anyone who can open the task can write in it, and can pick
  a step with **About** so the comment names it. The author or an administrator
  can remove a comment; the thread then shows *Comment removed by its author* (or
  *by an administrator*) in its place, without the text.

## People's names and their cards

Wherever this screen names a colleague (in **Activity**, **Comments**, the file
history, the **People** card, or the notice that a step is assigned to someone
else), the name opens a small card about that person. Point at the name for a
moment, tap it on a phone or tablet, or move to it with the keyboard and press
**Enter**. To close the card, press **Esc**, tap somewhere else, or move the
pointer away.

The card shows the person's picture, their name with their form of address
(for example *Dr.*), an **Admin** tag for workspace admins, their job title,
and their org unit with its head. Email, phone and location appear only when
they are visible to colleagues in your workspace.

If the person has set a status, the card shows its emoji and text. While they
are away (an active **Away & delegation** period), the card shows **Away
until** with the date and who covers for them. The reason for the absence is
never shown.

The card also says **Online** when the person has had Eduba open in the last
minute and a half, and **Offline** otherwise. It is checked again every 30
seconds while the card is open. The line is missing when the person hides their
online status or your workspace has switched it off. The card never shows when
someone was last here.

A person with no uploaded picture gets a pattern drawn from their account, so
the same person looks the same everywhere. A deleted user appears as *Deleted
user* and has no card. An automation (machine user) carries an **Automation**
tag.

### On other screens

The same names and pictures appear across Eduba: a run's **Timeline**, a
project's **Tasks** and **History**, **Team work**, the **My team** list on
**Home**, **Linked work**, a document's **Revision history**, and the activity
list in the **My Work** preview. They work the same way as here.

Some names sit inside a row that opens something: a **My Work** row, a
colleague in **My team**, a line of the run **Timeline**. A click or tap there
opens the row. To see the card, point at the name with a mouse. On a phone or
tablet, open the task and tap the name there.

## Your turn — filling in and submitting the step

When the task is waiting on **you**, Overview leads with the *Your turn* action
card. It contains the form the workflow's step defines — typically a decision
(for example *approve*, *approve with minor comments*, or *reject*), a comment
box, and optional attachments.

- **People** — the task's people are shown as a short line under the header. If you may change them, **Edit** opens a window with the pickers.
- **Assign-team (staffing) steps** — when a workflow reaches a staffing step,
  the card asks you to pick the task's **Due date**, and — for workflows that include a review subflow — optional
  review gate actors (**Supervisor**, **Checker**, **Approver**, chosen as a
  person, a user group, or *Same as reviewer*). Later workflow steps route to
  the people you pick here.

Under the decision, **After you decide** lists where each outcome leads: the next step and who has it, or that the task closes. An outcome the workflow does not settle by itself has no row.

To complete the step:

1. Read the digest of what happened last and check the files you need.
2. Complete the fields shown, including a decision or comment if the step requires them.
3. Attach files if the step supports them and they are needed.
4. **Submit.**

Eduba records your submission to the run's audit trail and advances the run to
its next step. The task may continue through additional steps; a completion banner appears when the task finishes.

If the task is **not** waiting on you — someone else holds it, or the run has
already finished — the same card is read-only. You may be able to view or comment according to your access.

### A form with several pages {#form-pages}

A long form can be split into pages. Their titles are in a row above the form;
on a phone you see **Page 2 of 4** and a **Pages** button that opens the list.

- **Next** checks the page you are on. If something is missing or wrong, the
  page stays open and shows what to correct.
- **Back** goes to the page before, and so does your browser's or phone's own
  Back. Nothing you entered is lost.
- Choose a title to open any page, also when you do not know an answer yet. A
  page you left with something missing carries a warning sign.
- The decision is on the last page, together with the note, files and signature
  the step asks for. If a page still has a problem when you send, that page
  opens.
- Going to another page saves your draft. When you open the step again, also on
  another device, you are on the page where you were. If that page is no longer
  needed, the one before it opens.

A page can depend on an earlier answer. When it is not needed, it is not in the
list.

## Saving a draft {#draft}

Select **Save draft** to finish the step later. A form with several pages is also
saved each time you go to another page. The draft keeps the fields, the
note and the answers of a linked form, even when some are missing.
Open the step on your phone or another computer and you go on from there. Under
the button you see when it was saved.

- Only you can read your draft, and only while the step is yours to answer.
- A file you add to the step is a file of the task straight away, also without a
  draft. A signature is not saved.
- If you saved the draft on another device in the meantime, Eduba shows what
  differs. **Use the saved one** takes the other version; **Keep what is here**
  saves yours over it.
- The draft is deleted when anybody submits the step, when it is sent back or
  handed over to somebody else, and when the task is cancelled.

Drafts saved before this were kept in one browser only. If your browser has one,
the step offers it: **Use it** saves it to your account, **Discard** deletes it.

## Signing a step {#sign}

Some steps ask for your signature. Draw it in the box under your name, with a
finger, a pen or the mouse, and select **Clear** to start again. If you cannot
draw, tick **Sign without drawing**; the record then says so. If the step does not
offer it, hand the step over to somebody else. You sign each time:
Eduba does not keep your signature for the next step, and a draft leaves it out.

- The signature stays with the step, beside your name and the time. Nobody can
  change it.
- Everyone who can read the answers on the task sees it in the step's record. It
  is also in the [record of the run](./run-inspector.md), on screen and printed.
- It is kept when your account is deleted. The name beside it then reads
  *Deleted user*.
- It is a mark drawn by hand, not a certified electronic signature. What shows who
  answered is the sign-in.

## Working without a connection {#offline}

On a phone or a tablet, or where Eduba is installed as an app, you can open your
own steps and answer them without a connection. Open Eduba once while you are
connected, so that your steps are on the device.

- **What works:** up to 30 of your open steps, with their form, the earlier
  answers, your draft, a signature, and photos you add. Drawings and other files
  need a connection.
- **Decisions on a task with files:** a step where you choose a result, such as
  approve or reject, needs a connection when its task has files, so that you can
  open them first. It is not on the device.
- **On a weak signal:** when nothing loads, Eduba opens what is on the device after
  a few seconds and shows **Offline** at the top.
- **What you see:** the step says **Waiting to be sent**, and so does the bar at
  the top. It no longer counts as your turn. Select **View** to read your answer, change it or withdraw it. To change
  a signed answer, you sign again.
- **When it is sent:** by itself, as soon as Eduba is open and connected. On an
  iPhone nothing is sent while Eduba is closed, so open it again when you have a
  signal. On other phones, do the same to be sure.
- **When it is not sent:** the step was done, went to somebody else or was paused,
  you saved a newer draft elsewhere, or its form or choices changed. You then see
  your answer and what is there now, and decide. A new comment or file does not
  stop your answer; Eduba tells you about it after sending.
- **The time:** the record shows when you answered, by your phone's clock, and when
  the answer arrived. If the phone's clock was wrong, it shows only the arrival.
  Deadlines go by the arrival, so an answer given in time without a signal can
  still show as late.
- **How long it stays:** answers that were not sent within 7 days are deleted from
  the device, and so is everything else Eduba kept there. Signing out deletes it at
  once, and asks first if an answer was not sent.

Anyone who can unlock your phone can read what is kept on it, so keep it locked. An
administrator can [turn offline answers off](./security.md).

## Sending a step back {#send-back}

When the person before you has to fix something, select **Send back** on your
step, write what needs fixing under **Reason**, and confirm. The reason is
required. The rest of your form is not checked.

The step returns to the person who did it, in **My Work**, with the usual
notification of a new assignment. Your reason stays on the step you sent back,
marked **Sent back**, and nobody can delete it. Their form starts with what they
sent last time, but they make the decision again and attach any files again.
When they submit, the task moves on as the workflow sets, normally back to your
step.

The button is there only when your step is the task's only open step and the
run reached it straight from a step where a person recorded an answer. It is
missing, for example, after a parallel split, a subflow or a step that did
something in another system.

## Pausing the work {#pause}

Pause a task when the work should wait, for example until a customer answers.
Open the task's actions menu, choose **Pause…**, write the **Reason** and press
**Pause**.

While it is paused:

- Open steps stay with their holders, but nobody can submit, claim, send back,
  take back, hand over or remind. Reading, comments and saving a draft still
  work.
- Deadlines, reminders and automatic steps wait, and
  [performance figures](./workflow-designer.md#performance) leave the time out.
- Everyone who opens the task sees who paused it, when and why. The people
  holding its open steps get a notification.

To go on, press **Resume** in the notice. Each open step then has the time it
had left: with a [working calendar](./settings.md#working-calendar), the working
time that was left. You can also cancel a paused task.

These people can pause and resume a task:

- the person who created it
- the project manager and their deputies
- members of the project's team whose role has **Pause and resume work**
- the head of a unit above the task's creator, responsible or reviewer
- workflow admins and workspace administrators

Holding a step is not enough. A role that denies **Pause and resume work** takes
it away in every case.

### Pause for a change request {#pause-for-change-request}

A change request started as a [linked task](./workflow-designer.md#change-request)
does not pause the main task on its own. If you may pause the task, the dialog
that starts the linked task has **Pause this task until the new one is done**.
Choose it, and the main task goes on by itself when the linked task is completed
or cancelled. If several linked tasks hold it, it goes on after the last one. If
someone also paused it by hand, it stays paused until someone resumes it.

Resuming by hand ends the pause even if a linked task is still open.

## Banners and operational notices

Task detail surfaces status notices directly above the form when a task needs
special attention:

- **Paused** — shows who paused the work, when and why, and which linked task it
  waits for. See [Pausing the work](#pause).
- **Input superseded** — appears after a [customer revision reset](./projects.md)
  replaces a project input this task used, showing the old and new revision
  numbers, who applied the reset, and the recorded reason.
- **Step failed / Unassignable step** — explains why the run cannot advance on
  its own and lets a blocked participant choose **Ask admin to look** to
  escalate the failure with an optional note (see [Run inspector](./run-inspector.md)).

## Related

- [My Work / Task inbox](./my-work.md) — the inbox this screen is opened from.
- [Your first task](./getting-started/your-first-task.md) — a guided
  end-to-end pass.
- [Run inspector](./run-inspector.md) — inspecting the full run, node
  payloads, and timeline.
- [Projects](./projects.md) — the task in the context of the whole case.
