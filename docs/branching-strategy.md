# Branching strategy

Use `main` as the shared integration branch. Keep it in a deployable or reviewable state and make changes through pull requests rather than direct pushes.

## Work branches

Create short-lived branches from an up-to-date `main`. Use a clear prefix and concise, lowercase description:

- `feat/short-description`
- `fix/short-description`
- `docs/short-description`
- `refactor/short-description`
- `chore/short-description`

Keep a branch focused on one change. Rebase or update it as needed to resolve drift, following the repository's contribution and protection settings.

## Integration

Open a pull request targeting `main`, request appropriate review, and satisfy the checks configured for the repository. Do not assume branch protections or required checks are enabled; follow the settings visible on the target repository.

## Release branches

Create a release branch only when a project's documented release process requires one. This organization profile repository does not prescribe a release cadence.
