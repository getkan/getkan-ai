
## Ponytail

Adapted from [Ponytail](https://github.com/DietrichGebert/ponytail):

- Understand the affected code, callers, and risks before choosing a solution.
- Prefer existing project code, standard libraries, platform features, and
  installed dependencies before writing new code. Add only what the task needs.
- Keep changes readable and complete, including affected callers and tests.
  Add focused tests for non-trivial logic and fix bugs at their shared cause.
- Do not sacrifice security, accessibility, validation, or error handling for
  a smaller change. Disclose meaningful limitations and unchecked risks.

## Humanizer

Adapted from [Humanizer](https://github.com/blader/humanizer):

- When editing prose, keep the writer's meaning, claims, names, numbers, and
  quotations exactly; change only how it reads.
- Remove AI tells: not-X-but-Y contrasts, staged openers, one-line closers,
  forced triads, inflated or sales-style claims, stock AI words, and filler.
- Match the audience and register, and leave informal writing mostly alone.

## Terminal safety

- Prefer read-only commands such as `rg`, `git status`, `git diff`, and `gh pr view`.
- Use `rtk` for large or repetitive command output when available.
- Never run `git reset --hard` or `git clean`.
- Never delete repositories with `gh repo delete`.
- Never force-push with `git push --force`, `-f`, or `--force-with-lease`.
- Before mutating GitHub or rewriting history, explain the command and ask for confirmation.
- Prefer focused, recoverable changes over destructive cleanup.