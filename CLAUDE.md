# herdr-lock — Operating Notes for Claude

Project memory (`~/.claude/projects/.../memory/MEMORY.md`) is auto-loaded and carries canonical state. Read it before assuming.

herdr-lock is a Claude Code plugin (`.claude-plugin/`, `hooks/`, `scripts/`, `bin/herdr-worker`) plus a Herdr plugin manifest (`herdr-plugin.toml`, `herdr/`) that keeps every agent Claude starts in its own Herdr tab, in the spawning session's workspace and folder. It is shell scripts with no build step. `test/run-tests.sh` tests against a stand-in Herdr; `test/live-checks.sh` runs real `claude -p` sessions and is run by hand. Releases are version bumps in `.claude-plugin/plugin.json`, `herdr-plugin.toml` and `CHANGELOG.md`; the `herdr-watch` workflow re-tests against each new Herdr release. The plugin is published in Herdr's plugin directory, so it carries general mechanisms only: policy for one person's setup belongs in that person's own config, never here.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`aalvarezdeliveryhub/herdr-lock`, `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Operating mode (locked 2026-12-07)

Every code or planning task runs this sequence. No step is skipped on judgement; a step is skipped only by writing the waiver where the next step's artifact would have been. The main session orchestrates; workers (Opus for analysis and implementation, Sonnet for reading and mechanical lanes) do the long work — in Herdr worktrees under `.worktrees/` when `HERDR_ENV=1`, otherwise as background Agent workers — one branch and one PR per ticket. Merges happen only on Andre's explicit per-PR "merge" instruction, after CI is green; never merge on judgement.

1. **`/grill-with-docs`** — one question at a time, facts looked up not asked, a recommendation with every question, glossary terms written to `GLOSSARY.md` the moment they resolve.
2. **Research file** — every diagnostic, replay, or third-party fact-finding done during the grill is written to `docs/research/<date>-<topic>.md` and committed. Use `/research` for outside sources. Anything carrying personal data or secrets stays untracked and is named by the file that cites it.
3. **`/prototype`** — only when a question cannot be settled on paper. The waiver is one line in the spec: "No prototype: <reason>."
4. **`/to-spec`** — always. Published as a GitHub issue labelled `ready-for-agent`. The spec, not the chat, is what workers build from.
5. **`/to-tickets`** — always when the work is more than one PR. One issue per ticket with its blocking edges. One PR: the spec issue is the ticket.
6. **`/implement`** per ticket in a worker: TDD red first, `/code-review` two-axis before the worker reports, findings fixed before push. The PR body links the ticket.
7. **Verification is the exact commands, run by the orchestrator before push:** `test/run-tests.sh` — the `test` job in `.github/workflows/test.yml`, which runs `herdr --version` then `test/run-tests.sh` with a real `herdr` on the PATH. Anything touching `hooks/`, `scripts/herdr-lock-session` or `scripts/herdr-workers-rule.md` also runs `test/live-checks.sh` (fresh `claude -p` sessions; not in CI). Never substitute a nearby command.
8. **Close-out** — Andre says "merge" for the PR; the orchestrator merges it (CI green). Merging does not deploy: users get the change through `claude plugin update herdr-lock` or the Herdr setup pane, so a user-visible change also bumps the version and `CHANGELOG.md`. The orchestrator verifies the result, closes the tickets with what was verified, updates memory, and cleans up worktrees and workers. Follow-ups discovered during verification become tickets, not chat.

**Gate:** before spawning any implementation worker, the orchestrator states the research file path, the spec issue number, and the ticket numbers. If any is missing, produce it first.

**Direct answers, no sequence:** informational questions, config tweaks reviewed inline, memory recall, status checks, lookups. "Show me code" runs the sequence; "explain, decide, tweak" does not.

## Standing repo rules

- Never commit to main.
- The guard (`scripts/herdr-guard`) and the session rule (`scripts/herdr-workers-rule.md`) are the product: a change to either needs a test in `test/run-tests.sh` and a version bump.
