---
id: workflow-feel
slug: /workflow-designer/feel
title: Conditions with FEEL
sidebar_label: Conditions with FEEL
description: Write simple conditions for a workflow branch.
---

# Conditions with FEEL

FEEL lets a **Branch** test a result and choose a path. A condition answers true or false. Give the branch a default path for results that match no condition.

A human Decision makes its result available to the following Branch as `outcome`. The condition `outcome = "approved"` matches the stored outcome value `approved`. A Persian display name such as «تایید شد» changes what people read, while the condition continues to use `approved`.

<img className="workflow-shot--light" src="/img/workflow-guide/decision-en-light.jpg" alt="The Decision panel where outcome values are entered before using them in a condition" />

<img className="workflow-shot--dark" src="/img/workflow-guide/decision-en-dark.jpg" alt="The Decision panel where outcome values are entered before using them in a condition" />

| Intended result | Condition |
| --- | --- |
| Approval | `outcome = "approved"` |
| Rejection | `outcome = "rejected"` |
| Either configured result | `outcome = "approved" or outcome = "rejected"` |

Use your configured outcome values. Put the condition on an exit from a Branch, use `=` to compare values, and put quotation marks around text values. Name every exit so people can understand the path it represents. Validate before publishing, then check the result with a trial task.

## Pick fields instead of typing names

Start typing a step's name or a field's name in the condition box and pick it from the list. The list holds the fields of the steps that run before the Branch. After `=` it offers the values that field can take. Behind each choice is a reference such as `review_1__outcome`: the step's reference name, two underscores, then the field.

## Check the condition

Under the box the designer says **Valid**, or what is wrong. A field that the step does not have, or a condition that can never be true or false, stops publishing. A name it does not know, a step that does not run before the Branch, or a value the field cannot take is a warning.

## The default path

Tick **Otherwise (default path)** on one exit. Work takes it when no other condition is true, and it needs no condition of its own. If no condition is true and there is no default path, the run stops at the Branch and an administrator is told.

A checkbox field that nobody ticked counts as `false`.

A published subflow uses a different variable name for its outcome: `<subflow-step-id>__outcome`. Use the variable hint shown for that branch.
