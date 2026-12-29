---
name: write-typescript-tests
description: Use when writing, fixing or reviewing JavaScript or TypeScript tests with Vitest, Jest or Playwright.
metadata:
  author: sunchayn
---

# TypeScript Tests

## Placement

- Mirror the source path under the test folder.
- Write one test file per behaviour. Files that only work together share one test.
- Every Action, Service, store and base component gets a test. Trivial one-liners are
  covered indirectly.
- Keep a dedicated test for each wrapper around an external resource.

## Shape

- Structure each test as arrange, act and assert, separated by blank lines.
- Test behaviour, not implementation details or class names. A layout component whose
  only output is its classes may assert them.
- Mock at the boundary, such as the HTTP client, with typed fixtures.
- Never call a real API.
- Use fake timers for anything based on time.

## End to end

- Cover only flows that cross pages or matter most.
- Reuse shared fixtures and page objects.
- A flaky test is a bug. Wait for a condition, never for a fixed time.
- Track the progress of a long run, so a finished or hung run is noticed.

## Regressions

- Cover a fixed bug by strengthening an existing test, such as with an assertion or a data
  case. Create a dedicated test only for an edge case that needs its own scenario.
