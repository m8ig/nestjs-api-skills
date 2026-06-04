---
name: use watcher pattern (scheduled tasks)
description: Use when adding a scheduled background task to a NestJS API. Covers the Watcher pattern — @Interval() service with distributed lock to guarantee single-node execution in a cluster. Includes naming conventions, file structure, and registration.
---

Watchers are NestJS services with `@Interval()` scheduled tasks. They use distributed lock to ensure only one node in a cluster runs the task at a time.

## Naming convention

`{domain}-{task-description}.watcher.ts`
Class: `BazaExampleCleanupWatcher`

## Template

```typescript
import { Injectable } from '@nestjs/common';
import { Interval } from '@nestjs/schedule';
import { Connection, Repository } from 'typeorm';
import { BazaDistributedLockService, BazaLogger } from '@scaliolabs/baza-core-api';
import { ExampleEntity } from '../entities/example.entity';
import { exampleApiConfig } from '@scaliolabs/example-shared';

const INTERVAL = 24 * 3600 * 1000; // 24 hours in ms

@Injectable()
export class BazaExampleCleanupWatcher {
    constructor(
        private readonly connection: Connection,
        private readonly logger: BazaLogger,
        private readonly distributedLock: BazaDistributedLockService,
    ) {
        this.logger.setContext(this.constructor.name);
    }

    get repository(): Repository<ExampleEntity> {
        return this.connection.getRepository(ExampleEntity);
    }

    @Interval(INTERVAL)
    async start(): Promise<void> {
        try {
            const config = exampleApiConfig().watcherConfig;
            if (!config.BazaExampleCleanupWatcher.enabled) return;

            const lockKey = this.constructor.name;
            if (await this.distributedLock.isLocked(lockKey)) return;

            const locked = await this.distributedLock.setLock(lockKey);
            if (!locked) return;

            this.logger.info(`Scheduled task ${this.constructor.name} started`);

            await this.repository.delete({ processed: true });

            this.logger.info(`Scheduled task ${this.constructor.name} completed`);
        } catch (error) {
            this.logger.error(`Scheduled task ${this.constructor.name} failed: ${error}`);
        }
    }
}
```

## Watcher config in bundle config

```typescript
export interface ExampleApiBundleConfig {
    watcherConfig: {
        BazaExampleCleanupWatcher: WatcherConfig; // { enabled: boolean }
    };
}

// Default in config builder
watcherConfig: {
    BazaExampleCleanupWatcher: { enabled: true },
}
```

## Common intervals

```typescript
const INTERVAL_1_HOUR   = 60 * 60 * 1000;
const INTERVAL_6_HOURS  = 6 * 3600 * 1000;
const INTERVAL_24_HOURS = 24 * 3600 * 1000;
```

## Rules
- Always check `config.watcherConfig.WatcherName.enabled` before running
- Always check distributed lock — prevents parallel execution in clustered environments
- Lock key = `this.constructor.name` — unique per watcher class
- Catch all errors and log them — uncaught errors can crash NestJS scheduler
- Don't release the lock manually — let it expire by TTL to block repeated runs
- Register watcher in the feature module's `providers` array
- Gate with `EnvService.areWatchersAllowed` to disable in test environments
