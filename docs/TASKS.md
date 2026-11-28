# Getkan AI tasks

## Current status

The baseline is stable. Ponytail integration (`ponytail-integration`) is
complete. Do not choose new work from historical proposals.

## Ponytail integration

- [x] Declare the upstream Codex marketplace and plugin and enable the
  OpenCode plugin. Verify both with the isolated installer test.
- [x] Add attributed Ponytail guidance to the managed Copilot agent only and
  verify the generated agents.
- [x] Document client activation, limitations, and user-run installation;
  run repository validation.
- [x] Complete the Stage 4 feature-wide review and verify live activation.

Stage 2 baseline: `./scripts/test-install.sh` failed as expected with
`installer did not add the Ponytail marketplace`; subsequent Ponytail
assertions were not reached. `bash -n scripts/test-install.sh` and
`git diff --check` for the changed Stage 2 files passed. No live plugin
installation or activation was tested.

Stage 3, first unit: `./scripts/test-install.sh` reached and passed the mocked
Codex marketplace/plugin and installed OpenCode configuration assertions, then
failed as expected at the unfinished Copilot guidance assertion. Live plugin
loading and hook trust remain unverified. Awaiting the commit checkpoint before
the next unit; the user authorized continuing without a commit.

Stage 3, second unit: `./scripts/test-install.sh` passed, including the
generated Copilot agent and control-agent scope checks. No live client activation
was tested. The user authorized continuing without a commit.

Stage 3, third unit: documentation was updated and `./scripts/validate.sh`
passed, including installer tests and 23 skill checks. A review of the
uncommitted integration changes found and corrected an unnecessary Python test
dependency; `./scripts/validate.sh` passed again. The user reports completing
installation and client activation.

Stage 4: Initial local checks did not find the installed Codex plugin or
Copilot guidance. After the user ran `./scripts/install.sh`, Codex reported
Ponytail installed and enabled, and the installed Copilot agent contained the
guidance. The OpenCode configuration link points to the managed source. The
user reports verifying activation in all three clients; OpenCode plugin loading
and Codex hook trust were not independently verified. Feature changes were
reviewed against the base; unrelated worktree changes were preserved.
`./scripts/validate.sh` passed after installation, including installer tests
and 23 skill checks.

## Completed phase: Workflow alignment

- [x] Add project planning documents and reusable planning templates.
- [x] Add a focused pull-request readiness skill.
- [x] Add an isolated Linux installer integration test.
- [x] Add pull-request CI, dependency review, Dependabot, and a PR template.
- [x] Add GitHub Copilot repository instructions and OpenRouter configuration.
- [x] Establish `agent-config/` as the source for Codex/Copilot shared
  instructions and client-specific Codex/OpenCode configuration.
- [x] Install shared skills into Codex and Copilot user directories and render
  selected workflows as OpenCode agents; keep reference docs repository-local.
- [x] Configure Zsh to load the OpenRouter key when Codex or OpenCode runs.
- [x] Trust all Git worktrees beneath the current user's `~/github` directory.
- [x] Run local repository, shell, installer, workflow, and skill validation.
- [x] Confirm installer integration and recursive GitHub trust
  generation passes in CI.
- [x] Inspect the final diff and stage only workflow-alignment changes.
- [x] Install and configure OpenRouter-backed Codex and OpenCode clients.
- [x] Add `plan`, `build`, and `reviewer` skills rendered as named subagents
  for GitHub Copilot and OpenCode.
- [x] Consolidate `WORKFLOW.md`, `CLIENT_WORKFLOW.md`, and
  `CLIENT_REFERENCE.md` into `docs/EDITOR_WORKFLOW.md`, and update
  references in `AGENTS.md`, `README.md`, and `scripts/validate.sh`.
- [x] Document a VS Code workflow, a staged Neovim and tmux migration, and
  sample task workflows in `docs/EDITOR_WORKFLOW.md`.
- [x] Run `./scripts/validate.sh` after the documentation consolidation.
- [x] Commit `docs/EDITOR_WORKFLOW.md` together with the `docs/WORKFLOW.md`
  removal so CI's required-file check passes. Verified in commit `673983f`;
  `docs/EDITOR_WORKFLOW.md` is tracked and `docs/WORKFLOW.md` is absent.

## Completed: Cross-project feature-development workflow

- [x] Define SPEC/ROADMAP/TASKS responsibilities and the four-stage lifecycle.
- [x] Require stage approval pauses, user-selected implementation tasks, unit
  tests alongside implementation, and per-unit commit reminders.
- [x] Define skeletons, seed fixtures, and executable integration tests before
  detailed implementation, with documented expected failures at stage 2 only.
- [x] Align plan/build/reviewer, reusable templates, and workflow references.
- [x] Add lifecycle/template checks and generated-agent body comparisons.

Evidence: commit `69908de`. `./scripts/validate.sh` passed, including installer
integration tests and 20 skill checks; Bash syntax, ShellCheck, and
`git diff --check` passed during implementation. The repeated Codex review
reported no actionable findings. The subsequent code review's document-location
finding was corrected before the commit. These are historical results for that
change, not a new verification of remote GitHub settings or live installation.

## Inactive historical proposals

Default-branch rulesets, required PR/check/conversation gates, independent
approval settings, and local-model token optimization are not current tasks.
Their removal from the active queue does not certify completion. Any resumption
requires an explicit request and verification of the current state.

## Completion rule

Create active tasks only for explicitly requested work. Move them to completed
only after their stage-specific acceptance criteria and required validation are
recorded. Never mark external GitHub settings complete without live verification.
