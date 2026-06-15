---
name: review-gate
description: Review an agent-generated diff before finishing and remove overengineering. Use after coding or refactoring changes to check correctness, behavior preservation, simplicity, readability, organization, diff size, tests, and consistency with local patterns.
---

# Code Review Gate

## Goal

Review the diff before finishing. If the code is overengineered, simplify it before responding.

## Check

1. Correctness: does it satisfy the task?
2. Behavior: did it accidentally change unrelated behavior?
3. Simplicity: can any abstraction, dependency, indirection, option, or generic layer be removed?
4. Readability: would a new developer understand this quickly?
5. Organization: are responsibilities in the right files/modules?
6. Size: can the diff be smaller?
7. Tests: are relevant checks present and passing?
8. Consistency: does this follow existing local patterns?

## Rule

Do not merely describe overengineering. Remove it.
