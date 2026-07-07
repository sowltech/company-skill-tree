---
title: Sirius Nexus Complete Stack Skill Tree
type: operating-tree
status: active
updated: 2026-06-01
audience: [operator, agent, consumer]
export_mode: standalone-repo
source_of_truth: 07_Agents/Company_Skill_Tree/STACK_SKILL_TREE_MASTER.md
tags: [agentic-markdown, skill-tree, stack, productization, obsidian]
---

# Sirius Nexus Complete Stack Skill Tree

This file is the canonical one-file map of the Sirius Nexus operating stack.
It is written as an agentic markdown skill tree: each node describes a real capability, its purpose, its guardrails, and whether it is sellable to consumers.

## Operating Principles

- local-first
- audit-first
- operator-controlled
- context-hygiene-first
- human approval for destructive or external actions
- no secret material in the public export
- private operator capabilities stay separated from consumer-safe packaging

## Skill Tree

### 1. Governance and safety

- **LoopGuard Engine**
  - role: governed execution safety gateway
  - skills: policy evaluation, risk scoring, approval gating, refusal, audit chaining
  - inputs: command intent, allowlisted roots, policy profile, approval token
  - outputs: `approved | blocked | needs_approval`, audit event, execution token
  - guardrails: fail closed; do not execute without approval; no public exposure

- **Tiamat Runtime**
  - role: execution controller and refusal finalizer
  - skills: task routing, approval queue handling, refused-state finalization, execution receipts
  - inputs: task intent, LoopGuard decision, approval record
  - outputs: execution receipt, refusal record, terminal task state
  - guardrails: no bypass path; no raw execution without LoopGuard

- **Human Approval Queue**
  - role: explicit human sign-off for elevated actions
  - skills: queueing, review, approve, reject, traceability
  - inputs: risk signals, proposed actions, external action requests
  - outputs: approval token or rejection
  - guardrails: queued actions do not auto-execute

- **Audit Ledger**
  - role: append-only decision trail
  - skills: hash chaining, verification, tamper detection, history replay
  - inputs: decisions, approvals, execution receipts, refusal records
  - outputs: verifiable audit stream
  - guardrails: no silent mutation; no deletion

### 2. Memory, recall, and knowledge

- **Obsidian Brain / Vault**
  - role: local source of truth for doctrine, handoffs, prompts, and witness rows
  - skills: markdown knowledge capture, backlinking, wiki indexing
  - inputs: doctrine pages, handoffs, witness memory
  - outputs: searchable knowledge base
  - guardrails: no secrets, no uncontrolled external sync

- **Recall Layer**
  - role: ranked retrieval over the vault
  - skills: multi-word search, phrase boosts, title/body scoring, witness hits, `--explain`
  - inputs: query text
  - outputs: ranked pages, witness rows, fallback hints
  - guardrails: read-only, bounded output, no semantic injection yet

- **Summon Layer**
  - role: reusable artifact extraction
  - skills: prompt extraction, doctrine extraction, template extraction, witness retrieval
  - inputs: artifact type + query
  - outputs: copy-ready markdown
  - guardrails: read-only, contract stable

- **Context Hygiene and Token Economy**
  - role: context minimization doctrine for agents and operators
  - skills: recall-first selection, bounded reads, artifact reuse, token-aware batching
  - inputs: task scope, recall results, existing canonical pages
  - outputs: small relevant context and explicit next actions
  - guardrails: no duplicate explanations, no unnecessary full-page loading

- **Prompt Library**
  - role: reusable prompt inventory
  - skills: prompt storage, canonical prompt sections, task-specific prompts
  - inputs: operator and agent use cases
  - outputs: ready-to-use prompts
  - guardrails: no secret-bearing prompts

- **Skill Library**
  - role: reusable tool and workflow definitions
  - skills: standard operating steps, command recipes, validation patterns
  - inputs: repeatable tasks
  - outputs: reusable operational skill packs
  - guardrails: machine-readable, explicit inputs and outputs

- **Handoff Board**
  - role: inter-agent continuity
  - skills: change summary, next action, validation evidence, commit mapping
  - inputs: finished work and unresolved work
  - outputs: bounded next-step instructions
  - guardrails: no vague handoffs

- **Witness Memory**
  - role: append-only action ledger
  - skills: row logging, outcome tracking, validator traceability
  - inputs: meaningful changes
  - outputs: dated witness rows
  - guardrails: append only

### 3. Routing and orchestration

- **Sovereign Router**
  - role: request classification and routing
  - skills: task routing, service selection, model selection, stack health awareness
  - inputs: user intent, service registry, stack health
  - outputs: routed execution target
  - guardrails: no unsafe direct execution

- **OMNI Agent Swarm**
  - role: multi-agent coordination
  - skills: delegation, parallel work, result merging, coordination
  - inputs: tasks, roles, constraints
  - outputs: merged agent results
  - guardrails: bounded ownership, no duplicate destructive work

- **Sol Voltron Core / Phoenix Mind Gateway**
  - role: governed AI control plane
  - skills: request mediation, model routing, health checks, operator dashboarding
  - inputs: inference requests, governance state
  - outputs: governed responses and service snapshots
  - guardrails: local-first routing, auth, health gating

- **Flame Convergence Engine**
  - role: convergence and state coordination
  - skills: monitoring, convergence, system state synthesis
  - inputs: runtime telemetry
  - outputs: merged state
  - guardrails: read-only by default

- **Phoenix Agent Registry**
  - role: agent inventory and control surface
  - skills: agent registration, skill mapping, audit linkage
  - inputs: agent metadata
  - outputs: registry state and operator-visible map
  - guardrails: no hidden agents

### 4. Product surfaces

- **Sovereign Dashboard**
  - role: operator status surface
  - skills: stack health grid, service visibility, live routing snapshots
  - inputs: service health endpoints
  - outputs: dashboard UI
  - guardrails: read-only UI by default

- **Phoenix Mind Dashboard**
  - role: gateway visibility surface
  - skills: service health, route discovery, live stack overview
  - inputs: gateway / router / product health URLs
  - outputs: dashboard cards and stack summaries
  - guardrails: no secret display

- **OMNI AI Receptionist**
  - role: consumer-facing front desk / intake assistant
  - skills: message intake, intent triage, handoff, schedule/booking workflows
  - inputs: voice/chat/web requests
  - outputs: receptionist responses and follow-up actions
  - guardrails: approval for external actions, audited interactions

- **Open WebUI Local**
  - role: local chat and model interface
  - skills: chat UI, local model access, operator interaction
  - inputs: messages and tasks
  - outputs: chat results and actions
  - guardrails: local-only deployment

- **Sowltalk Core**
  - role: conversation and product interaction layer
  - skills: conversational workflows, conversation memory, response shaping
  - inputs: user chat, task context
  - outputs: structured conversation states
  - guardrails: local-first, no secrets

### 5. Local inference and edge

- **Jetson / Ollama Sidecar**
  - role: local model inference node
  - skills: model hosting, tags listing, local completions
  - inputs: inference calls
  - outputs: model responses
  - guardrails: local network only

- **Model Routing**
  - role: choose local vs fallback inference
  - skills: provider selection, routing matrix, load-aware fallback
  - inputs: task class, service status, model availability
  - outputs: chosen provider
  - guardrails: do not route sensitive tasks to public models unless allowed

### 6. Deployment and recovery

- **Ubuntu VPS**
  - role: single-host production target
  - skills: service hosting, firewalling, SSH, runtime isolation
  - inputs: deployment artifacts
  - outputs: live stack
  - guardrails: key-only access, no root login, UFW enabled

- **Docker Compose**
  - role: reproducible service graph
  - skills: container orchestration, network wiring, health checks
  - inputs: compose file, env file
  - outputs: running services
  - guardrails: no privileged containers

- **Caddy Reverse Proxy**
  - role: TLS edge and routing
  - skills: automatic HTTPS, reverse proxy, host routing
  - inputs: domain and upstream services
  - outputs: public HTTPS endpoints
  - guardrails: no direct exposure of internal ports

- **Systemd**
  - role: boot persistence for deployment services
  - skills: start, stop, restart, backup timer
  - inputs: unit files
  - outputs: managed service lifecycle
  - guardrails: explicit service ownership

- **Backups and rollback**
  - role: recovery and version safety
  - skills: daily backups, retention, restore, rollback
  - inputs: app state, SQLite files, config, runtime logs
  - outputs: backup archives and rollback points
  - guardrails: restore tested before reliance

- **Healthcheck and doctor sweep**
  - role: operational verification
  - skills: endpoint checks, stack status, registry sweep
  - inputs: known service URLs and ports
  - outputs: health verdicts
  - guardrails: no mutation

### 7. Data and persistence

- **SQLite First Backend**
  - role: initial local data store
  - skills: durable local state, portable schema, simple migration
  - inputs: app and agent records
  - outputs: local database files
  - guardrails: no hidden managed database dependency

- **Optional Postgres Migration Path**
  - role: future scale path
  - skills: schema portability, connection switching, migration strategy
  - inputs: existing SQL schema
  - outputs: future DB portability
  - guardrails: do not start with remote dependence

- **Local Files and Logs**
  - role: filesystem-backed memory and audit
  - skills: markdown, JSONL, append-only logs, runtime evidence
  - inputs: actions and decisions
  - outputs: files on disk
  - guardrails: no secrets in logs

### 8. Consumer packaging

- **Standalone Repo**
  - role: consumer-ready packaging of the stack skill tree
  - skills: portable docs, install scripts, validate scripts, export manifest
  - inputs: canonical master tree
  - outputs: a ship-ready repository
  - guardrails: sanitized public surface, operator-only details kept separate

- **Install / Deploy Scripts**
  - role: first-run onboarding
  - skills: server prep, docker install, compose deployment
  - inputs: Ubuntu VPS and repo clone
  - outputs: running stack
  - guardrails: no destructive action without approval

- **Consumer Documentation**
  - role: beginner-friendly handoff
  - skills: local run, deploy, rollback, backup, healthcheck
  - inputs: package users and operators
  - outputs: readable setup path
  - guardrails: accurate commands only

## Stack Capability Index

| Capability | Primary node | Consumer-safe |
|---|---|---|
| Recall | Recall Layer | yes |
| Summon | Summon Layer | yes |
| Approval gating | LoopGuard / Tiamat | partially |
| Audit logging | Audit Ledger | yes |
| Handoff continuity | Handoff Board | yes |
| Operator dashboard | Sovereign Dashboard / Phoenix Mind Dashboard | yes |
| Receptionist workflow | OMNI AI Receptionist | yes |
| Local inference | Jetson / Ollama sidecar | yes |
| Deployment | Docker Compose / Caddy / systemd | yes |
| Backups / rollback | Backup + rollback scripts | yes |
| SQLite-first persistence | SQLite First Backend | yes |
| Future Postgres | Optional Postgres Migration Path | yes |

## Public vs Operator Surface

### Public / consumer-safe
- product UI
- dashboard
- deployment instructions
- health checks
- backup and rollback scripts
- local memory model
- explicit approval flow

### Operator-only
- private vault paths
- internal hostnames
- approval policy tuning
- sensitive routing rules
- any secret-bearing integration details

## How to Use the Tree

1. Pick the smallest node that answers the task.
2. Route to the node that owns the capability.
3. Use approval gates before external or destructive actions.
4. Log the outcome in witness memory.
5. Update the handoff if another agent needs to continue.

## Export Contract

This file is the source of truth for the standalone repo export.
The export must remain:
- markdown-first
- machine-readable
- local-first
- audit-friendly
- safe to hand to a consumer without exposing operator secrets
