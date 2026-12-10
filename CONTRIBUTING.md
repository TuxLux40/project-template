# Contributing

Coding standards and best practices live in [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md).

## Commits

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `refactor:`, `test:`.
- Commit author: `TuxLux40 <122551310+TuxLux40@users.noreply.github.com>`
- Agents add a trailer naming themselves, for example:

  ```text
  Co-authored-by: <Agent> <slug@agents.noreply>
  ```

## Pull requests

- Work on a branch and open a pull request into the default branch.
- CI must be green before merging.

## Secrets

- Never commit secrets, tokens, passwords or personal data.
- Use `.env` files (ignored by git) or a secret manager.
- CI runs a gitleaks secret scan on every push and pull request.
