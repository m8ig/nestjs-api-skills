---
name: use redis patterns (lock, session, progress)
description: "Use when implementing Redis-based patterns in NestJS. Covers three utilities: distributed lock (prevent parallel execution across nodes), session storage (short-lived key-value with TTL), and progress tracking (report long-running task status to clients)."
---

Three Redis-backed utilities for common async/concurrency scenarios.

---

## 1. Distributed Lock — prevent parallel execution across nodes

Use for scheduled tasks, one-time migrations, any operation that must not run concurrently.

```typescript
constructor(private readonly lock: BazaDistributedLockService) {}

async runExclusiveOperation(): Promise<void> {
    const key = 'my-operation-name';

    if (await this.lock.isLocked(key)) return;
    const acquired = await this.lock.setLock(key); // default TTL: 10 min
    if (!acquired) return;

    try {
        await this.doWork();
    } finally {
        await this.lock.releaseLock(key);
    }
}

// Custom TTL (seconds)
await this.lock.setLock(key, 30 * 60); // 30 minutes
```

**Master node election:**
```typescript
if (await this.lock.isMasterNode()) {
    await this.runMasterOnlyTask();
}
```

---

## 2. Session Lock — prevent concurrent writes per user

Use for financial operations, state machines, anything where two concurrent requests for the same user would cause inconsistency.

```typescript
constructor(private readonly sessionLock: BazaSessionLockService) {}

async processPayment(accountId: number, request: PaymentRequest): Promise<{ result: PaymentDto; sessionUpdateId: string }> {
    return this.sessionLock.run(
        () => this.paymentService.process(accountId, request),
        {
            prefix: 'PAYMENT',
            accountId,
            sessionTtlSeconds: 30,
            sessionUpdateId: request.sessionUpdateId,
        },
    );
}
```

Throws `BazaSessionLockedException` if account already has an active lock.
Throws `BazaSessionUpdateIdMismatchException` if `sessionUpdateId` doesn't match.

---

## 3. Progress Status — track long-running async operations

Use for bulk imports, batch processing, any operation where the client polls for progress.

```typescript
constructor(private readonly progress: BazaProgressStatusService) {}

async runBulkImport(items: Item[], correlationId: string): Promise<void> {
    for (let i = 0; i < items.length; i++) {
        await this.processItem(items[i]);

        await this.progress.upsertProgressStatus({
            title: 'bulk-import',
            category: BazaProgressStatusCategoryType.Import,
            progressCount: i + 1,
            totalCount: items.length,
            idempotencyId: correlationId,
        }, correlationId);
    }
}

async getProgress(title: string): Promise<BazaProgressStatusItem> {
    return this.progress.getProgressStatus(title, BazaProgressStatusCategoryType.Import);
}
```

Progress item shape: `{ title, progressCount, totalCount, category, startDate, endDate? }`

TTL: 3 days. When `progressCount === totalCount`, `endDate` is set automatically.

---

## Rules
- All three utilities require Redis — ensure `RedisModule` is imported
- Distributed lock: use class name as key in watchers, use operation name in services
- Session lock: always return `sessionUpdateId` to the client, validate it on next call
- Progress: `progressCount = 0` resets an existing progress entry
- Never store sensitive data in progress status — it's plaintext JSON in Redis
