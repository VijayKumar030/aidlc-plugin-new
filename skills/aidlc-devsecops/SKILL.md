---
name: aidlc-devsecops
description: "Run the existing AI-DLC DevSecOps Agent (aidlc-devsecops-agent) for security engineering: threat modelling (STRIDE), security requirements, secure design review and security pipeline integration. Use for security, threat model or DevSecOps requests."
argument-hint: "[request]"
---

# AI-DLC DevSecOps Agent

Exposes the existing `<aidlc-home>/agents/aidlc-devsecops-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-devsecops-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md`; this agent supports
   practices-discovery, nfr-requirements, infrastructure-design,
   build-and-test and environment-provisioning. Join as `support_agents`
   directs, or run unstaged for a bounded security task.
4. Load the relevant stage assets per `skills/aidlc/SKILL.md` Step 3,
   including security knowledge under
   `<aidlc-home>/aidlc-core/knowledge/aidlc-devsecops-agent/`.
5. Validate prerequisites before starting.
6. Execute as the agent; honor sensors and stop at the stage's approval
   gate — never bypass governance.
7. Write only the artifacts the stage `produces`, in the project.
8. Record state/audit through the existing AI-DLC formats.

Run only this agent — never the full workflow unless asked for `/aidlc`.
