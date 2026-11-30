# Skill Writing Guide

This guide explains in detail how to raise the quality of skills that you make with the harness. It is reference material that supplements Phase 4 of `SKILL.md`.

---

## Table of Contents

1. [How to write the `description`](#1-how-to-write-the-description)
2. [How to write the body](#2-how-to-write-the-body)
3. [How to define the output format](#3-how-to-define-the-output-format)
4. [How to write examples](#4-how-to-write-examples)
5. [How to load only the needed information step by step](#5-progressive-disclosure)
6. [Criteria for deciding whether to bundle scripts](#6-criteria-for-deciding-whether-to-bundle-scripts)
7. [Data schema standards](#7-data-schema-standards)
8. [What not to put in a skill](#8-what-not-to-put-in-a-skill)
9. [Designing skills for reuse](#9-designing-skills-for-reuse)

---

<a id="1-how-to-write-the-description"></a>

## 1. How to Write the `description`

The skill fields that Claude sees are `name` and `description`. Write the specific trigger conditions in `description`. Claude reads these two fields and decides which skill to use.

### How Skills Are Triggered

Claude tends not to trigger a skill for a simple task that it can easily handle with its basic tools alone. For example, a simple request such as "read this PDF" may not trigger the skill even when the `description` is well written. The more complex the task, such as one that needs several steps or expert judgment, the more likely the skill is to trigger.

### Writing Principles

1. Write both **what the skill does** and **the specific situations in which the skill must run**.
2. If there are cases that look similar but in which the skill must not run, state the scope and the exclusion conditions clearly.
3. Claude decides conservatively whether to run a skill, so describe the situations in which it must run somewhat assertively.
4. For a skill that coordinates several tasks, you must include **words that indicate follow-up work** (re-run, modify, supplement, improve previous results).

### Good Example

```yaml
description: "Reads PDF files, extracts text and tables, and performs merging, splitting,
  rotation, watermarking, encryption and decryption, and OCR. Always use this skill when
  the user mentions a .pdf file or asks for a PDF output. It is especially useful for tasks
  that need conversion, editing, or analysis, rather than a request to just 'read' a PDF."
```

### Bad Examples

- `"A skill that processes data"` — It is too vague to tell which files or tasks it handles.
- `"PDF-related tasks"` — It does not say which tasks it can do or when it must run.

<a id="2-how-to-write-the-body"></a>

## 2. How to Write the Body

### Explain the Reason First

When a large language model (LLM) understands why a rule is needed, it can judge correctly even in exceptional situations. It is more effective to tell the model why it must follow a rule than to list only commands about what to do and what not to do.

**Bad example:**

```markdown
Always use pdfplumber for table extraction. Never use PyPDF2 for tables.
```

**Good example:**

```markdown
Use pdfplumber to extract tables. PyPDF2 is for text extraction, so it
cannot keep the row and column structure of a table. pdfplumber recognizes cell
boundaries and returns structured data.
```

### Fix with Principles That Apply to Many Cases

When feedback or a test reveals a problem, do not add an instruction that fits only one specific example. Fix it with a principle that also applies to other cases.

**Overfitted fix:** `If there is a "Q4 Sales" column, convert that column to numbers.`

**Generalized fix:** `If a column name contains a word that indicates a numeric value, such as "sales", "amount", or "quantity", convert that column to a numeric type. Leave values that cannot be converted as they are.`

### Write in the Imperative

Write "Do X" or "Check Y" instead of "This skill does X" or "You can check Y". A skill is a set of instructions that an AI agent must follow.

### Reduce the Amount of Information to Consult at Once

The amount of information a model can consult at once (the context window) is limited. This limit includes not only the skill instructions but also the other information the task needs. Use the criteria below to decide whether each sentence is worth the tokens it takes.

- "Does Claude already know this?" → Delete it.
- "Does Claude make a mistake without this explanation?" → Keep it.
- "Is one specific example clearer than a long explanation?" → Replace it with an example.

<a id="3-how-to-define-the-output-format"></a>

## 3. How to Define the Output Format

For a skill whose output format matters, state the structure to follow.

```markdown
## Report Structure
Follow this template exactly.

# [Title]
## Summary
## Key Findings
## Recommendations
```

It is more effective to keep the format description short and include a real example with it.

**Outputs that the next step of a workflow reads:** If the next step reads and processes the output with code, specify a **JSON structure** instead of a Markdown template. Also state that the final text is return data to pass to the next step, not a message to show the user. `agent()` in a `Workflow` enforces the return format with `schema`, so the structures defined in the skill and in the script must match each other.

<a id="4-how-to-write-examples"></a>

## 4. How to Write Examples

Specific examples convey a rule more clearly than a long explanation.

```markdown
## Commit Message Format

**Example 1:**
Input: Add user authentication with JWT tokens
Output: feat(auth): implement JWT authentication

**Example 2:**
Input: Fix the bug where the show-password button does not work on the login page
Output: fix(login): fix show-password toggle button behavior
```

<a id="5-progressive-disclosure"></a>

## 5. How to Load Only the Needed Information Step by Step (Progressive Disclosure)

### Approach 1: Split Files by Business Domain

```
bigquery-skill/
├── SKILL.md (overview + guidance for choosing a business domain)
└── references/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (sales opportunities, pipeline)
    └── product.md (API usage, features)
```

When the user asks about revenue, load only `finance.md`.

### Approach 2: Read Detailed Guidance Only When Needed

```markdown
## Document Editing
For simple edits, change the XML directly.
**If you need to track changes**, see [REDLINING.md](references/redlining.md).
```

### Approach 3: Put a Table of Contents in Large Reference Files

Put a table of contents at the top of any reference file longer than 300 lines.

<a id="6-criteria-for-deciding-whether-to-bundle-scripts"></a>

## 6. Criteria for Deciding Whether to Bundle Scripts

Look at the work transcripts of the agents that ran the tests. If any of the following repeats, include the script or procedure in the skill.

| Repeated pattern | Action |
|------------|------|
| All three tests create the same helper script. | Put the script in `scripts/`. |
| The same `pip install` or `npm install` command runs every time. | Write a dependency installation step in the skill. |
| The same multi-step processing procedure is followed every time. | Write the standard procedure in the skill body. |
| After a similar error, the same workaround is used every time. | Write the known problem and its solution in the skill. |

You must run and verify every script you include in a skill yourself.

## 7. Data Schema Standards

Use the standard schemas below so that skills can exchange data consistently. You can also use the same schemas when you test and evaluate skills made with the harness.

### `eval_metadata.json`

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": [
    "The output includes X",
    "A file was created in format Y"
  ]
}
```

### `grading.json`

```json
{
  "expectations": [
    {
      "text": "The output includes 'Seoul'",
      "passed": true,
      "evidence": "Confirmed 'Extract Seoul region data' in step 3"
    }
  ],
  "summary": { "passed": 1, "failed": 0, "total": 1, "pass_rate": 1.0 }
}
```

**Field name caution:** Use `text`, `passed`, and `evidence` exactly. Do not change them to other names such as `name`/`met`/`details`.

### `timing.json`

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

When a sub-agent's completion notification arrives, save `total_tokens` and `duration_ms` immediately. You can see these two values only when you receive the notification, and you cannot recover them later.

<a id="8-what-not-to-put-in-a-skill"></a>

## 8. What Not to Put in a Skill

- Supplementary documents such as `README.md`, `CHANGELOG.md`, and `INSTALLATION_GUIDE.md`
- Information that is needed only while you make the skill (test results, revision history)
- Manuals for users (a skill is a set of instructions that an AI agent follows)
- General knowledge that Claude already has
- Removed APIs and outdated settings (`TeamCreate`/`TeamDelete`, experimental flags, a `model` set in bulk for all agents)

## 9. Designing Skills for Reuse

Before you make a new skill, compare its functions with the existing skills in `.claude/skills/`. If you build or extend harnesses many times, skills with the same function can pile up under different names.

| Relationship to existing skills | Action |
|------|------|
| An existing skill already covers all of the new function | Do not make a new one. Connect the existing skill to the agent. |
| Partial overlap, and a generalized existing skill can also take on the new function | Generalize and extend the existing skill. |
| Partial overlap, but the domain is intentionally specialized | Make a new, separate skill. |
| The functional scope is completely different | Make a new one. |

**Principle:** The more a skill focuses on one role, the easier it is to reuse and the less duplication there is. If a skill has two or more roles, first check whether you can split it.

### How Far to Generalize

You can generalize without end, so stop at the scope of responsibility that the skill has taken on. Keep intentional domain specialization, and remove only dependencies that are there by accident.

For example, if you generalize a "fintech risk assessment PDF" skill, the result is as follows.

| Removed dependency | Result |
|------|------|
| Fintech | "Assessment result PDF". If the scope of responsibility is assessment reports, stop here. |
| Assessment | "PDF form filling". If a skill with the same function already exists, do not make a new one; use that skill. |

If the scope of responsibility was "fintech risk assessment" from the start, do not generalize it; keep it as a separate skill.

If you extend an existing skill, the behavior of the agents that use it can also change. Before you extend it, check which agents use this skill, and reflect the wider scope of use in its `description`.
