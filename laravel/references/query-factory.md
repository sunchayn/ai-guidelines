# Query Factory

The `QueryFactory` class resolves Query classes through the container. Code that needs a
Query asks the factory for it, so a test can replace the Query with a stub.

A package uses `src/` and its own namespace in place of `app/` and `App`. Adjust the paths
when the project's module layout differs.

## Factory

`app/Modules/Shared/Queries/QueryFactory.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\Shared\Queries;

use Illuminate\Container\Container;

class QueryFactory
{
    public function __construct(
        private readonly Container $container,
    ) {}

    /**
     * Create a new query instance.
     *
     * @template T of object
     *
     * @param  class-string<T>  $class
     * @param  mixed  ...$parameters
     * @return T
     */
    public function new(string $class, mixed ...$parameters): object
    {
        /** @var T */
        return $this->container->makeWith(
            abstract: $class,
            parameters: $parameters,
        );
    }
}
```

## Usage

Pass the constructor arguments of the Query by name. Keep the Query class open for
mocking, so do not mark it `final`.

```php
final readonly class ListArticlesController
{
    public function __construct(
        private QueryFactory $queryFactory,
    ) {}

    public function __invoke(ListArticlesRequest $request): AnonymousResourceCollection
    {
        $articles = $this->queryFactory
            ->new(
                class: SearchArticlesQuery::class,
                searchQuery: $request->string('q')->toString(),
            )
            ->paginate();

        return ArticleResource::collection($articles);
    }
}
```

## Test helper

Add this to the base test case that the integration tests extend. It needs the `Closure`
and `Mockery` imports.

```php
/**
 * @var array<class-string, Mockery\MockInterface>
 */
private array $queryStubs = [];

/**
 * Stub the result of a query method, and optionally check its constructor arguments.
 *
 * @param  class-string  $query
 */
protected function stubQuery(
    string $query,
    string $method,
    mixed $result,
    ?Closure $constructorAssert = null,
): void {
    if (! isset($this->queryStubs[$query])) {
        $stub = Mockery::mock($query);

        $this->app->bind($query, function ($app, array $parameters) use ($stub, $constructorAssert) {
            $this->assertTrue(
                value($constructorAssert, ...$parameters) ?? true,
            );

            return $stub;
        });

        $this->queryStubs[$query] = $stub;
    }

    $this->queryStubs[$query]
        ->shouldReceive($method)
        ->andReturn($result);
}
```

In a test.

```php
// Anticipate

$this->stubQuery(
    query: SearchArticlesQuery::class,
    method: 'paginate',
    result: $paginator,
    constructorAssert: function (string $searchQuery): bool {
        $this->assertSame(
            expected: 'laravel',
            actual: $searchQuery,
        );

        return true;
    },
);
```

## Factory test

The test lives in `tests/App/Modules/Shared/Queries/QueryFactoryFunctionalTest.php`.
Cover that the factory resolves a Query with named parameters, and that it returns an
instance bound in the container.
