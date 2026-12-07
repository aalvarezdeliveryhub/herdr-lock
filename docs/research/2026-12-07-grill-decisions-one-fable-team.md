# Grill record: the one-main-tab setup (2026-12-07)

Decisions from the `/grill-with-docs` session on `feat/one-fable-team`, written down so a PM worker can write the spec and tickets from a file rather than from the chat. Terms are those of `GLOSSARY.md`. Facts come from `docs/research/2026-12-07-claude-code-hooks-and-models.md`, `docs/research/2026-12-07-herdr-agent-env-and-args.md` and `docs/research/2026-12-07-prototype-typed-skill-in-worker.md`; ADR 0001 records why the policy lives outside the plugin.

## Goal

One session per Herdr workspace, the **Main tab**, talks to the user, opens every other tab and runs the interactive skills. Every **Worker** runs an explicitly chosen model the user's **Policy** does not deny. Workers never ask the user; questions go under `FOR THE USER` in their report. Enforced by hooks in the herdr-lock plugin, inert without a policy file, so the published plugin changes nothing for users who have none.

## Decided by the user before the grill (fixed)

- The main model is pinned by the user's policy (for this user, `claude-fable-5-1`; the alias `fable` is a different version). The plugin never names a model.
- Only the Main tab opens tabs. A PM worker recommends dispatches in its report; the Main tab opens them.
- One Main tab per project workspace, not per machine.
- Enforcement lives in the herdr-lock plugin, one branch (`feat/one-fable-team`), one PR per ticket, nothing merges without the user's explicit "merge".

## Decisions from the grill

1. **Launcher.** The user's saved default model stays a non-denied model (reverted to `opus[1m]`). The main model is reached only through the **Launcher**: a Herdr workspace action (`herdr-lock: start main`) and a `herdr-lock-main` command for a shell alias. Both read the policy, create the tab with `--env HERDR_LOCK_ROLE=main --env HERDR_LOCK_MODEL=<main model> --env CLAUDE_CODE_SUBAGENT_MODEL=<policy sub-agent model>` and start Claude with `--model <main model>`.
2. **Policy file.** One sh-sourceable `KEY=value` file at `~/.config/herdr-lock/policy`, read by the hooks, `herdr-worker` and the launcher. Keys: `HERDR_LOCK_MAIN_MODEL`, `HERDR_LOCK_REQUIRE_MODEL` (1 = `-m` required for Claude workers), `HERDR_LOCK_WORKER_MODEL_DENY` (space-separated globs matched against aliases and ids, e.g. `fable claude-fable-*`), `HERDR_LOCK_SUBAGENT_MODEL` (stamped as `CLAUDE_CODE_SUBAGENT_MODEL`), `HERDR_LOCK_WORKER_DENY_SKILLS` (replaces the shipped interactive list). No file = 1.2.1 behaviour. The README documents the keys; no values ship.
3. **`herdr-worker -m <model>`.** Applies to Claude workers only (other kinds keep `-a`). Under `HERDR_LOCK_REQUIRE_MODEL=1` a Claude worker without `-m` is refused (exit 2, message names the option). A model matching the deny list is refused whether it arrives through `-m` or inside `-a` (`--model x`, `--model=x`). The model goes to Claude as `--model <id>`; the tab is created with `--env HERDR_LOCK_ROLE=worker --env HERDR_LOCK_MODEL=<id>` and the policy's `CLAUDE_CODE_SUBAGENT_MODEL`. Herdr only accepts env at tab creation (`agent start` has no `--env`; the caller's env is not forwarded), which is why the stamp happens there.
4. **No role = Main tab.** A session without `HERDR_LOCK_ROLE` (typed `claude`, desktop app, `claude -p`) gets main-tab behaviour and no worker restrictions; only the launcher registers a seat.
5. **Sub-agents (Matt Pocock's skills' own design is kept).** The built-in `Agent` tool is allowed in every tab when its `model` is not denied. A missing `model` is allowed when the tab has `CLAUDE_CODE_SUBAGENT_MODEL` (precedence per-call > definition > env > parent, so it resolves to the policy's sub-agent model) and denied otherwise, with a message naming the allowed aliases. `fork` runs on the parent model, so it is denied in a tab whose `HERDR_LOCK_MODEL` is denied (the main tab) and allowed elsewhere. `Workflow` is allowed when the tab has the env default and the script text names no denied model; hooks cannot see per-`agent()` models. Delegated *tasks* still go to Workers via `herdr-worker`; sub-agents are a skill's internal helpers, not workers. The session rule text changes to say so.
6. **Worker tabs lose the user-facing surface only.** Under the policy, in a tab with `HERDR_LOCK_ROLE=worker`: `AskUserQuestion` denied (observed interactively); the interactive skills denied through the `Skill` tool and when typed (`UserPromptSubmit` on a prompt whose first line starts with `/<name>`), shipped default list `grill-with-docs grilling grill-me wizard to-questionnaire`, matched on the last segment of the skill name so `mattpocock-skills:grilling` and a repo's `grilling` are alike; `/model` to a denied model refused through `PreModelSwitch`. Deny messages say: put the question under `FOR THE USER` in your report. The `UserPromptSubmit` check must not touch task notifications or other non-typed prompts.
7. **One Main tab per workspace.** The launcher records the main tab it created in the plugin state dir keyed by workspace id (pane id, agent name). On the next run it checks the pane still hosts an agent and refuses with "main already running in tab X"; a stale record is cleared. No model sniffing: `SessionStart` rarely carries `model`.
8. **Where text lives.** The plugin's `herd` skill and README carry the generic conventions: worker report format `VERDICT / GATE / FINDINGS / FOR THE USER / LEDGER`, "questions go in the report", the `-m` option and policy keys. The user's routing table, main model, PM and judge roles stay in the user's own templates and global notes, never in the plugin.
9. **Role-to-skill contract (user's side, not the plugin's):** Main tab runs `/grill-with-docs`, `/prototype`, `/research`; a PM worker runs `/to-spec` then `/to-tickets` as typed tasks and reports issue numbers and a dispatch order; judges run `/research`, `/domain-modeling`, `/code-review`; implementation workers run `/implement #n` (which calls `/tdd`, `/code-review`, `/pr`) in their own worktree; `/retro` is typed by the user after merge.
10. **Version 1.3.0**, a minor release: nothing changes without a policy.

## Prototype results

A task whose first line is `/<skill> <args>` runs that skill in the worker tab through `herdr agent prompt`, the route `herdr-worker` already uses, even with the report instruction appended; Claude's initial prompt argument also works. A PreToolUse deny on `AskUserQuestion` holds interactively and the model moves the question to its report. No prototype waiver is needed.

## Seams for testing (proposal for the spec)

- `test/run-tests.sh` already drives `scripts/herdr-guard` with hook JSON on stdin and `bin/herdr-worker` against `test/fake-herdr.py`; the new hooks (a `herdr-policy-hook` script fed PreToolUse / UserPromptSubmit / PreModelSwitch JSON with `HERDR_LOCK_*` and a temp policy file in the env) and the new `herdr-worker` options (`-m`, deny list, `--env` stamping, visible in the fake's log) test at the same seams. Policy parsing is one shared shell function tested through those scripts, not on its own.
- The launcher is tested against the fake Herdr too (tab create with env, agent start args, state file, refusal when the recorded pane still has an agent).
- `test/live-checks.sh` gets one case per interactive guarantee that only a real session shows: typed skill in a worker tab, `AskUserQuestion` deny, the rule text.

## Out of scope

Anything naming a specific model in the plugin; per-`agent()` gating inside `Workflow`; changing Matt Pocock's skills; Herdr changes.
