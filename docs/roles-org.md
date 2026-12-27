---
id: roles-org
slug: /roles-org
title: Roles and org chart
sidebar_label: Roles & org chart
sidebar_position: 9
description: Define roles, assign them to people, and model your organization structure.
sourceFiles:
  - apps/web/src/features/settings/roles/RolesPage.tsx
  - apps/web/src/features/settings/org-chart/OrgChartPage.tsx
  - apps/web/src/features/settings/members/RoleMultiSelect.tsx
sourceHash: 0ba13ce94afcffc8226f7cc9cb0f1fa7caf6b434158fb80ecd024d950554ce58
---

# Roles and org chart

**Roles** are the unit Eduba grants capabilities to, and the **org chart**
models the reporting structure roles and routing can reference. A tenant ships
with system roles (`tenant_admin`, `workflow_admin`, `task_worker`,
`run_watcher`); admins create custom roles for their organization and assign
them to users through the members picker. [User groups](./groups.md) are separate assignment pools; membership does not grant roles.

:::info Permission
Everyone can view the org chart. Managing roles and changing the org chart is a
tenant-admin task and requires the **`manageUsers`** capability. See
[Policy rules](./policy.md).
:::

## The Roles screen

**Settings → Roles** is a single two-panel screen: the role list on the left,
and the selected role's **permission matrix and audit trail** on the right —
so a role and the capabilities it grants are edited in one place rather than
two. Everything you see here is a live read of the policy engine:
the matrix never computes permissions client-side, it renders what the engine
actually stores, and every write is re-authorized and audited server-side.

- **System roles** cannot be renamed or deleted; their capabilities can still
  be extended with your own rules.
- **Custom roles** you create take a unique, token-like name (lowercase
  letters, digits, `_`/`-`) and an optional description. Deleting a role that
  is still in use is refused until it is unassigned.
- Selecting a role loads its **permission matrix** — see
  [Policy rules](./policy.md) for how to read and edit it — and its
  **audit trail**: a chronological feed of `role.created`/`role.updated`,
  `policy.ruleAdded`/`policy.ruleRemoved` events for that role, so you can see
  who granted or revoked what and when.

### Export and import roles

If you may manage people, **Export** saves your own roles to a file, with their permissions unless you turn that off. **Import** reads such a file. A role that already exists is never changed, and a new role gets only the permissions that you tick. See [Export and import workflows as a file](./workflow-designer.md#export-and-import).

## Assigning roles to people

A member can hold any number of roles. The role picker used throughout
Settings (inviting a member, editing an existing one) is a multi-select
dropdown: its trigger shows the member's current roles as chips, and its menu
is a checklist of every role in the tenant. Toggling a checkbox replaces the
member's full role set with exactly what is checked — there is no separate
"add" vs. "remove" action.

## Building the org chart

**Settings → Org chart** models your organization as a single-rooted tree of
**org units** (department, team, or reporting line), each holding a set of
member users. You can create root units and child units, edit a unit's name
and type, and move members in and out of a unit through its manage-members
dialog. The editor validates moves server-side so a unit can never become its
own ancestor — the tree is always well-formed.

The reporting structure feeds delegation, escalation, and a user's org tier
elsewhere in the product. A tenant admin can also name a **head** for a unit,
who can read the work of everyone in it and in the units under it.

## Reading the org chart

Every user can open the org chart, in **Settings → Org chart** or, in Easy
mode, from the account menu. It is drawn as a tree, from the top unit down, and
as an indented list on a phone. Each unit shows its type, its head, how many
members it has and their names; open **more** to see the rest. Fold a branch
with the button under its unit, or use **Expand all** and **Collapse all**. A
large chart starts with the lower levels folded.

Without `manageUsers` the chart is read-only. It shows names, never e-mail
addresses or other people's roles.

## Using roles in workflow routing

A role is the most common way to route work: an authored step's assignee can
be set to **role** in the [workflow designer](./workflow-designer.md)'s
assignee picker, which offers the task to everyone holding that role until one
of them claims it. This is also how a [pack](./packs.md)'s shipped roles (for
example *Checker*, *Approver*) become real, assignable roles in your tenant —
by mapping them to one you create here during pack activation.

## Related

- [Policy rules](./policy.md) — the capabilities granted to roles, and how to
  read/edit the permission matrix.
- [User groups](./groups.md) — managing groups for work assignment.
- [Pack management](./packs.md) — mapping a pack's roles onto your tenant's.
