---
name: finalize-task
description: Use before reporting any code change as complete. Picks the quality checks that match the changed files and defines what to report.
metadata:
  author: sunchayn
---

# Finalizing a Task

Skip this skill for questions and documentation-only changes.

## 1. Find what changed

Run `git status` and `git diff --name-only`, including untracked files. Run only the
checks that match those files. Prefer the project's named scripts over calling binaries.

## 2. Run the checks

While iterating, run only the targeted tests. Run each full suite once at the end.

The usual order for PHP is below.

1. Rector, when the project has it.
2. Style fixer. Never format by hand.
3. Static analysis, such as PHPStan or Larastan.
4. Tests, in parallel when supported.

The usual order for JavaScript and TypeScript is lint, type check, project guards such as
a theme check, then tests.

Also check these.

- A changed API shape needs the generated contract and types refreshed.
- A changed `.ai/` source needs `npx agenteq sync`.
- A user-facing change needs its documentation updated. Apply `write-docs`.
- A UI change needs a look at the running screen. Apply the design skills.

## 3. Handle failures

- Fix every failure properly. Do not skip, delete or weaken a check.
- A flaky test is a bug. Find the cause. Do not just rerun it.
- When a command takes unusually long, check its progress. Do not wait on a finished or
  hung process.
- Stop the background processes you started once they are not needed.

## 4. Report

- What changed, in a few lines.
- Which checks ran and their results.
- What was not checked and why.
