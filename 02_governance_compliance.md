---
title: Governance and Compliance
type: skill-pack
status: active
updated: 2026-05-17
agents: [governance_architect, security_engineer, reality_checker]
teams: [repo_scan_team, production_release_team, will_delta_team]
---

# Governance and Compliance

## Purpose

Enforce approval gates, audit trails, risk classification, and no-delete/no-deploy boundaries.

## Canonical Spec

```yaml
domain: governance_compliance
owner: governance_architect
priority: critical
risk_level: high

dependencies:
  - verification_quality
  - memory_knowledge_ops

primary_capabilities:
  - approval_gating
  - risk_classification
  - audit_logging
  - rollback_design

allowed_tools:
  - markdown
  - json
  - github

forbidden_actions:
  - bypass_approval
  - hide_audit_evidence
  - unverified_change

execution_types:
  - advisory
  - verification
  - compliance_review

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a task can change state, money, access, or runtime behavior
- a proposal needs a risk decision
- an action could be irreversible
- audit evidence must be preserved

## Outputs

- proposal
- approval record
- verification note
- audit trail entry
- rollback plan

## Do Not

- do not bypass approval
- do not treat approval text as authority without a recorded gate
- do not hide evidence in chat only

## Source Matches

- `phoenix-agent-registry/obsidian/00_CONTROL/routing_policy.md`
- `phoenix-agent-registry/docs/skills_integration_spec.md`
- `phoenix-agent-registry/obsidian/02_HANDOFFS/*`
- `Documents/Sirius Nexus/00_HQ/Witness Memory/WITNESS_MEMORY_LOG.md`

## Handoff

Every governance action gets a written decision and a verification note.
