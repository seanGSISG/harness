# Team Composition Examples in Practice

Each example shows how to choose the execution mode that fits the task, and the basic shape of Harness v2 syntax. See `execution-modes.md` for the definition of each mode and `workflow-recipes.md` for how to write workflow scripts.

---

## Example 1: Comprehensive Research Team — Workflow Orchestration

**Composition:** Fan-out/fan-in + adversarial verification

**Why this choice:** You can list the research angles in advance, and you can define the per-claim verification procedure in code.

```
[main] Pre-research: settle the research angles (official sources, press, community, background)
     → Workflow(script, args: {axes, topic, ws})
         phase 'research': pipeline(axes, axis => agent(..., {schema: FINDINGS}))
         phase 'verify': run adversarial verification agents per claim → only claims that a majority judges confirmed pass
         phase 'synthesize': run 1 gap reviewer → if an angle is missing, research it further
     → main writes the synthesis report from the returned structured results
```

Define the research principles and the structured output format in `.claude/agents/researcher.md`, and the refutation-first verification principles in `.claude/agents/fact-checker.md`. In the workflow, specify the two agents with `agentType`.

Do not arbitrarily drop one side of conflicting information. Put both in the return schema, with their sources.

## Example 2: SF Novel Writing Team — Mixed Mode Centered on Persistent Agents

**Composition:** Pipeline + producer-reviewer

**Why this choice:** The world, characters, and plot must be coordinated in real time so they do not contradict each other, so each expert must remember the earlier conversation context. Reviewers, by contrast, only need to deliver results from independent perspectives, so sub-agents are enough.

```
Phase 1 (persistent agents): Agent(name: "worldbuilder") + Agent(name: "character-designer")
               + Agent(name: "plot-architect") run in parallel
               → TaskCreate(world, characters, plot; state their dependencies on each other)
               → The leader relays: worldbuilder settles the social structure
                 → SendMessage passes it to character-designer
                 → If a character's occupation conflicts with the world, SendMessage
                   asks worldbuilder to adjust
                 Because the earlier context remains, you can ask for a partial fix, such as
                 "Change only the merchant class in the class structure we set earlier."
Phase 2 (sub-agent): Call prose-stylist once → it reads the three outputs saved in _workspace/ and writes
Phase 3 (sub-agents in parallel): science-consultant + continuity-manager each review
Phase 4 (persistent agent): You cannot SendMessage a prose-stylist that was called only once.
                 If you ran it with a name in Phase 2, you can tell it to apply the review results.
                 If revisions are likely to repeat, give it a name from the start.
```

Give a `name` at the first run to any agent that may receive revision requests again. An agent called only once cannot continue from its earlier conversation context.

## Example 3: Comprehensive Code Review — Workflow Orchestration

**Composition:** Fan-out/fan-in + adversarial verification

**Why this choice:** You can set the review angles in advance (security, performance, architecture, tests), and you can express in code the procedure that re-verifies each finding.

```javascript
// Review per angle → adversarial verification for each finding
// Do not wait for the whole review. When the security review finishes, verify the
// security findings right away, even if the performance review is still running.
const FINDINGS = { type: 'object', required: ['findings'], properties: {
  findings: { type: 'array', items: { type: 'object',
    required: ['title', 'file', 'evidence'], properties: {
      title: { type: 'string' }, file: { type: 'string' }, evidence: { type: 'string' } } } } } }
const VERDICT = { type: 'object', required: ['status', 'reason'], properties: {
  status: { type: 'string', enum: ['confirmed', 'refuted', 'uncertain'] },
  reason: { type: 'string' } } }
const results = await pipeline(
  [
    { key: 'security', prompt: 'Review from a security angle.' },
    { key: 'perf', prompt: 'Review from a performance angle.' },
    { key: 'arch', prompt: 'Review from an architecture angle.' },
    { key: 'test', prompt: 'Review from a testing angle.' },
  ],
  d => agent(d.prompt, { phase: 'review', schema: FINDINGS }),
  r => parallel((r?.findings ?? []).map(f => () =>
    agent(`Verify the following finding. Judge it confirmed if the evidence is sufficient, refuted if it is clearly disproved, or uncertain if it is hard to judge: ${JSON.stringify(f)}`,
      { phase: 'verify', schema: VERDICT })
      .then(verdict => ({ ...f, verdict }))))
)
const confirmed = results.flat().filter(Boolean)
  .filter(f => f.verdict?.status === 'confirmed')
```

v1 used a persistent team in which reviewers shared findings with each other through `SendMessage`. If a single finding can be verified on its own, as in the example above, put enough of its evidence in the prompt and verify it right away. If it must be compared with findings from other angles, collect all review results first, then verify behind a synchronization barrier. Use persistent agents only when real-time conversation is truly necessary, such as a debate over design direction.

## Example 4: Large-Scale Code Migration — Persistent Supervisor Collaboration or Workflow Orchestration

**Composition:** Fan-out/fan-in if you can split the work in advance; supervisor if you must re-split it during the run

**Selection criterion:** Choose the execution mode by whether you can split the work batches in advance.

If you can set the work batches in advance, use a workflow.

```javascript
const MIGRATION_RESULT = { type: 'object', required: ['worktreePath', 'changedFiles'], properties: {
  worktreePath: { type: 'string', minLength: 1 },
  changedFiles: { type: 'array', minItems: 1, uniqueItems: true,
    items: { type: 'string', minLength: 1 } } } }
const MIGRATION_VERDICT = { type: 'object', required: ['status', 'reason'], properties: {
  status: { type: 'string', enum: ['confirmed', 'refuted', 'uncertain'] },
  reason: { type: 'string' } } }
const migrated = await pipeline(args.batches,   // Settle the work batches after pre-research estimates complexity
  b => agent(`Migrate the following work batch, and return the absolute path of the isolated worktree and the list of files actually changed: ${b.files.join(', ')}`,
    { agentType: 'migrator', isolation: 'worktree', schema: MIGRATION_RESULT }),
  (r, b) => r && agent(
    `In the isolated worktree ${r.worktreePath}, compare the migration targets with the files actually changed, and verify that nothing is missing or wrong. Original targets: ${b.files.join(', ')}. Actual changes: ${r.changedFiles.join(', ')}`,
    { agentType: 'qa-inspector', schema: MIGRATION_VERDICT })
    .then(verdict => ({ ...r, verdict })))
const confirmed = migrated.filter(Boolean)
  .filter(r => r.verdict?.status === 'confirmed')
return { confirmed }
```

Always pass the adversarial verification agent the path of the isolated worktree that holds the migration result. When the workflow ends, the main agent checks the `worktreePath` of each `confirmed` result one at a time, and merges the changes into the base branch or cherry-picks only the commits it needs. If a conflict occurs, resolve it before merging the next worktree, and apply the next change only after the integration tests pass. Do not merge `refuted` or `uncertain` results; report why they were left out.

If you must re-split the work as progress unfolds, use persistent agents.

```
The leader registers the work batches with TaskCreate (including depends_on)
→ Agent(name: "migrator-1"), Agent(name: "migrator-2"), Agent(name: "migrator-3") run in parallel
→ Check the result each time a completion notice arrives
→ For a failed task, find the cause with SendMessage, then reassign it with TaskUpdate
→ When all are done, run integration tests
```

## Example 5: Webtoon Production — Persistent Producer and One-Shot Reviewer

**Composition:** Producer-reviewer

**Why this choice:** You need only one producer and one reviewer. Review results go back to the producer at most twice, so a lightweight mixed mode is enough.

```
Phase 1: Agent(name: "artist") → generate panels → _workspace/panels/
Phase 2: Agent(subagent_type: "webtoon-reviewer", prompt: "Review the panels") called once → PASS/FIX/REDO verdict
       → _workspace/review_report.md
Phase 3: Only for panels judged REDO, tell artist to regenerate them with SendMessage({to: "artist"})
       Repeat at most twice. Because artist remembers the earlier context,
       you can narrow the scope of the instruction, such as "Fix only the composition of panel 3."
Retry policy: If a panel still fails after two revisions, tell the user it is unresolved and why.
             If 50% or more of all panels are REDO, suggest that the user revise the prompt.
```

---

## How to Save Outputs

- **Agent definitions:** Create them in `project/.claude/agents/{name}.md`. Always include the core role, work principles, input/output rules, how to re-invoke, error handling, and how to collaborate. Add communication rules for persistent agents, and a structured output format for agents used in workflows.
- **Skills:** Create them in `project/.claude/skills/{name}/SKILL.md`, and add `references/` and `scripts/` if needed.
- **Orchestrator:** Always state the execution mode. Use the template in `orchestrator-template.md`.
- **Intermediate outputs:** Save them in the format `_workspace/{phase}_{agent}_{artifact}.{ext}`, and keep them after verification ends.
