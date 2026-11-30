---
name: write-typescript-code
description: Use when writing, refactoring or reviewing TypeScript or JavaScript. Covers modular structure, actions, services, exports, parameters, style and errors.
metadata:
  author: sunchayn
---

# Writing TypeScript

Follow the project's own layout when it differs from the folder names here.

## Layers

| Layer | Path | Holds |
| --- | --- | --- |
| Application | The `src/{application}/` folder, such as `src/console` or `src/app` | Commands, routes, screens and their input validation |
| Logic/Domain | `src/modules/{domain}/` | `actions`, `entities`, `data-transfer-objects`, `services`, `types`, `enums`, `schemas`, `errors` |
| Infrastructure | `src/infrastructure/{area}/` | Services and technical code that the whole project uses |
| Support | `src/support/` | Small generic helpers with no domain knowledge |

- An application is one way into the logic, such as a console, an API or a mobile app.
- Business logic lives in modules. Applications are thin and use the same Actions.
- Applications do not import from each other. Each one manages its own validation.
- Dependencies flow one way, from applications to modules, then to infrastructure and
  support. A lower layer never imports an upper one.
- Create a folder only when its first file exists.

## Infrastructure

The `src/infrastructure` folder holds the services and technical code that support the
project and belong to no business domain, such as filesystem, HTTP or storage access.
Group it by area, not by file type. It holds no business operation.

## Isolation

- A module exposes a public surface through `index.ts`. Other modules import only from it.
- No cycles between modules.
- Path aliases mark the boundaries. Never use a relative import across a boundary.
- Enforce boundaries with lint rules when possible.
- Keep only truly universal concepts in a shared module.

## Actions and DTOs

- One business operation is one Action, an exported async function named
  `verbSomethingAction`.
- A DTO is immutable data with readonly fields. A shape with no behaviour is an
  `interface`.

## Services

- A Service wraps a set of operations around one third party or technical need.
- It is a const object of functions named as a noun, never a class. Split it past 150
  lines.
- A Service that the whole project uses lives in `src/infrastructure`. A Service that
  belongs to one domain lives in its module.
- A Service may use actions that are scoped to the Service. It does not run domain
  Actions.
- A business operation is an Action, not a Service function.

Apply `use-ubiquitous-language` for domain names.

## Parameters

An exported Action or Service function takes one `options` object. Destructure it on its
own line at the top of the body, never in the parameter list.

```ts
export default async function saveRequestAction(options: SaveRequestOptions): Promise<Request> {
    const { folder, request } = options;

    return workspace.save({ folder: folder, request: request });
}
```

## Exports

- Default export for Actions, Services, Entities, stores and hooks.
- Named export for types, DTOs, enums, constants, schemas and utilities.
- One artifact per file. Utility files and type files may group related exports.

## Style

- Enable `strict`, `noUncheckedIndexedAccess` and the strict type-checked lint presets.
- No `any`. Narrow `unknown` at the boundary. No non-null assertion to silence the
  checker.
- Do not use object shorthand. Write `key: key`.
- Prefer alphabetical object literal keys. This is not a requirement. Keep a deliberate
  order, such as `id` and `name` first, or state before computed values and actions.
- Use braces on every control statement. No short syntax.
- Keep a blank line around block statements and before a `return` that follows other code.
- Never nest destructuring.
- Name booleans as predicates, such as `isOpen`, `hasItems`, `shouldRetry` or `canSave`.
- A derived boolean with no parameter on a class is a getter.
- Avoid dense chains of arrow functions and inline type annotations. Name a type and a
  function instead.
- Order a file as imports, main export, types, then internal helpers.

## Data and errors

- Do not mutate data you were given. Return a new value.
- Import API types from generated contracts. Never hand-write them or edit generated
  files.
- Throw errors with a code the user can search for. Handle them at one boundary. Never log
  and swallow.

Apply `write-comments` and `write-typescript-tests`.
