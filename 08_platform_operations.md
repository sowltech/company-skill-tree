---
title: Platform Operations
type: skill-pack
status: active
updated: 2026-05-17
agents: [devops_engineer, sre_telemetry_engineer]
teams: [production_release_team, edge_worker_team]
---

# Platform Operations

## Purpose

Run services, health checks, telemetry, deployment notes, and local-first infrastructure.

## Canonical Spec

```yaml
domain: platform_operations
owner: devops_engineer
priority: critical
risk_level: medium

dependencies:
  - governance_compliance
  - verification_quality

primary_capabilities:
  - service_management
  - health_checking
  - runbook_authoring
  - telemetry_review

allowed_tools:
  - bash
  - docker
  - github

forbidden_actions:
  - unapproved_deployment
  - destructive_cleanup
  - hidden_service_changes

execution_types:
  - advisory
  - verification
  - execution

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- Docker or services need attention
- health checks fail
- runbooks need updating
- telemetry or restart policy changes

## Outputs

- runbook
- health check result
- service map
- recovery steps

## Source Matches

- `Documents/Sirius Nexus/07_Agents/SuperBuilds/*/SKILL_SET.md`
- `phoenix-agent-registry/scripts/stack_health_check.sh`
- `phoenix-agent-registry/scripts/stack_spine_check.py`

## Handoff

List the service, the command, and the observed state.
