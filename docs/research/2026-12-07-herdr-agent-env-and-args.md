# How Herdr passes environment and arguments to the agents it starts

Herdr 0.9.5 (`herdr --version`, observed). Date: 2026-12-07.

Tags: **observed** = run against the local binary or this live session; **static** = stated in Herdr's docs or read in its source at tag `v0.9.5`; **inferred** = follows from static facts but not shown directly; **unknown** = not established.

Sources (all primary, tag v0.9.5):
- DOCS = `https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/` (`cli-reference.mdx`, `socket-api.mdx`, `plugins.mdx`, `agent-automation.mdx`, `configuration.mdx`); index at `https://herdr.dev/llms.txt`
- SRC = `https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/src/` (`app/agents.rs`, `app/api/agents.rs`, `app/api_helpers.rs`, `platform/mod.rs`, `platform/macos.rs`, `detect/mod.rs`)
- Local: `herdr --help`, `herdr agent start --help`, `herdr tab create --help`, `herdr agent prompt --help`, `herdr --skill`. No tab, workspace or agent was created.

## 1. HERDR_* variables a pane process receives

- **observed**: this session has `HERDR_WORKSPACE_ID=w1G`, `HERDR_TAB_ID=w1G:t3`, `HERDR_PANE_ID=w1G:p3`, `HERDR_ENV=1`, `HERDR_BIN_PATH=~/.local/bin/herdr`, `HERDR_SOCKET_PATH=~/.config/herdr/herdr.sock`, plus `TERM_PROGRAM=herdr`, `TERM_PROGRAM_VERSION=0.9.5`. `herdr pane current --current` reports `pane_id` w1G:p3, `tab_id` w1G:t3, agent `claude`, matching the env.
- **static**: Herdr injects `HERDR_SOCKET_PATH`, `HERDR_ENV=1`, `HERDR_WORKSPACE_ID`, `HERDR_TAB_ID`, `HERDR_PANE_ID` into every managed pane process (`socket-api.mdx` "Process-launching methods accept an `env` object…"); `cli-reference.mdx` env table adds `HERDR_BIN_PATH` and says `HERDR_ENV` is "set to 1 inside Herdr-managed pane processes". `skill` text: "Herdr injects the caller's context into each managed pane".
- **static**: these are authoritative: a caller-supplied `--env` cannot override any `HERDR_*` managed variable (`cli-reference.mdx`, the `--env` paragraph).
- **static**: other panes get `TERM_PROGRAM=herdr`, `TERM_PROGRAM_VERSION`, `TERM=xterm-256color`, `COLORTERM=truecolor` (`cli-reference.mdx`).
- **static**: plugin commands (actions, hooks, plugin panes) additionally get `HERDR_PLUGIN_ID`, `HERDR_PLUGIN_ROOT`, `HERDR_PLUGIN_CONFIG_DIR`, `HERDR_PLUGIN_STATE_DIR`, `HERDR_PLUGIN_CONTEXT_JSON`, and (when available) the workspace/tab/pane IDs; action commands get `HERDR_PLUGIN_ACTION_ID` (`plugins.mdx`). A plugin **popup** gets no `HERDR_PANE_ID` (`plugins.mdx`). Custom `[[keys.command]]` commands get `HERDR_ACTIVE_*` names instead (`configuration.mdx`).
- **inferred**: "for every tab" holds for panes created by Herdr (tab create, workspace create, pane split, agent start in an existing pane), since the injection is documented as applying to managed pane processes. Only this one tab was observed directly.
- **unknown**: whether the IDs are stable across a server restart/session restore (docs say closed IDs are not reused, nothing on restore). Not needed for this question.

## 2. Can the caller set env for the agent process, or is the caller's env inherited?

- **observed**: `herdr tab create --help` has `--env <KEY=VALUE>` ("Set an environment variable for the launched process"), as does `herdr workspace create --help`. `herdr agent start --help` has **no** `--env`; its options are `--kind`, `--pane`, `--timeout`, and `-- [AGENT_ARG]...`.
- **static**: `--env` is repeatable, applies to the newly launched process only, "adds or replaces that variable in the new root shell" (`cli-reference.mdx`, Tabs section and `--env` paragraph). The socket API `tab.create`/`pane.split`/`workspace.create`/`layout.apply` take an `env` object; key may not be empty, contain `=` or NUL; value may not contain NUL (`src/app/api/env.rs`).
- **static**: `agent start` does not launch a process itself. `start_agent` in `src/app/agents.rs` requires an existing pane whose interactive shell owns the foreground, builds `argv = [executable, ...args]`, joins it with the shell-quoting function and **types the line plus Enter into that shell** (`encode_api_submission` → `runtime.try_send_bytes`). So the agent's environment is the pane shell's environment: server-inherited env + `--env` given at `tab create`/`workspace create`/`pane split` + whatever the shell's rc files and the typed command do.
- **static**: the caller's (CLI process's) environment is **not** forwarded. Herdr "removes inherited outer-terminal session markers (iTerm2, WezTerm, Kitty, Windows Terminal, tmux, screen, Zellij), iTerm2's `LC_TERMINAL` identity, and known Claude Code, Codex, and OMP session markers before applying explicit launch environment values", and "ordinary environment variables… remain inherited rather than being replaced with the attaching client's environment" (`cli-reference.mdx`). I read this as: pane env derives from the Herdr server's env, not the env of whoever ran `herdr tab create`.
- **inferred**: to give a worker a custom variable, use `herdr tab create --env K=V` (the new root shell then exports it, and `agent start` in that root pane inherits it). Setting it in the calling shell does nothing. A value set only by typing `K=V claude` is impossible through `agent start`, because the executable name is fixed first (see 3).
- **unknown**: which Claude Code markers are stripped (the list lives in `src/integration/env.rs`; not read in full). Relevant if the main session relies on a `CLAUDE_*` variable reaching a worker.

## 3. What `agent start` passes after `--`; does `--model <id>` reach `claude` unchanged?

- **observed**: usage `herdr agent start <NAME> --kind <KIND> --pane <ID> [OPTIONS] [-- [AGENT_ARG]...]`; `--kind claude` is a listed value.
- **static**: `--kind` selects "Herdr's canonical interactive executable"; for Claude that is the bare name `claude` (`detect::interactive_agent_executable`, `src/detect/mod.rs`: `Agent::Claude => "claude"`). Arguments after `--` are "passed to that executable" (`cli-reference.mdx`; example `-- -m gpt-5.4` in `agent-automation.mdx`).
- **static**: each argument is POSIX-quoted by `shell_quote` (`src/platform/macos.rs`): unchanged if it is non-empty and only `[A-Za-z0-9@%_+=:,./-]`, otherwise wrapped in single quotes with `'` → `'\''`. For PowerShell shells a different quoter is used. Args containing control characters are rejected (`AgentStartError::InvalidArgument`). The unit test in `src/platform/mod.rs` shows `pi '' 'two words' 'a'\''b' '$HOME' 'semi;colon' @options`.
- **static/inferred**: so `-- --model claude-fable-5-2` is typed as `claude --model claude-fable-5-2` and reaches the binary with identical argv. Values with spaces, `$`, `;` are single-quoted, so the shell does not expand them; `claude` receives them verbatim.
- **inferred**: because the line is typed into an interactive shell, the shell resolves `claude` via its PATH and any alias or function named `claude` applies. Not verified (needs creating an agent).
- **static**: `--timeout` must be >3000 and ≤300000 ms (default 30000). Success returns only after Herdr detects Claude in the pane and sees it ready; a blocked startup (for example a folder-trust prompt) returns `agent_not_ready` and keeps the name (`cli-reference.mdx`).

## 4. Does `agent prompt "/to-tickets 42"` reach Claude Code as typed input?

- **static**: `agent prompt` sends the text, bracketed-paste-wrapped if the pane has enabled bracketed paste (`ESC[200~ … ESC[201~`), then waits 300 ms (`AGENT_PROMPT_SUBMIT_DELAY`) and sends an encoded Enter key, as one ordered submission (`src/app/api/agents.rs`, `src/app/api_helpers.rs::encode_api_text`; `cli-reference.mdx`). Herdr does no slash-command interpretation or filtering; the text goes through untouched. Empty text is rejected; a `blocked` agent is rejected before any input.
- **inferred**: the leading `/` is therefore delivered as pasted input followed by a separate Enter keypress, the same bytes a terminal paste + Enter would produce. Whether Claude Code then executes `/to-tickets 42` as a slash command depends on Claude Code's own handling of pasted text that starts with `/`. Claude Code is closed source; I did not find a primary statement either way.
- **unknown**: that slash-command behaviour. Not tested: testing needs a live agent and prompt, which this task forbids. Cheapest test, for Andre or a later ticket: in a scratch tab, `herdr agent prompt <name> "/help" --wait` against a throwaway Claude agent and read the result with `herdr agent read`. Do not rely on it until observed.

## 5. Per-workspace actions or launchers that could start a main session with a fixed command

- **static**: plugin `[[actions]]` (this repo's `herdr-plugin.toml` has `setup` and `workers`) run an argv command with `contexts = ["workspace"]`, get the `HERDR_*` plugin env above, are listed with `herdr plugin action list` and run with `herdr plugin action invoke`, and can be bound to a key via `[[keys.command]] type = "plugin_action"` (`plugins.mdx`, `configuration.mdx`). `contexts` is the only scoping field documented; I found no per-workspace-name filter.
- **static**: an action can call back with `$HERDR_BIN_PATH` to create a tab/workspace (`--env`, `--cwd`, `--label`) and then `agent start … -- <args>`. That is the way to start a main Claude session with a fixed command and env. `layout.apply` (socket API) can also build a tab whose pane runs an argv `command` with `env` (`socket-api.mdx`).
- **static**: `[[events]]` hooks run on named events (for example `worktree.created`; the socket API emits `workspace.created`, `tab.created`, `pane.created`) with `HERDR_PLUGIN_EVENT_JSON` (`plugins.mdx`, `socket-api.mdx`). An event hook could therefore start a session when a workspace appears. The full event-name list was not enumerated; check `plugins.mdx` / `socket-api.mdx` before relying on a name (Herdr warns on unknown `on` values at link time).
- **static**: no config key sets a startup command per workspace. `terminal.default_shell`, `terminal.shell_mode` (`auto|login|non_login`) and `terminal.new_cwd` only affect how new shells start (`config-reference.json`). `workspace create` has no command option (observed from `herdr workspace create --help`).
- **observed**: no plugin is installed locally (`herdr plugin list` → "No plugins installed."), so herdr-lock's actions were not exercised here.
- **unknown**: whether an event hook may safely create tabs/agents without recursion or ordering problems (for example `agent start` must wait for the shell prompt). Not tested.

## Consequences for herdr-lock

- Worker env must be set at tab creation (`tab create --env`), not at `agent start`, and not by exporting in the caller.
- `-- --model <id>` is safe to pass; Herdr quotes and the binary receives it unchanged.
- The slash-command route for `agent prompt` is unverified; do not design the main-session flow around it without the test in section 4.

## FOR ANDRE

1. Should the `/to-tickets 42` slash-prompt test (section 4) be run now in a throwaway tab, or left as a ticket?
2. Is a Claude `claude` alias/function present in the shell Herdr panes use? It would change what `agent start --kind claude` actually runs (section 3, inferred).
3. Which Claude Code env markers does Herdr strip (section 2, unknown), and does any worker flow depend on one?
