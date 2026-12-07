# Policy lives outside the plugin

herdr-lock is published in Herdr's plugin directory, so anything it ships applies to every user. The one-main-tab setup (a pinned main model, required worker models, a model deny list, worker tabs that cannot question the user) is one user's policy, not a property of Herdr. We decided that the plugin ships only the mechanisms, each inert until `~/.config/herdr-lock/policy` provides values, and that with no policy file the plugin behaves exactly as 1.2.1. The policy file is a single `KEY=value` file rather than `~/.claude/settings.json`'s `env` block because the Herdr launcher action and a `herdr-worker` run from a plain shell never see Claude's settings, and every reader (hooks, `herdr-worker`, the launcher) must agree on one source.

## Considered Options

- Hard-code the policy in the plugin: changes behaviour for every user and ties the plugin to one model vendor's naming.
- `env` in `~/.claude/settings.json`: reaches only processes Claude starts; the launcher runs outside Claude.
- Per-repo `CLAUDE.md` text: instructions, not enforcement; the point of this change is hooks.

## Consequences

Once users have policy files, renaming a key is a breaking change; keys are documented in the README and new keys default to "unset means as before".
