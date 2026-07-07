---
title: Training and Enablement
type: skill-pack
status: active
updated: 2026-05-17
agents: [devops_master_teacher, knowledge_steward, support_operator]
teams: [operator_training_team]
---

# Training and Enablement

## Purpose

Turn the system into something a new operator can use without tribal memory.

## Canonical Spec

```yaml
domain: training_enablement
owner: devops_master_teacher
priority: medium
risk_level: low

dependencies:
  - memory_knowledge_ops
  - workflow_orchestration

primary_capabilities:
  - onboarding
  - runbook_authoring
  - playbook_compaction
  - operator_coaching

allowed_tools:
  - markdown
  - github
  - bash

forbidden_actions:
  - confusing_handoffs
  - tribal_only_instructions
  - hidden_operator_steps

execution_types:
  - advisory
  - planning
  - verification

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- onboarding new users
- teaching a process
- compressing a long workflow into a repeatable playbook
- preserving operational memory

## Outputs

- runbook
- onboarding path
- template
- training note

## Source Matches

- `Documents/Sirius Nexus/07_Agents/Memory/*`
- `phoenix-agent-registry/obsidian/01_AGENTS/*`
- `phoenix-agent-registry/obsidian/02_HANDOFFS/*`

## Handoff

Teach the next operator the smallest correct path, not the full history.
