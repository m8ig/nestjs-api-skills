---
name: add Integration tests
description: Use when writing E2E or integration tests for a NestJS API feature. Tests run against a live API via node-access HTTP clients and cover full request-response cycles including auth, database, and external services.
---

Integration tests (E2E) run against a live API using `node-access` classes. They test full request-response cycles, including auth, database, and external services.

## File location

Inside the feature API lib:
`libs/baza-core-api/src/libs/{feature}/src/lib/integration-tests/tests/{NN}-{feature}-{scenario}.spec.ts`

Number prefix controls execution order: `01-`, `02-`, etc.

## Test structure

```typescript
import 'reflect-metadata';
import { BazaE2eNodeAccess, BazaE2eFixturesNodeAccess } from '@scaliolabs/baza-core-node-access';
import { BazaDataAccessNode } from '@scaliolabs/baza-data-access-node';
import { ExampleNodeAccess } from '@scaliolabs/example-node-access';
import { ExampleErrorCodes, isBazaErrorResponse } from '@scaliolabs/example-shared';

xdescribe('@example-api/integration-tests/01-example-crud.spec.ts', () => {
    const http = new BazaDataAccessNode();

    const e2e = new BazaE2eNodeAccess(http);
    const fixtures = new BazaE2eFixturesNodeAccess(http);
    const example = new ExampleNodeAccess(http);

    let createdId: number;

    beforeAll(async () => {
        await e2e.flush();
        await fixtures.up({
            fixtures: [BazaCoreE2eFixtures.BazaCoreAuthExampleUser],
            specFile: __filename,
        });
        await http.setJwt(await e2e.loginAsUser());
    });

    it('should create example', async () => {
        const response = await example.create({ name: 'Test Example' });

        expect(isBazaErrorResponse(response)).toBeFalsy();
        expect(response.id).toBeDefined();
        expect(response.name).toBe('Test Example');

        createdId = response.id;
    });

    it('should return 404 for unknown id', async () => {
        const response = await example.getById({ id: 99999 });

        expect(isBazaErrorResponse(response)).toBeTruthy();
        expect((response as any).message).toBe(ExampleErrorCodes.ExampleNotFound);
    });

    it('should list examples', async () => {
        const response = await example.list({ index: 1, size: 10 });

        expect(isBazaErrorResponse(response)).toBeFalsy();
        expect(response.items.length).toBeGreaterThan(0);
        expect(response.pager.total).toBeGreaterThan(0);
    });

    it('should delete example', async () => {
        const response = await example.delete({ id: createdId });

        expect(isBazaErrorResponse(response)).toBeFalsy();
    });
});
```

## Auth patterns

```typescript
await http.setJwt(await e2e.loginAsUser());
await http.setJwt(await e2e.loginAsAdmin());
http.clearJwt();
```

## Error checking

```typescript
import { isBazaErrorResponse } from '@scaliolabs/baza-core-shared';

expect(isBazaErrorResponse(response)).toBeFalsy();  // success
expect(isBazaErrorResponse(response)).toBeTruthy(); // error
expect((response as any).message).toBe(ExampleErrorCodes.ExampleNotFound);
```

## Rules
- Use `xdescribe` (not `describe`) — skipped in CI by default, run only against a live API
- Always `flush()` in `beforeAll` to ensure clean DB state
- Test file name starts with a number that controls order: `01-`, `02-`
- Tests within a file run in order — use shared variables (`let createdId`) to pass state between them
- One spec file per scenario/flow, not per endpoint
- Never hardcode test user credentials — use `e2e.loginAsUser()` / `e2e.loginAsAdmin()`
- Use `BazaDataAccessNode` (not Angular's HttpClient) — it's a plain Node.js HTTP client
