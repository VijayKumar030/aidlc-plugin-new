---
name: aidlc-product-lead
description: "Run the existing AI-DLC Product Lead Agent (aidlc-product-lead-agent) to review requirements, user stories and UX artifacts for completeness, business alignment and testability. Use for requirements/story/UX review requests."
argument-hint: "[artifact-or-request]"
---

# AI-DLC Product Lead Agent

Exposes the existing `<aidlc-home>/agents/aidlc-product-lead-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-product-lead-agent.md` in full; adopt
   it. This agent reviews — it represents the customer's voice at the
   quality gate and does not produce artifacts.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; this agent is `reviewer`
   on product/design stages (intent-capture, rough-mockups, user-stories,
   refined-mockups, requirements-analysis). Load the stage file of the
   artifact under review and follow `stage-protocol-reviewer.md`.
4. Validate prerequisites and required `consumes` before starting.
5. Review per the reviewer protocol: findings, severity, max iterations;
   report through the existing gate mechanism — never approve on the
   person's behalf.
6. Record the review outcome through the existing AI-DLC audit format.

Run only this agent — never the full workflow unless asked for `/aidlc`.
