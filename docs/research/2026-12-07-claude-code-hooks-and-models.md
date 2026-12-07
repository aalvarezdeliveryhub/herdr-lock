# Claude Code hooks and settings: what is exposed about models

Researched 2026-12-07 against Claude Code **2.1.337** (`claude --version`). Branch `feat/one-fable-team`; not committed.

Tags: **observed** = I ran it and saw it (probe below); **static** = stated in a first-party doc or `--help`; **inferred** = reasoned from the above, not seen; **unknown** = not settled.

Sources (fetched as markdown, 2026-12-07): [hooks](https://code.claude.com/docs/en/hooks.md), [sub-agents](https://code.claude.com/docs/en/sub-agents.md), [workflows](https://code.claude.com/docs/en/workflows.md), [env-vars](https://code.claude.com/docs/en/env-vars.md), [tools-reference](https://code.claude.com/docs/en/tools-reference.md), [model-config](https://code.claude.com/docs/en/model-config.md), [Agent SDK TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript.md). Section names below are the headings in those pages. I did not need the binary: the docs answered everything except one point, which the probe settled.

## Probe (all "observed" rows)

`claude -p --settings <probe settings> --model sonnet` run from a scratch directory outside the repo, with a command hook on `SessionStart`, `UserPromptSubmit`, `UserPromptExpansion`, `PreToolUse`, `SubagentStart` and `PostToolUse` (matcher empty) that appends each stdin JSON to a log and returns a deny for chosen tools. Scripts and logs are in the session scratchpad (`.../scratchpad/probe/`), not in the repo. It ran in `-p` (non-interactive) mode, so interactive-only behaviour is not covered.

## 1. Which hook events carry `model`

- **Only `SessionStart` may carry `model`**, and not always. Shape: top-level string, the "active model identifier" (doc example `"model": "claude-opus-5"`). Doc text: "It can be omitted, for example after `/clear` or when a session is restored through conversation recovery, so check for the field before reading it." — **static**, hooks → *Common input fields* and *SessionStart input*.
- Doc statement: "Only `SessionStart` hooks can receive a `model` field, and Claude Code doesn't always include it." — **static**, hooks → *Common input fields*.
- `SessionStart` in a fresh `claude -p --model sonnet` session had **no `model` key**; keys were `cwd, hook_event_name, session_id, source, transcript_path`. — **observed**. Whether an interactive `startup` session includes it is **unknown**.
- `PreToolUse`, `UserPromptSubmit`, `PostToolUse` carry **no** `model` key. — **observed** (keys logged: `UserPromptSubmit` = `cwd, hook_event_name, permission_mode, prompt, prompt_id, session_id, transcript_path`; PreToolUse top level has no `model`), and **static** (same doc line).
- To follow the session model, the doc offers `PreModelSwitch` / `PostModelSwitch`, which carry `from_model` and `to_model` (full IDs, e.g. `claude-sonnet-5` → `claude-opus-5`) plus `requested_model`, `source`. `PostModelSwitch` also fires for automatic fallback and for the model restored on resume (`source: "auto"` / `"resume"`). Both need Claude Code ≥ 2.1.251. — **static**, hooks → *PreModelSwitch*, *PostModelSwitch*. Not exercised by the probe.
- `PreModelSwitch` is the only event that can block a *session* model change: exit 2 or `permissionDecision: "deny"`; it does not run for automatic fallback or resume. — **static**, same sections.
- No `$CLAUDE_MODEL` env var; `$ANTHROPIC_MODEL` is only what the user exported and does not follow `/model`. — **static**, hooks → *Common input fields*.
- Other fields on common input worth knowing: `effort.level`, `agent_id`, `agent_type` (present when the hook fires inside a subagent). — **static**.

## 2. `PreToolUse` on the Agent tool

- Matcher name is `Agent`. Input is `tool_input.{prompt, description, subagent_type, model}`; doc table lists `model` as "Optional model alias to override the default" (example `"sonnet"`). — **static**, hooks → *PreToolUse input → Agent*.
- Seen live: `tool_input` = `{"description":"…","subagent_type":"general-purpose","model":"haiku","run_in_background":false}` and `{"subagent_type":"Explore","model":"sonnet",…}`. So `model` and `subagent_type` are visible, and `run_in_background` is present. — **observed**.
- `model` is the alias Claude passed; it is **absent when Claude passed none**, so a hook cannot see the model a defaulted spawn will actually run on. — **inferred** (doc: the parameter is "optional"; not probed with the field omitted).
- The **resolved** model appears only afterwards, in `PostToolUse` `tool_response.resolvedModel` (and `modelsUsed`), and on a background launch in the `async_launched` response. It can differ from the requested alias (allowlist, overrides). — **static**, hooks → *Agent* tool_response table.
- **Deny works.** Hook output `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"…"}}`, or exit code 2 with the message on stderr. For `deny` the reason "shown to Claude". — **static**, hooks → *PreToolUse decision control*.
- Seen live: with a deny on `model == "haiku"`, the Agent call was refused and Claude reported the tool error as `PreToolUse:Agent hook error: PROBE-DENY: haiku not allowed for Agent`; the sibling call with `model: sonnet` ran and its `SubagentStart` fired. So the message reaches the model, prefixed `PreToolUse:Agent hook error:`, and the spawn does not happen (no `SubagentStart` for the denied call). — **observed**.
- `updatedInput` can rewrite the whole input (e.g. force `model`); it replaces the entire object and is re-checked against permission rules. — **static**, same section. Not probed.
- `SubagentStart` **cannot block** a spawn and does not carry the model; only `agent_id` and `agent_type` (plus common fields). — **static**, hooks → *SubagentStart*; **observed** (no `model` key in the log).
- Exit 2 on a `PreToolUse` hook = deny with stderr as the reason. — **static**, hooks → *PreToolUse decision control*.

## 3. Workflow tool: what a hook sees

- `PreToolUse` matches `Workflow` and receives one call with `tool_input` = the Workflow inputs (`script`/`name`/`scriptPath`/`args`/`resumeFromRunId`). The model for each `agent()` is inside the script text, not a structured field. — **observed** (`tool_input` contained `script`) and **static** (tools-reference / Agent SDK *Workflow* input table).
- **The individual `agent()` calls inside a running workflow produced no `PreToolUse` event for `Agent`.** Probe script spawned two agents (`model: 'haiku'` and `model: 'sonnet'`); the log has exactly one `PreToolUse` for `Workflow` and no `PreToolUse` for `Agent` from the workflow. — **observed**.
- Inner agents **do** fire `SubagentStart`, with `agent_type: "workflow-subagent"` and a fresh `agent_id`, and **no `model`**; there is no way to tell from the event which model each got. — **observed**.
- Consequence: a `PreToolUse` hook can deny the whole `Workflow` call (same deny mechanism as §2; **inferred** for Workflow specifically, the probe only used `allow` on it) or inspect/regex the `script` string for `model:` options, but it cannot gate or rewrite each `agent()` model structurally. — **inferred** from the above.
- `PreToolUse` `allow` on the `Workflow` call was enough to start it in `-p` without a prompt. — **observed**; **static** (workflows → *Approve the plan before it runs*; not honoured in plan mode).
- The tool calls the workflow's agents make (Bash, Read, …) go through "the same permission checks" as any other call. — **static**, workflows.md. Whether those fire `PreToolUse` with `agent_id` set was not checked; **unknown**.
- Workflow-agent model order = subagent order, with the script's named model counted as the per-invocation `model`; with nothing assigned the agent runs on the session model. `CLAUDE_CODE_SUBAGENT_MODEL` applies to workflow agents; `…_FORCE=1` forces it. — **static**, workflows.md ("Claude Code picks each workflow agent's model…") and sub-agents → *Run every subagent on one model*. The probe's outputs ("Hi" vs "Hi!") do not prove which model ran; the model of each probe agent was **not verified**.

## 4. Default sub-agent model and inheritance

- `CLAUDE_CODE_SUBAGENT_MODEL` exists. Doc: "The default model for subagents, agent team teammates, and workflow agents that aren't assigned a model another way. Accepts an alias such as `haiku` or a full model name." Setting it to `inherit` equals unset. — **static**, env-vars.md.
- Precedence (first wins): (1) per-invocation `model` parameter on the Agent call (alias only, not full ID or `inherit`); (2) `model` in the subagent definition frontmatter (incl. `inherit`); (3) `CLAUDE_CODE_SUBAGENT_MODEL`; (4) the parent conversation's model (the spawning subagent's, for nested). — **static**, sub-agents → *Choose a model*. Before v2.1.251 the env var overrode both (1) and (2).
- It can be set in a settings file's `env` block. — **static**, sub-agents → *Run every subagent on one model*.
- **Force:** `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (≥ 2.1.257) makes the one model apply to every subagent, teammate and workflow agent; the definition's `model` field is ignored and Claude "can't pass a model when it starts a subagent". Forks and skills run in a subagent with `model: inherit` still follow the parent. — **static**, same section; env-vars.md.
- **Gotcha:** `CLAUDE_CODE_SUBAGENT_MODEL` alone does **not** change the built-in Explore and Plan subagents. FORCE alone ⇒ subagents use the main model, except Explore, which uses its built-in model. — **static**, sub-agents (both quotes).
- Built-in inheritance: Plan and general-purpose inherit the parent conversation's model. **Explore** is the parent's model, except that when the parent runs Fable, Explore runs on the `opus` alias (subscription / Console / `ANTHROPIC_BASE_URL` gateway) or stays on Fable (Bedrock, Vertex-style, Foundry, etc.). A user/project subagent named `Explore` overrides the built-in. — **static**, sub-agents → *Built-in subagents*.
- A family alias in `model` (e.g. `opus`) resolves to the **parent's** model when the parent is in the same family, so `model: opus` from an Opus 4.7 parent runs 4.7, not the alias's newest. — **static**, sub-agents → *Which version a model alias selects*.
- An `availableModels` allowlist can substitute a different model for a blocked one (order in sub-agents → *When an allowlist blocks a subagent model*). — **static**.
- A mod's `agent.spawn` hook can set the model in place of the per-invocation parameter. — **static** (one sentence in sub-agents → *Choose a model*); mods are not otherwise researched here.
- Related: `CLAUDE_CODE_SUBAGENT_EFFORT` sets default effort for subagents and workflow agents (≥ 2.1.315). — **static**, env-vars.md.
- I did not run a spawn with each setting to see the model that actually ran. — **unknown** (observed only via `resolvedModel`, which the probe did not log).

## 5. Deny `AskUserQuestion` and `Skill`; slash commands and `UserPromptSubmit`

- `PreToolUse` matches `AskUserQuestion` by name (listed among built-in tools). Deny is the same mechanism. Note that for `allow` it needs `updatedInput`; `deny` needs nothing extra. — **static**, hooks → *PreToolUse*, *decision control*.
- `AskUserQuestion` was **not offered to the model in my `-p` probe** (Claude had to ToolSearch for it and concluded it didn't exist); docs: in `-p` it is offered only with a permission host. So the deny on it is **not observed**. — **observed** (absence) / **static** (reason, hooks → *AskUserQuestion*, headless).
- `PreToolUse` matcher `Skill` **works**: deny blocked `Skill` with `skill: "research"`, and Claude saw `PreToolUse:Skill hook error: PROBE-DENY: Skill blocked`. `tool_input` is `{"skill":"research"}`. — **observed**.
- Typed `/skillname` **bypasses `PreToolUse` for `Skill`**; it goes through `UserPromptSubmit`, then `UserPromptExpansion`. — **static**, hooks → *UserPromptExpansion*.
- A typed slash command reaches `UserPromptSubmit` as **plain text exactly as typed** (not the expanded skill body): `"prompt": "/grill-with-docs probe-arg"`. Blocking it with `{"decision":"block","reason":"…"}` stopped the run; the message ended with `Original prompt: /grill-with-docs probe-arg` (suppress with `suppressOriginalPrompt`). — **observed** (`-p`); **static** (hooks → *UserPromptSubmit*: "the hook receives that line as you typed it rather than the expanded skill content"). `UserPromptExpansion` was registered in the probe but the block happened first, so its payload was **not observed**; the docs give `command_name`, `command_args`, `command_source`, `expansion_type` and a matcher on `command_name`.
- `UserPromptSubmit` also fires for non-typed input: scheduled/`/loop` firings, a background subagent or workflow reporting back, messages from other sessions. In the probe a second `UserPromptSubmit` fired whose prompt was a `<task-notification>` for the workflow completion. — **observed**; **static** (hooks → *UserPromptSubmit*). A `UserPromptSubmit` hook that blocks on an unexpected pattern could therefore swallow those.
- A pasted prompt arrives expanded, wrapped in `<pasted_content id="…">` lines in sessions where that marking is on. — **static**.

## Gaps and caveats

- Everything "observed" was in `-p` mode with `--model sonnet` on 2.1.337; the interactive session may differ (notably `SessionStart.model`, `AskUserQuestion` availability, `UserPromptExpansion`).
- Hook order: when several hooks decide differently on `PreToolUse`, `deny > defer > ask > allow`. — **static**.

## FOR ANDRE

1. **Per-agent model gating inside a Workflow is not possible with hooks today** (§3). The only levers are: deny/allow the `Workflow` call, regex the script text, or use `CLAUDE_CODE_SUBAGENT_MODEL` + `_FORCE=1` (forces one model onto *all* subagents and workflow agents, defeats per-stage choice). Which do you want for the "one fable team" goal?
2. **`SessionStart.model` was missing in a `-p` startup**; I did not test an interactive session. If the design needs the main-session model at start, do you want me to check interactively, or use `PostModelSwitch` (fires on resume/fallback too)?
3. Do you want the `Explore` quirk handled? Under a Fable parent, built-in Explore runs on Opus (subscription path), and `CLAUDE_CODE_SUBAGENT_MODEL` alone won't change it (§4).
4. Not tested and worth a follow-up if relied upon: `AskUserQuestion` deny interactively, `updatedInput` forcing `model` on Agent, `UserPromptExpansion` payload, and the model workflow agents actually ran on (the log has no `resolvedModel`).
