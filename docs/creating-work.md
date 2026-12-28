---
id: creating-work
slug: /creating-work
title: Creating tasks and product runs
sidebar_label: Creating work
sidebar_position: 4
description: Start a task from a published workflow and assign its work.
---

# Creating tasks and product runs

Creating a task starts its governing workflow run. You need the `createTask` and `startRun` capabilities and an available published workflow. An administrator can help if either permission or a suitable workflow is missing. A project manager or deputy can add a task to [their own project](./projects.md#manager-rights) without these capabilities.

## Create a task

1. In **My Work**, select **New task**. You can also start from a project's task tab; in that case the project is already selected.
2. Choose a published workflow and continue. Each workflow shows its diagram and number of steps; the eye button opens a large preview with a **Use this workflow** button.
3. Enter the task name and select its project. If the project you need does not exist yet, choose **+ New project…** in the project list to create it without leaving the form.
4. If the workflow has a start form, fill it in: it is where the workflow asks who does each step.
5. Open **Advanced** if you need more: the due date (a calendar in the language of the screen, Jalali for Persian), priority, owning unit, drawing number and description. You can also choose project documents to hand off as task-scoped copies.
6. Select **Create task**. The task and its workflow run are created; open it to follow its steps and activity.

Assignment is checked against the workspace's access rules, and the workflow determines where each step goes. If the workflow is no longer published, select another or ask an administrator to publish it. If creation or assignment is denied, ask an administrator to check your permissions and the workflow configuration.

See [Your first task](./getting-started/your-first-task.md) for completing assigned work, and [Workflow designer](./workflow-designer.md) for preparing a workflow.
For a guided example, see [Your first workflow](./workflow-first.md).
