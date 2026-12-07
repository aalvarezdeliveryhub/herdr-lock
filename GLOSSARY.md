# herdr-lock

The vocabulary of a Herdr workspace in which one Claude session delegates to others. herdr-lock exists to keep every delegated agent in its own tab of that workspace and, with a policy, to keep the seat that talks to the user unique.

## Language

**Main tab**:
The one session in a workspace that talks to the user, opens every other tab, and runs the interactive skills. Started by the **Launcher**.
_Avoid_: orchestrator session, head agent, seat

**Worker**:
An agent opened by the **Main tab** with `herdr-worker`, in its own tab of the same workspace, to carry out a delegated task. It never addresses the user: questions go in its report.
_Avoid_: subagent, helper, pane

**Sub-agent**:
An in-process agent a skill starts with Claude Code's own Agent tool inside the tab where the skill runs, such as a code review's two reviewers. Allowed in any tab with an explicit model the **Policy** does not deny; not a **Worker**.
_Avoid_: background agent, fork

**Role**:
Which of **Main tab** or **Worker** a session is. Set in the tab's environment when the tab is created, which is the only moment Herdr lets it be set.

**Policy**:
One user's settings for herdr-lock, kept in `~/.config/herdr-lock/policy` and never shipped with the plugin. Without a policy, the plugin's **Mechanisms** behave as before.
_Avoid_: config, preferences, rules

**Mechanism**:
A behaviour the plugin ships for every user (a guard, a required option, a deny list) whose values come from the **Policy**.

**Launcher**:
The one entry point that starts a **Main tab**: the plugin's Herdr action and the matching shell alias, both applying the **Policy**'s main model.
