---
name: create an api library
description: Use when adding NestJS backend implementation for a new feature in the Baza monorepo. Covers controller, service, entity, mapper structure and how to register the module in the bundle.
---

An API library contains the NestJS server-side implementation of a feature. It lives inside `baza-core-api/src/libs/` as a nested sub-library.

## Where it lives
`libs/baza-core-api/src/libs/{feature-name}/src/lib/`

## Folder structure

```
src/
  lib/
    entities/
      {feature}.entity.ts
    repositories/
      {feature}.repository.ts
    services/
      {feature}.service.ts
    exceptions/
      {feature}-not-found.exception.ts
      {feature}-already-exists.exception.ts
    mappers/
      {feature}.mapper.ts
    command-handler/
      {feature}-create.command-handler.ts
    decorators/
      req-{feature}.decorator.ts
    {feature}.module.ts
    {feature}.controller.ts
  index.ts
```

## Controller pattern

```typescript
@ApiTags('Example')
@Controller()
export class ExampleController implements ExampleEndpoint {
    constructor(private readonly exampleService: ExampleService) {}

    @Post(ExampleEndpointPaths.create)
    async create(@Body() request: ExampleCreateRequest): Promise<ExampleDto> {
        return this.exampleService.create(request);
    }

    @Get(ExampleEndpointPaths.getById)
    async getById(@Query() request: ExampleGetByIdRequest): Promise<ExampleDto> {
        return this.exampleService.getById(request);
    }
}
```

## Exception pattern

```typescript
import { BadRequestException } from '@nestjs/common';
import { ExampleErrorCodes } from '@scaliolabs/baza-core-shared';

export class ExampleNotFoundException extends BadRequestException {
    constructor() {
        super(ExampleErrorCodes.ExampleNotFound);
    }
}
```

## Mapper pattern

```typescript
export class ExampleMapper {
    static toDto(entity: ExampleEntity): ExampleDto {
        return {
            id: entity.id,
            name: entity.name,
            createdAt: entity.createdAt,
        };
    }

    static toDtoList(entities: ExampleEntity[]): ExampleDto[] {
        return entities.map(ExampleMapper.toDto);
    }
}
```

## Entity pattern

```typescript
@Entity('example')
export class ExampleEntity {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @CreateDateColumn()
    createdAt: Date;

    @UpdateDateColumn()
    updatedAt: Date;
}
```

## Module pattern

```typescript
@Module({
    imports: [TypeOrmModule.forFeature([ExampleEntity])],
    controllers: [ExampleController],
    providers: [ExampleService, ExampleRepository],
    exports: [ExampleService],
})
export class ExampleModule {}
```

## Rules
- Error codes are always imported from the corresponding `*-shared` library, never defined in api lib
- Exceptions extend NestJS `BadRequestException`, `NotFoundException`, `ForbiddenException`, etc.
- Mappers use static methods only — no state, no DI
- Controller implements the `*Endpoint` interface from shared — signature must match exactly
- Services contain all business logic; controllers are thin wrappers
