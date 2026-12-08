---
name: aidlc-delivery
description: "Run the existing AI-DLC Delivery Agent (aidlc-delivery-agent) for delivery governance: team formation, initiative approval and handoff, delivery planning and Bolt sequencing. Use for planning, team, sequencing or handoff requests."
argument-hint: "[request]"
---

# AI-DLC Delivery Agent

Exposes the existing `<aidlc-home>/agents/aidlc-delivery-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-delivery-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; choose the stage where
   this agent is `lead_agent` and the output fits (team-formation,
   approval-handoff, delivery-planning; support on scope-definition and
   units-generation).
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
