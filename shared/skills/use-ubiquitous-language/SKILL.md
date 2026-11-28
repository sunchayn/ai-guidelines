---
name: use-ubiquitous-language
description: Use when planning, building or reviewing a feature or refactor, when naming a class, method, variable, file, endpoint, config key or UI label, and before finishing a branch that adds names.
metadata:
  author: sunchayn
---

# Ubiquitous Language

One word means one thing, and one thing has one word. This holds in class names, methods,
variables, files, tests, doc blocks, API keys, config keys, UI text and documentation.

A feature should read as if it was always part of the project. New terms cost every later
reader, so add as few as possible.

## 1. Learn the vocabulary before writing

1. Read the project's glossary when it has one.
2. Read the code, UI text and documentation around the feature. Note the words already
   used for each concept.
3. Note the terms of the framework, protocol and tools involved.

## 2. Choose names

- Reuse the existing name. Do not invent a second one for the same concept.
- Use the real technical term, not a simplified paraphrase. Write "the tag that HEAD
  points at", not "the tag the branch is sitting on".
- Keep the words that an external specification or framework defines.
- A word that already has a meaning in the project cannot take a second one.
- Name the intent, not the mechanism. A reader should understand the name without an
  explanation.
- If you have to explain what a name means, rename it.
- Avoid vague words such as `process`, `handle`, `data`, `info`, `helper` and `manager`
  when a precise word exists.
- Name a value for the type it holds, not for the story of the code that calls it.
- A boolean or a result says what it answers, such as `returnsInteger` instead of
  `integer`.

## 3. Use one verb for one kind of action

Follow the project's verbs. Without any, use these.

| Verb | Meaning |
| --- | --- |
| `find` | Looks something up or picks it from a set. Returns null when nothing matches |
| `findOrFail` | The same lookup, but throws when nothing matches |
| `resolve` | Works out a value from the input and the current state |
| `scan` | Reads a whole source, such as a directory |
| `save` | Creates or updates a stored thing |
| `create`, `delete`, `rename`, `move`, `reorder` | Change a structure |
| `read`, `write` | Raw file content only |

- A controller follows its endpoint verb.
- Keep the verb that the framework or language already uses for an operation.
- Name a file path `filepath`, a directory path `dirpath`, and a relative path after what
  it is relative to.

## 4. Adding a new term

A new term is justified only when no existing word describes the concept.

1. List the new terms in the plan, with the meaning of each and why no existing word fits.
2. Ask before adding a term that users or other systems will see, such as an endpoint, a
   config key, a command or a UI label.
3. When you coin a word while explaining something, say that it is your wording and offer
   alternatives.
4. Add the agreed term to the project's glossary in the same change.

## 5. Review the vocabulary of a branch

Do this before finishing a feature, before a large refactor, and when asked.

Look for these problems in the diff, in this order.

1. A word that clashes with an existing meaning. These come first because they mislead.
2. A word that the branch invented for a concept that already has a name, or that needs no
   new name.
3. Several words for one thing, or several verbs for one kind of action.
4. One word that covers several things, such as `path` for both a folder and a file.

Report the findings as a plan before renaming.

| Word | Where it clashes | Proposed word | Visible outside the code |
| --- | --- | --- | --- |
| The word `folder` as a filter | The word `folder` already means a saved folder | `prefix` | Yes |

Also say which words you checked and kept, and what you did not read.

## 6. Rename

- Agree on the words first. Rename vocabulary before changing the structure.
- Rename one word everywhere in one pass, including tests, documentation, UI text, and the
  backend and frontend.
- Use one commit per word when there are several, and run the tests after each.
- Search for the old word afterwards. A half renamed word is worse than the old one.
- Unreleased names change in place with no compatibility layer.
