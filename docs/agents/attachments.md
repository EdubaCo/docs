---
id: agent-attachments
slug: /agents/attachments
title: Attach an uploaded file to a decision field
sidebar_label: Attach a file to a decision
description: Upload a file to a task, then name it in the attachment field of a decision step.
---

# Attach an uploaded file to a decision field

A decision step can have a field of type **attachment**. Attaching a file takes two parts: upload the file to the task, then name the uploaded document in the field when the step is completed.

## 1. Upload the file to the task

Over MCP, call `upload_attachment` with the `taskId`, a `fileName` and the file as `contentBase64` (up to 4 MiB). The answer holds the `documentId`.

```json
{ "documentId": "DOCUMENT_ID", "revisionId": "REVISION_ID", "revisionNumber": 1 }
```

Over REST the same upload takes three calls, as in the web app: `POST /tasks/{taskId}/documents` returns an upload handle with the `documentId`, you `PUT` the bytes to the handle's URL, and `POST /tasks/{taskId}/documents/{documentId}/revisions/{revisionId}/finalize` makes the revision live.

The machine user must take part in the task. Uploading the same `fileName` again adds a new revision of the same document.

## 2. Name the document in the field

When the step is completed, the attachment field holds an **array of document ids**:

```json
{ "drawings": ["DOCUMENT_ID"] }
```

Here `drawings` is the field's name in the step, next to the step's other fields. Every id must be a document of the same task. An id from another task, or one that does not exist, is refused with `422 attachment_not_in_task`, so upload first and use the `documentId` you got back.

:::note Completing steps
An API token cannot complete a step yet. Steps are still completed by a person in the web app, so an agent uploads the file and the person attaches it in the field when they complete the step.
:::
