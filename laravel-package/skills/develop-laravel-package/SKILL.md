---
name: develop-laravel-package
description: Use when adding a capability to a Laravel package, wiring its service provider, or deciding where package files go.
metadata:
  author: sunchayn
---

# Laravel Package Development

## Principles

- Use Laravel-native package APIs and the existing service provider before adding
  abstractions.
- Add only the files the capability needs now. No empty folders and nothing for later.
- Keep package names, namespaces, config keys, publish tags and documentation aligned.
- Do not add or change a dependency without approval.

## Layout

| Path | Holds |
| --- | --- |
| `src/Modules/{Domain}/` | Business logic |
| `src/Http/` | Controllers, requests and resources, only for things reachable over HTTP |
| `src/Console/` | Artisan commands |
| `routes/`, `config/`, `database/`, `resources/` | Package resources |
| `workbench/` | The Testbench application |
| `tests/` | Mirrors `src/` |

Inspect sibling classes before creating a file. The structure and class skills for Laravel
apply with `src/` in place of `app/`. Construct small classes directly or inject them. Do
not add a factory only to build them.

## Service provider

- Bind services and call `mergeConfigFrom` in `register()`, so the host can override
  config.
- Load routes, views and translations in `boot()`.
- Guard commands and publishing with `runningInConsole()`.
- Prefix publish tags with the package name, such as `{package}-config`.
- Do not read host application state during registration.
- Never call `env()` outside config files.

## Verification

- Test observable behaviour with Orchestra Testbench, such as merged config, loaded
  routes, publish tags and commands.
- Update the README or guides when behaviour that users see changes.
- Apply `check-package-compatibility` for changes that depend on a version.
- Do not commit built frontend assets when the release workflow builds them.
