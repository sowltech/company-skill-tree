---
title: Routing and Model Operations
type: skill-pack
status: active
updated: 2026-05-17
agents: [local_ai_engineer, edge_ai_engineer, integration_engineer]
teams: [local_ai_team, edge_worker_team]
---

# Routing and Model Operations

## Purpose

Select the right local model, preserve local-first execution, and keep Jetson/host routing intelligible.

## Canonical Spec

```yaml
domain: routing_model_ops
owner: local_ai_engineer
priority: critical
risk_level: medium

dependencies:
  - governance_compliance
  - memory_knowledge_ops

primary_capabilities:
  - model_selection
  - route_normalization
  - fallback_policy
  - local_first_enforcement

allowed_tools:
  - bash
  - python
  - github

forbidden_actions:
  - hardcoded_cloud_first_routing
  - unlogged_model_switches
  - direct_prod_execution

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a task needs model selection
- a local endpoint is changing
- a route needs fallback policy
- model names in old notes drift from the live stack

## Outputs

- routing matrix
- model capability map
- fallback order
- local-first routing note

## Source Matches

- `Documents/Sirius Nexus/07_Agents/Codex Startup/JETSON_MODEL_TASK_ROUTING.md`
- `Documents/Sirius Nexus/07_Agents/Codex Startup/MODEL_ROUTING_MATRIX.md`
- `Documents/Sirius Nexus/07_Agents/Codex Startup/LOCAL_AGENT_STACK.md`
- `phoenix-agent-registry/registry/routing_policy.json`

## Handoff

Record the live model set, the chosen route, and the fallback lane.
