# aidlc-plugin

A production-ready Devin plugin that turns the existing
[AI-DLC](https://github.com/VijayKumar030/aidlc-workflows) repository into a
routable, discoverable workflow layer — **without modifying, duplicating or
forking any AI-DLC asset**.

AI-DLC remains the single source of truth for agents, stages, protocols,
gates, sensors, role definitions, workflow state, audit, graph and
artifacts. This plugin only provides **discovery, routing, orchestration
and user-facing access**.

## Directory structure

```
.devin-plugin/
  plugin.json              # plugin manifest (name, skills dir, metadata)
AGENTS.md                  # global workflow rules for agents in this plugin
README.md
rules/
  aidlc-routing.md         # centralized routing table: commands, agent
                           # skills → agent files, intent → stage/agent
skills/
  aidlc/SKILL.md           # conductor: stage detection, asset loading,
                           # full-workflow + single-stage execution, gates,
                           # state/audit integration
  aidlc-agents/SKILL.md    # agent discovery: lists every agent in
                           # <aidlc-home>/agents with roles and lead stages
  aidlc-architect/SKILL.md             # one thin skill per AI-DLC agent
  aidlc-architecture-reviewer/SKILL.md # (14 total) — each resolves
  aidlc-aws-platform/SKILL.md          # <aidlc-home>, loads the real
  aidlc-compliance/SKILL.md            # agent file and stage metadata,
  aidlc-composer/SKILL.md              # validates prerequisites and
  aidlc-delivery/SKILL.md              # stops at gates
  aidlc-design/SKILL.md
  aidlc-developer/SKILL.md
  aidlc-devsecops/SKILL.md
  aidlc-operations/SKILL.md
  aidlc-pipeline-deploy/SKILL.md
  aidlc-product/SKILL.md
  aidlc-product-lead/SKILL.md
  aidlc-quality/SKILL.md
```

## Setup

The plugin consumes an AI-DLC checkout. Resolve `<aidlc-home>` with the
first match:

1. `AIDLC_HOME` environment variable
2. `.devin/aidlc.json` in the project: `{"aidlcHome": "C:/path/to/aidlc-workflows"}`
3. `.aidlc/home` file containing the path
4. `../aidlc-workflows` sibling directory of the workspace

```bash
git clone https://github.com/VijayKumar030/aidlc-workflows ../aidlc-workflows
```

The installation is verified by the presence of `agents/`,
`aidlc-core/stages/INDEX.md` and `aidlc-core/protocols/`.

## Usage modes

| Invocation | Behavior |
| --- | --- |
| `/aidlc` or `/aidlc-plugin:aidlc` | Full AI-DLC workflow: initialization → scope → all 33 stages in INDEX order, filtered by scope, each through its gate |
| `/aidlc <stage-slug>` | One stage; agent = that stage's `lead_agent` |
| `aidlc-developer`, "use aidlc-quality-agent", etc. | Explicit agent mode: only that agent + its relevant stage, prerequisites validated, gates enforced |
| Any other SDLC request | Intent routing via `rules/aidlc-routing.md` → single most relevant agent/stage |
| "List available AI-DLC agents" | `aidlc-agents` skill enumerates `agents/*.md` with roles and lead stages |

## How AI-DLC internals are reused without modification

- **Stages / graph**: stage order, `requires_stage`, `condition`, `scopes`,
  `consumes`/`produces` are read from `<aidlc-home>/aidlc-core/stages/`
  (INDEX.md + per-stage files). The conductor walks the graph; agents get
  previous/current/next context from INDEX.
- **Protocols**: `stage-protocol*.md` and `conductor.md` are loaded per
  stage exactly as written.
- **Gates**: approval gates come from `aidlc-core/gates/`; the plugin stops
  at every gate and never self-approves.
- **Sensors**: `sensors:` frontmatter entries map to
  `aidlc-core/gates/sensors/`; advisory vs blocking behavior is preserved.
- **State / pause / resume / recovery**: project state in `aidlc/` per
  `knowledge/aidlc-shared/state-template.md`; checkpoint and recovery
  protocols are followed, not reimplemented.
- **Audit**: gate decisions and stage transitions are logged via
  `knowledge/aidlc-shared/audit-format.md` (or the AI-DLC engine when
  installed).
- **Artifacts**: handoff artifacts (`requirements.md`, `components.md`,
  `functional-design.md`, `security-design.md`,
  `infrastructure-specification.md`, …) are produced at the paths stage
  files define — no parallel artifact system exists.
- **Roles**: `agents/*.md` files are read in full and adopted as personas;
  `support_agents`/`reviewer` are invoked only as stage files direct.
- **Engine**: when `<aidlc-home>/aidlc-core/tools/` is runnable (Bun), its
  commands are preferred; otherwise bookkeeping is done by hand in the
  same formats.

## Credit optimization

Single-agent and intent-routed requests execute exactly one stage — never
the full workflow. Small work prefers narrow scope files
(`aidlc-bugfix`, `aidlc-express`, `aidlc-feature`, `aidlc-refactor`,
`aidlc-security-patch`). The `aidlc-composer` agent can compute the minimum
viable stage sequence when scope is unclear.

## Extensibility (future ADK capabilities)

New capabilities (Checkov, TFSEC, security scanning, compliance review,
cost optimization, platform engineering) are added by:

1. Adding a row in `rules/aidlc-routing.md` (intent → agent/stage), and/or
2. Adding a thin `skills/<name>/SKILL.md` that resolves `<aidlc-home>` and
   delegates to the relevant existing agent/stage.

No AI-DLC logic is touched. If a capability needs new AI-DLC stages or
agents, they belong in `aidlc-workflows` first; the plugin then routes to
them automatically (the "no row matches" fallback reads every
`agents/*.md` description).

## Team-wide usage

Routing and governance are centralized in `rules/aidlc-routing.md` and the
conductor skill, so every team member gets identical behavior. Per-project
configuration lives in `.devin/aidlc.json` (or `AIDLC_HOME`), letting each
repo point at its approved AI-DLC version while sharing one plugin.
