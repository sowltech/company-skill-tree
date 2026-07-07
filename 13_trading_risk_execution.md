---
title: NEXUS-PRIME Trading Risk Execution
type: skill-tree-domain
status: active
updated: 2026-06-07
domain: trading-risk-execution
owner: Sirius Nexus operator
risk_level: high
approval_required: true
live_execution_allowed: false
standalone_repo: /Users/siriusnexus/nexus-prime-trading-engine
---

# NEXUS-PRIME Trading Risk Execution

NEXUS-PRIME is the canonical trading-system architecture pack for institutional
strategy design, deterministic risk policy, execution SOP planning, audit
schema design, and academy replication.

The standalone repo is:

```text
/Users/siriusnexus/nexus-prime-trading-engine
```

## Boundary

- This is architecture, schema, templates, and education infrastructure.
- v0.2 includes a local paper-trading harness.
- v0.4 includes local file-based market data ingestion and replay datasets.
- v0.5 includes local paper-only strategy tournaments.
- v0.6 includes local paper-only risk scenario stress testing.
- It is not live trading code.
- It does not contain exchange credentials.
- It does not authorize automated market execution.
- Human review is mandatory before any market-facing implementation.

## Canonical Standalone Files

- `system-prompt.md`
- `schemas/nexus_prime_schema.json`
- `prompts/master_prompts.md`
- `skill-tree/nexus_prime_skill_tree.md`
- `skill-tree/module_registry.md`
- `templates/strategy_pack_template.md`
- `templates/risk_policy_template.md`
- `templates/academy_module_template.md`
- `templates/action_payload_template.json`
- `src/nexus_prime/`
- `docs/PAPER_TRADING_HARNESS.md`
- `docs/RISK_MODEL.md`
- `docs/NO_LIVE_TRADING_GUARDRAILS.md`
- `docs/MARKET_DATA_INGESTION.md`
- `docs/DATASET_REGISTRY.md`
- `docs/REPLAY_DATASETS.md`
- `docs/NO_LIVE_DATA_GUARDRAILS.md`
- `docs/STRATEGY_TOURNAMENTS.md`
- `docs/STRATEGY_REGISTRY.md`
- `docs/TOURNAMENT_SCORING.md`
- `docs/NO_LIVE_TOURNAMENT_GUARDRAILS.md`
- `docs/RISK_STRESS_TESTING.md`
- `docs/STRESS_SCENARIOS.md`
- `docs/KILL_SWITCH_STRESS_PROBES.md`
- `docs/STRESS_REPORTS.md`
- `docs/NO_LIVE_STRESS_GUARDRAILS.md`

## v0.2 Paper-Trading Harness

Standalone commit:

```text
f75f200 feat: add nexus prime paper trading harness
```

The v0.2 harness simulates strategy decisions, fake orders, deterministic fake
fills, paper positions, risk checks, audit logs, and replayable sessions. It is
local-only and does not connect to live exchange APIs.

Available local commands:

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
PYTHONPATH=src python3 -m nexus_prime.cli validate
PYTHONPATH=src python3 -m nexus_prime.cli paper-run --sample
PYTHONPATH=src python3 -m nexus_prime.cli status
PYTHONPATH=src python3 -m nexus_prime.cli kill-switch on
PYTHONPATH=src python3 -m nexus_prime.cli kill-switch off
PYTHONPATH=src python3 -m nexus_prime.cli export-last-run
```

## Module Summary

The standalone registry contains 95 modules across:

- Strategy research
- Deterministic risk engine
- Execution SOP and incident response
- Data/API/action schema contracts
- Analytics and audit
- Academy and progression design
- Asset playbooks
- Replication templates

## Replication Workflow

1. Copy one of the NEXUS-PRIME templates from `00_templates/`.
2. Fill the strategy, risk, academy, or action-payload fields.
3. Validate against the standalone schema.
4. Keep live execution disabled until a separate approved implementation pass.
5. Commit strategy packs separately from runtime execution code.

## Local Validation

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
bash scripts/validate.sh
```

Expected result:

```text
[ok] NEXUS-PRIME package valid: 95 modules
```

Additional v0.2 validation:

```bash
python3 -m compileall src tests
python3 -m pytest -q
python3 scripts/validate_package.py
bash scripts/run_tests.sh
bash scripts/run_paper_sample.sh
```

## v0.3 Strategy Evaluation Metrics

Standalone commit:

```text
9f9658b feat: add strategy evaluation metrics
```

Tag:

```text
nexus-prime-v0.3-strategy-metrics
```

The v0.3 layer evaluates paper-run ledgers and produces objective metrics:
total trades, wins, losses, win rate, gross profit, gross loss, net PnL,
max drawdown, average win, average loss, expectancy, profit factor, and equity
curve. It can evaluate one ledger, compare a directory of paper runs, rank runs
by risk-adjusted score, and export JSON, Markdown, or CSV reports.

Available local commands:

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
PYTHONPATH=src python3 -m nexus_prime.cli evaluate --ledger data/paper_runs/<run>_ledger.json
PYTHONPATH=src python3 -m nexus_prime.cli compare --runs data/paper_runs/
PYTHONPATH=src python3 -m nexus_prime.cli report --last-run
PYTHONPATH=src python3 -m nexus_prime.cli export-metrics --format json
```

Boundary: v0.3 is paper-ledger analytics only. No live trading, exchange APIs,
or API keys are enabled.

## v0.4 Market Data Replay

Standalone commit:

```text
8b227c7 feat: add market data ingestion and replay datasets
```

Tag:

```text
nexus-prime-v0.4-market-data-replay
```

The v0.4 layer adds local file-based historical OHLCV ingestion, CSV
validation, dataset normalization, a registry at `data/datasets/registry.json`,
and replay integration by registered `dataset_id`. The committed sample dataset
is `btc-usd-1h-e2de96c99d`.

Available local commands:

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
PYTHONPATH=src python3 -m nexus_prime.cli ingest-csv --file data/sample_market/sample_btc_1h.csv --symbol BTC-USD --timeframe 1h
PYTHONPATH=src python3 -m nexus_prime.cli datasets list
PYTHONPATH=src python3 -m nexus_prime.cli datasets inspect --dataset-id btc-usd-1h-e2de96c99d
PYTHONPATH=src python3 -m nexus_prime.cli paper-run --dataset-id btc-usd-1h-e2de96c99d
PYTHONPATH=src python3 -m nexus_prime.cli compare --dataset-id btc-usd-1h-e2de96c99d
```

Boundary: v0.4 uses local file-based historical data only. It does not fetch
live market data, connect to exchanges, store API keys, or enable real-money
trading.

## v0.5 Strategy Tournaments

Standalone commit:

```text
75c3c72 feat: add strategy tournament engine
```

Tag:

```text
nexus-prime-v0.5-strategy-tournaments
```

The v0.5 layer runs local paper-only tournaments across registered local
datasets. It adds a static strategy registry, deterministic sample strategies,
tournament scoring, ranking, JSON/Markdown/CSV exports, and guardrail tests for
registered datasets, known strategies, proposed-order-only behavior, replay
routing, and no live data/trading access.

Available local commands:

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
PYTHONPATH=src python3 -m nexus_prime.cli strategies list
PYTHONPATH=src python3 -m nexus_prime.cli tournament run --strategies sample_momentum,sample_mean_reversion --datasets btc-usd-1h-e2de96c99d
PYTHONPATH=src python3 -m nexus_prime.cli tournament run --all-strategies --datasets btc-usd-1h-e2de96c99d
PYTHONPATH=src python3 -m nexus_prime.cli tournament report --last
PYTHONPATH=src python3 -m nexus_prime.cli tournament export --last --format json
```

Boundary: v0.5 is a local paper-only research tournament layer. It does not
fetch live market data, connect to exchanges, store API keys, execute real
trades, or provide professional financial advice.

## v0.6 Risk Stress Testing

Standalone commit:

```text
20880a2 feat: add risk scenario stress testing
```

Tag:

```text
nexus-prime-v0.6-risk-stress-testing
```

The v0.6 layer runs local paper-only risk stress tests against registered local
datasets. It adds scenario configs, stressed candle generation, deterministic
slippage and liquidity constraints, drawdown breach tracking, kill-switch
probes, JSON/Markdown/JSONL/CSV stress reports, and guardrail tests proving no
live market data or live trade execution is possible.

Available local commands:

```bash
cd /Users/siriusnexus/nexus-prime-trading-engine
PYTHONPATH=src python3 -m nexus_prime.cli stress list-scenarios
PYTHONPATH=src python3 -m nexus_prime.cli stress inspect --scenario-id sample_kill_switch_probe
PYTHONPATH=src python3 -m nexus_prime.cli stress run --strategy sample_momentum --dataset-id btc-usd-1h-e2de96c99d --scenario-id sample_kill_switch_probe
PYTHONPATH=src python3 -m nexus_prime.cli stress run-suite --strategies sample_momentum,sample_breakout --datasets btc-usd-1h-e2de96c99d --scenarios sample_gap_down,sample_volatility_spike
PYTHONPATH=src python3 -m nexus_prime.cli stress report --last
PYTHONPATH=src python3 -m nexus_prime.cli stress export --last --format json
```

Boundary: v0.6 is a local paper-only stress testing layer. It does not fetch
live market data, connect to exchanges, store API keys, execute real trades, or
provide professional financial advice.
