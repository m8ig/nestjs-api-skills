---
name: use cqrs event and command handlers
description: Use when implementing CQRS commands, queries, or events in NestJS. All handlers must use cqrs(), cqrsCommand(), or cqrsQuery() wrappers for error handling and structured logging. Covers handler structure, registration, and dispatch patterns.
---

NestJS CQRS event/command handlers must always be wrapped with `cqrs()`, `cqrsCommand()`, or `cqrsQuery()` utilities. These wrappers add error handling and structured logging.

## Three wrapper functions

```typescript
import { cqrs, cqrsCommand, cqrsQuery } from '@scaliolabs/baza-core-api';

// For @EventsHandler — fire-and-forget, no return value
cqrs('HandlerName', async () => { ... });

// For @CommandHandler — returns result, rethrows errors
const result = await cqrsCommand('HandlerName', async () => { ... });

// For @QueryHandler — same as cqrsCommand but semantically for queries
const data = await cqrsQuery('HandlerName', async () => { ... });
```

## Event handler pattern

```typescript
@EventsHandler(ExampleCreatedEvent)
export class ExampleCreatedEventHandler implements IEventHandler<ExampleCreatedEvent> {
    constructor(
        private readonly mailService: MailService,
        private readonly logger: BazaLogger,
    ) {}

    handle(event: ExampleCreatedEvent): void {
        cqrs(ExampleCreatedEventHandler.name, async () => {
            if (event.payload.type !== ExampleType.Specific) return;

            await this.mailService.sendWelcome(event.payload.userId);

            this.logger.info(`[ExampleCreatedEventHandler] processed for userId ${event.payload.userId}`);
        });
    }
}
```

## Command handler pattern

```typescript
export class SendExampleEmailCommand {
    constructor(public readonly userId: number, public readonly templateName: string) {}
}

@CommandHandler(SendExampleEmailCommand)
export class SendExampleEmailCommandHandler implements ICommandHandler<SendExampleEmailCommand> {
    constructor(private readonly mailService: MailService) {}

    async execute(command: SendExampleEmailCommand): Promise<void> {
        return cqrsCommand(SendExampleEmailCommandHandler.name, async () => {
            await this.mailService.send({ userId: command.userId, template: command.templateName });
        });
    }
}
```

## Dispatching events and commands

```typescript
@Injectable()
export class ExampleService {
    constructor(
        private readonly eventBus: EventBus,
        private readonly commandBus: CommandBus,
    ) {}

    async create(request: ExampleCreateRequest): Promise<ExampleDto> {
        const entity = await this.repository.save(request);

        this.eventBus.publish(new ExampleCreatedEvent({ id: entity.id, type: entity.type }));
        await this.commandBus.execute(new SendExampleEmailCommand(entity.userId, 'welcome'));

        return ExampleMapper.toDto(entity);
    }
}
```

## Rules
- `handle()` in `@EventsHandler` is **synchronous** — always wrap async logic in `cqrs()`
- `execute()` in `@CommandHandler` is **async** — use `cqrsCommand()` and `await` it
- First argument to wrappers is the handler class name: `ClassName.name`
- Never `throw` inside `cqrs()` — errors are caught and logged automatically
- `cqrsCommand()` and `cqrsQuery()` **do rethrow** errors — handle them in callers
- Register all handlers in the feature module's `providers` array
