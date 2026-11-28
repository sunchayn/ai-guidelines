---
name: orchestrate-subagents
description: Use when delegating non-trivial, multi-file or refactoring work to subagents, or when running parallel work across worktrees.
metadata:
  author: sunchayn
---

# Orchestrating Subagents

The main agent plans, delegates and reviews. Subagents implement.

## When to delegate

- Delegate work that spans several files, adds a capability or refactors behaviour.
- Do small, low-risk changes directly.
- Decide before writing code.

## Briefing

- Give each subagent a narrow task, the files involved and the definition of done.
- Name the skills it must apply for code, comments and tests.
- Keep context small. Pass only what the task needs.

## Parallel work

- Run independent tasks in parallel. Run dependent tasks in order.
- Give each parallel task its own worktree. Reuse worktrees when possible.
- Install or link dependencies in each worktree, and run `npx agenteq sync` there.
- Stack the branches of dependent tasks on top of each other.
- Queue new requests that arrive while work is running. Include everything not yet acted
  on.

## Review

1. Read the diff of every subagent.
2. Check it against the requirements and the matching code, comment and test skills.
3. Send back what does not meet them.
4. Apply `finalize-task` on the combined result.
5. Close subagents and processes that are no longer needed.
