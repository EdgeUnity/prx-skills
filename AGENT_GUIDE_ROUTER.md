# Agent Guide Router

Purpose: help Claude, Codex, and similar agents load only the relevant guidance.

## Mandatory Baseline

For every coding, refactoring, review, or agent-behavior task, first read
[`MASTER_PROMPT.md`](MASTER_PROMPT.md). This is baseline guidance, not an optional reference.

## Route By Task

- For simple coding or agent behavior guidance, read [`README.md`](README.md), then
  [`recommendations.md`](recommendations.md).
- Before changing an existing area, read [`pattern-miner/SKILL.md`](pattern-miner/SKILL.md).
- For a focused simplification, read [`simplicity-first/SKILL.md`](simplicity-first/SKILL.md).
- For a safe module-level refactor, read
  [`safe-module-refactor/SKILL.md`](safe-module-refactor/SKILL.md).
- Before finishing an implementation or refactor, read
  [`review-gate/SKILL.md`](review-gate/SKILL.md).
- For audit-only refactoring assessment, read
  [`refactor-audit/SKILL.md`](refactor-audit/SKILL.md).

## Rule

Do not browse the whole directory. Follow the route for the current task, then stop once you have the
guidance needed to proceed.
