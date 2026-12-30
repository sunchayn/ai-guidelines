---
name: create-action
description: Use when adding or changing a write operation in Laravel. Covers Actions, their inputs, DTOs and their factories, return values and exceptions.
metadata:
  author: sunchayn
---

# Actions and DTOs

## Action

- One business operation is one Action, named `VerbNounAction`, with one public
  `execute()`.
- Mark it `/** @final */`.
- The `execute()` method reads like an outline of private steps. Apply `write-php-code`.
- Inject dependencies through the constructor.
- Dispatch an event for side effects, as `write-laravel-code` describes.
- It does not read the request or global state.
- An Action does not look up its own inputs. The caller or a DTO factory resolves them.
- Prefer a few cohesive Actions over many tiny ones.
- Do not write an Action that only forwards to another one.
- Keep Actions stateless where possible.

## Input

- Pass plain typed parameters when the input is a few values, up to about four.
- Use a DTO when the input has many fields, is reused, or needs to be built from different
  contexts.
- Do not wrap one value, or two or three plain values, in a DTO.

```php
$this->renameFolderAction->execute(
    folder: $folder,
    newName: $newName,
);
```

## DTO

A DTO is most useful when different contexts build it. An application request can expose a
method that returns it, such as `toProductData()`.

```php
$productData = $request->toProductData();

$this->createProductAction->execute(data: $productData);
```

- A module never imports from an application, so a DTO factory never receives a request
  class.

- Place it in `DataTransferObjects/` and name every DTO `{Name}Data`, inputs and results alike.
- Keep it immutable, with promoted `public readonly` properties.
- Use `final readonly class` only when no mocked method returns it, because Mockery cannot
  extend it.
- Factories resolve models and cast values, so `execute()` receives ready data.
- When code only builds an argument for another call, add a factory on the DTO instead of
  a wrapper Action.
- An Action DTO exposes only static factories, getters and casts (such as toArray).

## Output

- Return what makes sense, such as a model, a DTO, a value object or a primitive.
- Use a contract when the project's module rules require it.
- Name a result DTO after the action result, such as `WorkspaceScanResultData`. Avoid vague
  names such as `InfoData` or `SnapshotData`.
- Do not add a DTO that only mirrors another object for a response. The API resource reads
  the object.

## Failures

- Throw a domain exception with a named constructor for expected failures.
- The calling application turns it into a response.

## Tests

Test the Action's own result with a functional test. Apply `write-laravel-tests`.
