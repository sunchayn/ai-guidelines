---
name: write-comments
description: Use whenever writing, editing or reviewing a comment or doc block in any language. Covers what to comment, wording, doc blocks, line limits and wrapping.
metadata:
  author: sunchayn
---

# Writing Comments

## Two kinds of comment

Each kind has its own purpose. Use the one that matches what you need to say.

| Kind | Explains |
| --- | --- |
| Doc block | The overall behaviour of a class or method, with its inputs and output |
| Inline comment | The algorithm, the decisions, and why something is done a certain way |

## Content and style

- Skip any comment that only restates the next line.
- Comments are rare. If a comment is long, a method name is probably missing. Extract the
  method first.
- Comment decisions, workarounds, ordering constraints and dense expressions such as
  regular expressions.
- A line that makes the reader stop needs a comment about why it exists.
- Match the style of neighbouring comments, such as the pipe banners in config files.

## What never goes in a comment

- Tickets, issue links, user requests or session notes.
- Notes to yourself, tool tags and `todo` notes.
- Comparisons with earlier code. Words such as "instead", "now", "no longer", "used to"
  and "previously" are signs. State only the current fact.
- Remarks about what the code does differently from another project or tool or historical
  versions.
- A walkthrough of the algorithm in a class doc block.

## Wording

- Use plain sentences and concrete technical facts. No metaphors.
- Use the project's existing technical terms. Do not paraphrase them.
- Never use a semicolon or a colon to join parts of a sentence. URLs, type annotation tags
  and code references such as `FooBar::methodName()` keep their own punctuation.
- Name classes, methods, config keys and other technical constructs when that helps the
  reader.

## Doc blocks

- Explain the overall behaviour, what goes in and what comes out.
- Leave the algorithm and the reasons for a step to inline comments next to the code.
- A declaration doc block with text is always multi-line, even when the text is short. A
  doc block that holds only annotations, such as `/** @final */`, may stay on one line.
- A class doc block is one sentence about the job of the class.
- A doc block states the contract. It never mentions local variables or internal steps.
- Keep the prose to 4 lines or fewer.
- Break prose only after a period or a comma, and give the last line at least 4 words.
- Start a method summary with a base form verb, such as "Get", "Create" or "Resolve". Keep
  it to one line.
- Start a boolean method with "Determine if", and a boolean property with "Indicates if".
- Describe any other property with a noun phrase.
- Put a blank line between the summary and the tags, and give a tag a description only
  when its type cannot say it.
- Follow the project's formatter for the order and spacing of tags.
- Describe array and object shapes with types, not with prose.
- Document thrown exceptions where the language supports it.
- Skip a method summary that repeats what the class doc block already says.
- Explain a property or config value next to it, not in the class doc block.

## Inline comments

An inline comment is either one line or three lines. Never two, and never more than three.
Place it above the code it explains, with a blank line before it unless it opens a block.

### Voice

Write as "we". Cover these in order.

1. The situation, such as "If the invoice has no due date".
2. What we do about it, such as "we will take it from the payment terms".
3. Why, or what happens otherwise.

Leave out filler such as "just", "simply", "basically" and "go ahead and".

### One line

Use it for a short label of up to 74 characters. It may end with `...`.

```php
// Skip archived projects before counting seats...
```

### Three lines

The block tapers, so each line is slightly shorter than the one above.

| Line | Characters | Shorter than the line above by |
| --- | --- | --- |
| 1 | About 74, from 66 to 80 | |
| 2 | About 71 | 2 to 4 |
| 3 | About 69 | 1 to 3 |

Count the characters of the text only, without indentation and the comment marker.

```php
// If the invoice was already sent to the customer we will not recalculate its
// totals here. Changing them would break the copy they received, so we keep
// the stored amounts and record the difference on the next billing cycle.
```

### Fitting the shape

1. Write the whole thought first as one paragraph of about 215 characters, usually two
   sentences.
2. Wrap it to the target widths. A three line comment may break between any two words,
   even in the middle of a sentence. This overrides the general rule to break only after
   punctuation.
3. If a line misses its width, rewrite the sentence. Use an exact synonym, move a clause,
   switch between "we will" and "we'll", or cut a detail.
4. Count each line before saving.
5. Read it once for grammar. Never pad a comment or bend a sentence to reach a width.
6. If the thought is too short for three lines, make it one line.

Avoid shapes like this one.

```php
// If the invoice was already sent to the customer, we must not recalculate its totals because that would break
// the copy they received.
// So we stop.
```

### Placement

- Put a loop comment above the loop and state its goal.
- Put a comment about one pipeline step inside the chain, right above that step.
- A short trailing note (Starting with `<-`) after an early return is fine when it names
  the reason.

```php
if ($invoice->isSent()) {
    return; // <- The totals are final.
}
```
