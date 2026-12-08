# AI-DLC Plugin

Orchestration layer for AI-DLC. This plugin provides discovery, routing and
user-facing access only. The AI-DLC repository (`VijayKumar030/aidlc-workflows`)
is the single source of truth for agents, stages, protocols, gates, sensors,
state, audit, graph and artifacts.

## Global workflow rules

1. **Use the conductor.** For any SDLC request or `/aidlc` command, use the
   `aidlc` skill (`skills/aidlc/SKILL.md`). There are no per-agent copies of
   methodology here.
2. **Resolve `<aidlc-home>` first.** Every skill starts by locating the
   AI-DLC installation (`AIDLC_HOME`, `.devin/aidlc.json`, `.aidlc/home`,
   or sibling `../aidlc-workflows`). If it cannot be resolved or verified,
   report the exact expected path and stop — never guess or inline AI-DLC
   content.
3. **One agent per bounded request.** Run only the selected agent and its
   relevant stage. The conductor dispatches; agent skills never call each
   other.
4. **Enforce prerequisites.** Before a stage runs, its `requires_stage` and
   required `consumes` must be complete or their artifacts must already
   exist. If missing, name them and offer to run them first or proceed at
   the person's risk.
5. **Enforce gates.** Every stage ends at its approval gate as defined by
   the AI-DLC protocols. Stop and wait for the person's decision. Never
   approve on their behalf and never skip a gate silently.
6. **Credit control.** Bug fixes, small CRs, reviews and focused tasks run
   one stage/agent only — never the full 33-stage workflow. Prefer narrow
   scope files (`aidlc-bugfix`, `aidlc-express`, …).
7. **No duplication.** Never copy AI-DLC agent logic, stage files,
   protocols, templates, sensors or tools into this plugin or the project.
   Route → existing agent. Read everything from `<aidlc-home>` and treat it
   as read-only.
8. **Artifacts stay in the project.** Write only what a stage `produces`,
   at the paths the stage file defines. Never write into `<aidlc-home>`.
9. **Report missing files.** If a referenced AI-DLC file is missing, give
   the exact path under `<aidlc-home>` that was expected.
