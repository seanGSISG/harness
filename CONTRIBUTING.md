# Contributing to Harness

Contributions are welcome. This document is short — it follows principles rather than rules.

## Principles

1. **A skill is a set of instructions for an agent.** Do not put user manuals, marketing copy, or general knowledge that Claude already has into a skill.
2. **Context is a shared resource.** Keep the SKILL.md body under 500 lines and move details to `references/`. Every sentence must justify its token cost.
3. **Explain the why.** Write the reason instead of "ALWAYS/NEVER". When the agent knows the reason, it judges edge cases correctly.
4. **Reference only the current runtime.** Do not put experimental flags, removed APIs (`TeamCreate`, etc.), or hard-coded specific models into a PR. If a runtime change breaks the docs, that is the top-priority fix.

## PR checklist

- [ ] Is the change consistent between SKILL.md and the related references (did you fix only one side)?
- [ ] If the description change affects triggering, did you verify it with should-trigger / near-miss queries?
- [ ] Did you add an entry to CHANGELOG.md?
- [ ] Version consistency: `plugin.json` = `marketplace.json` = README badge

## Issues

- Bug: reproduction prompt + expected/actual behavior + `claude --version`
- Broken runtime compatibility: `compat` label — handled first

## Response targets

- First response to a PR: within 72 hours
- Issue triage: within 48 hours

This is a community commitment, not a paid SLA.
