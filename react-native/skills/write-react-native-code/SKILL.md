---
name: write-react-native-code
description: Use when writing, reviewing or testing React Native or Expo code, including modules, screens, components, stores and offline behaviour.
metadata:
  author: sunchayn
---

# React Native Code

Apply `write-typescript-code` too.

## Layering

Dependencies flow from routes to modules, then to the design system, infrastructure and
support code. A route renders one screen from a module and does nothing else.

## Module folders

| Folder | Holds |
| --- | --- |
| `api/` | Typed endpoint functions with no React |
| `queries/` | TanStack Query hooks, one per file, with a key factory |
| `actions/` | Client workflows with more than one step |
| `stores/` | Zustand stores, persisted when they must survive a restart |
| `components/` | Domain components built from base components |
| `screens/` | Screens that compose components and handle every state |
| `index.ts` | The only file other modules import |

Create a folder only when it gets its first file.

## Components

- Base components know tokens and motion, not the domain or the API.
- Prefer named variants over several boolean flags. Use a named export and a `{Name}Props`
  interface.
- Make loading, empty, error, offline and disabled states explicit.
- Give every pressable a role, a label, a pressed state and a large enough hit area.
- Use design tokens only. Respect reduced motion.

## Data

- Business rules that another client would need belong in the API.
- Update the UI optimistically and roll back on failure.
- Offer Undo only for a change that can logically be undone. An action that cannot, such
  as one that ends something and loads a new screen, asks for confirmation in a dialog
  first. Finishing a rental trip or a pending workout session are examples.
- Persist data the user cannot afford to lose, and sync it through a retry queue.
- Send a client-generated ID on creates and reuse it on retries.

## Platforms and checks

- Build for Android and iOS equally.
- Check UI changes on an emulator or device and look at the result. Batch these checks,
  and say what was not checked.

## Tests

- Use React Native Testing Library and query by role and accessibility label, not by test
  ID.
- Mock the HTTP client.
- Test optimistic updates, rollback, retries and rehydration.
- Keep a few Maestro flows for the most important journeys.
