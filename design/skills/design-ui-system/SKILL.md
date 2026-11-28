---
name: design-ui-system
description: Use when creating or changing UI components, design tokens, themes, spacing, radius, icons or any visual style.
metadata:
  author: sunchayn
---

# Design System

## Dedicated skills come first

The "Tokens" and "Components" below are rules to respect in every project, even when
another skill disagrees. The rest of this skill is a generic baseline. It does not replace
a design skill made for the project, or a dedicated skill for one area.

1. Look through the available skills for the areas listed in
   @reference(design::dedicated-design-skills.md).
2. Apply the ones you find. Outside "Tokens" and "Components", they win where they
   disagree with this skill, and the project's own skill wins over all of them.
3. When an area the task needs has no skill, tell the user, suggest one from the
   reference, and recommend writing a design skill for the project. Continue with these
   rules unless the user wants to add one first.

## Tokens

- Every visual value is a semantic token with one source of truth, including color,
  spacing, radius, size, shadow, layer and duration.
- Name tokens by role, such as `surface` or `card`, not by palette or number.
- Never use raw palette classes, hex values or arbitrary values in components.
- A theme changes token values only. Components never branch on a theme name.
- Every color token has a value in each theme.
- Add a script that fails CI on raw values.
- To add a token, define it for every theme, then use it.

## Components

- Base components wrap the primitives and know nothing about the domain.
- Check what exists before creating a component.
- Control sizes and colors belong to the theme, not to the call site.
- Show every variant and state in a component gallery when the project has one.

## Consistency checks

- One radius scale for buttons, inputs, panes and tabs.
- Controls in one row share a height.
- Padding is balanced between the vertical and horizontal sides.
- Dialogs, menus and popovers share their padding.
- Grouped buttons sit close together.
- Icons match the visual weight of the text, about the height of a capital letter.
- Hover, active and focus states are visible, and focus rings are not clipped.
- No layout shift when content or state changes.

## Verify

Compare the result side by side with the existing UI in every theme.
