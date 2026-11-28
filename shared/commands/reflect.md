## /reflect - Turn session lessons into rules

**Purpose**: Find reusable patterns and errors in this session, then propose updates to the guidelines or skills.

**Usage**: `/reflect`

**Process**:

1. Analyze the session for:
    - Corrections the user made more than once.
    - Edits the user made to your work.
    - Decisions that caused confusion.
    - Architecture, testing and style rules that were missed.

2. Pick a destination for each lesson:
    - Rules about behaviour and workflow go to the guidelines.
    - Code, test and design rules go to the matching skill.
    - Temporary or feature-specific notes go to `.ai/artifacts/reports/YYYY-MM-DD-session-learnings.md`.
    - A rule that applies to every project belongs in the shared remote source. Say so.

3. Show the proposed additions under the name of each destination file. Place them in existing sections, use code examples when they help, and keep only rules that must always hold.

4. Ask for approval. Apply the edits only after approval, then run `npx agenteq sync`.

**Rules**:

- Never edit generated files. Edit `.ai/` sources.
- Keep one rule in one place. Update the existing rule instead of adding a second one.
- Do not use emojis or em dashes.
