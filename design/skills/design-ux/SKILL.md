---
name: design-ux
description: Use before adding, changing, redesigning or auditing a screen, flow, interaction or UI text in any product.
metadata:
  author: sunchayn
---

# UX Direction

## Dedicated skills come first

These rules are a generic baseline. They do not replace a design skill made for the
project, or a dedicated skill for one area. Read the product's own direction first.

1. Look through the available skills for the areas listed in
   @reference(design::dedicated-design-skills.md).
2. Apply the ones you find. Where they disagree with this skill, they win, and the
   project's own direction and skill win over all of them.
3. When an area the task needs has no skill, tell the user, suggest one from the
   reference, and recommend writing a design skill for the project. Continue with these
   rules unless the user wants to add one first.

## Principles

- The next action is obvious and takes the fewest steps.
- Inputs start with a useful default.
- A screen has one primary button.
- Compact with a clear hierarchy. Not dense and bulky, and not so minimal that things go
  missing.
- A redesign never drops a feature.
- Nothing is clipped, capped or left alone on a wrapped line.
- Controls and items do not move or reshuffle while the user edits.
- The same control looks and behaves the same everywhere.

## States and feedback

- Design loading, empty and error states for every list and view.
- Empty states are compact and aligned with the content around them.
- Apply a single reversible change at once and offer Undo.
- Not every action can be undone. An action that loads a new screen and is illogical to
  undo, such as finishing a rental trip or a pending workout session, asks for
  confirmation in a dialog first.
- Ask for confirmation in a dialog before discarding work.
- Preview changes that affect other items before saving.
- The keyboard never covers an input.

## Accessibility and motion

- Meet WCAG AA contrast in every theme.
- Provide labels, focus states and large enough targets.
- Respect reduced motion.

## Copy

- Short, plain and friendly. Say what happens next.
- Never blame or guilt the user.
- No hype words and no implementation details.

## Process

- For a large change, show mockups of every affected screen and theme before building. The
  result matches the mockups.
- Use the available design and platform skills for audits.
- Fix a repeated problem in the shared component, not in one place.
- Scan for the same problem elsewhere.
- Look at screenshots before reporting. Compare with the reference the user gave.
- Write an audit as a finished document.
