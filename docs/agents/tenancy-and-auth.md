---
id: agent-auth
slug: /agents/tenancy-and-auth
title: Tenancy and authentication
sidebar_label: Tenancy and auth
description: How a request names its workspace with the host and x-tenant-slug, and how the bearer header authenticates it.
---

# Tenancy and authentication

## The workspace

Every workspace has its own host, such as `https://your-tenant.example.com`, and the API lives under `/api/v1` on it. The request names its workspace in the `x-tenant-slug` header. Behind the usual reverse proxy the proxy sets this header from the host. If you call the API without that proxy, send it yourself, and always send it from an agent so the call never depends on the proxy.

A token works only in its own workspace. The same token with another workspace's slug gets `401 invalid_token`.

## The bearer header

```http
Authorization: Bearer edb_YOUR_TOKEN
x-tenant-slug: your-tenant
Accept: application/json
```

- Only operations marked for tokens in the [OpenAPI document](./rest-reference.md) accept the header. Any other route answers `401`, or `403 session_only` for the few that are session-only.
- A `Read only` token gets `403 token_scope` on any call that changes something.
- An unknown, expired or revoked token, or one whose machine user is retired, gets `401 invalid_token`.
- Each token may make 600 requests a minute. Over that you get `429 rate_limited` and a `Retry-After` header.

## Cookie and bearer together

A request that carries both a session cookie and a bearer token is refused with `400 ambiguous_credentials`. Send one or the other. With curl, do not pass a cookie jar (`-b`) next to the bearer header.
