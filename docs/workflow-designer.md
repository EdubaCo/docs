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
sourceHash: def4f1567df692c5bdbe1d64001c4f5ed54d5134b3b00225510edef82f448e04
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

## Short glossary

The canvas stores a **BPMN** process behind the scenes. A *gateway* is the diagram name for a Branch, Parallel, or Join. A *sequence flow* is a connection between steps. You do not need to edit BPMN XML to build or publish a workflow.
