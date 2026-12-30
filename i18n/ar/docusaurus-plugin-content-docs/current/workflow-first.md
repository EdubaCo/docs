---
id: workflow-first
slug: /workflow-designer/first-workflow
title: Your first workflow
sidebar_label: Your first workflow
description: Build and run a simple document review.
---

:::note ترجمة قيد التنفيذ
هذه الصفحة غير مترجمة بعد، لذا يظهر محتواها بالإنجليزية.
:::

# Your first workflow

Create a new workflow called **Simple document review**. This example asks one person to approve a document or send it back.

<img className="workflow-shot--light" src="/img/workflow-guide/empty-en-light.jpg" alt="The empty workflow designer with the Add the first step control" />

<img className="workflow-shot--dark" src="/img/workflow-guide/empty-en-dark.jpg" alt="The empty workflow designer with the Add the first step control" />

1. Open **Workflows** and create a workflow. The empty canvas offers **Add the first step**. Open the block list, add **Start** from Control and **Decision** from Human, then connect them. Name the decision **Review document**.

   <img className="workflow-shot--light" src="/img/workflow-guide/palette-en-light.jpg" alt="The block palette showing the Decision step" />

   <img className="workflow-shot--dark" src="/img/workflow-guide/palette-en-dark.jpg" alt="The block palette showing the Decision step" />
2. Assign the decision to **This task → Task responsible**. The person named Responsible when the task is created will receive the step. See [Choosing an assignee](./workflow-assignees.md).
3. Add two outcome values, `approved` and `rejected`. You may give them Persian display names, «تایید شد» and «رد شد». Conditions use the values, even when the displayed names differ.

   <img className="workflow-shot--light" src="/img/workflow-guide/decision-en-light.jpg" alt="Decision settings with outcome labels and values" />

   <img className="workflow-shot--dark" src="/img/workflow-guide/decision-en-dark.jpg" alt="Decision settings with outcome labels and values" />
4. Add a **Branch** after the decision. Connect it to two **End** steps. Name the exits **Approved** and **Rejected**.
5. On the Approved exit, enter `outcome = "approved"`. Make the Rejected exit the default. See [Conditions with FEEL](./workflow-feel.md).
6. Validate and fix any errors. Check the assignee, decision outcomes, branch exits, conditions, and reachable End steps. Publish the workflow.
7. Create a task from the published workflow in **My Work** and choose a Responsible person. That person completes the decision. Open the run to check which path followed the result.
8. Edit and publish another revision, then start a second task. The first task continues on the revision with which it started.

If Responsible is empty, a step assigned to **This task → Task responsible** has nobody to receive it. Pick the person in a form instead, and let the step follow that field. See [Choosing an assignee](./workflow-assignees.md).
