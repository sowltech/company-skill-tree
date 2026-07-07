---
title: Memory and Knowledge Ops
type: skill-pack
status: active
updated: 2026-05-17
agents: [knowledge_steward, database_engineer, system_architect]
teams: [operator_training_team, repo_scan_team]
---

# Memory and Knowledge Ops

## Purpose

Manage Obsidian memory, witness logs, exports, imports, and source-of-truth drift.

## Canonical Spec

```yaml
domain: memory_knowledge_ops
owner: knowledge_steward
priority: high
risk_level: medium

dependencies:
  - governance_compliance
  - verification_quality

primary_capabilities:
  - memory_ingest
  - obsidian_round_trip
  - witness_logging
  - provenance_tracking

allowed_tools:
  - markdown
  - sqlite
  - github

forbidden_actions:
  - silent_memory_overwrite
  - provenance_loss
  - hidden_state_changes

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- a note needs to become durable
- the vault must be searchable
- memory must round-trip between markdown and structured data
- witness evidence must be preserved

## Outputs

- witness note
- memory export
- import round-trip
- source-of-truth index

## Source Matches

- `Documents/Sirius Nexus/00_HQ/Witness Memory/WITNESS_MEMORY_LOG.md`
- `Documents/Sirius Nexus/04_Operations/CloudVaultMirrors/Phoenix_Agent_Registry_Obsidian/02_HANDOFFS/*`
- `phoenix-revival-os/governance/audit_events.jsonl`

## Handoff

Capture the current truth in markdown, then mirror it to the ledger.
