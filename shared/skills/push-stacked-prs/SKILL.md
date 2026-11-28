---
name: push-stacked-prs
description: Use when asked to create, restack, sync or push a stack of branches, or to open stacked pull requests.
compatibility: git, gh CLI and the github/gh-stack extension.
metadata:
  author: sunchayn
---

# Stacked Pull Requests

A stack is an ordered list of branches. Each branch normally holds one commit and sits on
the previous branch. The first branch targets the default branch. Every other branch
targets the branch before it.

Manage stacks with `gh stack`. If `gh extension list` does not show it, ask before running
`gh extension install github/gh-stack`. Check `gh stack <command> --help` when unsure,
because the extension changes between versions.

## Set up

1. Stop if there are uncommitted changes. Ask what to do with them.
2. Check the current state with `gh stack view --json`.
3. To adopt existing branches, run `gh stack init <bottom> <middle> <top>`. Add
   `--base <branch>` when the trunk is not the default branch.
4. Run `gh stack checkout <pr-number-or-branch>` to check out a stack that exists on
   GitHub.
5. To add a branch on top, run `gh stack add <branch>`.

## Restack

1. Note the tip of every branch first, so the result can be compared.
2. After amending a lower branch, run `gh stack rebase --no-trunk`.
3. To also bring in the latest trunk, run `gh stack rebase`.
4. On a conflict, resolve it and run `gh stack rebase --continue`. Use `--abort` to
   restore all branches.
5. Check that each branch keeps only its own commits, and that no commit was lost. Commits
   that already landed through a squash merge must be gone.
6. If the result is wrong, tell the user, then rebase the branches one by one with
   `git rebase --onto`.

## Open the pull requests

1. Skip a branch that already has an open pull request, and report it.
2. Show a table with the branch, the target, the title and the description of each pull
   request. Wait for approval.
3. Flag any commit message that no longer matches its diff, and offer to reword it.
4. Push the stack with `gh stack push`.
5. Create the pull requests from the bottom up with `gh pr create`, using the previous
   branch as `--base`, and `--assignee @me`.
6. The title is the commit subject and the description is the commit body. Do not rewrite
   or extend them.
7. Link them on GitHub with `gh stack link <bottom-pr> <next-pr> <top-pr>`.
8. Verify the base, assignee, title and description of each one, then report the links.

The `gh stack submit --auto` command generates its own titles and creates drafts, so use
it only when asked.

## Keep a stack current

- The `gh stack sync` command fetches, rebases, force pushes and relinks in one step. Run
  it only when the user asked for all of that.
- After a push, check CI when asked. Fix a failure in the lowest branch that has it, then
  restack.

## Rules

- The `push`, `sync`, `submit` and `link` commands write to the remote, and `push` and
  `sync` can rewrite it. Get approval first.
- Run `merge` and `unstack` only when asked.
- Do not run interactive screens such as `modify`, or `view`, `checkout` and `init`
  without arguments. Ask the user to run them.
- Do not add attribution or generated footers.
