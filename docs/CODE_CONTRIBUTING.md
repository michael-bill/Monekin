# Code contributions

Use the [local setup guide](RUN_THE_CODE_LOCALLY.md) to get the app running. The [project guide](../AGENTS.md) describes the code layout, Dart conventions, and code generation.

## Prepare a branch

Use `develop` as the base for work on `michael-bill/Monekin`. See the [branch workflow](GIT_BRANCHES_WORKFLOW.md) for a checkout that only has `main`.

```sh
git fetch origin
git switch -c fix/short-description origin/develop
```

If you cloned your own copy of this fork, use the remote that points to `michael-bill/Monekin` in place of `origin`. Use `feature/` for new features. Follow the [commit message convention](COMMIT_MSG.md) when committing changes.

## Make and verify the change

- Keep the change focused. Use the existing Flutter widgets, services, and Drift queries where they fit.
- Format changed Dart files with `dart format`. Regenerate code when a Drift schema or annotated model changes. Edit translation JSON and run `dart run slang` for translation-only changes.
- Run the [analysis and test commands](RUN_THE_CODE_LOCALLY.md#run-the-checks). For changes to app behavior, exercise the affected flow on Android or Windows and record which target you used.

## Open a pull request

Use `develop` in `michael-bill/Monekin` as the base. Give the PR a short title, fill in the [PR template](../.github/PULL_REQUEST_TEMPLATE.md), and list the checks you ran. Add a screenshot or screen recording for visible changes. Use sample data in anything you share.
