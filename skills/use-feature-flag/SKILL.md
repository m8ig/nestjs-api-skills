---
name: use feature flag in project
description: Use when adding a feature flag to a NestJS API. Allows enabling/disabling endpoint groups at runtime via config without code changes. Covers BazaFeatures map, decorator usage on controllers/methods, and runtime toggling.
---

A feature flag lets you enable/disable entire endpoint groups at runtime without code changes. Applied via a decorator on the controller or method level.

## Defining features (in shared)

```typescript
export const ExampleFeatures = {
    ExampleList: 'example.list',
    ExampleCreate: 'example.create',
    ExampleAdmin: 'example.admin',
} as const;
```

## Enabling in bundle config

```typescript
bazaApiBundleConfigBuilder()
    .withFeatures({
        [ExampleFeatures.ExampleList]: true,
        [ExampleFeatures.ExampleCreate]: true,
        [ExampleFeatures.ExampleAdmin]: false,
    });
```

## Applying to controller

```typescript
@ApiTags('Example')
@Controller()
@UseGuards(FeaturesRequiredGuard)
@FeaturesRequired([ExampleFeatures.ExampleList])
export class ExampleController implements ExampleEndpoint {

    @Post(ExampleEndpointPaths.create)
    @FeaturesRequired([ExampleFeatures.ExampleCreate])
    async create(@Body() request: ExampleCreateRequest): Promise<ExampleDto> {
        return this.service.create(request);
    }

    // Requires BOTH features to be enabled
    @Post(ExampleEndpointPaths.adminAction)
    @FeaturesRequired([ExampleFeatures.ExampleAdmin, ExampleFeatures.ExampleCreate])
    async adminAction(): Promise<void> {
        return this.service.adminAction();
    }
}
```

## Checking features programmatically

```typescript
@Injectable()
export class ExampleService {
    constructor(private readonly featureService: BazaFeatureService) {}

    async doSomething(): Promise<void> {
        if (!this.featureService.isEnabled(ExampleFeatures.ExampleAdmin)) {
            throw new ForbiddenException();
        }
    }
}
```

## Rules
- Feature keys are dot-separated strings: `'domain.action'`
- `@FeaturesRequired()` accepts an array of keys — all must be enabled (AND logic)
- Multiple decorators = OR logic between them
- Features that are `false` or undefined → endpoint returns 403
- Feature definitions live in shared, feature values live in bundle config
