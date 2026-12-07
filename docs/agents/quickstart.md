---
id: agent-quickstart
slug: /agents/quickstart
title: curl quickstart
sidebar_label: curl quickstart
description: A first read and a first write against the Eduba API with curl, using placeholder values.
---

# curl quickstart

The values below are placeholders. Put your own workspace slug and token in the variables, and keep the token out of scripts you share or commit.

```bash
export EDUBA_URL="https://your-tenant.example.com/api/v1"
export EDUBA_SLUG="your-tenant"
export EDUBA_TOKEN="edb_YOUR_TOKEN"

eduba() {
  curl -sS "$@" \
    -H "authorization: Bearer $EDUBA_TOKEN" \
    -H "x-tenant-slug: $EDUBA_SLUG" \
    -H "accept: application/json"
}
```

## Read: roles and workflows

```bash
eduba "$EDUBA_URL/roles"
eduba "$EDUBA_URL/definitions?status=published&pageSize=20"
```

A read token is enough. Listing workflows also needs a machine user that holds the right to design workflows, and it returns each workflow's `id`, which you need to start a task.

## Write: start a task

This needs a **Read and write** token whose machine user holds the right to create tasks.

```bash
eduba -X POST "$EDUBA_URL/tasks" \
  -H "content-type: application/json" \
  -H "idempotency-key: nightly-2026-12-07-001" \
  -d '{"name": "Review drawing A-100", "definitionId": "WORKFLOW_ID", "priority": "normal"}'
```

The response (`201`) holds the task `id` and its `runId`. Repeat the same call with the same `Idempotency-Key` and body, for example after a timeout, and Eduba returns the same task instead of making a second one.

## Follow the run

```bash
eduba "$EDUBA_URL/runs/RUN_ID"
eduba "$EDUBA_URL/runs/RUN_ID/timeline?limit=50"
```

If a call fails, see [Errors](./errors.md).
