# Orchestrator Skill Template (v2)

The orchestrator coordinates the whole team. This document provides three templates by execution mode, and also explains how to combine execution modes phase by phase.

- **Template A: Workflow orchestration** — Large-scale distributed execution or repeated verification whose control flow is fixed in advance
- **Template B: Persistent agent collaboration** — Iterative feedback, negotiation, and long-term collaboration where agents must keep earlier conversation context
- **Template C: Sub-agent delegation** — Hand off independent tasks once each, in parallel, and collect only the results
- **Mixed mode** — Combine the right execution mode for each phase

Every template checks existing work in Phase 0. Always include the `_workspace/` file layout rules, error handling, and test scenarios too.

---

## Template A: Workflow orchestration

```markdown
---
name: {domain}-orchestrator
description: "Orchestrates the {domain} workflow. Use when the user asks with any of {initial run keywords}. Also use for follow-up work such as revising {domain} results, partial re-runs, updates, additions, running again, and improving previous results."
---

# {Domain} Orchestrator

## Execution mode: Workflow orchestration

This skill uses the Workflow tool to orchestrate work whose control flow is fixed in advance. When the user loads this
skill, treat it as consent to use Workflow. Limit the default agent count to {N}. Increase the agent count only when
the user asks for "thoroughly", "exhaustive", or "all".

## Agent roster

| Role | `agentType` | Skill | Output (`schema` summary) |
|------|-----------|------|--------------------|
| {collector} | {custom or built-in} | {skill} | {findings: [...]} |
| {verifier}  | {custom or built-in} | {skill} | {status, reason} |

In `{custom or built-in}`, write the name of a custom type or a built-in type.

## Procedure

### Phase 0: Check existing work (handle follow-up requests)

1. Check whether `_workspace/` exists.
   - If not → run from the start
   - If it exists and the request is to fix only part → re-run only that part
   - If it exists and you received new input → move the existing `_workspace/` to `_workspace_{ts}/` and run fresh
2. For a partial re-run, if the previous run's `runId` is in `_workspace/run_meta.json`, do the following.
   - Edit only the affected phase in the script, then resume with `resumeFromRunId`. `agent()` calls whose content did not change
     return cached results immediately, so the run costs little.
3. For a fresh run, get a new `runId` and record it in `_workspace/run_meta.json`.

### Phase 1: Fix the task list (the main agent does this directly)

Before you start the workflow, briefly look over {the file list / research axes / review targets} and arrange them into an array.
Pass the list to the script as `args`.

### Phase 2: Run the workflow

Pass the following script to the Workflow tool. For detailed examples, see `workflow-recipes.md` in the harness skill.

- `meta`: `name` is '{domain}-run', `phases` is [{collect}, {verify}, {synthesize}]
- Collect: pipeline(args.items, item => agent(..., {schema: COLLECT}))
- Verify: adversarial verification for each finding → .filter(Boolean) → pass only items that passed verification to the next phase
- Synthesize: return the structured result

After the call, wait for the completion notification. Do not assume the result before you receive the notification.

### Phase 3: Organize and report results

1. Receive the value the workflow returned.
2. If any items were excluded or missing, always state this in the report.
3. Create the final output at `{output-path}/{filename}`.
4. Leave the intermediate outputs and `run_meta.json` in `_workspace/`.

## Error handling

| Situation | Response |
|------|------|
| A single `agent()` fails (returns `null`) | Exclude it with `.filter(Boolean)` and record the number of excluded items with `log()`. Also state the missing items in the report. |
| The whole workflow fails | Check the actual return values in the `journal`, fix only the failed phase, and resume with `resumeFromRunId`. |
| A failure that retrying cannot fix (usage limit exhausted, expired authentication, permission denied) | Do not retry or resume until the cause clears, because that only uses up the remaining limit. Open the `journal` and the partial outputs yourself to confirm how far the work actually got, record what is missing in a file in `_workspace/`, and report to the user. For a usage limit, also tell the user when it resets. After the cause clears, you can continue with `resumeFromRunId`. The main agent fills in only facts it has confirmed directly. It does not guess an agent's judgment (e.g. which material it excluded and why). |
| Empty result | Do not mistake it for success. Check each agent's actual return value in the `journal`. |
| Conflicting data | Do not delete it. Write it down with its source. |

## Test scenarios

### Normal flow
1. The user provides {input}, and the pre-check fixes {M} items.
2. The workflow collects {M} items, {K} of them pass verification, and the results are organized.
3. Expected result: `{output-path}/{filename}` is created and the run information is recorded in `run_meta.json`.

### Error flow
1. Two items return `null` in the collect phase.
2. `.filter(Boolean)` excludes those items, and `log()` reports "2 excluded".
3. The final report says "{item name}: 2 failed to collect".
```

---

## Template B: Persistent agent collaboration

```markdown
---
name: {domain}-orchestrator
description: "Coordinates collaboration among {domain} agents. Use when the user asks with any of {initial run keywords}. Also use for follow-up work such as revisions, partial re-runs, updates, additions, running again, and improving previous results."
---

# {Domain} Orchestrator

## Execution mode: Persistent agent collaboration

Do not create an explicit team object as in v1. Agents that you run with a name in a session belong to one
collaboration group that forms automatically. TeamCreate and TeamDelete were tools used only in v1.

## Agent roster

| Name | `subagent_type` | Role | Skill | Output |
|------|--------------|------|------|------|
| {teammate-1} | {custom or built-in} | {role} | {skill} | {output-file} |
| {teammate-2} | {custom or built-in} | {role} | {skill} | {output-file} |

In `{custom or built-in}`, write the name of a custom type or a built-in type.

## Procedure

### Phase 0: Check existing work
As in Template A, check whether `_workspace/` exists and decide whether to run for the first time, re-run only part,
or run fresh. For a partial re-run, put the paths of the previous outputs in the agent prompts so that
the agents read and build on the existing results.

### Phase 1: Prepare
1. Analyze the user input to identify {what to identify}.
2. Create `_workspace/` and save the input to `_workspace/00_input/`.

### Phase 2: Run agents and register tasks

1. Run the agents in parallel in one message. `name` is required. SendMessage uses it to address the recipient.
   - Agent(name: "{teammate-1}", subagent_type: "{type}", prompt: "{role + task instructions + output path}")
   - Agent(name: "{teammate-2}", subagent_type: "{type}", prompt: "...")
2. Register the shared task list.
   - TaskCreate({title: "{task1}", assignee: "{teammate-1}"})
   - TaskCreate({title: "{task3}", depends_on: [task1]})
   > Three to six tasks per teammate is about right. State dependencies between tasks with `depends_on`.

### Phase 3: Coordinate collaboration

- Proceed as you receive teammates' task-complete and idle notifications. Check overall progress with TaskList.
- Request a review with SendMessage({to: "{teammate-2}"}, "Review {teammate-1}'s draft at _workspace/01_... and
  tell me what to fix"). Pass the reply to {teammate-1} so that it makes the fixes.
  Agents keep earlier conversation context, so you can narrow the scope of an instruction, such as "only section 2 of that draft from earlier."
- If teammates need to discuss findings with each other, the leader relays the messages. Always leave outputs as files.

**Output locations:**

| Teammate | Output path |
|------|----------|
| {teammate-1} | `_workspace/{phase}_{teammate-1}_{artifact}.md` |
| {teammate-2} | `_workspace/{phase}_{teammate-2}_{artifact}.md` |

### Phase 4: Freeze outputs

Named agents still receive messages after they report completion. If one edits an output it already handed off while answering a late question from another teammate, the next phase works from the content as it was before the change. Do not block cross-check messages between teammates, because they can catch errors. Instead, freeze the outputs each time you move to the next phase, so that the files the next phase reads do not change midway.

1. Use TaskList and completion notifications to confirm that every teammate on the previous phase reported completion.
2. Tell those teammates about the freeze with SendMessage. Example: "The {phase} outputs are now frozen. If you need to fix anything after this, do not edit the existing file. Write a new version file such as `{phase}_{teammate}_{artifact}_v2.md` and tell the leader."
3. Record the output hashes. Example: `shasum _workspace/{phase}_* > _workspace/freeze_{phase}.sha` (`md5sum` also works)
4. Pass the output paths and the hash file path together in the prompt of the agent that handles the next phase.

If there are several collaboration phases, follow the same procedure at every phase boundary.

### Phase 5: Integrate
1. Confirm with TaskList that all tasks are done.
2. Read each output with Read and apply {integration/verification logic}.
3. Just before you create the final output, recompute the hashes, e.g. `shasum -c _workspace/freeze_{phase}.sha`, to confirm that the frozen outputs did not change. If a hash differs or a new version file appeared, check what changed and decide whether to re-run the phases that read the old content.
4. Create the final output at `{output-path}/{filename}`.

### Phase 6: Wrap up
1. Leave `_workspace/` so that you can verify later and review how the work went.
2. Report a summary of the results to the user.
   There is no procedure to disband the team. Agents end automatically when their work is done. Stop them with TaskStop if needed.

## Error handling

| Situation | Response |
|------|------|
| A teammate does not respond or has stopped | Check its status with SendMessage and instruct it again. If that still fails, run the same custom type under a new name and pass the needed work context in the prompt. |
| The cause of the stop is an exhausted usage limit, expired authentication, or permission denied | Retrying gives the same result, so do not instruct it again or run a replacement agent. Open the partial outputs yourself to confirm how far the work actually got, record what is missing in a file in `_workspace/`, and report to the user. For a usage limit, also tell the user when it resets. The leader fills in only facts it has confirmed directly. It does not guess an agent's judgment (e.g. which material it excluded and why). |
| More than half of the teammates failed | Tell the user and confirm whether to continue. |
| The time limit is exceeded | Proceed with the results received so far, and state the unfinished areas in the report. |
| Data conflicts | Do not delete it. Write the items side by side with their sources. |
| Task status is reflected late | Check with TaskList, then update it directly with TaskUpdate. |

## Test scenarios

### Normal flow
1. The user provides {input}. In Phase 2, run {N} agents and register {M} tasks.
2. In Phase 3, exchange feedback {K} times. In Phase 4, freeze the outputs, then integrate the results in Phase 5.
3. Expected result: `{output-path}/{filename}` is created.

### Error flow
1. In Phase 3, {teammate-2} does not respond.
2. Check its status with SendMessage and instruct it again. If that still fails, run a replacement agent named "{teammate-2}b" and pass it the existing output paths.
3. The final report says "Part of the {teammate-2} area was redone".
```

---

## Template C: Sub-agent delegation

```markdown
---
name: {domain}-orchestrator
description: "Delegates independent {domain} tasks to sub-agents. Use when the user asks with any of {initial run keywords}. Also use for follow-up work such as revising results, partial re-runs, updates, additions, running again, and improving previous results."
---

## Execution mode: Sub-agent delegation

## Procedure

### Phase 0: Check existing work
Check whether `_workspace/` exists and decide whether to run for the first time, re-run only part, or run fresh.

### Phase 1: Prepare
Analyze the input and create `_workspace/`.

### Phase 2: Parallel execution
Call the Agent tool N times at the same time in one message. It runs in the background by default.

| Agent | `subagent_type` | Input | Output |
|---------|--------------|------|------|
| {agent-1} | {type} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` |
| {agent-2} | {type} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` |

In `{type}`, write the name of a custom type or a built-in type.

Wait for the completion notifications. The main agent does not redo a search it already handed off.

### Phase 3: Integrate
1. Collect and integrate the return values and file outputs, then create the final output.

### Phase 4: Wrap up
Leave `_workspace/` and report a summary of the results to the user.

## Error handling
- If one agent fails, retry once. If it fails again, state what is missing and continue.
- Do not retry failures where retrying gives the same result, such as an exhausted usage limit, expired authentication, or permission denied. Open the partial outputs yourself to confirm how far the work actually got, record what is missing in a file in `_workspace/`, and report to the user. For a usage limit, also tell the user when it resets. The main agent fills in only facts it has confirmed directly, and does not guess an agent's judgment.
- If more than half of the agents fail, tell the user and confirm whether to continue.
```

---

## Combining Execution Modes by Phase (Mixed Mode)

Use the right execution mode for each phase. Write `**Execution mode:**` at the top of each phase.

```markdown
## Execution mode: Mixed

| Phase | Execution mode | Reason |
|------|----------|-----------|
| Phase 1 (pre-check) | The main agent does it directly or delegates to a sub-agent | The task list must be fixed. |
| Phase 2 (bulk collection and verification) | Workflow orchestration | A list fixed in advance must be processed in distributed form, with adversarial verification. |
| Phase 3 (agreement and integration) | Persistent agent collaboration | Conflicting data must be discussed until there is agreement. |
| Phase 4 (independent verification) | Sub-agent delegation | One quality-verification agent can verify independently. |
```

**Execution mode transition rules:**
- Workflow orchestration → persistent agent collaboration: Save the structured data the workflow returned in `_workspace/`, and write the file paths in the persistent agents' prompts.
- Persistent agent collaboration → workflow orchestration: Freeze the team outputs (Phase 4 of Template B), then put the list of file paths into the script as `args`.
- At every point where the execution mode changes, write down the data handoff path, so that no phase fails to find the previous phase's results.

---

## Writing Principles for All Templates

1. **State the execution mode at the top of the document.** For mixed mode, put the execution mode of each phase in a table.
2. **In workflow orchestration mode, describe the script structure in detail.** Specify `phases`, the `schema` summary, and the items to put in `args` without omission.
3. **In persistent agent collaboration mode, describe how to use `name`, SendMessage, and TaskCreate in detail.** Include the list of agents to run, the communication rules, dependencies between tasks, and the output freeze procedure at phase boundaries.
4. **In sub-agent delegation mode, write every Agent parameter.** State whether it is a one-shot run without `name`, and specify `subagent_type`, `prompt`, and the output path.
5. **Write file paths clearly.** Write paths relative to `_workspace/`, and follow the `{phase}_{agent}_{artifact}.{ext}` rule for file names.
6. **State the dependencies between phases.** Describe in particular detail how data passes at the points where the execution mode changes.
7. **Prepare for errors that can actually happen.** Do not assume every task succeeds. Define how to handle each situation.
8. **Always include test scenarios.** Write one normal scenario and at least one error scenario.
9. **Do not include items used only in v1.** If you referenced TeamCreate, TeamDelete, `team_name`, broadcast, or the experimental flag, you wrote it wrong.

## Follow-up Request Phrases to Put in `description`

Put the following phrases in so that this skill is selected not only on the first run but also when the user revises or re-runs the results.

- re-run, run again, update, revise, supplement
- "redo only the {part} of {domain}"
- "based on the previous results", "improve the results"
- Request phrases common in the domain (e.g. for a launch strategy harness: "launch", "promotion", "trending")

Without follow-up request phrases, this harness may not be selected again after the first run.
