---
name: create-endpoint
description: Use when creating or changing a Laravel route, controller, Form Request or API resource.
metadata:
  author: sunchayn
---

# Laravel Endpoints

Apply `design-rest-api` first.

## Route

- Use an invokable controller.

## Form Request

- Always validate in a Form Request, never in the controller.
- Define authorization with the rules.
- Convert input inside the request, and expose it through a public method such as
  `getStock()`. This covers casts, enums and dates, defaults, conditions and changes such
  as `lower()`.
- A plain read stays in the controller, such as `$request->string('id')->toString()` or
  `$request->boolean('is_staple')`.

```php
public function getStock(): StockEnum
{
    return $this->enum('stock', StockEnum::class) ?? StockEnum::InStock;
}
```

## Controller

Keep it thin. It does the following.

1. Receives validated input.
2. Calls one Action for a write, or one Query for a read.
3. Turns domain exceptions into HTTP or validation responses.
4. Returns a resource.

```php
final readonly class UpdateFolderController
{
    public function __construct(
        private RenameFolderAction $renameFolderAction,
    ) {}

    public function __invoke(UpdateFolderRequest $request, Folder $folder): FolderResource
    {
        try {
            $renamedFolder = $this->renameFolderAction->execute(
                folder: $folder,
                name: $request->string('name')->toString(),
            );
        } catch (FolderNameIsTakenException $exception) {
            throw ValidationException::withMessages([
                'name' => $exception->getMessage(),
            ]);
        }

        return new FolderResource($renamedFolder);
    }
}
```

- Write one dependency per line with a trailing comma.
- Put the Action result in a named variable.
- Pass arguments by name, one per line.

## Resource

- Use an API resource to shape every response. No Action does response shaping.
- A resource wraps one domain object and nests resources for its children.
- List every field. Do not return `parent::toArray()`.
- No database queries inside a resource. Eager load before it.
- Set `$wrap` to null when the response has no `data` key.

## Finish

Update the API contract when the project generates one, and apply `write-laravel-tests`.
