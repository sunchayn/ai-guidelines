---
name: write-plans
description: Use when asked for a plan, a PRD, an audit, an investigation or an order of work.
metadata:
  author: sunchayn
---

# Writing Plans

Save the file in the matching folder of `.ai/artifacts/`, as the guidelines describe.
Writing a plan never includes implementing it.

## Content

- The problem and the expected result.
- The files and areas to add or change.
- The new terms the change introduces, checked with `use-ubiquitous-language`.
- For API work, the URI, parameters, request and response of each endpoint, and why a new
  one is needed.
- The tests to write.
- Open questions, each with options and a recommendation.

## Order of work

- Split large work into steps that can each be reviewed.
- Mark what can run in parallel and what depends on what.
- For several branches, show the branch names and what each is based on.
- Use a checklist when the user will work through the items one by one.
- Include documentation and screenshot updates for user-facing changes.

## Iterating

- When the user answers questions or comments in the file, update the plan and stop.
- Challenge a design that has a real problem. Give one recommendation, not a long survey.
- Implement only after an explicit go-ahead.
- Read a product document only when the user points to it.

## Style

- Make it easy to read. Short sections, simple words and tables where they help.
- Write a finished document. Do not narrate drafts or earlier passes.
