---
name: aidlc-compliance
description: "Run the existing AI-DLC Compliance Agent (aidlc-compliance-agent) for GRC work: regulatory mapping, data classification, risk assessment and compliance validation. Use for compliance, privacy, audit or regulatory requests."
argument-hint: "[request]"
---

# AI-DLC Compliance Agent

Exposes the existing `<aidlc-home>/agents/aidlc-compliance-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-compliance-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; this agent supports
   feasibility, nfr-requirements, infrastructure-design and
   environment-provisioning. Join as `support_agents` directs, or run
   unstaged for a bounded compliance question.
4. Load the relevant stage assets per `skills/aidlc/SKILL.md` Step 3,
   including compliance knowledge under
   `<aidlc-home>/aidlc-core/knowledge/aidlc-compliance-agent/`.
5. Validate prerequisites before starting.
6. Execute as the agent; honor sensors and stop at the stage's approval
   gate — never bypass governance.
7. Write only the artifacts the stage `produces`, in the project.
8. Record state/audit through the existing AI-DLC formats.

Run only this agent — never the full workflow unless asked for `/aidlc`.
