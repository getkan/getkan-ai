# Getkan AI specification

## Project status

The project is stable, with no active feature development or planned features.
The requirements below describe the supported baseline, not a future backlog.
Maintenance and new feature work begin only when explicitly requested.

## Problem

Agent installations mix portable configuration with credentials, sessions,
caches, and other machine-local state. Codex, GitHub Copilot, and OpenCode use
different discovery and configuration models. This repository provides shared
instructions and workflows with client-specific configuration and adapters,
without replacing project-specific requirements.

## Users

The primary user is a developer who works on Linux and wants the same safe
GitHub Copilot and OpenRouter-backed Codex or OpenCode baseline in multiple
repositories.

## Required behavior

- Install shared agent instructions, OpenRouter configuration, rules, and
  reusable workflows from this repository.
- Provide GitHub Copilot repository instructions for VS Code.
- Install shared instructions and skills into the appropriate Codex and
  Copilot user directories, and render selected workflows as OpenCode agents,
  while keeping project documentation in the repository.
- Install a Copilot custom agent named `getkan-ai` that answers setup,
  workflow, requirement, roadmap, and task-status questions from repository
  markdown files.
- Render the `ask`, `plan`, `build`, and `review` skills as named subagents
  for GitHub Copilot and OpenCode, enforcing a no-edit boundary on `ask`,
  `plan`, and `review` where the client supports tool permissions.
- Provide separate `branch`, `review`, `commit`, and `push-pr` skills that
  run independently and chain only when the user explicitly requests it.
- Trust the current user's `~/github` directory and every Git worktree
  discovered recursively beneath it on each installation.
- Configure Zsh functions so `codex` and `opencode` load the local OpenRouter
  key from `.env` for the client process without exporting it into the parent
  shell.
- Install and link OpenRouter-backed Codex and OpenCode configurations.
- Synchronize declared Codex marketplaces and plugins with Codex's native CLI
  while preserving undeclared machine-local plugin state.
- Preview installation without changing the target system.
- Preserve existing managed targets in timestamped backups before replacement.
- Keep credentials, sessions, history, caches, and runtime databases outside
  the repository.
- Support repeated installation without replacing already-correct links.
- Provide project-planning templates and separate planning from pull-request
  readiness.
- Define a four-stage feature-development lifecycle: understand the problem;
  high-level design, skeletons, seed data, and integration tests; user-selected
  detailed implementation with unit tests; feature-wide review and PR
  preparation. Require approval between stages and a commit reminder/pause
  after each validated implementation unit, with explicit continuation without
  committing allowed.
- Reuse each project's existing SPEC and document locations. When SPEC is
  absent, investigate the codebase and record a concise, sourced environment
  baseline. Permit documented expected-red integration tests at the skeleton
  stage only, not as an exception to final readiness.
- Use the configured review workflow with validation repeated after each
  actionable fix.
- Maintain one workflow document, `docs/EDITOR_WORKFLOW.md`, covering the
  development lifecycle, the Codex, OpenCode, and VS Code Copilot client
  reference, the `plan`/`build`/`review` loop, a VS Code editor workflow, a
  staged Neovim and tmux migration guide, and sample task workflows.
- Validate repository structure, configuration syntax, skill metadata,
  documentation consistency, and installer behavior.
- Run Linux validation for pull requests and default-branch pushes.

## Architecture

- `agent-config/` contains portable instructions and rules shared by Codex
  and Copilot, Codex configuration, OpenCode configuration, and client-specific
  subagent settings.
- `.agents/skills/` is the shared workflow source linked for Codex and Copilot;
  the installer renders the `ask`, `plan`, `build`, and `review` skills as
  OpenCode agents.
- The installer renders `config.toml` with machine-specific exact trust entries
  while linking the other managed files.
- The installer generates `~/.copilot/agents/getkan-ai.agent.md` from
  `agent-config/AGENTS.md` and `~/.copilot/agents/control-ai.agent.md` from
  `copilot-config/AGENT_CONTROL.md`.
- `.agents/skills/` contains reusable workflows linked into `AGENTS_HOME`.
- The same `.agents/skills/` directories are linked into `~/.copilot/skills`.
- The `ask`, `plan`, `build`, and `review` skills are additionally rendered
  into `~/.copilot/agents/<name>.agent.md` and
  `$OPENCODE_HOME/agent/<name>.md` as named subagents.
- `branch`, `commit`, and `push-pr` remain ordinary skills; these and `review`
  are independent operations and are not chained without an explicit request.
- `docs/` contains repository-local reference files loaded when needed.
  `docs/EDITOR_WORKFLOW.md` is the single workflow and client reference; it
  replaces the former `WORKFLOW.md`, `CLIENT_WORKFLOW.md`, and
  `CLIENT_REFERENCE.md`.
- `scripts/install.sh` performs user-scoped installation, including managed
  Zsh functions for loading the OpenRouter key and an OpenRouter-backed
  `opencode.json` linked into `OPENCODE_HOME` (default `~/.config/opencode`).
- `scripts/validate.sh` and installer integration tests provide local and CI
  evidence.
- `AGENTS.md`, this specification, `docs/ROADMAP.md`, and `docs/TASKS.md`
  define how the repository is maintained.

## Security and privacy

- Never track authentication files, session history, caches, logs, or runtime
  databases.
- Do not require administrator privileges for normal installation.
- Keep destructive actions narrowly scoped and require explicit authorization.
- Give GitHub Actions the minimum permissions required by each job.
- Pin third-party actions and let Dependabot keep those pins current.

## Compatibility

- The shell installer targets Bash on Linux.
- Optional tools may add validation but must not make ordinary installation
  depend on unrelated developer tooling.

## Non-goals

- Mirroring the complete Codex home directory.
- Managing credentials, plugin caches or authentication, sessions, or caches.
- Routing GitHub Copilot requests through OpenRouter; these are separate
  services.
- Providing one identical runtime for Codex, Copilot, and OpenCode; each
  client retains its own discovery and execution behavior.
- Replacing project-specific instructions or requirements.
- Installing Codex, GitHub Copilot, OpenCode, third-party review CLIs, or
  local model servers.
- Adding security scanners that do not support the repository's languages.
- Installing or managing editor configuration such as VS Code settings,
  Neovim plugins, or tmux configuration; the workflow document provides
  samples only.

## Acceptance criteria

- `./scripts/validate.sh` passes from a clean checkout.
- Linux installer integration tests verify dry-run safety, backup
  preservation, machine-local configuration state, correct links, generated
  GitHub trust entries, and idempotence in isolated temporary directories.
- Every skill has valid front matter and the documented skill inventory matches
  the actual directories.
- Validation checks the feature lifecycle sections and bundled planning
  templates; installer tests compare generated plan/build/review bodies with
  their source skills for Copilot and OpenCode.
- Installer tests verify migration removes only canonical retired skill links
  and generated reviewer agents, while preserving user-owned old artifacts.
- The pull-request readiness workflow requires a clean Codex review loop and
  does not depend on a third-party review service.
- Pull requests run validation and dependency review on the latest commit.
- Workflow documentation in `docs/EDITOR_WORKFLOW.md` covers planning,
  implementation, review, manual testing, merge gates, client reference,
  editor workflows, and sample task workflows, and `./scripts/validate.sh`
  requires it to exist.

## Unresolved questions

None for the supported baseline.

## Ponytail integration

Feature ID: `ponytail-integration`. Implementation is complete.

- Integrate the official [Ponytail](https://github.com/DietrichGebert/ponytail)
  plugin with Codex and OpenCode using their supported mechanisms.
- Apply Ponytail guidance to the managed `getkan-ai` VS Code Copilot agent,
  not to every Copilot session.
- Preserve existing configuration and unrelated work. Provide the user with
  any required installation commands and wait for confirmation instead of
  installing packages or toolchains.
- Verify client configuration and installer behavior with focused checks and
  the repository validation gate. Document any client-specific activation or
  limitations.

### High-level design

- Declare the upstream marketplace and plugin in the existing Codex plugin
  manifest; retain the installer's existing additive synchronization.
- Enable the upstream package in OpenCode's managed configuration using the
  plugin key supported by the installed OpenCode 1.x client.
- Include separately attributed Ponytail guidance in the rendered `getkan-ai`
  agent without adding it to the control agent or global Copilot instructions.
- Exercise all three outputs in isolated installer fixtures with a mocked Codex
  CLI. Follow upstream instructions for Codex hook trust and client activation;
  configuration tests do not establish live plugin behavior.
