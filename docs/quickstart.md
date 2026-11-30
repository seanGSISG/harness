# Quickstart — your first harness in 5 minutes

**What you will have at the end:** a `.claude/agents/` + `.claude/skills/` directory, generated from a one-sentence prompt, with 3–5 domain-specific agents and their skills, plus the result of one sample task run.

**Prerequisites:**
- The latest version of Claude Code (`claude --version`)
- Network access to `github.com`

> Unlike v1, **you do not need environment variables or experimental flags.** If you saw `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`, that is a v1 document.

---

## Step 1 — Add the marketplace (30 seconds)

```
/plugin marketplace add seanGSISG/harness
```

## Step 2 — Install the plugin (30 seconds)

```
/plugin install harness@harness-marketplace
```

**Failure FAQ — the install does not show:** check with `/plugin list`. If it is not there, run again from Step 1. If it is there but disabled, run `/plugin enable harness@harness-marketplace`.

## Step 3 — Generate a harness from one sentence (2 minutes)

```
claude "Set up a harness for a fintech risk assessment team"
```

Other examples (all of them work):
- `claude "build a harness for an e-commerce fraud-detection workflow"`
- `claude "Design an agent team for technical due diligence on open-source repositories"`

**Expected output:** a current-state audit (Phase 0) report → an execution mode/architecture proposal → confirmation that 3–5 agent files + skills + an orchestrator were generated.

## Step 4 — Check the generated files (30 seconds)

```bash
ls -la .claude/agents/ .claude/skills/
```

**Failure FAQ — nothing was generated:** check that the plugin is enabled (Step 2 FAQ). If it is enabled but the skill does not trigger, state the trigger keyword explicitly, for example "set up a harness".

## Step 5 — Run a sample task (90 seconds)

Give the new team a prompt in the style of a real ticket:

```
claude "Ticket FIN-427: A new corporate customer (a mid-sized manufacturer, $80M revenue, South Korea)
has applied for a $5M working capital line. Perform a risk assessment that covers (1) credit history
red flags, (2) sector concentration against the existing portfolio, and (3) regulatory exposure
(Fair Trade Commission, Financial Services Commission), and produce a 1-page memo with a go/no-go recommendation."
```

The orchestrator skill triggers and routes the task to the generated team pattern (for risk work, usually producer-reviewer or expert pool).

**Cost warning:** a multi-agent run can consume tens of thousands to hundreds of thousands of tokens per task. The generated orchestrator is designed to keep its default scale small, and expands only when you ask for a "thorough/exhaustive" run. To set a token target yourself, include a budget instruction such as "+500k" in the prompt — workflow-mode harnesses use it to adjust their scale.

## Next steps

- If the result is not good enough: `"Run a harness retrospective"` → `/harness:evolve` generalizes the feedback and applies it
- If the project has a v1 harness: `"Audit the harness"` → it proposes a migration automatically ([migration-v1-to-v2.md](migration-v1-to-v2.md))
