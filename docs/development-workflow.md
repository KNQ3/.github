# Development workflow

This workflow describes the default contribution path for this organization profile repository. Individual project repositories may document additional build, test, or release steps.

## Local changes

1. Fork and clone the repository.
2. Create a focused branch from the current `main`; see the [branching strategy](branching-strategy.md).
3. Make a small, coherent change and update relevant documentation.
4. Run checks appropriate to the files changed. For documentation-only changes, at minimum check rendered Markdown, links, YAML syntax, and any changed assets as applicable.
5. Review the complete diff for correctness, unintended files, and sensitive information.

## Pull request

Open a pull request against `main`. Explain the context, summarize the implementation, describe verification, and call out limitations or decisions needing feedback. Keep unrelated cleanup in a separate change.

## Review and merge

Address review feedback with focused commits and keep the discussion constructive. The repository's maintainers decide when a change is ready and which merge method is appropriate. Do not bypass repository protections or merge unresolved changes.

## Releases and deployment

This profile repository does not define an automated release or deployment process. Project-specific release instructions belong in the relevant project repository and should be verified before use.
