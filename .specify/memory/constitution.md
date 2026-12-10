# [PROJECT_NAME] Constitution

Generic starting constitution for new projects. Replace or extend it with
`/speckit-constitution` once the project principles are clear from grill-me.

## Core Principles

### I. Start With a Clear Goal
Every project starts with grill-me: goal, success metric, scope and assumptions are
settled before any spec or code is written.

### II. Spec Before Code
Features follow the Spec Kit cycle: specify, clarify, plan, tasks, implement.
Changes to scope update the spec first.

### III. Simplicity (YAGNI)
Prefer the smallest solution that meets the goal. Every extra abstraction or
dependency must be justified.

### IV. No Secrets in the Repository
Secrets, credentials and personal data are never committed. Use environment
variables or a secret manager. CI runs a secret scan on every push.

### V. Test What Matters
Behaviour that matters to the goal is covered by tests. Tests live in `tests/`.

## Development Workflow

- Work happens on branches and lands in the default branch through pull requests.
- Commits follow Conventional Commits (see `CONTRIBUTING.md`).
- CI must pass before a pull request is merged.

Coding standards live in `docs/CODING_STANDARDS.md`.

## Governance

This constitution is the default for projects created from this template.
Amendments are made with `/speckit-constitution` and committed with a message
explaining why.

**Version**: 1.0.0 | **Ratified**: 2026-12-10 | **Last Amended**: 2026-12-10
