# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [2.1.0] - 2026-09-26

### Changed

- **Model policy overhaul: "inherit the session model by default" → "choose a tier by task characteristics"** — when you define an agent, choose per agent by 4 criteria (task complexity, work duration, autonomy, response speed): fable (the hardest tasks, where the agent makes a plan and runs autonomously for a long time) / opus (design, code generation, complex analysis, cross-verification) / sonnet (everyday tasks such as log analysis, format conversion, simple collection). Keep the principles: if in doubt, choose sonnet; no blanket setting without a reason
- **Skill text cleanup** — removed translationese from the harness skill body and its 9 references, and made the terms consistent
- **Version consistency synced to 2.1.0** — aligned `.claude-plugin/plugin.json`, `marketplace.json`, and the README badges (EN/KO) to 2.1.0

### Added

- **`references/model-selection-guide.md`** — a detailed guide: the core role, suitable tasks, and selection situations for each tier, the criteria that separate the tiers, and the rules for applying them in a harness (decide per task, separate the layers, apply per workflow phase)
- **Output language rule** — the generated agents, skills, and orchestrators are written in the language the user uses in the conversation, not in the language of the skill documents (#28)
- **Freeze outputs at phase boundaries** — in persistent agent collaboration, before the next phase starts, confirm all completion reports, announce the freeze, and record output hashes to check again in the final verification (#53)
- **Duplicate review of agents and skills** — before you make a new agent or skill, check whether it overlaps with an existing one; if it overlaps, extend the existing one. Ports a contribution merged into v1.x (#17) to the v2 structure

### Fixed

- **Identify failures that a retry does not fix** — do not retry on usage limit exhaustion, expired authentication, or permission denial; use the partial outputs to check how far the work got, record what is missing in a file, and report. The orchestrator fills in only facts it has confirmed and does not guess to fill in the agent's judgment (#53)
- **Cautions when you set `tools:`** — the issue where Edit is missing from an agent that fixes outputs, and the issue where deferred-loading tools may not be injected (#53)
- **Install command error** — changed `harness@harness` to `harness@harness-marketplace` in the README and quickstart (#46)
- **Marketplace owner email** — kept the main branch value for `owner.email`, which had reverted to an empty value on the v2 branch

## [2.0.0] - 2026-07-19

Ground-up rebuild. The experimental Agent Teams API that v1 assumed is gone from current Claude Code, and a new Workflow tool was added for deterministic orchestration. Everything was redesigned to fit these changes in the environment.

### Breaking / Fixed

- **Removed `TeamCreate`/`TeamDelete`/`team_name` completely** — these APIs do not exist in the current runtime. Rewrote all templates with the structure of the session's single implicit team + `Agent(name:)` + `SendMessage`. v1 orchestrators were effectively broken: they called these APIs and silently degraded to a single-agent run
- **Removed the dependency on `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`** — deleted the flag instructions document (`docs/experimental-dependency.md`) and all references to it. v2 works without the flag
- **Dropped the policy that forced `model: "opus"` on all agents** — inheriting the session model is the default. Set an override explicitly only when there is a reason (cost savings for mechanical work / the hardest verification)
- **Resolved the mismatch between the README and reality** — the `/harness:evolve` skill that the v1 README promoted did not actually exist. v2 ships it as a real skill
- **Deleted the "one team per session" constraint and the team reconfiguration procedure** — the constraint itself no longer exists

### Added

- **Three-way execution mode system** — workflow orchestration (new) / persistent agent collaboration (replaces the v1 team mode) / sub-agent delegation. Redefined the mode selection criterion from "team size" to **"determinism of the control flow"**
- **Workflow orchestration mode** — based on the `Workflow` tool: `pipeline()`/`parallel()`, structured output schemas (no parsing needed), scale adjustment linked to `budget`, partial re-runs with `resumeFromRunId`, custom `agentType`, `isolation: worktree`
- **Quality pattern catalog** — adversarial verification, multi-perspective verification, judge panel, loop-until-dry, multi-angle sweep, completeness critic, no silent caps
- **`skills/evolve` (`/harness:evolve`)** — a 5-step evolve skill: collect the delta → classify the feedback type → generalize and apply → update the change history → report the evolution. Includes detection of observation-based evolution signals (repeated feedback, traces of orchestrator bypass)
- **v1 → v2 migration path** — automatic detection of v1 outputs in Phase 0, conversion mapping table in `docs/migration-v1-to-v2.md` + `references/execution-modes.md`
- **New references** — `execution-modes.md` (three modes + migration), `workflow-recipes.md` (6 script skeletons + a checklist of 12 pitfalls)
- **Added "structured return" to the data passing protocol** — type-safe passing based on the workflow schema is the recommended v2 default
- **Workflow-based A/B tests** — a recipe that builds skill verification (with/without) as a workflow script
- **Agent definition extensions** — front matter `tools` (tool restrictions, for example for read-only reviewers), standardized `Re-invocation guidelines` section

### Changed

- **Mapped a recommended v2 execution mode to each of the 6 patterns** — fan-out/pipeline: workflow first; supervisor: persistent + tasks; hierarchical delegation: workflow with 1 level of nesting; and so on
- **Rewrote all 3 orchestrator templates** — A: workflow (reconnaissance → execution → synthesis, with run_meta/resume), B: persistent (spawn + tasks + feedback loop), C: sub-agent
- **Reorganized Phase 7** — operation/maintenance stays in the harness skill; evolution (applying feedback) moved to the evolve skill
- Added v1 leftover checks and workflow pitfall checks to the output checklist
- Reworked `references/agent-design-patterns.md` into `team-patterns.md` (absorbs the quality patterns), rewrote the 5 examples in `team-examples.md` in v2 syntax

### Removed

- **Removed marketing/site assets** — `harness_banner.png`, `harness_icon.png`, `harness_social.png`, `harness_team.png` (about 9MB in total), `index.html` (landing page), `privacy.html`
- **Removed repository operation by-products** — launch campaign `_workspace/` outputs, marketing agent definitions (`.claude/agents/launch-strategist` and others), `docs/experimental-dependency.md`
- README_JA (Japanese README) — low value compared to the maintenance burden. Keep 2 versions, EN/KO

## [1.2.1] - 2026-04-18

### Fixed

- **Version consistency sync** — a three-way mismatch: the README.md / README_KO.md / README_JA.md badges were `v1.0.1`, `.claude-plugin/marketplace.json` was `1.1.0`, and `.claude-plugin/plugin.json` was `1.2.0` → all aligned to **v1.2.0** (based on plugin.json)
- **Preparation to resolve the zero-tagged-releases state** — wrote a plan for retroactive tags v1.0.0 / v1.0.1 / v1.1.0 / v1.2.0 (see `_workspace/release/audit-2026-04-18.md` §4)

### Added

- **Positioning statement: "harness factory"** — added a category self-definition statement at the top of the README. Claims the category as "a harness factory that stamps out agents + skills per domain" (differentiation from single-agent/prompt frameworks)
- **CONTRIBUTING.md** — a contribution guide with stated SLAs (first PR response 72h, issue triage 48h). Removes barriers to community onboarding
- **docs/ directory** — a new location for long-form documents (architecture, migration, pattern catalog). Prevents README bloat and improves searchability
- **Issue #3 response policy** — added an official response template and a triage process for community issues

### Changed

- `.claude-plugin/marketplace.json` version: `1.1.0` → `1.2.0`
- README badges (EN/KO/JA, 3 versions): `Version-1.0.1` → `Version-1.2.0`
- **Rewrote the `.claude-plugin/plugin.json` description** — `"Agent Team & Skill Architect — Meta-skill that designs..."` → `"The team-architecture factory for Claude Code — a meta-skill that turns a domain description into an agent team and the skills they use, with six pre-defined team-architecture patterns..."` (EN and KO side by side, reflects the L3 Meta-Factory positioning)
- **Expanded the `.claude-plugin/plugin.json` keywords** — 5 → 17 (added `harness-factory`, `team-architecture-factory`, `claude-code-plugin`, `agent-scaffolding`, `multi-agent`, and 6 keywords for the 6 patterns)

## [1.2.0] - 2026-04-08

### Changed

- **Simplified the CLAUDE.md registration policy (removed duplication)** — changed Phase 5-4 "context registration" to "pointer registration". Removed the agent list, skill list, directory structure, and execution rule details from CLAUDE.md and kept only the **trigger rules + change history**. The agent/skill lists are managed from a single source: `.claude/agents/`, `.claude/skills/`, and the orchestrator skill
- **Deleted the temporary sync step in Phase 3/4** — removed the temporary sync instructions in Phase 3/4 to reduce the CLAUDE.md sync burden. The final pointer registration happens only once, in Phase 5-4
- **Redefined core principle 3** — "Register the harness context in CLAUDE.md" → "Register the harness pointer in CLAUDE.md"
- **Deleted the CLAUDE.md vs orchestrator role division table** — the pointer policy made it simpler, so the table itself is no longer needed

### Added

- **Phase 2-1: hybrid execution mode** — in addition to agent team / sub-agent, added a hybrid pattern that mixes modes per Phase. States the frequent combinations (parallel collection → consensus integration, team generation → verification, team reconfiguration between Phases)
- **Phase 2-1 execution mode comparison table** — gives the characteristics of the 3 modes (team/sub/hybrid) and a 3-step decision order
- **Phase 5-0 hybrid orchestrator pattern** — a rule that, in a hybrid setup, states the execution mode at the top of each Phase
- **Phase 5-1 return-value-based data passing** — added a data passing strategy only for sub-agent mode (existing message/task/file + return value)
- **Phase 5-1 recommended combinations (sub/hybrid)** — states the recommended data passing combinations for sub mode and hybrid, in addition to team mode

## [1.1.0] - 2026-04-05

### Added

- **Phase 0: current-state audit** — on trigger, first checks the state of the existing harness and routes to 3 branches: new build / extend existing / operation and maintenance
- **Phase selection matrix for extending an existing harness** — a decision table that states the Phases required for adding an agent / adding a skill / changing the architecture
- **Phase 3/4 temporary CLAUDE.md sync** — applies changes to CLAUDE.md immediately after agents and skills are generated (tolerates session interruption)
- **Phase 5-4: register the harness context in CLAUDE.md** — records the agent team structure, skill list, execution rules, directory structure, and change history. Includes a CLAUDE.md vs orchestrator role division table
- **Phase 5-5: follow-up task support** — the orchestrator description must include follow-up keywords; the Phase 0 context check step automatically decides between initial run / partial re-run / new run
- **Phase 5 orchestrator modification path** — a guide to modify the orchestrator, not create a new one, when you extend an existing harness
- **Phase 7: harness evolution mechanism** — collect feedback after a run → map each feedback type to a modification target → record the change history → automatic evolution trigger
- **Phase 7-5: operation/maintenance workflow** — 4 steps: current-state audit → incremental modification → CLAUDE.md sync → change verification
- **Operation/maintenance triggers in the description** — the keywords 'audit the harness', 'harness audit', 'harness status', 'sync agents/skills'
- **Stronger output checklist** — added items for completed CLAUDE.md sync, recorded change history, and the Phase 0 context check
- Added Phase 0 (context check) to the orchestrator templates — applies to both agent team and sub-agent modes
- Included a follow-up task keyword pattern in the orchestrator description template

### Changed

- Expanded the core principles from 2 to 4 (added CLAUDE.md registration and the evolution system)
- **Unified "evolution log" → "change history"** — made the name and the schema (4 columns: date/change/target/reason) the same in all sections
- **Phase 1 Step 3** — changed to analyze conflicts based on the Phase 0 audit results (removed duplication)
- **5-4 CLAUDE.md template code block** — fixed broken nested rendering (3 backticks → 4 backticks)
- **Expanded the role division table** — added rows for the skill list, directory structure, and change history
- **Orchestrator template** — added the Phase 0 context check step and a follow-up task keyword guide

## [1.0.1] - 2026-03-28

### Changed

- Removed duplicated content between SKILL.md and the references (330 lines → 285 lines)
  - Phase 2-1: execution mode comparison table/bullets → core principles + agent-design-patterns.md pointer
  - Phase 2-3: agent separation criteria bullets → 4-axis summary + agent-design-patterns.md pointer
  - Phase 3: agent definition template code block → list of required sections + references pointer
  - Phase 5-2: 5-row error handling table → core principles + orchestrator-template.md pointer

## [1.0.0] - 2026-03-27

### Added

- Meta-skill that builds a harness with a 6-Phase workflow
- 6 agent architecture patterns (pipeline, fan-out/fan-in, expert pool, producer-reviewer, supervisor, hierarchical delegation)
- Support for agent team / sub-agent execution modes
- Skill generation guide based on Progressive Disclosure
- Orchestrator templates (agent team mode + sub-agent mode)
- QA agent integration guide (based on 7 bug cases from real projects)
- Skill test/evaluation methodology (With-skill vs Without-skill comparison)
- 5 practical team composition examples (research, novel, webtoon, code review, migration)
