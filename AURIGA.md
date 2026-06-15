## Instruction Priority

Skills override default system prompt behavior, but **user instructions always take precedence**:

1. **User's explicit instructions** (CLAUDE.md, AGENTS.md, direct requests) — highest priority
2. **Skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest priority

If the user's instructions and a skill conflict, follow the user. The user is in control.

## User Instructions

Instructions say WHAT, not HOW. "Add X" or "Fix Y" doesn't mean skip workflows.

## Dispatching Subagents

When you dispatch a subagent to execute a specific task, give it the task context it needs. The skill-invocation discipline is already injected into every subagent, so you do not need to repeat it.
