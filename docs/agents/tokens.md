---
id: agent-tokens
slug: /agents/tokens
title: Machine users and API tokens
sidebar_label: Machine users and tokens
description: Create, scope, rotate and revoke the API token of a machine user, and what a token can never do.
---

# Machine users and API tokens

A token belongs to a **machine user**: a member that cannot sign in and holds roles like any other member. The token acts as that user. It adds no permission of its own, so it never exceeds the user's roles.

:::info Permission
Only the workspace administrator (the `tenant_admin` role) creates, rotates and revokes tokens, and only from a signed-in session. A token cannot manage tokens.
:::

## Create a machine user

1. Open **Settings → Members** and add a machine user. Give it only the roles the agent needs.
2. A machine user cannot hold `tenant_admin`. Eduba refuses that role.

## Create a token

1. In the machine user's row, choose **API tokens**, then **New token**.
2. Enter a **Name** that says what the token is for, such as `Nightly export`.
3. Choose **Access**:
   - **Read only**: the token can read and cannot change anything.
   - **Read and write**: the token can also create and change things, within the user's roles.
4. Set **Expires after**. The default is 90 days and the longest is 365 days. A token always expires.
5. Select **Create token** and copy the token at once. It starts with `edb_`, is shown only this one time, and Eduba keeps only a hash of it.

The token list shows each token's name, last four characters, access, last use, expiry and status.

## Rotate a token

**Rotate** issues a new token with the same name and access. The old token keeps working for one more hour, so you can move the agent over. Rotate before the expiry date, or whenever someone who could see the token leaves the team.

## Revoke a token

**Revoke** stops a token at once. Any agent that still uses it gets a `401` error. Retiring the machine user revokes all its tokens.

## What a token can never do

{/* To update for E1.38-272: replace this list with the final session-only list. */}

A token can do whatever its machine user's roles allow, except these actions, which need a signed-in person:

- Use `/auth` or `/admin` routes.
- Create, rotate, revoke or list tokens.
- Change roles, set or reset a password, or erase a member.
- Complete, claim or delegate a step.
- Confirm a proposal of the in-app assistant.

An invite sent over a token also cannot carry a password, the `tenant_admin` role or any role that manages users, and it goes out by e-mail only: the response never carries the invite link.

A route that is session-only in the [OpenAPI document](./rest-reference.md) refuses tokens.

## Audit trail

Every call is recorded under the machine user, with the token that made it and whether it came through the API or MCP. Creating, rotating and revoking a token are audited too.
