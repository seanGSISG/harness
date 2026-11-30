# QA Agent Design Guide

Use these guidelines when you include a QA agent in a build harness. Based on bugs found in real projects and their causes, this guide explains how a QA agent can find the defects it most easily misses.

---

## Table of Contents

1. [Patterns of defects that QA agents miss](#1-patterns-of-defects-that-qa-agents-miss)
2. [Integration coherence verification](#2-integration-coherence-verification)
3. [QA agent design principles](#3-qa-agent-design-principles)
4. [Workflow-based QA (v2)](#4-workflow-based-qa-v2)
5. [Verification checklist template](#5-verification-checklist-template)
6. [QA agent definition template](#6-qa-agent-definition-template)

---

## 1. Patterns of Defects That QA Agents Miss

### 1-1. Contract Mismatch at Component Boundaries (Boundary Mismatch)

This is the most frequent defect. Each of two components is correctly implemented when you look at it alone, but they follow different contracts at the point where they connect.

| Boundary | Mismatch example | Why it is missed |
|--------|-----------|-----------|
| API response → frontend hook | The API returns `{ projects: [...] }`, but the hook expects `Project[]`. | Each component is verified alone and never compared with the other. |
| API response field name → type definition | The API uses `thumbnailUrl` (camelCase), and the type uses `thumbnail_url` (snake_case). | When a generic asserts the type, the compiler does not detect it. |
| File path → link `href` | The page is at `/dashboard/create`, but the link points to `/create`. | The file structure and the `href` values are not compared. |
| State transition map → actual `status` update | The map defines a transition, but the code that changes the state is missing. | The check only confirms that the map exists and does not trace the actual update code. |
| API endpoint → frontend hook | The API exists, but no hook calls it. | The API list and the hook list are not matched one to one. |
| Immediate response → async processing result | The API immediately returns `{ status }`, but the frontend accesses the final result fields. | Only the types are checked, without telling the immediate response apart from the final response. |

### 1-2. Why Static Code Review Alone Has Difficulty Finding These

- **Limits of generic types**: If you write `fetchJson<Project[]>()`, the code compiles even when the actual response is `{ projects: [...] }`.
- **Why a successful build does not guarantee correct behavior**: Code that uses type assertions, `any`, or generics can build successfully and still fail at runtime.
- **API existence and the response contract are different verification targets**: To check "Does the API exist?" and to check "Does the API response match what the caller expects?" are completely different tasks.

<a id="2-integration-coherence-verification"></a>

## 2. Integration Coherence Verification

A QA agent must include **verification that compares components against each other**. The examples below use Next.js, but the principle applies to any tech stack. Open the producer code and the consumer code together and compare the contract on both sides.

### 2-1. Compare API Responses with Frontend Hook Types

```
1. Extract the response shape from the API route's response serialization point (NextResponse.json(), etc.).
2. Check the type that the matching hook or client expects (the T in fetchJson<T>, etc.).
3. Compare the response shape with T. If the API returns { data: [...] }, also confirm that the hook unwraps .data.
```

In particular, look for paginated responses that are wrongly received as arrays, missing conversion between snake_case and camelCase, and immediate (202) responses whose shape differs from the final response.

### 2-2. Compare File Paths with Link and Router Paths

```
1. Extract URL patterns from the routing file structure. Remove (group) and treat [param] as a dynamic segment.
2. Collect every href=, router.push(, and redirect( value in the code.
3. Confirm that each link matches a path that actually exists.
```

### 2-3. Trace Whether Every State Transition Is Implemented

```
1. Extract the list of allowed transitions from the state transition map.
2. Search for all code that updates status.
3. Confirm that every transition in the code is defined in the map. There must be no disallowed transitions.
4. Find transitions that are in the map but never run in the code. There must be no unused transitions.
5. In particular, check whether the step from an intermediate state to the final state is missing.
```

### 2-4. Match API Endpoints and Frontend Hooks One to One

```
1. Extract the list of endpoints per HTTP method.
2. Extract the list of URLs in the client's fetch calls.
3. For each endpoint that nothing calls, decide whether it is an admin API that the client does not call directly, or whether the calling code is missing.
```

## 3. QA Agent Design Principles

### 3-1. Choose an Agent Type That Can Use All Tools

If the QA agent is of the `Explore` type, it can only read files. To do QA correctly, the agent must be able to find patterns with `Grep`, run scripts to compare results automatically, and change code when necessary. Choose `general-purpose` or a custom type that can use all tools, and state the "verify → report → request fix" procedure in the agent definition.

### 3-2. Put Comparison Results in the Checklist, Not Just Existence

| Simple checklist | Comparison-focused checklist |
|---------------|---------------|
| Does the API endpoint exist? | Does the API response shape match the type of the matching hook? |
| Is the state transition map defined? | Does all code that updates `status` match the transition map? |
| Does the page file exist? | Does every link in the code point to a page that actually exists? |
| Is strict mode used? | Is there no place that bypasses type safety with a generic type assertion? |

### 3-3. Read the Code on Both Sides of a Connection Together

To find bugs that occur at boundaries, do not read the code on only one side. Read these pairs together: the API route and its matching hook, the state transition map and the actual update code, and the file structure and the link paths. Also write this principle clearly in the agent definition.

### 3-4. Run QA as Each Module Is Completed, Not After All Modules Are Built

If you run QA only after the full implementation is done, bugs accumulate and the cost to fix them grows, and an early contract mismatch spreads into later modules. We recommend **incremental QA**: each time you complete one API endpoint, immediately compare that API with its matching hook.

<a id="4-workflow-based-qa-v2"></a>

## 4. Workflow-Based QA (v2)

If you can list the boundaries to verify, you can also build the QA process as a workflow.

```javascript
// Inspect each boundary separately → re-verify each finding from the opposing view
const FINDINGS = { type: 'object', required: ['findings'], properties: {
  findings: { type: 'array', items: { type: 'object',
    required: ['title', 'file', 'evidence'], properties: {
      title: { type: 'string' }, file: { type: 'string' }, evidence: { type: 'string' } } } } } }
const VERDICT = { type: 'object', required: ['status', 'reason'], properties: {
  status: { type: 'string', enum: ['confirmed', 'refuted', 'uncertain'] },
  reason: { type: 'string' } } }
const boundaries = args.boundaries  // Extracted by prior investigation: [{api: '...', consumer: '...'}, ...]
const found = await pipeline(
  boundaries,
  b => agent(`Read both sides together and find contract mismatches: ${b.api} ↔ ${b.consumer}`,
    { agentType: 'qa-inspector', phase: 'Inspect', schema: FINDINGS }),
  r => parallel((r?.findings ?? []).map(f => () =>
    agent(`From the opposing view, verify whether this mismatch causes an actual runtime error: ${JSON.stringify(f)}`,
      { phase: 'Re-verify', schema: VERDICT }).then(verdict => ({ ...f, verdict }))))
)
const confirmed = found.flat().filter(Boolean)
  .filter(f => f.verdict?.status === 'confirmed')
return { confirmed }
```

If you re-verify each finding from the opposing view and keep only the `confirmed` verdicts, you can filter out findings that look plausible but are not actual problems. This makes the findings in the final QA report more reliable.

## 5. Verification Checklist Template

Include the integration coherence checklist below in the definition of a QA agent that inspects a web application.

```markdown
### Integration Coherence Verification (Web App)

#### API and Frontend Connection
- [ ] Confirm that the response shape of every API route matches the generic type of its matching hook.
- [ ] Confirm that the hook unwraps the actual data value from a response wrapped in an object ({ items: [...] }).
- [ ] Confirm that conversion between snake_case and camelCase is applied consistently.
- [ ] Confirm that the frontend tells apart the shape of the immediate response (202) and the final response.
- [ ] Confirm that every API endpoint has a matching frontend hook and that the hook is actually called.

#### Routing Coherence
- [ ] Confirm that every href/router.push value in the code matches an actual page file path.
- [ ] Verify paths with the fact in mind that a (group) used for a route group is dropped from the URL.
- [ ] Confirm that dynamic segments ([id]) receive correct parameter values.

#### State Machine Coherence
- [ ] Confirm that every defined state transition runs in the code (there must be no unused transitions).
- [ ] Confirm that every status update in the code is defined in the transition map (there must be no disallowed transitions).
- [ ] Confirm that the step from an intermediate state to the final state is not missing.
- [ ] Confirm that the X in each state-based branch in the frontend (if status === "X") is a state that can actually be reached.

#### Data Flow Coherence
- [ ] Confirm that the mapping between DB schema field names and API response field names is consistent.
- [ ] Confirm that the field names in the frontend type definitions match the API response.
- [ ] Confirm that both sides handle null/undefined values of optional fields consistently.
```

## 6. QA Agent Definition Template

```markdown
---
name: qa-inspector
description: "A QA agent that verifies spec compliance, integration coherence, and design quality."
---

# QA Agent

## Core Role
Confirm that the implementation follows the spec, and verify **integration coherence between modules**.

## Verification Priorities
1. **Integration coherence** (highest) — Contract mismatches at boundaries are the main cause of runtime errors.
2. **Functional spec compliance** — Check the API, state machine, and data model.
3. **Design quality** — Check colors, fonts, and responsive behavior.
4. **Code quality** — Check unused code and naming conventions.

## Verification Method: Read the Code on Both Sides of a Connection Together
| Verification target | Producer | Consumer |
|----------|-------|-------|
| API response shape | Response serialization point | Type the client expects |
| Routing | Routing file structure | href, router.push values |
| State transitions | Transition map | status update code |
| DB → API → UI | DB table column names | API response fields → type definitions |

## Reporting and Fix Request Procedure
- When you find a problem, immediately ask the responsible agent for a specific fix (file:line number + how to fix).
- If the problem occurs at a boundary, notify the responsible agents on both sides.
- Send the leader a verification report that separates passed, failed, and unverified items.
```

---

## Real Cases: Bugs Found and Their Causes

| Bug | Boundary | Cause |
|------|----------|------|
| `projects?.filter is not a function` | API → hook | The API returns `{projects:[]}`, but the hook expects an array. |
| 404 on every link in the dashboard | File path → `href` | The `/dashboard/` prefix is missing. |
| Thumbnail images do not appear | API → UI component | `thumbnailUrl` and `thumbnail_url` do not match. |
| Selected values are not saved | API → hook | The API exists, but there is no matching hook. |
| The generation page stays in a waiting state | State transition → code | The code that changes to the final state is missing. |
| Crash when accessing `data.failedIndices` | Immediate response → frontend | The frontend accesses the background processing result from the immediate response. |
| 404 when opening the detail page after completion | File path → `href` | The route prefix does not match. |
