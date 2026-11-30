---
name: structure-laravel-modules
description: Use when adding a domain module or deciding where a Laravel class belongs. Covers module folders, applications, infrastructure, isolation and services.
metadata:
  author: sunchayn
---

# Laravel Module Structure

The project's own guidelines decide how strict the architecture is. Use what makes sense
for the codebase.

## Layers

| Layer | Path | Holds |
| --- | --- | --- |
| Logic/Domain | `app/Modules/{Domain}/` | `Actions`, `Queries`, `Models`, `DataTransferObjects`, `ValueObjects`, `Collections`, `Enums`, `Events`, `Listeners`, `Exceptions`, `Services`, `Contracts` |
| HTTP | `app/Http/{Application}/{Domain}/` | `Controllers`, `Requests`, `Resources` |
| MCP | `app/Mcp/` | `Servers`, `Middleware`, `{Domain}/Tools`, `{Domain}/Resources`, `{Domain}/Prompts` |
| Infrastructure | `app/Infrastructure/{Area}/` | Services and technical code that the whole application uses |

A package uses `src/` in place of `app/`.

- An application is one way into the logic, such as `Console`, `Http/Api`, `Http/Web` or
  `Mcp`.
- MCP works over HTTP and stdio, so `app/Mcp` sits beside `app/Http`, not inside it.
- Business logic lives in modules. Applications and commands are thin and use the same
  Actions and Queries.
- Applications do not import from each other. Each one manages its own validation.
- Modules never import from an application.
- Create a folder only when its first class exists.

## Infrastructure

The `app/Infrastructure` folder holds the services and technical code that support the
application and belong to no business domain, such as filesystem access or logging. Group
it by area, not by class type.

| Folder | Holds |
| --- | --- |
| `Filesystem/` | The `FilesystemService` and what it needs |
| `Logging/` | Log formatters, loggers, log fields and their contracts |
| `Http/Middleware/` | Middleware that serves every application, such as logging context |
| `Cache/` | Shared cache definitions, such as a cache tag enum |
| `Metrics/` | Telemetry, with its listeners and DTOs |
| `{Library}/` | Extensions and renderers for a third party library, such as `CommonMark` |

- Create an area folder only when its first class exists.
- Inside an area, use the usual folder names, such as `Services`, `Contracts`, `Listeners`
  and `DataTransferObjects`.
- Business logic stays in modules. Infrastructure holds no business operation.
- Middleware used by one application stays inside that application.
- Mirror the path in tests, under `tests/App/Infrastructure/`.

## Isolation

- Follow the project's rule for how modules talk to each other. Use events for side
  effects, as `write-laravel-code` describes. Contracts are an option, not a default
  requirement.
- In a project with strict isolation, another module is reached only through its contracts
  or events, with no cross-module joins or foreign keys.
- Add a contract only when a second consumer needs the boundary.
- Keep only truly universal concepts in a shared module.

## Services

- A Service wraps a set of operations around one third party or technical need, such as
  `FilesystemService` or `GoogleDriveService`.
- A class is a Service only when it fits this definition. Otherwise use the folder for
  what it is, such as `ValueObjects`, `Collections` or `Actions`.
- A `Services/{Area}/` folder holds everything the Service owns, such as its own
  `Actions`, `Strategies`, processors, `DataTransferObjects` and `Contracts`. These need
  not fit the Service definition themselves.
- A Service that the whole application uses lives in `app/Infrastructure`. A Service that
  belongs to one domain lives in its module.
- A Service may use actions that are scoped to the Service. It does not run domain
  Actions.
- A business operation is an Action, not a Service method.
- Do not add repository classes.
