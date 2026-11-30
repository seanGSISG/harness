# Workflow Recipes — Script Skeletons and Pitfalls

This document describes script patterns that you can put in the orchestration skill when you build a harness in workflow orchestration mode (mode A). Write scripts in plain JavaScript and pass them in the `script` parameter of the `Workflow` tool.

---

## Table of Contents

1. [Basic Skeleton](#1-basic-skeleton)
2. [Distributed Execution (Fan-out) + Adversarial Verification](#2-distributed-execution-fan-out--adversarial-verification)
3. [Judge Panel](#3-judge-panel)
4. [Loop-until-dry](#4-loop-until-dry)
5. [Token-Budget-Linked Loop](#5-token-budget-linked-loop)
6. [Custom Type + Structured Output](#6-custom-type--structured-output)
7. [Pitfalls (Checklist)](#7-pitfalls-checklist)

---

## 1. Basic Skeleton

A complete runnable script starts with a `meta` literal. The titles used in `phase()` calls must exactly match the `title` values in `meta.phases`.

```javascript
export const meta = {
  name: 'domain-task',
  description: 'One-line description (shown in the permission dialog)',
  phases: [
    { title: 'collect', detail: 'Research each angle in parallel' },
    { title: 'verify', detail: 'Verify each finding by looking for evidence against it' },
  ],
}

phase('collect')
const raw = await pipeline(args.items, item =>
  agent(`...${item}...`, { label: `collect:${item}`, phase: 'collect', schema: COLLECT_SCHEMA }))

phase('verify')
// ...

return { result }   // The final return value goes to the main agent
```

**Principles:**
- **Use `pipeline()` by default, and use `parallel()` only when a synchronization barrier is truly needed.** A synchronization barrier is needed only when the next stage must compare the **entire** set of results from the previous stage. Examples: removing duplicates, stopping early when the total result count is 0, and a prompt that says "compare with the other findings."
- Do not hard-code the item list values in the script. If possible, pass the list that the main agent settled through pre-research as `args.items`.
- If you need a timestamp, pass it as `args.now`. You cannot use `Date.now()`.

## 2. Distributed Execution (Fan-out) + Adversarial Verification

Collect review results from each angle, then verify the results one by one. Do not wait for the research on the other angles to finish. As soon as the research on one angle finishes, verify the results from that angle.

```javascript
export const meta = {
  name: 'review-fanout-verify',
  description: 'Review from each angle, then verify each finding by looking for evidence against it',
  phases: [{ title: 'review' }, { title: 'verify' }],
}

const FINDINGS = { type: 'object', required: ['findings'], properties: {
  findings: { type: 'array', items: { type: 'object',
    required: ['title', 'file', 'evidence'], properties: {
      title: { type: 'string' }, file: { type: 'string' }, evidence: { type: 'string' } } } } } }
const VERDICT = { type: 'object', required: ['status', 'reason'], properties: {
  status: { type: 'string', enum: ['confirmed', 'refuted', 'uncertain'] },
  reason: { type: 'string' } } }

const results = await pipeline(
  args.dimensions,   // e.g. [{key:'security', prompt:'...'}, {key:'perf', prompt:'...'}]
  d => agent(d.prompt, { label: `review:${d.key}`, phase: 'review', schema: FINDINGS }),
  review => parallel((review?.findings ?? []).map(f => () =>
    agent(`Verify the following review result. Judge it confirmed if the evidence is sufficient, refuted if it is clearly disproved, or uncertain if it is hard to judge: ${JSON.stringify(f)}`,
      { label: `verify:${f.file}`, phase: 'verify', schema: VERDICT })
      .then(v => ({ ...f, verdict: v }))))
)
const confirmed = results.flat().filter(Boolean)
  .filter(f => f.verdict?.status === 'confirmed')
log(`${confirmed.length} of ${results.flat().filter(Boolean).length} findings passed verification.`)
return { confirmed }
```

For stricter verification, run three adversarial verification agents for each finding. Pass only the findings that two or more of them judge `confirmed`, with sufficient evidence. If you give each agent a different verification criterion, such as correctness, security, or reproducibility, they find a wider range of problems than repeated checks with the same criterion.

## 3. Judge Panel

Use this pattern for design work with many possible solutions. Make N independent drafts, judge them in parallel, and make the final version from the judging results.

```javascript
export const meta = {
  name: 'design-judge-panel',
  description: 'Make N independent drafts, judge them, and write the final version from the top-scoring draft',
  phases: [{ title: 'drafts' }, { title: 'judging' }, { title: 'synthesis' }],
}

const angles = args.angles?.length
  ? args.angles
  : ['MVP-first', 'risk-management-first', 'user-experience-first']
const judgeCount = args.judgeCount ?? 3

phase('drafts')
const drafts = (await parallel(angles.map(a => () =>
  agent(`Write a draft independently from this angle (${a}): ${args.brief}`,
    { label: `draft:${a}`, phase: 'drafts' }))))
  .filter(Boolean)
log(`Made ${drafts.length} of ${angles.length} drafts.`)
if (!drafts.length) return { error: 'No drafts were completed.', drafts: [] }

phase('judging')   // Synchronization barrier needed: all drafts must be compared with each other
const SCORE = { type: 'object', required: ['scores'], properties: {
  scores: { type: 'array', items: { type: 'object',
    required: ['index', 'score', 'strengths'], properties: {
      index: { type: 'integer' }, score: { type: 'number' }, strengths: { type: 'string' } } } } } }
const judged = (await parallel(Array.from({ length: judgeCount }, (_, j) => () =>
  agent(`Score the following ${drafts.length} drafts:\n${drafts.map((d, i) => `[${i}] ${d}`).join('\n---\n')}`,
    { label: `judge:${j}`, phase: 'judging', schema: SCORE })))).filter(Boolean)
log(`Received results from ${judged.length} of ${judgeCount} judges.`)
if (!judged.length) return { error: 'No judging results were completed.', drafts }

phase('synthesis')
const ranked = drafts.map((_, i) => {
  const scores = judged.flatMap(r =>
    r.scores.filter(x => x.index === i).map(x => x.score)).filter(Number.isFinite)
  return scores.length
    ? { index: i, average: scores.reduce((sum, score) => sum + score, 0) / scores.length }
    : null
}).filter(Boolean)
if (!ranked.length) return { error: 'There are no valid scores for any draft.', drafts, judged }
const winner = ranked.reduce((best, item) =>
  item.average > best.average ? item : best).index
const finalDraft = await agent(
  `Write the final version based on the highest-scoring draft. Bring in the strengths of the other drafts where needed.\nTop-scoring draft:\n${drafts[winner]}\nJudges' comments:\n${JSON.stringify(judged)}`,
  { phase: 'synthesis' })
if (!finalDraft) {
  log('Could not write the final version.')
  return { error: 'Could not write the final version.', drafts, judged, winner }
}
return finalDraft
```

## 4. Loop-until-dry

Use this for work where you cannot know in advance how many items there are to find. Repeat the search until no new item appears K times in a row.

The code in sections 4 to 6 is a fragment that goes into the basic skeleton from section 1. To use it as a complete script, put `meta` at the top, and define the phase titles and schemas it uses.

```javascript
const finders = args.finders ?? []
const dryLimit = args.dryRuns ?? 2
const findingKey = finding => JSON.stringify([
  finding.file ?? '', finding.title ?? '', finding.evidence ?? ''
])
const seen = new Set(), confirmed = []
if (!finders.length) return { confirmed, error: 'There are no search criteria.' }
let dry = 0
while (dry < dryLimit) {
  const found = (await parallel(finders.map(f => () =>
    agent(f.prompt, { phase: 'search', schema: FINDINGS })))).filter(Boolean).flatMap(r => r.findings)
  const fresh = found.filter(b => !seen.has(findingKey(b)))   // Judge duplicates against seen. Do not use confirmed for this.
  if (!fresh.length) { dry++; continue }
  dry = 0
  fresh.forEach(b => seen.add(findingKey(b)))
  const judged = await parallel(fresh.map(b => () =>
    agent(`Verify the following review result. Judge it confirmed if the evidence is sufficient, refuted if it is clearly disproved, or uncertain if it is hard to judge: ${JSON.stringify(b)}`,
      { phase: 'verify', schema: VERDICT })
      .then(v => ({ b, ok: v?.status === 'confirmed' }))))
  confirmed.push(...judged.filter(Boolean).filter(x => x.ok).map(x => x.b))
  log(`${confirmed.length} items confirmed so far; ${fresh.length} new items found in this round.`)
}
return { confirmed }
```

If you remove duplicates against `confirmed`, items rejected in verification reappear every round, so the loop never ends. Remove duplicates against `seen`, which holds every item found at least once.

## 5. Token-Budget-Linked Loop

In a session where the user set a token budget, such as "+500k", you can adjust the search scope automatically by the remaining budget. In an unlimited session with no `budget.total`, `remaining()` returns `Infinity`, so the condition must always check first that `budget.total` exists.

```javascript
const findings = []
while (budget.total && budget.remaining() > 50_000) {
  const r = await agent('Continue with the next search task.', { schema: FINDINGS })
  if (r) findings.push(...r.findings)
  log(`Found ${findings.length} items so far; the remaining token budget is ${Math.round(budget.remaining() / 1000)}k.`)
}
// To set the work scale in advance: const FLEET = budget.total ? Math.floor(budget.total / 100_000) : 3
```

## 6. Custom Type + Structured Output

Use the `.claude/agents/{name}.md` definitions that the harness made, as-is, in the workflow.

```javascript
const r = await agent(
  `Verify the file _workspace/02_draft.md and return the findings`,
  { agentType: 'qa-inspector',      // .claude/agents/qa-inspector.md
    schema: FINDINGS,               // A custom type also returns only results that match the given schema
    effort: 'high' })               // Higher reasoning effort is better for verification stages
```

- If you omit `agentType`, the default workflow sub-agent is used.
- Choose `model` by the nature of each stage. Use `sonnet` for repetitive collection and conversion stages, `opus` for in-depth verification, judging, and design stages, and `fable` for overall planning and long-running stages. See `model-selection-guide.md` for the detailed criteria.
- If several agents can edit files at the same time and conflict, set `isolation: 'worktree'`. Preparing the work environment has a cost, so use it only when a conflict is actually possible.

## 7. Pitfalls (Checklist)

Check the list below when you verify a workflow script in Phase 6-2 of the harness.

| Pitfall | Symptom | Prevention |
|------|------|------|
| Variables or expressions in `meta` | The script cannot be parsed. | Put only literals in `meta`. |
| TypeScript syntax (`: string[]`, etc.) | The script cannot be parsed. | Write in plain JavaScript. |
| `Date.now()` / `Math.random()` / `new Date()` | The resume protection causes an error. | Pass timestamps and seeds in `args`. If you need randomness, vary the prompt by index. |
| Missing `.filter(Boolean)` | The `null` returned by a failed agent stops the next stage. | Apply `.filter(Boolean)` before you use the results of `parallel()` or `pipeline()`. |
| Unnecessary synchronization barrier | Fast agents wait for slow agents, so the total run time grows. | If the results do not need to be compared with each other as a whole, rewrite with `pipeline()`. |
| Mismatched `phase` titles | Progress does not show in the intended groups. | Make the `phase()` calls match the `title` values in `meta.phases`. |
| Global `phase()` call inside a parallel stage | The groups that show progress conflict with each other. | Inside a stage, set `opts.phase` explicitly. |
| Removing duplicates against `confirmed` | Rejected items reappear and the loop never ends. | Remove duplicates against the `seen` set. |
| Token budget loop without a `budget.total` check | In an unlimited session, it keeps running until the number of `agent()` calls hits the per-workflow cap. | Use a `while (budget.total && ...)` condition. |
| Processing only part without disclosing the scope | It processes only the top N but reports "all done." | State the number of unprocessed items in `log()`. |
| Not checking the run log (`journal`) when diagnosing results | An empty result taken from the cache is wrongly judged a success. | Before you diagnose a completed workflow, check the `journal` in the run history (`transcript`) directory. |
| Writing the script to a file first | It adds an unnecessary step. | Pass the script content directly in `script`. The file is saved automatically when you call it; for repeated edits, `Edit` the saved file and call again with `scriptPath`. |
