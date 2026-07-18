# Architecture (high level)

*This describes the system conceptually. Production endpoints, schedules, parameters, and source code are intentionally omitted.*

## Goal
Continuously capture a live tennis market alongside real match data, keep a reproducible historical record, and evaluate whether a win-probability model tracks reality — under evaluation rules strict enough to catch self-deception.

## Major components
| Component | What it does |
|---|---|
| **Collection layer** | Polls a live market board and real-time match feeds on a fixed cycle; requests are budgeted below provider caps and degrade gracefully (low-priority fetches skipped first, every skip logged) |
| **Identity & matching** | Reconciles player/match/market identities across sources with confidence scoring, because real-world names and tickers are messy and shift |
| **Research database** | Append-only SQLite store (20 tables) separating immutable raw snapshots from regenerable derived tables — the property that makes every analysis reproducible |
| **Settlement sweep** | Records the true winner for every match after completion, giving each stored prediction a ground-truth label |
| **Evaluation layer** | Calibration audits (reliability by probability bucket), chronological out-of-sample splits, and match-clustered bootstrap confidence intervals |
| **Reports & dashboards** | Experiments, audits, and incidents written as versioned documents; local dashboards for monitoring |
| **Safety layer** | Order placement is structurally blocked in code — not by configuration, by construction. The system cannot trade. |

## Separation of research and live systems
The platform is a research instrument. There is no order path: the market client is read-only, and a dedicated safety module blocks trade placement regardless of any setting. Analyses run against the append-only historical record, never against anything that could act.

## The role of Claude Code
The platform was built and maintained by directing Claude Code — including running the work as multiple specialized agent roles (research, data, risk, performance, architecture) with written hand-off documents between them. The human role: scope, review, challenge, decide, document.

## How experiments are recorded
Every meaningful test produces a written report (question, method, evidence, decision). Evaluation criteria for a proposed change are written **before** the test runs. Failed ideas are kept on record with the reason they failed — the failure log is treated as an asset, not an embarrassment.
