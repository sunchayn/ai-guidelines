---
name: update-remote-capability
description: Use when a guideline, skill, command, reference or MCP server inherited from an Agenteq remote source is wrong, stale or missing a rule, or when new content should be shared across repositories. Not for content that only the current repository needs.
compatibility: git, gh CLI and Agenteq (npx agenteq).
metadata:
  author: sunchayn
---

# Update a Remote Capability

Fix an inherited item in its source repository, so every project that uses it gets the
fix. This project is the consumer. The repository that owns the item is the source.

## When not to use

- Content that only this project needs goes in the local `.ai/`. A local item with the
  same name replaces the remote one completely.

## Inputs

- Required: the name of the item and the change.
- Optional: the consumer branch or pull request that needs it.

## 1. Find the owner

1. Read `.ai/agenteq/remote-sources.json`. Find the source whose `selection` includes the
   item, by name or through a `<namespace>::*` wildcard. Note its URL and any pin.
2. Check the local `.ai/` folder for an item with the same name. If it exists, the local
   one is in use. Edit it instead.
3. When several sources offer the same name, the source added first wins.
4. For new content, ask which source should own it.
5. Facts about this project stay in this project. Keep the shared item generic.

## 2. Find the clone

1. Read the clone path from `remoteClonePaths` in `.ai/agenteq/config.json`. The default
   is `~/.agenteq/sources/<source-name>`.
2. If there is no clone, run `npx agenteq sync` to create it.

Never edit, commit or switch branches inside that clone. The installed skills are symlinks
into it, and every sync pulls or checks out a tag there.

## 3. Create a worktree

1. Run `git -C <clone> fetch origin`.
2. Run `git -C <clone> worktree add <dir> -b <type>/<short-name> origin/<default-branch>`.
   Pick a `<dir>` outside both the clone and the consumer repository.
3. For a follow-up to an open pull request, add the worktree on its branch, or reuse the
   existing worktree. One change has one pull request.

## 4. Edit and check

Work inside the worktree.

1. Read the source's `.ai/GUIDELINES.md` and README, and follow their rules and checks.
2. Make the change. Keep the content free of project names, local paths and secrets.
3. Warn the user before renaming or removing an item, because it breaks the selection of
   other projects.
4. Update the source's index of items, such as README tables, when an item is added,
   renamed or removed.
5. Commit with `commit-changes`.

## 5. Confirm, then open the pull request

1. Show the user the diff and the commit message. Do not push without approval.
2. Run `git push -u origin <branch>`.
3. Run `gh pr create --repo <owner>/<source-repo> --assignee @me`. Link the consumer pull
   request when there is one.
4. Push follow-up changes to the same branch.

## 6. After the merge

1. Remove the worktree with `git -C <clone> worktree remove <dir>`.
2. For a pinned source, wait for the new release tag. If the source has no release
   automation, ask before creating a tag.
3. If the selection does not cover a new item, add it to the source's `selection` in
   `.ai/agenteq/remote-sources.json` before syncing. Remove the entry of a removed item,
   and update the entry of a renamed one.
4. Move the pin with `npx agenteq remote-source pin <source-name> <tag>`.
   `npx agenteq sync --update-pins` moves every pinned source, so use it only when that is
   intended.
5. Run `npx agenteq sync`.
6. Confirm that the installed copy shows the change.
7. Commit `.ai/agenteq/remote-sources.json` when asked.

Write each selection entry in the same form as the existing ones.

| Item | Entry |
| --- | --- |
| Item at the root or under `shared/` | `write-docs` |
| Item in a namespace | `laravel::create-query` |
| Whole namespace | `laravel::*` |
| Command | The file name, such as `reflect.md` |
| Reference | `php::code-shape-examples.md` |
| Guidelines | `"guidelines": true` |

## Rules

- Never edit synced copies, such as files under agent folders like `.claude/` or under
  `.ai/agenteq/remote-references/`.
- Never push or tag without approval.
