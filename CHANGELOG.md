# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- **English translation** — translated all skills, references, and docs from Korean to English, and pointed all repository links to `seanGSISG/harness`
- **Removed v1 material** — deleted the v1 → v2 migration guide, the Phase 0 v1 detection step, and v1 comparisons in the docs. The checks that reject removed APIs (`TeamCreate`, `TeamDelete`, experimental flags) in generated outputs stay

## [2.1.0] - 2026-09-26

### Changed

- **Model policy overhaul: "inherit the session model by default" → "choose a tier by task characteristics"** — when you define an agent, choose per agent by 4 criteria (task complexity, work duration, autonomy, response speed): fable (the hardest tasks, where the agent makes a plan and runs autonomously for a long time) / opus (design, code generation, complex analysis, cross-verification) / sonnet (everyday tasks such as log analysis, format conversion, simple collection). Keep the principles: if in doubt, choose sonnet; no blanket setting without a reason
- **Skill text cleanup** — removed translationese from the harness skill body and its 9 references, and made the terms consistent
- **Version consistency synced to 2.1.0** — aligned `.claude-plugin/plugin.json`, `marketplace.json`, and the README badge to 2.1.0

### Added

- **`references/model-selection-guide.md`** — a detailed guide: the core role, suitable tasks, and selection situations for each tier, the criteria that separate the tiers, and the rules for applying them in a harness (decide per task, separate the layers, apply per workflow phase)
- **Output language rule** — the generated agents, skills, and orchestrators are written in the language the user uses in the conversation, not in the language of the skill documents (#28)
- **Freeze outputs at phase boundaries** — in persistent agent collaboration, before the next phase starts, confirm all completion reports, announce the freeze, and record output hashes to check again in the final verification (#53)
- **Duplicate review of agents and skills** — before you make a new agent or skill, check whether it overlaps with an existing one; if it overlaps, extend the existing one (#17)

### Fixed

- **Identify failures that a retry does not fix** — do not retry on usage limit exhaustion, expired authentication, or permission denial; use the partial outputs to check how far the work got, record what is missing in a file, and report. The orchestrator fills in only facts it has confirmed and does not guess to fill in the agent's judgment (#53)
- **Cautions when you set `tools:`** — the issue where Edit is missing from an agent that fixes outputs, and the issue where deferred-loading tools may not be injected (#53)
- **Install command error** — changed `harness@harness` to `harness@harness-marketplace` in the README and quickstart (#46)
- **Marketplace owner email** — kept the main branch value for `owner.email`, which had reverted to an empty value on the v2 branch

## [2.0.0] - 2026-07-19

Ground-up rebuild for the current Claude Code runtime: the experimental Agent Teams API is gone, and the Workflow tool handles deterministic orchestration.

### Breaking / Fixed

- **Removed `TeamCreate`/`TeamDelete`/`team_name` completely** — these APIs do not exist in the current runtime. Rewrote all templates with the structure of the session's single implicit team + `Agent(name:)` + `SendMessage`.
- **Removed the dependency on `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`** — deleted the flag instructions document (`docs/experimental-dependency.md`) and all references to it. v2 works without the flag
- **Dropped the policy that forced `model: "opus"` on all agents** — inheriting the session model is the default. Set an override explicitly only when there is a reason (cost savings for mechanical work / the hardest verification)
- **Deleted the "one team per session" constraint and the team reconfiguration procedure** — the constraint itself no longer exists

### Added

- **Three-way execution mode system** — workflow orchestration (new) / persistent agent collaboration / sub-agent delegation. Redefined the mode selection criterion from "team size" to **"determinism of the control flow"**
- **Workflow orchestration mode** — based on the `Workflow` tool: `pipeline()`/`parallel()`, structured output schemas (no parsing needed), scale adjustment linked to `budget`, partial re-runs with `resumeFromRunId`, custom `agentType`, `isolation: worktree`
- **Quality pattern catalog** — adversarial verification, multi-perspective verification, judge panel, loop-until-dry, multi-angle sweep, completeness critic, no silent caps
- **`skills/evolve` (`/harness:evolve`)** — a 5-step evolve skill: collect the delta → classify the feedback type → generalize and apply → update the change history → report the evolution. Includes detection of observation-based evolution signals (repeated feedback, traces of orchestrator bypass)
- **New references** — `execution-modes.md` (three modes), `workflow-recipes.md` (6 script skeletons + a checklist of 12 pitfalls)
- **Added "structured return" to the data passing protocol** — type-safe passing based on the workflow schema is the recommended v2 default
- **Workflow-based A/B tests** — a recipe that builds skill verification (with/without) as a workflow script
- **Agent definition extensions** — front matter `tools` (tool restrictions, for example for read-only reviewers), standardized `When Called Again` section

### Changed

- **Mapped a recommended v2 execution mode to each of the 6 patterns** — fan-out/pipeline: workflow first; supervisor: persistent + tasks; hierarchical delegation: workflow with 1 level of nesting; and so on
- **Rewrote all 3 orchestrator templates** — A: workflow (reconnaissance → execution → synthesis, with run_meta/resume), B: persistent (spawn + tasks + feedback loop), C: sub-agent
- **Reorganized Phase 7** — operation/maintenance stays in the harness skill; evolution (applying feedback) moved to the evolve skill
- Added removed-API checks and workflow pitfall checks to the output checklist
- Reworked `references/agent-design-patterns.md` into `team-patterns.md` (absorbs the quality patterns), rewrote the 5 examples in `team-examples.md` in v2 syntax

### Removed

- **Removed marketing/site assets** — `harness_banner.png`, `harness_icon.png`, `harness_social.png`, `harness_team.png` (about 9MB in total), `index.html` (landing page), `privacy.html`
- **Removed repository operation by-products** — launch campaign `_workspace/` outputs, marketing agent definitions (`.claude/agents/launch-strategist` and others), `docs/experimental-dependency.md`
