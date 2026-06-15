---
name: safe-module-refactor
description: Refactor a focused module or code area while preserving behavior and keeping the diff reviewable. Use for cleanup work that should improve organization, readability, modularity, duplication, naming, or complexity without feature changes or public API breaks.
---

# Safe Module Refactor

## Goal

Improve organization, readability, modularity, and size without changing behavior.

## Process

1. Identify current behavior.
2. Identify public APIs.
3. Find relevant tests.
4. If tests are missing, add narrow characterization tests when safe.
5. Make one coherent refactor at a time.
6. Keep the diff reviewable.
7. Prefer deletion and simplification over new abstraction.
8. Run relevant tests after meaningful changes.
9. Stop if the refactor requires behavior changes.

## Allowed Refactors

- Extract function
- Inline unnecessary function
- Rename unclear symbols
- Split mixed-responsibility modules
- Move code closer to use sites
- Remove dead code
- Collapse needless layers
- Reduce nesting
- Consolidate duplicated logic
- Replace complex conditionals with clearer structure
- Replace one-off generic machinery with direct code

## Forbidden Unless Explicitly Requested

- Rewriting entire subsystems
- New frameworks
- New dependencies
- New architecture layers
- Public API breaks
- Formatting-only churn across unrelated files
- Mixing feature changes with refactoring

## Final Response

Include:

- Behavior preserved
- Tests/checks run
- Complexity removed
- Files changed
- Remaining cleanup candidates
