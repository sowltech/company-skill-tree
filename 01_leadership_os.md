---
title: Leadership OS
type: skill-pack
status: active
updated: 2026-05-17
agents: [system_architect, product_manager, workflow_architect]
teams: [repo_scan_team, will_delta_team, operator_training_team]
---

# Leadership OS

## Purpose

Run the company operating cadence: accountability, scorecards, issues, rocks, and decision hygiene.

## Canonical Spec

```yaml
domain: leadership_os
owner: system_architect
priority: high
risk_level: medium

dependencies:
  - governance_compliance
  - workflow_orchestration

primary_capabilities:
  - accountability_charting
  - scorecard_management
  - issue_resolution
  - rock_tracking

allowed_tools:
  - markdown
  - spreadsheet
  - github

forbidden_actions:
  - committee_ownership
  - metric_overload
  - untracked_decisions

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- the company needs a single operating rhythm
- ownership is unclear
- leadership meetings are drifting
- quarterly priorities need a binary outcome

## Inputs

- org structure
- current scorecard
- issue list
- quarterly priorities
- active decision log

## Outputs

- accountability chart
- weekly scorecard
- issues list
- 90-day rocks
- meeting pulse

## Do Not

- do not create committee ownership
- do not overfit metrics
- do not merge leadership cadence with execution logs

## Source Matches

- `Documents/Sirius Nexus/KING OS/00_Dashboard/KING OS Dashboard.md`
- `Documents/Sirius Nexus/KING OS/04_Weekly Review/*`
- `Documents/Sirius Nexus/07_Agents/Codex Startup/CURRENT_STACK_MAP.md`
- `phoenix-agent-registry/docs/CROWN_OS_SYSTEM_MAP.md`

## Handoff

After a leadership decision, write a short decision note and a next-actions note.
