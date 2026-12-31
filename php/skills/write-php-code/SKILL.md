---
name: write-php-code
description: Use when writing, refactoring or reviewing PHP code. Covers types, naming, method shape, call formatting, branching, immutability and errors.
metadata:
  author: sunchayn
---

# Writing PHP Code

Read @reference(php::code-shape-examples.md) before reshaping a class or formatting dense
calls.

## Language rules

- Add `declare(strict_types=1);` to every file, unless the project does not use it.
- Type every parameter, return value and property.
- Use constructor property promotion. Do not keep an empty constructor.
- Use braces on every control structure. Never use the short or alternative syntax for
  control blocks.
- Keep a blank line around control blocks.
- Use TitleCase enum keys.
- Suffix every enum with `Enum`, such as `OrderStatusEnum`.
- Suffix every DTO with `Data`, such as `CreateProductData`.
- Describe array shapes in PHPDoc.
- Break a shape annotation in a doc block over several lines when it is too long for one.
  Put each key on its own line, indent nested shapes, and end each line with a comma.
  PHPStan reads the multi-line form the same as the single line one.
- Use `@final` in the class doc block, not the `final` keyword, on classes that tests spy
  or mock.
- Import global classes, such as `use Exception;`.
- Add `@throws` for thrown exceptions.
- Use double-quoted interpolation instead of concatenation.
- Pass static analysis at the project's level with real types. Do not widen a type to
  `mixed` to silence it.

## Method shape

- A public method reads like an outline. It calls private steps in order, each named for
  what it does.
- Start a step name with a verb. Apply `use-ubiquitous-language` for names and verbs.
- Order private methods in the order they are called.
- Keep a private method pure when possible. It receives what it needs and returns a
  result.
- Name its parameters for its own job, not for the caller's story.
- Keep side effects in methods named for them.
- A command or a long pipeline may keep shared state in properties.
- Compute a value right before it is used.
- Put a signature with more than one parameter on several lines with a trailing comma.

Order methods this way.

1. Constructor.
2. Public methods, following the lifecycle of the thing they manage.
3. Private methods, in the order they are first called.
4. Shared helpers last.

## Calls

- Use named arguments when a call has more than one argument or the value is unclear.
- Fluent framework calls, such as `where()`, `when()` and `assertJsonPath()`, may stay
  positional. A complex framework call may still use named arguments.
- Split a call with more than one argument, one per line with a trailing comma. Short,
  familiar native functions and fluent framework calls may stay on one line, but only
  when every argument is a plain value.
  A variable, a literal, a constant, a property and a negation such as `! $isOpen` are
  plain values.
  Any other expression always splits the call, however familiar the function is.
  Such an expression is a comparison, an operator, a ternary or a call with arguments,
  as in `throw_if($report === null, ReportMissing::create())`.
- A chain of two or more method calls, and a call split over several lines, take one link
  per line. A property is a link too, as in `$this`, `->action` and `->execute(`.
  A chain inside an argument is the exception. Write it on one line when that line fits in
  80 characters, as in `collect($squats)->pluck('id')->all(),`. It stays split when it has
  a comment or a multiline argument, or sits in the body of a `function` closure.
- A single call on a variable or on `$this` stays on the same line as it, even when its
  arguments are split, as in `$item->only(` and `$this->assertSame(`.
- The call that starts a chain stays on one line when all its values are plain and it fits
  in 100 characters, as in `ItemResource::collection($slot->items)`.
- A chain that an operator works on, such as `!`, a cast, `??`, `&&` or a ternary, never
  breaks in the middle of the expression. Keep it on one line when it fits in 100
  characters. Otherwise split the expression at its operators. A chain that is still too
  long stays whole up to its last method name and splits its arguments.
- Do not hide a complex expression inside an argument. Name it in a variable first.
- A constructor or a call with arguments, passed as an argument, goes on its own line
  with a trailing comma, even when it is the only argument. Keep it inside the call when
  every value is clear.
- The one exception is a call that is the only argument and takes plain values, as in
  `->by($this->clientOf($request))`. It stays on the line when that line fits in 100
  characters. A chain and a constructor still split.
- Never put a chain link after the closing `)` of a split call that starts the chain. Name
  the long argument, or the result of that call, in a variable first.
- A DTO has its own variable when it has six or more arguments and at least one of them
  spans several lines. The number of arguments alone is not a reason to move it out.
- Do not add a variable that only repeats a simple call.
- A multi-line call has an empty line before and after it.

## Branching

- Guard clauses come first. No `else` after a `return` or a `throw`.
- Use `match (true)` for three or more branches.
- No nested ternaries, and no ternary inside an argument.
- One condition per check. A call made for its side effect stands on its own line.
- A condition is on one line when it fits in 100 characters. Otherwise `if (` and `) {` are
  on their own lines, with one operand per line. Never break it anywhere else. The same
  applies to `elseif`, `while` and `foreach`.
- Success exits come first and the final `throw` is the last statement.

## Values and errors

- A value that must be valid is a value object that validates in its constructor.
- Expected failures throw a domain exception with a named constructor, such as
  `WorkspaceException::becauseFolderIsInvalid()`.
- A DTO changes through methods that return a new instance, such as `withFolder`,
  `withoutFolder` and `withFolderRenamed`. This does not apply to Action DTOs, which only
  expose static factories, getters and casts.
- Rules for ordering, filtering and searching a list live in a custom collection.
- Name a variable after the domain type it holds.
- A name must say what the value is, not only which domain type it relates to.
  A name never suggests loaded data when the value is not loaded data.
  A query builder is a query, such as `$invoicesQuery` or `$baseQuery`.
  A subquery of ids, a closure, a callback, a path and a list of ids each get a name
  that says so, such as `$idsQuery`, `$onSaved`, `$receiptPath` and `$invoiceIds`.
  A name in the plural holds a list, and a name in the singular holds one item.
- Keep a name short when the surrounding code gives the context.
  In a method about invoices, `$baseQuery` is clear and needs no full type name.

## Standard library and framework

- Prefer framework helpers such as `File`, `Str`, `Arr` and `collect` when they are
  shorter or clearer.
- Keep native PHP when a helper would change the failure behaviour or add steps.
- A plain loop beats a pipeline that needs a comment.
- Use `static fn` when a callback does not use `$this`.
- Return a collection pipeline directly when it is the result, one step per line.

## Before finishing a file

1. The public method reads top to bottom.
2. No complex expression hides in an argument.
3. No nested block remains where a guard would work.
4. No comment only restates the code. Apply `write-comments`.
5. No class only forwards to another class.
