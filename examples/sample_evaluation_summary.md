# Worked example: the overfit that evaluation caught

*All numbers below are real, from the project's internal calibration audit, and were re-verified against the source report before publication.*

## 1. The setup
A calibration audit joined **37,215 stored model predictions** to the true outcomes of their **277 settled matches**. Reliability analysis (with match-clustered bootstrap intervals) showed the model was **systematically overconfident on the low side**: when it assigned roughly 2–17% win probability, those players actually won about 28% of the time.

## 2. The attractive fix
A recalibration was fit to correct the miscalibration. Optimizing fit on the audit data recommended making the model **more** confident — and on the data it was fit to, that version scored best (train Brier 0.1160 vs 0.1196 baseline).

## 3. The held-out test
Both the "best" fitted version and a far simpler alternative — a one-parameter shrink of every prediction toward 50% — were applied to a **chronologically held-out set of matches neither had seen**.

| Version | Held-out Brier score (lower = better) |
|---|---|
| Raw model (baseline) | 0.2496 |
| Fitted "best" recalibration | **0.2808 — worse than doing nothing** |
| Simple shrink toward 50% | **0.2253 — the only real improvement** |

## 4. The decision
The fitted recalibration was **rejected as overfit** — it had memorized the audit data. The simple shrink was **kept in research but not promoted**: its supporting trade-level evidence was concentrated in a single day, which fails the project's pre-registered promotion gate (multi-day, both-halves evidence required). Verdict recorded: *keep collecting, re-evaluate at the gate.*

## Why this example is here
It demonstrates the project's actual product: not a prediction, but a **decision procedure that survives contact with its own wishful thinking**. In-sample optimization argued, confidently and precisely, for the wrong answer. A held-out test and a pre-registered gate caught it. That discipline transfers to any domain where an organization is about to act on a model's confident output.
