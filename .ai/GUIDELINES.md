# ai-guidelines Repository Guidelines

This repository is an [Agenteq](https://github.com/sunchayn/agenteq) remote source. Other projects pull its guidelines, skills, commands and MCP servers.
It has no application code. Every change affects the agents of every project that uses it.

## Two kinds of content

| Location | Audience |
| --- | --- |
| `.ai/` | Agents working on this repository |
| The `shared/` folder and the other namespace folders | Agents working in the projects that use this repository |

A rule about maintaining this repository goes in `.ai/`. A rule about writing code in a project goes in a namespace.

## How projects use it

```bash
npx agenteq remote-source add ai-guidelines https://github.com/sunchayn/ai-guidelines.git
npx agenteq sync
```

A project selects single items or whole namespaces. Its local canonical AI files win over items with the same name here.
Renaming or removing an item breaks the selection of projects that picked it by name. Say so before doing it.

## Layout

| Path | Content |
| --- | --- |
| `shared/GUIDELINES.md` | Rules for every repository |
| `{namespace}/skills/{name}/SKILL.md` | One skill |
| `{namespace}/commands/{name}.md` | One slash command |
| `{namespace}/mcp/{name}/config.json` | One MCP server |
| `{namespace}/references/{file}.md` | Long material that a skill points at |

- A namespace is any root folder without a leading dot.
- Items in `shared/` are selected by their bare name, without a namespace prefix.
- Organize namespaces by stack. Add a new one only when a project would pick it on its own.

## Writing rules and skills

- Keep content generic. No project names, brands, local paths or personal data. A project's specifics belong in that project's `.ai/`.
- This repository is public. Never commit secrets or tokens. MCP configs use `${VARIABLE}` placeholders for them.
- Keep one rule in one place. Point at the skill that owns it instead of repeating it.
- Search the existing skills before adding a rule or a new skill.
- Put a rule in `shared/GUIDELINES.md` only when it applies to every task. Keep that file short.
- Write only rules that should always hold. Leave out preferences that were stated once for one case.
- When two rules conflict, ask which one wins. Do not merge them silently.
- Give each rule a concrete form that an agent can check. Add an example when the shape is hard to describe.

## Skill format

- The folder name matches the `name` field.
- Every skill sets `metadata.author` to `sunchayn`.
- Skill names are unique across all namespaces, because Agenteq installs them in one flat folder.
- The `description` says when to use the skill. Agents choose a skill from it.
- Move long examples to `references/` and point at them with `@reference({namespace}::{file}.md)`.
- Name another skill in backticks, such as `write-comments`, instead of linking to its path.

## Writing style

- Use plain, simple sentences. No figures of speech or hype words.
- Never use em dashes or emojis.
- Hard wrap skills at about 90 characters. Elsewhere, break lines only after punctuation, or follow the wrapping the file already uses.
- In code examples, comments follow the rules of `shared/skills/write-comments/SKILL.md`.

## After a change

1. Update the skill, command and MCP tables in `README.md` when items are added, renamed or removed.
2. Check that every skill name is unique and every JSON file parses.
3. Check that every `@reference` points at an existing file.
4. For structural changes, add a local copy of this repository as a remote source in an empty temporary project, run `npx agenteq sync`, and check the output.

## Git

- Use Conventional Commits, `type(scope): description`, with the namespace as the scope.
- Commit and push only when asked.
- Projects can pin to a release tag, so never move or delete a published tag.
