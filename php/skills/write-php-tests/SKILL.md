---
name: write-php-tests
description: Use when writing, fixing or reviewing PHPUnit tests. Covers suites, placement, naming, block structure, mocking, data providers and assertions.
metadata:
  author: sunchayn
---

# Writing PHP Tests

Use PHPUnit unless the project uses another runner. Write the test first when practical.
In a Laravel project, also apply `write-laravel-tests`.

## Suites and placement

| Suite | Use for | File suffix |
| --- | --- | --- |
| Unit | One class with no framework, such as DTOs, value objects and enums | `UnitTest.php` |
| Functional | Anything that needs the container, config, database or disk | `FunctionalTest.php` |
| Integration | The application layer, such as endpoints, MCP tools and commands. One entry point per file | `IntegrationTest.php` |

- An enum with behaviour has its own unit test. Another test does not cover it.
- Mirror the source path under `tests/`. A framework skill may name integration tests
  differently.
- A unit test extends the PHPUnit `TestCase`. When a file named `UnitTest.php` extends the
  framework test case, check what it needs. Change the base class when it runs without the
  framework, and rename the file only when it does not.
- Add `#[CoversClass(...)]`.
- Name methods `test_it_does_the_thing(): void`. Describe behaviour.

## Block structure

- Use `// Arrange`, `// Anticipate`, `// Act` and `// Assert`. Use `// Anticipate` only
  for mock expectations.
- Use `// Act & Assert` only for a one-step check.
- Leave one blank line after each marker and between independent statements.
- Put nothing outside the blocks. Extra comments go on their own line below the marker.
- Keep every assertion in `// Assert`, including argument callbacks.
- Keep one blank line between methods.

## Order of methods

1. Happy path.
2. Validation, with its data provider right after the test that uses it.
3. Failures and domain exceptions.
4. The `test_it_integrates` test last, when the file has one.

## Helper methods

Group private helper methods under a section comment. Use these groups in this order and
only when needed. The groups are `Generators`, `Seeders`, `Mocks`, `Asserts` and
`Helpers`.

```php
/*
 * Generators.
 */
```

## What to test

- Test behaviour through the public API. Private methods are covered through it.
- Do not test the effects of a collaborator. Assert the call to it, and test its effects
  in its own test.
- Cover happy, failure and edge cases.
- Cover a fixed bug by strengthening an existing test, such as with an assertion or a data
  case. Create a dedicated test only for an edge case that needs its own scenario.
- Never delete or weaken a real test.

## Mocking

- Use a spy by default. A spy never has `andReturn` or `andThrow`.
- When a stub value or failure is needed, use a mock.
- Name variables `$xSpy` or `$xMock` after the class.
- Create them before resolving the subject.
- Put the stub in `// Anticipate`, with `andReturn` on its own line.
- Verify calls in `// Assert` with `shouldHaveReceived`.
- Check arguments with a typed `withArgs()` callback that asserts and returns `true`.
- Mockery cannot build a default return value for a `readonly class`. Remove the class
  modifier and mark each promoted property `readonly`. Do not reshape the test around it.

```php
// Assert

$publishArticleActionSpy
    ->shouldHaveReceived('execute')
    ->once()
    ->withArgs(function (Article $givenArticle) use ($article): bool {
        $this->assertTrue($article->is($givenArticle));

        return true;
    });
```

## Data providers

- Return a `Generator` with descriptive string keys.
- Use named values, one array item per line.
- A validation provider gives each case a `payload` and a `field`, and the test asserts
  the error on that field.

## Assertions and formatting

- Split an assertion with several arguments, using PHPUnit parameter names such as
  `expected` and `actual`.
- Mockery `with()` stays positional, one argument per line.
- Keep one blank line between multi-line calls.
- Compare a plucked list in one assertion instead of many contains checks.

## Hygiene

- No real network calls.
- No real files. Use a temporary or fake disk.
- No `sleep` or `usleep`. Control time instead.
- Run filtered tests while iterating, and the full suite once at the end.
