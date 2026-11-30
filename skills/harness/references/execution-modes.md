# Execution Modes in Detail — The Three Modes of Harness v2

This document describes the main features, constraints, and selection criteria of the three execution modes that harness v2 provides. It supplements Phase 2-1 of `SKILL.md`.

---

## Table of Contents

1. [Mode A: Workflow orchestration](#1-mode-a-workflow-orchestration)
2. [Mode B: Persistent agent collaboration](#2-mode-b-persistent-agent-collaboration)
3. [Mode C: Sub-agent delegation](#3-mode-c-sub-agent-delegation)
4. [Decision tree for choosing an execution mode](#4-decision-tree-for-choosing-an-execution-mode)
5. [v1 to v2 migration](#5-v1-to-v2-migration)

---

## 1. Mode A: Workflow orchestration

Run an orchestration script with the `Workflow` tool. **Code**, not the model's judgment in the moment, decides the control flow: distributed execution (fan-out), loops, and conditional branches. The same input therefore reproduces the same structure easily, and the mode suits running many agents in parallel.

```
[Main agent] → Workflow(script)
           ├── phase('Explore'): pipeline(items, item => agent(...))
           ├── phase('Verify'): for each finding, look for evidence that refutes it (parallel)
           └── return { confirmed }   ← structured final result
```

**Main features:**
- `agent(prompt, opts)` — Runs a sub-agent. If you set a JSON Schema in `opts.schema`, it returns a structured object that has passed schema validation. You do not need to parse it separately, and it retries automatically when the output does not match the schema. Set `opts.agentType` to use a custom type defined in `.claude/agents/`. Use `opts.effort` to adjust reasoning effort, and `opts.isolation: 'worktree'` to isolate file changes.
- `pipeline(items, stage1, stage2, ...)` — Each item passes through several stages independently. There is no synchronization barrier between stages, so **use it by default for multi-stage work.**
- `parallel(thunks)` — A synchronization barrier that waits until all tasks finish. Use it only when the next stage needs **all** of the previous stage's results. Deduplication or early exit based on a total count are examples.
- `phase(title)` / `log(msg)` — Groups progress for display and tells the user what is happening now.
- `budget` — Links to the token budget the user sets (e.g. "+500k"). Use `budget.total` and `budget.remaining()` to scale the work dynamically.
- `workflow(nameOrRef, args)` — Runs another workflow nested one level deep. Use it for hierarchical delegation of work.

**Characteristics:**
- Code decides the control flow, so the same input follows the same execution structure.
- Structured output (`schema`) lets you pass schema-conformant data between stages.
- `resumeFromRunId` resumes an interrupted run. Unchanged `agent()` calls return cached results immediately, so a partial re-run costs little.
- It runs in the background and sends a notification when the work finishes.

**Constraints:**
- **The user must ask first.** You may use it only when the user directly asked for a workflow or for orchestration of multiple agents, or when you run a skill that explicitly calls `Workflow`. Orchestration skills that the harness builds fall under the second case. Even so, keep the default agent count low, and use large-scale distributed execution only when the user explicitly asks for it.
- Scripts accept only plain JavaScript, not TypeScript syntax. `Date.now()`, `Math.random()`, and `new Date()` without arguments break resumption, so you cannot use them. Pass timestamps through `args`.
- The `meta` block accepts only literals. Variables, function calls, and spread syntax are not allowed.
- Each session has a cap on how many agents can run at the same time. Work above the cap goes into a queue automatically. The total number of agents a single workflow run can call is also limited, to prevent runaway execution.
- A failed or skipped `agent()` returns `null`. `parallel()` does not throw when a call fails, so always apply `.filter(Boolean)` to its results.
- The `parallel()` barrier only aligns the moment the work finishes. It does not prevent edits after that. In mixed mode, a named agent that `SendMessage` wakes after a workflow phase ends can edit that phase's output files, so freeze outputs at the boundary where the mode changes (Phase 4 of Template B in `orchestrator-template.md`).

**Good fit:** Distributed execution over a list you can fix in advance, such as N files or M perspectives; repeating until no new items appear (loop-until-dry) and adversarial verification; large-scale migrations and audits; structured report generation

**Poor fit:** Work where you must find targets as the conversation goes on, so you cannot fix the list in advance; work that needs frequent consultation with the user midway

> For concrete script skeletons and pitfalls, see `workflow-recipes.md`.

## 2. Mode B: Persistent agent collaboration

Run named agents and coordinate them with a shared task list and `SendMessage`. This replaces the v1 "agent team" mode.

**Biggest difference from v1:** `TeamCreate` and `TeamDelete` no longer exist. You do not create an explicit team object as in v1. Agents that you run with a name in a session belong to one collaboration group that forms automatically.

```
[Main agent (leader)]
    ├── Agent(name: "researcher", subagent_type: "...", prompt: ...)   ← parallel run
    ├── Agent(name: "critic", ...)
    ├── TaskCreate(tasks + dependencies) → shared task list
    ├── SendMessage({to: "researcher"}, ...)  ← further instructions with conversation context kept
    └── Receive completion notifications → collect results → final synthesis
```

**Main features:**
- `Agent(name: ..., subagent_type: ..., model: ..., prompt: ...)` — Setting `name` makes a persistent agent that you can call again with `SendMessage`. It runs in the background by default and sends a notification when it finishes. If you must wait for the work to finish, set `run_in_background: false`.
- `SendMessage({to: name})` — Lets a previously run agent continue its work **with its conversation context kept**. You need it for iterative revision where results go back and forth.
- `TaskCreate` / `TaskUpdate` / `TaskList` / `TaskGet` — Share a task list. Use them to manage dependencies and progress between tasks, and for a supervisor that assigns tasks based on progress.
- `TaskStop` — Stops a background task that is running out of control or is no longer needed.

**Characteristics:**
- Agents remember previous conversations and work history, so they can handle follow-up requests such as "In the same session, fix only section 2 of the draft you made earlier."
- Agents share findings with each other, discuss differing opinions, and correct the work direction right away.
- You can keep using the same specialist agents for as long as the session lasts.

**Constraints:**
- The main agent (leader) coordinates directly, so more agents means more load on the leader. Three to five agents is about right.
- Deeply nested delegation slows responses and tends to lose conversation context. We recommend keeping delegation within two levels.
- It costs more tokens than a single sub-agent call.
- Named agents still receive messages after they report completion, so while answering a late question from another agent they can edit an output they already handed off. If the next phase reads that output, freeze it at the phase boundary. The freeze procedure is in Phase 4 of Template B in `orchestrator-template.md`.

**Good fit:** Work where a writer and a reviewer pass results back and forth for iterative revision; discussing conflicting data and merging it into one; a supervisor assigning tasks based on progress; work that needs specialist agents for the whole session

**Poor fit:** One-off tasks where you only need the result; large-scale distributed execution over a task list you can fix in advance

## 3. Mode C: Sub-agent delegation

Call the `Agent` tool once and hand the task to a sub-agent. Only the result returns to the main agent, and agents do not communicate with each other.

```
[Main agent] → Agent(sub A) ─┐
             → Agent(sub B) ─┼→ (parallel, background by default) → receive completion notifications → collect results
             → Agent(sub C) ─┘
```

**Characteristics:**
- Low overhead and fast. The main agent receives a summarized result.
- Independent calls sent **bundled in one message** run at the same time.
- Runs in the background by default. If you need the result right away, set `run_in_background: false`.
- The main agent does not redo a search it already delegated. It waits for the result.

**Constraints:**
- Agents cannot communicate with each other, and conversation context does not carry over after the call ends. To start as a new task, call without `name`.
- The main agent handles all coordination.

**Good fit:** One-pass research and collection; picking the needed specialist and receiving only the result; a single round of independent verification

**Poor fit:** Work that needs iterative revision with results going back and forth; large-scale distributed work whose execution flow you can fix in advance

## 4. Decision tree for choosing an execution mode

```
Can you express the task list, verification criteria, and loop conditions in code in advance?
├── Yes → Workflow orchestration (Mode A)
│        Code decides the control flow, not the model's judgment.
│        But respect the condition that the user must ask first, and do not add more agents than needed.
│
└── No → Does quality improve when results go back and forth repeatedly and conversation context carries over?
              ├── Yes → Persistent agent collaboration (Mode B)
              │
              └── No → Are there two or more agents?
                            ├── Yes → Parallel sub-agent delegation (Mode C)
                            └── No → Single sub-agent call (Mode C)
```

**Choosing mixed mode:** If the answer to the questions above differs by phase, mix execution modes. These combinations are common.

| Combination | Structure | Example |
|------|------|------|
| Workflow collection → persistent integration | A → B | Collect material at scale in distributed form, then the team discusses conflicting data and reaches agreement |
| Persistent generation → workflow verification | B → A | The team creates a draft, then runs adversarial verification in distributed form for each finding |
| Sub-agent pre-survey → workflow main work | C → A | The main agent or a sub-agent first identifies the task list, then passes that list to the workflow as `args` |

**Principle of checking the list before orchestration:** Before you start a workflow, briefly look over the file list, review targets, and research items, and fix the task list. Knowing the shape of the work before execution makes the script simpler and cuts unneeded work.

## 5. v1 to v2 migration

If you find an orchestration skill or agent definition that an existing v1 harness built, propose converting it to v2 format according to the table below.

| v1 element | Status | v2 replacement |
|---------|------|---------|
| `TeamCreate(team_name, members)` | **Removed** | Run `Agent(name: ...)` calls in parallel in one message. Named agents belong to a collaboration group that forms automatically in the session, so you do not need a separate team object. |
| `TeamDelete` / "team cleanup" phase | **Removed** | Delete that phase. Agents end naturally when they finish their work. Stop them with `TaskStop` if needed. |
| "Only one active team per session" constraint | **Changed form** | There is no longer an explicit team object, so the v1 constraint does not apply. Named agents work together in a collaboration group that forms automatically in the session. |
| `SendMessage({to: "all"})` broadcast | Changed | Send a separate `SendMessage` only to each recipient that needs it. |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | **Not needed** | Remove it from all documents and scripts. |
| Forcing `model: "opus"` on every agent | Policy dropped | Choose a model for each agent based on the nature of its work. When in doubt, use `sonnet`, and keep model inheritance only where you chose it on purpose. |
| Large-scale distributed execution built as a team | Improved | Move it to a `Workflow` script. Code decides the control flow, it uses structured output, and the run can resume. |
| "Phase 0: Check conversation context" in orchestration skills | Kept | Keep the existing procedure, but add the `resumeFromRunId` option for workflow orchestration mode. |
| `_workspace/` file-writing rules | Kept | Use them as they are. |
| `CLAUDE.md` location guidance and change history | Kept | Use them as they are. |

**Migration procedure:**
1. In the existing orchestration skill, remove references to `TeamCreate`, `TeamDelete`, broadcast, and the experimental flag.
2. Find the distributed-execution and verification-loop sections. If you can fix their execution flow in code in advance, convert them to workflow orchestration mode.
3. Rewrite the remaining collaboration sections in persistent agent collaboration syntax (`Agent(name:)` + `SendMessage` + `TaskCreate` / `TaskUpdate`).
4. Remove the blanket `model: "opus"` setting from agent definitions, and keep only settings that have a reason.
5. Run Phase 6 verification (structure verification and test runs) again, and record it in the `CLAUDE.md` change history.
