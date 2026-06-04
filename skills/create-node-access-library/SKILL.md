---
name: create a node-access library
description: Use when creating the Node.js HTTP client layer for E2E tests or server-side scripts. Promise-based wrappers (not Observable) with the same endpoint contract as data-access. Used only in test environments.
---

A node-access library is the **Node.js HTTP client layer** — Promise-based wrappers used in E2E tests and server-side scripts. Lives inside `baza-core-node-access/src/libs/`.

Same contract as data-access, but Promise-based instead of Observable-based.

## Where it lives
`libs/baza-core-node-access/src/libs/{feature-name}/src/lib/`

## Folder structure

```
src/
  lib/
    {feature}.node-access.ts
    {feature}-cms.node-access.ts      ← CMS variant (if needed)
  index.ts
```

## Node-access class pattern

Plain class (no Angular DI), receives `BazaDataAccessNode` in constructor. Uses `async/await`:

```typescript
export class ExampleNodeAccess implements ExampleEndpoint {
    constructor(private readonly http: BazaDataAccessNode) {}

    async list(request: ExampleListRequest): Promise<ExampleListResponse> {
        return this.http.get(ExampleEndpointPaths.list, request);
    }

    async getById(request: ExampleGetByIdRequest): Promise<ExampleDto> {
        return this.http.get(ExampleEndpointPaths.getById, request);
    }

    async create(request: ExampleCreateRequest): Promise<ExampleDto> {
        return this.http.post(ExampleEndpointPaths.create, request);
    }

    async update(request: ExampleUpdateRequest): Promise<ExampleDto> {
        return this.http.post(ExampleEndpointPaths.update, request);
    }

    async delete(request: ExampleDeleteRequest): Promise<void> {
        return this.http.post(ExampleEndpointPaths.delete, request, {
            asJsonResponse: false,
        });
    }
}
```

## HTTP options

```typescript
// For endpoints that return no body (void)
this.http.post(path, request, { asJsonResponse: false });

// For public endpoints that don't require auth
this.http.post(path, request, { withJwt: false });
```

## Rules
- No Angular — plain TypeScript classes only
- `async/await` + `Promise`, never `Observable`
- Must implement the `*Endpoint` interface from shared — same as data-access
- Use `{ asJsonResponse: false }` for void responses
- Use `{ withJwt: false }` for public endpoints that don't require auth
- Primary use cases: E2E tests, CLI scripts, server-to-server calls
