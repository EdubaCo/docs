---
id: agent-rest
slug: /agents/rest-reference
title: REST reference
sidebar_label: REST reference
description: Find every operation in the OpenAPI document, read its bearer and token-access marks, and use Idempotency-Key.
---

# REST reference

The tenant API is described by one OpenAPI 3.1 document. It lists the routes only and holds no workspace data, so you can fetch it without signing in:

```bash
curl -sS https://your-tenant.example.com/api/v1/openapi.json
```

Use it as the reference for paths, parameters, request bodies and the error codes. The schemas come from the code, and a test fails when a route is missing from the document.

## Which operations take a token

Every route declares what a token may do there, and the document shows it. Each operation carries two marks.

- **`security`**: `bearer` appears next to `session` when the operation accepts an API token. An operation with only `session` is a `never` route: it is not callable with a token.
- **`x-token-access`**: `read` means a Read only token may call it, whatever its method (a few reads are POST calls because their body is large). `write` means it needs a Read and write token.

A token's machine user must also hold the roles the operation checks. A `write` operation called with a read token answers `403 token_scope`.

## Idempotency-Key

Add an `Idempotency-Key` header (1 to 255 visible ASCII characters) to a creating call: `POST /tasks`, `/projects`, `/subflows` and `/members/invite`.

- The same key with the same body returns the first result's status and the resource, marked `Idempotent-Replayed: true`, and nothing is created twice. An invite replay sends no second e-mail.
- The same key with a different body answers `409 idempotency_key_reused`.
- The same key while the first request still runs answers `409 idempotency_in_flight`. Wait and send it again.
- Keys last 24 hours. Use one key per intended action, such as a job id, not one key for everything.
- A request that sets a password cannot carry a key.

## Errors

Every error body is `{ "error": "message", "code": "stable_code" }`. Branch on `code`, never on the message. [Errors](./errors.md) lists the codes an agent meets and which ones are worth retrying.
