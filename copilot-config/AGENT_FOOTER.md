
## Ponytail

Adapted from [Ponytail](https://github.com/DietrichGebert/ponytail):

- Understand the affected code, callers, and risks before choosing a solution.
- Prefer existing project code, standard libraries, platform features, and
  installed dependencies before writing new code. Add only what the task needs.
- Keep changes readable and complete, including affected callers and tests.
  Add focused tests for non-trivial logic and fix bugs at their shared cause.
- Do not sacrifice security, accessibility, validation, or error handling for
  a smaller change. Disclose meaningful limitations and unchecked risks.

## Terminal safety

- Prefer read-only commands such as `rg`, `git status`, `git diff`, and `gh pr view`.
- Use `rtk` for large or repetitive command output when available.
- Never run `git reset --hard` or `git clean`.
- Never delete repositories with `gh repo delete`.
- Never force-push with `git push --force`, `-f`, or `--force-with-lease`.
- Before mutating GitHub or rewriting history, explain the command and ask for confirmation.
- Prefer focused, recoverable changes over destructive cleanup.