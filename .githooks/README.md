# Git hooks

The allowed prefixes are `dev/`, `staging/`, `feat/`, `feature/`, `fix/`, `docs/`, `chore/`, `ci/`, and `test/`. Use lowercase words separated by hyphens, for example `fix/planner-timeout` or `feat/lidar-health-check`.

Use `dev/` for general work and `staging/` for deployment candidates, such as `staging/car/telemetry`. A staging branch follows the usual deployment process.

With Python 3 and pre-commit installed, run these commands once per clone from the repository root.

```sh
pre-commit install
hook="$(git rev-parse --git-path hooks/pre-push)"
checker="$(dirname "$hook")/check-branch-name"
if [ -e "$hook" ] || [ -L "$hook" ] || [ -e "$checker" ] || [ -L "$checker" ]; then
    printf 'Existing hook files. Review them before installing.\n'
else
    install -m 755 .githooks/check-branch-name "$checker" &&
        install -m 755 .githooks/pre-push "$hook"
fi
```

If you installed an earlier UQR push hook, review the installed copy, then remove it and run the install commands again. Combine any custom checks with the repository hook before replacing an existing hook.

The commit hook checks your local branch. The push hook checks every destination branch, including renamed pushes, and blocks direct updates and deletions of `main` and `master`. Delete obsolete work branches as usual. GitHub's branch-name check in pull requests is advisory.
