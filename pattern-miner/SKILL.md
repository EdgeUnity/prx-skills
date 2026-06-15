---
name: pattern-miner
description: Inspect an unfamiliar part of a codebase before editing so Codex follows the project's real conventions. Use before implementing or refactoring in an area where naming, module boundaries, error handling, tests, dependencies, or data flow are not already clear.
---

# Pattern Miner

## Goal

Follow the existing project's real conventions before changing code.

## Process

1. Inspect nearby files.
2. Find similar recent implementations.
3. Identify naming conventions.
4. Identify module boundaries.
5. Identify error-handling style.
6. Identify test style.
7. Identify dependency patterns.
8. Identify data-flow patterns.
9. Follow the dominant local pattern.

## Rules

- Prefer the existing local pattern even if another pattern is theoretically better.
- If local patterns conflict, choose the simplest pattern used in the most recent maintained code.
- Do not introduce a new pattern unless the task is explicitly to replace the old one.
- Report which pattern you are following before editing.
