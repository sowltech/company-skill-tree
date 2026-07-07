# Golden Path Operator Runbook

## Purpose

Define the safe repeatable operating path for Sirius Nexus.

## Current v1.0 Candidate Baseline

- Orchestrator profiles:
  - daily
  - brain
  - property
  - full
- Required safety rules:
  - local-first execution
  - audit-first changes
  - human approval for destructive or external actions
  - no secret exposure
  - no uncontrolled background execution
- Expected clean repo state:
  - tracked files unchanged after profile runs
  - runtime outputs remain under `skills/*/outputs/*`
  - outputs are gitignored and not committed
  - wiki lint passes

## 1. Clean Start Check

Run:

```bash
git status -sb
git log --oneline -5
git rev-parse HEAD
git rev-parse origin/main
```

## 2. Stale Git Process Check

Run:

```bash
ps aux | grep -E "git|vi|COMMIT_EDITMSG|rebase" | grep -v grep
```

Explain:

- inspect before killing
- do not kill active agent work without operator approval
- stale lock cleanup must be deliberate

## 3. Run Daily Profile

Run:

```bash
REPO_SENTINEL_GIT_TIMEOUT=10 bash skills/orchestrator/run.sh daily
```

Expected:

- daily PASS
- outputs under `skills/*/outputs/*`
- no tracked file changes

## 4. Run Brain Profile

Run:

```bash
REPO_SENTINEL_GIT_TIMEOUT=10 bash skills/orchestrator/run.sh brain
```

Expected:

- brain PASS
- `knowledge_ingestor` receives the default `TARGET_DIR`

## 5. Run Property Profile

Run:

```bash
REPO_SENTINEL_GIT_TIMEOUT=10 bash skills/orchestrator/run.sh property
```

Expected:

- property PASS

## 6. Run Full Profile

Run:

```bash
REPO_SENTINEL_GIT_TIMEOUT=10 bash skills/orchestrator/run.sh full
```

Expected:

- full PASS
- `vault_guardian`, `knowledge_ingestor`, and `ledger_vision` receive the default `TARGET_DIR`

## 7. Output Handling

Explain:

- `skills/*/outputs/*` are runtime artifacts
- do not commit outputs unless they are deliberately promoted
- master reports are for review, not doctrine

## 8. Commit Safety Rules

List:

- no `git add .`
- no `git clean`
- no `git reset`
- no force push
- no `--no-verify`
- no `.obsidian/graph.json`
- stage explicit paths only

## 9. When to Add a Witness Row

Explain:

- code change
- doctrine change
- recovery event
- operator-significant system change

## 10. Emergency Recovery Notes

Include:

- if `git status` shows everything untracked, suspect index damage
- do not `git add .`
- verify with `git ls-files | wc -l`
- use `git read-tree HEAD` only with operator approval
- never revive broken mass-deletion commits wholesale

## 11. v1.0 Candidate Definition

Sirius Nexus Operator Stack v1.0 candidate means:

- all four profiles pass
- repo is synced
- wiki lint passes
- outputs are gitignored
- no tracked unexpected changes
- witness log is current

