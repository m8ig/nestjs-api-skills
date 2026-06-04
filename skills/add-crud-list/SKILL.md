---
name: add crud generic list service
description: Use when adding a paginated list endpoint to a NestJS feature. Covers CrudService.find() pattern to avoid duplicating find+count+pagination logic in every service.
---

`CrudService` — generic paginated list service. Instead of writing `find + count + pagination` logic in every service, delegate to `CrudService.find()`.

## Usage in a service

```typescript
@Injectable()
export class ExampleService {
    constructor(
        private readonly crud: CrudService,
        private readonly connection: Connection,
    ) {}

    async list(request: ExampleListRequest): Promise<CrudListResponseDto<ExampleDto>> {
        return this.crud.find<ExampleEntity, ExampleDto>({
            entity: ExampleEntity,
            request,
            findOptions: {
                where: { isActive: true },
                relations: ['owner'],
            },
            mapper: async (items) => items.map(ExampleMapper.toDto),
            postprocess: async (items) => {
                for (const item of items) {
                    item.extraData = await this.fetchExtra(item.id);
                }
            },
            withMaxSortOrder: true,
            sortMode: 'DESC',
        });
    }
}
```

## Request/Response DTOs (from shared)

```typescript
export class ExampleListRequest extends CrudListRequestDto<ExampleDto> {
    @ApiModelProperty({ required: false })
    @IsOptional()
    @IsBoolean()
    isActive?: boolean;
}

// Response is always CrudListResponseDto<DTO>
// { items: ExampleDto[], pager: { index, size, total }, maxSortOrder?, sortMode? }
```

## Pagination behavior

- Default page: `index = 1`, `size = 10`
- `index = -1` or `size = -1` disables pagination (returns all records)
- Sort via `request.sort.commands = [{ field: 'createdAt', order: 'DESC' }]`

## Rules
- `CrudService` handles pagination, sorting and counting — don't re-implement it
- Always pass `mapper` to convert entities to DTOs — never expose raw entities
- `findOptions.where` supports TypeORM `FindManyOptions` syntax
- Import `CrudService` from `baza-crud` and add `BazaCrudApiModule` to your module imports
