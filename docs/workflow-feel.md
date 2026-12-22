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

## Build a condition from rows

Open a Branch exit and its condition shows as rows. Each row has a field from the steps that run before the Branch, a comparison and a value. The comparisons and values follow the field: a result with set values offers those values, a checkbox offers **is ticked** and **is not ticked**, a number offers `=`, `<`, `>` and the rest. Add a row for each test. Choose **all of these are true** or **any one of these is true** to say how the rows combine, and add a group to mix both, for example "result is approved, and either the checkbox is ticked or the amount is at least 5000". A group holds rows only, not another group.

The rows write the same FEEL text you would type. **Advanced (FEEL text)** shows that text and lets you edit it. A condition the rows cannot show, such as one that calls a function or compares two fields with each other, opens in Advanced and stays exactly as written. **Back to rows** is available again once the text is something rows can show. A published version shows the condition as a sentence and cannot be edited.

## Pick fields instead of typing names

In the Advanced text editor, start typing a step's name or a field's name in the condition box and pick it from the list. The list holds the fields of the steps that run before the Branch. After `=` it offers the values that field can take. Behind each choice is a reference such as `review_1__outcome`: the step's reference name, two underscores, then the field.

## Change a step's reference name

A step gets a reference name when you place it, such as `review_1`. To choose a name you can read back, open the step and edit **Reference name**, then press Enter or leave the field. Every condition that reads the step is updated, and so are its mappings and its translated names, and one Undo puts everything back.

A name may use English letters, digits and `_`, must start with a letter or `_`, and may not contain two underscores in a row, end with `Sla`, or match another step. Two steps cannot differ only by letter case. A few steps the product looks up by name, such as the department triage step, keep their name. A workflow that already has a step named in a way a condition cannot read still publishes, with a warning.

## See where a condition reads from

Select a Branch and the panel lists every path leaving it: where it goes, its condition as a sentence, and the steps that condition reads. A path with no condition and no default is marked **No condition yet**. Select the Branch or one of its paths and the steps its conditions read are outlined on the diagram and joined to the Branch by dashed lines. Click a step name under a condition, or the target icon on a row, to scroll that step into view without leaving the Branch. The outline and the lines are only a view and are never saved.

A published version cannot be edited. Its panel is read-only, conditions read as sentences, and the diagram does not move or change. Press **Edit** to open it as a draft.

## Check the condition

Under the box the designer says **Valid**, or what is wrong. A field that the step does not have, or a condition that can never be true or false, stops publishing. A name it does not know, a step that does not run before the Branch, or a value the field cannot take is a warning.

A formula that takes too long to run also stops publishing. This only happens with loops over very large ranges, or with several large loops inside each other. If the amount of data makes a formula too slow while work is running, the run stops at that step and an administrator is told.

## The default path

Tick **Otherwise (default path)** on one exit. Work takes it when no other condition is true, and it needs no condition of its own. If no condition is true and there is no default path, the run stops at the Branch and an administrator is told.

A checkbox field that nobody ticked counts as `false`.

A published subflow uses a different variable name for its outcome: `<subflow-step-id>__outcome`. Use the variable hint shown for that branch.
