---
id: policy
slug: /policy
title: Policy rules
sidebar_label: Policy rules
sidebar_position: 8
description: Configure the capability rules that decide who may do what across the tenant.
sourceFiles:
  - apps/web/src/features/settings/roles/PermissionMatrix.tsx
sourceHash: 18733bc9a890129ab0e4c12d0b893f342a4b95595871de2b9a803846f44b4a87
---

# Policy rules

**Policy rules** are how a tenant admin decides who may do what. Each rule
grants or denies a **capability** (for example `createTask` or
`designWorkflow`) to a **role**. The policy engine that evaluates these rules is the single authority used everywhere — it decides your action
buttons, your navigation, which document you may open or write to. In-app help links are filtered by capability; the documentation site itself serves pages publicly.

:::info Permission
Managing policy rules is a tenant-admin task and requires the **`manageUsers`**
capability. See [Roles and org chart](./roles-org.md).
:::

## Where you edit rules

Policy rules are not a separate screen — they live inside
**Settings → [Roles](./roles-org.md)**, as the **permission matrix** on the
right of a selected role: one row per capability, grouped by domain (users,
settings, workflows, projects, tasks, library), and one column for the rule's
effect.

## Reading and editing the matrix

Each capability cell is a three-state control:

- **Allow** — an explicit grant.
- **Deny** — an explicit denial, which always wins over an allow at any other
  layer (deny-wins, see below).
- **—** (no rule) — neither granted nor denied by this role; the engine's
  default with no matching rule is deny.

Edits are staged locally as you click cells, then committed together with
**Save changes** — the matrix batches the diff into add/remove calls against
the live engine rather than writing on every click. Removing an existing
*allow* is treated as a lock-out risk and asks for confirmation before it is
sent. Changes are sent as separate requests; if saving fails, reload the matrix and verify which changes were applied before retrying.

## Locked rows: baseline and pack-applied rules

Some rows carry a **lock icon** and cannot be toggled from the matrix:

- **Seeded baseline rules** — the capability grants every tenant is
  provisioned with out of the box (for example `tenant_admin` holding
  `manageUsers`/`manageTenantSettings`, `workflow_admin` holding
  `designWorkflow`/`createTask`/`startRun` and the rest of the design-time
  workflow set — the two are a deliberate, disjoint split).
- **Pack-applied rules** — the `defaultRules` a [pack](./packs.md) added on
  import. These came from the pack, not a manual grant, so changing them means
  updating or removing the pack rather than hand-editing a cell.

Locked cells cannot be changed in this matrix. Other applicable policy rules can still affect the final decision, including a matching deny.

## How deny precedence works

The engine evaluates a fixed set of layers in order — platform, tenant org,
workflow capability, run context, resource, block manifest — and **the first
explicit deny at any layer wins**, regardless of allows at other layers. A
request that clears every layer with no deny is allowed; a request matched by
no rule at all is denied by default. This is why an admin can always author a
narrower restriction (for example "deny this one role even though a pack
granted it broadly") without having to touch the broader grant itself.

Beyond role-scoped rules, the engine also seeds narrower **resource-** and
**run-scoped** grants the matrix does not show as toggleable rows — for
example, a task's own responsible may write that task's own documents only
while their step is open, independent of any role they hold. These exist so a
structural fact ("this is *your* task, right now") can authorize an action
without widening a role grant that would apply everywhere.

**Pause and resume work** (`pauseRun`) is one of these. Allowing it lets a role pause
tasks only in projects whose team the person is on. Denying it also stops people who
could pause a task for another reason, such as its creator. See
[Pausing the work](./task-detail.md#pause).

A project manager and their deputies hold some rights on their own project without any role: see [What a project manager may do](./projects.md#manager-rights). A deny rule for the same capability still wins, for example a role that denies **manageProject** also stops its holder from changing the people of a project they manage.

## The audit trail

Every policy evaluation for a sensitive action is recorded as an immutable
audit event — denies are always logged, and allows for sensitive actions
(publishing a definition, approvals, plugin attachment) are always logged too.
Per-role rule changes (`policy.ruleAdded`/`policy.ruleRemoved`) appear in that
role's audit trail on the Roles screen, alongside role create/update events.

## Related

- [Roles and org chart](./roles-org.md) — the roles these rules apply to, and
  where the matrix lives.
- [User groups](./groups.md) — managing assignment pools.
- [Pack management](./packs.md) — how a pack's rules land as locked grants.
- [Key concepts](./getting-started/key-concepts.md) — capabilities and the
  policy engine.
