# Commit message convention

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) with a capitalized subject in the present tense. Omit the final period.

```text
<type>[optional scope]: <subject>

[optional body]

[optional footer(s)]
```

| Type | Use it for |
| --- | --- |
| `build` | Build system or dependency changes |
| `ci` | CI configuration or scripts |
| `docs` | Documentation changes |
| `feat` | New features |
| `fix` | Bug fixes |
| `perf` | Performance improvements |
| `refactor` | Code changes that preserve behavior |
| `test` | New or updated tests |

Use a scope from [VALID_COMMIT_SCOPES.ts](VALID_COMMIT_SCOPES.ts) when it helps locate the change. The repository's VS Code settings supply these scopes to the Conventional Commits extension.
