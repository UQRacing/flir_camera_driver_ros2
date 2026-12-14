# Git hooks

Use `dev/` for general work and `staging/` for deployment candidates, such as `staging/car/telemetry`. A staging branch follows the usual deployment process. The check also accepts `feat/`, `feature/`, `fix/`, `docs/`, `chore/`, `ci/`, and `test/`. Use lowercase words separated by hyphens after the prefix.

With Python 3 and pre-commit installed, run these commands once per clone from the repository root.

```sh
pre-commit install
hook="$(git rev-parse --git-path hooks/pre-push)"
if [ -e "$hook" ] || [ -L "$hook" ]; then
    printf 'Existing pre-push hook at %s. Combine the checks before installing.\n' "$hook"
else
    install -m 755 .githooks/pre-push "$hook"
fi
```

The commit hook rejects invalid branch names. The push hook blocks direct updates and deletions of `main` and `master`. Open a pull request to update those branches. GitHub's branch-name check in pull requests is advisory.
