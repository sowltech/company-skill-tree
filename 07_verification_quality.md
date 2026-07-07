---
title: Verification and Quality
type: skill-pack
status: active
updated: 2026-05-17
agents: [test_engineer, code_reviewer, security_engineer]
teams: [production_release_team, repo_scan_team]
---

# Verification and Quality

## Purpose

Prove work is correct, safe, and reproducible.

## Canonical Spec

```yaml
domain: verification_quality
owner: test_engineer
priority: critical
risk_level: low

dependencies:
  - governance_compliance
  - workflow_orchestration

primary_capabilities:
  - test_planning
  - diff_review
  - safety_validation
  - claim_verification

allowed_tools:
  - python
  - pytest
  - github

forbidden_actions:
  - unverifiable_claims
  - skipped_tests
  - unreviewed_release

execution_types:
  - advisory
  - verification
  - review

handoff_required: true
verification_required: true
approval_required: true
```

## Use When

- code changed
- a claim needs evidence
- a route or workflow must be tested
- security boundaries need review

## Outputs

- test plan
- verification result
- review note
- safety finding

## Source Matches

- `phoenix-agent-registry/scripts/verify_skill_integration.py`
- `phoenix-agent-registry/scripts/verify_audit_chain.py`
- `phoenix-revival-os/tests/*`

## Handoff

Never leave a verification step implied. Write the command and the result.
