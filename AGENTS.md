# AGENTS.md

Conventions for work in this repository.

## Pull request titles and squash headlines

PR titles, and the headline used when a PR is squashed and merged, use Conventional Commits with a capitalized description:

`type(scope): Description`

- Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `ci`, `build`, `chore`, `revert`.
- Scope: mandatory, the area touched, in lowercase (`readme`, `release`, `install`).
- Description: capitalized, no trailing period.

Example: `docs(readme): Add Russian translation`.

Commit subjects follow the same shape with a lowercase description, as in the other Cairn repos.
