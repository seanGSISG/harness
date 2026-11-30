---
name: harness
description: "Design a harness that fits the project, and create the expert agents and the skills each agent uses. Use when the user asks to 'set up a harness', 'build a harness', 'design a harness', 'harness engineering', or 'make an agent team'. Also use to build an automation system for a new domain or project, or to restructure or extend an existing harness. Also use for requests to operate or maintain an existing harness, such as 'check the harness', 'audit the harness', 'harness status', or 'sync agents/skills'. For work that reviews run results and applies feedback, use the harness:evolve skill."
---

# Harness v2 — Agent Team and Skill Design

Design a harness that fits the project. Define the role of each agent, and create the skills that agents follow when they work.

## Core Principles

1. Create agent definitions in `project/.claude/agents/` and skills in `project/.claude/skills/`. Write who does the work in the agent, and how to do that work in the skill.
2. Pick the execution mode by the work flow. If code can set the order and the loop conditions, coordinate with a workflow. If the work needs feedback back and forth with the same expert, use persistent agents. Give work that needs a result only once to a sub-agent. Phase 2 covers the detailed selection criteria.
3. Pick the model by the task's complexity, duration, autonomy, and response speed. Use fable for the hardest tasks that need a plan and long autonomous execution. Use opus for design, code generation, complex analysis, and cross-verification. Use sonnet for everyday tasks such as log analysis, format conversion, and simple collection. Phase 3 covers the detailed criteria.
4. So that a new session can also load the orchestrator skill, record only the trigger conditions and the change history in `CLAUDE.md`.
5. Keep applying what you learn from run results to agents, skills, and `CLAUDE.md`. The `harness:evolve` skill does the retrospective and finds the changes.
6. Write the agent definitions, skills, orchestrator, and `CLAUDE.md` records that you create in the language the user uses in the conversation. Do not write outputs in English just because this skill document and the templates in `references/` are written in English. Also translate the template titles and example text into that language. If the user sets a language, follow it. If the user does not set one and you extend an existing harness, follow the language of the existing files.

## Procedure

### Phase 0: Audit the Current State

When the harness skill loads, check the existing setup first.

1. Read `project/.claude/agents/`, `project/.claude/skills/`, and `project/CLAUDE.md`.
2. Pick the procedure to follow from the current state.
   - **New build**: If the agent or skill directories do not exist or are empty, run every phase from Phase 1.
   - **Extend the existing setup**: If you must add agents or skills to an existing harness, run only the phases that the table below requires.
   - **Operations and maintenance**: If you must audit, fix, or sync an existing harness, go to the operations procedure in Phase 7.

   | Change | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 | Phase 6 |
   | --- | --- | --- | --- | --- | --- | --- |
   | Add an agent | Skip and use the Phase 0 result | Decide only which execution mode, team, and phase to put it in | Required | When it needs its own skill | Update the orchestrator | Required |
   | Add or change a skill | Skip | Skip | Skip | Required | When the links change | Required |
   | Change the structure or execution mode | Skip | Required | Affected agents only | Affected skills only | Required | Required |

3. If the existing orchestrator contains `TeamCreate`, `TeamDelete`, or `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`, it is a v1 output. It does not work in the current runtime, so propose a move to v2. For the detailed method, follow "v1 to v2 migration" in `references/execution-modes.md`.
4. Compare the actual agent and skill lists with the `CLAUDE.md` records and find mismatches.
5. Tell the user the audit result and the execution plan, and get confirmation.

### Phase 1: Analyze the Domain and the Work

1. Identify the project's domain and goal from the user's request.
2. Divide the work into the types it needs, such as generation, verification, editing, and analysis.
3. Check the work flow so that you can pick an execution mode.
   - Can you list the items to process in advance? Example: move N files, or review M perspectives.
   - Does the work need a loop that verifies the output and fixes it again?
   - Do the agents get a better result when they exchange opinions?
   - Must the work keep talking to the same expert within one session?
4. Find overlaps or conflicts with the existing agents and skills that you found in Phase 0.
5. Look through the codebase and identify the tech stack, data model, and main modules.
6. Match the level of your explanations to the terms and the level of questions the user uses. For a user with little coding experience, do not use terms such as assertion or JSON Schema without an explanation.

### Phase 2: Design the Execution Mode and the Team Structure

#### 2-1. Select the Execution Mode

Harness v2 uses three multi-agent features of Claude Code. Pick one of the following modes to fit the work flow.

| Execution mode | Features used | Suitable work |
| --- | --- | --- |
| **Workflow orchestration** | `agent()`, `pipeline()`, `parallel()`, `phase()` in a `Workflow` script | Work where code can set the item list, the verification procedure, and the loop count. Work that needs schema-shaped results or dozens or more `Agent` calls |
| **Persistent agent collaboration** | `Agent(name:)`, `SendMessage`, `TaskCreate`, `TaskUpdate` | Work where named experts keep the conversation context and repeat feedback, negotiation, and joint editing |
| **Sub-agent delegation** | One `Agent` call. Runs in the background by default, and calls can run in parallel | Work where agents do not need to talk to each other and you need the result only once |

Decide in this order.

1. If you can express the item list, the verification criteria, and the loop conditions in code in advance, use a workflow. Do not leave a fixed flow to the model's judgment of the moment, so that you can run it again in the same way.
2. If code cannot easily set the flow, and the agents must talk to each other or remember earlier context, use persistent agents.
3. If neither condition applies and you need only the result, give the work to a sub-agent.
4. If the nature of the work differs between phases, use a mixed mode. Write the execution mode of each phase in the orchestrator.

The `Workflow` tool needs explicit user consent. If the user asked for a workflow run directly, or the user loaded an orchestrator skill that tells you to call `Workflow`, treat this as consent. Limit a default run to a few agents. Scale it up only when the user asks for a broad investigation with words such as "thorough" or "exhaustive".

> For the execution mode comparison, concurrency limits, schemas, token budgets, and resume conditions, see `references/execution-modes.md`.

#### 2-2. Select the Team Structure

1. Divide the work by area of expertise.
2. Pick the structure that fits the work from the six below. The detailed criteria are in `references/team-patterns.md`.
   - **Pipeline**: Takes the result of the previous step and processes it in order. Suits `pipeline()`.
   - **Fan-out/fan-in**: Processes independent tasks in parallel, then merges the results. Use `pipeline()`, and `parallel()` only when needed.
   - **Expert pool**: Selects and calls only the experts that fit the input. Suits sub-agents or persistent agents.
   - **Producer-reviewer**: One agent creates and another agent reviews. Use adversarial verification in a workflow, or a pair of persistent agents.
   - **Supervisor**: A central agent watches progress and reassigns work. Use persistent agents and a shared task list.
   - **Hierarchical delegation**: A higher agent delegates again to lower agents. Use it only within two levels, and limit workflow nesting to one level.
3. If the accuracy of the output matters, combine the following verification methods.
   - **Adversarial verification**: Attach N adversarial verification agents to each finding. Pass only the findings that a majority judges `confirmed` with enough evidence. Do not count a `refuted` or `uncertain` verdict as a pass.
   - **Judge panel**: Create N drafts separately, judge them in parallel, and build the final version from the best draft.
   - **Loop-until-dry**: Search until the number of new findings is 0 for K consecutive rounds.
   - **Multi-criteria search**: Investigate in parallel by different criteria, such as container, content, entity, and time.
   - **Gap reviewer**: Make the last agent look only for missing content.

#### 2-3. Criteria for Splitting Agents

Split agents by the expertise they need, whether the work can run in parallel, the conversation context they must keep, and how likely they are to be reused. For the detailed table, see "Agent splitting criteria" in `references/team-patterns.md`.

### Phase 3: Write the Agent Definitions

Define expert agents that you will reuse across sessions as `project/.claude/agents/{name}.md` files. Do not put a role that you will use again only directly in the `prompt` of the `Agent` tool.

- A file definition lets the next session reuse the agent. Call it with `subagent_type: "{name}"` in the `Agent` tool, and with `agentType: "{name}"` in `Workflow`.
- Collaboration results are stable when you set in advance what the agents exchange.
- Write who does the work in the agent and how to do that work in the skill, so that the two do not mix.

Create reusable expert roles as user-defined types in files, and when you call one, set that file's name in `subagent_type` or `agentType`. Do not create a separate definition file for one-off work that uses a built-in type such as `general-purpose`, `Explore`, or `Plan` as-is.

#### Check for Overlap with Existing Agents

Before you create a new agent file, check whether its role overlaps with an existing agent in `project/.claude/agents/`. Do not skip this check even when you skip Phase 1 and only add an agent. If you build or extend a harness many times, agents with the same role can pile up under different names. If they overlap, do not create one with a new name. Use or extend the existing agent. For the criteria and the exception (a deliberately domain-specialized agent), see "Agent reuse design" in `references/team-patterns.md`.

#### Model Selection Criteria

Pick a model for each agent by the task's complexity, duration, autonomy, and response speed. Set it in `model:` in the YAML front matter, or in the call argument `model` or `opts.model`. Leave the reason for the choice as a comment in the agent definition or the orchestrator.

| Model | Selection criteria | Typical tasks |
| --- | --- | --- |
| **fable** | The hardest tasks, where the agent must plan for itself, link many steps, and run autonomously for a long time | Agent coordination, planning and long execution, integration of large bodies of material, turning vague ideas into concrete ones |
| **opus** | Expert tasks with a clear scope that need deep reasoning and analysis | Design and architecture, code generation, complex analysis, cross-verification, critique of research methods, creative writing |
| **sonnet** | Everyday tasks with a clear procedure where fast processing matters | Log analysis, format conversion, static file checks, running deployment scripts, simple collection, general writing and summaries |

- If the agent must change its next plan based on earlier results and run autonomously for a long time, use fable. If it analyzes one problem with a fixed scope in depth, use opus. For example, opus suits a deep critique of one paper, and fable suits a review of dozens of papers that ends with a strategy and a report.
- For general tasks where the choice is unclear, use sonnet as the default.
- Do not set every agent to fable or opus only because the agent is important. Pick the model by the actual nature of the task, not by the agent's rank.
- Even if you use fable for a higher agent that plans and coordinates, pick a separate model for each lower worker to fit its task.

> For detailed criteria by model, see `references/model-selection-guide.md`.

#### What to Put in the Definition File

Always put `name` and `description` in the YAML front matter. If needed, add `tools` to limit the tools the agent can use and `model` to change the model. For read-only review and analysis agents, remove Edit and Write from `tools` so that they cannot change files.

Conversely, give an agent that fixes outputs Edit together with Write. Without Edit, the agent must rewrite the whole file even to fix one line, so when the output is large, the agent gives up on the fix and works around it. Also, there are cases where the tools listed in `tools` were not given at run time. So make persistent agents report the list of tools they can actually use in their first report.

In the body, always write the core role, work principles, input and output rules, error handling, and the collaboration method. For persistent agents, add a `## Communication Rules` section that sets who they exchange `SendMessage` with and how they use the shared task list.

> For the definition template, a full example, and what to watch when you limit `tools`, see "Agent definition structure" in `references/team-patterns.md`.

#### When You Add a QA Agent

- Give the QA agent a type that can use all verification tools. `Explore` is read-only, so it cannot run verification scripts.
- Do not check only whether files exist. Compare the response shape of the API with the response shape that the frontend hook expects.
- Do not check only once after all the work is done. Check each module as soon as it is complete.
- For the detailed method, follow `references/qa-agent-guide.md`.

### Phase 4: Write the Skills

Create the skill that each agent follows in `project/.claude/skills/{name}/SKILL.md`. For detailed writing guidance, follow `references/skill-writing-guide.md`.

#### 4-0. Check for Overlap with Existing Skills

Before you create a new skill, check whether its function overlaps with an existing skill in `project/.claude/skills/`. If it overlaps, do not create one with a new name. Link the existing skill to the agent or extend it. For the criteria, the exception (a deliberately domain-specialized skill), and how far to generalize, see "Designing skills for reuse" in `references/skill-writing-guide.md`.

#### 4-1. Directory Structure

```
skill-name/
├── SKILL.md              # Required
│   ├── YAML front matter # name and description required
│   └── Markdown body
├── scripts/              # Optional: code for tasks that repeat or must always give the same result
├── references/           # Optional: reference documents read only when needed
└── assets/               # Optional: files used in outputs, such as templates and images
```

#### 4-2. Write the Trigger Conditions in description

Claude reads a skill's `name` and `description` to decide which skill to load. In `description`, write specifically what the skill does and when to use it. Also separate out cases that look similar but must not use it.

**Bad example:** `"A skill that processes PDF documents"`

**Good example:** `"Performs PDF tasks such as reading PDF files, extracting text and tables, merging, splitting, rotating, watermarking, encrypting, and OCR. Always use when the user mentions a .pdf file or asks for a PDF output."`

#### 4-3. Principles for Writing the Body

| Principle | How to apply it |
| --- | --- |
| **Explain the reason first** | Do not only list `ALWAYS` and `NEVER`. State why the rule is needed. When the agent knows the reason, it can judge correctly in exceptional cases too. |
| **Write concisely** | Keep `SKILL.md` under 500 lines. Delete content that does not help judgment, or move it to `references/`. |
| **Generalize to principles** | Do not make rules that fit only a specific example. Write criteria that apply to many inputs. |
| **Bundle repeated code in advance** | If several agents write the same script again during tests, put it in `scripts/`. |
| **Write as instructions** | Pick one sentence form that fits the document, such as "Do X." or "The agent does X.", and use it throughout. The action to take must be clear. |

#### 4-4. Load Only the Needed Information, Step by Step

A skill loads the information and code it needs at these points.

| Information | When it loads | Recommended size |
| --- | --- | --- |
| **Metadata** (`name`, `description`) | Always | About 100 words |
| **`SKILL.md` body** | When the skill loads | Under 500 lines |
| **`references/`** | When that material is needed | No limit |
| **`scripts/`** | When it runs repeated work or work that must always give the same result | No limit. It can run without being read |

- When `SKILL.md` approaches 500 lines, move details to `references/`, and write in the body which file to read and when.
- If a reference document is over 300 lines, put a table of contents at the top.
- If the guidance differs by domain or framework, split the reference documents so that the agent reads only the files it needs.

#### 4-5. Link Agents and Skills

- One agent can use one or more skills.
- Several agents can share the same skill.
- Write how to do the work in the skill, and the role that takes the work in the agent.

### Phase 5: Integrate and Set the Execution Order

The orchestrator is also a skill. It joins the individual agents and skills into one work flow, and sets who collaborates, when, and in what order. The full templates for each mode are in `references/orchestrator-template.md`, and workflow script examples are in `references/workflow-recipes.md`.

When you extend an existing harness, do not create a new orchestrator. Edit the existing file. When you add an agent, reflect it in the composition, the task assignment, and the data handoff order, and add the new trigger conditions to `description`.

#### 5-0. Orchestrator by Execution Mode

**A. Workflow orchestration**

Define a `Workflow` script in the orchestrator skill. Build the script from `meta`, `phase()`, `pipeline()`, `parallel()`, and `agent()`. Set user-defined types with `agentType`, and get schema-shaped results with `schema`.

```
[Orchestrator skill] → Workflow(script)
    ├── phase('Collect'): pipeline(items, ...)   ← fan out over a predefined list
    ├── phase('Verify'): adversarial verification or judge panel
    └── return structured results → main agent writes the summary report
```

**B. Persistent agent collaboration**

Start named agents, then coordinate them with the shared task list and `SendMessage`. `TeamCreate` and `TeamDelete` no longer exist. You do not create an explicit team object. Agents that you start with a name in a session belong to one collaboration group that forms automatically. You can send a message to such an agent again, and it keeps its earlier conversation context.

```
[Main agent (leader)]
    ├── Agent(name: "researcher", ...) / Agent(name: "critic", ...)  ← run in parallel
    ├── TaskCreate(tasks + dependencies)
    ├── SendMessage({to: "critic"}, "Review the researcher's draft")
    └── Collect and synthesize results
```

**C. Sub-agent delegation**

Call the `Agent` tool N times in parallel in one message, and collect the results from the completion notifications. The called agents run in the background by default.

If the nature of the work differs between phases, you can use a mixed mode. For example, a workflow can collect material and then persistent agents can reach agreement and integrate it. Or a workflow can run adversarial verification on the results that persistent agents made. Write `**Execution mode:**` above each phase.

#### 5-1. Data Handoff Methods

| Method | Implementation | Suitable execution mode | When to use |
| --- | --- | --- | --- |
| **Structured return value** | `agent(prompt, {schema})` in `Workflow` returns validated JSON | Workflow orchestration | When the next step must process the result in code |
| **Plain return value** | The return message of the `Agent` tool | Sub-agent | When the main agent collects summary results directly |
| **Message** | Direct handoff between agents with `SendMessage` | Persistent agent | When real-time coordination and feedback are needed |
| **Shared task list** | Share status with `TaskCreate` and `TaskUpdate` | Persistent agent | When you manage progress, dependencies, and dynamic assignment |
| **File** | Write to and read from an agreed path | All modes | When the data is large or you must check the work process later |

When you hand off data through files, follow these rules.

- Save intermediate outputs in `_workspace/` under the working directory.
- Use the file name format `{phase}_{agent}_{artifact}.{ext}`. Example: `01_analyst_requirements.md`
- Save only the final outputs to the path the user set. Keep `_workspace/` for later verification.

#### 5-2. Error Handling

Put an error handling policy in the orchestrator.

- Retry once. If it fails again, continue without that result, and write in the final report that it is missing. Do not delete conflicting data. Keep it with its sources.
- But do not retry failures that give the same result on every retry, such as an exhausted usage limit, expired authentication, or denied permission. A retry only uses up the remaining limit. Open the partial outputs yourself and check how far the work actually got. Record the missing content in a file, then report to the user. For a usage limit, also tell the user when the limit resets.
- When the orchestrator fills a gap that a stopped agent left, put in only facts that you checked yourself. Do not guess and fill in the agent's judgments (for example, which material it excluded and why). Filling them in by guess is the same as forging the records used for later verification.
- In a workflow, a failed or skipped `agent()` returns `null`, and `parallel()` does not throw failures as exceptions. Apply `.filter(Boolean)` to the result array, and report the number of missing items with `log()`.
- If a persistent agent does not respond, check its status with `SendMessage` and instruct it again. If that also fails, start the same user-defined type under a new name, and pass the needed work context in the prompt.

> For how to respond to each error type, see "Error handling" in the template for that execution mode in `references/orchestrator-template.md`.

#### 5-3. Work Scale

| Work scale | Number of persistent agents | `Agent` call scale in a workflow |
| --- | --- | --- |
| Small: fewer than 10 tasks | 2-3 | 2-5 calls |
| Medium: 10-20 tasks | 3-5 | About 10 calls. Calls over the concurrency limit wait automatically |
| Large: more than 20 tasks | Supervisor + 3-5 workers | Dozens to hundreds of calls. Total limit 1,000 calls |

- The more agents there are, the higher the management cost. Keep the default scale small.
- If the user sets a token budget such as `+500k`, check `budget.remaining()` in the workflow script and adjust the run scale.

#### 5-4. Record the Harness Link in `CLAUDE.md`

When the setup is complete, record in the project's `CLAUDE.md` that the harness exists and what its trigger conditions are. `CLAUDE.md` is read in every new session, so do not repeat detailed execution rules there.

````markdown
## Harness: {domain name}

**Goal:** {one-line core goal of the harness}

**Trigger conditions:** When asked for {domain}-related work, use the `{orchestrator-skill-name}` skill. You can answer simple questions directly.

**Change history:**
| Date | Change | Target | Reason |
| --- | --- | --- | --- |
| {YYYY-MM-DD} | Initial setup with Harness v2 | All | - |
````

Do not put agent and skill lists, the directory structure, or detailed execution rules there. The orchestrator skill, `.claude/agents/`, and `.claude/skills/` manage that information. Keep only the trigger conditions and the change history in `CLAUDE.md`.

#### 5-5. Handle Follow-up Requests

The orchestrator must work not only on the first run but also when the user asks to fix the results again.

1. Put expressions such as `run again`, `rerun`, `update`, `revise`, `supplement`, `redo only the {subtask} of {domain}`, `based on the previous results`, and `improve the results` in `description`.
2. Check the existing work context in Phase 0 of the orchestrator.
   - If `_workspace/` exists and the request is to fix only a part, run only that phase or agent again.
   - If `_workspace/` exists and you received new input, move the existing directory to a directory with a timestamp, then run from the start.
   - If `_workspace/` does not exist, run from the start.
   - If the workflow has a previous `runId`, you can resume with `resumeFromRunId`. `agent()` calls that did not change use cached results.
3. Write the re-call method in the agent definition. If earlier result files exist, read them. If there is user feedback, fix only that part.

### Phase 6: Verification and Testing

Verify the harness you created. For the detailed method, follow `references/skill-testing-guide.md`.

#### 6-1. Verify Files and References

- Check that every agent file is in the correct location.
- Check that each skill's YAML front matter has `name` and `description`.
- Check that the names the agents use to refer to each other match.
- Check that you did not create command files in `.claude/commands/`.
- Check that the outputs contain no v1-style `TeamCreate`, `TeamDelete`, `team_name`, or experimental feature flags.

#### 6-2. Verify by Execution Mode

- **Workflow orchestration**: Check that `meta` is a literal that holds only values, that `Date.now()` and `Math.random()` are not used, that `parallel()` is used only when you must wait for all results, that `.filter(Boolean)` is not missing, and that the `phase()` titles match `meta.phases`.
- **Persistent agent collaboration**: Check the send and receive paths of `SendMessage`, the task dependencies, and the number of agents.
- **Sub-agent delegation**: Check that each agent's input and output connect, that parallel calls are grouped in one message, and that all results are collected.
- **Mixed mode**: Check that each phase states its execution mode, and that data does not break when the phase changes.

#### 6-3. Test Skill Execution

1. For each skill, create 2-3 specific test requests that a real user would likely type.
2. Run a with-skill run and a baseline run in parallel, and compare how much the skill improves the result. If you must repeat this, you can make the A/B comparison itself a workflow.
3. Use both qualitative evaluation, where the user reviews directly, and quantitative evaluation with assertions. If you cannot make objective conditions, follow the user's judgment.
4. If a problem appears, do not add a rule that only blocks that specific example. Fix it with a principle that applies to many situations. Test again, and repeat until more fixes give almost no gain.
5. If several agents repeatedly create the same code, put it in `scripts/`.

#### 6-4. Verify the Trigger Conditions

1. Create 10 requests that must load the skill, with different tones and levels of explicitness.
2. Also create 10 boundary cases that sound similar but must use a different skill or tool.

Clearly unrelated requests do not test the boundary. For example, when you test an image generation skill, `extract the charts in this Excel file as PNG` is a better boundary case than `write a Fibonacci function`. The result is an image, but a spreadsheet tool actually fits better. Also check whether the trigger conditions overlap with existing skills.

#### 6-5. Dry Run

- Check that the phase order of the orchestrator is logical.
- Check that the data handoff path does not break in the middle.
- Check that the input of every agent matches the output of the previous step.
- Check that the fallback procedure can actually run when an error occurs.

#### 6-6. Record Test Scenarios

Create a `## Test scenarios` section in the orchestrator skill, and write one normal flow and one or more error flows.

### Phase 7: Operations, Maintenance, and Improvement

A harness is not an output that you make once and finish.

The `harness:evolve` skill does the work of reviewing run results and applying feedback. When the user asks for a `harness retrospective`, to `evolve the harness`, or to `apply this feedback`, use `harness:evolve`. That skill analyzes the difference between the initial setup and the current state, generalizes the feedback so that it applies to many situations, and applies it to the agents, skills, and orchestrator. It also updates the `CLAUDE.md` change history.

This `harness` skill handles the following procedure to operate and maintain an existing harness directly.

1. **Audit the current state**: Compare `.claude/agents/`, `.claude/skills/`, and the orchestrator setup, make a list of mismatches, and tell the user.
2. **Add and change in small steps**: Change only one item at a time, and run the next verification immediately.
3. **Record the change history**: Write the date, change, target, and reason in `CLAUDE.md`.
4. **Verify the change**: Check the file structure. If the change affects trigger conditions, also run trigger tests. If the change is large, also run execution tests and a dry run, then finally check that `CLAUDE.md` and the actual files match.

In the following situations, propose an improvement with `harness:evolve`.

- The same kind of feedback came up two or more times.
- An agent fails repeatedly for the same cause.
- The user keeps doing the same work by hand without the orchestrator.

## Output Checklist

- [ ] Created files in `project/.claude/agents/` for all reusable user-defined types. Excluded one-off work that uses a built-in type as-is.
- [ ] Created the needed `SKILL.md` files and reference documents in `project/.claude/skills/`.
- [ ] Put the data handoff methods, error handling, and test scenarios in one orchestrator skill.
- [ ] Stated which execution mode to use: workflow orchestration, persistent agents, or sub-agents. For a mixed mode, marked it for each phase.
- [ ] Picked each agent's `model:` by complexity, duration, autonomy, and response speed, and left the reason as a comment. Did not set the same high-performance model for all agents at once.
- [ ] The outputs contain no v1 style such as `TeamCreate`, `TeamDelete`, or experimental feature flags.
- [ ] Put `.filter(Boolean)` in workflow scripts and used only literals in `meta`. Wait for all results with `parallel()` only when it is really needed.
- [ ] Did not create files in `.claude/commands/`.
- [ ] Checked whether the roles overlap with existing ones before creating new agents and skills. Unless one was deliberately domain-specialized, used or extended the existing one for overlaps, and no names or roles conflict.
- [ ] Wrote the agent definitions, skills, orchestrator, and `CLAUDE.md` records in the language the user uses in the conversation. If the user set a language or the existing harness files use a language, followed that language.
- [ ] Wrote specifically in each skill `description` what to do and the trigger conditions, and included follow-up request expressions.
- [ ] The `SKILL.md` body is under 500 lines. If it was 500 lines or more, moved details to `references/`.
- [ ] Ran with 2-3 test prompts that resemble real requests.
- [ ] Verified the trigger conditions with requests that must load the skill and boundary cases that must not.
- [ ] Recorded only the trigger conditions and the change history in `CLAUDE.md`.
- [ ] Phase 0 of the orchestrator separates the first run, a follow-up run, and a partial rerun. For workflows, it also covers the resume option.

## Reference Documents

- **Execution modes in detail**: `references/execution-modes.md`
- **Model selection guide**: `references/model-selection-guide.md`
- **Team structures and agent definitions**: `references/team-patterns.md`
- **Practical team examples**: `references/team-examples.md`
- **Workflow script examples and cautions**: `references/workflow-recipes.md`
- **Orchestrator template**: `references/orchestrator-template.md`
- **Skill writing guide**: `references/skill-writing-guide.md`
- **Skill testing guide**: `references/skill-testing-guide.md`
- **QA agent guide**: `references/qa-agent-guide.md`
