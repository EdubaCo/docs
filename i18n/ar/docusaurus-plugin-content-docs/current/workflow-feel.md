---
id: workflow-feel
slug: /workflow-designer/feel
title: Conditions with FEEL
sidebar_label: Conditions with FEEL
description: Write simple conditions for a workflow branch.
---

:::note ترجمة قيد التنفيذ
هذه الصفحة غير مترجمة بعد، لذا يظهر محتواها بالإنجليزية.
:::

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

A published subflow uses a different variable name for its outcome: `<subflow-step-id>__outcome`. Use the variable hint shown for that branch.
