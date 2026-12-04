---
name: bdd-first
description: Use when asked for bdd-first, or when a ticket needs agreement on observable behaviour through Gherkin examples before implementation. Fits deterministic rules such as fallbacks, validation, and state changes. Skip for pure refactors, exploratory design, and work without a known expected outcome.
---

# BDD first

Make the behaviour reviewable while it is still cheap to change. Use the agreed scenarios to guide implementation and verify the result.

## Phase 1 — Agree on behaviour

1. Read the ticket, related specs, and existing feature files. Find the observable outcome and the decisions that are still open.
2. Draft a small Gherkin `.feature` file using the repository's vocabulary and conventions. Write each scenario around a meaningful rule using Given for context, When for the action, and Then for the observable result. Include fallbacks, failures, or boundaries where the expected outcome differs. Use a Scenario Outline when several inputs exercise the same rule.
3. Present the proposed scenarios and call out unresolved decisions. If the repo has an established place for feature files and edits are in scope, put the draft there. Otherwise show it in chat.
4. **Stop and wait for explicit approval of the proposed behaviour.** During review, revise scenarios as requested. Leave implementation planning, step definitions, and production code for phase 2. If the user supplies explicitly approved scenarios that cover the current scope, use those as the baseline and proceed to phase 2.

Prefer outcomes a customer, caller, or downstream system could observe. For example, when the catalogue cannot supply a product name, specify the agreed confirmation the buyer should receive. If the fallback wording is undecided, flag it for review.

### Interview mode

When the user says “interview me” or asks to work through the scenarios together, use this review loop in phase 1. Read the available context first, then ask one focused question at a time about decisions the context does not settle.

1. Group related scenarios by behaviour or business rule, such as confirmation rendering, catalogue fallback, or input validation. Start with the cluster whose decisions inform the rest.
2. For each cluster, ask for concrete examples and clarify the expected outcomes. Once there is enough information, show the proposed Gherkin and call out any remaining assumptions or gaps. Ask the user to validate the scenarios for that cluster before moving on. Revise and recheck any changed expectations. Carry explicitly deferred cases forward as open questions.
3. After the last cluster, summarise the agreed rules and any deferred cases. Check for conflicting expectations between clusters, then ask for explicit approval of the overall scope before implementation. Agreement on an individual cluster only validates its behaviour.

## Phase 2 — Implement and verify

Start by checking how the project runs tests locally and in CI. If it already has a Gherkin runner, reuse it. Otherwise, assess which Cucumber integration fits the project's language, build tool, and existing test framework. Use the smallest setup that runs an approved scenario through the project's normal test command. Add new test infrastructure when it fits the agreed scope. If it would require a broader CI or build change, surface that decision before proceeding with the setup.

1. Tie the implementation plan to the approved scenarios. Implement or reuse the step definitions first, then run the scenarios against the current behaviour before changing production code. Use `RunCucumberTest` where the repo defines it.
2. Record the baseline for each scenario and each Scenario Outline example. Mark a case **Red** only when it runs and fails for the expected behavioural reason. Record cases that already pass as **Already green**, and compilation, setup, or unrelated failures as **Blocked** with the reason. If a new entry point needs minimal wiring before the scenario can run, add that wiring and record the first runnable result.
3. Make the smallest production change that satisfies the scenarios, then rerun them and any relevant regression checks. If you discover a case that would change the approved behaviour, bring it back for review before implementing that change.

In the final report, show one row per scenario or outline example with **Baseline** and **After change** results. Include the observed mismatch for red cases, the test commands used, and any blocked, deferred, or unrun checks. Reuse the review cluster names when applicable. A single run per checkpoint is enough when the runner reports individual results.
