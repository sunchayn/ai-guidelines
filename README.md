# Sunchayn's AI

A reusable set of rules that teach coding agents how I prefer code to be written, tested,
designed and reviewed.

| You get | What it is |
| --- | --- |
| Guidelines | Rules that apply to every task |
| Skills | Detailed rules that an agent loads when a task needs them |
| Commands | Workflows that you start yourself |
| MCP servers | Connections to external tools and documentation |

This repository holds content only. [agenteq](https://github.com/sunchayn/agenteq) fetches
the parts you pick and writes them for the agents your project uses, such as Claude Code,
Cursor or Codex.

> [!NOTE]
> These are personal preferences. Use them as they are, pick only the parts you agree
> with, or fork the repository and change the rules.

## Requirements

- Node.js +20, to run `npx agenteq`.

## Quick start

Run these in the root of your project.

```bash
# Set up agenteq, if the project does not use it yet.
npx agenteq init

# Attach this repository and pick what you need.
npx agenteq remote-source add ai-guidelines https://github.com/sunchayn/ai-guidelines.git

# Write the files for your agents.
npx agenteq sync
```

## Namespaces

| Namespace | Pick it for |
| --- | --- |
| `shared` | Every project |
| `php` | Any PHP project |
| `laravel` | Laravel applications and packages |
| `laravel-package` | Laravel packages |
| `typescript` | Any TypeScript or JavaScript project |
| `vue` | Vue projects |
| `react-native` | React Native and Expo apps |
| `design` | Anything with a user interface |

Some namespaces build on others, so pick them together.

| When you pick | Also pick |
| --- | --- |
| `laravel` | `php` |
| `laravel-package` | `php`, `laravel` |
| `vue` | `typescript`, `design` |
| `react-native` | `typescript` |

## What is included

### Guidelines

[`shared/GUIDELINES.md`](shared/GUIDELINES.md) holds the rules that apply to every task,
such as how an agent communicates, when it may change files, and how it uses git.

### Skills

An agent loads a skill when a task matches its description.

| Namespace | Skill | Covers |
| --- | --- | --- |
| `shared` | `use-ubiquitous-language` | Naming, new terms and vocabulary reviews |
| `shared` | `write-comments` | What to comment and how to word and wrap it |
| `shared` | `commit-changes` | Commit messages, branches and history safety |
| `shared` | `push-stacked-prs` | Restacking branches and opening stacked pull requests |
| `shared` | `finalize-task` | Checks to run and what to report |
| `shared` | `orchestrate-subagents` | Delegating and reviewing work |
| `shared` | `write-plans` | Plans, product documents and audits |
| `shared` | `update-remote-capability` | Changing an inherited item in its source repository |
| `shared` | `write-docs` | READMEs, guides and change notes |
| `php` | `write-php-code` | Types, method shape, calls, branching and errors |
| `php` | `write-php-tests` | PHPUnit structure, mocking and data providers |
| `laravel` | `write-laravel-code` | Laravel conventions, events and which skill to apply |
| `laravel` | `structure-laravel-modules` | Module folders, applications, infrastructure, isolation and services |
| `laravel` | `create-action` | Actions, their inputs and DTOs |
| `laravel` | `create-query` | Read operations |
| `laravel` | `create-database-model` | Migrations, models and factories |
| `laravel` | `design-rest-api` | Resources, nesting, naming and errors |
| `laravel` | `create-endpoint` | Routes, requests, controllers and API resources |
| `laravel` | `create-mcp-tool` | MCP tools on top of existing business logic |
| `laravel` | `write-laravel-tests` | Functional and integration tests |
| `laravel-package` | `develop-laravel-package` | Package layout and service providers |
| `laravel-package` | `check-package-compatibility` | PHP and Laravel version support |
| `laravel-package` | `release-laravel-package` | Safe releases |
| `typescript` | `write-typescript-code` | Modular structure, actions, services, exports and style |
| `typescript` | `write-typescript-tests` | Unit and end to end tests |
| `vue` | `write-vue-code` | Components, state, Tailwind and tests |
| `react-native` | `write-react-native-code` | Modules, components, offline data and tests |
| `design` | `design-ux` | UX principles, states, copy and review |
| `design` | `design-ui-system` | Tokens, components and visual consistency |
| `design` | `build-landing-page` | Product landing pages |
| `design` | `capture-product-media` | Screenshots, demo recordings and walkthrough videos |

### Commands

| Command | What it does |
| --- | --- |
| `/reflect` | Turns the lessons of a session into proposed rules, applied only after approval |

### MCP servers

| Server | Namespace | Notes |
| --- | --- | --- |
| `context7` | `shared` | Current library documentation. Signs in with OAuth |
| `github` | `shared` | The GitHub Copilot MCP server. Needs a GitHub account that can use it |
| `laravel-boost` | `laravel` | Needs [Laravel Boost](https://github.com/laravel/boost) installed, with `artisan` in the project root |

## Keeping a project up to date

```bash
npx agenteq sync                                         # fetch and apply the latest content
npx agenteq remote-source update-choices ai-guidelines   # change the selection
npx agenteq remote-source pin ai-guidelines <tag>        # stay on a release tag
npx agenteq remote-source remove ai-guidelines           # detach this repository
```

See the [agenteq documentation](https://github.com/sunchayn/agenteq#readme) for every
option.

## Overriding a rule

A project's own `.ai/` folder wins over this repository.

Add a skill with the same name to replace one here, and put project specific rules in the
project's `.ai/GUIDELINES.md`.

## Repository layout

```
shared/
  GUIDELINES.md
  skills/<name>/SKILL.md
  commands/<name>.md
  mcp/<name>/config.json
<namespace>/
  skills/<name>/SKILL.md
  mcp/<name>/config.json
  references/<file>.md
```

A skill points at a longer reference file with `@reference(<namespace>::<file>.md)`, and
Agenteq pulls that file into the project.

## Changing the content

The rules for editing this repository are in [`.ai/GUIDELINES.md`](.ai/GUIDELINES.md).
To give your coding agent those rules, run `npx agenteq init` in this repository.

## License

[MIT](LICENSE)
