---
name: aidlc-aws-platform
description: "Run the existing AI-DLC AWS Platform Agent (aidlc-aws-platform-agent) for cloud infrastructure: AWS architecture, environment provisioning, Well-Architected review and cost optimization. Use for AWS, infrastructure design or environment requests."
argument-hint: "[request]"
---

# AI-DLC AWS Platform Agent

Exposes the existing `<aidlc-home>/agents/aidlc-aws-platform-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-aws-platform-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; choose the stage where
   this agent is `lead_agent` or `support_agent` and the output fits
   (infrastructure-design, environment-provisioning; support on
   feasibility, contract-design, nfr-design, deployment-execution,
   feedback-optimization).
4. Load stage assets exactly as `skills/aidlc/SKILL.md` Step 3.
5. Validate prerequisites before starting; report gaps and offer to run
   prerequisites first.
6. Execute as the agent; honor `reviewer`, `sensors` and stop at the
   stage's approval gate.
7. Write only the artifacts the stage `produces`, in the project.
8. Record state transitions and the gate decision via existing AI-DLC
   state/audit formats.

Run only this agent and its relevant stage — never the full workflow
unless the user asks for `/aidlc`.
