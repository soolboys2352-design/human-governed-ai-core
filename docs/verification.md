# Verification

Verification checks whether work matches the request, respects boundaries, and supports its completion claims.

## Required checks

- The active project and authority were identified.
- Only authorized files or systems changed.
- No private data crossed project boundaries.
- Output matches the requested format.
- Relevant tests or manual checks ran.
- External side effects were verified.
- Limitations and unknowns are explicit.

## Levels

- **Light:** documentation-only work or a simple answer.
- **Standard:** file edits, configuration, or project guidance.
- **High:** code changes, data migration, automation, publication, or cross-project integration.

## Completion dispositions

Use fail-closed precedence:

```text
BLOCKED_COMPLETION
> HUMAN_REVIEW_REQUIRED
> DEGRADED_COMPLETION
> NORMAL_COMPLETION
```

- **BLOCKED_COMPLETION:** a required invariant, critical step, authority, or evidence identity cannot be verified.
- **HUMAN_REVIEW_REQUIRED:** material uncertainty or an exception decision remains.
- **DEGRADED_COMPLETION:** every variance is explicit, bounded, permitted, and verified.
- **NORMAL_COMPLETION:** all required steps and invariants pass with no unresolved material variance.

Logs or agent confidence cannot replace verification evidence.

