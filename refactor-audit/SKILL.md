---
name: refactor-audit
description: Audit a repository, module, or code area for cleanup opportunities without editing files. Use when the user asks to clean up, simplify, modularize, review refactor opportunities, plan a refactor campaign, or find high-value behavior-preserving improvements before implementation.
---

# Refactor Audit

## Rule

Do not edit code during this workflow.

## Goal

Find the best cleanup opportunities before making changes.

## Inspect For

Produce findings that cover:

1. Highest-value simplification targets
2. Files, functions, or classes that are too large
3. Duplicate or near-duplicate logic
4. Dead or obsolete code candidates
5. Modules with mixed responsibilities
6. Confusing names
7. Unnecessary abstractions
8. Risky areas with weak tests
9. Suggested sequence of small PRs

## Ranking

Rank each item with:

- Impact: high / medium / low
- Risk: high / medium / low
- Suggested PR size: tiny / small / medium / large

## Prefer Recommendations That

- Reduce code size
- Reduce branching
- Clarify boundaries
- Delete code
- Improve naming
- Improve testability
- Preserve behavior

Do not recommend broad rewrites unless there is no safer path.
