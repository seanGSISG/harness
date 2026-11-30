---
name: evolve
description: "Harness evolution skill. Collects and generalizes feedback on the run results of a harness in use, applies it to agents/skills/orchestrators, captures the delta from the initial setup, and updates the change history. Always use this skill for improvement requests based on run experience with an existing harness, such as 'harness retrospective', 'evolve the harness', 'apply feedback to the harness', 'improve the harness', 'the results were disappointing, fix the harness', 'apply this feedback to the harness', or 'summarize the harness lessons'. The harness skill handles new harness builds, structural redesign, and adding agents."
---

# Harness Evolve — Harness Evolution Mechanism

A harness is not a fixed thing. It is a system that evolves. This skill captures the delta of "what worked and what did not" and feeds it back into the harness, so that the next run is measurably better.

```
Initial harness ──▶ Use in a real project ──▶ Current harness
                                        │
                                        ▼ (capture the delta with evolve)
                                  Generalize feedback → apply to agents, skills, orchestrator
                                        │
                                        ▼
                                  Update change history → next run starts from a better draft
```

## Workflow

### Phase 1: Collect the Delta

1. Read `.claude/agents/`, `.claude/skills/`, and `CLAUDE.md` (the change history table)
2. If it is a git repository, look up the change history of the harness files (`git log --oneline -- .claude/ CLAUDE.md`) — find out what changed from the initial setup, when, and why
3. If `_workspace/` exists, skim the intermediate outputs of recent runs to check the actual run traces:
   - Do the outputs actually exist at the paths the orchestrator defined? (If not, the workflow was bypassed or is dead code)
   - Does the output quality follow the format/criteria that the skill states?
4. Ask the user for feedback (skip this if the user already gave feedback):
   - "Is there anything to improve in the results?"
   - "Is there anything you want to change in the agent setup or the workflow?"
   - If there is no feedback, do not force it. But if the observation signals below are present, propose improvements proactively

**Observation-based evolution signals (propose even without feedback):**
- Traces of the same type of fix request repeated 2 or more times
- Patterns where agents repeatedly failed/retried
- Traces of the user bypassing the orchestrator and doing work by hand (suspected orchestrator trigger failure → candidate for a description extension)
- v1 leftovers (TeamCreate/TeamDelete/experimental flag) remain in the orchestrator → point to the migration procedure of the harness skill

### Phase 2: Classify the Feedback Type and Map the Fix Target

| Feedback type | Fix target | Example |
|-----------|----------|------|
| Output quality | The skill of the agent concerned | "The analysis is too shallow" → add depth criteria to the skill |
| Agent role | Agent definition `.md` | "We also need a security review" → point to the harness skill to add an agent |
| Workflow order | Orchestrator skill | "Verification should come first" → change the Phase order |
| Team composition | Orchestrator + agents | "These two could probably be merged" → merge the agents |
| Missing trigger | Skill description | "It does not work when I phrase it this way" → extend the description |
| Unsuitable execution mode | Orchestrator | "It is the same fan-out every time, and it is slow" → switch to workflow mode |
| Scale/cost | Orchestrator | "It uses too many tokens" → reduce the default scale, add budget linkage |

**Scope decision:** If the change needs new agents, agent removal, or an architecture redesign, do not do it directly in this skill. Point to the harness skill (the "Extend the existing setup" procedure in Phase 0). evolve focuses on **adjusting the existing setup**.

### Phase 3: Generalize and Apply

1. **Generalize the feedback** — A narrow fix that fits only a specific case is overfitting. For "The introduction was long in this report", do not write "Keep the introduction within 10% of the total". Find why it became long (the skill has no criteria for allocating length), and fix it at the level of a principle
2. **Record the why too** — Put the reason next to each changed instruction. When the agent knows the reason, it judges correctly in edge cases too
3. Apply changes one at a time, and run Phase 4 right after each change
4. **Prevent regression:** If a fix goes in the direction that undoes an earlier fix in the change history, tell the user about the conflict and get confirmation (if you shortened something for "too long" in the past and now get "too short", the right answer is to find criteria that satisfy both)
5. **Keep the language of the existing files** — Write the sentences that you apply to agents, skills, orchestrators, and `CLAUDE.md` in the language that the target file already uses. Do not mix English sentences into a harness in another language just because this skill document is in English

### Phase 4: Update and Verify the Change History

1. Record it in the **Change history** table in CLAUDE.md:

```markdown
**Change history:**
| Date | Change | Target | Reason |
|------|----------|------|------|
| 2026-07-19 | Added tone guide | skills/content-creator | Feedback: "too stiff" |
```

2. Verify the structure of the changed files (frontmatter, reference consistency)
3. If you changed a description, verify the triggers (3 or more each of should-trigger and near-miss)
4. Finally, check that CLAUDE.md and the actual files match

### Phase 5: Evolution Report

Report to the user:
- A summary of the captured delta (initial setup → current)
- The changes applied this time and the reasons for their generalization
- Feedback you decided not to apply, and why (if any)
- The improvements expected in the next run

## Principles

- **The delta is an asset** — The more change history builds up, the closer to a "ready-to-ship draft" the next harness build in the same domain starts from. Do not delete the history
- **No application without generalization** — If you add one rule for each single case, 1:1, the skill becomes a pile of rules. Compress them into principles
- **One at a time** — If you apply many changes together, you cannot know which change had the effect
