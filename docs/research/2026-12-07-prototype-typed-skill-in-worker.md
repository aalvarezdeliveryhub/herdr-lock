# Prototype: can a worker tab run a user-only skill, and can it be stopped from asking the user?

Run 2026-12-07 from the main tab, Claude Code 2.1.337, Herdr 0.9.5, three throwaway Sonnet worker tabs (`herdr-worker -a "--permission-mode auto --model claude-sonnet-5-5 …"`), each closed afterwards. All rows are **observed**.

## Question 1: does a task that starts with a slash run that skill in the worker?

The skill under test was `/handoff` (Matt Pocock's, `disable-model-invocation: true`, so the model cannot start it through the Skill tool; it only runs as typed input). Its output has a recognisable shape (a "written <date>" line, a "Suggested skills" section, a file in `$TMPDIR`).

- **Route A, `herdr agent prompt`** (what `herdr-worker` does today): task `"/handoff"`, to which `herdr-worker` appends its two-line report instruction, so the pasted text is multi-line and starts with `/handoff`. The worker ran the skill: its report is a handoff document in the skill's format (timestamp warning, state of the repo, suggested skills). A multi-line paste whose first line is the command is enough.
- **Route B, Claude's initial prompt argument** (`claude … "/handoff"` typed by `herdr agent start`, then the task sent as a second prompt): the worker also ran the skill and wrote `$TMPDIR/herdr-lock-handoff-2026-12-07.md` in the skill's format. Less conclusive than A, because the task text mentioned the skill by name, but the model cannot invoke a user-only skill itself, so the argument is the only way it could have run.

Consequence: `herdr-worker` needs no new flag for this. A task whose first line is `/<skill> <args>` runs the skill in the worker tab, with the rest of the task as context. Route A is the one to rely on; Route B is a fallback.

Side observation: after the skill finished, both tabs showed `/grill-with-docs` pre-typed in the input box (not submitted). Likely Claude Code's suggested-next-command behaviour reacting to the handoff's "Suggested skills" section; harmless, but a worker that later receives a prompt gets it appended after that text, so `herdr-worker` should keep sending prompts as a single bracketed paste plus Enter (it does).

## Question 2: does a PreToolUse deny on `AskUserQuestion` hold in an interactive worker?

Settings passed with `--settings`, one PreToolUse hook on matcher `AskUserQuestion` returning `permissionDecision: deny` with a reason. Task: ask the user whether they prefer blue or green.

The worker called the tool once, was refused, saw exactly `PreToolUse:AskUserQuestion hook error: PROTO-DENY: workers do not ask the user; put the question under FOR ANDRE in your report`, did not retry, and put the question under `FOR ANDRE` in its report. The research had this as not observed in `-p` mode; it now is, interactively.

## Not tested

- The `Skill`-tool and typed-slash denies for interactive skills (research observed both in `-p` mode; same mechanism).
- `PreModelSwitch` deny.
