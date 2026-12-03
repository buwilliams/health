---
title: Predictions log
created: 2026-12-03
updated: 2026-12-03
tags: [forecasting, meta]
status: in-progress
---

# Predictions log

Forecasts about my own health interventions and about questions I'm researching.
Write the prediction before acting or reading further; resolve and score it afterwards.
Score with the Brier score: (probability − outcome)², where the outcome is 1 or 0. Lower is better.

## Open

P1 and P2 are on hold (2026-12-03): the weight-boundary experiment has not started and the diet path is undecided. They become live, or are withdrawn, when a diet intervention is chosen.

| ID | Date | Prediction | P | Resolves by | Resolution criteria | Related note |
|----|------|------------|---|-------------|---------------------|--------------|
| P1 | 2026-12-03 | I keep to the weight boundary on at least 80% of meals through week 12 of the experiment | mine: __ ; Claude: 0.40 | End of week 12 | Share of meals weighed and within the boundary, from the daily check-in record | [Reduce body fat](../goals/reduce-body-fat.md) |
| P2 | 2026-12-03 | If P1 holds, my weekly average body weight at week 12 is at least 4% below the baseline average | mine: __ ; Claude: 0.55 | End of week 12 | Week-12 average vs baseline-fortnight average, from the biomarker log. Void if P1 fails | [Reduce body fat](../goals/reduce-body-fat.md) |

## Resolved

| ID | Prediction | P | Outcome | Brier | Lesson |
|----|------------|---|---------|-------|--------|

## Calibration

Once enough predictions have resolved, group them by probability band (50–60%, 60–70%, ...)
and compare each band's predicted rate with how often those predictions actually came true.
