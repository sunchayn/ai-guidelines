---
name: write-vue-code
description: Use when writing, reviewing or testing Vue 3 components, composables, stores or Tailwind styles.
metadata:
  author: sunchayn
---

# Vue Code

Apply `write-typescript-code` too. Read the folder's README before adding a file.

## Placement

| Folder | Holds |
| --- | --- |
| `components/base` | Thin wrappers over the UI library. Only this folder imports the library |
| `components/common` | Reusable components with no domain knowledge |
| `components/domain/{Feature}` | Feature components grouped by feature |
| `components/layout` | Panels and navigation |
| `pages` | Route views that compose components |
| `composables`, `stores` | Reactive logic and Pinia state |

- Group files in namespaces. Do not drop a loose utility file in a component folder.
- Put API calls and business logic in composables or stores, never in pages or base
  components.

## Components

- Use `<script setup lang="ts">`.
- Order the script as imports, props and emits, state, computed values, functions,
  lifecycle hooks, then watchers.
- Derive with `computed` and keep state minimal.
- Split a component that has more than one job. Extract repeated rows and panels into
  subcomponents.
- Render the same thing with one component. Use props and slots to switch features on.
- Use the shared types. Adapt them with `Omit` or `Pick` instead of redefining them.
- Use optimistic updates for quick operations, and roll back on failure.
- Persist view state that the user expects to survive a reload.

## Styling

- Use semantic utilities and tokens. No raw palette classes, arbitrary values or classes
  built from parts.
- Sizes, colors and variants belong to the theme, not to the call site.
- Use `gap` between siblings instead of margins.
- Support every theme the project ships.
- Apply `design-ui-system`.

## Tests

- Use Vitest. Select elements by role or `data-testid`, never by class name.
- Add `data-testid` where tests need it.
- Cover cross-page flows with Playwright.
