---
name: create-mcp-tool
description: Use when adding or changing an MCP tool, resource or prompt in a Laravel application or package.
metadata:
  author: sunchayn
---

# MCP Tools

MCP is its own application in `app/Mcp`, next to the HTTP applications. It holds no
business logic.

| Path | Holds |
| --- | --- |
| `app/Mcp/Servers/` | Servers, which list their tools, resources and prompts |
| `app/Mcp/{Domain}/Tools/` | Tools. Resources and prompts get sibling folders |
| `app/Mcp/Middleware/` | Middleware for the HTTP transport, such as origin checks |
| `routes/ai.php` | Server registration, OAuth and middleware |

## Transports

A server can run over HTTP with `Mcp::web()`, over stdio with `Mcp::local()`, or both.

- A tool works the same on both. It validates and sanitizes its own input with
  `$request->validate()`, never with a Form Request.
- OAuth, rate limits and origin checks belong to the HTTP route.
- Over stdio there is usually no authenticated user. Decide what a local caller may do,
  and do not assume that `$request->user()` returns one.
- Test every transport the server is registered on.

## Adding a tool

1. Find the Action or Query. A read tool calls a Query and a write tool calls an Action.
   Build it first when it is missing.
2. Check the project's MCP library and its current documentation, and confirm it supports
   every Laravel version the project supports.
3. Give the tool a `snake_case` name and a description that says what it returns and when
   to use it.
4. Define the input schema and its validation in the MCP code. Do not import a Form
   Request or anything else from another application.
5. Validate, call the Action or Query, and return a structured response.
6. Mark read-only tools with the read-only annotation.
7. Apply the same authorization rules as other applications do for this operation. Never
   expose credentials in inputs or outputs.
8. Register the tool in its server.
9. Test success, validation errors and authorization. Connect a real client and try the
   tool once.

Add only what the tool users need. Do not add audit logs or limits that the use case does
not ask for.
