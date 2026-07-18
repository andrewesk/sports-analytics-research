# Sports Analytics Research Platform

An AI-assisted research platform for evaluating tennis win-probability models against real match outcomes — and for finding out, honestly, when a promising idea doesn't survive stricter testing.

> **What this repository is:** a public, documentation-first presentation of a private research system I built by directing Claude Code. The production codebase, datasets, and exact parameters are intentionally excluded (see [Responsible Disclosure](docs/RESPONSIBLE_DISCLOSURE.md)). What's here is the part worth learning from: the methodology, the architecture, and the findings — including the ideas that failed.

## Why I built it

Prediction systems can look strong when they're evaluated on data they've already seen. I wanted to know whether a model could estimate a tennis player's true chance of winning better than a live market — and more importantly, I wanted an evaluation process rigorous enough that I couldn't fool myself about the answer. The platform exists to test ideas against real outcomes, under rules written down before the test runs.

## My role

I'm not a traditional software engineer, and this repository doesn't pretend otherwise. I directed Claude Code to build and refine the platform, while I:

- defined the research questions and scoped each phase of work
- translated goals into concrete, testable tasks
- reviewed outputs, reports, and evidence at every step
- challenged assumptions and demanded decompositions of "too good" results
- rejected weak or overfit ideas — repeatedly, including my own favorites
- documented findings and decisions so the reasoning survives me

The private development history spans **380+ commits**, many of which record hypotheses being tested and rejected with stated reasons.

## What the platform does

- Captures a live tennis market board and real-time match data from multiple sources on a continuous cycle
- Reconciles messy identities (players, matches, markets) through a confidence-scored matching layer
- Stores everything in an append-only research database (20 tables), so any analysis can be reproduced
- Labels every prediction with the true outcome once a match settles
- Evaluates model calibration against those outcomes, with statistics that respect how the data clusters
- Records experiments, audits, and incident write-ups as versioned documents
- **Places no orders — read-only by construction.** Order placement is structurally blocked in code, independent of any configuration. This is a research instrument, not a betting system.

## Evaluation over prediction

Generating predictions is easy. The core of this project is deciding **whether a prediction system deserves trust**:

- **Out-of-sample testing** — models are judged on matches they never saw, split chronologically so the future can't leak into the past
- **Calibration analysis** — when the model says 20%, does the event happen 20% of the time? Reliability is measured per probability bucket
- **Cluster-aware statistics** — in-play predictions from the same match aren't independent, so confidence intervals are bootstrapped at the match level rather than the prediction level
- **Pre-registered evaluation** — the rules for judging a change are written down *before* it runs, so success can't be redefined afterward
- **A promotion gate** — no change is adopted until it holds up across multiple days and both chronological halves of the data
- **Falsification as the default** — every promising result is attacked (decomposed, re-derived, adversarially reviewed) before it's believed

## Example research finding: catching my own overfit

The single most instructive result the platform produced ([full write-up](examples/sample_evaluation_summary.md)):

1. **What looked promising:** a calibration audit of **37,215 past predictions across 277 matches** showed the model was systematically overconfident on low-probability events. I fit a correction to the data to fix it — and fitting to that data said the model should be *more* confident. On the data it was fit to, that version looked best.
2. **How it was tested:** the "improved" version was applied to a chronologically held-out set of matches it had never seen.
3. **What the evidence showed:** it got **worse** out-of-sample — its error score (Brier) rose from 0.2496 to 0.2808. The version that won on paper had memorized the data. A far simpler correction — a gentle one-parameter pull toward 50% — was the one that actually held up on unseen matches (0.2496 → 0.2253).
4. **The decision:** the sophisticated fix was rejected; the boring one was kept in research — and even it wasn't promoted until it survived the multi-day gate.

The rule that came out of this, and that now governs everything I build: **nothing ships until it survives data it hasn't seen.**

## Architecture

```mermaid
flowchart LR
    A["Sports data sources<br/>(live market + match feeds)"] --> B["Collection & validation<br/>(budgeted, degrades gracefully)"]
    B --> C[("Append-only<br/>research database")]
    S["Settlement sweep<br/>(true outcomes)"] --> C
    C --> D["Model evaluation<br/>calibration · out-of-sample · baselines"]
    D --> E["Reports & dashboards<br/>(experiments, audits, incidents)"]
    E --> F["Human review & decision<br/>(promotion gate)"]
    G["Safety layer —<br/>order placement structurally blocked"] -.enforces read-only.-> B
```

More detail (still high-level, no production internals): [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Technologies used in the system

Claude Code (primary build tool) · Python · SQLite · REST and WebSocket APIs · Git · HTML/CSS dashboards. Listed as technologies the system uses — the point of this project is direction and evaluation, not hand-written code.

## What I learned

- Generating code is easy; deciding whether its output can be trusted is the actual work
- Apparent improvements routinely disappear under stronger testing — celebrate nothing until it survives held-out data
- Precise scoping and written evaluation criteria improve AI output more than clever prompting
- Documentation and hand-off notes are part of the build, not an afterthought
- Strong evaluation mostly means saying no — the discipline is rejecting attractive ideas, including your own
- A non-engineer can direct genuinely technical work, if they scope carefully and verify relentlessly

## Limitations

Honest list in [docs/PROJECT_LIMITATIONS.md](docs/PROJECT_LIMITATIONS.md). Highlights: research findings may not generalize; historical calibration doesn't guarantee future performance; some data sources are incomplete; this public repository deliberately omits implementation detail; none of this is financial advice, and the system by design cannot trade.

## Responsible disclosure

Production code, credentials, private datasets, exact model parameters, and proprietary analysis details are intentionally excluded from this repository. See [docs/RESPONSIBLE_DISCLOSURE.md](docs/RESPONSIBLE_DISCLOSURE.md) for what's excluded and why.

## Contact

**Andrew Eskandari** — UCLA Psychobiology
GitHub: [github.com/andrewesk](https://github.com/andrewesk) · Portfolio: [andrewesk.github.io/portfolio](https://andrewesk.github.io/portfolio)
