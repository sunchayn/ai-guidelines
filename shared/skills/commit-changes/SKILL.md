---
name: commit-changes
description: Use when writing a commit message, splitting work into commits, amending, or naming a branch.
metadata:
  author: sunchayn
---

# Committing Changes

## Message

- Use Conventional Commits for the subject, `type(scope): description`.
- Write the body as one or two short paragraphs. The first says what was wrong or missing.
  The second says what the commit does about it.
- Use a bullet list only after a paragraph or an introductory sentence, and only for
  parallel items.
- Do not describe every file. The diff already does that.
- Write for a reviewer. Do not write an implementation report.
- Break lines only after a period or a comma.
- Never add attribution lines, co-author lines or session links.
- Follow the project's task ID prefix when it has one.

## Scope

- Make small commits that each make sense on their own.
- A change that belongs to an earlier branch goes into that branch (in the context of
  stacked PRs).
- Check that the message still matches the diff after every amend.
- Never commit secrets, `.env` files or build outputs.
- Do not edit files that a release tool owns, such as `CHANGELOG.md` while release-please
  is present.

## Branches

- Name a branch `{type}/{short-name}`, or follow the project's convention such as
  `issue/<number>`.
- Name a worktree after the issue or branch it holds.

## Safety

- Commit and push only when asked.
- Never force push unless asked. Use `--force-with-lease` when you do.
- Confirm the list of affected branches before rewriting history.
