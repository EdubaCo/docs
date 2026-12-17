---
id: agents
slug: /agents
title: Agents and the API
sidebar_label: Overview
description: What an AI agent or script can do in Eduba through the REST API or the MCP server, and which one to use.
---

# Agents and the API

An agent is a script or an AI assistant that works in Eduba without a browser. It acts as a **machine user** and signs every request with an **API token** that the workspace administrator creates. It can do only what that machine user's roles allow.

## What an agent can do

- Find members and roles, and invite a person by e-mail.
- Create, edit, validate and publish workflows and subflows.
- Create projects and start tasks, with start variables, a responsible person and a reviewer.
- Attach a file to a task.
- Read tasks, runs, run timelines and project history.
- Call any other operation the machine user's roles allow, through the generic MCP tools or the REST API.

An agent cannot sign in, manage tokens, assign roles to members, set passwords, erase members, or complete, claim or delegate steps. [Tokens](./agents/tokens.md) lists everything a token can never do.

## REST API or MCP

|  | REST API | MCP server |
|---|---|---|
| Best for | Scripts, integrations and jobs that call fixed endpoints | AI assistants that choose their own tools |
| Address | `/api/v1/...`, described by `GET /api/v1/openapi.json` | `POST /api/v1/mcp` |
| Plan | All plans | A plan with agent access (Enterprise by default), and MCP must be switched on for the workspace |
| Credential | Session or API token | API token only |
| Safety net | Yours to build | Publishing and reopening a workflow need a second, confirming call |

The MCP server runs each tool as the matching REST call with the same token. A tool never does more than the REST API allows, and every call lands in the audit trail.

## Where to start

1. [Machine users and API tokens](./agents/tokens.md): the administrator creates a token.
2. [Tenancy and authentication](./agents/tenancy-and-auth.md): how a request names its workspace and proves who sends it.
3. [curl quickstart](./agents/quickstart.md): a first call in a minute.
4. [REST reference](./agents/rest-reference.md) or [MCP setup and tools](./agents/mcp.md).
5. [Errors](./agents/errors.md) and [safety rules](./agents/safety.md) before the agent runs unattended.
