---
name: add bundle config
description: Use when setting up or modifying the top-level bundle orchestrator for an API, CMS, or Web app in the Baza framework. The bundle wires together all feature modules and exposes a fluent configuration builder.
---

A bundle is the top-level orchestrator for an app (API, CMS, or Web). It wires together all feature modules and exposes a fluent configuration builder.

## Where it lives
- API bundle: `libs/baza-core-api/src/bundle/`
- CMS bundle: `libs/baza-core-cms/src/bundle/`
- Web bundle: `libs/baza-core-web/src/bundle/`

## Folder structure

```
bundle/
  src/
    lib/
      module-configs/
        {feature}.module-config.ts    ← default config for each feature module
      {name}-bundle.config.ts         ← config interface + builder class
      {name}-bundle.module-configs.ts ← aggregate type of all module configs
      {name}-bundle.module.ts         ← root NestJS/Angular module
    index.ts
```

## Config interface + builder pattern

The bundle exposes a typed config via a **builder with fluent API** (method chaining). All `with*()` methods return `this`:

```typescript
export interface ExampleBundleConfig {
    featureEnabled: boolean;
    maxItems: number;
    sentry?: { dsn: string };
}

export class ExampleBundleConfigBuilder {
    private _config: ExampleBundleConfig = {
        featureEnabled: true,
        maxItems: 100,
    };

    get config(): ExampleBundleConfig {
        return this._config;
    }

    withFeatureEnabled(enabled: boolean): ExampleBundleConfigBuilder {
        this._config.featureEnabled = enabled;
        return this;
    }

    withMaxItems(count: number): ExampleBundleConfigBuilder {
        this._config.maxItems = count;
        return this;
    }

    withSentry(dsn: string): ExampleBundleConfigBuilder {
        this._config.sentry = { dsn };
        return this;
    }
}

const configBuilder = new ExampleBundleConfigBuilder();

export function exampleBundleConfigBuilder(): ExampleBundleConfigBuilder {
    return configBuilder;
}
```

## Module-config pattern

Each feature module has its own config file that reads from the bundle config:

```typescript
export function exampleFeatureModuleConfig(): ExampleFeatureModuleOptions {
    const config = exampleBundleConfigBuilder().config;
    return {
        enabled: config.featureEnabled,
        maxItems: config.maxItems,
    };
}
```

## Module pattern

```typescript
@Module({
    imports: [
        ExampleFeatureModule.forRoot(exampleFeatureModuleConfig()),
        AnotherFeatureModule.forRoot(anotherFeatureModuleConfig()),
    ],
})
export class ExampleBundleModule {}
```

## How it's used in an app

```typescript
exampleBundleConfigBuilder()
    .withFeatureEnabled(true)
    .withMaxItems(50)
    .withSentry(process.env.SENTRY_DSN);
```

## Rules
- Bundle config is a **singleton** — call `configBuilder()` anywhere, always the same instance
- All `with*()` builder methods return `this` for chaining
- Module configs are functions that read from the builder — called lazily at module init time
- Bundle modules do NOT contain business logic — only wiring/imports
- Default values are set in the builder constructor (all fields should have sensible defaults)
- Optional features (Sentry, Redis, etc.) are `undefined` by default and enabled via `with*()` methods
