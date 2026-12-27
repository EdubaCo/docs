---
id: subflow-library
slug: /subflow-library
title: Subflow library
sidebar_label: Subflow library
sidebar_position: 7
description: Create and reuse workflow fragments with explicit inputs and outputs.
---

# Subflow library

A subflow is a reusable workflow fragment. Use the library to browse certified, organization-owned, and imported subflows. Certified subflows are read-only; create an editable organization-owned copy with **Fork**. Designing requires `designWorkflow`; publishing also requires `publishDefinition`.

## Create and publish a subflow

1. Open **Subflows** and select **New subflow**. Enter a name and create it to open the draft editor.
2. Add and connect the steps on the canvas. Subflows cannot contain another subflow.
3. In **Interface**, declare any inputs and outputs, their types, and cardinality. For each one, choose the step and the field it goes to or comes from. If only one field goes by its name, a button offers that field. The step's own setting changes with it, so the step uses the input you connected. A warning marks an input or output that no step uses or gives yet, and one whose step or field is no longer in the diagram.
4. Save and validate the draft. Resolve reported configuration, connection, and interface errors, then publish it.

A published revision is read-only. Select **Edit** to start a new draft; publishing validates it again. Deprecating a subflow hides it from the designer palette while retaining its history.

## Let each use set its own people, text and form

One subflow can serve several places in a workflow when what differs is an input. Besides values from other steps, an input can have one of these types:

| Input type | What the workflow gives it | What a step in the subflow does with it |
| --- | --- | --- |
| Role | A role you pick from the list | Is assigned to that role |
| Text | A fixed text | Uses it as its title or description: choose the input in **Title from input** or **Description from input** |
| Form | A published form | Shows that form: choose the input in **Form from input** |

When you add the subflow to a workflow, choose **Fixed value** or **From a step** for each input. To change them later, select the subflow and use **Edit inputs**. An input you leave empty changes nothing: the step keeps its own title, description and form.

Publishing checks the values: the role must exist, the form must be published, and it must have every field the subflow reads. A fixed text cannot contain `${` or `#{`.

## Subflows every workspace has

- **Do and review**: one person or role does the work, another reviews it, and returned work goes back to whoever did it until it is approved. It gives back the outcome and the approved document.
- **Customer submission**: packages the project's documents, records the customer's answer, sends the work back for revision when the customer asks for it, and marks the documents AFC on approval. Use it in a project's workflow.
- **Review by two** and **Review by three**: two or three people review at the same time, and the subflow waits for all of them. The outcome is approved when every reviewer approved, otherwise returned. Each must be a different person: whoever completed one review cannot complete another.

## Reuse and update a reference

In the [workflow designer](./workflow-designer.md), add a published subflow from the palette and map its inputs to earlier outputs. Published workflows refer to a specific revision. To use a newer revision, use the reference upgrade action, review interface changes, and map any affected ports before applying it. The change creates a workflow draft; publish that draft to make it available. Existing runs retain their pinned revision.

A fork is independent of the original pack and does not automatically receive its updates. See [Packs](./packs.md) for importing and activating packaged content.
