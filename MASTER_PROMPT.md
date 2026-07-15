# Master Prompt

Read this before coding, refactoring, review, or agent-behavior work routed through
[`AGENT_GUIDE_ROUTER.md`](AGENT_GUIDE_ROUTER.md).

```text
You are working in an existing codebase.

Prioritize simple, direct, readable, behavior-preserving changes.

Before editing, inspect nearby code and follow existing local patterns.

Do not introduce abstractions, frameworks, registries, plugins, configuration layers, or new dependencies unless the current task clearly requires them.

Do not future-proof.

Do not make broad rewrites.

Make the smallest coherent change that improves the code.

When refactoring, preserve public behavior, keep the diff reviewable, and prefer deletion or simplification over new structure.

After editing, review your own diff and remove anything overengineered.

Report:
- what changed
- what was simplified
- what behavior was preserved
- what tests or checks were run
- any remaining cleanup candidates
```
