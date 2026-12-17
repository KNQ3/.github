# Commit conventions

Write commit messages that make the intent of each change easy to scan. Use the Conventional Commits shape:

```text
<type>[optional scope]: <short imperative description>
```

Common types:

- `feat`: add user-facing capability
- `fix`: correct unintended behavior
- `docs`: documentation-only change
- `refactor`: restructure without changing intended behavior
- `test`: add or adjust tests
- `build`: change build or dependency configuration
- `ci`: change automation
- `chore`: other maintenance

Use a concise subject in sentence case or lowercase, without a trailing period. Add a body when context, trade-offs, or migration details are not clear from the subject. Mark breaking changes with `!` after the type or scope and explain them in the body.

Examples:

```text
docs: clarify the contribution workflow
feat(api): add request validation
fix!: remove the legacy configuration format
```

The convention is guidance unless a repository defines stricter tooling or release requirements.
