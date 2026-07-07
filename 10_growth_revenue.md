---
title: Growth and Revenue
type: skill-pack
status: active
updated: 2026-05-17
agents: [sales_strategist, marketing_strategist, product_manager]
teams: [money_engine_team]
---

# Growth and Revenue

## Purpose

Package the offer, position the story, and plan the path to revenue.

## Canonical Spec

```yaml
domain: growth_revenue
owner: sales_strategist
priority: medium
risk_level: medium

dependencies:
  - strategy_planning
  - finance_risk

primary_capabilities:
  - offer_positioning
  - pricing_bands
  - launch_messaging
  - pipeline_motion

allowed_tools:
  - markdown
  - spreadsheet
  - github

forbidden_actions:
  - misleading_claims
  - hidden_pricing_changes
  - unapproved_outreach

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a product needs buyer framing
- pricing needs a band
- launch collateral is missing
- pipeline motion needs structure

## Outputs

- pitch summary
- pricing band
- launch checklist
- outreach language

## Source Matches

- `docs/CLIENT_PITCH.md`
- `docs/DEMO_SCRIPT.md`
- `phoenix-agent-registry/agents/growth/*`

## Handoff

Write the buyer message in plain English before polishing.
