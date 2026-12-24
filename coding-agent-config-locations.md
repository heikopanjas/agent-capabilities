# Coding Agent Configuration Locations

Instruction files, custom prompts, skills & subagents for CLI / agentic coding tools — December 2026

Skills follow the [agentskills.io](https://agentskills.io/specification) open standard.
`.agents/` is the cross-agent convention path.

### Confidence markers

| Marker | Meaning |
|--------|---------|
| ★ | **Spec / stable** — defined in a published spec or long-standing official docs |
| ◆ | **Documented current** — in official docs but may shift across releases |
| ○ | **Observed** — community-verified, reverse-engineered, or very recent; may be volatile |

---

## Claude Code — Anthropic

Home: `~/.claude/`

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ★ | `<repo>/CLAUDE.md` or `<repo>/.claude/CLAUDE.md`, `<repo>/CLAUDE.local.md` — walks cwd up to `/`. Also reads `AGENTS.md` (and `.claude/AGENTS.md`) when no `CLAUDE.md`/`CLAUDE.local.md` exists at or above cwd; controlled by the **Project instructions** setting (`/config`, or `pluginConfigs["cc-plugin-agents-md@builtin"].options.instructionFiles`) with values `claude-md-or-agents-md` (default), `claude-md-and-agents-md`, `claude-md`, `managed-only`. An `@AGENTS.md` import inside `CLAUDE.md` layers Claude-specific content alongside AGENTS.md. Subdirectory `CLAUDE.md` files load lazily | `~/.claude/CLAUDE.md` — personal defaults, all projects |
| **Instructions** ◆ | — | Managed: `/etc/claude-code/CLAUDE.md` (Linux/WSL) · `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) · `C:\Program Files\ClaudeCode\CLAUDE.md` (Windows) |
| **Rules** ★ | `.claude/rules/*.md` — path-scoped via YAML frontmatter `paths:`; discovered recursively | `~/.claude/rules/*.md` |
| **Settings** ★ | `.claude/settings.json`, `.claude/settings.local.json` (gitignored). Precedence: Managed > CLI args > Local > Project > User | `~/.claude/settings.json`; Managed: `/etc/claude-code/managed-settings.json` + `managed-settings.d/*.json` (Linux/WSL) · `/Library/Application Support/ClaudeCode/managed-settings.json` + `managed-settings.d/` + MDM plist `com.anthropic.claudecode` (macOS) · `C:\Program Files\ClaudeCode\managed-settings.json` + `managed-settings.d\` + `HKLM\SOFTWARE\Policies\ClaudeCode` + `HKCU\SOFTWARE\Policies\ClaudeCode` (Windows) |
| **Skills** ★ | `.claude/skills/*/SKILL.md` — progressive disclosure per agentskills.io | `~/.claude/skills/*/SKILL.md`; skills synced from claude.ai land at `~/.claude/skills/synced/<name>/SKILL.md`, invoked as `/anthropic-skills:<name>` |
| **Subagents** ★ | `.claude/agents/*.md` — Markdown + YAML frontmatter; subdirectories are discovered, but identity comes only from the `name` field (no directory-qualified naming). Across nested project `.claude/agents/` directories the definition closest to the working directory wins; only plugin subagents get scoped identifiers like `my-plugin:review:security`. Frontmatter fields include `isolation: worktree` (runs in a temporary git worktree), `background`, `omitClaudeMd` (skips injecting CLAUDE.md), `effort`, `color`, `initialPrompt`, `experimental`; `--agents` CLI flag defines session-scoped JSON subagents; nested spawning depth defaults to 3 | `~/.claude/agents/*.md`; managed/enterprise subagents deployed inside the managed-settings directory take highest priority |
| **Agent memory** ◆ | `.claude/agent-memory/<agent-name>/` (`memory: project`, committable), `.claude/agent-memory-local/<agent-name>/` (`memory: local`, gitignored) | `~/.claude/agent-memory/<agent-name>/` — subagent user-scoped (`memory: user`). Main-session auto-memory: `~/.claude/projects/<project>/memory/MEMORY.md` (`autoMemoryDirectory` setting overrides). `CLAUDE_CODE_PROJECT_DIR_NAME` (paired with `CLAUDE_CONFIG_DIR`) lets multiple checkouts of the same repo share one auto-memory directory |
| **Commands** ★ | `.claude/commands/*.md` → `/<name>` (superseded by skills, still works) ⁴. `/import` pulls `AGENTS.md` and other agents' configs (MCP servers, commands, subagents, skills) into Claude Code | `~/.claude/commands/*.md` → `/<name>` (superseded by skills, still works) |
| **Workflows** ◆ | `.claude/workflows/*.js` — each saved file becomes a `/<name>` command; `/workflows` opens the run-management view (list, watch, pause, stop). On the Pro plan, dynamic workflows require manual enablement via `/config` | `~/.claude/workflows/*.js` — JavaScript multi-agent orchestration scripts |
| **Output styles** ◆ | `.claude/output-styles/*.md`. Set with `/output-style [name]` (lists styles with no arg), `/config`, or the `outputStyle` setting key; applies from the next message | `~/.claude/output-styles/*.md` — custom response format styles (frontmatter-based: `name`, `description`, `keep-coding-instructions`, `force-for-plugin` for plugin-shipped styles) |
| **Worktrees** ◆ | `<repo>/.worktreeinclude` — lists gitignored files to copy into new worktrees; `.gitignore` syntax. `--worktree`/`-w` flag or the `EnterWorktree` tool create worktrees under `.claude/worktrees/<name>/` on branch `worktree-<name>`; `worktree.baseRef` setting (`"fresh"` vs `"head"`) | — |
| **MCP** ★ | `<repo>/.mcp.json` | `~/.claude.json` — global MCP server config (also holds OAuth session, per-project trust state, caches); enterprise `managed-mcp.json` at `/etc/claude-code/managed-mcp.json` (Linux/WSL) · `/Library/Application Support/ClaudeCode/managed-mcp.json` (macOS) · `C:\Program Files\ClaudeCode\managed-mcp.json` (Windows). Policy settings `allowedMcpServers`/`deniedMcpServers`/`allowManagedMcpServersOnly`/`strictPluginOnlyCustomization` restrict MCP sources |

**Sources:**
[Memory & instructions](https://code.claude.com/docs/en/memory) ·
[Skills](https://code.claude.com/docs/en/skills) ·
[Sub-agents](https://code.claude.com/docs/en/sub-agents) ·
[Settings](https://code.claude.com/docs/en/settings) ·
[Managed settings](https://code.claude.com/docs/en/managed-settings) ·
[`.claude` directory explorer](https://code.claude.com/docs/en/claude-directory) ·
[Workflows](https://code.claude.com/docs/en/workflows) ·
[Output styles](https://code.claude.com/docs/en/output-styles) ·
[Worktrees](https://code.claude.com/docs/en/worktrees) ·
[Managed MCP](https://code.claude.com/docs/en/managed-mcp) ·
`/etc/claude-code/` path: [anthropics/claude-code#2274](https://github.com/anthropics/claude-code/issues/2274)

---

## Codex CLI — OpenAI

Home: `~/.codex/` (`$CODEX_HOME`)

> **Implementation:** The current CLI is written in Rust (`codex-rs/`); the paths below apply to it. A separate TypeScript **SDK** (`sdk/typescript`) is unrelated to the CLI.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `<repo>/AGENTS.override.md`, `<repo>/AGENTS.md` — walks root→cwd; override file wins; first non-empty used; 1 file/dir; 32 KiB default cap (`project_doc_max_bytes`). Fallbacks via `project_doc_fallback_filenames` | `~/.codex/AGENTS.override.md` (takes precedence), `~/.codex/AGENTS.md` — global user-level instructions |
| **Config** ◆ | `.codex/config.toml` — walks root→cwd; closest wins (trusted projects only). System: `/etc/codex/config.toml`. Enterprise enforced: `/etc/codex/requirements.toml` (Unix) · `%ProgramData%\OpenAI\Codex\requirements.toml` (Windows) — cannot be overridden. `--strict-config` errors on unrecognized fields | `~/.codex/config.toml`; `~/.codex/<profile>.config.toml` — named profile selected via `--profile` flag. Enterprise managed defaults: `/etc/codex/managed_config.toml` (Unix) · `~/.codex/managed_config.toml` (Windows/non-Unix) · macOS MDM `com.openai.codex` domain (`config_toml_base64`, `requirements_toml_base64` keys; highest precedence) |
| **Skills** ◆ | `.agents/skills/*/SKILL.md` — walks CWD → parent → repo root; `/skills` or `$` to invoke. Toggle via `[[skills.config]]` (`path`, `enabled`) in config.toml. Admin: `/etc/codex/skills/`; System: bundled | `~/.agents/skills/*/SKILL.md` — user-level |
| **Subagents** ◆ | `.codex/agents/*.toml`; also `agents.<name>.config_file`/`agents.<name>.description` in `config.toml`. Global settings under `[agents]`: `enabled` (default `true`), `max_concurrent_threads_per_session` (legacy alias `max_threads`), `default_subagent_model`, `default_subagent_reasoning_effort`, `interrupt_message` (default `true`) | `~/.codex/agents/*.toml` — required fields `name`, `description`, `developer_instructions` |
| **Rules** ◆ | `.codex/rules/` — loads only when the project is trusted | `~/.codex/rules/default.rules` — Starlark `prefix_rule()` syntax (`pattern`, `decision` [allow/prompt/forbidden], `justification`, `match`/`not_match`); written by TUI allow-command; validate via `codex execpolicy check` |
| **Hooks** ◆ | `.codex/hooks.json`; or inline `[hooks]` in `.codex/config.toml`; loads only from a trusted project layer. `--dangerously-bypass-hook-trust` runs hooks without persisted trust | `$CODEX_HOME/hooks.json` (`~/.codex/hooks.json` if unset) — or inline `[hooks]` table in `config.toml` (merges both if present in same layer, with a startup warning); gated by `features.hooks` (deprecated alias `codex_hooks`). System: `/etc/codex/hooks.json` (macOS/Linux) · `%ProgramData%\OpenAI\Codex\hooks.json` (Windows). Events: `SessionStart`, `SessionEnd` (main thread only), `PreToolUse`, `PermissionRequest`, `PostToolUse`, `UserPromptSubmit`, `PreModelRequest`/`PostModelRequest` (fire per attempt, including retries), `PreCompact`/`PostCompact`, `SubagentStart`/`SubagentStop`, `Interrupt` (main thread only), `Stop` |
| **MCP** ◆ | `[mcp_servers]` in `.codex/config.toml` | `[mcp_servers]` in `~/.codex/config.toml` |
| **Plugins** ◆ | Portable manifest: root `plugin.json` (`$schema`, `name`, `version`, `description`; OpenAI-specific fields nest under `extensions.com.openai`: `apps`, `hooks`, `onboardingSkill`, `interface`); bundled MCP servers in root `mcp.json`, skills in root `skills/`. Compatibility fallback: `.codex-plugin/plugin.json` — only used for OpenAI-specific settings when the root manifest has no `extensions.com.openai` object (replaces it whole, no merge); legacy packages can declare `hooks` directly inside it. Repo marketplace at `.agents/plugins/marketplace.json`, or legacy-compatible `.claude-plugin/marketplace.json`; each entry's `source.path` resolves relative to the marketplace root | `~/.agents/plugins/marketplace.json` — personal plugin marketplace catalog; installed plugins cached at `~/.codex/plugins/cache/$MARKETPLACE_NAME/$PLUGIN_NAME/$VERSION/` (`local` version for local plugins) |

**Sources:**
[AGENTS.md discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md) ·
[Skills](https://learn.chatgpt.com/docs/build-skills) ·
[Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) ·
[Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) ·
[Config reference](https://learn.chatgpt.com/docs/config-file/config-reference) ·
[Advanced config](https://learn.chatgpt.com/docs/config-file/config-advanced) ·
[Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) ·
[Hooks](https://learn.chatgpt.com/docs/hooks) ·
[Rules](https://learn.chatgpt.com/docs/agent-configuration/rules) ·
[Plugins](https://developers.openai.com/plugins/build/plugins) ·
[CLI reference](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

---

## GitHub Copilot — GitHub / Microsoft

Home: `~/.copilot/` · `~/.github/`

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ★ | `.github/copilot-instructions.md` — repository-wide. Also reads `AGENTS.md` (**treated as primary instructions**; CLI + VS Code via `chat.useAgentsMdFile`, on by default; nested: `chat.useNestedAgentsMdFiles`, experimental/off by default), `CLAUDE.md` (and `.claude/CLAUDE.md`, read by the CLI too) via `chat.useClaudeMdFile`, `GEMINI.md` at root. VS Code additionally reads `CLAUDE.local.md` (workspace) and `~/.claude/CLAUDE.md` (user home), and a project-level `.claude/rules/` folder (uses a `paths` key instead of `applyTo`). Org-wide instructions from GitHub organization settings load via `github.copilot.chat.organizationInstructions.enabled`. These settings and discovery rules apply to VS Code's Local harness; other harnesses (Claude, Codex, Agent Host) use their own rules | `$HOME/.copilot/copilot-instructions.md`, `~/.copilot/instructions/**/*.instructions.md` (CLI and VS Code); `$COPILOT_HOME` replaces `~/.copilot` for both. VS Code additionally: `~/.claude/rules`. The `chat.instructionsFilesLocations` setting (Local harness only, not deprecated but not recommended since the CLI and GitHub Copilot app don't inherit editor settings) adds extra search directories. `$COPILOT_CUSTOM_INSTRUCTIONS_DIRS` adds extra directories for `AGENTS.md` and `*.instructions.md` (CLI) |
| **Path-specific** ★ | `.github/instructions/*.instructions.md` — YAML frontmatter `applyTo:` glob; optional `excludeAgent:` key to exclude from `code-review` or `cloud-agent`; searched recursively | — |
| **Prompt files** ◆ | `.github/prompts/*.prompt.md` — invoke via `#prompt:` or `/`; public preview, subject to change; VS Code, Visual Studio, and JetBrains IDEs only — not yet supported in Copilot CLI | — |
| **Custom agents** ◆ | `.github/agents/*.agent.md` — YAML: name, description, tools, model, mcp-servers, target (`vscode`\|`github-copilot`), disable-model-invocation, user-invocable, metadata. (`handoffs`, `agents`, and `argument-hint` are VS Code Local-harness-only fields, not supported for cloud agents on GitHub.com. `hooks` is a VS Code preview field requiring the `chat.useHooks` setting and a trusted workspace; it applies to the Local harness only, not the Copilot harness or cloud agents.) `model:` can list multiple models, tried in order until one is available (CLI). `.claude/agents/` — VS Code workspace agents (Claude format). Org: `.github` or `.github-private` repo `agents/` dir; Enterprise-wide: `.github-private` repo of a designated org | `~/.copilot/agents/` — user-level agents (CLI/VS Code); `~/.github/agents/` — user-level agents (VS 2026) |
| **Skills** ★ | `.github/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`, **`.agents/skills/*/SKILL.md`** — all three discovered ¹; `gh skill` CLI (GitHub CLI ≥ 2.90.0, public preview) | `~/.copilot/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` (CLI); also `~/.claude/skills/*/SKILL.md` (VS Code only) ¹ |
| **MCP** ◆ | `.vscode/mcp.json` — VS Code project-level MCP, `servers` key (not read by Copilot CLI). Copilot CLI: `.mcp.json` (project root/cwd) and `.github/mcp.json`, `mcpServers` key or a bare top-level-keys format (no wrapper) — the CLI walks cwd → git root loading every match found, closest wins; when both files exist in the same directory, `.mcp.json` takes precedence; project files load only after folder trust, or in `copilot -p` prompt mode only when `GITHUB_COPILOT_PROMPT_MODE_WORKSPACE_MCP=true`. Cloud agent's repo-level MCP config is entered as JSON in the repo's Settings → Copilot → MCP servers page on GitHub.com — not a committed file | `~/.copilot/mcp-config.json` — CLI, `mcpServers` key (wrapper required). VS Code: user-profile `mcp.json` via "MCP: Open User Configuration" command, `servers` key |

**Sources:**
[Custom instructions (CLI)](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions) ·
[Custom instructions (VS Code)](https://code.visualstudio.com/docs/agent-customization/custom-instructions) ·
[About agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) ·
[Adding skills](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-skills) ·
[Custom agents (cloud)](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents) ·
[Custom agents (VS Code)](https://code.visualstudio.com/docs/copilot/customization/custom-agents) ·
[Custom agents config ref](https://docs.github.com/en/copilot/reference/custom-agents-configuration) ·
[Agent skills (VS Code)](https://code.visualstudio.com/docs/copilot/customization/agent-skills) ·
[VS 2026 April update](https://github.blog/changelog/2026-04-30-github-copilot-in-visual-studio-april-update/) ·
[MCP servers (CLI)](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) ·
[MCP servers (repository)](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers)

---

## Grok Build — SpaceX (formerly Cursor, Anysphere)

Home: `.cursor/` (project-centric; Agents Window desktop app, IDE, and the legacy `cursor-agent` CLI) · `~/.grok/` (Terminal UI, the `grok` command; override with `GROK_HOME`)

> **Rebrand:** SpaceX's Anysphere acquisition folded Cursor into the Grok product line as **Grok Build**. The Agents Window (desktop app/IDE) keeps the `.cursor/` paths and config documented below. A separate **Terminal UI** surface runs as the `grok` command with its own `~/.grok/` home, `config.toml`, and `.grok/` project paths, noted inline where it diverges.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ★ | `<repo>/AGENTS.md` — root level and subdirectories; plain-markdown alternative to `.cursor/rules`. Legacy: `.cursorrules` (deprecated but still functional — use `.cursor/rules/`) | User Rules (Customize → Rules) — plain text; always applied. The "Customize" page centrally manages plugins/rules/skills/MCP/subagents/commands/hooks at user/team/workspace scope. `CURSOR_CONFIG_DIR` env var overrides the Agents Window CLI config dir |
| **Rules** ★ | `.cursor/rules/*.mdc` — YAML frontmatter: `alwaysApply`, `description`, `globs`. 4 modes: Always Apply, Apply Intelligently, Apply to Specific Files, Apply Manually. (`.md` files in this directory are ignored; use `.mdc`.) Subdirectory grouping supported. Rules are not imported standalone from GitHub; package them in a plugin (repo needs a `.cursor-plugin/marketplace.json`) and install via Customize → "From GitHub Repository" (or a team marketplace) | — |
| **Config (Terminal UI)** ◆ | `.grok/config.toml` — contributes only `[mcp_servers]`, `[plugins]`, and `[permission]`; other sections belong in the user config. Sandbox profiles: `.grok/sandbox.toml` | `~/.grok/config.toml` or `$GROK_HOME/config.toml` (Windows: `%USERPROFILE%\.grok\config.toml`) — full settings including custom models, tools/sandbox, session/CLI, UI, and skills sections; `grok inspect` shows what loaded. Sandbox profiles: `~/.grok/sandbox.toml` |
| **Commands** ◆ | `.cursor/commands/*.md` — invoke via `/`; filename becomes command name. `/migrate-to-skills` converts "Apply Intelligently" rules and slash commands into skills | `~/.cursor/commands/*.md` — user-global, all projects |
| **Skills** ◆ | `.cursor/skills/*/SKILL.md`, `.agents/skills/*/SKILL.md` — primary (Agents Window); `.claude/skills/*/SKILL.md`, `.codex/skills/*/SKILL.md` — compat ² — agentskills.io; loaded on demand. SKILL.md: `paths` field scopes activation by glob (`globs` is a legacy alias). Terminal UI: `.grok/skills/*/SKILL.md`, plugin-provided skills, and paths added via `[skills] paths` in `config.toml` | `~/.cursor/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` — primary; `~/.claude/skills/*/SKILL.md`, `~/.codex/skills/*/SKILL.md` — compat ². Terminal UI: `~/.grok/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` (the one path both surfaces read). Only `~/.cursor/skills/` syncs to Cloud Agents |
| **Subagents** ◆ | Markdown+YAML files in `.cursor/agents/` (primary; read by the Agents Window, the legacy `cursor-agent` CLI, and Cloud Agents); compat: `.claude/agents/`, and `.grok/agents/` (read by the Terminal UI's `grok` command; for Agents Window, only loaded when "Include Third-Party Plugins, Skills, and Other Configs" is enabled); `.cursor/` takes precedence over `.claude/` or `.grok/` on name conflict. Fields: `name`, `description`, `model` (default `inherit`), `readonly`, `is_background`. Background agents write output to `~/.cursor/subagents/`. `.cursor/worktrees.json` — setup commands, read by the Agents Window, IDE, and Terminal UI alike; searched in the worktree path first, then the project root. The legacy `cursor-agent` CLI and hosted Cloud Agents don't read user-level (home-folder) subagents, so commit project subagents | `~/.cursor/agents/*.md` — Agents Window, all projects, and self-hosted workers (from the worker's home folder); compat: `~/.claude/agents/`, `~/.grok/agents/` (Agents Window only, gated the same way). Terminal UI: `~/.grok/agents/` |
| **Hooks** ◆ | `.cursor/hooks.json`; hook scripts in `.cursor/hooks/` — camelCase event names: `preToolUse`/`postToolUse`/`postToolUseFailure`/`beforeShellExecution`/`afterShellExecution`/`beforeMCPExecution`/`afterMCPExecution`/`beforeReadFile`/`afterFileEdit`/`beforeSubmitPrompt`/`afterAgentResponse`/`afterAgentThought`/`preCompact`/`stop`/`sessionStart`/`sessionEnd`/`subagentStart`/`subagentStop`, plus Tab inline-completion hooks `beforeTabFileRead`/`afterTabFileEdit` and app-lifecycle hook `workspaceOpen` (same config files); `loop_limit` defaults to 5 (applies to `stop`/`subagentStop`); `failClosed` boolean (default `false`) blocks action on hook failure; supports `type: "prompt"` (LLM-evaluated condition, unsupported in cloud agents); not identical to Claude Code's hooks format. Priority: Enterprise → Team → Project → User, then plugin hooks; responses merge, `deny` beats `ask` beats `allow`. Terminal UI uses separate JSON files under `.grok/hooks/`, not interchangeable with Agents Window hooks | `~/.cursor/hooks.json`; hook scripts in `~/.cursor/hooks/`; Enterprise: `/Library/Application Support/Cursor/hooks.json` (macOS) · `/etc/cursor/hooks.json` (Linux) · `C:\ProgramData\Cursor\hooks.json` (Windows). Terminal UI: `~/.grok/hooks/` |
| **MCP** ◆ | `.cursor/mcp.json` — `mcpServers` key; supports local, remote, remote+OAuth; also read by the Terminal UI, which otherwise defines servers under `[mcp_servers]` in `.grok/config.toml` | `~/.cursor/mcp.json`; not read by hosted Cloud Agents, which use servers configured at cursor.com/agents instead. Terminal UI: `[mcp_servers]` in `~/.grok/config.toml` |
| **Team Rules** ◆ | *(same)* | Managed from the Grok Dashboard (Team/Enterprise); pushed to members. Precedence: Team → Project → User |

**Sources:**
[Grok Build docs (Agents Window)](https://docs.grok.com/build/agents-window) ·
[Rules](https://docs.grok.com/build/agents-window/rules) ·
[Agent skills](https://docs.grok.com/build/agents-window/skills) ·
[Hooks](https://docs.grok.com/build/agents-window/hooks) ·
[MCP](https://docs.grok.com/build/agents-window/mcp) ·
[Worktrees](https://docs.grok.com/build/agents-window/configuration/worktrees) ·
[Subagents](https://docs.grok.com/build/agents-window/subagents) ·
[Terminal UI overview](https://docs.grok.com/build/overview) ·
[Terminal UI settings reference](https://docs.grok.com/build/settings/reference) ·
[Terminal UI skills, plugins & marketplaces](https://docs.grok.com/build/features/skills-plugins-marketplaces) ·
[Terminal UI MCP servers](https://docs.grok.com/build/features/mcp-servers) ·
[Terminal UI worktrees](https://docs.grok.com/build/features/worktrees)

---

## Mistral Vibe — Mistral AI

Home: `~/.vibe/` (`$VIBE_HOME`)

> **Note:** The CLI is Python-based (3.12+, installed via `uv`) and opens a Textual terminal interface from the project root. `session_logging.generate_titles` (default on) controls auto-generated session titles. Other config.toml keys: `vision_model`, `[utility_models]`. `~/.vibe/.env` is created with `0600` permissions. Custom Python tools under `~/.vibe/tools/` or `.vibe/tools/` no longer load; convert them to skills instead.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `<repo>/AGENTS.md` — every `AGENTS.md` from cwd up to the trusted folder's root loads together; the file closest to cwd wins on conflicting instructions. Subdirectory `AGENTS.md` files load lazily when the CLI reads a file there. Nothing project-level loads outside a trusted folder | `~/.vibe/AGENTS.md` (or `$VIBE_HOME/AGENTS.md`) — user-level instruction file; loads even in an untrusted folder, alongside any project-level files that are trusted |
| **Config** ◆ | `.vibe/config.toml` — closest one found walking up from the working directory (not past `$HOME`); loads only when the folder is trusted; merges with and overrides matching keys from the user config | `~/.vibe/config.toml`, plus read-only fragments in `~/.vibe/config.d/*.toml` merged beneath it in filename order (no project-level `config.d/`). Managed, read-only, deployed via MDM to a system directory — `/Library/Application Support/MistralVibe/managed_config.toml` (macOS) · `/etc/mistral-vibe/managed_config.toml` (Linux) · `%ProgramData%\MistralVibe\managed_config.toml` (Windows); loads even in untrusted folders. Precedence, highest first: cloud admin config (Admin Panel), local managed config (`managed_config.toml`), active approval policy, active agent settings, CLI flags/`/config` session changes, `VIBE_<KEY>` env vars, project config, user config, user config fragments |
| **System prompts** ◆ | `.vibe/prompts/*.md` | `~/.vibe/prompts/*.md` — set `system_prompt_id` in config.toml; `compaction_prompt_id` selects custom compaction prompts resolved from `~/.vibe/prompts/` or `.vibe/prompts/` |
| **Skills** ◆ | `.vibe/skills/*/SKILL.md`, **`.agents/skills/*/SKILL.md`** (trusted folders only) | `~/.vibe/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` — agentskills.io; invoke via `/`. Custom paths via `skill_paths` in config.toml, plus `enabled_skills`/`disabled_skills` (exact names, globs, or `re:`-prefixed regex). Discovery order: `skill_paths` → project (`.vibe/skills/`, `.agents/skills/`) → user (`~/.vibe/skills/`, `~/.agents/skills/`). Plugin-bundled skills get a namespace prefix such as `/vibe:skill-creator` |
| **Agents** ◆ | `.vibe/agents/*.toml` — subagents: `agent_type = "subagent"`; user-facing selectable agents: `agent_type = "agent"` (default), chosen with `vibe --agent <name>` or `/agent <name>`. Agent files can't set approval behavior: `safety`, `bypass_tool_permissions`, `permission = "always"`, and tool allowlists are rejected as config issues there; use the separate approval-policy system instead. `enabled_tools`/`disabled_tools` restrict a subagent to named built-in tools only (no MCP, connector, or plugin tools) | `~/.vibe/agents/*.toml` — `display_name`; only a user-level agent file may override the active approval policy (e.g. an `ask.toml`) — the same file in a project's `.vibe/agents/` is ignored for that purpose and reported as a config issue |
| **Approval policy** ◆ | — | `default_approval_policy` in `config.toml`: `ask`, `accept-edits` (default, auto-approves file edits but still asks for shell commands and other sensitive tools), `smart-approve` (classifier approves calls it judges safe), `auto-approve` (no prompts, including shell commands). Change per session with `--approval-policy <name>`, `--auto-approve`/`--yolo`, or `Shift+Tab` in interactive mode. `enable_auto_approve = false` (admin) makes Vibe ignore `--auto-approve`/`--yolo`. Per-tool: `[tools.<name>]` `permission = "always"\|"ask"\|"never"`, plus `enabled_tools`/`disabled_tools`, bash `allowlist`/`denylist` (replace the defaults) and `allowlist_extra` (adds to them), `outside_workdir = "ask"\|"deny"`. The input box's top border names the active policy, and the agent name when it isn't `default` |
| **API keys** ◆ | — | `~/.vibe/.env` — auto-loaded; env vars (e.g. `MISTRAL_API_KEY`) take precedence |
| **Hooks** ◆ | `.vibe/hooks.toml` — loads first, only when the folder is trusted; a hook `name` shared with `~/.vibe/hooks.toml` wins over the user-level entry | `~/.vibe/hooks.toml` — loads regardless of trust. `type` values: `pre_tool`, `post_tool`, `pre_agent`, `pre_llm`, `post_llm`, `post_agent`, `notification`, `session_start`, `session_end`. Per event, hooks run in order: project `hooks.toml`, project plugins, user `hooks.toml`, user plugins. Subagents inherit the parent's hook configuration |
| **Trust / misc** ◆ | — | `~/.vibe/trusted_folders.toml` — trust management (e.g. `trusted = ["~/projects", ...]`); `--trust` CLI flag grants session-only (non-persistent) trust. `~/.vibe/logs/` — session logs (○ sources disagree: official docs list only `logs/`; community/reverse-engineered sources variously claim a sibling `~/.vibe/sessions/` dir or `~/.vibe/logs/session(s)/`, configurable via `[session_logging] save_dir` — unresolved) |

**Sources:**
[Configuration](https://docs.mistral.ai/vibe/code/cli/configuration) ·
[Agents](https://docs.mistral.ai/vibe/code/cli/agents) ·
[Skills reference](https://docs.mistral.ai/vibe/code/cli/skills) ·
[Hooks](https://docs.mistral.ai/vibe/code/cli/hooks) ·
[Safety, approvals, and permissions](https://docs.mistral.ai/vibe/code/safety-approvals-permissions) ·
[GitHub: mistralai/mistral-vibe](https://github.com/mistralai/mistral-vibe) ·
[PyPI: mistral-vibe](https://pypi.org/project/mistral-vibe/) ·
[Vibe 2.0 announcement](https://mistral.ai/news/mistral-vibe-2-0) ·
[Remote agents + Medium 3.5](https://mistral.ai/news/vibe-remote-agents-mistral-medium-3-5)

---

## OpenCode — Anomaly (open source)

Home: `~/.config/opencode/`

> **Repository:** `anomalyco/opencode`.
>
> **Version:** OpenCode 2.0 ("V2") is the current default release; the table below documents it. V1 continues as a maintained legacy line, with its own docs tree at [opencode.ai/v1/docs/](https://opencode.ai/v1/docs/); `docs.opencode.ai` redirects there. V2 reads config, `AGENTS.md`/`CLAUDE.md`, and skills from the same locations as V1. It consolidates `tui.json`/`tui.jsonc` into one global `~/.config/opencode/cli.json`, owned by the terminal client only (the background service doesn't load it); if `cli.json` is absent, the first V2 terminal startup migrates supported global `tui.json` settings automatically, and project-local client config is no longer supported since V2 client config is global-only. V2's `opencode.json` precedence and agent frontmatter differ from V1 (see **Config** and **Agents** rows). V2 still discovers V1's `agent/`, `agents/`, `mode/`, `modes/` agent directories and `command/`, `commands/` command directories for compatibility, and prefers `.opencode/plugins/` for plugins while still discovering `.opencode/plugin/`.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `<repo>/AGENTS.md`, falling back to `CLAUDE.md` only when no `AGENTS.md` exists in that directory — walks from the workspace up to the project root (or toward `$HOME` for a workspace outside any project); the first matching file in each category wins; nested `AGENTS.md`/`CLAUDE.md` load as the agent reads or lists that subdirectory. `OPENCODE_DISABLE_PROJECT_CONFIG=1` skips project-level discovery and keeps only the global file. Extra via `opencode.json` `instructions: […]`; supports remote URLs + globs (5s fetch timeout), loaded after discovered `AGENTS.md` files | `~/.config/opencode/AGENTS.md`, falling back to `~/.claude/CLAUDE.md` only when no global `AGENTS.md` exists. Disable Claude compat with `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT`/`OPENCODE_DISABLE_CLAUDE_CODE` ³ |
| **Config** ★ | `<repo>/opencode.json`, or `opencode.json(c)` inside an `.opencode/` directory — discovered from cwd up to the filesystem root; a package-level file (closer to cwd, e.g. `packages/web/opencode.json`) overrides a repository-level file (farther up), and every discovered `.opencode/` config overrides every direct `opencode.json`. Non-conflicting keys merge; `policies` evaluate project-before-global (the reverse order) | `~/.config/opencode/opencode.json` (or `.jsonc`) — lowest-precedence file config. TUI/terminal-client settings: `~/.config/opencode/cli.json`. System/managed (overrides all file-level config, including project): `/etc/opencode/` (Linux) · `/Library/Application Support/opencode/` (macOS) · `%ProgramData%\opencode` (Windows); also loads `agents/`/`commands/`/`skills/`/`plugins/` for every user. macOS MDM (`ai.opencode.managed` domain, highest precedence, not user-overridable): `/Library/Managed Preferences/<user>/ai.opencode.managed.plist`, `/Library/Managed Preferences/ai.opencode.managed.plist`; a user-specific profile replaces the machine-wide one. Config values support `{env:VAR}` and `{file:path}` interpolation |
| **Commands** ★ | `.opencode/commands/*.md` — filename becomes command name; legacy singular `.opencode/command/` also discovered | `~/.config/opencode/commands/*.md` — invoke via `/` in the TUI |
| **Skills** ★ | `.opencode/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`, **`.agents/skills/*/SKILL.md`** — walks cwd→git root; directory form recommended, flat `.md` files also work but don't get a neighboring file list. Claude compat discovery gated by `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS` / `OPENCODE_DISABLE_CLAUDE_CODE` | `~/.config/opencode/skills/*/SKILL.md`, `~/.claude/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` |
| **Modes** ○ | *(legacy)* `.opencode/modes/*.md` — same | *(legacy)* `~/.config/opencode/modes/*.md` — superseded by the Agents row's `mode` field (`primary`\|`subagent`\|`all`); may still load for backward compatibility |
| **Agents** ★ | `.opencode/agents/*.md` — primary (Tab) or subagent (@ invoke); a nested path becomes a namespaced ID, e.g. `.opencode/agents/team/reviewer.md` → `team/reviewer` | `~/.config/opencode/agents/*.md` — YAML: `description`, `model` (`provider/model#variant`), `mode` (`primary`\|`subagent`\|`all`, defaults to `primary`), `permissions` (ordered list of `{action, resource, effect}` rules, last match wins), `color`, `steps`, `hidden`, `disabled`. Markdown body is the agent's system prompt. Legacy V1 fields `permission`, `temperature`, `top_p`, `tools`, `disable`, `prompt`, `maxSteps` are deprecated |

**Sources:**
[Rules (AGENTS.md)](https://opencode.ai/docs/rules/) ·
[Agent Skills](https://opencode.ai/docs/skills/) ·
[Agents](https://opencode.ai/docs/agents/) ·
[Config](https://opencode.ai/docs/config/) ·
[Commands](https://opencode.ai/docs/commands/) ·
[Getting started](https://opencode.ai/docs/)

---

## Pi — earendil-works (open source)

Home: `~/.pi/` (agent config under `~/.pi/agent/`)

> **Philosophy:** Pi is a minimal terminal harness — "primitives, not features." It ships **no built-in subagents or plan mode**; those are added as TypeScript extensions. MCP is built in (servers come from `mcp.json`, global or per-trusted-project). Distributed on npm as `@earendil-works/pi-coding-agent` (repo `earendil-works/pi`).

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `<repo>/AGENTS.md` — loaded from the working directory and its parent directories at startup; also accepts `AGENTS.MD`, `CLAUDE.md`, `CLAUDE.MD`; an `AGENTS.override.md` in a directory loads instead of that directory's AGENTS.md/CLAUDE.md (other directories' context files still concatenate normally); discovery doesn't require project trust | `~/.pi/agent/AGENTS.md` (or `$PI_CODING_AGENT_DIR/AGENTS.md`) — also reads `CLAUDE.md`; all discovered files concatenated |
| **System prompt** ◆ | `.pi/SYSTEM.md` (replace), `.pi/APPEND_SYSTEM.md` (append) — per-project; a trusted project file takes precedence over the same-named agent-directory file rather than combining with it | `~/.pi/agent/SYSTEM.md` (replace), `~/.pi/agent/APPEND_SYSTEM.md` (append) |
| **Settings** ◆ | `.pi/settings.json` — resource lists (`packages`, `extensions`, `skills`, `prompts`, `themes`) combine with the global file's; `defaultTools` entries of only `+name`/`-name` modify the user selection, a plain-name list replaces it; paths in project settings resolve from the project's `.pi` directory | `~/.pi/agent/settings.json` — `defaultTools` (default `read`, `bash`, `edit`, `write`; paths resolve from the agent directory) and `defaultProjectTrust` (`ask`/`never`/`always`, default `ask`; agent-directory-only, used as the trust fallback for non-interactive modes `-p`/`--mode json`/`--mode rpc`); `httpProxy` and `selfUpdateCommand` can only be set here, not in project settings; `~/.pi/agent/keybindings.json` — keyboard shortcuts; `~/.pi/agent/trust.json` — saved project trust decisions |
| **Skills** ◆ | `.pi/skills/`, **`.agents/skills/*/SKILL.md`** — walks cwd→git root; `/skill:<name>` to invoke (text after the name is appended as a user request). Skill name need not match directory; `disable-model-invocation: true` in frontmatter restricts a skill to explicit `/skill:name` invocation only | `~/.pi/agent/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` — bare root `.md` files count as skills in `~/.pi/agent/skills/` and `.pi/skills/` only (not in `.agents/skills/` locations); `settings.json` `skills: []` can add other paths (e.g. `~/.claude/skills`); `enableSkillCommands` setting toggles whether skill commands appear in interactive command discovery |
| **Prompt templates** ◆ | `.pi/prompts/*.md` | `~/.pi/agent/prompts/*.md` → `/<name>` |
| **Models** ◆ | — | `~/.pi/agent/models.json` — custom providers (Ollama, vLLM, LM Studio, proxies) |
| **Extensions** ◆ | `.pi/extensions/` — auto-discovered | `~/.pi/agent/extensions/*.ts` — TypeScript modules; how subagents, hooks, plan mode etc. are added |
| **MCP** ◆ | `.pi/mcp.json` — project-level override for user-level MCP servers | `~/.pi/agent/mcp.json` — global, or per-project once trusted |
| **Subagents / plan mode** ○ | *(same)* | Not built in — provided via extensions |
| **Packages** ◆ | *(same)* | npm/git bundles declared via a `pi` key in `package.json` (`extensions`, `skills`, `prompts`, `themes`) |

**Sources:**
[Pi home](https://pi.dev/) ·
[Docs: Configuration](https://docs.earendil.com/pi/latest/configuration) ·
[Docs: Skills](https://docs.earendil.com/pi/latest/skills) ·
[README](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/README.md) ·
[npm: @earendil-works/pi-coding-agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent)

---

## Aider — open source

Home: no dedicated directory for user-editable config (`~/.aider.conf.yml`, `.env` sit directly in the home dir), but `~/.aider/` holds non-config state — `oauth-keys.env`, `caches/` (model pricing/context-window cache), `analytics.json` (opt-in anonymous analytics)

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / conventions** ◆ | Convention files such as `CONVENTIONS.md`, loaded with `/read` or `--read`; persist via `read:` in the repo's `.aider.conf.yml` | Any file passed with `--read`; persist it via `read:` in `~/.aider.conf.yml` |
| **Config** ◆ | `<git-root>/.aider.conf.yml`, `<cwd>/.aider.conf.yml`; `.env` follows the same three-location search order as `.aider.conf.yml` (home → git root → cwd, last-loaded wins), or override with `--env-file`. CLI flags override file settings | `~/.aider.conf.yml`; environment variables `AIDER_*`; optional `.env` |
| **Model config** ◆ | Same keys can point to repo-local files | Paths selected by `model-settings-file` and `model-metadata-file`; commonly `.aider.model.settings.yml` and `.aider.model.metadata.json` |
| **History** ◆ | `.aider.chat.history.md` and `.aider.input.history` by default; filenames are configurable | — |
| **Skills / subagents / MCP** ◆ | *(same)* | No native Agent Skills, subagent-definition, or MCP configuration convention documented |

**Sources:**
[Configuration](https://aider.chat/docs/config.html) ·
[YAML config reference](https://aider.chat/docs/config/aider_conf.html) ·
[Coding conventions](https://aider.chat/docs/usage/conventions.html)

---

## Amp — ampcode.com

Home: `~/.config/amp/` · command: `amp`

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `AGENTS.md` in the cwd (or editor workspace roots) and every parent directory up to `$HOME`, always included; subtree `AGENTS.md` files load when a file in that subtree is read. Without `AGENTS.md` in a directory, Amp falls back to `AGENT.md` or `CLAUDE.md`. Also loads `.claude/rules/` from the workspace root. `AMP_IGNORE_GUIDANCE_FILES` (colon-delimited globs, `*` disables all) skips files | `~/.config/amp/AGENTS.md` and `~/.config/AGENTS.md`, both always included. Managed system file: `/etc/ampcode/AGENTS.md` (Linux), `/Library/Application Support/ampcode/AGENTS.md` (macOS), `%ProgramData%\ampcode\AGENTS.md` (Windows). Admins can also set a workspace-wide Global AGENTS.md from the team dashboard; it loads before personal and repository guidance, applies to Claude Code agent threads too, and doesn't apply to subagents, Puck, or raw custom agents |
| **Settings** ◆ | `.amp/settings.json` or `.amp/settings.jsonc`, nearest one found searching up from the cwd to the repo root; overrides user settings | `~/.config/amp/settings.json` or `.jsonc` (Windows `%USERPROFILE%\.config\amp\`); `--settings-file <path>` points to another file. Managed: `/etc/ampcode/managed-settings.json` (Linux), `/Library/Application Support/ampcode/managed-settings.json` (macOS), `%ProgramData%\ampcode\managed-settings.json` (Windows); the local managed file beats the workspace-level Managed Settings JSON |
| **Skills** ◆ | `.agents/skills/` then `.claude/skills/` (Claude-compatible) in the project and each parent directory, searched recursively up to 5 levels deep; `SKILL.md` frontmatter `name` and `description`. Checked after the three global directories in the Global column, but before `~/.claude/skills/` and the rest of that chain | Full lookup order, first match on `name` wins: `~/.config/agents/skills/` (where `amp skill add --global` installs), `~/.agents/skills/`, `~/.config/amp/skills/`, then the project chain at left, then `~/.claude/skills/`, then `~/.claude/plugins/cache/`, then `amp.skills.path` entries, then the personal skills repository, then the active workspace skills repository, then official Amp skills. `amp.skills.disableClaudeCodeSkills` skips the Claude-compatible locations; `amp.skills.disableGlobalAgentsSkills` skips `~/.config/agents/skills/` and `~/.agents/skills/`. Plugin-registered skills are namespaced `<plugin-name>:<skill-name>` |
| **Subagents / hooks** ◆ | No file-based definitions. Plugins define subagents with `amp.createAgent({...})` and hooks with `amp.on(...)` (events `session.start`, `tool.call`, `tool.result`, `agent.start`, `agent.end`, `changes.prompt`) | *(same)* |
| **Commands** ◆ | Custom commands are removed. Move `.agents/commands/x.md` to `.agents/skills/x/SKILL.md` | Move `~/.config/amp/commands` to `~/.config/agents/skills` |
| **MCP** ◆ | `amp.mcpServers` in `.amp/settings.json`. Servers need approval (`amp mcp approve <name>`, `amp mcp doctor`). A `mcp.json` can be bundled inside a skill. `amp.mcpPermissions` (first match wins) allows or rejects servers | `amp.mcpServers` in `~/.config/amp/settings.json`, no approval needed. Precedence by server name: `--mcp-config` flag, workspace, user, skills |
| **Plugins** ◆ | `.amp/plugins/`: a `.ts` or `.js` file, or `<name>/index.ts` (`index.ts` wins if both exist). A single-file plugin has no sibling folder for a skill directory, so it can only register one by generating it at runtime under `amp.system.cacheDirectory` and passing the path to `registerSkill`. `amp plugins add <url> --target workspace` installs here; without that flag it installs for all projects. Precedence on a name clash: project, system, personal, then workspace | `$XDG_CONFIG_HOME/amp/plugins/` or `~/.config/amp/plugins/` (Windows `%USERPROFILE%\.config\amp\plugins\`) |

**Sources:**
[Manual](https://ampcode.com/manual) ·
[AGENTS.md](https://ampcode.com/docs/customize/agents-md) ·
[CLI settings](https://ampcode.com/docs/cli/settings) ·
[Skills](https://ampcode.com/docs/customize/skills) ·
[Plugins](https://ampcode.com/docs/customize/plugins) ·
[Global plugins and skills](https://ampcode.com/docs/customize/global-plugins-and-skills) ·
[MCP](https://ampcode.com/docs/customize/mcp) ·
[Plugin API](https://ampcode.com/docs/plugin-api)

---

## Antigravity CLI — Google

Home: `~/.gemini/antigravity-cli/` (CLI state) · `~/.gemini/config/` (shared with Antigravity 2.0 and the IDE) · command: `agy`

> **Relation to Gemini CLI:** Antigravity CLI replaces Gemini CLI for individual users. `agy plugin import gemini` converts Gemini extensions to plugins, and legacy commands become skills. Workspace skills in `.gemini/skills/` must be moved to `.agents/skills/` by hand.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `AGENTS.md` or `GEMINI.md` in any directory, and `.agents/AGENTS.md` or `.agents/GEMINI.md`; read from the file's folder up to the workspace root. No frontmatter | `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`, `~/.gemini/config/GEMINI.md` or `~/.gemini/config/AGENTS.md`. Always active, no frontmatter |
| **Rules** ◆ | `.agents/rules/*.md` (legacy `.agent/rules/`); only direct children are scanned unless registered in `.agents/rules.json`, which also supports `inherits` (other `rules.json` manifests to inherit from) and `entries` (directories to load, with `exclude`/`include_only`). YAML frontmatter is required: `trigger` (`always_on`, `model_decision`, or `glob` — the CLI doesn't support `manual`, which applies only to `@` mentions), plus `description` (required for `model_decision`) or `globs` (required for `glob`, singular `glob` key also accepted). Files are truncated past 24,000 bytes, measured after `@[label](path)` includes expand | `~/.gemini/config/rules/*.md`, or `~/.gemini/config/rules.json` to share rules across all projects. Global and `always_on` rules share a 20,000-token budget. Plugin-bundled rules under `~/.gemini/config/plugins/<plugin>/rules/` activate automatically |
| **Settings** ◆ | Not documented as a file; project settings are edited in the Settings UI | `~/.gemini/antigravity-cli/settings.json` (only non-default values are written), `~/.gemini/antigravity-cli/keybindings.json`. Command-line flags such as `--sandbox` override saved values for the session |
| **Skills** ◆ | `.agents/skills/*/SKILL.md` (legacy `.agent/skills/`); the CLI also scans `.agents/skills/` in each parent folder up to the repository root. Each skill becomes a slash command. Frontmatter: `description` (required), `name` (defaults to the folder name) | `~/.gemini/config/skills/*/SKILL.md` (shared with Antigravity 2.0 and the IDE), plus CLI-only `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/`, and `~/.agents/skills/` (not read by the IDE) |
| **Subagents** ◆ | `.agents/agents/<name>.md` or `.agents/agents/<name>/agent.md`. Markdown with YAML frontmatter: `name`, `description` (both required), `tools`, `mainAgent`, `subagent`, `model` (`inherit`, `flash`, `pro`), `commandExecutionPolicy`, `mcpServers`, `skills`, `plugins`. Nesting is limited to 10 levels. `/agents` opens the agent manager | `~/.gemini/config/agents/<name>.md` or `~/.gemini/config/agents/<name>/agent.md` |
| **Hooks** ◆ | `.agents/hooks.json` at the project/workspace root. Events `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop` (only `PreToolUse`/`PostToolUse` use a `matcher` regex over tool names); handler fields `command` (required), `type` (only `"command"`, default), `timeout` (default 30s), `enabled` (default `true`). `/hooks` lists loaded hooks | `~/.gemini/config/hooks.json`. A plugin can also bundle a `hooks.json` (CLI only). Hooks are not read from `~/.gemini/antigravity-cli/settings.json` |
| **MCP** ◆ | `.agents/mcp_config.json` | `~/.gemini/config/mcp_config.json`. `mcpServers` key; local `stdio` servers use `command`; remote servers use `serverUrl` (`url` is accepted as an alias; `httpUrl` is not supported — remote servers must use Streamable HTTP, not legacy HTTP+SSE); optional `args`, `env`, `cwd`, `headers`, `authProviderType` (`google_credentials`), `oauth`, `disabled`, `enabledTools`/`disabledTools`, `tools` (per-tool `eager`/`background`), `timeoutSeconds` |
| **Plugins** ◆ | `.agents/plugins/<name>/` — active only in that workspace | `~/.gemini/config/plugins/<name>/`, active across all workspaces; CLI installs stage here too. A plugin has a `plugin.json` or `.antigravity-plugin/plugin.json` (`name`, `displayName`, `version`, `description`, `logo`, `suggestedPrompts`) and can bundle skills, MCP servers, custom agents/subagents, rules, and lifecycle hooks. Manage with `agy plugin install\|list\|enable\|disable\|uninstall\|validate\|import [gemini\|claude]` or `/plugin` (alias `/plugins`) |

**Sources:**
[CLI migration from Gemini CLI](https://antigravity.google/docs/cli/gcli-migration/) ·
[Rules](https://antigravity.google/docs/rules/) ·
[Skills](https://antigravity.google/docs/skills/) ·
[Subagents](https://antigravity.google/docs/subagents/) ·
[Custom agents in the CLI](https://antigravity.google/docs/cli/commands/agents/) ·
[Hooks](https://antigravity.google/docs/hooks/) ·
[MCP](https://antigravity.google/docs/mcp/) ·
[Plugins](https://antigravity.google/docs/plugins/) ·
[CLI settings](https://antigravity.google/docs/settings?tab=cli)

---

## Augment Code — Augment

Home: `~/.augment/` · CLI command: `auggie`

> **Ownership:** Harness has agreed to acquire select Augment Code assets — Cosmos, the Auggie CLI, and the Code Context Engine. At the time of writing, `docs.augmentcode.com` and the `auggie` CLI configuration below are unchanged and still live under the Augment domain.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / rules** ◆ | Load order: `--rule <file-or-dir>` flag (repeatable, always applies in addition to discovery), then `.augment/rules/**/*.md` and `.mdc` (workspace root only, searched recursively), then `AGENTS.md` if present in a directory else `CLAUDE.md` — discovered hierarchically from the edited file's directory up to the workspace root (sibling directories aren't loaded), then `.augment-guidelines`. `--no-rules` disables discovery; `/rules` shows what loaded. Rule frontmatter `type`: `always_apply` (default), `agent_requested` (needs `description`), `manual` (referenced as `$rule-name` in a message; subfolder rules use the folder path like `$frontend/react`, names with spaces are quoted) | `~/.augment/rules/**/*.md` and `.mdc`, always treated as `always_apply` (frontmatter ignored); IDE: `~/.augment/user-guidelines.md` (VS Code only). Limits: user guidelines 24,576 characters, workspace guidelines plus rules 49,512 |
| **Settings** ◆ | `.augment/settings.json` (committed, `--project`) and `.augment/settings.local.json` (personal, auto-gitignored, `--local`). JSONC allowed; restart after manual edits | `~/.augment/settings.json` (default write target). Managed, highest precedence and read-only: `/etc/augment/settings.json` (macOS/Linux), `C:\ProgramData\augment\settings.json` (Windows). Order: managed, local, project, user. Objects and lists combine; MCP and plugin entries replace by name; permission rules concatenate with first match winning |
| **Skills** ◆ | `.augment/skills/`, `.claude/skills/`, `.agents/skills/` (checked together in cwd and parents up to the git root) — `<name>/SKILL.md`; `name` must match the directory. `--skill <path>` flag or the `skills` array in `settings.json` adds other paths; `--no-skills` disables discovery | `~/.augment/skills/`, `~/.claude/skills/`, `~/.agents/skills/`. Precedence, highest first: `~/.augment/skills/`, project `.augment/skills/`, `~/.claude/skills/`, `~/.agents/skills/`, then the project `.claude/skills/`/`.agents/skills/` group |
| **Subagents** ◆ | `.augment/agents/*.md` — overrides a user agent of the same name. Frontmatter `name` (defaults to filename), `description`, `color`, `model`, `thinking` (reasoning effort), `tools` (allowlist), `disabled_tools` (denylist, wins over `tools`), `max_turns`, `replace_system_prompt`, `skills`, `disable_skills`, `disable_rules`, `isolation: worktree`, `run_in_background`, `enabled: false` (disables without deleting) | `~/.augment/agents/*.md` |
| **Commands** ◆ | `.augment/commands/`, `.claude/commands/`, `.agents/commands/` — Markdown with `description`, `argument-hint`, `model` frontmatter; subdirectories become namespaces (`frontend/component.md` is `/frontend:component`) | `~/.augment/commands/`, `~/.claude/commands/`, `~/.agents/commands/`. Same-name conflicts between user and workspace are unsupported |
| **Hooks** ◆ | `hooks` key in the settings files above (all matching hooks across files run; plugins can add hooks via `hooks/hooks.json`). Events `PreToolUse`, `PostToolUse` (only `PreToolUse` can block a tool), `Stop`, `SessionStart`, `SessionEnd`, `PromptSubmit`, `Notification`; handler `type` currently `command` only; fields `matcher` (regex, defaults to `.*` for Pre/PostToolUse; MCP tools use `mcp:` prefix), `args`, `timeout` (ms, default 60000), `metadata` | `hooks` key in `~/.augment/settings.json` |
| **MCP** ◆ | `mcpServers` key in the project settings files; `auggie mcp add\|add-json\|list\|remove`; `--mcp-config` overrides. Stdio servers use `command`/`args`/`env`, HTTP/SSE servers use `type`/`url`/`headers` | `mcpServers` in `~/.augment/settings.json`. The IDE configures servers in its Settings Panel with the same schema; the on-disk path is not documented |
| **Plugins** ◆ | `.augment-plugin/plugin.json` (`.claude-plugin/` also works); marketplace file `.augment-plugin/marketplace.json`. A plugin can bundle `commands/`, `agents/`, `rules/`, `skills/`, `hooks/hooks.json` and MCP servers. Settings keys `enabledPlugins`, `recommendedMarketplaces` | `enabledPlugins` and `autoUpdateMarketplaces` in `~/.augment/settings.json`; install directory not documented |

**Sources:**
[Rules (CLI)](https://docs.augmentcode.com/cli/rules.md) ·
[Guidelines (IDE)](https://docs.augmentcode.com/setup-augment/guidelines.md) ·
[CLI configuration](https://docs.augmentcode.com/cli/config) ·
[Hooks](https://docs.augmentcode.com/cli/hooks) ·
[Skills (CLI)](https://docs.augmentcode.com/cli/skills.md) ·
[Skills (IDE)](https://docs.augmentcode.com/using-augment/skills) ·
[Custom commands](https://docs.augmentcode.com/cli/custom-commands.md) ·
[Subagents](https://docs.augmentcode.com/cli/subagents.md) ·
[Plugins](https://docs.augmentcode.com/cli/plugins.md) ·
[MCP](https://docs.augmentcode.com/setup-augment/mcp.md)

---

## Cline — Cline Bot Inc.

Home: `~/.cline/` (CLI/SDK/Kanban; IDE integrations also use platform storage)

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / rules** ◆ | `.cline/rules/` and `.clinerules/` (both searched; the VS Code Rules panel creates new workspace rules in `.clinerules/`); also reads `AGENTS.md`, `.cursorrules`, and `.windsurfrules`. Conditional rules use `paths:` YAML frontmatter. Workspace rules win over global on conflict | Default: `~/Documents/Cline/Rules` (macOS/Linux/WSL) or `Documents\Cline\Rules` (Windows, including under OneDrive-redirected Documents); also searches `~/.cline/rules` and `~/Cline/Rules`. `~/.agents/AGENTS.md` provides cross-tool global instructions |
| **Settings** ◆ | Project behavior is stored in `.cline/` subdirectories; secrets stay in global provider settings | `~/.cline/data/settings/providers.json`, `global-settings.json`, and `cline_mcp_settings.json`; `CLINE_DATA_DIR` replaces `~/.cline/data/`; `CLINE_DIR` (or `--config`) replaces the whole `~/.cline/` directory |
| **Skills** ◆ | `.cline/skills/*/SKILL.md` (recommended), `.clinerules/skills/`, `.claude/skills/`; progressive disclosure — only each skill's name and description (~100 tokens) stay in context; the full `SKILL.md` loads on a matching request or an explicit slash-command invocation. Enabled by default when discovered, with a per-skill enable/disable toggle | `~/.cline/skills/*/SKILL.md` (Windows: `C:\Users\<user>\.cline\skills\`); a global skill takes precedence over a project skill with the same name |
| **Agents** ◆ | `.cline/agents/` — project agent definitions (committable); file format isn't documented in detail. Built-in subagents use the `spawn_agent` tool (CLI and Desktop only, not VS Code/JetBrains), enabled by default in Act and Plan modes; not strictly read-only — Act mode lets them edit files and run commands, and Plan mode withholds file-editing tools but still allows shell commands, some of which (e.g. `python -c`) can write files. Approving `spawn_agent` approves everything the subagent does, and approval settings don't apply inside it. Disable by turning off the `spawn_agent` tool in Settings → Tools (CLI) or Customize → Tools (Desktop) | `~/.cline/agents/` — global agent definitions, applied across all Cline applications |
| **Hooks** ◆ | Hooks route through SDK plugins: a plugin's `hooks` object defines JS functions for lifecycle points `beforeRun`, `afterRun`, `beforeModel`, `afterModel`, `beforeTool`, `afterTool`, and `onEvent`; `hookErrorMode` (`"ignore"` default, or `"throw"`) controls failure handling, each call has a 3s timeout, a failing hook marks the plugin `degraded`, and 5 consecutive failures mark it `failed` (turned off for sessions using it until reloaded or its source changes). `.cline/hooks/` is also listed as a project-scope config directory; file format not detailed in official docs | `~/.cline/hooks/` — listed alongside `rules/`, `workflows/`, `skills/`, `agents/`, `plugins/`, and `cron/` as global config directories under `~/.cline/`. `CLINE_HOOKS_DIR` env var adds an extra hooks directory |
| **Workflows / plugins** ◆ | `<project>/.cline/plugins/` — project-scoped plugins, that project only; `.cline/workflows/` also listed as a project config directory | `~/.cline/plugins/` — global plugins for all sessions, with installer-managed subdirectories `_installed/npm/`, `_installed/git/`, `_installed/remote/`, `_installed/local/`; `cline plugin install` accepts file URLs, npm packages, git repos, or local paths. A plugin is a `.ts`/`.js` module exporting an `AgentPlugin`, discovered via a `cline.plugins` field in `package.json` or auto-scanned when that field is absent. `~/.cline/workflows/` is listed as a global config directory alongside `rules/`, `hooks/`, `skills/`, `agents/`, `plugins/`, and `cron/` |
| **MCP** ◆ | Managed through Cline settings; no separate committed project MCP filename documented | `~/.cline/data/settings/cline_mcp_settings.json` (honors `CLINE_DATA_DIR`; overridable via `CLINE_MCP_SETTINGS_PATH` env var). The CLI MCP doc's `~/.cline/mcp.json` is not a real path |

**Sources:**
[Configuration and storage](https://docs.cline.bot/getting-started/config) ·
[Rules](https://docs.cline.bot/customization/cline-rules) ·
[Skills](https://docs.cline.bot/customization/skills) ·
[Hooks](https://docs.cline.bot/customization/hooks) ·
[MCP](https://docs.cline.bot/mcp/mcp-overview)

---

## Continue — Continue Dev, Inc.

Home: `~/.continue/`

> **Status:** Discontinued. Continue.dev was acquired by Cursor; the `continuedev/continue` repo is read-only (final release v2.0.0). The table describes the final shipped behavior of local extension/CLI config.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Config / agents** ◆ | Local blocks under `.continue/`; the CLI can load any YAML config with `--config <path>` | `~/.continue/config.yaml` — models, context, rules, prompts, docs, and MCP servers; `config.json` and `config.ts` are legacy |
| **Rules** ◆ | `.continue/rules/*.md` (recommended; YAML is also accepted); optional `globs` frontmatter | Rules can be embedded or referenced from `config.yaml` |
| **Skills** ○ | `.continue/skills/*/SKILL.md` or `.claude/skills/*/SKILL.md` — YAML frontmatter + Markdown body, retrieved via a `read_skill` tool; not in official docs, sourced to [PR #9353](https://github.com/continuedev/continue/pull/9353) | Not documented for global scope |
| **Prompts** ◆ | Local prompt blocks can be referenced from workspace configuration and invoked as slash commands | Declared or referenced under `prompts:` in `config.yaml` |
| **Models / tools** ◆ | `.continue/mcpServers/`; no dedicated `.continue/models/` directory documented — project-level models are set via `config.yaml` blocks instead; workspace blocks apply to all configs | `~/.continue/config.yaml`; reusable global blocks |
| **MCP** ◆ | `.continue/mcpServers/*.yaml`; MCP tools are available in Agent mode | `mcpServers:` in `~/.continue/config.yaml` |
| **Secrets / permissions** ◆ | `<repo>/.env` or `.continue/.env`; workspace secrets take precedence | `~/.continue/.env`; Continue CLI decisions in `~/.continue/permissions.yaml` |

**Sources:**
[Configuration](https://docs.continue.dev/cli/configuration) ·
[`config.yaml` reference](https://docs.continue.dev/reference) ·
[Models, rules, and tools](https://docs.continue.dev/guides/configuring-models-rules-tools) ·
[Rules](https://docs.continue.dev/customize/rules) ·
[MCP examples](https://docs.continue.dev/customize/deep-dives/mcp-examples)

---

## Devin — Cognition

Home: cloud-managed; configuration is primarily organization- and repository-scoped in the Devin web app

| Feature | Project (repo) | Global (user / organization) |
|---|---|---|
| **Instructions / knowledge** ◆ | A centralized specialized file such as root `AGENTS.md` is recommended; Devin also auto-pulls specialized files including `.rules`, `.mdc`, `.cursorrules`, `.windsurf`, `CLAUDE.md`, and `AGENTS.md` into repo knowledge | Knowledge is **deprecated** in favor of Skills in Plugins (Customize → Plugins). Legacy Knowledge/Enterprise Knowledge is managed at Settings → Resources → Knowledge; items can be pinned to no repo/one repo/all repos, per-user enabled/disabled, referenced via `!`-macros, or retrieved by triggers. New instructions should be written as Skills |
| **Skills** ◆ | `.agents/skills/*/SKILL.md` (recommended); ten paths scanned in every repo: also `.devin/skills/`, `.github/skills/`, `.claude/skills/`, `.cognition/skills/`, `.windsurf/skills/`, `.cursor/skills/`, `.codex/skills/`, `.codeium/skills/`, `.kiro/skills/`; discovered automatically or invoked with `@skills:<name> args` (`$ARGUMENTS` or `$1`-`$9` fill placeholders in the skill body, else args append to the end); `triggers: ["user"]` in frontmatter blocks automatic invocation, requiring explicit `@skills:` mention; multiple skills can be active at once — each invocation adds its body to context alongside earlier skills, and each skill's `allowed-tools`/`permissions` stay in effect | — |
| **Playbooks** ◆ | — | Managed in the Devin web app; reusable organization- or enterprise-scoped prompts attached manually to sessions |
| **Environment** ◆ | Declarative environment blueprints are version-controlled YAML; `.envrc` can provide repo environment variables and should normally be gitignored | Environment snapshots, secrets, and repository access are managed in Devin settings |
| **MCP** ◆ | No committed repo-level MCP file documented | Customize → MCPs tab; plugin-based servers are opened via "Browse marketplace" on the Customize page, with legacy entries under the "legacy MCP marketplace"; custom stdio, SSE, and HTTP servers entered through a web form, gated by the "Manage MCP Servers" permission |

**Sources:**
[Knowledge](https://docs.devin.ai/product-guides/knowledge) ·
[Knowledge onboarding](https://docs.devin.ai/onboard-devin/knowledge-onboarding) ·
[Skills](https://docs.devin.ai/product-guides/skills) ·
[Environment configuration](https://docs.devin.ai/onboard-devin/environment) ·
[MCP Marketplace](https://docs.devin.ai/work-with-devin/mcp)

---

## Factory — Factory AI

Home: `~/.factory/` · CLI command: `droid`

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | `AGENTS.md` at the repo root (recommended). Droid searches from the cwd up to the git root, checking each directory plus `.factory/`, `.agents/` and `.agent/`. Accepted names: `AGENTS.md`, `agents.md`, `Agents.md`, `CLAUDE.md`, `Claude.md`. Nested files load when Droid reads files in that subtree. Precedence: current request, nested files, root project files, personal files. Load caps: 80,000 characters at start, 40,000 for dynamic discovery | `~/.factory/`, `~/.agents/` and `~/.agent/` are searched; the filename inside is not documented |
| **Settings** ◆ | `.factory/settings.json`, `.factory/settings.local.json`; folder-level `.factory/` directories also apply. Precedence, highest first: org, `--settings` overlay, folder, project, user, remote, built-in | `~/.factory/settings.json` and `~/.factory/settings.local.json` (Windows `%USERPROFILE%\.factory\`). Managed: `/Library/Application Support/Factory/settings.json` (macOS), `/etc/factory/settings.json` (Linux/WSL), `C:\Program Files\Factory\settings.json` (Windows); without that file Droid uses a remote managed-settings endpoint |
| **Skills** ◆ | `.factory/skills/<name>/SKILL.md`, folder-level `<area>/.factory/skills/`, and compat `.agents/skills/` and `.agent/skills/`. Frontmatter `name` and `description` required | `~/.factory/skills/<name>/SKILL.md`; compat `~/.agents/skills/` and `~/.agent/skills/`. Precedence: folder or project, project plugin, personal, user plugin, built-in |
| **Custom droids** ◆ | `.factory/droids/*.md` (top level only) — frontmatter `name`, `description`, `model`, `reasoningEffort`, `tools`, `mcpServers`; project droids beat personal ones with the same name | `~/.factory/droids/*.md` |
| **Commands** ◆ | `.factory/commands/` — `.md` files or files starting with a shebang; subdirectories searched recursively; workspace commands beat personal ones with the same slug. Skills are recommended for new workflows | `~/.factory/commands/` |
| **Hooks** ◆ | `.factory/hooks.json` (legacy `.factory/hooks/hooks.json` still loads); falls back to the `hooks` key in `settings.json`. `allowManagedHooksOnly` ignores user and project hooks | `~/.factory/hooks.json`. Org hooks come from managed settings and cannot be removed by lower levels |
| **MCP** ◆ | `.factory/mcp.json`, also in ancestor directories; top-level `mcpServers` key | `~/.factory/mcp.json`. Org-managed servers and `mcpPolicy` live in managed settings and always take precedence |
| **Plugins** ◆ | `.factory-plugin/plugin.json` with `commands/`, `skills/`, `droids/`, `output-styles/`, `hooks/hooks.json` and `mcp.json` at the plugin root. Marketplace file `.factory-plugin/marketplace.json`, falling back to `.claude-plugin/marketplace.json`; Claude Code plugin layouts are translated on install. `droid plugin install <plugin@marketplace> --scope user\|project` | Same layout; settings keys `extraKnownMarketplaces`, `enabledPlugins`, and managed `strictKnownMarketplaces` |

**Sources:**
[AGENTS.md](https://docs.factory.com/cli/configuration/agents-md) ·
[Settings](https://docs.factory.com/cli/configuration/settings) ·
[Skills](https://docs.factory.com/cli/configuration/skills) ·
[Custom droids](https://docs.factory.com/cli/configuration/custom-droids) ·
[Custom slash commands](https://docs.factory.com/cli/configuration/custom-slash-commands) ·
[MCP](https://docs.factory.com/cli/configuration/mcp) ·
[Hooks](https://docs.factory.com/cli/configuration/hooks-guide) ·
[Plugins](https://docs.factory.com/cli/configuration/plugins) ·
[Hierarchical settings and org control](https://docs.factory.com/enterprise/hierarchical-settings-and-org-control)

---

## Gemini CLI — Google

Home: `~/.gemini/`

> **Availability:** Gemini CLI serves only Gemini Code Assist Standard/Enterprise/Google Cloud licensees. Individual users use Antigravity CLI, which has its own section.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | Hierarchical `GEMINI.md`; filename(s) configurable via `context.fileName`, enabling `AGENTS.md`. Supports `@file` imports | `~/.gemini/GEMINI.md` |
| **Settings** ◆ | `.gemini/settings.json`; project settings override user settings but are overridden by system policy, environment, and CLI arguments | `~/.gemini/settings.json`; system defaults (lowest precedence) at `/etc/gemini-cli/system-defaults.json` (Linux), `/Library/Application Support/GeminiCli/system-defaults.json` (macOS), `C:\ProgramData\gemini-cli\system-defaults.json` (Windows); system policy overrides (highest precedence, admin-managed) at `/etc/gemini-cli/settings.json`, `/Library/Application Support/GeminiCli/settings.json`, `C:\ProgramData\gemini-cli\settings.json` respectively — both relocatable via `GEMINI_CLI_SYSTEM_DEFAULTS_PATH` / `GEMINI_CLI_SYSTEM_SETTINGS_PATH` |
| **Skills** ◆ | `.gemini/skills/*/SKILL.md`, `.agents/skills/*/SKILL.md`; workspace skills require trust; within a tier, `.agents/skills/` overrides `.gemini/skills/` on a name clash. Overall precedence, lowest to highest: built-in, extension-bundled, user, workspace | `~/.gemini/skills/*/SKILL.md`, `~/.agents/skills/*/SKILL.md` |
| **Subagents** ◆ | `.gemini/agents/*.md` — Markdown + YAML; local or A2A remote agents; subagents cannot recursively call subagents | `~/.gemini/agents/*.md` |
| **Commands** ◆ | `.gemini/commands/*.toml`; project commands override user commands; subdirectories create `:` namespaces | `~/.gemini/commands/*.toml` |
| **Hooks** ◆ | `hooks` in `.gemini/settings.json`; extension hooks are lowest precedence | `hooks` object in `~/.gemini/settings.json` |
| **MCP** ◆ | `mcpServers` in `.gemini/settings.json`; agent definitions may contain isolated inline MCP servers | `mcpServers` in `~/.gemini/settings.json` |
| **Extensions** ◆ | Extensions can bundle context, commands, skills, hooks, themes, and MCP servers; workspace settings override conflicts | `~/.gemini/extensions/<name>/gemini-extension.json` |

**Sources:**
[Configuration](https://geminicli.com/docs/reference/configuration/) ·
[`GEMINI.md`](https://geminicli.com/docs/cli/gemini-md/) ·
[Agent Skills](https://geminicli.com/docs/cli/skills/) ·
[Subagents](https://geminicli.com/docs/core/subagents/) ·
[Custom commands](https://geminicli.com/docs/cli/custom-commands/) ·
[Hooks](https://geminicli.com/docs/hooks/) ·
[MCP](https://geminicli.com/docs/tools/mcp-server/) ·
[Extensions](https://geminicli.com/docs/extensions/reference/)

---

## Goose — Agentic AI Foundation

Home: `~/.config/goose/` (macOS/Linux) · `%APPDATA%\Block\goose\config\` (Windows)

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | Hierarchical `.goosehints` and `AGENTS.md` from cwd to git root and nested directories, controlled by default `CONTEXT_FILE_NAMES` (`["AGENTS.md", ".goosehints"]`); `CONTEXT_FILE_NAMES` adds alternatives | `~/.config/goose/.goosehints` is the only documented global hints file (no home-level `AGENTS.md` path is documented) |
| **Config** ◆ | Environment variables override global config; no separate project config file documented | `~/.config/goose/config.yaml`; `permission.yaml`, `secrets.yaml`, and `permissions/tool_permissions.json` alongside it |
| **Skills** ◆ | `.agents/skills/*/SKILL.md` (recommended standard), `.goose/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`; docs do not state an explicit precedence rule between project and global paths on name conflict | `~/.agents/skills/*/SKILL.md` (recommended standard); backward-compatible discovery also checks `~/.claude/skills/*/SKILL.md` and other platform-specific config dirs (`~/.config/goose/skills/` is not a documented path) |
| **Recipes / commands** ◆ | `.goose/recipes/*.{yaml,json}` (CLI only; Desktop also accepts `.yml`) | `~/.config/goose/recipes/*.{yaml,json}`; also searches the cwd, `GOOSE_RECIPE_PATH` directories, and a `GOOSE_RECIPE_GITHUB_REPO`; recipe-backed slash commands configured in `config.yaml` |
| **MCP / extensions** ◆ | Recipes can declare required extensions; no separate repo MCP file documented | `extensions:` in `~/.config/goose/config.yaml`; built-in and stdio MCP extensions |
| **Prompts / permissions** ◆ | Project hints and recipes provide committed behavior | `~/.config/goose/prompts/`, `permission.yaml`, and runtime permission decisions |

**Sources:**
[Docs home (goose-docs.ai)](https://goose-docs.ai/) ·
[Configuration files](https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/config-files.md) ·
[Project hints](https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/context-engineering/using-goosehints.md) ·
[Recipes](https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/recipes/storing-recipes.md) ·
[Goose repository](https://github.com/aaif-goose/goose)

---

## Hermes Agent — Nous Research

Home: `~/.hermes/` (profiles may use an alternate home)

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / identity** ◆ | Additional context files (`.hermes.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules`) are all injected into the system prompt together, subject to `context_file_max_chars` truncation (default `null`: a dynamic cap scaled to the model's context window, 20K–500K characters; a positive integer pins a fixed cap) and a `context_file_read_timeout` (default 5.0s) that skips a slow-to-read file — no documented first-match-wins precedence | `~/.hermes/SOUL.md` — primary identity (system-prompt slot #1) |
| **Config / secrets** ◆ | No separate project configuration file documented; working directory and backend are selected globally or per invocation | `~/.hermes/config.yaml`, `.env`, `auth.json`; precedence: CLI → config.yaml → .env → defaults |
| **Skills** ◆ | Plans created by the built-in `/plan` command (not a skill — docs state "plans are separate from skills") land under `.hermes/plans/`; project-local skills (`.hermes/skills/`, `.agents/skills/`, nearest ancestor containing `.git`) are discovered but require explicit `hermes skills trust` (stored in `skills.trusted_project_dirs`; `hermes skills untrust` revokes; `skills.project_discovery: false` disables) before loading — not a default (auto-load) path; trusted skills still pass a security scan and a dangerous-rated skill is quarantined | `~/.hermes/skills/*/SKILL.md` — primary/local source of truth, where bundled/hub-installed/agent-created skills live; `skills.external_dirs` in `config.yaml` adds extra folders (e.g. `~/.agents/skills`); `skills.create_dir` redirects newly agent-created skills. Name-collision precedence: project, then local, then `create_dir`, then external dirs |
| **Memory** ◆ | Cross-session search and sessions are stored under `~/.hermes/`; no committed project memory convention documented | `~/.hermes/memories/MEMORY.md` (agent's own notes, 2,200-character limit) and `USER.md` (user profile, 1,375-character limit; both limits adjustable via `memory_char_limit`/`user_char_limit` in `config.yaml`); scoped per named profile (`hermes -p <profile>` reads `~/.hermes/profiles/<profile>/memories/` instead of the default store); loaded into the system prompt once at session start. No memory provider ships bundled; external providers (Honcho, Hindsight, Mem0, Supermemory, OpenViking, Holographic, RetainDB, ByteRover) install through the plugin catalog (`hermes memory setup`/`status`) and run alongside, not instead of, the built-in files unless both built-in stores are disabled |
| **MCP** ◆ | No separate project MCP file documented | `mcp_servers:` in `~/.hermes/config.yaml` (stdio servers use `command`/`args`/`env`, HTTP servers use `url`/`headers`; `${VAR}` placeholders resolve from environment variables); add servers with `hermes mcp add` — the old `hermes mcp catalog`/`install`/`picker` commands were removed and now just print the equivalent `hermes mcp add` command |
| **Automation** ◆ | Workspace artifacts created by skills may live under `.hermes/` | `~/.hermes/cron/`, sessions, logs, messaging gateway config, and tool settings |

**Sources:**
[Configuration](https://hermesagent.com/docs/user-guide/configuration/) ·
[Context and identity](https://hermesagent.com/docs/user-guide/configuration/#personality--soulmd) ·
[Skills](https://hermesagent.com/docs/user-guide/features/skills/) ·
[Memory](https://hermesagent.com/docs/user-guide/features/memory/) ·
[MCP](https://hermesagent.com/docs/user-guide/features/mcp/)

---

## Junie — JetBrains

Home: `~/.junie/` · IDE plugin and Junie CLI share these paths unless noted

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | In order: `.junie/AGENTS.md`; root `AGENTS.md` combined with `.junie/playbook.md` and `.junie/rules/*.md`; legacy `.junie/guidelines.md` or `.junie/guidelines/` (still supported). `JUNIE_GUIDELINES_FILENAME`, `--guidelines-filename` or the `guidelines-location` config key overrides the path | `~/.junie/AGENTS.md` (Windows `%USERPROFILE%\.junie\AGENTS.md`). Project beats global on conflict; identical content is deduplicated |
| **Settings** ◆ | `.junie/config.json`, loaded only when the project is trusted. Precedence, highest first: CLI flags, inline JSON in `JUNIE_PROXY_CONFIG`, files passed with `--config-location`, project `config.json`, user `~/.junie/config.json`. An untrusted project loads no project config, MCP, skills, commands, agents, hooks or guidelines (`--trust-project`/`JUNIE_TRUST_PROJECT=true` trusts it for that process only, no persistent marker). IDE settings live under Settings \| Tools \| Junie, with no documented file | `~/.junie/config.json`; extra files via `--config-location` (repeatable, later wins) or `JUNIE_CONFIG_LOCATION`, which load even when the project is untrusted; `--config-default-locations false`/`JUNIE_CONFIG_DEFAULT_LOCATIONS=false` skips the default user/project files. Keys include `model`, `effort`, `provider`, `brave`, `byok`, `hooks`, `auto-update`, `guidelines-location` and `*-locations` keys for mcp, skill, command, agent and model. Trust markers: `~/.junie/trust` (one per exact-project or parent-directory scope, verified against a key in the OS credential store or an `authentication-key` file) |
| **Skills** ◆ | `.junie/skills/<name>/SKILL.md` and `.agents/skills/` (trusted projects only); frontmatter `name` required, `description` optional; optional `scripts/`, `templates/`, `checklists/`. Project wins over user on a name clash | `~/.junie/skills/<name>/` and `~/.agents/skills/`. The CLI offers to import `.cursor/`, `.claude/` and `.codex/` skills |
| **Subagents** ◆ | CLI: `.junie/agents/*.md` and `.agents/*.md` — all frontmatter fields optional: `description` (falls back to the body's first paragraph, truncated to 1,024 chars), `name` (defaults to filename), `tools`, `disallowedTools`, `mcpServers`, `model`, `permissionMode`, `reasoningLevel` (`low`/`medium`/`high`, though supported values vary by model; `effort` is an alias and takes precedence if both set), `maxTurns`, `skills` (read but not currently applied), `allowPromptArgument` (exposes a `$prompt` argument). Markdown files in these directories and their immediate subdirectories count as subagents, except files under a `skills/` subdirectory. IDE support not documented | `~/.junie/agents/` and `~/.agents/` |
| **Commands** ◆ | CLI: `.junie/commands/<name>.md` — `description` frontmatter, `$arg` placeholders, called as `/explain file=x`. IDE not documented | `~/.junie/commands/<name>.md` |
| **Hooks** ◆ | `hooks` key in `config.json` runs shell commands on lifecycle events such as `SessionStart` (with `matcher` and a `command` type). Hooks in the project's default config file are ignored for safety | Put hooks in `~/.junie/config.json` or pass a file with `--config-location`. Extensions can bundle hooks |
| **MCP** ◆ | `.junie/mcp/mcp.json` — top-level `mcpServers`; local servers use `command`, `args`, `env`; remote servers use `url`, `headers`. Extra paths via `--mcp-location` | `~/.junie/mcp/mcp.json`; the IDE writes servers added in Settings \| Tools \| Junie \| MCP Settings here |
| **Extensions** ◆ | `.junie/extensions.json`; bundles of skills, MCP, subagents, commands, guidelines and hooks, managed with `/extensions` (aliases `/plugin`, `/plugins`). Marketplace manifests: `.junie-extension/marketplace.json` or `.claude-plugin/marketplace.json` | `~/.junie/extensions/extensions.json`, `~/.junie/extensions/marketplaces.json`, `~/.junie/extensions/marketplaces/` |
| **Permissions** ◆ | `.aiignore` in the project root restricts file access. IDE: Settings \| Tools \| Junie \| Action Allowlist (exact commands or regex rules). Brave mode: `--brave` (CLI, interactive only) or the `brave` config key | Subagent `permissionMode`: `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |

**Sources:**
[Guidelines and memory](https://junie.jetbrains.com/docs/guidelines-and-memory.html) ·
[CLI configuration](https://junie.jetbrains.com/docs/junie-cli-configuration.html) ·
[CLI parameters](https://junie.jetbrains.com/docs/parameters.html) ·
[CLI subagents](https://junie.jetbrains.com/docs/junie-cli-subagents.html) ·
[CLI MCP configuration](https://junie.jetbrains.com/docs/junie-cli-mcp-configuration.html) ·
[CLI extensions](https://junie.jetbrains.com/docs/junie-cli-extensions.html) ·
[Agent skills](https://junie.jetbrains.com/docs/agent-skills.html) ·
[Custom slash commands](https://junie.jetbrains.com/docs/custom-slash-commands.html) ·
[Action allowlist](https://junie.jetbrains.com/docs/action-allowlist.html) ·
[IDE plugin](https://junie.jetbrains.com/docs/junie-ide-plugin.html)

---

## Kilo Code — Anaconda

Home: `~/.config/kilo/` · the VS Code extension and the CLI share these paths

> **Ownership:** Anaconda acquired Kilo Code; Anaconda's announcement states existing products, plans, and support continue unchanged for current users, and Anaconda takes over stewardship of Kilo's GitHub organization and community.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / rules** ◆ | Files listed in the `instructions` array (paths or globs) in `kilo.jsonc`, typically `.kilo/rules/*.md`; legacy `.kilocode/rules/` is still included. `AGENTS.md` at the project root (fallback `AGENT.md`, uppercase required); subdirectory `AGENTS.md` files load when the agent reads a file there. Priority, high to low: agent prompt, project `instructions`, project `AGENTS.md`, global `instructions`, skills | `instructions` in `~/.config/kilo/kilo.jsonc`. A global `AGENTS.md` is not documented as a source, though the Claude migration writes to one |
| **Settings** ◆ | `kilo.jsonc` in the root or `.kilo/kilo.jsonc` (`.kilo/` wins); `kilo.json` also accepted. Overrides global. Legacy `opencode.json(c)` and `config.json` are still read and merged | `~/.config/kilo/kilo.jsonc` or `kilo.json` (Windows `C:\Users\<user>\.config\kilo\`). Managed or org config paths are not in the official docs |
| **Skills** ◆ | `.kilo/skills/<name>/SKILL.md`; `.agents/skills/` loads by default; `.claude/skills/` loads only with Claude Code Compatibility enabled. Frontmatter `name` (must match the parent directory) and `description` required; project wins on a name clash. `KILO_DISABLE_EXTERNAL_SKILLS=true` disables the `.claude/skills/`/`.agents/skills/` external directories | `~/.kilo/skills/<name>/SKILL.md`, `~/.agents/skills/`, `~/.claude/skills/` (compat only). Extra locations via `skills.paths` (absolute, `~/`-relative, or project-relative; project-declared paths must stay inside the project) and `skills.urls` (remote `index.json` manifest, cached locally); `KILO_DISABLE_SKILL_SHELL` disables embedded shell command execution in skills |
| **Agents / modes** ◆ | `.kilo/agents/<name>.md` or `.kilo/agent/<name>.md` (legacy `.kilocode/agents/` also read), or an `agent` key in `kilo.jsonc`. Frontmatter `description`, `mode` (`primary`, `subagent`, `all`), `color`, `model`, `variant`, `steps`, `permission`, `temperature`, `top_p`, `hidden`, `disable`; the body is the system prompt. `custom_modes.yaml` and `.kilocodemodes` are migrated on startup and no longer read | `~/.config/kilo/agent/<name>.md` |
| **Commands / workflows** ◆ | `.kilo/commands/*.md` — the filename becomes `/name`; frontmatter `description`, `agent`, `model`, `variant`, `subtask`. Legacy `.kilocode/workflows/` is migrated | `~/.config/kilo/commands/*.md` |
| **MCP** ◆ | `mcp` key in `kilo.jsonc` (no separate `mcp.json`); per server `type` (`local` or `remote`), `command` (array), `environment`, `url`, `headers`, `oauth`, `enabled`, `timeout`; tool approval via `permission` keyed `{server}_{tool}` | `mcp` in `~/.config/kilo/kilo.jsonc`. The extension also has Settings, MCP, Add Server |
| **Hooks** ○ | Not documented | Not documented |
| **Claude migration** ○ | Experimental one-time toggle (Settings, Experimental) that imports `~/.claude/CLAUDE.md` into Kilo's global `AGENTS.md`, `~/.claude/skills/`, and MCP entries from `~/.claude.json` (disabled); afterwards Kilo stops falling back to global Claude files | *(same)* |

**Sources:**
[Custom rules](https://kilo.ai/docs/customize/custom-rules) ·
[AGENTS.md](https://kilo.ai/docs/customize/agents-md) ·
[Skills](https://kilo.ai/docs/customize/skills) ·
[Custom modes](https://kilo.ai/docs/customize/custom-modes) ·
[Workflows](https://kilo.ai/docs/customize/workflows) ·
[MCP](https://kilo.ai/docs/automate/mcp/using-in-kilo-code) ·
[Settings](https://kilo.ai/docs/getting-started/settings)

---

## Kiro — Amazon Web Services

Home: `~/.kiro/` (override via `KIRO_HOME`)

> **Powers:** Plugins bundling MCP servers, skills, and knowledge, built on the "Agent Plugins" spec. A power is `plugin.json` + `skills/` + optional `mcp.json` + optional `dev.kiro/`. `/config` surfaces Powers alongside Steering/Skills/Hooks/MCP/Agents.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / steering** ◆ | `.kiro/steering/*.md`; `AGENTS.md` is discovered anywhere in the workspace tree, not just root; steering modes set via frontmatter are `always` (default), `fileMatch` (needs `fileMatchPattern`), `manual` (`#filename` or slash command), and `auto` (needs `description` and `name`) — only Kiro CLI V3 supports all four, V1/V2 auto-load only `always` files | `~/.kiro/steering/*.md` — IDE and CLI only, not Web (the cloud sandbox can't read it; upload personal steering via Configuration Sync instead); global `AGENTS.md` is supported there; workspace steering wins over global on conflict. Teams can distribute files here via MDM/Group Policy |
| **Settings** ◆ | Project configuration is stored under `.kiro/`; no project `cli.json` documented. Sandbox: `.kiro/settings/sandbox.json` | `~/.kiro/settings/cli.json`; sandbox: `~/.kiro/settings/sandbox.json`; permissions: `~/.kiro/settings/permissions.yaml`, with per-project permissions stored outside the repo at `~/.kiro/workspace-roots/<hash>/permissions.yaml` |
| **Skills** ◆ | `.kiro/skills/*/SKILL.md` — IDE, CLI, Web, and Mobile; workspace skill wins on name conflict; Agent Skills standard | `~/.kiro/skills/*/SKILL.md` — IDE only, not CLI/Web/Mobile |
| **Custom agents** ◆ | `.kiro/agents/`; agent configuration can embed MCP servers, hooks, tools, permissions, and steering resources | `~/.kiro/agents/` |
| **Prompts** ◆ | `.kiro/prompts/`; project prompts override global prompts | `~/.kiro/prompts/` |
| **MCP** ◆ | `.kiro/settings/mcp.json`; resolution: Agent > Project > Global | `~/.kiro/settings/mcp.json` |
| **Specs / hooks** ◆ | `.kiro/specs/` and `.kiro/hooks/`; IDE and CLI support lifecycle/tool hooks, with the CLI agent schema also allowing inline hooks | `~/.kiro/hooks/` — global hooks (CLI v3 preview): define once, apply across all workspaces; hooks may also be embedded in custom-agent configuration |
| **Powers** ○ | Not supported at project scope | Installed in the IDE via the Powers panel (curated, a Git URL, or a local folder containing `plugin.json`/`POWER.md`), or in CLI 3.9+ via `/powers uninstall <name>` in chat or `kiro-cli powers uninstall <name>` from the shell — no documented CLI install command. Plugins bundling MCP servers, skills, and knowledge (see callout above); legacy `POWER.md` powers register MCP servers in `~/.kiro/settings/mcp.json`, while `plugin.json` powers manage MCP servers internally. Cross-surface detection (e.g. an IDE-installed Power appearing in CLI) isn't documented |

**Sources:**
[CLI configuration](https://kiro.dev/docs/configuration/) ·
[Agent configuration](https://kiro.dev/docs/custom-agents/configuration-reference/) ·
[Agent Skills](https://kiro.dev/docs/skills/) ·
[Steering](https://kiro.dev/docs/steering/) ·
[Getting started](https://kiro.dev/docs/getting-started/first-project/) ·
[Changelog: global hooks (v2.13)](https://kiro.dev/changelog/cli/2-13/) ·
[Changelog: AGENTS.md workspace-wide (v2.18)](https://kiro.dev/changelog/cli/2-18/) ·
[Powers](https://kiro.dev/docs/powers/)

---

## OpenHands — OpenHands / All Hands AI

Home: `~/.openhands/` for local state; cloud settings are managed in the UI

> **Status:** The OpenHands CLI and the legacy local GUI (`openhands serve`) are no longer actively maintained. **Agent Canvas** — installable via npm, npx, or Docker, with a preview desktop app — is the maintained local product; it can also drive other agents (Claude Code, Codex, Gemini CLI) through the Agent Client Protocol. Repository-level customization (`.openhands/setup.sh`, `.openhands/hooks.json`) and the skill paths below remain current and apply across surfaces.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions** ◆ | Root `AGENTS.md` (recommended); `GEMINI.md` and `CLAUDE.md` supported as model-specific permanent context | User skills under `~/.agents/skills/` |
| **Settings** ◆ | `.openhands/setup.sh` runs when work begins; `.openhands/hooks.json` customizes lifecycle/tool execution | CLI: `~/.openhands/agent_settings.json` (LLM/agent config), `cli_config.json` (CLI/TUI preferences); `settings.json` is legacy pre-1.0 naming — reconfiguration is required on upgrade. State root controlled by `OH_PERSISTENCE_DIR` |
| **Skills** ◆ | `.agents/skills/*/SKILL.md` (recommended); legacy `.openhands/skills/` and `.openhands/microagents/` are still supported, but `.agents/skills/` takes precedence within the same scope on a name clash. Project skills override user skills, which override public skills from the OpenHands extensions registry | `~/.agents/skills/*/SKILL.md` — the only documented user-level path |
| **Agents** ◆ | `.agents/agents/*.md`, fallback `.openhands/agents/*.md`; project definitions take precedence | `~/.agents/agents/*.md`, fallback `~/.openhands/agents/*.md` |
| **MCP** ◆ | No separate committed project MCP filename documented | `~/.openhands/mcp.json` for CLI; cloud/local GUI settings through the UI |
| **History / persistence** ◆ | Repository setup and hooks are committed under `.openhands/` | `~/.openhands/conversations/`; `OH_PERSISTENCE_DIR` changes the state root |

**Sources:**
[CLI installation and settings](https://docs.openhands.dev/openhands/usage/cli/installation) ·
[CLI command reference](https://docs.openhands.dev/openhands/usage/cli/command-reference) ·
[Skills overview](https://docs.openhands.dev/overview/skills) ·
[File-based agents](https://docs.openhands.dev/sdk/guides/agent-file-based) ·
[Repository customization](https://docs.openhands.dev/openhands/usage/customization/repository) ·
[MCP](https://docs.openhands.dev/openhands/usage/cli/mcp-servers) ·
[Configuration](https://docs.openhands.dev/openhands/usage/advanced/configuration-options)

---

## Devin Desktop — Cognition

Home: `~/.devin/` and `~/.config/devin/` (Devin Local, current) · `~/.codeium/windsurf/` (legacy Cascade paths, project-level fallback only)

> **Local agent:** **Devin Local** is the default local agent in new Desktop app tabs; it reads the `.devin/` and `~/.devin/`/`~/.config/devin/` paths, inherits existing Windsurf settings, and runs the same architecture as Devin CLI. Project-level configuration still falls back to the legacy `.windsurf/` paths when a workspace hasn't migrated. The Desktop app's agent selector can still switch a tab to the legacy Cascade agent, Devin CLI, or an admin-approved ACP agent. The Enterprise-plan "Enable Cascade" admin control governs where members can use the legacy Cascade agent (its specific scope options aren't documented); Cascade's own admin-managed autonomy-level and MCP settings keep applying wherever it's still enabled, and the Windsurf JetBrains plugin — now in maintenance mode — is the surface where it persists longest.

| Feature | Project (repo) | Global (user) |
|---|---|---|
| **Instructions / rules** ◆ | `.devin/rules/*.md`, one rule per file with optional `trigger` frontmatter (`always_on`, `glob`, `model_decision`, `manual`); `.devin/global_rules.md` is a single always-on file. Legacy fallback (imported by default): `.windsurf/rules/*.md`, `.windsurf/global_rules.md`, `.windsurfrules` — rules from both `.devin/rules/` and `.windsurf/rules/` load together, but if both `global_rules.md` files exist only `.devin/global_rules.md` loads. `AGENTS.md`, `AGENTS.local.md` (gitignored), `AGENT.md` are always-on and hierarchical: read from the workspace root down through each directory to the working directory | `~/.devin/rules/*.md` and `~/.devin/global_rules.md`, applied to every project |
| **Skills** ◆ | `.devin/skills/<name>/SKILL.md`; `.agents/skills/` and the legacy `.windsurf/skills/` are also read | `~/.config/devin/skills/<name>/SKILL.md`; `~/.agents/skills/` is also read |
| **Workflows** ◆ | `.devin/workflows/*.md` (preferred), `.windsurf/workflows/*.md` (fallback); manual `/name` invocation. Devin Local doesn't support workflows — migrate them to skills. System (Enterprise): `/Library/Application Support/Devin/workflows/*.md` (macOS), `/etc/devin/workflows/*.md` (Linux/WSL), `C:\ProgramData\Devin\workflows\*.md` (Windows) | `~/.codeium/windsurf/global_workflows/*.md` |
| **Hooks** ◆ | `.devin/hooks.v1.json` in the project; only `PreToolUse` is documented on the overview page, with a `matcher` such as `exec`; hooks don't load in Restricted Mode | `hooks` key in `~/.config/devin/config.json` (Windows: `%APPDATA%\devin\config.json`); Enterprise teams can also set hooks from a cloud dashboard |
| **MCP** ◆ | `.devin/mcp_config.json` (team-shared, committed) and `.devin/mcp_config.local.json` (personal, gitignored) | `~/.config/devin/mcp_config.json` |

**Sources:**
[Memories and rules](https://docs.devin.ai/desktop/cascade/memories) ·
[Skills](https://docs.devin.ai/desktop/cascade/skills) ·
[Workflows](https://docs.devin.ai/desktop/cascade/workflows) ·
[Hooks](https://docs.devin.ai/desktop/cascade/hooks) ·
[MCP](https://docs.devin.ai/desktop/cascade/mcp) ·
[AGENTS.md](https://docs.devin.ai/desktop/cascade/agents-md) ·
[Devin Local](https://docs.devin.ai/desktop/devin-local) ·
[Devin Desktop FAQ](https://docs.devin.ai/desktop/devin-desktop-faq) ·
[CLI extensibility / MCP config](https://docs.devin.ai/cli/extensibility/configuration) ·
[CLI changelog (stable)](https://docs.devin.ai/cli/changelog/stable)

---

## Notes

¹ VS 2026 and VS Code discover `.github/skills/`, `.claude/skills/`, and `.agents/skills/` at project scope; Copilot CLI discovers the same three project paths. User-scope: VS Code and VS 2026 discover `~/.copilot/skills/`, `~/.claude/skills/`, and `~/.agents/skills/`; Copilot CLI discovers only `~/.copilot/skills/` and `~/.agents/skills/` (not `~/.claude/skills/`). See [VS 2026 April update](https://github.blog/changelog/2026-04-30-github-copilot-in-visual-studio-april-update/).

² Grok Build's (formerly Cursor's) official docs label `.claude/skills/`, `~/.claude/skills/`, `.codex/skills/`, and `~/.codex/skills/` as legacy backward-compatibility paths for the Agents Window. Primary locations are `.cursor/skills/` and `.agents/skills/` (project) and `~/.cursor/skills/` and `~/.agents/skills/` (user). See [Grok Build agent skills docs](https://docs.grok.com/build/agents-window/skills).

³ OpenCode Claude compat can be disabled granularly: `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` (disables `~/.claude/CLAUDE.md` fallback), `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1` (disables `.claude/skills/` discovery), `OPENCODE_DISABLE_CLAUDE_CODE=1` (all `.claude/` support). See [OpenCode rules docs](https://opencode.ai/docs/rules/).

⁴ In Claude Code, slash commands and skills have converged — a skill `deploy` and a command file `deploy.md` both produce `/deploy`. Existing `.claude/commands/` files keep working unchanged.

### Cross-agent standards

- **`.agents/skills/`** — The cross-agent convention from the [agentskills.io client implementation guide](https://agentskills.io/client-implementation/adding-skills-support), described there as "a widely-adopted convention for cross-client skill sharing" that makes skills "automatically visible" across compliant clients. The guide instructs all compliant clients to scan both their own native directory and `.agents/skills/`. Scanned by Codex, Copilot, OpenCode, Gemini CLI, Antigravity CLI, Grok Build (Cursor), Vibe, Pi, Amp, Factory, Junie, Kilo Code, and Augment Code among others. (A single canonical skill tree shared via symlinks is a natural consequence of this convention, though not stated verbatim by the spec.)

- **`AGENTS.md`** — Open standard ([agents.md](https://agents.md)), stewarded by the **Agentic AI Foundation (AAIF)** under the Linux Foundation. Supported by Codex, Jules, Factory, Aider, goose, OpenCode, Zed, Warp, VS Code, Devin, Junie, Amp, Grok Build (Cursor), RooCode, Gemini CLI, Antigravity, Kilo Code, GitHub Copilot, Devin Desktop, Augment Code, and others. (Pi and Mistral Vibe also support AGENTS.md.)

- **`SKILL.md`** — [Agent Skills spec](https://agentskills.io/specification). Required frontmatter: `name` (max 64 chars, lowercase/digits/hyphens, must match the parent directory name), `description` (max 1024 chars). Optional: `license`, `compatibility` (max 500 chars, environment requirements), `metadata` (arbitrary string-to-string map — package versioning goes here, e.g., `metadata:\n  version: "1.0"`, since there is no top-level `version:` field). The `allowed-tools` frontmatter field is experimental. Structure: `skill-name/{SKILL.md, scripts/, references/, assets/}`. Spec repo: [github.com/agentskills/agentskills](https://github.com/agentskills/agentskills). Client list: [agentskills.io/clients](https://agentskills.io/clients).

- **Subagent format split:** Claude Code, Copilot (`.agent.md`), OpenCode, and Grok Build (Cursor) define agents as Markdown + YAML frontmatter. Codex uses Markdown+YAML for Agent Skills; TOML is used only for Codex's own internal subagent profile definitions (`.codex/agents/*.toml`). Vibe uses TOML for its internal subagent config profiles and Markdown+YAML for SKILL.md skills.

All paths use Unix notation; `~` = `%USERPROFILE%` on Windows. `$CODEX_HOME`, `$VIBE_HOME` override their respective defaults. `PI_CODING_AGENT_DIR` overrides `~/.pi/agent/`.

---

*Last verified: 20261224*
