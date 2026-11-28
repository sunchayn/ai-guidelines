---
name: create-query
description: Use when adding a read operation in Laravel, such as a list, search, filtered or paginated read.
metadata:
  author: sunchayn
---

# Query Classes

Actions change state. Queries read it.

## When to create one

- Create a Query for pagination, joins, filtering, search or several eager loads.
- Keep a simple lookup such as `find` or `findOrFail` as inline Eloquent.

## Shape

- Place it in `app/Modules/{Domain}/Queries/` with the `Query` suffix.
- Filters go in the constructor. Execution methods such as `get` and `paginate` receive
  paging arguments.
- A private `query()` method builds the base builder.
- Eager load every relation the consumer needs.
- Resolve every Query through the `QueryFactory`. When the codebase has none, add it from
  @reference(laravel::query-factory.md) before using the Query.

```php
class PublishedArticlesQuery
{
    public function __construct(
        private readonly ?string $topic = null,
    ) {}

    /**
     * @return LengthAwarePaginator<int, Article>
     */
    public function paginate(int $perPage = 10): LengthAwarePaginator
    {
        return $this->query()->paginate($perPage);
    }

    /**
     * @return Builder<Article>
     */
    private function query(): Builder
    {
        return Article::query()
            ->published()
            ->with('activeRevision')
            ->when(
                $this->topic !== null,
                fn (Builder $query) => $query->where('topic', $this->topic),
            )
            ->latest('published_at');
    }
}
```

## Tests

Use a functional test. Check filtering, ordering, pagination and eager loading.
