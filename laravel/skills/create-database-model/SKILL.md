---
name: create-database-model
description: Use when creating or changing a migration, Eloquent model, factory or seeder in Laravel.
metadata:
  author: sunchayn
---

# Database Models

## Scaffold

Run `php artisan make:model "Modules/{Domain}/Models/{Name}" -mfs --no-interaction`. Check
the existing schema before designing a table.

## Migration

- Use correct column types, defaults and indexes.
- Respect the project's module isolation. Strict projects might store a bare identifier
  with no foreign key across modules.
- For an unreleased application, edit the existing migration and keep one migration per
  table.
- For a released application, add a new migration.

## Model

- Keep it thin. Scopes, casts and accessors are fine. Multi-step logic belongs in Actions.
- Define casts in the `casts()` method.
- Link a nested factory with `newFactory()` and document it.

```php
/**
 * @method static ArticleFactory factory($count = null, $state = [])
 */
class Article extends Model
{
    /** @use HasFactory<ArticleFactory> */
    use HasFactory;

    protected static function newFactory(): ArticleFactory
    {
        return ArticleFactory::new();
    }
}
```

## Factory and seeder

- Mirror the module path under `database/factories/` and `database/seeders/`.
- Set the `$model` property.
- Add states with meaningful names, such as `published()`, so tests do not override raw
  attributes.
