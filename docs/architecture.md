# Architecture

The framework prioritizes low coupling, high cohesion, and explicit authority boundaries.

## Design principles

- Shared core, isolated projects.
- One reusable method layer, many independent consumers.
- Markdown-first documentation for maintainability and review.
- Project contracts instead of duplicated governance.
- Versioned, evidence-backed changes instead of silent overwrites.
- Stable Core + Replaceable Edges.

## Integration pattern

```text
Consuming project
├─ project code and data
├─ project memory, configuration, and business rules
└─ explicit contract to the shared public method layer

Human-Governed AI Core
└─ reusable methods, boundaries, templates, and verification guidance
```

The public core does not own or store consuming-project data.

