---
id: agent-mcp
slug: /agents/mcp
title: MCP setup and tools
sidebar_label: MCP setup and tools
description: Connect an MCP client to Eduba and use every tool, including the two-step confirmation for publishing.
---

# MCP setup and tools

The MCP server lets an AI assistant work in Eduba through a list of tools instead of raw HTTP calls.

:::info Requirements
MCP is available on the Enterprise plan, and only after it is switched on for the workspace. A workspace where it is off answers `403 mcp_disabled`. It takes an API token only: a session cookie gets `401 token_required`.
:::

## Connect a client

Point a streamable HTTP MCP client at `POST /api/v1/mcp` on the workspace host, with the token and the workspace slug as headers. The server is stateless: each request stands alone.

```json
{
  "mcpServers": {
    "eduba": {
      "type": "http",
      "url": "https://your-tenant.example.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer edb_YOUR_TOKEN",
        "x-tenant-slug": "your-tenant"
      }
    }
  }
}
```

This is the shape of a Claude Code `.mcp.json`; other clients name the fields differently but need the same three things. Read the token from an environment variable or a secret store instead of saving it in a file you commit.

To check the connection by hand, list the tools:

```bash
curl -sS https://your-tenant.example.com/api/v1/mcp \
  -H "authorization: Bearer edb_YOUR_TOKEN" \
  -H "x-tenant-slug: your-tenant" \
  -H "content-type: application/json" \
  -H "accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A Read only token sees the read tools only. A Read and write token sees them all. Each call is limited to 600 a minute per token.

## Read tools

| Tool | Arguments | Returns |
|---|---|---|
| `list_members` | `kind?` (`human` or `machine`) | Members, with the roles you can assign |
| `find_member` | `email` | The member with that e-mail, or an empty list |
| `list_roles` | none | Roles with member counts |
| `list_workflows` | `page?`, `pageSize?`, `status?` (`draft`, `published`, `archived`) | Workflows with status and active runs |
| `get_workflow` | `id` | One workflow with its draft and revisions |
| `validate_workflow` | `id`, `graph?` (BPMN XML) | Validation findings for the saved draft, or for the XML you pass. Changes nothing |
| `get_run` | `runId` | Status, workflow and current steps of a run |
| `get_run_timeline` | `runId`, `afterSeq?`, `limit?` (up to 500) | The run's timeline, oldest first |
| `get_project_history` | `id`, `page?`, `pageSize?` | A project's decisions, reopenings and revisions |
| `list_tasks` | `page?`, `pageSize?`, `projectId?`, `assigneeUserId?`, `status?` (`active`, `completed`, `cancelled`), `hasRun?` (`'true'` or `'false'`), `priority?`, `ownerUnitId?`, `dueAfter?`, `dueBefore?` | Tasks the machine user may see |
| `search_docs`, `get_doc`, `list_docs` | `query` / `slug` / `section?`, and `locale?` | The documentation, when the deployment serves it |

## Write tools

A write tool runs in one call. Each answers with the REST status and body of the route it ran.

| Tool | Arguments | Notes |
|---|---|---|
| `invite_member` | `email`, `roleIds` (at least one), `displayName?`, `idempotencyKey?` | E-mail only, no password and no invite link. Refuses `tenant_admin` and roles that manage users |
| `create_workflow_draft` | `name` | A new, empty draft. `409 definition_name_taken` when the name exists |
| `save_workflow_draft` | `id`, `graph` (BPMN XML), `expectedUpdatedAt?` | Pass the `updatedAt` you last read: if someone changed the draft since, you get `409 stale_draft` |
| `create_project` | `name`, `customer?`, `projectType?`, `description?`, `workflowDefinitionId?`, `workflowRevisionId?`, `revisionSeriesId?`, `idempotencyKey?` | Pin a published workflow with `workflowDefinitionId` |
| `start_task` | `name`, `definitionId`, `revisionId?`, `projectId?`, `responsible?`, `reviewer?`, `description?`, `dueAt?`, `priority?`, `ownerUnitId?`, `variables?`, `idempotencyKey?` | `responsible` and `reviewer` are `{ "type": "user", "userId": "..." }`, or `role` with `roleId`, or `group` with `groupId` |
| `upload_attachment` | `taskId`, `fileName`, `mimeType?`, `contentBase64` | Up to 4 MiB, standard base64. Returns `documentId`, `revisionId`, `revisionNumber`. The same `fileName` adds a revision |

Send a fresh `idempotencyKey` with `invite_member`, `create_project` and `start_task`, and reuse it when you retry the same call.

## Subflow tools

{/* To update for E1.38-272: arguments and notes, once the tools are final. */}

Subflows are reusable fragments of a workflow. They have their own tools, which work like the workflow tools.

| Tool | Kind | What it does |
|---|---|---|
| `list_subflows` | read | Lists subflows |
| `get_subflow` | read | Reads one subflow with its draft and revisions |
| `validate_subflow` | read | Validates a subflow draft. Changes nothing |
| `create_subflow` | write | Creates a new, empty subflow draft |
| `save_subflow_draft` | write | Replaces a subflow draft |
| `publish_subflow` | two calls | Publishes a draft as a new revision |
| `reopen_subflow` | two calls | Opens a published subflow as a new draft |

## Generic tools

The named tools cover the common jobs. Three generic tools reach every other operation the machine user's roles allow, with the same checks as the REST API.

| Tool | Arguments | What it does |
|---|---|---|
| `list_operations` | none | Lists the operations the token may call, by `operationId` |
| `describe_operation` | `operationId` | Shows one operation's path parameters, query, body and whether it changes anything |
| `call_api` | `operationId`, `pathParams?`, `query?`, `body?`, `idempotencyKey?`, `confirmationId?` | Calls the operation. An operation that needs confirmation follows the two-call rule below |

Call `list_operations`, then `describe_operation`, then `call_api`. A Read only token can call read operations only, and a session-only operation is refused.

## Confirm tools: two calls

`publish_workflow` (`id`, `graph?`), `reopen_workflow` (`id`), `publish_subflow` and `reopen_subflow` change a workflow or subflow that people may already rely on, so they need two calls.

1. Call the tool. Nothing changes. It answers `confirmationRequired: true` with a `confirmationId`, an `expiresAt`, the arguments, and a `preview`: the validation result for publishing, or the workflow or subflow for reopening.
2. Show the preview to a person, or check it yourself. Then call the tool again with the **same arguments** and the `confirmationId`.

A confirmation lasts 10 minutes, works once, and is bound to the same token user, tool and arguments. Another id, a changed argument, a used or an expired id is refused (`confirmation_not_found`, `confirmation_args_changed`, `confirmation_used`, `confirmation_expired`).

Publishing a workflow with validation errors fails with `422 publish_rejected`, and publishing something that is not a draft with `409 not_draft`.

:::warning A guard, not a lock
The same token makes both calls, so the second call protects against a misread, not against a hostile agent. See [Safety rules](./safety.md).
:::

## Tool errors

A failed tool call returns `isError: true`, and the text is JSON: `{ "status": 409, "error": { "error": "message", "code": "stale_draft" } }`. The `status` is the REST status. See [Errors](./errors.md).
