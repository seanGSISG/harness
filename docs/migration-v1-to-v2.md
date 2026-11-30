# v1 → v2 migration guide

This guide converts harness outputs generated with harness v1 (≤1.2.x) to fit the v2 runtime. When the factory (the harness skill) detects v1 outputs in Phase 0, it proposes and runs this procedure automatically. To do it manually, follow the order below.

## Why a migration is necessary

v1 assumed the `TeamCreate`/`SendMessage`/`TaskCreate` API behind an experimental flag (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). In current Claude Code:

- `TeamCreate` / `TeamDelete` / `team_name` were **removed** — a session has a single implicit team, and an agent spawned with `Agent(name: ...)` is a team member
- `SendMessage` and the shared tasks (`TaskCreate` and others) work **without the flag**
- The **`Workflow` tool** was added for deterministic orchestration — a superset of the large-scale fan-out and verification loops that v1 imitated with teams

If you run a v1 orchestrator as-is, it tries to call tools that do not exist and silently degrades to a single-agent run. This is the first reason v2 was built.

## Conversion mapping

| v1 | v2 |
|----|----|
| `TeamCreate(team_name, members: [...])` | Parallel spawn of `Agent(name: "...", ...)` in a single message |
| `TeamDelete` / "Phase N: team cleanup" | Delete (agents end naturally; use `TaskStop` if necessary) |
| The "only one team active per session" constraint and the team reconfiguration procedure | Delete (the constraint no longer exists) |
| `SendMessage({to: "all"})` broadcast | Individual SendMessage to each recipient that needs it |
| `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Delete |
| `model: "opus"` on all agents | Remove the blanket setting → choose fable/opus/sonnet again by task characteristics (complexity, duration, autonomy, speed) (`references/model-selection-guide.md`) |
| Team-based large-scale fan-out/producer-reviewer loops | `Workflow` script (`pipeline()` + `schema` + adversarial verification) |
| Phase 0 context check (`_workspace/` branching) | Keep + add `resumeFromRunId` for workflow mode |
| `_workspace/` file conventions, CLAUDE.md pointer/change history | Keep as-is |

## Manual migration procedure

1. **Audit**: grep the orchestrator/agent definitions for `TeamCreate`, `TeamDelete`, `team_name`, `to: "all"`, `EXPERIMENTAL_AGENT_TEAMS`, `model: "opus"`
2. **Decide the mode again**: for each Phase, ask "Can the task list, verification criteria, and loop conditions be expressed in code in advance?"
   - Yes → switch to workflow mode (use the recipes in the harness skill's `references/workflow-recipes.md`)
   - No, iterative negotiation is necessary → rewrite with persistent mode syntax (`Agent(name:)` + SendMessage + Tasks)
   - No, only the result is necessary → simplify to a one-shot sub-agent call
3. **Clean up the agent definitions**: replace the blanket `model: "opus"` with a tier chosen by task characteristics (fable/opus/sonnet), update the `## Team communication protocol` section to fit the mode (for workflow-only agents, replace it with a "Structured Output" section), add a `## When Called Again` section
4. **Clean up the documents**: remove the experimental flag instructions from README/CLAUDE.md
5. **Verify**: structural verification + dry run against the harness skill's Phase 6 criteria. As a final check, confirm that a grep for v1 leftovers returns 0 hits
6. **Record**: add a "v2 migration" row to the CLAUDE.md change history

## Automatic migration

In the project, just ask:

```
Audit the harness   (if v1 outputs are detected, it proposes a migration)
```
