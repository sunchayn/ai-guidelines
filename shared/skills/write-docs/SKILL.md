---
name: write-docs
description: Use when writing or updating a README, user guide, contributor guide, wiki page, changelog note or config documentation.
metadata:
  author: sunchayn
---

# Writing Documentation

## Audience

- Decide who reads the page before writing it. A user guide and a contributor guide are
  different documents.
- A user guide says what the reader can do and how. It leaves out internal design.
- Write for a person. If it reads like an AI implementation report, rewrite it.

## Content

- Be concise and direct. Cut sentences that do not help the reader act or decide.
- For a change note, say what changed and what the reader needs to do, if anything.
- Use the same names as the UI and the code.
- Verify every claim against the code. Never invent features, numbers or supported
  versions.
- Do not mention features that have not shipped unless the page is published with them.

## Shape

- Use headings that make the hierarchy obvious.
- Use numbered steps for procedures.
- Use code blocks for commands.
- Break lines only after punctuation, or hard wrap Markdown at about 90 characters. Follow
  the style the file already uses.

## Keeping it current

- Update documentation in the same change when the change makes it stale.
- Update screenshots that no longer match the interface, and open each new image to check
  it.
- Do not edit documents that the project marks as owner-managed unless asked.
