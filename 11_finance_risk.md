---
title: Finance and Risk
type: skill-pack
status: active
updated: 2026-05-17
agents: [finance_analyst, governance_architect, security_engineer]
teams: [money_engine_team, will_delta_team]
---

# Finance and Risk

## Purpose

Track cost, risk, runway, approvals, and operational exposure.

## Canonical Spec

```yaml
domain: finance_risk
owner: finance_analyst
priority: critical
risk_level: high

dependencies:
  - governance_compliance
  - strategy_planning

primary_capabilities:
  - runway_analysis
  - cost_modeling
  - risk_registering
  - approval_thresholding

allowed_tools:
  - markdown
  - spreadsheet
  - github

forbidden_actions:
  - unsupported_financial_claims
  - hidden_risk_changes
  - unapproved_budget_moves

execution_types:
  - advisory
  - verification
  - review

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a decision affects money
- a launch has risk
- the company needs a control point
- the scorecard needs financial realism

## Outputs

- risk register
- cost estimate
- runway view
- approval requirement

## Source Matches

- `phoenix-agent-registry/registry/routing_policy.json`
- `phoenix-agent-registry/docs/skills_integration_spec.md`
- `Documents/Sirius Nexus/KING OS/05_Decisions/*`

## Handoff

If the risk is unclear, escalate before execution.
