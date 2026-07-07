---
title: Company Skill Tree Implementation Guide
type: operating-guide
status: active
updated: 2026-06-01
tags: [company-os, skill-tree, implementation, setup, operators]
---

# Company Skill Tree Implementation Guide

## Purpose

This guide explains how to implement and stand up the Sirius Nexus company skill stack in a way that stays local-first, auditable, and cohesive for both Codex and Claude.

## Step-by-step setup

1. **Start from the canonical export.**
   - Read `STACK_SKILL_TREE_MASTER.md`.
   - Treat it as the source of truth for the stack layout.

2. **Keep the brain current.**
   - Update doctrine pages before adding new runtime pieces.
   - Use the vault for the canonical explanation, not a throwaway chat summary.

3. **Use the smallest relevant capability.**
   - Recall the topic first.
   - Summon only the needed prompt, doctrine, skill, or witness row.
   - Prefer canonical pages over duplicate explanations.

4. **Implement by layer.**
   - Governance and safety first.
   - Memory and recall second.
   - Routing and orchestration third.
   - Product surfaces fourth.
   - Local inference and deployment last.

5. **Build the safety gate first.**
   - LoopGuard or equivalent governed execution gate must exist before anything can execute externally.
   - Human approval queue must be explicit for destructive or external actions.
   - Refusal must be a valid success state.

6. **Add memory and retrieval next.**
   - Create or update the vault pages.
   - Keep recall and summon read-only.
   - Keep context small and canonical.

7. **Wire the routing layer.**
   - Add the router / orchestrator that decides where work goes.
   - Make runtime routing depend on service health.
   - Keep unsafe direct execution paths out of the happy path.

8. **Expose a product surface.**
   - Dashboard, receptionist, or other operator-facing UI comes after governance and routing.
   - Keep operator views read-only unless a write action is explicitly approved.

9. **Package for consumers separately.**
   - Export consumer-safe content to the standalone repo.
   - Do not leak operator-only paths, secrets, or internal backdoors.
   - Keep the public pack simple enough to install, inspect, and deploy.

10. **Validate every change.**
    - Update the wiki index.
    - Run the wiki lint.
    - Run diff checks.
    - Append witness memory.
    - Commit explicit paths only.

11. **Prefer bounded edits.**
    - Update the existing canonical page instead of making a near-duplicate.
    - Use one handoff per bounded task.
    - Avoid re-describing the whole stack in each new file.

12. **Document the setup path.**
    - Maintain this guide as the step-by-step operator path.
    - Link it from the company skill tree README.
    - Keep it aligned with the master export and the witness log.

## Implementation order

1. Governing safety gate
2. Memory / recall / summon
3. Orchestration / routing
4. Product surfaces
5. Deployment / backups / health
6. Consumer packaging

## Output rule

Every implementation pass should leave behind:

- a canonical markdown file
- a validation result
- a witness row
- an explicit commit

## Used in

- `07_Agents/Company_Skill_Tree/README.md`
- `07_Agents/Company_Skill_Tree/STACK_SKILL_TREE_MASTER.md`
