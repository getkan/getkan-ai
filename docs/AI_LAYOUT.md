# Agent configuration layout

This repository provides shared instructions and skills for GitHub Copilot in
VS Code and OpenRouter-backed Codex, Claude Code instruction files, plus
OpenCode-specific configuration and generated agents. The clients remain
separate services; the installer adapts supported sources to each client's
discovery locations and capabilities.

## Claude Code instructions

`CLAUDE.md` files are repository-local instruction sources for Claude Code.
The root `CLAUDE.md` parallels the repository's `AGENTS.md`;
`agent-config/CLAUDE.md` parallels the portable instructions in
`agent-config/AGENTS.md`; and the project-docs asset contains matching
`AGENTS.md` and `CLAUDE.md` templates. Keep each pair aligned when changing
shared guidance.

The installer does not install Claude Code instructions into a user-level
`~/.claude` directory. Claude Code reads the repository-local files in the
workspace, while the installer continues to link `agent-config/AGENTS.md` for
Codex and render Copilot's custom agent from that shared source.

## What Codex loads automatically

Codex automatically discovers a limited set of files:

| Purpose | User scope | Repository scope |
| --- | --- | --- |
| Instructions | `~/.codex/AGENTS.md` | `AGENTS.md` from the repository root to the working directory |
| Configuration | `~/.codex/config.toml` | `.codex/config.toml` in trusted projects |
| Skills | `~/.agents/skills/` | `.agents/skills/` from the working directory to the repository root |
| Rules | `~/.codex/rules/` | Project rules next to an active trusted `.codex/config.toml` layer |

Codex does not recursively read arbitrary files under `docs/`. A loaded
`AGENTS.md`, selected skill, or user prompt must point Codex to the relevant
document.

## Why this repository is not a full home-directory mirror

The active `~/.codex` directory mixes portable configuration with private and
ephemeral runtime state. Examples include:

- `auth.json`
- installation identifiers
- session transcripts and history
- SQLite state and write-ahead logs
- model and application caches
- downloaded plugins
- shell snapshots

Tracking or replacing those files would expose credentials, create noisy
changes, and make the setup less portable.

This repository manages only:

- global instructions
- user configuration defaults
- command rules
- reusable skills
- declared Codex marketplaces and plugins

The installer links instructions, rules, and skills into
their documented locations while preserving runtime state. It renders
`~/.codex/config.toml` as a regular file so it can add machine-specific trust
entries for `~/github` and every Git worktree discovered beneath it. Existing
notification, hook-state, notice, local Node REPL, and runtime
shell-environment settings are carried forward into the rendered file.

## Codex plugins

`agent-config/plugins.toml` is the portable plugin manifest. Each marketplace
entry declares its Codex marketplace name, source, and optional Git ref; each
plugin entry declares a plugin name and its marketplace. The installer adds
all declared marketplaces before it installs declared plugins through the
Codex CLI.

This is additive. Existing local plugin configuration not declared by the
manifest is preserved, and the installer does not track or copy downloaded
plugins, caches, or credentials.

## Ponytail

The manifest declares the official `ponytail@ponytail` Codex plugin. Run
`./scripts/install.sh` to synchronize it, then open `/hooks` in Codex, review
and trust Ponytail's two hooks, and start a new thread. The hooks require Node.js
on the non-interactive shell's `PATH`.

The managed OpenCode configuration enables `@dietrichgebert/ponytail` using
the OpenCode 1.x `plugin` key. OpenCode loads the package when started. The
managed `getkan-ai` VS Code agent contains adapted Ponytail guidance only;
it does not provide Ponytail's plugin hooks or mode commands. Other Copilot
agents are unaffected.

See [Ponytail's installation guide](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md)
for upstream client-specific requirements and commands.

## Additional Codex plugins

The manifest also declares `rea@rea`, `last30days@last30days-skill`, and
`humanizer@humanizer`, which publish Codex marketplaces. Hallmark, Graphify,
taste-skill, Scrapling, Impeccable, and diagram-design do not publish a Codex
marketplace (or could not be found at the shown path), so they are not managed.

OpenCode does not get these: only `rea-agents` is on npm, and it is a CLI/MCP
server rather than an OpenCode plugin. The managed `getkan-ai` VS Code agent
carries adapted Humanizer guidance only, without plugin hooks or commands.

## GitHub project trust

Codex project trust uses exact absolute project paths. A parent project entry
and wildcard entries do not automatically trust nested repositories. On each
run, the installer adds the current user's `~/github` path plus every Git
worktree found recursively below it to the generated config. Rerun the
installer after adding repositories to refresh those entries.

## OpenRouter configuration

The base `config.toml` contains the OpenRouter Responses API endpoint and
default model. `.env` stores the ignored local `OPENROUTER_API_KEY` value.
The installer adds managed Zsh functions to `${ZDOTDIR:-$HOME}/.zshrc`; they
load `.env` when `codex` or `opencode` is invoked. Reload that file or open a
new shell after installation.

## OpenCode provider

- `agent-config/opencode.config.json` sets the default OpenRouter-backed
  model. The installer links it to `$OPENCODE_HOME/opencode.json`, defaulting
  `OPENCODE_HOME` to `~/.config/opencode`.
- The managed `opencode` Zsh function loads the same environment variable
  from `.env`; no separate credential file is managed by this repository.

## Subagents: ask, plan, build, review

The `ask`, `plan`, `build`, and `review` skills under `.agents/skills/` also
render as named custom agents. Each subagent's client mode and permitted or
denied tools live in a human-readable config file,
`agent-config/subagents/<name>.config.json`, instead of being hardcoded in
`scripts/install.sh`:

```json
{
  "mode": "subagent",
  "copilotTools": ["read", "search", "execute", "todo"],
  "opencodeDeniedTools": ["edit", "task"]
}
```

- Target: `~/.copilot/agents/<name>.agent.md`, generated with a `tools` list
  taken from `copilotTools`. `ask` is limited to `read` and `search`; `plan`
  and `review` exclude `edit` and `execute`, enforcing their read-only
  boundaries.
- Target: `$OPENCODE_HOME/agent/<name>.md` (default
  `~/.config/opencode/agent/`), generated with the config's `mode` and a
  `tools:` block that denies every name listed in `opencodeDeniedTools`.
  `task` denies calling other subagents, while `bash`, `edit`, `patch`, and
  `write` deny mutation-capable tools. Confirm with
  `opencode debug agents` against the installed OpenCode version.
- Codex has no native per-agent tool-permission mechanism. Codex sessions
  discover these as ordinary skills (`.agents/skills/ask`,
  `.agents/skills/plan`, `.agents/skills/build`, `.agents/skills/review`)
  and rely on each skill's own instructions to honor its tool boundary.
- Rerun the installer after changing a skill body or a subagent config file
  to refresh the rendered agent files.

The `branch`, `review`, `commit`, and `push-pr` skills are separate workflows.
`review` is the only one of these rendered as a named subagent; `branch`,
`commit`, and `push-pr` are installed as ordinary skills. Invoke each skill
independently. Do not chain them unless the user explicitly requests that
sequence.

During migration, the installer removes `reviewer` and `review-commit` skill
symlinks only when they resolve to this repository's retired canonical skill
paths. It removes old generated `reviewer` agents only when their complete
contents match a recorded historical renderer fingerprint. Customized or
unrecognized historical files and unrelated links are preserved with a
warning for manual cleanup; matching agents are backed up before removal.

## Shared Copilot installation

The generated Copilot custom agent is based on `agent-config/AGENTS.md` and
receives Copilot-specific frontmatter at install time. No files are installed
into `~/.copilot/instructions`; repository documentation remains local and is
read by the agent when needed.
- This complements, and does not replace, this repository's own
  `.github/copilot-instructions.md`, which still applies only when this
  repository is open.

The installer also renders a user-profile custom agent for Copilot Chat:

- Target: `~/.copilot/agents/getkan-ai.agent.md`.
- The agent is named `getkan-ai`, has the standard read, edit, search, execute,
  todo, and agent tools, and instructs Copilot to answer repository status,
  requirements, workflow, validation, and setup questions from the current
  workspace's markdown files.
- Default location: `~/.copilot/agents/getkan-ai.agent.md`. Set `COPILOT_HOME`
  before installing to override this target.
- To confirm it is loaded, select the `getkan-ai` agent in Copilot Chat and ask
  whether it is working. The expected answer should cite facts from `ROADMAP.md`,
  `TASKS.md`, and `SPEC.md`, including the current phase and a repository
  non-goal.

The installer links skills from `.agents/skills` into `~/.copilot/skills` and
installs the generated custom agent into `~/.copilot/agents`. Documentation in
`docs/` remains repository-local and is loaded only when a prompt, skill, or
agent explicitly references it.

## Skill location migration

Older local layouts may place skills under `.codex/skills`. Current Codex
documentation uses `.agents/skills` for user and repository skills. This
repository uses `.agents/skills` as its canonical location.

## Direct `CODEX_HOME` use

Do not point `CODEX_HOME` at this repository. Codex writes runtime state into
`CODEX_HOME`, while this repository intentionally separates managed files from
runtime data. Use `scripts/install.sh` instead.

## Verification

After installation, restart Codex and ask:

```text
List the instruction sources and relevant skills active for this repository.
```

The expected instruction order is:

1. `~/.codex/AGENTS.md` from `agent-config/AGENTS.md`
2. the repository's own project instructions, when present
3. any closer nested `AGENTS.md` or `AGENTS.override.md`
