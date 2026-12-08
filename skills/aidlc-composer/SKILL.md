---
name: aidlc-composer
description: "Run the existing AI-DLC Composer Agent (aidlc-composer-agent) to estimate implementation entropy and compose the minimum viable AI-DLC workflow for a request. Use for 'which stages do I need' or workflow tailoring questions."
argument-hint: "[request]"
---

# AI-DLC Composer Agent

Exposes the existing `<aidlc-home>/agents/aidlc-composer-agent.md`.
This skill adds no methodology of its own — it routes and enforces gates.

1. Resolve `<aidlc-home>` per `skills/aidlc/SKILL.md` Step 0 and verify it.
2. Read `<aidlc-home>/agents/aidlc-composer-agent.md` in full; adopt it.
3. Read `<aidlc-home>/aidlc-core/stages/INDEX.md` and the scope files in
   `aidlc-core/stages/scopes/` to ground the composition in the real
   stage graph.
4. Compose the minimum sufficient stage sequence for the request; present
   it for approval before any stage runs.
5. Execute only the approved sequence, one stage at a time, per
   `skills/aidlc/SKILL.md` Step 4a — honoring gates, sensors and state.

This agent exists to reduce cost: prefer the smallest workflow that can
safely deliver the change. Never run the full workflow unless asked.
