---
title: Strategy Planning
type: skill-pack
status: active
updated: 2026-05-17
agents: [product_manager, sales_strategist, finance_analyst]
teams: [money_engine_team, web_app_team]
---

# Strategy Planning

## Purpose

Turn goals into quarterly priorities, scorecards, commercial positioning, and launch sequencing.

## Canonical Spec

```yaml
domain: strategy_planning
owner: product_manager
priority: high
risk_level: medium

dependencies:
  - leadership_os
  - finance_risk

primary_capabilities:
  - quarterly_planning
  - scorecard_design
  - launch_sequencing
  - pricing_positioning

allowed_tools:
  - markdown
  - spreadsheet
  - github

forbidden_actions:
  - unbounded_scope
  - unapproved_pricing_claims
  - hidden_goal_changes

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- defining what matters this quarter
- deciding what to build first
- packaging a product for buyers
- setting pricing bands

## Outputs

- quarterly rocks
- scorecard metrics
- pricing hypotheses
- launch checklist
- buyer summary

## Source Matches

- `Documents/Sirius Nexus/KING OS/06_Outcomes/*`
- `phoenix-agent-registry/docs/skills_architecture.md`
- `phoenix-agent-registry/obsidian/02_HANDOFFS/2026-05-05_complete_build_skill_handoff.md`

## Handoff

Always end with one concrete launch decision and one open risk.
