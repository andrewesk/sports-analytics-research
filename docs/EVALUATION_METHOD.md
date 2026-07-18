# Evaluation method

*The heart of the project. Everything here was actually used; exact thresholds and parameters are omitted deliberately.*

## Principles
1. **Ground truth first.** Every stored prediction is joined to the real match outcome after settlement. No evaluation happens against anything but reality.
2. **The future can't leak.** Train/test splits are chronological, at the *match* level. A model is judged only on matches that happened after everything it learned from.
3. **Respect the clustering.** In-play predictions from the same match rise and fall together. Naive per-prediction statistics overstate certainty, so confidence intervals are bootstrapped over matches, not predictions.
4. **Calibration, not just accuracy.** A useful probability model must mean what it says: of all the times it says 20%, the event should happen about 20% of the time. Reliability is measured per probability bucket, with intervals.
5. **Pre-registration.** How a change will be judged is written down before the change is tested — sample-size requirements, the comparison baseline, and what counts as success — so success can't be quietly redefined.
6. **A promotion gate.** No change is adopted from a single good day. It must hold across multiple days and both chronological halves of its evidence.
7. **Multiple-comparison honesty.** Test enough ideas and some look great by luck. Statistical corrections are applied so noise doesn't get celebrated.

## What this catches
The method's signature catch: a recalibration that minimized error on the data it was fit to — and degraded on held-out matches (see [the worked example](../examples/sample_evaluation_summary.md)). In-sample optimization confidently recommended the wrong thing; the held-out test caught it. That's not a one-off anecdote — it is the *expected failure mode* of evaluating on data a model has seen, and the reason every principle above exists.
