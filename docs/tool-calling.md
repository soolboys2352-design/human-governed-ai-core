# Tool Calling

Tool calling defines how an agent uses external tools and local commands.

## Rules

- Prefer read-only inspection before edits.
- Use only tools authorized for the active task.
- Do not operate on unrelated project data.
- Keep private project data outside the shared core.
- Resolve exact targets before destructive or external actions.
- Verify tool output before reporting completion.
- Stop for missing authority, credentials, identity, or material scope expansion.

## Tool-call evidence

For material tasks, record:

- tool purpose;
- targets inspected or changed;
- validation result;
- risks, failures, or skipped checks;
- external side effects.

