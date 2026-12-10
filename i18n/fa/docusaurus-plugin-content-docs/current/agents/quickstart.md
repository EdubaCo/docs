---
id: agent-quickstart
slug: /agents/quickstart
title: شروع سریع با curl
sidebar_label: شروع سریع با curl
description: با curl اولین خواندن و اولین نوشتن را روی API انجام دهید؛ با مقدارهای نمونه.
---

# شروع سریع با curl

مقدارهای زیر نمونه‌اند. نام کوتاه فضای کاری و توکن خودتان را در متغیرها بگذارید و توکن را در اسکریپت‌هایی که به اشتراک می‌گذارید یا کامیت می‌کنید نگذارید.

```bash
export EDUBA_URL="https://your-tenant.example.com/api/v1"
export EDUBA_SLUG="your-tenant"
export EDUBA_TOKEN="edb_YOUR_TOKEN"

eduba() {
  curl -sS "$@" \
    -H "authorization: Bearer $EDUBA_TOKEN" \
    -H "x-tenant-slug: $EDUBA_SLUG" \
    -H "accept: application/json"
}
```

## خواندن: نقش‌ها و گردش‌کارها

```bash
eduba "$EDUBA_URL/roles"
eduba "$EDUBA_URL/definitions?status=published&pageSize=20"
```

توکن فقط‌خواندنی کافی است. برای دیدن فهرست گردش‌کارها، کاربر ماشینیِ توکن باید مجوز طراحی گردش‌کار هم داشته باشد. این فهرست `id` هر گردش‌کار را می‌دهد، و برای شروع وظیفه به آن نیاز دارید.

## نوشتن: شروع یک وظیفه

این کار توکن **خواندن و نوشتن** می‌خواهد، با کاربر ماشینی‌ای که اجازهٔ ساخت وظیفه دارد.

```bash
eduba -X POST "$EDUBA_URL/tasks" \
  -H "content-type: application/json" \
  -H "idempotency-key: nightly-2026-12-07-001" \
  -d '{"name": "Review drawing A-100", "definitionId": "WORKFLOW_ID", "priority": "normal"}'
```

پاسخ (`201`) شامل `id` وظیفه و `runId` آن است. اگر همین فراخوانی را با همان `Idempotency-Key` و همان بدنه دوباره بفرستید، مثلاً بعد از قطع شدن اتصال، Eduba همان وظیفه را برمی‌گرداند و وظیفهٔ دومی نمی‌سازد.

## پیگیری اجرا

```bash
eduba "$EDUBA_URL/runs/RUN_ID"
eduba "$EDUBA_URL/runs/RUN_ID/timeline?limit=50"
```

اگر فراخوانی خطا داد، صفحهٔ [خطاها](./errors.md) را ببینید.
