---
name: add env service
description: Use when adding environment variable handling to a NestJS API. EnvService provides typed, validated access to process.env — throws on missing required vars at startup instead of failing silently at runtime.
---

`EnvService` is a typed, validated wrapper around `process.env`. It throws on missing required vars and validates types at startup.

## Usage

```typescript
constructor(private readonly env: EnvService) {}

// String (throws if missing and no defaultValue)
const apiKey = this.env.getAsString('STRIPE_API_KEY');

// String with fallback
const logLevel = this.env.getAsString('LOG_LEVEL', { defaultValue: 'info' });

// Number
const port = this.env.getAsNumeric('PORT', { defaultValue: 3000 });

// Boolean ('true'/'1'/'yes' → true, 'false'/'0'/'no' → false)
const debugMode = this.env.getAsBoolean('DEBUG', { defaultValue: false });

// Enum (throws if value not in enum)
const environment = this.env.getAsEnum('APP_ENV', {
    enum: BazaEnvironments,
    defaultValue: BazaEnvironments.Local,
});
```

## Environment helpers

```typescript
this.env.isProductionEnvironment        // BAZA_ENV in [prod, uat, preprod]
this.env.isLocalEnvironment             // BAZA_ENV = local
this.env.isTestEnvironment              // BAZA_ENV = e2e or unit-test
this.env.isPublicProductionEnvironment  // BAZA_ENV = prod only
this.env.isSentryAllowedEnvironment     // same as production
this.env.areWatchersAllowed             // false in test environments
this.env.isMasterNode                   // BAZA_MASTER=true
```

## Singleton access (outside of DI context)

```typescript
if (EnvService.hasInstance()) {
    const env = EnvService.getInstance();
    const port = env.getAsNumeric('PORT');
}
```

## Defining typed env keys (in shared)

```typescript
export interface ExampleEnvironments {
    EXAMPLE_API_KEY: string;
    EXAMPLE_TIMEOUT_MS: string;
    EXAMPLE_FEATURE_ENABLED: string;
}

constructor(private readonly env: EnvService<ExampleEnvironments>) {}
const key = this.env.getAsString('EXAMPLE_API_KEY'); // type-checked key name
```

## Loading .env file (in bootstrap)

```typescript
// In main.ts before NestFactory.create()
EnvService.importEnvFile({ filePath: '.env' });
```

## Rules
- Always use `EnvService` instead of `process.env` directly — it validates types and throws clearly
- All env keys should be `SCREAMING_SNAKE_CASE`
- Define env key interfaces in shared so they're reusable across the monorepo
- Use `defaultValue` for optional vars; omit it to make the var required (will throw at startup)
- Check `isTestEnvironment` to skip side effects in tests (emails, watchers, external API calls)
