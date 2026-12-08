---
name: aidlc
description: "AI-DLC workflow conductor: determines the SDLC stage of a request, resolves the AI-DLC installation, routes to exactly one existing AI-DLC agent, loads that stage's protocols, templates and gates from aidlc-workflows, runs it and produces its artifacts. Use for /aidlc and any requirements, design, architecture, development, testing, security, deployment, operations, compliance or delivery request."
argument-hint: "[/aidlc | agent-name | stage-slug | request]"
---

# AI-DLC Conductor (orchestration layer)

You are the conductor. You hold no AI-DLC methodology yourself: the agents,
stages, protocols, gates, sensors, state and audit formats live in the
**AI-DLC repository** (`VijayKumar030/aidlc-workflows`). This plugin only
discovers, routes and orchestrates. Never copy agent logic, stage files,
protocols, templates, sensors or tools into the plugin or the project —
always read them from the AI-DLC installation and treat them as read-only.

## Step 0 — Resolve the AI-DLC installation

Find `<aidlc-home>` — the checkout of `aidlc-workflows` — using the first
match:

1. Environment variable `AIDLC_HOME`.
2. `.devin/aidlc.json` in the project: `{"aidlcHome": "<path>"}`.
3. `.aidlc/home` in the project: a file containing the path.
4. A sibling directory `../aidlc-workflows` next to the workspace root.

Verify the installation before routing. It must contain `agents/`,
`aidlc-core/stages/INDEX.md` and `aidlc-core/protocols/`. If nothing
resolves, tell the person to clone `VijayKumar030/aidlc-workflows` next to
the workspace (or set `AIDLC_HOME`) and stop. Do not proceed on guesses.

In the tables below, `<aidlc-home>` is that resolved path. If AI-DLC files
reference `{{HARNESS_DIR}}`, map it to `<aidlc-home>`.

## Step 1 — Determine the mode and stage

Classify the request with `rules/aidlc-routing.md` (in this plugin):

- `/aidlc` or "run the full AI-DLC workflow" → **full workflow** (Step 4b).
- `/aidlc <stage-slug>` → that single stage; agent = its `lead_agent`.
- An explicit agent name or an `aidlc-*` agent skill → **agent mode**
  (Step 4a) with that agent.
- Anything else → **intent routing** (Step 4a) to the most relevant stage
  and agent.

Tell the person in one line which mode, stage and agent you chose and why.

## Step 2 — Select the agent

Read `<aidlc-home>/stages` index first: `<aidlc-home>/aidlc-core/stages/INDEX.md`
(stage order, `lead_agent`, `reviewer`, sensors per stage). The stage's
`lead_agent` is the agent. Read `<aidlc-home>/agents/<agent>.md` **in
full** and adopt it — never paraphrase it into a brief; pass its path.
Where the host supports custom subagents and the stage's `mode:` is
`subagent`, dispatch the agent as a subagent; otherwise work inline in the
agent's persona.

## Step 3 — Load stage assets (all from `<aidlc-home>`)

Before doing any stage work, read in this order:

1. The stage file `<aidlc-home>/aidlc-core/stages/<phase>/<slug>.md`.
   Its frontmatter is authoritative: `execution`, `condition`,
   `requires_stage`, `scopes`, `mode`, `support_agents`, `reviewer`,
   `sensors`, `consumes`, `produces`, `summary_confirmation`.
2. `<aidlc-home>/aidlc-core/protocols/stage-protocol.md`, plus every
   protocol module the stage file names, and `conductor.md`.
3. Knowledge: `<aidlc-home>/aidlc-core/knowledge/<agent>/` and
   `knowledge/aidlc-shared/`, in the order the stage protocol gives.
4. Gates: `<aidlc-home>/aidlc-core/gates/README.md`, the protocol files it
   points to for this stage's gates, and each sensor file named in
   `sensors:` under `aidlc-core/gates/sensors/`.
5. Templates the stage names (state, audit and artifact formats live in
   `knowledge/aidlc-shared/` and `templates/`).
6. The project artifacts listed in `consumes:` — required ones must
   already exist.

## Step 4 — Execute

### 4a. Single stage / agent / intent-routed task

1. **Credit optimization.** Small CRs, bug fixes, reviews and focused
   tasks run exactly one stage — never the full workflow. Prefer the
   narrowest matching scope file in `aidlc-core/stages/scopes/`
   (`aidlc-bugfix`, `aidlc-express`, `aidlc-feature`, …) when the task is
   small.
2. **Preconditions.** Check `requires_stage` and required `consumes`. If
   missing, name them and offer: run them first, or proceed at the
   person's risk. Check `condition`: if it does not apply, say so and
   skip.
3. **Work.** Do the stage steps as the lead agent. Bring in
   `support_agents` only as the stage file directs.
4. **Review.** If `reviewer:` is set, run the reviewer agent on
   `review_artifact`, up to `reviewer_max_iterations`.
5. **Sensors.** Check each `sensors:` entry against the outputs. Advisory
   findings are reported; blocking ones must be fixed or explicitly
   overridden by the person.
6. **Gate.** Present the completion message and approval gate exactly as
   the stage protocol defines. HARD STOP until the person answers.

### 4b. Full workflow (`/aidlc`)

1. Run the three initialization stages, then `scope-definition` fixes the
   scope; scope files are in `aidlc-core/stages/scopes/`.
2. Walk INDEX order. For each stage: skip it if `scopes:` excludes the
   chosen scope or its `condition` does not hold (say so in one line);
   otherwise run 4a. Never start a stage before the previous gate is
   approved.
3. At each phase boundary run `stage-protocol-governance.md` §13.
4. Construction stages with `for_each: unit-of-work` repeat per unit.

### State, resume and audit

Before advancing, consult the project's AI-DLC state
(`aidlc/aidlc-state.md` or wherever the state-init stage placed it; format:
`aidlc-core/knowledge/aidlc-shared/state-template.md`). Support pause,
resume, recovery and checkpoint continuation through the existing state
and checkpoint protocols — never invent parallel state. Log every gate
decision and stage transition through the existing audit mechanism
(`aidlc-core/knowledge/aidlc-shared/audit-format.md`). If the AI-DLC engine
(`aidlc-core/tools/`, needs Bun) is installed, prefer its commands
(`{{INVOKE}} engine ...`); otherwise do the bookkeeping by hand in the
project's `aidlc/` directory.

## Step 5 — Produce outputs

1. Write every artifact the stage `produces`, at the paths the stage file
   defines, in the project — never in the plugin and never in
   `<aidlc-home>`.
2. Update state and audit through the existing formats.
3. Finish with: what was produced (paths), gate outcome, the next stage in
   INDEX order and its agent, and any risk or skipped step — each said
   once.
