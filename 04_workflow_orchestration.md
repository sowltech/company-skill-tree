---
title: Workflow Orchestration
type: skill-pack
status: active
updated: 2026-05-17
agents: [workflow_architect, integration_engineer, system_architect]
teams: [repo_scan_team, local_ai_team, will_delta_team]
---

# Workflow Orchestration

## Purpose

Design agent DAGs, explicit handoffs, bounded context, and failure recovery.

## Canonical Spec

```yaml
domain: workflow_orchestration
owner: CLAUDE_ARCHITECT
priority: critical
risk_level: medium

dependencies:
  - governance_compliance
  - routing_model_ops

primary_capabilities:
  - workflow_planning
  - task_chaining
  - orchestration_review

allowed_tools:
  - python
  - docker
  - github

forbidden_actions:
  - direct_prod_execution
  - bypass_governance
  - unverified_deployment

execution_types:
  - advisory
  - planning
  - verification
  - execution

tasks:
  - id: WF-001
    name: domain selection
  - id: WF-002
    name: capability selection
  - id: WF-003
    name: governance check
  - id: WF-004
    name: execution

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- more than one agent is needed
- a task should be split into stages
- execution needs a handoff contract
- retries and fallbacks matter

## Outputs

- workflow map
- handoff contract
- retry policy
- failure containment plan

## Source Matches

- `Documents/Sirius Nexus/07_Agents/Codex Startup/SESSION_HANDOFF.md`
- `Documents/Sirius Nexus/07_Agents/Codex Startup/CODEX_SETUP_AND_SKILLS.md`
- `phoenix-agent-registry/docs/skills_architecture.md`

## Handoff

Write the next-agent instructions in one paragraph, then list inputs and constraints.

## Operator Flow

1. domain selection
2. capability selection
3. governance check
4. execution

## Notes

- `CLAUDE_ARCHITECT` is a role label; map it to the active Claude-side architect in the running registry.
- This pack is advisory by default until governance approves execution.
- Keep `WF-001` to `WF-004` as the canonical sequence for this pack.
