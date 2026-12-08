---
name: aidlc-architecture-reviewer
description: "Run the existing AI-DLC Architecture Reviewer Agent (aidlc-architecture-reviewer-agent) to review technical design artifacts: broken cross-references, hidden dependencies, unachievable quality targets. Use for architecture/design review requests."
argument-hint: "[artifact-or-request]"
---

# AI-DLC Architecture Reviewer Agent

Exposes the existing `<aidlc-home>/agents/aidlc-architecture-reviewer-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-architecture-reviewer-agent.md` in full;
   adopt it. This agent reviews — it does not produce design artifacts.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; this agent is `reviewer`
   on architecture stages (domain-design, units-generation, contract-design,
   functional-design, nfr-requirements, nfr-design). Load the stage file of
   the artifact under review and follow `stage-protocol-reviewer.md`.
4. Validate prerequisites and required `consumes` before starting.
5. Review per the reviewer protocol: findings, severity, max iterations;
   report through the existing gate mechanism — never approve on the
   person's behalf.
6. Record the review outcome through the existing AI-DLC audit format.

Run only this agent — never the full workflow unless asked for `/aidlc`.
