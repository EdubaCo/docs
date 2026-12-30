---
id: workflow-assignees
slug: /workflow-designer/assignees
title: Choosing an assignee
sidebar_label: Choosing an assignee
description: Decide who receives a human workflow step.
---

# Choosing an assignee

Select a human step to choose who will receive it in **My Work**.

<img className="workflow-shot--light" src="/img/workflow-guide/assignee-en-light.jpg" alt="The Decision panel with This task and Task responsible selected" />

<img className="workflow-shot--dark" src="/img/workflow-guide/assignee-en-dark.jpg" alt="The Decision panel with This task and Task responsible selected" />

| Choice | Who receives the step |
| --- | --- |
| This task | The person currently named Responsible or Reviewer on the task. Fill that slot before the step opens. |
| From the task | The person who created the task, that person's manager, or the project manager. The manager is the head of the creator's unit in the [org chart](./roles-org.md); if the creator heads the unit, or it has no head, the head of the unit above. The project manager is the one the project stores; while they are away (a [delegation](./delegations.md) is running) or their account is not active, a deputy takes new steps. A step that is already open stays with the same person when the org chart or the project manager changes; whoever is the project manager now may take it over. |
| Role | Current holders of the role throughout the workspace. A role is not restricted to the project's team. |
| User | One selected person. |
| Group | Members of the selected group. |
| Dynamic | A person determined from data produced while the workflow runs. |
| Rule | A configured assignment rule. |
| Advanced | A structured assignment for cases the other choices cannot express. |

With **Dynamic** or **Advanced**, the step reads its person from a value such as `review_1__approver`. Publishing refuses a value that nothing sets, or that a later step sets, because the step would open with nobody assigned. It also refuses a step set to a person, role or group while none is chosen.

To let someone pick the people when the work starts, ask for them in a form: the form of **Start**, or the form of an early step. Give each person a drop-down whose options come from **People**, and mark it required. Then set the later steps to **Dynamic** and choose the matching field. The **Internal engineering review** subflow takes its supervisor, checker and approver the same way, in its inputs. A date field can also become the task's due date.

The older **Assign team** step did this job. It is no longer offered, and a workflow that still has it cannot be published again until you select the step and press **Convert to a form step**. That creates the form and points the later steps at its answers. Published workflows and running tasks keep working.
