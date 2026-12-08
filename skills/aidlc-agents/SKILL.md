---
name: aidlc-agents
description: "List and discover all available AI-DLC agents from the aidlc-workflows installation: name, role, lead stages and how to invoke each one. Use for 'list available AI-DLC agents', 'which agents exist', or before choosing an agent."
argument-hint: "[agent-name]"
---

# AI-DLC Agent Discovery

This skill only discovers and describes agents that already exist in the
AI-DLC repository. It never defines, copies or modifies agent logic.

## Step 1 — Resolve `<aidlc-home>`

Use the resolution order in `skills/aidlc/SKILL.md` Step 0 (`AIDLC_HOME`,
`.devin/aidlc.json`, `.aidlc/home`, sibling `../aidlc-workflows`). Verify
`<aidlc-home>/agents/` and `<aidlc-home>/aidlc-core/stages/INDEX.md` exist;
if not, report the exact missing path and stop.

## Step 2 — Enumerate agents

1. List every `<aidlc-home>/agents/*.md` file — each file is one agent.
2. Read each file's frontmatter (`name`, `description`) for its role.
3. Cross-reference `<aidlc-home>/aidlc-core/stages/INDEX.md`: for each
   agent, list the stages where it is `lead_agent`, plus stages where it
   appears as `support_agents` or `reviewer`.

## Step 3 — Report

Present a table:

| Agent | Role (from agent file) | Lead stages | Invoke via |
| --- | --- | --- | --- |
| `aidlc-architect-agent` | … | domain-design, units-generation, … | `aidlc-architect` skill or "/aidlc <stage>" |

The "Invoke via" column maps each agent to its plugin skill name (see
`rules/aidlc-routing.md` §2): strip the `aidlc-` prefix and `-agent`
suffix — e.g. `aidlc-aws-platform-agent` → `aidlc-aws-platform`.

If the user named a specific agent, additionally read its agent file and
summarize responsibilities, protocols it follows, and the stages it leads,
then offer to run it.

## Step 4 — Offer next action

End by asking which agent to run, or offer `/aidlc` for the full workflow.
Do not run any agent in this skill — discovery only.
