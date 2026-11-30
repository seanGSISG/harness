# Team Composition Patterns — Six Basic Patterns, Quality Verification, Agent Definitions

This document supplements Phase 2-2 and Phase 3 of `SKILL.md`. It describes the execution mode that v2 recommends for each pattern. See `execution-modes.md` for details.

---

## Table of Contents

1. [Six Basic Patterns](#1-six-basic-patterns)
2. [Quality Verification Patterns (Added in v2)](#2-quality-verification-patterns-added-in-v2)
3. [Composite Patterns](#3-composite-patterns)
4. [Agent Type Selection](#4-agent-type-selection)
5. [Agent Definition Structure](#5-agent-definition-structure)
6. [Agent Splitting Criteria](#6-agent-splitting-criteria)
7. [Agent Reuse Design](#7-agent-reuse-design)
8. [Distinguishing Skills and Agents](#8-distinguishing-skills-and-agents)

---

## 1. Six Basic Patterns

### 1-1. Pipeline

Work proceeds in a fixed order. The output of the previous agent becomes the input of the next agent.

```
[Analyze] → [Design] → [Implement] → [Verify]
```

**Fits:** When each stage depends heavily on the output of the previous stage

**Example:** Novel writing — world → characters → plot → writing → editing

**Caution:** If one stage is late, the whole job is late. Design each stage to be as independent as possible.

**Execution mode recommended in v2:** If you can list the stages and items in advance, use **workflow orchestration** with `pipeline()`. Each item moves to the next stage as soon as it finishes the previous one. There is no need to wait for all items of a stage to finish, so the total run time is also shorter. If a person must review the outputs between stages, call sub-agents one after another.

### 1-2. Fan-out/Fan-in

Process independent tasks at the same time, then merge the results into one.

```
          ┌→ [Expert A] ─┐
[Split] → ├→ [Expert B] ─┼→ [Merge]
          └→ [Expert C] ─┘
```

**Fits:** When the same input must be analyzed separately from several angles or domains

**Example:** Comprehensive research — research official sources, press, community, and background at the same time, then compile one report

**Caution:** How you merge the results decides the overall quality.

**Execution mode recommended in v2:** Consider **workflow orchestration** first. Define the list of angles as an array, send it to `pipeline()`, receive the results against a `schema`, and merge them in code. Use `parallel()` only when you must collect all results before removing duplicates. In that case, the next step starts only after all parallel calls finish. For research with 2 to 4 researchers who must share findings in real time, persistent agent collaboration also fits.

### 1-3. Expert Pool

Select and call only the experts that fit the input and situation.

```
[Classifier] → { Expert A | Expert B | Expert C }
```

**Fits:** When each input type needs a different way of processing

**Example:** Code review — call only the expert for the relevant domain among security, performance, and architecture experts

**Caution:** If the classifier agent misclassifies the input, it cannot select the right expert.

**Execution mode recommended in v2:** Use **sub-agent delegation** to call only the needed experts, once. If you must continue a follow-up conversation with the same expert, give it a `name` and switch to persistent agent collaboration.

### 1-4. Producer-Reviewer

A producer agent and a reviewer agent work as a pair.

```
[Produce] → [Review] → (if problems are found) → re-run [Produce]
```

**Fits:** When the quality of the output must be verified and you can set objective judgment criteria

**Caution:** Set the maximum number of retries to 2 or 3 so that review and revision do not repeat forever.

**Execution mode recommended in v2:** If you can express the review criteria in code, use **workflow orchestration**. Use the adversarial verification pattern below to verify each finding in parallel. If you must coordinate subjective judgments, run the producer and reviewer as a **named pair of persistent agents**, and exchange feedback with SendMessage. The producer keeps the earlier conversation, so it can fix exactly what was pointed out.

### 1-5. Supervisor

A central agent manages the task state and splits the work to match progress.

```
              ┌→ [Worker A]
[Supervisor] ─┼→ [Worker B]    ← distributes by progress
              └→ [Worker C]
```

**Fits:** When the workload keeps changing, or when you must decide during the run how to split the work

**Difference from fan-out:** Fan-out sets the distribution before the work starts. A supervisor watches progress and redistributes the work.

**Caution:** If you split the work too finely, the supervisor must redistribute often and becomes a bottleneck.

**Execution mode recommended in v2:** Use **persistent agent collaboration**. The main agent, as leader, registers tasks with `TaskCreate`, receives completion notices from workers, and redistributes work with `SendMessage` and `TaskUpdate`. If you can settle the task list in advance and can also write the distribution procedure in code, switch to workflow orchestration. In that case the supervisor has nothing of its own to judge.

### 1-6. Hierarchical Delegation

An agent that receives a delegated task hands work down to its own sub-agents. Use this to split a complex problem into several levels.

```
[Lead] → [Team lead A] → [Workers A1, A2]
       → [Team lead B] → [Worker B1]
```

**Fits:** When the problem splits naturally into higher-level and lower-level tasks

**Caution:** At three or more levels, execution slows down and earlier work context may not pass down correctly. **Two levels or fewer is recommended.**

**Execution mode recommended in v2:** Orchestrate with nested workflows. A parent workflow calls a child workflow with `workflow(nameOrRef, args)`. Nested calls support only one level, which prevents the hierarchy from getting too deep. Alternatively, remove the hierarchy and restructure it as `phase()` steps in a single workflow.

## 2. Quality Verification Patterns (Added in v2)

These are workflow verification patterns to add to a harness where output accuracy matters. Their purpose is to filter out results that look right at a glance but are actually wrong.

| Pattern | Structure | When to use |
|------|------|------|
| **Adversarial verification** | Run N independent adversarial verification agents for each finding. Pass only the findings that more than half of the N agents judge `confirmed`, with sufficient evidence. | When findings or claims must be trustworthy (review, audit, research) |
| **Split-angle verification** | Do not give the N adversarial verification agents the same prompt. Assign each a different angle, such as correctness, security, or reproducibility. | When errors can occur in several types. Splitting the verification criteria catches errors that repeating the same verification would miss. |
| **Judge panel** | Judge N drafts, made with different approaches, in parallel. Write the final version from the highest-rated draft, and bring in the strengths of the other drafts where needed. | Design or planning with many possible solutions. Comparing several drafts is better than revising one draft again and again. |
| **Loop-until-dry** | Repeat the search until it finds 0 new items K times in a row. Record rejected items in `seen` too, so the same item is not proposed again and again. | Searches where you cannot know how many problems exist (bugs, issues, edge cases). A fixed number of rounds can miss problems that further rounds would find. |
| **Multi-criteria search** | Run agents in parallel that search by different criteria, such as container, content, entity, or time. | When one search criterion alone cannot find everything |
| **Gap review** | At the end, add one agent that checks only "Which search criteria were not used? Which claims were not verified? Which sources were not read?" | Just before merging the results. Feed newly found gaps into the next search task. |
| **Disclose the excluded count** | If you limit the scope with `top-N` or sampling, always record the number of excluded items with `log()`. | Every fan-out. If you do not disclose the excluded count, the user wrongly assumes that everything was checked. |

**Scaling principle:** Set the scale to match the research scope the user asked for. For "Check whether there are bugs," use a few searchers and one adversarial verification agent. For "Audit this thoroughly," add more searchers, have 3 to 5 adversarial verification agents verify each finding, and then run a synthesis step. If the requested scope is hard to judge, do research, review, and audit thoroughly, and do quick checks at a small scale.

> See `workflow-recipes.md` for implementation examples.

## 3. Composite Patterns

Real work combines several patterns.

| Composite pattern | Composition | Example |
|----------|------|------|
| **Fan-out/fan-in + producer-reviewer** | Make several drafts at the same time, then verify each one | Multilingual translation — translate into four languages in parallel, then a native-speaker reviewer for each language checks it |
| **Pipeline + fan-out/fan-in** | Run some of the sequential stages in parallel | Analysis (sequential) → implementation (parallel) → integration tests (sequential) |
| **Supervisor + expert pool** | The supervisor calls the expert that fits the situation | Customer inquiry handling — the supervisor classifies the inquiry, then assigns it to the right expert |
| **Search + adversarial verification + synthesis** | Search by several criteria → verify each finding → gap review → write the report | Comprehensive code audit, in-depth research |

In a composite pattern, choose the right execution mode for each stage. This setup is called mixed mode. The selection criterion is whether you can set the control flow of that stage in code in advance.

## 4. Agent Type Selection

When you call an agent, specify its type with the `subagent_type` parameter of the Agent tool or the `agentType` parameter of Workflow.

### Built-in types

| Type | Available tools | Good for |
|------|----------|-----------|
| `general-purpose` | All (including WebSearch, WebFetch) | Web research, general tasks, file edits |
| `Explore` | Read-only (excludes Edit, Write) | Finding where code is in a codebase. Do not use it for review or audit. |
| `Plan` | Read-only (excludes Edit, Write) | Architecture design, writing implementation plans |

### Custom types

Define a type in `.claude/agents/{name}.md`. When you call it, specify `subagent_type: "{name}"` or `agentType: "{name}"`. Set the tools and model in the YAML front matter.

### Selection criteria

| Situation | Recommended | Reason |
|------|------|------|
| Complex role, reused across many sessions | **Custom type** | Keeps the expert role and work principles consistent in a file. |
| Simple one-off research or collection where a detailed prompt is enough | `general-purpose` + detailed prompt | Uses a built-in type directly, with no separate definition file. |
| Searching only for code locations | `Explore` | It has no file edit tools, so there is no risk of wrong edits. |
| Writing only a design or plan | `Plan` | Focuses on analysis with no code changes. |
| Simple one-off file edit | `general-purpose` + detailed prompt | Handles it right away with a built-in type. |
| Implementation that is reused or needs expert rules | **Custom type** | Allows all needed tools and applies expert guidelines. |
| Editing several files in parallel | Custom type + `isolation: 'worktree'` | Prevents file edit conflicts between agents. Creating a worktree has a cost, so use it only for parallel edits. |

**Principle:** Make expert roles that you will reuse across sessions into custom types in `.claude/agents/{name}.md`. Do not make a separate definition file for a one-shot task that uses a built-in type as-is.

**Model policy:** Choose the model tier by task complexity, expected task duration, the scope of independent judgment needed, and the response speed needed. Use **fable** for the hardest tasks that must plan and run autonomously over a long time, and for agent orchestration. Use **opus** for design and architecture, code generation, complex analysis, cross-verification, and creative work. Use **sonnet** for routine tasks that need little judgment, such as log analysis, format conversion, static file checks, running deploy scripts, and simple collection. If it is hard to decide, choose sonnet. Do not give every agent the same model without a reason; leave the reason for each choice in a comment. See `model-selection-guide.md` for the detailed criteria.

## 5. Agent Definition Structure

```markdown
---
name: agent-name
description: "Describe the role in one or two sentences and list the phrases that trigger a call."
# tools: Read, Grep, Glob, Bash        ← Optional: set this to restrict the tools (read-only reviewers, etc.)
#                                         For agents that edit outputs, include Edit along with Write
# model: sonnet                         ← Choose to fit the task (model-selection-guide.md); record the reason in a comment
---

# Agent Name — One-Line Role Summary

You are a [role] expert in [domain].

## Core Role
1. Role 1
2. Role 2

## Work Principles
- Principle 1 (Write the reason too. Then the agent judges by the same standard in exceptional cases.)
- Principle 2

## Input/Output Rules
- Input: [where it receives what — file paths, args, previous stage outputs]
- Output: [where it writes what — a _workspace/ path or a structured return value]
- Format: [file format, structure, schema]

## Communication Rules (Persistent Agent Collaboration)
- First report: tell the leader the list of tools actually available (to check whether any tool listed in `tools` is missing)
- Messages received: [which messages it receives from whom]
- Messages sent: [which messages it sends to whom]
- Shared tasks: [which types of tasks it registers or requests]

## When Called Again
- If earlier outputs exist, read them and apply improvements.
- When user feedback arrives, revise only the relevant part.

## Error Handling
- [What to do on failure]
- [What to do when input is missing or ambiguous]

## Collaboration
- Relationships with other agents
```

**Workflow-only agents:** Include a "Structured Output" section instead of "Communication Rules." State the JSON structure to return, and note that the final text is **return data**, not a message to the user.

**Cautions when you restrict `tools`:**

- Give agents that edit outputs Edit along with Write. With only Write, the agent must rewrite the whole file even to change one line. If the output is large, the agent gives up on the edit and works around it by writing to a separate file, so the original output stays unfixed.
- There are cases where deferred-loading tools such as `TaskCreate` and `TaskUpdate` were not provided at run time even though they were listed in `tools` (observed in Claude Code 2.1.226; this can vary by environment). `SendMessage`, which is also a deferred-loading tool, was provided, so the boundary of which tools go missing is not clear. Have persistent agents report the list of tools actually available in their first report. If a tool is missing, the orchestrator does that work in its place (for example, the leader updates the task status with `TaskUpdate`), or removes the `tools` restriction from the definition file.

## 6. Agent Splitting Criteria

| Criterion | Split | Merge |
|------|------|------|
| Expertise | Split if the domains differ | Merge if the domains overlap |
| Parallelism | Split if they can run independently | Consider merging if they must run in order |
| Required information | Split if one agent would handle too much information | Merge if little information is needed and the task is short |
| Reusability | Split if other teams can reuse it | Consider merging if only this team uses it |

## 7. Agent Reuse Design

Before you create a new agent, compare its role with the existing agents in `.claude/agents/`. If you build or extend a harness many times, agents with the same role can pile up under different names.

| Relation to existing agents | Action |
|------|------|
| An existing agent fully covers the new role | Do not create a new one; call the existing agent. |
| It overlaps partly, and generalizing the existing agent lets it take on the new role too | Generalize and extend the existing agent. |
| It overlaps partly, but the domain is deliberately specialized | Create a new, separate agent. |
| The role scope is entirely different | Create a new one. |

**Principle:** The more an agent focuses on one role, the easier it is to reuse and the less duplication there is. If an extension gives an agent two or more roles, first consider whether you can split it.

**When you extend an existing agent:** The behavior of the orchestrators that call it can change too. Before you extend it, check which orchestrators call this agent, and reflect the broader role in its `description`. After you extend it, use a dry run (Phase 6-5 of `SKILL.md`) to confirm that the existing flow still works.

## 8. Distinguishing Skills and Agents

| Aspect | Skill | Agent |
|------|-------------|-----------------|
| Definition | Work procedures and a set of tools | Expert role and behavior principles |
| Location | `.claude/skills/` | `.claude/agents/` |
| Runs when | The user request matches the trigger conditions written in `description` | It is called directly with the Agent or Workflow tool |
| Purpose | "How to do it" | "Who does it" |

### Ways to connect skills and agents

| Method | Implementation | Fits when |
|------|------|-----------|
| **Skill tool call** | State in the agent prompt: `call /skill-name with the Skill tool` | The skill is an independent workflow and the user may also call it directly |
| **Embed in the prompt** | Write the skill content directly in the agent definition | The skill is short (50 lines or fewer) and only that agent uses it |
| **Load reference files** | Read the skill's `references/` files with `Read` only when needed | The skill has a lot of content that is needed only under specific conditions |

Call skills that several agents share with the Skill tool. Put a short skill that only one agent uses directly in its prompt, and if the content is large, load only the reference files needed.
