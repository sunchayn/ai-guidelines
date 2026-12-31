# PHP Code Shape Examples

## A public method reads like an outline

The public method lists every step of the operation, in order. A reader understands the
whole flow without opening a private method.

```php
/** @final */
class CreateFolderAction
{
    public function __construct(
        private readonly ReadManifestAction $readManifestAction,
        private readonly SaveManifestAction $saveManifestAction,
    ) {}

    /**
     * @throws WorkspaceException
     */
    public function execute(FolderPath $folder): Folder
    {
        $this->ensureFolderIsNotRoot(folder: $folder);

        $manifest = $this->readManifestAction->execute();

        $this->ensureNameIsFree(
            manifest: $manifest,
            folder: $folder,
        );

        $createdFolder = $this->buildFolder(
            manifest: $manifest,
            folder: $folder,
        );

        $this->createDirectory(folder: $folder);

        $this->saveFolder(
            manifest: $manifest,
            folder: $createdFolder,
        );

        return $createdFolder;
    }

    // The private steps follow, in the order they are called.
}
```

## Do not nest complex calls in arguments

Give the result of the inner call a name, then pass the variable.

```php
// Avoid
$manifest = ManifestFile::fromRaw($this->readFileAction->execute($path));

// Prefer
$manifestContent = $this->readFileAction->execute(path: $path);

$manifest = ManifestFile::fromRaw($manifestContent);
```

## Use multiple lines for dense code

Spread code over several lines when that makes its parts easier to see.

A short and familiar call stays on one line, such as a native function or a fluent
framework method, when every argument is a plain value. A negation such as `! $isOpen`
counts as a plain value.

```php
str_repeat('a', 301);
in_array($name, $names, true);
'users/'.str_repeat('a', 61);
```

A call is dense when an argument is a closure, an array literal, another call with
arguments or an expression, such as a comparison or a ternary. A dense call
takes one argument per line, even for a familiar function like `throw_if`. So does a
line longer than about 100 characters.

```php
// Avoid
throw_if($invoice->owner_id === null, InvoiceNotOwnedException::create());

// Prefer
throw_if(
    $invoice->owner_id === null,
    InvoiceNotOwnedException::create(),
);
```

An array literal passed to a call follows two instructions.

1. Keep it inside the call when every value is clear. Do not move it into a variable.
2. Write it with one item per line.

```php
$logger = $this->laravel->makeWith(
    abstract: Logger::class,
    parameters: [
        'stream' => fopen('php://stdin', 'r'),
        'level' => 'debug',
    ],
);
```

A constructor or a call with arguments follows the same two instructions when it is passed
as an argument. This also applies when it is the only argument, unless it is a call that
takes plain values and the line fits in 100 characters.

```php
$limit->by($this->clientOf($request));
```

```php
// Avoid
$validateArticleActionMock
    ->shouldReceive('execute')
    ->andReturn(new ValidationResult(
        title: 'Release notes',
        errors: [],
    ));

// Prefer
$validateArticleActionMock
    ->shouldReceive('execute')
    ->andReturn(
        new ValidationResult(
            title: 'Release notes',
            errors: [],
        ),
    );
```

A chain link never follows the closing `)` of a split call that starts the chain. Name the
long argument, or the result of that call, in a variable first.

```php
// Avoid
dispatch(
    new ForgetAnalyticsUserJob(
        userId: $userId,
    ),
)
    ->afterCommit();

// Prefer
$job = new ForgetAnalyticsUserJob(userId: $userId);

dispatch($job)->afterCommit();
```

A DTO with six or more arguments gets its own variable when at least one of them spans
several lines. Such an object is hard to read inside a call. A DTO whose arguments each fit
on one line stays inside the call, however many it has.

```php
// Avoid
$this->createItemAction->execute(
    data: new CreateItemData(
        userId: $userId,
        name: $name,
        section: $section,
        stock: $stock,
        storeId: $storeId,
        price: Money::fromCents(
            amount: $amountInCents,
            currency: $currency,
        ),
    ),
);

// Prefer
$data = new CreateItemData(
    userId: $userId,
    name: $name,
    section: $section,
    stock: $stock,
    storeId: $storeId,
    price: Money::fromCents(
        amount: $amountInCents,
        currency: $currency,
    ),
);

$this->createItemAction->execute($data);
```

A chain, or a call split over several lines, takes one link per line. A property is a link
too.

```php
$manifestContent = $this
    ->readFileAction
    ->execute(
        path: $this->location->manifestPath(),
    );
```

A short chain passed as an argument is written on one line, when that line fits in 80
characters.

```php
// Avoid
$this->assertSame(
    $ids,
    collect($squats)
        ->pluck('id')
        ->all(),
);

// Prefer
$this->assertSame(
    $ids,
    collect($squats)->pluck('id')->all(),
);
```

A single call on a variable stays with it, and so does the call that starts a chain when
its values are plain.

```php
// Avoid
$before = $item
    ->only(
        $request->getChangedFields(),
    );

$items = ItemResource::collection(
    $slot->items,
)
    ->resolve($request);

// Prefer
$before = $item->only(
    $request->getChangedFields(),
);

$items = ItemResource::collection($slot->items)
    ->resolve($request);
```

## Expressions with operators

A chain does not break in the middle of an expression. The expression is split at its
operators instead.

```php
// Avoid
return $this->has('subject') ? $this
    ->string('subject')
    ->toString() : null;

return ! $this
    ->matcher
    ->excludes($food);

// Prefer
return $this->has('subject')
    ? $this->string('subject')->toString()
    : null;

return ! $this->matcher->excludes($food);
```

## Layout of a condition

```php
// Avoid
if (! $role
    ->family()
    ->accepts($group)) {
    continue;
}

// Prefer
if (! $role->family()->accepts($group)) {
    continue;
}

if (
    $invoice->isOverdue()
    && $invoice->customer->acceptsReminders()
    && ! $invoice->hasPendingPayment()
) {
    $this->remind($invoice);
}
```

## One condition per check

```php
// Avoid
if (! is_dir($path) && ! @mkdir($path, 0755, true) && ! is_dir($path)) {
    throw WorkspaceException::becauseWriteFailed();
}

// Prefer
if (is_dir($path)) {
    return; // <- Already created.
}

@mkdir($path, 0755, true);

if (is_dir($path)) {
    return;
}

throw WorkspaceException::becauseWriteFailed();
```

## Immutable data changes through with methods

```php
// Avoid
$requests = $manifest->requests;
unset($requests[$id]);
$this->saveManifestAction->execute(
    manifest: new ManifestFile(folders: $manifest->folders, requests: $requests),
);

// Prefer
$this->saveManifestAction->execute(
    manifest: $manifest->withoutRequest($request),
);
```

- A with method receives the domain object, not its loose parts.
- It never changes the receiver. A unit test proves the original is untouched.
- A block that repeats in two places moves into a with method.

## Name parameters for the method's own job

A helper names its parameter for what it does with the value. The caller keeps the name
that explains where the value comes from.

Here the caller holds a pending manifest. `saveManifest()` saves any manifest, so its
definition calls the parameter `$manifest`, not `$pendingManifest`.

```php
public function execute(FolderPath $folder): void
{
    $pendingManifest = $this->buildManifestWithout(folder: $folder);

    $this->saveManifest(manifest: $pendingManifest);
}

private function saveManifest(ManifestFile $manifest): void
{
    $this->saveManifestAction->execute(manifest: $manifest);
}
```
