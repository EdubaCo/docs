---
id: app-admin
slug: /app-admin
title: App admin
sidebar_label: App admin
sidebar_position: 15
description: Operate the platform back office and manage workspaces, billing, and submissions.
---

# App admin

The back office is for platform operators, not ordinary workspace administrators. It has a separate sign-in (`/admin/signin`) and requires a verified platform-admin session, including TOTP multi-factor authentication. On a fresh deployment, the first operator account is created once at `/setup` using the one-time setup token (`APP_ADMIN_SETUP_TOKEN` or the startup log token) and enrolling TOTP MFA. A workspace session alone does not grant access.

## Access requests and workspaces

In **Access requests**, inspect pending requests and approve or reject them. Approval creates the workspace and prepares an invitation for its first administrator. If invitation email cannot be queued, share the displayed link with the requester. If provisioning fails, the workspace may already exist: use the approval retry rather than assuming nothing was created.

Use **Subscriptions** to select an organization, assign or change its plan, record manual payments, add users directly to the organization, configure its database connector, or enable bring-your-own storage and database access on smaller plans. Operators can create, suspend, and unsuspend organizations. Suspension immediately removes user access until it is lifted. Re-running provisioning can roll back and drop the organization's database if a step fails; use it only to finish a failed setup, not as routine maintenance for an active organization.

## Billing and platform configuration {#billing-and-platform-configuration}

**Plans** manages the plan catalog, limits, prices and availability. **Wallets** shows account credit and allows reasoned adjustments. In **Invoices** you write an invoice from its lines, keep it as a draft or send it by email to the workspace's admins, and mark it paid. A sent invoice gets a number, and its lines and amounts can no longer be changed. Referral and affiliate screens manage rewards, commissions, and items held for review. Check the applicable plan and financial records before making changes.

### Refunds and cancellations {#refunds}

**Refunds** lists the refunds that workspaces asked for, and the plans that were cancelled and are still running. Open a request to see its calculation and the account to pay to.

1. Under **To decide**, approve the request, or reject it with a reason. The workspace sees the reason. **Approving a plan refund ends the plan at once and makes the workspace read-only.** Approving an AI credit refund removes that credit.
2. Transfer the money at your bank. Eduba does not send it.
3. Under **To pay**, open the request and record the bank reference.

**Refund terms** sets how many days after the first payment a plan can be refunded, whether VAT is returned, and the bank fee taken off an AI credit refund.

When you record a payment by hand, enter what was received in Toman, before VAT. The refund is worked out from it. To add AI credit that was paid for outside Eduba, choose **AI credit** under **For**.

### Delete a workspace {#delete-workspace}

**Workspaces to delete**, on the **Refunds** page, lists the workspaces whose administrator asked for it, and those that have been read-only for 30 days. Nothing is deleted until you confirm that one workspace.

1. Open the workspace and check what is lost with it: unused AI credit, wallet credit and the last payments. Settle those first if you need to.
2. Type its address and select **Delete workspace**. **It cannot be undone.** Its people lose access at once, and the data is deleted a few minutes later.
3. Follow it under **Confirmed deletions**. If a step fails, it is tried again by itself.

An open refund blocks the deletion until it is paid, rejected or withdrawn. A database or storage that belongs to the customer is left as it is.

### Exports {#exports}

**Exports**, on the same page, lists the workspaces that asked for a [copy of their data](./settings.md#export-workspace). It is made by itself and you have nothing to approve. If one shows **Failed**, five attempts have failed: the reason is in the server's log, and the workspace can ask again.

### Legal hold {#legal-hold}

If a workspace has to be kept, for example for a court case, open it under **Workspaces** and select **Place a legal hold…** with a reason. While the hold stands, the workspace cannot be deleted and nobody in it can be erased. Its administrators are only told to contact you. Closed reports and assistant chats are still deleted after 90 days. Lifting the hold needs a reason too, and both are kept in the security log.

### AI and credit {#ai-and-credit}

**AI and credit** sets the model and key behind Eduba AI, used by eligible workspaces without their own model. Each workspace still enables AI in its own settings.

1. Choose the model and enter its key. Choose **Test connection** to check them with one small request, then save.
2. Under **Prices**, enter what the supplier charges per million input and output tokens, and your markup. **Eduba AI stays off until prices are saved.** Changing the model or its endpoint clears the prices, so enter them again.

If the supplier reports the cost of each reply, you can use that cost instead. The prices still apply when a reply has none.

The page then shows this month's supplier cost, what workspaces were charged, and purchased credit they have not used. Open a workspace to see its use by member and its credit history, or to **add or remove credit** with a reason. The workspace sees the change but not the reason.

Each plan's monthly AI allowance is set in **Plans**. A blank field uses the tier default: none on Starter, $2 on Professional and $10 on Enterprise. Like a plan's other limits, a change reaches a workspace when the plan is next assigned to it. Workspaces that use their own provider are not measured or limited.

Each plan also lists its **AI features**:

| Feature | Starter | Professional | Enterprise |
|---|---|---|---|
| Chat assistant | – | Yes | Yes |
| Workflow design assistant | – | Yes | Yes |
| AI steps in workflows | – | – | Yes |
| Sorting incoming email | – | Yes | Yes |
| Access for outside agents (MCP) | – | – | Yes |

The table shows the defaults; you can change them for any plan. The features apply to workspaces with their own provider too. A workspace keeps the features it had when its plan was assigned, until a plan is next assigned to it.

### Network and dependencies

**Connector network** lists the servers on private networks that [connectors](./storage-and-connectors.md#email-connectors) may reach. Connectors never connect to a private, loopback or link-local address, such as a mail server on an office network, unless its host is listed here, one per line (`mail.lan.example.com`, `10.0.0.25`, `host:port` or `*.lan.example.com`). The host must also be in the allowed hosts of the connector's secret. Changes reach every connector within 5 minutes.

**Dependencies** lists the libraries, images and tools the running build uses, with the latest version of each and the security advisories that affect the version in use. **Upgrade now** marks a high or critical advisory that a newer version fixes in a dependency the running app uses; **Recommended** marks any other advisory or a new major version. The page is for information only: upgrades come with a new Eduba release. The comparison with npm, Maven Central and OSV.dev runs once a day only when the worker has `DEPENDENCY_STATUS_ENABLED=true`, and it sends package names and versions only; otherwise the page lists the versions in use.

## Review submissions

In **Docs feedback**, filter and review reader submissions, then mark them triaged, resolved, or dismissed as appropriate. In **Pack moderation**, inspect marketplace submissions and certify or reject them; a rejection requires a reason visible to the publisher.

For settings within a single organization, see [Settings](./settings.md). If an action fails, check the displayed error and platform-operator access before retrying.
