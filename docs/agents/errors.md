---
id: agent-errors
slug: /agents/errors
title: Errors and retries
sidebar_label: Errors
description: The error codes an agent meets, what each means, and which ones are worth retrying.
---

# Errors and retries

An error body is `{ "error": "message", "code": "stable_code" }`. The message can change; the `code` is stable, so branch on it. The full list is the `ErrorCode` schema in the [OpenAPI document](./rest-reference.md). Over MCP the same body arrives inside the tool result, with the REST `status` beside it.

## Which errors to retry

| Retry? | Errors | What to do |
|---|---|---|
| Yes, after a pause | `429 rate_limited` | Wait the seconds in `Retry-After`, then send the same call |
| Yes, after a pause | `409 idempotency_in_flight` | The first request with that key is still running. Wait, then send the same call with the same key |
| Yes, with the same key | `502 upload_failed`, `502 bad_gateway`, `503 unavailable`, `500 internal_error` | Try again a few times with growing waits. Only a call that carries an `Idempotency-Key` is safe to repeat blindly |
| After a fix | `409 stale_draft` | Read the workflow again, merge your change, save again |
| After a fix | `410 confirmation_expired`, `409 confirmation_args_changed` | Call the confirm tool again without a `confirmationId` |
| No | Everything else in the 4xx range | Change the request or the access. Repeating it gets the same answer |

## Sign-in and access

| Code | Status | Meaning |
|---|---|---|
| `invalid_token` | 401 | The token is unknown, expired, revoked, from another workspace, or its machine user is retired |
| `token_required` | 401 | MCP takes an API token, not a session |
| `ambiguous_credentials` | 400 | The request sent both a cookie and a bearer token |
| `token_scope` | 403 | A Read only token tried to change something |
| `session_only` | 403 | The action needs a signed-in person, never a token |
| `tenant_admin_only` | 403 | Only the workspace administrator may do this |
| `not_over_token` | 403 | Tokens may never do this: the route is session-only, or an invite asked for a password, `tenant_admin` or a role that manages users |
| `forbidden` | 403 | The machine user lacks the role or right for this call |
| `mcp_disabled` | 403 | MCP is not switched on for this workspace, or the plan does not include agent access |
| `agent_access_not_in_plan` | 402 | An administrator tried to switch MCP on, but the plan does not include agent access |
| `rate_limited` | 429 | More than 600 requests a minute for this token |

## Requests

| Code | Status | Meaning |
|---|---|---|
| `validation_failed` | 400 | A field is missing or wrong. `issues` lists which |
| `invalid_arguments`, `secret_argument` | 400 | A tool's arguments do not fit it, or one looks like a secret and is refused |
| `invalid_idempotency_key` | 400 | The key is not 1 to 255 visible ASCII characters |
| `idempotency_key_with_password` | 400 | A request that sets a password cannot carry a key |
| `idempotency_key_reused` | 409 | That key was used with a different body |
| `not_found` | 404 | The id does not exist, or the machine user cannot see it |
| `unknown_operation` | 404 | `call_api` or `describe_operation` got an `operationId` that does not exist |

## Workflows, projects and tasks

| Code | Status | Meaning |
|---|---|---|
| `definition_name_taken` | 409 | A workflow with that name exists |
| `stale_draft` | 409 | Someone saved the draft after the `expectedUpdatedAt` you sent |
| `not_draft` | 409 | Only a draft can be published |
| `publish_rejected` | 422 | Validation found errors. The body lists them |
| `email_not_configured` | 409 | The workspace has no outgoing e-mail, so an invite cannot be sent |
| `attachment_not_in_task` | 422 | An attachment field names a document that is not on this task |

## Confirmation (MCP)

| Code | Status | Meaning |
|---|---|---|
| `invalid_confirmation_id` | 400 | The `confirmationId` is not an id from a first call |
| `confirmation_not_found` | 404 | No such confirmation for this token user and tool |
| `confirmation_used` | 409 | It was already used |
| `confirmation_expired` | 410 | It lasted more than 10 minutes |
| `confirmation_args_changed` | 409 | The arguments differ from the first call |

## Files

| Code | Status | Meaning |
|---|---|---|
| `attachment_too_large`, `file_too_large` | 413 | Over 4 MiB for `upload_attachment`, or over the workspace limit |
| `storage_quota_exceeded` | 402 | The workspace storage is full |
| `document_afc_locked` | 403 | The document is released for construction (AFC) and locked |
| `upload_incomplete` | 409 | The file was not completely stored |
| `upload_failed` | 502 | The file store refused the upload. Try again |
