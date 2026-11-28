---
name: design-rest-api
description: Use when designing or reviewing API routes, resource names, nesting, HTTP methods, errors or versioning, in any plan or implementation.
metadata:
  author: sunchayn
---

# REST API Design

## Resources

- Start from the domain thing, not from the screen.
- A path names a resource with a plural noun. The HTTP method carries the verb.
- Never put an action verb in a path. Model an action as creating a resource.

| Avoid | Prefer |
| --- | --- |
| `POST /subscriptions/{id}/cancel` | `POST /subscriptions/{id}/cancellations` |
| `POST /targets/recalculate` | `POST /targets/recalculations` |

- Undo such an action with `DELETE` on the created resource.
- Use `PUT` or `PATCH` to change the state of an existing resource.
- Use a singular path only for a singleton per user, such as `/profile`.

## Nesting

- A child resource stays under its parent for every method.
- Do not add a top-level resource for a small thing.
- Filters are query parameters, not extra resources.
- Before adding routes, list the top-level resources and their children on purpose. Check
  the existing routes first.

## Names

- Use names that people understand without explanation.
- Name a controller after its endpoint verb, so `GET /requests/{id}` is
  `ShowRequestController`.

## Behaviour

- Return errors in the RFC 9457 problem format, unless the project already uses another
  one.
- Consider rejecting unknown fields, contract tests, rate limits and stale write checks,
  and say which apply.
- For clients that retry, let them send the ID and return the existing row on a repeat
  create.
- Generate client types from the API contract. Never hand-write response types.

## When planning

For each endpoint give the method, URI, parameters, request body and response, and why it
is needed.
