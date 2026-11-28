---
name: write-laravel-code
description: Use when writing, changing or reviewing any code in a Laravel application or package. Start here. It holds the Laravel conventions and points at the skill for each kind of work.
metadata:
  author: sunchayn
---

# Laravel Code

Apply `write-php-code` too. The project's own guidelines and conventions come first.

## Pick the skills

Apply every skill that matches the work.

| Work | Skill |
| --- | --- |
| Deciding where a class belongs, or adding a module or Service | `structure-laravel-modules` |
| A write operation, its input or its DTO | `create-action` |
| A read operation, such as a list, search or filter | `create-query` |
| A migration, model, factory or seeder | `create-database-model` |
| Designing or reviewing API routes and errors | `design-rest-api` |
| A route, controller, Form Request or API resource | `create-endpoint` |
| An MCP tool, resource or prompt | `create-mcp-tool` |
| Any test | `write-laravel-tests` |

For a feature that needs several, work in this order. Database, then Action or Query, then
the application that calls it. Write each test with the code it covers.

## Events and side effects

Prefer an event driven architecture. An Action does its one business operation and
dispatches an event. Listeners do the side effects, such as sending a notification,
clearing a cache, calling a third party or updating another module.

```php
$article->publish();

event(new ArticlePublishedEvent($article));
```

- Keep work in the Action when the operation is incomplete or wrong without it.
- Name an event after what happened, such as `ArticlePublishedEvent`, and keep it
  `readonly`.
- Name a listener after what it does, such as `SendWebmentionsListener`. One listener does
  one side effect.
- A listener is thin. It calls an Action or dispatches a job.
- The listener lives in the module that reacts, which may differ from the module that owns
  the event.
- Queue a listener when its work is slow or can fail on its own.
- When the Action runs in a transaction, dispatch after the commit, such as with
  `ShouldDispatchAfterCommit`.
- Test that the Action dispatches the event, and test each listener on its own.

## Conventions

- Call `env()` only in config files.
- Name every route, on the route itself and not at group level.
- Name API routes `api.v1.{resource}.{action}`, and version their paths under `/api/v1`.
- Inside console commands, use Laravel Prompts and fail with `$this->fail()`.
- Scaffold with `artisan make:*` and `--no-interaction`.
- Queue third-party calls and cache their results when the user does not need to wait for
  them.
- Use Laravel Boost tools, when available, to read the schema and search version-specific
  documentation.
