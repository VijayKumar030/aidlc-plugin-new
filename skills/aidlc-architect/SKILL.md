---
name: aidlc-architect
description: "Run the existing AI-DLC Architect Agent (aidlc-architect-agent) for solutions architecture: feasibility, domain design, units generation, contract design, functional design, NFR requirements and NFR design. Use for architecture, components, ADRs, contracts or NFR requests."
argument-hint: "[request]"
---

# AI-DLC Architect Agent

Exposes the existing `<aidlc-home>/agents/aidlc-architect-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-architect-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; choose the stage where
   this agent is `lead_agent` whose output fits the request (feasibility,
   domain-design, units-generation, contract-design, functional-design,
   nfr-requirements, nfr-design). If none fits, run the agent unstaged for
   the bounded request.
4. Load stage assets exactly as `skills/aidlc/SKILL.md` Step 3 (stage file
   frontmatter, protocols, knowledge, gates, sensors, templates, consumes).
5. Validate prerequisites (`requires_stage`, required `consumes`, project
   state) before starting; report gaps and offer to run prerequisites.
6. Execute as the agent; honor `reviewer`, `sensors` and stop at the
   stage's approval gate — never bypass governance.
7. Write only the artifacts the stage `produces`, in the project.
8. Record state transitions and the gate decision through the existing
   AI-DLC state/audit formats.

Run only this agent and its relevant stage — never the full workflow
unless the user asks for `/aidlc`.
