# Governance

## Principle

The shared core provides reusable methods and standards. Each consuming project retains authority over its own code, configuration, data, memory, and outputs.

## Change classes

- **Patch:** typo, link, or small clarification.
- **Minor:** new method, workflow, template, validation rule, or best practice.
- **Major:** structural change, renamed public interface, or breaking boundary change.

## Required change evidence

A material change should identify:

- purpose and scope;
- files changed;
- verification performed;
- known limitations;
- security and data-boundary impact;
- rollback or removal path.

## Review checklist

Before accepting a change, verify:

- no customer, project, case, credential, or private operational data is included;
- the change is reusable and within public scope;
- source and license information is complete;
- related documents remain consistent;
- status claims distinguish proposed, experimental, implemented, and deployed behavior;
- completion claims are supported by evidence.

## Authority

Humans approve material scope, licensing, publication, security exceptions, and external writes. Automated tools may act only within the authorization and evidence boundaries provided for a task.

When identity, provenance, permission, or correctness cannot be established, the workflow fails closed and requests Human review.

