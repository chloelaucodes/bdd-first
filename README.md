# BDD First

BDD First is a Codex plugin for agreeing on observable behaviour before changing production code. It packages a single skill and needs no MCP server.

## Install

```sh
codex plugin marketplace add chloelaucodes/bdd-first
codex plugin add bdd-first@chloe-local-plugins
```

Start a new Codex session and try: **Use `$bdd-first` and interview me about this ticket.**

## How it works

1. Codex reads the ticket and existing behaviour, then drafts a few Gherkin scenarios. In interview mode, it reviews related scenarios with you one behaviour at a time.
2. Review and explicitly approve the full set of behaviours before Codex plans or implements the change.
3. Codex reuses your Gherkin runner or finds the smallest Cucumber setup that fits the project. It runs the approved examples against the current behaviour, makes the change, and reruns them. The final report shows the baseline and result for each example.

For example, if a catalogue has no product name, agree on what should appear in the order confirmation. An existing example can already pass, while the new fallback example should fail for the expected reason before the fix. A test setup failure is reported separately.

This workflow is most useful when the expected behaviour is knowable, such as for fallbacks, validation, and state changes.

## Maintain

Edit [the skill](plugins/bdd-first/skills/bdd-first/SKILL.md) in this repo. Open changes as pull requests and bump the [plugin manifest version](plugins/bdd-first/plugin.json) when releasing them. Tag the release with the matching version, such as `v0.1.0`.

For a smoke test, use a small ticket with one existing behaviour and one new fallback. Confirm the agent waits for approval, then reports the existing case as already passing and the fallback as failing for the expected reason before implementation.

After a release, refresh the marketplace and update the installed plugin:

```sh
codex plugin marketplace upgrade chloe-local-plugins
codex plugin add bdd-first@chloe-local-plugins
```
