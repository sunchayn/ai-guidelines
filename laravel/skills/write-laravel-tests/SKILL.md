---
name: write-laravel-tests
description: Use when testing Laravel Actions, Queries, models, commands, endpoints or MCP tools. Adds Laravel rules on top of write-php-tests.
metadata:
  author: sunchayn
---

# Laravel Tests

Apply `write-php-tests` first.

## Placement

- Unit and functional tests mirror the source path under `tests/App/`.
- Integration tests live under `tests/Integration/`, grouped by application, such as
  `tests/Integration/Http/`, `tests/Integration/Mcp/` and `tests/Integration/Console/`.
  Never put them under `tests/App/`.

### Integration test names

Name an integration test after its entry point, not after the class that serves it.

- Keep the application and domain folders of the source path.
- Leave out folders that only group classes by type, such as `Controllers`,
  `Commands` or `Server`.
- Leave out the `Controller`, `Tool` and `Command` suffixes.
- When one class serves several endpoints, name each file after its endpoint.

| Source | Test |
| --- | --- |
| `Http/Api/Article/Controllers/ShowArticleController.php` | `Http/Api/Article/ShowArticleIntegrationTest.php` |
| `Http/Api/Tools/Controllers/ToolController.php`, method `hash` | `Http/Api/Tools/HashIntegrationTest.php` |
| `Mcp/Article/Tools/SearchArticlesTool.php` | `Mcp/Article/Tools/SearchArticlesIntegrationTest.php` |
| `Console/Commands/PruneArticlesCommand.php` | `Console/PruneArticlesIntegrationTest.php` |

## Setup

- Resolve the subject with `resolve()`. Use `new` only in a unit test with no
  dependencies.
- Use factories with relationship helpers such as `->for($user)`.
- Write a factory chain on several lines. A bare one stays on one line, as in
  `User::factory()->create()`, where nothing is set, passed or read.
- Use semantic factory states, `count()` and sequences. Destructure the result when names
  help.
- Create unrelated data inline without variables.
- Assert with `assertModelExists` and `assertModelMissing` where possible.
- Fake the outside world, such as HTTP, queues, events, mail, storage and logs. Call
  `Http::preventStrayRequests()`.

## Functional tests

Actions, Queries, models and providers are tested here, including database effects.

## Integration tests

An integration test proves anything in the application layer, such as HTTP endpoints, MCP
tools and console commands.

| Entry point | Call it with |
| --- | --- |
| HTTP endpoint | The request helpers, such as `$this->postJson(route(...), $payload)` |
| MCP tool | The testing helpers of its server, such as `Server::tool($tool, $arguments)` |
| Console command | `$this->artisan(...)` |

### Every entry point

- One entry point per file, ending in `IntegrationTest.php`.
- A file covers its entry point, with the request and the resources of that entry point,
  and nothing else. The behaviour of Actions, Queries, services and jobs is proven in their
  functional tests.
- A test of a route group or of the middleware setup has no single entry point. It covers
  the middleware or renderer it proves, and no class of a domain module.
- Mock or spy every Action in every test, except `test_it_integrates`.
- Add one `test_it_integrates` when the other tests mock. It runs with no mocks and
  asserts only that the parts connect.
- Stub queries with the `stubQuery()` test helper, which works through the `QueryFactory`.
  When the codebase lacks either one, add it from @reference(laravel::query-factory.md).
- First assert what the entry point hands to the Action, then the output.
- Rejected input asserts the error and that the Action was not called.
- Cover success, validation and authorization, where each applies.
- Arrange state with factories or Actions. Never call another entry point to arrange.

### HTTP

- Cover unauthenticated access, access to another user's resource, and retries of
  idempotent creates, where each applies.
- Request routes by name.
- Test behaviour set on a route group or in the middleware setup once, over all its
  routes, not in each page test.
- For a route with several constrained parameters, give each parameter its own invalid
  case and keep the others valid.
- Resources need no test of their own. Assert the response shape here and add
  `#[CoversClass]` for the resource.
- Put the route and payload on their own lines, and one chain link per line.

```php
// Act

$response = $this->postJson(
    route('api.v1.folders.store'),
    ['name' => 'Reports'],
);

// Assert

$response
    ->assertCreated()
    ->assertJsonPath('name', 'Reports');
```
