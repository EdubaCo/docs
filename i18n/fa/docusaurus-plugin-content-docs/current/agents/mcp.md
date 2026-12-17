---
id: agent-mcp
slug: /agents/mcp
title: راه‌اندازی MCP و ابزارها
sidebar_label: MCP و ابزارها
description: یک کلاینت MCP را به Eduba وصل کنید و همهٔ ابزارها را به کار ببرید، از جمله تأیید دومرحله‌ای انتشار.
---

# راه‌اندازی MCP و ابزارها

سرور MCP به دستیار هوش مصنوعی اجازه می‌دهد به‌جای فراخوانی‌های خام HTTP، با فهرستی از ابزارها در Eduba کار کند.

:::info پیش‌نیازها
طرح فضای کاری باید دسترسی عامل‌های هوشمند را داشته باشد؛ به‌طور پیش‌فرض فقط Enterprise آن را دارد. مدیر فضای کاری آن را در **تنظیمات ← دستیار هوش مصنوعی** با کلید **سرور MCP برای عامل‌های هوشمند** روشن می‌کند. اگر طرح این دسترسی را نداشته باشد، این کلید `402 agent_access_not_in_plan` می‌دهد، و فضای کاری‌ای که MCP در آن خاموش است `403 mcp_disabled`. MCP فقط توکن API می‌پذیرد؛ کوکی نشست `401 token_required` می‌گیرد.
:::

## وصل کردن کلاینت

یک کلاینت MCP از نوع streamable HTTP را به `POST /api/v1/mcp` روی میزبان فضای کاری وصل کنید، با توکن و نام کوتاه فضای کاری در سرآیندها. سرور حالت ندارد (stateless)؛ هر درخواست مستقل است.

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

این شکل فایل `.mcp.json` در Claude Code است؛ کلاینت‌های دیگر نام فیلدها را متفاوت می‌نویسند اما همین سه چیز را لازم دارند. توکن را از متغیر محیطی یا ابزار مدیریت رمزها بخوانید و در فایلی که کامیت می‌شود ذخیره نکنید.

برای آزمودن اتصال، فهرست ابزارها را دستی بگیرید:

```bash
curl -sS https://your-tenant.example.com/api/v1/mcp \
  -H "authorization: Bearer edb_YOUR_TOKEN" \
  -H "x-tenant-slug: your-tenant" \
  -H "content-type: application/json" \
  -H "accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

توکن فقط خواندن فقط ابزارهای خواندن را می‌بیند و توکن خواندن و نوشتن همه را. هر توکن در دقیقه ۶۰۰ فراخوانی می‌تواند داشته باشد.

## ابزارهای خواندن

| ابزار | آرگومان‌ها | خروجی |
|---|---|---|
| `list_directory` | `role?` | نام و واحد افراد، با نام نقش‌ها و گروه‌ها |
| `list_members` | `kind?` (`human` یا `machine`) | عضوها، با نقش‌هایی که می‌توان داد. به `manageUsers` نیاز دارد |
| `find_member` | `email` | عضوی که این ایمیل را دارد، یا فهرست خالی. به `manageUsers` نیاز دارد |
| `list_roles` | ندارد | نقش‌ها با تعداد عضو هر کدام. به `manageUsers` نیاز دارد |
| `list_workflows` | `page?`، `pageSize?`، `status?` (`draft`، `published`، `archived`) | گردش‌کارها با وضعیت و اجراهای فعال |
| `get_workflow` | `id` | یک گردش‌کار با پیش‌نویس و بازنگری‌هایش |
| `validate_workflow` | `id`، `graph?` (BPMN XML) | یافته‌های اعتبارسنجی پیش‌نویس ذخیره‌شده یا XML ارسالی. چیزی را تغییر نمی‌دهد |
| `get_run` | `runId` | وضعیت، گردش‌کار و مرحله‌های فعلی یک اجرا |
| `get_run_timeline` | `runId`، `afterSeq?`، `limit?` (تا ۵۰۰) | خط زمانی اجرا، از قدیم به جدید |
| `get_project_history` | `id`، `page?`، `pageSize?` | تصمیم‌ها، بازگشایی‌ها و بازنگری‌های یک پروژه |
| `list_tasks` | `page?`، `pageSize?`، `projectId?`، `assigneeUserId?`، `status?` (`active`، `completed`، `cancelled`)، `hasRun?` (`'true'` یا `'false'`)، `priority?`، `ownerUnitId?`، `dueAfter?`، `dueBefore?` | وظیفه‌هایی که کاربر ماشینی اجازهٔ دیدنشان را دارد |
| `search_docs`، `get_doc`، `list_docs` | `query` / `slug` / `section?`، و `locale?` | مستندات، اگر نصب شما آن را ارائه کند |

## ابزارهای نوشتن

ابزار نوشتن در یک فراخوانی اجرا می‌شود. هر کدام وضعیت و بدنهٔ مسیر REST را که اجرا کرده برمی‌گرداند.

| ابزار | آرگومان‌ها | نکته |
|---|---|---|
| `invite_member` | `email`، `roleIds` (دست‌کم یکی)، `displayName?`، `idempotencyKey?` | فقط با ایمیل، بدون رمز عبور و بدون لینک دعوت. نقش `tenant_admin` و نقش‌های مدیریت کاربران را رد می‌کند |
| `create_workflow_draft` | `name` | یک پیش‌نویس خالی تازه. اگر نام تکراری باشد `409 definition_name_taken` |
| `save_workflow_draft` | `id`، `graph` (BPMN XML)، `expectedUpdatedAt?` | `updatedAt` آخرین خواندن را بفرستید؛ اگر بعد از آن کسی پیش‌نویس را تغییر داده باشد `409 stale_draft` می‌گیرید |
| `create_project` | `name`، `customer?`، `projectType?`، `description?`، `workflowDefinitionId?`، `workflowRevisionId?`، `revisionSeriesId?`، `idempotencyKey?` | با `workflowDefinitionId` یک گردش‌کار منتشرشده را به پروژه وصل کنید |
| `start_task` | `name`، `definitionId`، `revisionId?`، `projectId?`، `responsible?`، `reviewer?`، `description?`، `dueAt?`، `priority?`، `ownerUnitId?`، `variables?`، `idempotencyKey?` | `responsible` و `reviewer` به شکل `{ "type": "user", "userId": "..." }` هستند، یا `role` با `roleId`، یا `group` با `groupId` |
| `upload_attachment` | `taskId`، `fileName`، `mimeType?`، `contentBase64` | تا ۴ مگابایت (MiB)، base64 استاندارد. `documentId`، `revisionId` و `revisionNumber` را برمی‌گرداند. همان `fileName` دوباره، بازنگری تازه‌ای اضافه می‌کند |

برای `invite_member`، `create_project` و `start_task` یک `idempotencyKey` تازه بفرستید و اگر همان فراخوانی را تکرار می‌کنید، همان کلید را به کار ببرید.

## ابزارهای زیرگردش

زیرگردش تکه‌ای از گردش‌کار است که می‌شود دوباره به کار برد. ابزارهایش مثل ابزارهای گردش‌کار هستند. `id` زیرگردش یک slug است که با `sf_` شروع می‌شود، نه uuid.

| ابزار | آرگومان‌ها | نکته |
|---|---|---|
| `list_subflows` | `page?`، `pageSize?`، فیلترها | خواندن |
| `get_subflow` | `id` | خواندن. یک زیرگردش با پیش‌نویس و بازنگری‌هایش |
| `validate_subflow` | `id`، `graph?`، `interface?`، `interfaceEdges?` | خواندن. با فقط `id` پیش‌نویس ذخیره‌شده را اعتبارسنجی می‌کند. چیزی را تغییر نمی‌دهد |
| `create_subflow` | `displayName`، `description?` | نوشتن. `subflowId` را برمی‌گرداند |
| `save_subflow_draft` | `id`، `interface`، `body`، `displayName?`، `description?` | نوشتن. پیش‌نویس را جایگزین می‌کند |
| `publish_subflow` | `id`، `acknowledgeCertifiedReview?`، `confirmationId?` | دو فراخوانی. پیش‌نمایش همان `validate_subflow` است |
| `reopen_subflow` | `id`، `confirmationId?` | دو فراخوانی. پیش‌نمایش همان `get_subflow` است |

## ابزارهای عمومی

ابزارهای نام‌دار کارهای رایج را پوشش می‌دهند. سه ابزار عمومی به هر عملیات دیگری که توکن می‌تواند صدا بزند می‌رسند، با همان بررسی‌های REST API.

| ابزار | آرگومان‌ها | کارش |
|---|---|---|
| `list_operations` | `tag?` | عملیاتی را که توکن می‌تواند صدا بزند فهرست می‌کند، هر کدام با `operationId`، `method`، `path`، `summary`، `tag`، `access` و `confirm`. توکن فقط خواندن فقط عملیات خواندن را می‌بیند |
| `describe_operation` | `operationId` | شرح OpenAPI عملیات را برمی‌گرداند |
| `call_api` | `operationId`، `pathParams?`، `query?`، `body?`، `idempotencyKey?`، `confirmationId?` | عملیات را با توکن شما، به‌صورت مسیر REST آن صدا می‌زند. فقط JSON می‌فرستد |

اول `list_operations`، بعد `describe_operation` و بعد `call_api` را صدا بزنید.

`call_api` برای هر `DELETE`، برای افزودن قانون دسترسی به یک نقش (`POST /roles/:id/rules`) و برای هر عملیاتی که مسیرش به `/publish`، `/archive`، `/deprecate` یا `/edit` ختم شود دو فراخوانی می‌خواهد. فراخوانی اول عملیات را نگه می‌دارد و `confirmationId` می‌دهد؛ همان آرگومان‌ها را با آن بفرستید تا عملیات اجرا شود.

`call_api` در این حالت‌ها رد می‌کند:

- `404 unknown_operation`: چنین `operationId`ای در سیستم نیست.
- `403 not_over_token`: توکن هیچ‌وقت نمی‌تواند آن را صدا بزند. پاسخ دلیلش را می‌گوید.
- `403 token_scope`: عملیات نوشتن با توکن فقط خواندن.
- `400 validation_failed`: پارامترهای مسیر، کوئری یا بدنه نمی‌خوانند.
- `confirmation_*`: تأیید نیست، استفاده شده، منقضی شده یا برای آرگومان‌های دیگری است.

هر ردّ دیگری پاسخ خود مسیر است.

## ابزارهای تأییدی: دو فراخوانی

`publish_workflow` (`id`، `graph?`)، `reopen_workflow` (`id`)، `publish_subflow` و `reopen_subflow` گردش‌کار یا زیرگردشی را تغییر می‌دهند که شاید مردم به آن تکیه کرده باشند، برای همین دو فراخوانی می‌خواهند.

1. ابزار را صدا بزنید. چیزی تغییر نمی‌کند. پاسخ `confirmationRequired: true` است، با `confirmationId`، `expiresAt`، آرگومان‌ها و `preview`: نتیجهٔ اعتبارسنجی برای انتشار، یا خود گردش‌کار یا زیرگردش برای بازکردن دوباره.
2. پیش‌نمایش را به یک نفر نشان دهید یا خودتان بررسی کنید. بعد ابزار را با **همان آرگومان‌ها** و `confirmationId` دوباره صدا بزنید.

تأیید ۱۰ دقیقه اعتبار دارد، فقط یک بار کار می‌کند و به همان کاربر توکن، همان ابزار و همان آرگومان‌ها بسته است. شناسهٔ دیگر، آرگومان تغییرکرده، شناسهٔ استفاده‌شده یا منقضی‌شده رد می‌شود (`confirmation_not_found`، `confirmation_args_changed`، `confirmation_used`، `confirmation_expired`).

انتشار گردش‌کاری که خطای اعتبارسنجی دارد با `422 publish_rejected` شکست می‌خورد، و انتشار چیزی که پیش‌نویس نیست با `409 not_draft`.

:::warning محافظ است، نه قفل
هر دو فراخوانی را یک توکن می‌فرستد، پس فراخوانی دوم جلوی اشتباه‌خواندن را می‌گیرد، نه جلوی عاملی با نیت بد را. [قواعد ایمنی](./safety.md) را ببینید.
:::

## خطای ابزار

فراخوانی ناموفق ابزار `isError: true` برمی‌گرداند و متن آن JSON است: `{ "status": 409, "error": { "error": "message", "code": "stale_draft" } }`. `status` همان وضعیت REST است. صفحهٔ [خطاها](./errors.md) را ببینید.
