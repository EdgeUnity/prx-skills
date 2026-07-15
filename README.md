# Simple Agent Coding Guidance

This material is a portable set of instructions, prompts, and workflows for getting AI coding agents to write simpler, smaller, more readable code.

It is designed for use with coding agents such as Claude, Codex, Cursor, Windsurf, Aider, Devin, Gemini, or any other tool that can read project instructions or follow reusable prompts.

The goal is not to make agents follow a heavy process. The goal is to give them a clear bias:

> Prefer the smallest behavior-preserving change that makes the code easier to understand.

## Start here

Agents should first read [`AGENT_GUIDE_ROUTER.md`](AGENT_GUIDE_ROUTER.md), which makes
[`MASTER_PROMPT.md`](MASTER_PROMPT.md) mandatory and routes them to the focused skill for the task.

---

## Why this exists

AI coding agents often over-engineer.

They may introduce abstractions too early, create unnecessary helper layers, add configuration that is not needed, split code before there is a real reason, or rewrite working code in ways that make a pull request harder to review.

This material helps steer agents toward:

- simpler implementations
- smaller diffs
- behavior-preserving refactors
- clearer module boundaries
- less speculative abstraction
- better use of existing project patterns
- safer cleanup work
- more reviewable changes

It is especially useful when you want agents to:

- implement features without overbuilding
- refactor existing code safely
- reduce code size
- remove dead code
- improve naming
- split large files
- consolidate duplicated logic
- make a codebase easier for humans and agents to navigate

---

## Core principles

The instructions in this collection are based on a few simple ideas.

### 1. Simpler is usually better

Agents should prefer direct, readable code over clever or highly generic code.

They should not introduce abstractions, frameworks, registries, plugins, factories, service layers, or new dependencies unless the current task clearly requires them.

### 2. Preserve behavior

Refactoring should make code easier to understand without changing what the software does.

Behavior changes should be explicit, intentional, and tested.

### 3. Follow the existing codebase

Before inventing a new pattern, the agent should inspect nearby files and follow the dominant local convention.

Consistency with the current project is usually more valuable than applying an abstract ideal from outside the project.

### 4. Make small, reviewable changes

Large “cleanups” are risky.

The preferred approach is a sequence of small improvements, each with a clear purpose:

- delete dead code
- reduce duplication
- improve naming
- simplify branching
- split a mixed-responsibility file
- inline unnecessary abstraction
- move code closer to where it is used

### 5. Use tools, not vibes

Agents should run relevant checks when available:

- tests
- typecheckers
- linters
- formatters
- dead-code detection
- duplication checks
- complexity checks

The agent should not simply claim the code is better. It should preserve behavior and verify the change where practical.

---

## What is included

This material is organized into reusable instruction layers and workflows.

### Global coding defaults

These are always-on preferences for how an agent should write code.

They tell the agent to prefer simple, direct, readable implementations and to avoid speculative abstractions.

Use this material in places like:

- global agent instructions
- user-level coding preferences
- default assistant instructions
- personal agent config files

Example filenames may include:

```text
AGENTS.md
CLAUDE.md
GEMINI.md
.cursorrules
global-instructions.md
coding-defaults.md
