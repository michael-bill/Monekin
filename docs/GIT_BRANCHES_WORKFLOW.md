# Branch workflow

| Branch | Purpose |
| --- | --- |
| `main` | Default branch. Merge release-ready changes from `develop`. |
| `develop` | Base for working branches and pull requests. |
| `fix/*` and `feature/*` | Branches for individual changes, created from `develop`. |

A fork created from the default branch may only have `main`. The maintainer initializes `develop` before accepting pull requests. After that, use the steps in the [code contribution guide](CODE_CONTRIBUTING.md#prepare-a-branch) to start work and submit it to `develop`.
