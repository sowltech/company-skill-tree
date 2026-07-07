---
title: Product Delivery
type: skill-pack
status: active
updated: 2026-05-17
agents: [product_manager, frontend_engineer, backend_engineer]
teams: [web_app_team]
---

# Product Delivery

## Purpose

Turn a product idea into a coherent build, interface, and launchable MVP.

## Canonical Spec

```yaml
domain: product_delivery
owner: product_manager
priority: high
risk_level: medium

dependencies:
  - strategy_planning
  - verification_quality

primary_capabilities:
  - mvp_scoping
  - api_contracting
  - ui_coordination
  - launch_prep

allowed_tools:
  - markdown
  - python
  - github

forbidden_actions:
  - scope_creep
  - unvalidated_release
  - hidden_requirement_changes

execution_types:
  - advisory
  - planning
  - execution

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a product surface needs building
- UX or API needs scope
- delivery needs acceptance criteria

## Outputs

- MVP scope
- API contract
- UI surface
- launch checklist

## Source Matches

- `Documents/Sirius Nexus/KING OS/07_Agent Actions/*`
- `phoenix-agent-registry/agents/product/*`
- `phoenix-agent-registry/agents/engineering/*`

## Handoff

Keep scope small and ship a usable slice first.
