---
description: "AI-DLC routing: map an SDLC request to its stage and to exactly one existing AI-DLC agent in the aidlc-workflows repository. Use whenever the aidlc skill or an aidlc-* agent skill selects an agent."
trigger: model_decision
---

# AI-DLC Routing

The `aidlc` conductor skill and every `aidlc-*` agent skill apply this rule.
`<aidlc-home>` is the resolved AI-DLC installation (see `skills/aidlc/SKILL.md`
Step 0). Evaluate in order; the first match wins.

## 1. Command routing

| Request | Route |
| --- | --- |
| `/aidlc` or "run the full AI-DLC workflow" | Full workflow: every stage in `<aidlc-home>/aidlc-core/stages/INDEX.md` order, filtered by scope |
| `/aidlc <stage-slug>` (e.g. `/aidlc code-generation`) | That stage only; agent = the stage's `lead_agent` |
| An agent skill or explicit agent name (e.g. `aidlc-quality`, "use aidlc-quality-agent") | That agent only; stage = a stage where it is `lead_agent` and the request's output fits, else run unstaged |
| "List available AI-DLC agents" | `skills/aidlc-agents/SKILL.md` |

## 2. Agent skills → AI-DLC agent files

| Skill | AI-DLC agent file |
| --- | --- |
| `aidlc-architect` | `agents/aidlc-architect-agent.md` |
| `aidlc-architecture-reviewer` | `agents/aidlc-architecture-reviewer-agent.md` |
| `aidlc-aws-platform` | `agents/aidlc-aws-platform-agent.md` |
| `aidlc-compliance` | `agents/aidlc-compliance-agent.md` |
| `aidlc-composer` | `agents/aidlc-composer-agent.md` |
| `aidlc-delivery` | `agents/aidlc-delivery-agent.md` |
| `aidlc-design` | `agents/aidlc-design-agent.md` |
| `aidlc-developer` | `agents/aidlc-developer-agent.md` |
| `aidlc-devsecops` | `agents/aidlc-devsecops-agent.md` |
| `aidlc-operations` | `agents/aidlc-operations-agent.md` |
| `aidlc-pipeline-deploy` | `agents/aidlc-pipeline-deploy-agent.md` |
| `aidlc-product` | `agents/aidlc-product-agent.md` |
| `aidlc-product-lead` | `agents/aidlc-product-lead-agent.md` |
| `aidlc-quality` | `agents/aidlc-quality-agent.md` |

## 3. Intent routing (no command, no agent name)

| SDLC area | Signals | Agent | Typical stages |
| --- | --- | --- | --- |
| Requirements | idea, intent, scope, requirements, user stories, market research | `aidlc-product-agent` | intent-capture, market-research, scope-definition, requirements-analysis, user-stories |
| Requirements Review | review/challenge requirements, stories or UX | `aidlc-product-lead-agent` | reviewer of ideation/inception product artifacts |
| Design | UX, UI, wireframes, mockups, accessibility | `aidlc-design-agent` | rough-mockups, refined-mockups |
| Architecture | feasibility, components, domain model, contracts, NFRs, ADRs | `aidlc-architect-agent` | feasibility, domain-design, units-generation, contract-design, functional-design, nfr-requirements, nfr-design |
| Architecture Review | review/critique an architecture, design or code plan | `aidlc-architecture-reviewer-agent` | reviewer of stages with `reviewer: aidlc-architecture-reviewer-agent` |
| Cloud Platform | AWS, infrastructure design, environments | `aidlc-aws-platform-agent` | infrastructure-design, environment-provisioning |
| Development | implement, code, refactor, fix, reverse engineering | `aidlc-developer-agent` | reverse-engineering, code-generation |
| Testing | tests, test strategy, build and test, performance | `aidlc-quality-agent` | build-and-test, performance-validation |
| Security | threat model, vulnerabilities, secure design, DevSecOps | `aidlc-devsecops-agent` | support on practices-discovery, nfr-requirements, infrastructure-design, build-and-test, environment-provisioning |
| Deployment | CI/CD, pipeline, release, deploy, rollout | `aidlc-pipeline-deploy-agent` | practices-discovery, ci-pipeline, deployment-pipeline, deployment-execution |
| Operations | monitoring, observability, incidents, SRE, feedback | `aidlc-operations-agent` | observability-setup, incident-response, feedback-optimization |
| Compliance | regulation, privacy, data classification, audit | `aidlc-compliance-agent` | support on feasibility, nfr-requirements, infrastructure-design, environment-provisioning |
| Delivery Governance | team, plan, Bolts, sequencing, handoffs | `aidlc-delivery-agent` | team-formation, delivery-planning, approval-handoff |
| Workflow composition | "which stages do I need", tailor the workflow | `aidlc-composer-agent` | scope-definition (plan composition) |

## 4. Resolution rules

- **Stage beats intent.** Once the stage is known, its `lead_agent` in
  `<aidlc-home>/aidlc-core/stages/INDEX.md` is the agent. `support_agents`
  and `reviewer` join only as that stage file directs.
- **Credit optimization.** Bug fixes, small CRs, reviews and focused
  tasks route to one stage/agent only — never the full workflow. Prefer a
  narrow scope file (`aidlc-bugfix`, `aidlc-express`, …) when applicable.
- **Ambiguous intent.** Pick the agent whose area covers the requested
  output (artifact), not the topic. If two still fit, ask the person once.
- **No row matches.** Read the `description` frontmatter of every
  `<aidlc-home>/agents/*.md` and pick the best fit. This is how a newly
  added AI-DLC agent is routed before it gets a row here.
- **Never** start the full workflow for a single-agent request, and never
  run more than one lead agent per bounded request.
