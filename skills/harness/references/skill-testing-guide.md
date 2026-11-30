# Skill Testing and Iterative Improvement Guide

This guide explains how to verify the quality of a skill made with the harness and how to improve it over several rounds. It is reference material that supplements Phase 6 of `SKILL.md`.

---

## Table of Contents

1. [Testing approach overview](#1-testing-approach-overview)
2. [How to write test prompts](#2-how-to-write-test-prompts)
3. [Comparing the with-skill run and the baseline run](#3-comparing-the-with-skill-run-and-the-baseline-run)
4. [Running A/B tests as a workflow (v2)](#4-running-ab-tests-as-a-workflow-v2)
5. [Quantitative evaluation with assertions](#5-quantitative-evaluation-with-assertions)
6. [Using specialist agents](#6-using-specialist-agents)
7. [Iterative improvement procedure](#7-iterative-improvement-procedure)
8. [`description` trigger verification](#8-description-trigger-verification)
9. [Test workspace directory structure](#9-test-workspace-directory-structure)

---

<a id="1-testing-approach-overview"></a>

## 1. Testing Approach Overview

Check the quality of a skill with both **qualitative evaluation, where a person judges the output**, and **quantitative evaluation, which scores against assertions**.

| Evaluation type | Method | Suitable skills |
|----------|------|-----------|
| **Qualitative evaluation** | The user reviews the output directly. | Skills whose quality needs human judgment, such as writing style, design, and creative work |
| **Quantitative evaluation** | Score automatically against assertions. | Skills whose results can be checked objectively, such as file generation, data extraction, and code generation |

Work in this order: **write → run tests → evaluate → improve → test again**.

## 2. How to Write Test Prompts

### Writing Principles

Write test prompts as **specific, natural sentences that a real user would likely type**. Abstract or artificial prompts make it hard to know whether the skill works well in real use.

**Bad examples:** `"Process the PDF"`, `"Extract the data"`

**Good example:**

```
"In 'Q4_Sales_Final_v2.xlsx' in my Downloads folder, use column C (sales) and column D (costs)
to add a profit margin (%) column. Then sort it in descending order by profit margin."
```

### How to Vary the Prompts

- Mix a formal tone and a casual tone.
- Mix requests that state the intent directly and requests where you must infer the intent from context. For example, include cases that state the file format directly and cases where you must infer it from context.
- Mix simple tasks and complex tasks, and put abbreviations, typos, and everyday expressions in some prompts.

### Use Case Coverage

Start with two or three prompts. You must include one core use case and one edge case. If necessary, add one case that asks for several tasks at once.

<a id="3-comparing-the-with-skill-run-and-the-baseline-run"></a>

## 3. Comparing the With-Skill Run and the Baseline Run

### 3-1. How to Compare the Two Runs

For each test prompt, **start two sub-agents at the same time** in one message.

- **With-skill run**: Reads the skill, does the task, and saves the result to `_workspace/iteration-N/eval-{id}/with_skill/outputs/`.
- **Baseline run**: Handles the same prompt without the skill and saves the result to `_workspace/iteration-N/eval-{id}/without_skill/outputs/`.

### 3-2. How to Choose the Baseline Run

| Situation | Baseline run |
|------|----------|
| You make a new skill | Run the same prompt without the skill. |
| You improve an existing skill | Keep the pre-change skill as a separate copy and use it. |

### 3-3. Record Run Time and Token Usage

When a sub-agent's completion notification arrives, save `total_tokens` and `duration_ms` **immediately**. You can see these two values only when you receive the completion notification, and you cannot recover them later.

<a id="4-running-ab-tests-as-a-workflow-v2"></a>

## 4. Running A/B Tests as a Workflow (v2)

If there are three or more test cases, or you must verify over many repeated rounds, make the A/B test itself a workflow script. Use it only when the user agrees to run the tests.

```javascript
export const meta = {
  name: 'skill-ab-test',
  description: 'Finish the with-skill and baseline runs, then grade them blind',
  phases: [{ title: 'Run' }, { title: 'Grade' }],
}
const RUN_RESULT = { type: 'object', required: ['saved', 'files'], properties: {
  saved: { type: 'boolean' },
  files: { type: 'array', minItems: 2, items: { type: 'string', minLength: 1 } } } }
const SLOT_GRADE = { type: 'object', required: ['expectations', 'summary'], properties: {
  expectations: { type: 'array', items: { type: 'object',
    required: ['text', 'passed', 'evidence'], properties: {
      text: { type: 'string' }, passed: { type: 'boolean' }, evidence: { type: 'string' } } } },
  summary: { type: 'object', required: ['passed', 'failed', 'total', 'pass_rate'], properties: {
    passed: { type: 'integer' }, failed: { type: 'integer' }, total: { type: 'integer' },
    pass_rate: { type: 'number' } } } } }
const GRADE = { type: 'object', required: ['A', 'B', 'comparison'], properties: {
  A: SLOT_GRADE,
  B: SLOT_GRADE,
  comparison: { type: 'object', required: ['preferred', 'reason'], properties: {
    preferred: { type: 'string', enum: ['A', 'B', 'tie'] },
    reason: { type: 'string' } } } } }

const results = await pipeline(
  args.evals,   // [{id, prompt, assertions, skillPath, withSkillSlot: 'A' | 'B'}]
  e => {
    const withSkillSlot = e.withSkillSlot === 'B' ? 'B' : 'A'
    const baselineSlot = withSkillSlot === 'A' ? 'B' : 'A'
    return parallel([
      () => agent(
        `${e.prompt}\n\nFirst read and follow ${e.skillPath}. Save the output to ${args.ws}/${e.id}/with_skill/outputs/, and also save the same files to ${args.ws}/${e.id}/blind/${withSkillSlot}/outputs/. Return every saved file path.`,
        { label: `with-skill:${e.id}`, phase: 'Run', schema: RUN_RESULT }),
      () => agent(
        `${e.prompt}\n\nSave the output to ${args.ws}/${e.id}/without_skill/outputs/, and also save the same files to ${args.ws}/${e.id}/blind/${baselineSlot}/outputs/. Return every saved file path.`,
        { label: `baseline:${e.id}`, phase: 'Run', schema: RUN_RESULT }),
    ])
  },
  (runs, e) => {
    const completed = (runs ?? []).filter(Boolean)
    if (completed.length !== 2 || completed.some(r => !r.saved || r.files.length < 2)) {
      log(`${e.id}: Skipping grading because the outputs of the with-skill run and the baseline run are not both ready.`)
      return null
    }
    return agent(
      `First confirm that outputs exist in both ${args.ws}/${e.id}/blind/A/outputs/ and ${args.ws}/${e.id}/blind/B/outputs/. If either path is empty, do not grade; report the reason for the failure. If both outputs exist, grade A and B separately and judge the better one as one of A, B, or tie. To keep the grading blind, do not open eval_metadata.json, with_skill/, or without_skill/. Assertions: ${JSON.stringify(e.assertions)}`,
      { label: `grade:${e.id}`, phase: 'Grade', schema: GRADE })
      .then(grade => {
        if (!grade) log(`${e.id}: Skipping this case because no blind grading result was received.`)
        return grade
      })
  }
)
const mapped = results.map((grade, index) => {
  if (!grade) return null
  const e = args.evals[index]
  const withSkillSlot = e.withSkillSlot === 'B' ? 'B' : 'A'
  const baselineSlot = withSkillSlot === 'A' ? 'B' : 'A'
  return {
    evalId: e.id,
    withSkill: grade[withSkillSlot],
    baseline: grade[baselineSlot],
    comparison: {
      preferred: grade.comparison.preferred === 'tie'
        ? 'tie'
        : grade.comparison.preferred === withSkillSlot ? 'with_skill' : 'baseline',
      reason: grade.comparison.reason,
    },
  }
}).filter(Boolean)
return { results: mapped }
```

The main agent alternates `withSkillSlot` between A and B for each test case. The grader reads only the neutral `blind/A/` and `blind/B/` paths, so it cannot know which side used the skill. Only cases where the outputs of both runs are ready are graded. After grading, the main agent maps the A/B results back to the with-skill run and the baseline run. Save the mapped results to `grading.json` in each run directory. Grading starts as soon as one test case finishes, so you also do not need to wait until all cases finish. If you change the skill and run again with `resumeFromRunId`, unchanged cases use cached results and are skipped.

<a id="5-quantitative-evaluation-with-assertions"></a>

## 5. Quantitative Evaluation with Assertions

### 5-1. How to Write Assertions

**A good assertion** can be objectively judged true or false, makes clear what it checks from its wording alone, and measures a result that should improve when the skill is applied. Assertions that always pass even without the skill (for example, "Output exists") or that need subjective human judgment (for example, "It is well written") are not good.

### 5-2. Assertions That Code Can Check

Write assertions that code can check as scripts. This is faster and more reliable than checking by eye, and you can reuse the same script across iterations.

### 5-3. Watch for Assertions That Do Not Discriminate

An assertion that both the with-skill run and the baseline run pass 100% does not measure the difference that the skill makes. When you find such an assertion, delete it or replace it with a harder one that reveals the difference between the two runs.

### 5-4. Grading Result Schema

Follow the `grading.json` format defined in `skill-writing-guide.md` (`text`/`passed`/`evidence` and `summary`).

## 6. Using Specialist Agents

| Role | What it does | When to use |
|------|--------|------------|
| **Grader** | Records whether each assertion passed and the evidence, cross-checks the factual claims in the output, and also checks the quality of the assertions themselves. | Every iteration |
| **Blind comparator (Comparator)** | Hides which output used the skill, shuffles the A/B order, and then compares quality. | When you must rigorously confirm that a new version is actually better |
| **Analyzer** | Analyzes statistical patterns, such as assertions that do not discriminate, eval cases with high result variance, and trade-offs between time and token usage. | After results from three or more iterations accumulate |

<a id="7-iterative-improvement-procedure"></a>

## 7. Iterative Improvement Procedure

### 7-1. Improvement Principles

1. **Generalize the feedback.** If you change the skill to fit only one test case, you overfit. Fix it with a principle that also applies to other cases.
2. **Delete instructions that do not help.** Read the agent's work transcript. If the skill makes the agent do unnecessary work, remove that instruction.
3. **Explain the reason.** Even for short feedback, understand why it matters, then change the skill so that the reason is clear.
4. **Include the tools that repeated work needs in advance.** If every test creates the same helper script again, put that script in `scripts/`.

### 7-2. Iteration Order

```
1. Change the skill.
2. Run all test cases again in a new `iteration-{N+1}/` directory.
3. Show the user the results compared with the previous iteration.
4. Get feedback, change the skill again, and repeat the same order.
```

**Stop condition:** Stop when the user is satisfied, when there is no feedback left to apply, or when no further meaningful improvement is possible.

### 7-3. Review the Draft Again from a Fresh View

When you change a skill, first make a draft. Then read it again from the start as if you were a reviewer who sees the draft for the first time, and fix it. Do not try to write it perfectly on the first try.

<a id="8-description-trigger-verification"></a>

## 8. `description` Trigger Verification

### 8-1. Write Requests to Evaluate Triggering

Make 20 evaluation requests: 10 `should-trigger` requests where the skill must run, and 10 `should-NOT-trigger` requests where it must not run.

**Criteria for writing evaluation requests:**

- Write specific, natural sentences that a real user would likely type.
- Include specific information, such as file paths, the user's situation, column names, and company names.
- Focus on **edge cases** where it is hard to decide whether the skill applies, rather than cases with an obvious answer.

**`should-trigger`:** Include requests that express the same intent in different ways, requests that do not name the file type but clearly need the skill, uncommon use cases, and requests that overlap with another skill but must select this skill.

**`should-NOT-trigger`:** **Near misses, edge cases that sound similar but are not in scope, are important.** Include requests that use similar words but for which another tool or skill is a better fit. Requests that are clearly unrelated are not worth testing.

### 8-2. Check for Conflicts with Existing Skills

1. Collect the `description` of every existing skill.
2. Confirm that the `should-trigger` requests of the new skill do not wrongly trigger an existing skill.
3. If a conflict occurs, state the scope and the exclusion conditions more clearly in the `description`.

### 8-3. Automatic Optimization (Optional, Advanced)

1. Split the 20 evaluation requests into a 60% training set (Train) and a 40% test set (Test).
2. Measure the trigger accuracy of the current `description`.
3. Analyze the failed cases and improve the `description`.
4. Select the `description` that performs best on the **test set (Test set)**. If you select based on the training set results, you overfit.
5. Repeat this process at most five times.

> Check with a script that automates headless runs (`claude -p`), which run without a UI. This uses many tokens, so run it as the last step, after the skill is sufficiently stable.

<a id="9-test-workspace-directory-structure"></a>

## 9. Test Workspace Directory Structure

```
_workspace/
├── iteration-1/
│   ├── eval-descriptive-name/
│   │   ├── eval_metadata.json
│   │   ├── with_skill/    (outputs/ + timing.json + grading.json)
│   │   ├── without_skill/ (outputs/ + timing.json + grading.json)
│   │   └── blind/         (A/outputs/ + B/outputs/)
│   └── benchmark.json
├── iteration-2/
└── evals/evals.json
```

**Retention rules:**

- Give each `eval` directory a name that describes its content instead of a number (for example, `eval-multi-page-table-extraction`).
- Make a separate directory for each iteration, and do not overwrite a previous `iteration` directory.
- Do not delete `_workspace/`, because it is needed for later verification and for tracking change history.
