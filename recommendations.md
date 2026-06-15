# Agent Coding Guidance Recommendations

The goal is to make coding agents write code that is simple, direct, modular, small, readable, behavior-preserving, easy to review, and consistent with the existing codebase.

Core rule:

```text
Prefer the smallest behavior-preserving change that makes the code easier to understand.
```

## Use Three Layers Of Instruction

Do not put everything into one giant instruction file. Use this structure:

```text
global agent instructions      # personal coding taste
repo-level instructions        # project-specific commands and architecture
on-demand workflows/skills     # refactor, simplify, review, audit, etc.
```

Depending on the tool, these may be files like:

```text
AGENTS.md
CLAUDE.md
GEMINI.md
.cursorrules
.cursor/rules/*
.agent/skills/*
commands/*
prompts/*
```

The exact filename does not matter. The structure does.

## Global Coding Defaults

Use these as always-on agent instructions:

- Prefer the simplest implementation that satisfies the current requirement.
- Do not introduce abstractions, frameworks, factories, registries, plugins, configuration layers, or new dependencies unless the task clearly requires them.
- Prefer boring, explicit, readable code over clever or highly generic code.
- Optimize for future readers, not theoretical future use cases.
- Follow the existing codebase before inventing a new pattern.
- Make the smallest coherent change.
- Preserve existing behavior unless explicitly asked to change it.
- Keep changes localized.
- Delete dead code instead of routing around it.
- Reduce nesting and branching where it improves readability.
- Prefer functions/modules with one clear responsibility.
- Avoid speculative extensibility and future-proofing unless the future use case is already present in the code.

Avoid:

- Premature interfaces
- Generic frameworks for one use case
- Factories/builders/registries without multiple real implementations
- Deep inheritance
- Large utility modules full of unrelated helpers
- Configuration for values that are not actually configurable
- Rewriting working code just to match a preference

Before finishing:

- Run the narrowest relevant tests/checks.
- Summarize what changed.
- Explain what was simplified.
- State what behavior was preserved.
- Call out remaining complexity instead of hiding it.

## Repo-Level Instructions Template

Use this inside each repository and fill in project-specific details:

```md
# Repository guide

## Project shape

- Main application code lives in `<fill in>`.
- Tests live in `<fill in>`.
- Shared utilities must stay small and dependency-light.
- Do not create new global helpers unless at least two real call sites need them now.
- Prefer local, obvious code over distant abstractions.

## Commands

- Install: `<command>`
- Test: `<command>`
- Typecheck: `<command>`
- Lint: `<command>`
- Format: `<command>`

## Code organization

- Keep domain logic separate from framework, transport, UI, or infrastructure glue.
- Prefer direct imports over service locators, registries, or magic discovery.
- Keep modules cohesive.
- If a file mixes unrelated responsibilities, split by responsibility.
- Move code closer to where it is used unless it is truly shared.
- Preserve public APIs unless the task explicitly includes migration.

## Refactoring policy

- Refactor in small, reviewable changes.
- Never combine broad refactoring with unrelated feature work.
- Every refactor must reduce duplication, reduce complexity, improve naming, improve module boundaries, remove dead code, make behavior easier to test, or make code easier to read.
- Do not rewrite working code merely to make it look different.
```

## Safe Whole-Codebase Refactoring Campaign

Do not ask an agent to "refactor the whole codebase." Use a campaign instead:

1. Audit only with `refactor-audit`; do not edit files.
2. Pick one high-impact, low-risk target.
3. Use `pattern-miner` before editing the selected area.
4. Use `safe-module-refactor` for the focused cleanup.
5. Use `review-gate` on the resulting diff.
6. Repeat with one theme per PR.

Good PR themes:

```text
Delete dead code in module X.
Split file Y by responsibility.
Inline unnecessary abstraction Z.
Consolidate duplicated parsing logic.
Reduce nesting in function A.
Rename unclear symbols in package B.
Move helper functions closer to use sites.
Replace one-off generic framework with direct code.
```

Bad PR themes:

```text
Modernize the whole codebase.
Make the architecture cleaner.
Apply clean architecture everywhere.
Refactor all services.
Introduce a plugin system.
Make this extensible.
Improve all code quality.
```

Those broad prompts invite abstraction churn.

## Objective Guardrails

Where possible, make the agent run deterministic checks:

```text
tests
typecheck
lint
formatter
dead-code detection
dependency analysis
complexity checks
duplication checks
bundle-size checks
coverage checks
```

The agent should not judge quality only by vibes. It should use tools.

## Master Prompt

Use this portable prompt across Claude, Codex, Cursor, Windsurf, Aider, Devin, or another coding agent:

```text
You are working in an existing codebase.

Prioritize simple, direct, readable, behavior-preserving changes.

Before editing, inspect nearby code and follow existing local patterns.

Do not introduce abstractions, frameworks, registries, plugins, configuration layers, or new dependencies unless the current task clearly requires them.

Do not future-proof.

Do not make broad rewrites.

Make the smallest coherent change that improves the code.

When refactoring, preserve public behavior, keep the diff reviewable, and prefer deletion/simplification over new structure.

After editing, review your own diff and remove anything overengineered.

Report:
- what changed
- what was simplified
- what behavior was preserved
- what tests/checks were run
- any remaining cleanup candidates
```
