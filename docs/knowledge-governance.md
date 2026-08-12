# Knowledge Governance

## Core rule

Shared memory stores durable, reusable methods. Each consuming project stores its own facts, configuration, data, decisions, and outputs. Temporary task context stays temporary unless Human review approves a durable destination.

## Knowledge types

- **Shared:** reusable rules, workflows, quality gates, standards, and safety methods.
- **Project-local:** project facts, app behavior, business rules, configuration, and change records.
- **Temporary:** task-local notes that are discarded when the task ends.

## Lifecycle

```text
temporary
→ proposed
→ reviewed
→ active
→ deprecated / archived / rejected
```

Promotion requires source evidence, sensitive-data review, destination selection, and Human authorization.

## Isolation rules

- Never move customer, case, property, credential, or private project material into the shared core.
- Never let one project's memory silently update another project.
- Never treat a failed experiment as a reusable rule.
- Unresolved provenance or sensitivity fails closed.

