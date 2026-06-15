---
name: simplicity-first
description: Implement new code with simple, direct, readable, behavior-preserving changes. Use when Codex is adding a feature, fixing a bug, or making any implementation change where avoiding overengineering, speculative abstractions, new dependencies, and broad rewrites matters.
---

# Simplicity First

## Goal

Produce the simplest correct implementation for the current requirement.

Prefer the smallest behavior-preserving change that makes the code easier to understand.

## Process

1. Understand the current requirement.
2. Look for nearby existing patterns.
3. Reuse the local style before introducing anything new.
4. Implement directly.
5. Avoid abstraction unless there is a current concrete need.
6. Avoid new dependencies unless the benefit is immediate and significant.
7. Inspect the diff.
8. Remove anything that looks speculative.

## Avoid

- Generic frameworks for one use case
- Factories without multiple implementations
- Interfaces without multiple implementations
- Plugin systems
- Registries
- Deep inheritance
- Excessive configuration
- Helper modules that become junk drawers
- "This might be useful later" code

## Final Check

Before finishing, answer these questions and simplify the diff if any answer exposes unnecessary work:

- Is this the smallest clear solution?
- Could a less experienced developer understand it?
- Did I add anything not needed by the current task?
- Can any layer, helper, option, or abstraction be deleted?
