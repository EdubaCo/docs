---
id: subscription-and-referrals
slug: /subscription-and-referrals
title: Plan, usage, and referral credits
sidebar_label: Plan & referrals
sidebar_position: 14.6
description: Review your workspace's subscription tier, resource limits, storage and database quotas, referral code, and account-credit ledger.
---

# Plan, usage, and referral credits

The **Subscription** section of Settings shows what your workspace's current
plan includes and lets workspace administrators track referral rewards and
account credits.

## Plan and usage (Settings → Plan & usage)

Open **Settings → Plan & usage** to view:

- **Current plan and tier** — whether your workspace is on **Starter**,
  **Professional**, or **Enterprise**, together with active seat count.
- **Plan limits** — your plan's allowances for published workflows, monthly
  runs, seats, managed object storage, and managed database size (displayed as
  **Unlimited** where no cap applies).
- **Current quota usage** — live managed storage and database consumption
  against your plan's limits. When managed storage or database capacity is
  reached, new document uploads are refused until the plan is upgraded or space
  is freed.
- **Included features** — which plan-gated modules (such as the
  [AI assistant](./ai.md)) are enabled for your tier. Core governance features
  (workflows, tasks, documents, procedures library, and policy/audit controls)
  are included across all tiers.

Plan assignment and upgrades are managed by platform operators in the
[back office](./app-admin.md).

## Cancel the plan {#cancel}

Select **Cancel plan** on **Settings → Plan & usage**. The plan keeps working
until the paid period ends. Then the workspace becomes read-only for 30 days:
you can read everything but change nothing. Renewing the plan undoes the
cancellation. Cancelling does not refund anything.

After the 30 days the platform operator can delete the workspace. To have it
deleted sooner, see [Delete the workspace](./settings.md#delete-workspace).

## Refunds {#refunds}

You can ask for two refunds on **Settings → Plan & usage**:

- **Refund the plan** within 7 days of the first payment, monthly or annual.
  The platform operator can change this period; the page shows the current one.
  Renewals and plan changes cannot be refunded.
- **Refund unused credit** at any time, for [AI credit](./ai.md#ai-credit) you
  bought and have not used. If you can see AI settings, the button is there too.

1. Select the button and check the calculation. A plan refund is the price
   before VAT, less the days used and the AI allowance used. A credit refund is
   what you paid for the unused part before VAT, less the top-up fee and any
   bank fee. A line shows whether VAT is returned.
2. Enter the Sheba number (IBAN) of the account to pay to. It is not needed when
   everything goes back to your account credit.
3. Select **Send request** and follow it under **Your requests**.

Until the platform operator decides, you can withdraw the request, and AI credit
in it is on hold. When a plan refund is approved, the plan ends and the workspace
becomes read-only. AI allowance used until then is also taken off. If a request
is rejected, the reason is shown next to it.

## Referral and credits (Settings → Referral & credits)

:::info Permission
Viewing **Settings → Referral & credits** requires the **`manageUsers`**
capability. Both the referral summary and credit ledger are read-only here;
adjustments and program settings are managed by platform operators.
:::

The page has two sections:

- **Referrals** — displays your workspace's unique **referral code** and
  copyable **share link**, your count of active referred workspaces, and (when
  the platform uses the tiered-discount reward model) your current discount
  percentage, progress toward the next tier, and expiry date.
- **Account credits** — displays your **spendable** balance, **pending**
  balance (referral rewards still within their hold window), and the immutable
  **credit ledger** showing every grant, redemption, and reversal with its
  date, source, status, and reason.

## Related

- [Storage and database connectors](./storage-and-connectors.md) — Enterprise bring-your-own storage and PostgreSQL options.
- [AI assistant](./ai.md) — plan-gated AI workflow assistance.
- [App admin](./app-admin.md) — how platform operators manage plans, wallets, and referral programs.
