# BDD First

BDD First is an [Agent Skill](https://agentskills.io/specification) for agreeing on observable behaviour before changing production code. Codex and Claude Code install the same skill through their own plugin marketplaces. The skill needs no MCP server or host-specific tools.

## Install

### Codex

```sh
codex plugin marketplace add chloelaucodes/bdd-first
codex plugin add bdd-first@chloe-local-plugins
```

Start a new Codex session and try: **Use `$bdd-first` and interview me about this ticket.**

### Claude Code

```sh
claude plugin marketplace add chloelaucodes/bdd-first
claude plugin install bdd-first@chloe-local-plugins
```

Start a new Claude Code session and enter `/bdd-first:bdd-first` with your ticket.

### GitHub Copilot and other agents

Copy the [`bdd-first` skill folder](plugins/bdd-first/skills/bdd-first) into a skills directory your agent supports. For example, use `.github/skills/bdd-first/` in a project using [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills). Ask the agent to use the **bdd-first** skill and interview you about the ticket.

## How it works

1. The agent reads the ticket and existing behaviour, then drafts a few Gherkin scenarios. In interview mode, it reviews related scenarios with you one behaviour at a time.
2. Review and explicitly approve the full set of behaviours before the agent plans or implements the change.
3. The agent reuses your Gherkin runner or finds the smallest Cucumber setup that fits the project. It runs the approved examples against the current behaviour, makes the change, and reruns them. The final report shows the baseline and result for each example.

For example, if a catalogue has no product name, agree on what should appear in the order confirmation. An existing example can already pass, while the new fallback example should fail for the expected reason before the fix. A test setup failure is reported separately.

This workflow is most useful when the expected behaviour is knowable, such as for fallbacks, validation, and state changes.

## Maintain

Edit [the shared skill](plugins/bdd-first/skills/bdd-first/SKILL.md) in this repo. Both marketplaces point to the same plugin folder. Open changes as pull requests, bump the [portable manifest](plugins/bdd-first/plugin.json) and [Claude manifest](plugins/bdd-first/.claude-plugin/plugin.json) to the same version, and tag the release.

For a smoke test, use a small ticket with one existing behaviour and one new fallback. Confirm the agent waits for approval, then reports the existing case as already passing and the fallback as failing for the expected reason before implementation.

After a release, refresh the marketplace and update your installed plugin. For a manually copied skill, replace your local copy with the release's skill folder.

```sh
codex plugin marketplace upgrade chloe-local-plugins
codex plugin add bdd-first@chloe-local-plugins
```

```sh
claude plugin marketplace update chloe-local-plugins
claude plugin update bdd-first@chloe-local-plugins
```
